# 第三阶段 AI 执行文档：接入原项目美术资源与真实关卡配置

## 交付目标

在第二阶段（点击与收集闭环）已完成的基础上，把“占位画面 + 自造关卡”替换为原项目的真实内容，且接入方式与原项目一致：

1. **关卡配置与原项目完全一致**：直接使用原项目的 `config` 资源包——`levelconfig.json`、`itemtype.json`、`itemeffect.json`、`albumphoto.json` 与 `level/level_<编号>.json`（315 关），不再使用第一阶段自造的 `resources/levels/level_1.json` 格式。
2. **真实资源加载方式与原项目一致**：通过 Asset Bundle 加载——`config`（配置）、`assets_level`（关卡背景 `texture/gamebg/<bg>`）、`assets_bundle` / `assets_items`（物品预制体 `prefab/type/<id>`，失败后回退 `texture/type/<id>`）。
3. **场景里出现原项目美术**：进入第 1 关显示原版“我的书房”背景图（`assets_level/texture/gamebg/1.jpg`，1220×1560）和 25 件按原配置坐标/缩放/角度摆放的物品；切换到第 2 关显示“谁的房间”背景与 39 件物品。
4. **界面文字来自真实配置**：标题显示真实关卡名，订单显示 `itemtype.json` 中的分类名（第 1 关首两条激活订单为 `杂志 0/5`、`照片 0/5`），暂存篮容量与订单槽数量采用原项目默认值（2 个订单槽、5 个篮槽）。
5. 第二阶段的点击规则（交付订单 / 进暂存篮 / 订单补位自动抵扣 / 胜负判定）保持不变，所有测试继续通过。

本次“完成”的标准：主场景预览能看到原版背景与真实物品并可点击收集；`npm test` 全部通过（旧测试按新配置格式改写 + 新增第三阶段测试）。

## 给执行 AI 的说明

- 工作目录：`e:\cocos\Cocos Project\杂物收集（复刻）`。
- 参考工程（只读参考，禁止改动）：`E:\cocos\Cocos Project\疯狂收杂物3_8_8ts\疯狂收杂物`。
- 先阅读当前 `assets/scripts/` 四个脚本与 `assets/Test/` 测试，再动手。测试目前位于 `assets/Test`，在工程根目录执行 `npm test`。
- 保持现有分层：**规则只在 GameModel，资源加载只在 ConfigLoader/AssetsManager，节点操作只在 BoardView，GameLayer 只做“转交模型 → 同步视图 → 提示结果”**。GameModel 仍然不依赖 `cc`。
- 不要改动 `assets_items` / `assets_bundle` / `assets_level` 里的任何资源与 `.meta`（`assets_items.meta` 除外，见下文）。不要改动参考工程。
- 本阶段**不做**：真实订单/暂存篮/弹窗预制体、LoadingLayer→HomeLayer→LevelLayer 流程、拖拽缩放、遮挡判定、多边形命中、音效、飞行动画、结算。这些留给后续阶段，本阶段 UI 仍沿用现有的文字 Label + 按钮占位。

## 一、资源与配置文件准备

### 1. 复制原项目 config 资源包

从参考工程复制以下内容到本工程（保持目录结构与 `.meta` 原样，尤其是 `config.meta`，它带了 `"isBundle": true, "bundleName": "config", "priority": 1`）：

```
E:\cocos\Cocos Project\疯狂收杂物3_8_8ts\疯狂收杂物\assets\config
  └── json/
      ├── levelconfig.json      关卡总表（315 条）
      ├── itemtype.json         物品分类表（763 条）
      ├── itemeffect.json       物品效果表
      ├── albumphoto.json       相册配置
      └── level/level_<1..315>.json   单关配置（315 个）
→ 目标：e:\cocos\Cocos Project\杂物收集（复刻）\assets\config
以及 assets\config.meta 一并复制到 assets\config.meta
```

复制后在 Cocos 编辑器中确认 `assets/config` 目录被识别为 `config` Bundle（资源管理器里目录角标显示 Bundle）。

### 2. 对齐 assets_items 的 Bundle 元信息

本工程现有的 `assets/assets_items.meta` 只有 `"isBundle": true`，缺少原工程的 `bundleName`。把 `userData` 改为与原工程一致：

```json
"userData": {
  "isBundle": true,
  "bundleName": "assets_items",
  "priority": 1
}
```

同时核对 `assets_bundle.meta`、`assets_level.meta` 已与原工程一致（`isBundle: true` 且 `bundleName` 分别为 `assets_bundle`、`assets_level`）。

### 3. 原项目配置格式（本阶段必须原样读取）

**config/json/levelconfig.json**（数组）：

```json
{ "level": 1, "name": "我的书房", "theme": 1, "bg": 1, "end": null }
```

**config/json/itemtype.json**（数组）：

```json
{ "type": 422, "name": "杂志", "icon": "422-1" }
```

**config/json/level/level_1.json**：

```json
{
  "bgPosX": 0,
  "bg": "1",
  "levelName": "我的书房",
  "order": [
    { "type": 422, "count": 5 },
    { "type": 376, "count": 5 },
    { "type": 100, "count": 5 },
    { "type": 102, "count": 6 },
    { "type": 103, "count": 4 }
  ],
  "content": [
    { "id": "103-2", "x": -122, "y": -498, "scaleX": 1, "scaleY": 1, "angle": 0 }
  ]
}
```

约定（与原项目一致）：

- 物品 `id` 形如 `"103-2"`：短横线前的数字 `103` 是**分类编号**（对应 `order[].type` 与 `itemtype.json` 的 `type`），整个 `id` 是对应的物品预制体/贴图素材名。
- `content[].id` 允许重复（例如第 1 关 `100-3` 出现 2 次），每条记录代表棋盘上一件独立物品。
- `bg` 在单关文件里是字符串（如 `"1"`），对应 `assets_level/texture/gamebg/<bg>.jpg`；`levelconfig.json` 中同名条目的 `bg` 是数字。背景图宽 1220 或 1461，高 1560。
- `content` 中 `x/y` 为相对背景中心的内容坐标，`scaleX/scaleY` 缺省按 1，`angle` 缺省按 0。
- 原项目 `GameModel.startLevel` 中每关重置：`unlockedOrderSlots = 2`、`unlockedBasketSlots = 5`；本阶段以此作为 `activeOrderSlots = 2`、`basketCapacity = 5` 的默认值。

### 4. 素材覆盖情况（已核实，无需新增素材）

- `assets_level/texture/gamebg/1.jpg` ~ `315.jpg` 全部存在。
- 第 1~3 关所有物品 id 在 `assets_bundle` 或 `assets_items` 的 `prefab/type/`（或 `texture/type/`）中都能找到。
- 第 1 关 24 个不同 id 的物品预制体（`assets_bundle/prefab/type/103-2.prefab` 等）根节点上挂有原项目脚本 `Part3Item`（压缩 uuid `f1779jBMnBVcrm5SCe0EOSE`，即原脚本 uuid `f17798c1-3270-5572-b9b9-4827b410e484`），必须按下文“新增 Part3Item.ts”处理后才能正常实例化，否则出现 Missing Script。
- `assets_items/prefab/type/*.prefab`（4680 个）只含 `cc.*` 组件，不依赖原脚本。

### 5. 清理旧的自造关卡配置

删除 `assets/resources/levels/` 目录及其中 `level_1.json`、`level_2.json` 与对应 `.meta`（ConfigLoader 不再读取它们，避免两套格式混淆）。
`assets/resources/prefab/Item.prefab` 不再被使用，可保留不动；`resources` 下其他资源保留。

## 二、脚本改动与数据流

### 新增 `assets/scripts/AssetsManager.ts`

单例资源管理器，参考原项目 `scripts/core/AssetsManager.ts` 精简（不含进度 UI、不含远程加载）：

```ts
export class AssetsManager {
    public static get instance(): AssetsManager;
    public loadBundle(name: string): Promise<AssetManager.Bundle>; // 先查缓存 / assetManager.getBundle，再 assetManager.loadBundle，并缓存
    public getBundle(name: string): AssetManager.Bundle | null;
    public loadAsset<T extends Asset>(bundleName: string, path: string, type: new (...args: any[]) => T): Promise<T>;
    public loadPrefab(bundleName: string, path: string): Promise<Prefab>;
    public loadSpriteFrame(bundleName: string, path: string): Promise<SpriteFrame>;
    // loadSpriteFrame 内部路径：path 已以 '/spriteFrame' 结尾则原样使用，否则拼接 `${path}/spriteFrame`
}
```

加载失败时 reject 带 `bundle:path` 信息的 Error，便于定位。

### 新增 `assets/scripts/Part3Item.ts`（最小实现）

用途：让原项目物品预制体上挂着的 `Part3Item` 组件在新工程中有对应脚本，不出现脚本丢失。

- **必须从参考工程复制 `Part3Item.ts.meta`**（保留 uuid `f17798c1-3270-5572-b9b9-4827b410e484`），否则预制体按 uuid 找不到脚本。
- 最小实现只需：
  - `@ccclass('Part3Item')`、继承 `Component`；
  - `@property(Sprite) public itemSprite: Sprite | null = null;`
  - `public itemData: ContentConfig | null = null;`
  - `public collected = false;`
  - `public init(data: ContentConfig): void`：记录 `itemData`，`collected = false`，`node.active = true`，`node.setPosition(data.x, data.y, 0)`，`node.setScale(data.scaleX ?? 1, data.scaleY ?? 1, 1)`，`node.angle = data.angle ?? 0`；若 `itemSprite` 为空则取自身或子节点的 `Sprite`。
- 原项目里的 `hitTest`、`getWorldRect`、`setBlocked`、`playBlockedShake`、`PolygonHitUtil` 等本阶段**不实现**，留到后续阶段。

### 修改 `assets/scripts/ConfigLoader.ts`

职责：只负责从 `config` Bundle 读取配置并转换成现有模型/视图可直接消费的 `LevelConfig`，不持有本局状态。

对外类型（保持与现有 `GameModel`/`GameLayer` 对接字段一致）：

```ts
export interface OrderConfig { type: string; count: number; }
export interface ContentConfig {
    instanceId: string; // `${原始 id}#${在 content 中的下标}`，如 "103-2#0"、"100-3#6"、"100-3#7"，保证关内唯一
    type: string;       // 原始 id 短横线前的分类编号字符串，如 "103"
    assetId: string;    // 原始 id，如 "103-2"
    x: number;
    y: number;
    scaleX?: number;
    scaleY?: number;
    angle?: number;
}
export interface LevelConfig {
    levelId: number;
    levelName: string;
    theme: number;
    bg: string;
    bgPosX: number;
    activeOrderSlots: number; // 固定 2
    basketCapacity: number;   // 固定 5
    orders: OrderConfig[];    // type 转为字符串：原 422 → "422"
    content: ContentConfig[];
}
```

对外静态接口：

```ts
export class ConfigLoader {
    public static readonly DEFAULT_ORDER_SLOTS = 2;
    public static readonly DEFAULT_BASKET_SLOTS = 5;

    // 加载 config/json/levelconfig、itemtype、itemeffect、albumphoto；重复调用不重复加载
    public static async loadAll(): Promise<void>;

    // 读取 config/json/level/level_<levelId> 并转换；内部会自动确保 loadAll 已执行
    public static async loadLevel(levelId: number): Promise<LevelConfig>;

    // 按分类编号取中文名；找不到时返回 `物品#${type}`
    public static getItemTypeName(type: string | number): string;

    public static getLevelSummary(levelId: number): LevelSummaryConfig | undefined;
}
```

实现约定：

1. 全部通过 `AssetsManager.instance` 从 `config` Bundle 以 `JsonAsset` 加载：`json/levelconfig`、`json/itemtype`、`json/itemeffect`、`json/albumphoto`、`json/level/level_${levelId}`。
2. `loadLevel` 行为：
   - 若 `levelconfig.json` 中不存在该 `levelId`，reject 带关卡编号与路径的错误：`[ConfigLoader] 找不到关卡配置 levelId=${levelId}，路径 config:json/level/level_${levelId}`；
   - Bundle 加载返回空或 JSON 缺少 `order`/`content` 数组时，reject 带 `levelId` 与路径的格式错误；
   - `levelName` 取单关 JSON 的 `levelName`，缺失时回退 `levelconfig` 的 `name`；
   - `bg = String(raw.bg ?? summary.bg ?? 1)`；`bgPosX = raw.bgPosX || 0`；`theme = summary?.theme ?? 0`；
   - `orders`：`{ type: String(item.type), count: item.count }`；
   - `content`：按原顺序生成 `instanceId = \`${raw.id}#${index}\``、`type = raw.id.split('-')[0]`、`assetId = raw.id`，保留 `x/y/scaleX/scaleY/angle`；
   - 每次调用返回全新的配置对象（订单/物品数组和物品对象均为新对象），修改返回值不得污染缓存或二次调用结果。
3. 保持 `ConfigLoader` 不依赖任何节点/UI。

### 修改 `assets/scripts/BoardView.ts`

职责仍是“只摆放与上报点击”，但数据源从占位预制体换成真实资源。删除占位绘制（`Graphics` 圆角方块、`label` 文本、`TYPE_COLORS`、`ITEM_SIZE`、`init(prefab)`）。

对外接口：

```ts
export class BoardView extends Component {
    public onItemClick: ((instanceId: string) => void) | null = null;
    public buildBoard(level: LevelConfig): Promise<void>; // 异步加载背景与物品
    public removeItem(instanceId: string): boolean;        // 保持第二阶段语义
}
```

实现约定：

1. **舞台节点结构**（首次 `buildBoard` 时创建或在 `onLoad` 创建，后续复用）：
   - `Board`（本组件所在节点，尺寸 720×1560）
     - `Stage`（子节点，承载背景与物品，统一缩放与平移）
       - `Bg`（`Sprite`，带 `UITransform`）
       - `Items`（普通容器节点，所有物品节点挂在这里）
   - 每次 `buildBoard`：先清空并销毁 `Items` 下所有旧物品节点、解绑点击回调；重建/复用 `Bg`；旧关卡物品不残留。
2. **整体缩放（本阶段临时展示方案）**：读取背景 `SpriteFrame` 的原始宽高（`originalSize` 或 `rect`），令 `scale = Math.min(720 / bgW, 1560 / bgH)`（第 1 关 1220×1560 → 约 0.590），对 `Stage` 设置等比缩放并居中；背景 `Bg` 与物品坐标都在同一 `Stage` 坐标系内，物品节点的位置/缩放/角度仍严格等于配置值。目标：不拖拽也能看到整张原版背景与全部物品（原项目的拖拽/缩放/遮挡留到后续阶段）。
3. **背景加载**：按顺序尝试：
   1. `assets_level` 的 `texture/gamebg/${level.bg}`；
   2. `assets_bundle` 的 `texture/bg/bg_${level.bg}`；
   3. `resources` 的 `texture/bg_start1`（已有）。
   成功则设置到 `Bg` 的 `Sprite.spriteFrame`；全部失败仅 `console.warn('[BoardView] 背景加载失败：...')`，不抛错、不阻塞物品显示。
4. **物品节点创建**（每件物品独立实例，按 `content` 顺序添加，后者在上层且 `setSiblingIndex(i)`）：
   - 按顺序尝试加载预制体：`assets_bundle` → `assets_items` 的 `prefab/type/${assetId}.prefab`；
   - 预制体都失败时回退：`assets_bundle` → `assets_items` 的 `texture/type/${assetId}` SpriteFrame，新建节点 + `UITransform`（尺寸 `sf.originalSize`）+ `Sprite`；
   - 仍失败：`console.warn('[BoardView] 缺少物品资源：${assetId}')` 并跳过该物品（不要用占位方块代替）；
   - 实例化后：`node.name = entry.instanceId`（必须用 instanceId，同一 id 可有多件）；`node.layer = Layers.Enum.UI_2D`；`node.setPosition(entry.x, entry.y, 0)`；`node.setScale(entry.scaleX ?? 1, entry.scaleY ?? 1, 1)`；`node.angle = entry.angle ?? 0`；
   - 若实例化节点本身挂有 `Part3Item` 组件，调用 `comp.init(entry)`（它也会设置位置/缩放/角度，结果一致）；
   - **点击命中**：原项目 `assets_bundle` 的物品预制体根节点 `UITransform` 没有写 `_contentSize`，只有子节点 `img` 带了真实尺寸。为保证根节点可被点击，实例化后找到子树中第一个 `contentSize.width > 0 && height > 0` 的 `UITransform`，把它的宽高同步到物品根节点的 `UITransform`（如果根节点没有 `UITransform` 则添加）；然后沿用第二阶段做法，在物品根节点监听 `Node.EventType.TOUCH_END`，触发 `this.onItemClick?.(instanceId)`；并记录回调以便 `removeItem`/重建时 `off`。
   - 加载过程中（`await` 期间）组件被销毁或已开始新一轮 `buildBoard`（用自增序号令牌如 `buildToken` 判断），必须放弃旧结果，避免旧关卡资源覆盖新关卡。
5. `removeItem(instanceId)`：在 `Items` 容器中按节点名查找，解绑监听、`removeChild` + `destroy`，返回是否找到。

### 修改 `assets/scripts/GameLayer.ts`

保留现有界面布局与第二阶段的点击/状态逻辑，改动点：

1. `start()`：
   - 不再加载 `resources/prefab/Item`，不再调用 `boardView.init(...)`；
   - 先 `await ConfigLoader.loadAll()`，再 `await this.enterLevel(1)`；
   - 初始化失败仍显示 `初始化失败：...` 并 `console.error`。
2. `enterLevel(levelId)`：
   - `const config = await ConfigLoader.loadLevel(levelId)`（错误处理与 `token` 过期丢弃逻辑保持现状，错误文案仍为 `关卡加载失败（levelId=${levelId}）：...`）；
   - `_model.initLevel(config)` → `_refreshLevelUI()` → `await this._boardView.buildBoard(config)`；
   - `await` 之后再次检查 `token !== this._enterToken` 或 `!this.isValid`，过期则丢弃；成功状态回到空字符串。
3. 删除硬编码的 `ITEM_NAMES`（pencil/candy 等），所有分类名改用 `ConfigLoader.getItemTypeName(type)`：
   - 订单标签：`当前订单：${激活订单.map(o => `${getItemTypeName(o.type)} ${o.collectedCount}/${o.targetCount}`).join('  |  ')}`；
   - 状态提示沿用第二阶段文案：`已交付：{中文名}`、`已暂存：{中文名}（{已用}/{容量}）`、`订单完成：{中文名…}`、`通关成功！`、`暂存篮已满，挑战失败`。
4. 暂存篮槽位布局适配 5 个及以上容量：槽宽改为按可用宽度动态计算（总可用宽度 680，槽间距 12，`slotWidth = Math.min(160, Math.floor((680 - (capacity - 1) * 12) / capacity))`），高度 80；槽内文本显示该暂存物品的分类中文名（`getItemTypeName(item.type)`），空槽显示 `空`。标题仍为 `暂存篮：${已用}/${容量}`。
5. 两个测试按钮保持 `第 1 关`、`第 2 关`（布局不变），切关后旧物品、旧背景、旧订单/篮子全部刷新重置；未配置关卡（如 `enterLevel(99)`）仍显示可定位错误且不影响当前画面。

### GameModel.ts

本阶段**不需要修改**。`LevelConfig` 归一化后仍满足其现有字段约定（`orders[].type` 为字符串、`content[].type/assetId/instanceId` 齐全、`activeOrderSlots`、`basketCapacity`）。

## 三、测试基础设施与新增测试

### 测试替身与工具（`assets/Test/mocks/cc.mjs`、`assets/Test/helpers.ts`）

现有替身只模拟了 `resources.load`。本阶段需补充：

1. 导出 `assetManager` 替身与 `Sprite`、`SpriteFrame`、`AssetManager`、`EventTouch`（如需）等类：
   - `assetManager.getBundle(name)`、`assetManager.loadBundle(name, cb)` 由测试通过 `getMock().setBundleHandler(...)` 控制；`loadBundle` 也走微任务回调模拟异步；
   - Bundle 替身提供 `load(path, type, cb)` 方法，记录所有 `{ bundle, path, type }` 请求，便于断言加载路径；
   - 新增 `Sprite` 组件（属性 `spriteFrame`、`color`）、`SpriteFrame` 类（带 `originalSize = { width, height }`）、`Prefab`、`JsonAsset` 已有。
   - 现有 `Node`/`UITransform`/`Graphics`/`Label`/`Button`/`Node.EventType` 保持。
2. `helpers.ts`：
   - `readLevelJson(levelId)` 改为读取真实文件 `assets/config/json/level/level_<id>.json`；
   - 新增 `readConfigJson(relPath)`（读取 `assets/config/json/...`，如 `levelconfig.json`、`itemtype.json`）；
   - 新增 `installDefaultBundleLoader()`：`config` Bundle 按请求路径返回真实 config JSON；`assets_level` 返回 `SpriteFrame`（如 bg `1` 为 1220×1560）；`assets_bundle` / `assets_items` 返回模拟 `Prefab`（或按需要返回某些 `SpriteFrame`）；并暴露 `bundleCalls()` 记录请求顺序。
   - 保留第二阶段的 `makeItemPrefab` 等不再需要的工具可清理，但规则测试要能继续跑。

### 新增/改写测试用例

**ConfigLoader.test.ts（重写）**
1. `loadAll()` 从 `config` Bundle 依次加载 `json/levelconfig`、`json/itemtype`、`json/itemeffect`、`json/albumphoto`，重复调用不会重复请求。
2. `loadLevel(1)` 归一化正确：`levelId=1`、`levelName='我的书房'`、`theme=1`、`bg='1'`、`bgPosX=0`、`activeOrderSlots=2`、`basketCapacity=5`；5 条订单 `type` 为字符串 `'422','376','100','102','103'`，数量 `5,5,5,6,4`；`content` 25 条。
3. 内容映射规则：`content[0]` 为 `instanceId='103-2#0'`、`type='103'`、`assetId='103-2'`、`x=-122,y=-498,scaleX=1,scaleY=1,angle=0`；重复素材 `100-3` 生成两个不同 `instanceId`（如 `100-3#6`、`100-3#7`）且都指向 `assetId='100-3'`、`type='100'`。
4. `loadLevel(2)`：`levelName='谁的房间'`、`bg='2'`、8 条订单、39 条物品；按 `type` 统计场景数量可满足每个订单 `count`。
5. 每次调用返回独立对象：修改第一次返回的订单计数/物品坐标/数组，不影响第二次调用结果。
6. `loadLevel(99)` reject，错误信息包含 `levelId=99` 与 `config:json/level/level_99`。
7. 配置 JSON 缺少 `order`/`content` 或为空时按格式错误 reject 并带 `levelId` 与路径。
8. `getItemTypeName('422') === '杂志'`、`getItemTypeName(100) === '零食'`，未登记类型返回 `物品#99999`。

**BoardView.test.ts（改写）**
1. `buildBoard` 先请求 `assets_level` 的 `texture/gamebg/1`（SpriteFrame），把 SpriteFrame 设到背景 `Sprite`；拿不到时按 `assets_bundle:texture/bg/bg_1` → `resources:texture/bg_start1` 回退，并有告警。
2. 真实第 1 关配置生成 25 个物品节点（`Items` 子节点数 25），节点名为 `instanceId`，坐标/缩放/角度/层级与配置一致，顺序与配置一致；重复素材生成两个独立实例。
3. 加载顺序：第 1 关物品优先从 `assets_bundle:prefab/type/<assetId>` 取；`assets_bundle` 缺失时回退 `assets_items:prefab/type/<assetId>`；两者都缺失时回退 `texture/type/<assetId>` 的 SpriteFrame 建 Sprite 节点；仍缺失则跳过并 `console.warn`，不生成占位方块、不抛错。
4. 物品根节点 `UITransform` 尺寸被同步为真实图片尺寸（>0），点击节点触发 `onItemClick(instanceId)`。
5. 重建（切关）销毁旧物品节点并移除旧监听，旧节点点击不再回调；`removeItem` 移除并销毁指定 `instanceId` 节点，重复移除返回 `false`。
6. 并发保护：连续两次 `buildBoard`（第一次加载未完成即发起第二次）时，最终画面只保留第二次的物品，旧结果被丢弃。

**GameLayer.test.ts（改写/保留规则覆盖）**
1. 启动：加载 `config` Bundle 后进入第 1 关；标题 `第 1 关：我的书房`；订单 `当前订单：杂志 0/5  |  照片 0/5`；暂存篮 `暂存篮：0/5`、5 个空槽；棋盘 25 个物品。
2. 点击第 1 关某件 `422-*` 杂志（如 `boardNode.getChildByName('422-1#…')` 上触发 `TOUCH_END`）：订单变为 `杂志 1/5`，状态 `已交付：杂志`，该节点被销毁。
3. 点击当前激活订单之外的分类（如 `103-*` 衣物）：进暂存篮，标题 `暂存篮：1/5`，对应槽位文本为 `衣物`，状态 `已暂存：衣物（1/5）`。
4. 切到第 2 关：标题 `第 2 关：谁的房间`，订单 `当前订单：蒸笼 0/4  |  电子产品 0/4`，暂存篮 `暂存篮：0/5`，棋盘 39 个物品；旧节点全部销毁；切回第 1 关恢复初始。
5. 进入不存在关卡（99）：显示可定位错误且当前第 1 关画面不变，随后仍可正常切关。
6. 保留第二阶段的规则测试：用自定义小关卡（`installDefaultBundleLoader` 中为 `json/level/level_90` 返回原项目格式的小 JSON，如订单 `[{type:1,count:1},{type:2,count:1}]`、内容 `[{id:'1-1',...},{id:'2-1',...},{id:'3-1',...}]`）验证：订单完成补位 + 暂存篮自动抵扣 + 通关 `通关成功！`；篮满判负 `暂存篮已满，挑战失败`；胜/负后点击无效；加载竞态保护；`ConfigLoader.loadAll` 失败时 `初始化失败` 提示。
7. 所有分类名来自 `itemtype.json`，状态提示不再出现 `pencil/candy` 等旧占位名。

**GameModel.test.ts**

规则测试保持原样通过（改用真实或自定义归一化配置数据）；可补充一条：使用 `ConfigLoader.loadLevel(1)` 归一化结果初始化模型后，订单队列长度 5、`currentOrder.type === '422'`、`boardItems.length === 25` 且 `instanceId` 唯一（需要 mock 环境，或直接以 `readLevelJson(1)` 手工按归一化规则构造，二选一，避免重复测 ConfigLoader）。

## 四、运行验收

1. 资源导入：复制 `config` 包并修正 `assets_items.meta` 后打开 Cocos Creator，等待导入完成；控制台无 Missing Script / 资源加载报错。
2. 主场景预览（第 1 关）：
   - 画面出现“我的书房”真实背景（整图等比完整显示在竖屏舞台中），上面摆放 25 件真实物品（杂志、照片、零食、电子产品、衣物），位置与重叠关系与原配置一致；
   - 标题 `第 1 关：我的书房`，订单行 `当前订单：杂志 0/5  |  照片 0/5`，暂存篮 `暂存篮：0/5` 且有 5 个槽；
   - 点击一件杂志：该物品消失、订单 `杂志 1/5`、提示 `已交付：杂志`；点击一件衣物（非激活订单分类）：进暂存篮、槽位显示 `衣物`；点击够 5 件杂志后订单完成并出现下一条激活订单，暂存篮中若有匹配物品会自动抵扣。
3. 点击 `第 2 关`：背景切换为 `2.jpg`，出现 39 件物品，标题 `第 2 关：谁的房间`，订单 `蒸笼 0/4  |  电子产品 0/4`；再点 `第 1 关` 能回到初始状态，无旧节点残留。
4. 控制台无 `[BoardView] 缺少物品资源` / `背景加载失败` 告警；`bundle.load` 路径可在日志或测试中核对为 `config:json/level/level_1`、`assets_level:texture/gamebg/1`、`assets_bundle:prefab/type/103-2` 等。
5. 工程根目录执行 `npm test`：全部测试通过，无失败、无跳过。
6. 抽查配置不变量（可写脚本或人工）：第 1~3 关每个订单 `type` 在 `itemtype.json` 中有名字，且 `content` 中按 id 前缀统计的各类数量 ≥ 订单 `count`。

## 五、交付记录

完成后按以下格式记录，区分“代码检查”“自动化测试”与“编辑器实际运行”：

- 资源变更：复制了哪些目录/文件，`assets_items.meta` 修改内容；是否删除 `assets/resources/levels`。
- 修改/新增脚本清单与各自改动要点。
- `npm test` 命令与结果统计（tests / pass / fail）。
- 逐项对照“运行验收”记录实际看到的结果；无法在编辑器中验证的项明确标为“未验证（仅自动化测试覆盖）”。
- 与原项目的差异说明（本阶段已知差异：无拖拽/缩放/遮挡/多边形命中；无真实订单/篮子 UI；关卡切换仍用测试按钮），以及与本施工文档的偏差（若无写“无偏差”）。
