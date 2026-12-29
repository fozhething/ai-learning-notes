# 合批与 DrawCall 优化笔记

> 配套阅读：[屏幕适配笔记.md](./屏幕适配笔记.md)、[安全区适配笔记.md](./安全区适配笔记.md)、[小游戏分包与包体优化笔记.md](./小游戏分包与包体优化笔记.md)
> 项目：Cocos Creator 3.8.3，竖屏 2D 小游戏，UI 图集 `assets/resources/images/p_imgs.png`（2036×1792）
> 官方文档：[2D 渲染组件合批规则说明](https://docs.cocos.com/creator/3.8/manual/zh/ui-system/components/engine/ui-batch.html)、[渲染排序说明](https://docs.cocos.com/creator/3.8/manual/zh/ui-system/components/engine/priority.html)、[动态合图](https://docs.cocos.com/creator/3.8/manual/zh/advanced-topics/dynamic-atlas.html)

---

## 一、DrawCall 与合批是什么

- **DrawCall**：CPU 向 GPU 提交一次绘制命令（一次状态设置 + 一批顶点）。
- **合批（Batch）**：引擎把多个渲染对象合并到一次 DrawCall 里提交。
- 合批省的是 **CPU 提交 / 纹理切换 / 驱动开销**，不是减少三角形或像素填充。

为什么图集能降 DrawCall：

- 每个 Sprite 在 GPU 眼里是 2 个三角形 + 4 个 UV；
- 同一张图集里，UV 指向大图的不同区域，所有 Sprite 顶点可以放进同一批；
- 不同纹理需要切换纹理绑定，必须重新提交。

```
不合图：A(纹理1) + B(纹理2) → 2 次切换 → 2 个 DrawCall
合图：  A、B 都在图集 → 同一张纹理 → 1 个 DrawCall
```

---

## 二、官方合批条件（5 条）

| 条件 | 说明 |
|---|---|
| **节点 Layer 相同** | 不同 Layer 之间不能合批 |
| **材质相同** | 材质相同是必要要求；**材质实例化**后不能合批（见第五节） |
| **BlendState / DepthStencilState 相同** | 混合模式、模板状态一致；一般由引擎控制，Mask 会改它 |
| **顶点在同一个 MeshBuffer** | v3.4.1 后要求；单 buffer 默认 144KB ≈ 4096 顶点（约 1024 个 Sprite），超了换 buffer 断批 |
| **贴图源和贴图采样相同** | 最重要；贴图源 = 哪张纹理/图集，采样 = Wrap/Filter/Mipmap 等 |

补充：

- 2D 渲染数据采集是**基于节点树**的深度优先遍历，所以**渲染顺序连续**也是合批前提；
- 合批是贪心合并：`A(纹理1) → B(纹理2) → C(纹理1)` 只能 3 批，因为不能为了合批改变遮挡顺序。

---

## 三、贴图源与贴图采样

### 1. 贴图源

生产环境中一个 Sprite 实际采样的**那张纹理对象**：

- `p_imgs` 图集里的所有 SpriteFrame → 同一贴图源；
- 独立 PNG（如 `gift_bg_1.png`、`zkbdw_logo.png`）→ 各自一张贴图；
- `pin.prefab` 的三个 Sprite 都引用 `p_imgs` 的帧（uuid `6b983178...@83d7b/@3a5fd/@4e0c6`），和 UI 图同图集。

**在编辑器里怎么看**：

1. 选中带 Sprite 的节点 → Inspector → Sprite 组件 → **Sprite Frame** 字段 → 显示/指向来源图集或 PNG；
2. 在 Assets 里双击/定位该 SpriteFrame，会跳到 `p_imgs` 或具体 PNG；
3. 比较相邻渲染的节点，SpriteFrame 指向不同 PNG 的就是一次潜在断批点。

### 2. 贴图采样

选中图片资源（如 `gift.png`、`p_imgs.png`）→ Inspector 底部展开的 **texture** 栏：

| 界面项 | 对应概念 | 当前项目值 |
|---|---|---|
| Anisotropy | 各向异性过滤 | 0 |
| 过滤模式 | Filter Mode（Bilinear / Nearest） | Bilinear |
| 拼接模式 | Wrap Mode（Clamp / Repeat） | Clamp |
| 压缩纹理 | `useCompressTexture` | 未勾选 |

> 项目所有图片都是 `Anisotropy 0 / Bilinear / Clamp / 未压缩`，采样一致。
> `p_imgs.plist` 是 SpriteAtlas 资源，纹理参数要看它引用的 `p_imgs.png`。

---

## 四、渲染排序规则（决定“连续”从哪来）

Canvas 下的 UI：

- **深度优先遍历节点树**：先父节点，再按 `children` 顺序递归子节点；
- 遍历顺序 = 最终提交顺序；
- **后提交的画在上面**（画家算法）。

文档示例：

```
A
├─ a1
└─ a2
B
└─ b1
C
```

提交顺序：`A → a1 → a2 → B → b1 → C`
屏幕呈现（从上层到下层）：`C → b1 → B → a2 → a1 → A`

- 改顺序：`node.setSiblingIndex(index)`；超过 `children.length` 自动放最后；运行时修改不序列化。
- 实际用例：`PropsPageView.open()` 里 `panel.setSiblingIndex(parent.children.length - 1)` 把道具页置顶。

不在 Canvas 下的 2D 节点：可用自定义材质开深度检测，按 Z 坐标和 3D 物体排序。

多相机 / ClearFlag 注意（花屏/闪屏先查这里）：

- 只有一个 UI Canvas 或 3D Camera → `SOLID_COLOR`；
- 2D 背景 + 3D 场景 + UI → 3D 相机先渲染且 `SOLID_COLOR`（或 `SKYBOX`），UI 相机 `DEPTH_ONLY`；
- 相机有 `targetTexture` → `SOLID_COLOR`。

---

## 五、材质：sharedMaterial / customMaterial / 实例化

| 名词 | 含义 |
|---|---|
| 材质资源（Material Asset） | 所有 UI Sprite 默认共用 `builtin-sprite` |
| `sharedMaterial` | 组件引用的共享材质资源，改它影响所有共用者 |
| `customMaterial` | 组件自己的材质槽；可为共享资源，也可能是引擎生成的**材质实例** |

**材质实例化**：

- 给材质设置 **uniform**（如 `setProperty('u_xxx', v)`）时，引擎不能改共享材质，会为该组件**复制一份实例**；
- 实例的材质 Hash 与公共材质不同 → 该组件脱离合批，还可能打断前后批次；
- 每个节点都改 uniform → N 份实例 → 合批彻底失效；
- 官方建议：uniform 用完，通过 `CustomMaterial` 接口把材质资源重新赋回组件恢复合批。

**安全改颜色的方式：顶点色**

- 每个 Sprite 顶点数据带 RGBA（`vfmtPosUvColor` 中的 color 属性）；
- `sprite.color = ...` 只改自己的顶点数据，不碰材质；
- 同图集不同颜色的钉子/按钮仍可合批；
- 项目里 `PinView.applyPinColor` / 板材染色用的就是 `Sprite.color`，安全。

**其他**：

- 给多个节点赋**同一个共享材质资源** → 它们彼此可合批（但和使用默认材质的节点不能）；
- 改 **Sprite Frame**：不触发材质实例化；换成同一图集内的另一帧不影响合批，换成另一张 PNG/另一个图集仍会因贴图源不同断批；
- **Grayscale** 勾选属于 Shader/材质层变化，灰度 Sprite 和普通 Sprite 不能合批；
- 不要在 `update()` 里改材质参数。

---

## 六、Label 与文字合批

文字（Label）不是 UI 图集里的图，而是**字体纹理**（动态字体/字体图集），所以 `图(图集A) → 字(字体B) → 图(图集A)` 会断批。

### 1. Label 缓存模式

| 模式 | 行为 | 合批特点 |
|---|---|---|
| **NONE**（默认） | 每帧实时排版绘制 | 默认字体纹理，和 UI 图一般不共纹理 |
| **BITMAP** | 整段文字渲染成一张位图，**尽量加入动态图集** | 满足动态合图条件时可与**动态图集内**的 Sprite/Label 合批；文本不能频繁变，否则重建 |
| **CHAR** | 拆字符缓存到 1024×1024 字符图集 | 同字体字符图集内可合批 |

- Bitmap 不改变渲染顺序，也不让静态图集 `p_imgs` 的图变成动态图集 → 交叉混排仍会断批；
- 常用组合：静态按钮文字可 Bitmap；每帧变的文字（加载百分比、倒计时）绝对不要 Bitmap，保持默认或 CHAR。

### 2. BMFont（位图字体）

- 原理：字体预先渲染成 `xxx.png` 字模图集 + `xxx.fnt` 索引（同名同目录）；
- 生成工具：AngelCode BMFont、Hiero、Shoebox、TexturePacker、`msdf-bmfont` 等；中文需提前选字（含数字/标点），字号/描边烘焙进图集；
- Cocos 使用：`.fnt` 和 `.png` 拖入 assets → Label 组件 Font 字段拖入 `.fnt`；`Cache Mode` 对它不再起作用，字号由 fnt 决定；
- 合批：同一 BMFont 的多段文字共用 `xxx.png` → 文字间可合批；和 UI 图合批需要图在同一张纹理（可把字模与图标打进同一图集）。
- 适合：固定文案多、界面多；不适合：多种字号/动态生成大量汉字。

---

## 七、动态图集（Dynamic Atlas）

引擎运行时把小纹理拼进一张运行时创建的大纹理，让它们可以合批。

### 1. 默认开关（重要）

- 引擎按平台设置 `CLEANUP_IMAGE_CACHE`，**禁用 `CLEANUP_IMAGE_CACHE` 时动态合图默认开启**；
- **小游戏和原生平台默认禁用动态合图**，Web 默认开启；
- 强制开启（必须写在项目脚本**最外层**，不能写 `onLoad/start`）：

```ts
import { macro, dynamicAtlasManager } from 'cc';
macro.CLEANUP_IMAGE_CACHE = false;
dynamicAtlasManager.enabled = true;
```

- 强制禁用：`dynamicAtlasManager.enabled = false;`

### 2. 收集条件与限制

- 默认只有宽高都 **< 512** 的贴图可进入；改限制：`dynamicAtlasManager.maxFrameSize = 512;`
- 只收独立小纹理/文字纹理；**静态图集（如 `p_imgs`）里的帧不参与**；
- `SpriteFrame.packable` 关闭的不进；压缩纹理（ETC/ASTC）不进；特殊采样/自定义 shader 一般不参与；
- **按渲染顺序**选取合并，确保相邻可合批；
- 图集页满/重建时已有帧 UV 变化，相邻批次会被拆开；
- 代价：额外内存（纹理再存一份）→ 小游戏默认关闭的原因。

### 3. 项目建议

- 要开就在最外层加代码，真机对比 DrawCall 与内存；
- 当前 `p_imgs` 是静态图集，动态合图只对残留散图（`gift_*.png`、`zkbdw_logo.png`）和 Bitmap/CHAR 文字有用；
- DrawCall 不高时不值得开，反而涨内存。

---

## 八、其他组件的合批行为

| 组件 | 行为 |
|---|---|
| **Mask** | 依赖模板缓冲，改变 DepthStencilState → 自身多一次绘制且前后必断批；形状来源（Graphics/Sprite）不改变这一结论；嵌套更糟 |
| **Graphics** | 独立材质/矢量网格，不能与 Sprite/Label 合批且打断前后批次；一个 Graphics 通常至少 1 DrawCall；适用：折线图、环形进度、小地图、攻击范围、连线、画板、调试线框、Mask 形状 |
| **UIMeshRenderer** | 把 3D 模型渲染到 UI，走 3D 材质/管线 → 断 2D 批且通常独占 DrawCall |
| **2D 粒子** | 内部合批，有自己材质/动态顶点，与周围 Sprite 不合批；每个系统 ≥1 DrawCall |
| **TiledMap** | 按层/图块集内部合批 |
| **Spine / DragonBones** | 骨架内部按纹理附件合批，每个骨架通常 ≥1 DrawCall；本项目这些模块已裁剪 |

2D/3D 混排：

- Canvas 相机与 3D 相机之间不跨相机合批，先后由相机顺序/priority 决定；
- 不在 Canvas 下的 2D 节点可用自定义材质开深度检测按 Z 排；
- ClearFlag 配置见第四节。

---

## 九、图集工艺与显存

### 1. 自动图集参数（对照项目 `auto-atlas.pac` meta）

| 参数 | 作用 | 建议 |
|---|---|---|
| maxWidth / maxHeight | 单页最大宽高，超出自动拆多页 | UI 1024 或 2048 |
| padding | 帧间距，防采样相邻像素 | 2 即可；配合 paddingBleed/contourBleed 防黑边 |
| allowRotation | 允许旋转 90° 紧排 | 一般可开；UV 自研/精确裁剪时关 |
| powerOfTwo | 强制 2 的幂 | 纯 PNG + WebGL 不必；压缩纹理（ETC/PVRTC）必须 |
| forceSquared | 强制正方形 | 一般不用 |
| algorithm | MaxRects 等 | 默认 |
| format / quality | PNG 质量 1~100 | 80 足够 |
| filterUnused / remove* | 过滤未用帧、移除原图防重复打包 | 默认开 |

### 2. 多页拆分的影响

- 一个自动图集配置超出单页 → 引擎拆成多个独立纹理页；
- **跨页 = 不同贴图源，不能合批**；页被分配的顺序不可控，界面图被拆两页会出现 `A页→B页→A页` 多批次；
- 每页整张占显存，可能有大量留白浪费；所以界面图尽量一页装下，装不下按界面拆图集。

### 3. 自建图集的大小限制

- 工具层无硬限制，可做 4096 或更大；
- **GPU 限制**：`MAX_TEXTURE_SIZE`，老 Android/WebGL1 常见 2048 或 4096，主流 4096~8192；
- **显存 = 宽 × 高 × 4 字节（RGBA8）**：

| 尺寸 | 显存 |
|---|---|
| 512² | 1 MB |
| 1024² | 4 MB |
| 2048² | 16 MB |
| 4096² | 64 MB |
| 8192² | 256 MB |

- 一张图集 = 一张纹理，**整张加载、整张上传 GPU**，不能只取其中一块；
- 压缩纹理可减显存（ASTC 6x6 ≈ 3.55bpp，2048² ≈ 1.8MB），但不改变最大尺寸限制；
- 项目 `p_imgs.png` 为 **2036×1792**，RGBA8 约 **14.6MB** 显存，且接近 2048 上限，值得检查废帧/重做拆分。

### 4. 图集划分原则

1. **按“是否同时显示、生命周期是否一致”划分**：首屏/关卡内/弹窗/活动各归各；不同时出现的图不必放同一图集，也不会增加 DrawCall；
2. 同界面的元素尽量放同一图集，并在节点树中**渲染顺序连续**（图片组、文字组分开放）；
3. 不常用的图放单独图集/单独 bundle，按需加载和释放，别塞进常驻大图集；
4. 大图（背景、立绘）不进 UI 小图集；
5. 单页尽量 ≤ 2048×2048，显存可控（几 MB~16MB）。

---

## 十、常见误区与自查清单

**误区**

- ❌ “都在一张图集就一定合批” → 还要同材质、同层、**顺序连续**、无 Mask/Graphics/Label 夹在中间；
- ❌ “改 SpriteFrame 不影响合批” → 同一图集内换帧不影响；换成别的纹理仍然断批；
- ❌ “改 Sprite 颜色会断批” → 用 `Sprite.color`（顶点色）安全；改材质 uniform 才断批；
- ❌ “同一节点才会合批” → 合批跨节点，看渲染顺序；
- ❌ “动态图集能合并静态图集和文字” → 静态图集帧不参与动态图集；小游戏默认关闭动态合图；
- ❌ “同一个自动图集就是同一张纹理” → 超过单页上限会拆成多页，跨页不能合批；
- ❌ “Bitmap 缓存文字可以和任意图片合批” → 只有同处动态图集的才行；静态图集不行；
- ❌ “图集越大越省” → GPU 最大纹理尺寸 + 显存限制；整张图常驻。

**断批自查顺序（DrawCall 偏高时）**

1. 有没有不同图集/散图混排？
2. 有没有 Label 字夹在图片中间？（图片组 / 文字组是否分开）
3. 有没有 Mask / Graphics / UIMeshRenderer / 粒子 / 3D 模型？
4. 材质是否被 uniform 改过 / 用了不同材质实例 / 勾了 Grayscale？
5. Layer 是否一致？
6. 是否超过 MeshBuffer 顶点数（默认 4096 顶点/144KB）？
7. 有没有超大图集被拆多页？
8. 用 Profile 看 DrawCall、顶点数、内存，改前改后对比。

**项目可核对点**

- `p_imgs`（2036×1792）是否含大量废弃帧、显存 ~14.6MB；
- `resources/images` 散图是否还在界面中使用、是否造成纹理切换；
- 各界面（Home、关卡、道具页、结算页）的节点层级里图片与 Label 是否交错；
- 关卡里钉子/板材/猫盒/缓冲位是否都来自 `p_imgs`（`pin.prefab` 已确认使用 `p_imgs` 帧）。
