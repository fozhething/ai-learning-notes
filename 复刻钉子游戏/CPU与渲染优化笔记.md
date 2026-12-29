# CPU 与渲染性能优化笔记

> 配套阅读：[性能测量与指标笔记.md](./性能测量与指标笔记.md)、[内存泄漏与GC笔记.md](./内存泄漏与GC笔记.md)、[合批与DrawCall优化笔记.md](./合批与DrawCall优化笔记.md)
> 项目：Cocos Creator 3.8.3，竖屏 2D

---

## 第一部分：基础——一帧画面是怎么出来的

游戏每秒重复约 60 次：

1. **CPU 准备数据**：遍历节点树，算出所有可见图片/文字的位置、大小、颜色、用哪张图；
2. **CPU 提交 DrawCall**：把数据打包成一条条绘制命令交给 GPU；
3. **GPU 画三角形**：每个 Sprite 通常是 2 个三角形，贴图、上色；
4. **显示到屏幕**：交给屏幕显示；下一帧全部重来（不会记住上一帧）。

### 六个基础概念

| 概念 | 含义 | 对应指标 |
|---|---|---|
| **Sprite = 2 个三角形** | 与 PNG 大小无关 | Triangle（810 ≈ 约 400 个图形） |
| **Overdraw（重复涂色）** | 同一屏幕像素一帧被写多次 | Present/GPU 压力（Stats 无直接项） |
| **DrawCall / 合批** | 一次绘制命令；同图集同材质且顺序连续可合并 | DrawCall（第 1 关 21） |
| **节点（Node）** | 每个可见元素都是节点；每帧要遍历/准备 | Renderer(ms) |
| **纹理显存** | 宽×高×4 字节，整张加载 | GFX Texture Mem（`p_imgs` 约 14.6MB） |
| **Label / 特殊组件** | 文字、Mask、Graphics、粒子有额外开销 | Renderer / DrawCall / Triangle |

### 关于 Overdraw 的澄清

**不是“涂成一样的颜色”，而是屏幕同一像素被写了多次。**

例：一个屏幕像素：

```
1. 全屏背景 → 写一次（蓝色）
2. 半透明面板 → 再混一次
3. 按钮 → 再写一次（红色）
4. 按钮文字 → 再混一次
```

最终只看到红色按钮上的白字，但 GPU 对同一个像素写了 4 次。上层不透明还会让下层白画。

**减少办法**：

- 不要叠很多层全屏半透明大图；
- 不用的界面要 `active = false`（`UIOpacity = 0` / 移出画面仍然会渲染、仍然跑 update，只是看不见）；
- 大图裁掉多余透明边；
- 全屏遮罩能省则省，弹窗底用不透明图。

---

## 第二部分：CPU / 逻辑帧耗时

Stats 里对应 `Game Logic (ms)`，主要来自：

- 脚本 `update` / `lateUpdate` / 回调；
- 事件分发（点击、按钮、Controller 事件）；
- Tween 每帧更新、`schedule` 定时器；
- 节点树/组件遍历、`getComponent` / `getChildByName`；
- GC 停顿。

### 怎么定位

Profiles → **Record JavaScript CPU Profile**：

1. 开始录制 → 做固定操作（连点 10 颗钉子 / 切一次关）→ Stop；
2. 看 **Bottom-Up**，按 Total/Self Time 排序；
3. 找非引擎函数（`BoardView`、`PinView`、`HomeView.update`、`PresentationDirector`）；
4. 看调用栈确认是哪一步。

### 优化要点（按收益）

1. **减少每帧工作量：事件驱动优先，能不用 update 就不用；用了要前置返回**
   - 例：`HomeView.update` 在未加载/已进入时直接 `return`，只加载期间 lerp 进度条，开销很小。
2. **缓存查找结果**：`getComponent` / `getChildByName` 放到 setup 里缓存，别在 update / 点击回调里反复查。
   - `BoardView.setup` 每颗钉子两次 `getChildByName` + `addComponent(PinView)`，只在进关执行；若初始化耗时大再优化/分帧。
3. **热路径零分配（减少 GC）**：
   - 复用成员变量（Vec3/Color），不在 update/tween 回调里 `new`、不拼字符串、不做临时数组；
   - 循环里别 `console.log`（字符串拼接 + 输出很贵）；
   - 对象池复用节点（见《对象池笔记》）。
4. **控制 Tween 数量与生命周期**：
   - 每个运行中 tween 每帧更新；动画结束 / 节点回池时 `tween.stopAllByTarget(node)`；
   - 能串行别并发：`PresentationDirector` 用 FIFO 队列串行演出，是正面设计；
   - `setTimeout` 超时保护默认为 0 时不创建 timer。
5. **节点与显隐操作**：
   - 不用的界面 `active = false`（整棵子树跳过更新和渲染）；
   - 少频繁 `setSiblingIndex`；层级不要太深；
   - 频繁显隐优先复用节点，避免反复创建销毁。
6. **Label 不要每帧改文字**：
   - `label.string = ...` 触发重新排版/重建纹理；
   - 数值没变不赋值（缓存上次值）；加载百分比尽量只在整数变化时改。
7. **把重活挪进 Loading / 分帧**：
   - 进关重活：`instantiate(lvl_N)`、`stripPhysics`、逐钉子初始化；
   - 关卡大时可用 `schedule` 分批创建，配合 Loading 页。
8. **别做无效微优化**：
   - `for` vs `forEach`、`let` vs `const` 影响很小；先找算法级浪费（每帧遍历、每帧查找、频繁创建、每帧改 Label）。
9. **数据结构**：
   - `LevelController.findPin` 用 `pins.find`（O(n)）、`isPinBlocked` 每次遍历 `elementShapes`；钉子多时可用 `Map<pinId, pin>` 索引。

### 项目练习

1. CPU Profile 录“连点几颗钉子直至动画结束”→ Bottom-Up 看自己代码耗时；
2. 录“切关/重开”→ 看 `BoardView.setup`、`stripPhysics` 是否占大头；
3. 有数据再决定是否做对象池/分帧。

---

## 第三部分：渲染层优化

### 1. 渲染层开销来自哪

| 环节 | 看什么 | 关键词 |
|---|---|---|
| CPU 提交 | DrawCall、批次、节点数 | 合批、节点树遍历 |
| GPU 顶点 | Triangle / 顶点数 | 图形数量、遮罩、粒子 |
| GPU 填充 | **Overdraw** | 半透明大图叠加、全屏遮罩 |
| 显存/带宽 | GFX Texture Mem / Buffer Mem | 纹理尺寸、压缩纹理、图集 |
| 特殊组件 | Renderer 耗时、额外 DrawCall | Label、Mask、Graphics、粒子、Shader |

Stats 里：`Renderer (ms)`（CPU 收集/提交渲染数据）、`Present (ms)`（呈现到屏幕，含等 GPU/等 VSync）、`DrawCall`、`Triangle`、`GFX Texture Mem`。

### 2. Overdraw

概念见第一部分。常见高 Overdraw：

- 多层全屏半透明遮罩（弹窗暗底 + 面板 + 内容）；
- 隐藏界面用 `UIOpacity = 0` / `scale = 0` 但 `active = true`；
- 大尺寸透明 PNG（内容只占中间一小块）；
- 重叠粒子/发光贴图。

### 3. 节点数量与层级

- 每帧 CPU 都要遍历节点树、收集渲染数据；节点越多、层级越深越慢；
- 一个钉子当前约 4~5 个节点（孔位、`hole`、`empty_holering`、`PinVisual`），60 颗 ≈ 300 节点；
- 优化：少用无意义空节点/嵌套；能用一张图/九宫格就别拼很多小节点；不可见区域/未打开界面 `active = false`；
- 若瓶颈是切关 `instantiate`，用对象池。

### 4. Label 渲染开销

- 文字走字体纹理；**每帧改文字**会重新排版；
- 描边（Outline）/阴影（Shadow）增加渲染成本；
- 优化：数值没变不赋值；静态文字可用 Bitmap 缓存或 BMFont；同界面统一字体/字号/颜色；少用描边/阴影。

### 5. Mask、Graphics、粒子、Shader

| 组件 | 开销 | 优化 |
|---|---|---|
| **Mask** | 走模板缓冲、打断合批、增加 DrawCall | 少用、别嵌套 |
| **Graphics** | 独立材质、重建网格、至少 1 DrawCall | 静态几何用图片代替；别每帧重绘 |
| **粒子** | 顶点+填充压力 | 控制数量、同材质 |
| **自定义 Shader** | 片元计算吃 GPU | 能用默认 Sprite 材质就用默认 |

### 6. 纹理显存与图集拆分

- 显存 = 宽×高×4（RGBA8），整张加载；
- `p_imgs.png` 2036×1792 ≈ 14.6MB，是显存大头；
- **拆分大图集不一定省内存**：
  - 若拆完几个小图集仍同时加载，总显存 ≈ 面积之和（甚至更费）；
  - 真正省的是**按用途/生命周期拆开、按需加载和释放**（不用的不占显存）；
  - 代价：同屏元素来自不同图集 → 纹理切换、DrawCall 增加；
  - 原则：同屏元素放同一图集保合批；不同时用/生命周期不同的拆开省显存；DrawCall 保持合理即可，不必强求最低。

### 7. 怎么测 & 项目现状

重点测：钉子最多的关卡、打开全屏弹窗时。

| 指标 | 关注点 |
|---|---|
| Renderer(ms) | 高 → 节点多 / 材质切换 / 批次多 |
| Present(ms) | 高 + 掉帧 → GPU 填充/Overdraw |
| Triangle | 高 → 图元太多 |
| DrawCall | 高 → 查合批 |
| GFX Texture Mem | 显存/图集/大图 |

当前第 1 关：FPS 60、DrawCall 21、Triangle 810、Renderer 1.7ms → 渲染层健康，不要为优化而优化。后续观察：

1. 全屏弹窗关闭是否 `active=false`；
2. 高关卡钉子变多后 Triangle / Renderer / DrawCall 是否上涨；
3. 真机（低端机）看 Present 和 FPS；
4. `p_imgs` 显存是否需拆分/裁废帧。

---

## 第四部分：还待深入学习的两块

1. **启动 / 切关 / 资源加载优化**：首屏流程拆解、进关 `instantiate`/`stripPhysics`/逐钉子初始化耗时、预加载 + Loading、对象池落地；
2. **资源释放机制**：`assetManager.releaseAsset`、`bundle.release`/`releaseAll`、场景切换哪些自动释放、哪些常驻、释放注意事项。

> 原则：**先测量，再优化；一次只改一个点；改前改后对比。** 当前项目数据健康，不要为了学而优化。
