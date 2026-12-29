# 第七阶段 AI 执行文档：原版玩法主界面与槽位系统

## 交付目标

前六个阶段已经把配置、美术、界面框架、存档体力、外围弹窗、引导与 GM 全部复刻完成，剩余的**最大差异就是玩法页仍是代码构建的占位界面**。本阶段做“玩法表现层升级”的第一部分：换回原版玩法主界面与槽位系统。

1. **换用原版玩法主界面**：放弃第六阶段及之前代码拼装的 `GameLayer.ts` UI，改为 1:1 绑定工程里已有的原版 `assets_bundle/prefab/layer/GameLayer.prefab`（挂载原版 `GameLayer` 脚本 uuid `0ef2bbec-0591-58cd-86d4-f3f1d1e25cd7`）；`Root` 不再注册 GameLayer 代码工厂，由 `LayerManager` 按 `GameUIConfig` 直接加载该预制体。
2. **原版订单槽 / 暂存篮**：新增 `Part1Item`、`Part2Item`（绑定 `assets_bundle/prefab/item/Part1Item.prefab`、`Part2Item.prefab`），显示真实分类图标、中文名、`已收集/目标` 进度、订单磁铁按钮、锁定广告位；3 个订单槽默认解锁 2 个、7 个暂存篮槽默认解锁 5 个。
3. **GameModel 升级为原版槽位模型**：待补位订单队列 + 3 个激活订单槽 + 可解锁订单/暂存槽 + 暂存篮、订单磁铁（`fillOrderFull`）、复活退回、填满暂存篮即失败（原版规则）、事件驱动（`ORDER_COMPLETED`、`BASKET_FULL`、`LEVEL_REVIVE` 等）。
4. **原版点击→结算演出链路**：物品点击后从棋盘取下并沿 `ProjectileUtil.flyBezier` 抛物线飞向订单卡或暂存篮槽；订单卡补齐后播放完成动画、自动补位、暂存篮自动抵扣、连续完成；暂存篮达到 `已解锁容量 - 1` 时弹 `FillBasketTipPopup`；使用 `itemeffect.json` 对应音效。
5. **保持既有外围系统契约不变**：`GameLayer.current` 及其被弹窗/GM 调用的方法（`setPaused / getStarTimes / getCurrentLevel / reviveFromFail / clearBasketToBoard / restartLevel / debugInstantWin / enterLevel`）保留；结算弹窗 `WinPopup`、`FailPopup`、`SetPopup`、`FillBasketTipPopup`、`GMLayer`、引导 `Guide`、第二关提示、`AnalyticsMock` 埋点、存档/体力/相册流程全部继续工作。
6. **本阶段不改棋盘交互细节**：`BoardView` 内部仍沿用“整图等比 contain 显示 + 物品节点直接点击”的实现，只把对外接口改成原版 `GameLayer` 需要的形状（`Part3Item` 列表、`setOnItemClickListener`、`removeItem(item)`、`returnItemsToBoard(items)`、`contentRoot/bgSprite/itemsContainer`）。原版拖拽、双指缩放、鼠标滚轮、遮挡判定、多边形精确点击留给**第八阶段**。

完成标准：主场景预览第 1、2 关时，画面与原项目玩法页一致（真实订单卡/暂存篮/物品/飞行动画）；解锁广告、订单磁铁、复活、重开、设置、结算、引导全部可用；`npm test` 全部通过。

## 给执行 AI 的说明

- 工作目录：`e:\cocos\Cocos Project\杂物收集（复刻）`；测试在根 `Test/`，根目录 `npm test`。
- 参考工程（只读参考，禁止改动）：`E:\cocos\Cocos Project\疯狂收杂物3_8_8ts\疯狂收杂物`。
- 原项目玩法相关脚本可直接参考/移植：`scripts/layers/GameLayer.ts`、`scripts/game/GameModel.ts`、`scripts/game/Part1Item.ts`、`scripts/game/Part2Item.ts`、`scripts/game/ProjectileUtil.ts`、`scripts/game/BoardView.ts`（本阶段只参考其接口与建节点逻辑，交互逻辑留阶段八）。
- 保持分层：规则只在 GameModel（纯 TS、不依赖 `cc`，允许依赖 `EventManager / UserData / ConfigLoader` 与原项目一致）；节点操作只在 BoardView / Part1Item / Part2Item / 弹窗；`GameLayer` 只协调流程与演出。
- **不要修改任何预制体**；`assets_bundle/prefab/layer/GameLayer.prefab`、`prefab/item/Part1Item.prefab`、`Part2Item.prefab` 均已存在且已核对脚本绑定关系。
- 不修改第五、六阶段已完成的外围脚本的对外接口（popups / GM / Album / Home / Level / Loading）。如个别处因 `GameLayer` 接口保持而无需改动，就不要动。

## 一、脚本与 `.meta` 处理

| 文件 | 处理方式 | `.meta` / uuid 要求 |
|---|---|---|
| `assets/scripts/layers/GameLayer.ts` | **重写**为绑定原版 `GameLayer.prefab` 的实现（以参考工程 `layers/GameLayer.ts` 为蓝本适配本工程，见第四、五节） | **用参考工程的 `GameLayer.ts.meta` 替换现有 meta**（uuid `0ef2bbec-0591-58cd-86d4-f3f1d1e25cd7`；原版预制体根节点脚本类型 `0ef2bvsBZFYzYbU8/HR4lzX` 依赖它） |
| `assets/scripts/game/GameModel.ts` | **重写**为槽位模型（见第二节） | 保留现有 meta（无预制体引用） |
| `assets/scripts/game/Part1Item.ts` | **新增**，移植参考工程 `game/Part1Item.ts` 并适配本工程 API | **复制参考工程 `Part1Item.ts.meta`**（uuid `752702bf-85d2-5581-961b-7288c062276a`，`Part1Item.prefab` 内嵌组件 `75270K/hdJVgZYbcojAYidq`） |
| `assets/scripts/game/Part2Item.ts` | **新增**，移植参考工程 `game/Part2Item.ts` 并适配本工程 API | **复制参考工程 `Part2Item.ts.meta`**（uuid `adf6d775-cbd8-5aae-aaf6-43d175b37654`，`Part2Item.prefab` 内嵌组件 `adf6dd1y9harqr2Q9F1s3ZU`） |
| `assets/scripts/game/ProjectileUtil.ts` | **新增**，照参考工程原样 | 复制参考 `.meta`（uuid `0bf53612-7339-5a7e-8281-f37979367471`） |
| `assets/scripts/game/Part3Item.ts` | **小改**：保留现有 meta（uuid `f17798c1-3270-5572-b9b9-4827b410e484` 不能变），扩展 `itemData` 为 `ContentConfig`、完整 `init(data)`（见第三节） | 保持现有 meta |
| `assets/scripts/game/BoardView.ts` | **改造对外接口与物品管理**（内部暂不实现拖拽缩放/遮挡/多边形，见第三节） | 保持现有 meta |
| `assets/scripts/core/ConfigLoader.ts` | 新增两个静态查询方法（见下） | 保持现有 meta |
| `assets/scripts/core/Root.ts` | 移除 GameLayer 工厂注册与 import（其余不变） | 保持现有 meta |

`ConfigLoader` 新增：

```ts
/** 按分类编号取 itemtype 配置（含 name / icon）；找不到返回 undefined */
public static getItemType(type: string | number): ItemTypeConfig | undefined;

/** 按物品素材 id（如 "103-2"）取 itemeffect.json 中的效果编号；找不到返回 undefined */
public static getItemEffect(id: string): number | undefined;
```

（`loadAll` 时把 `itemEffects` 同时建成 `Map<string, number>`，或直接数组查找；返回副本或只读对象均可。）

## 二、GameModel 槽位模型（纯 TS，重写）

以参考工程 `game/GameModel.ts` 的结构为准，把数据源从原版 `LevelDetailData` / `ConfigLoader.instance` 换成第三阶段已归一化的 `LevelConfig`（`type` 为字符串如 `"422"`，`content[].assetId` 为素材 id 如 `"103-2"`，`instanceId` 关内唯一）。**不要依赖 `cc`**；允许依赖 `EventManager`、`UserData`、`ConfigLoader`。

### 类型

```ts
export type GameStatus = 'idle' | 'playing' | 'win' | 'fail';

export interface ActiveOrderState {
    type: string;          // 分类编号字符串，如 "422"
    targetCount: number;
    collectedCount: number;
    completed: boolean;
}
export type OrderState = ActiveOrderState; // 兼容旧命名（Part1Item 可用任一）

export interface BasketSlotItem {
    instanceId: string;
    type: string;
    assetId: string;       // 原素材 id，如 "103-2"
}

export interface BoardItemState {
    instanceId: string;
    type: string;
    assetId: string;
}

export interface SceneClickResult {
    target: 'order' | 'basket' | 'blocked' | 'invalid';
    slotIndex: number;     // order=订单槽下标(0..2)；basket=暂存槽下标(0..6)；其它 -1
}
```

### 字段

```ts
public static readonly MAX_BASKET_SLOTS = 7;
public static readonly MAX_ACTIVE_ORDERS = 3;

public levelId = 0;
public levelName = '';
public levelConfig: LevelConfig | null = null;
public status: GameStatus = 'idle';

public allOrders: OrderConfig[] = [];                    // 本关全部订单（原始顺序）
public nextOrderIndex = 0;
public activeOrders: (ActiveOrderState | null)[] = [null, null, null]; // 固定 3 个槽
public unlockedOrderSlots = 2;

public basketItems: BasketSlotItem[] = [];
public unlockedBasketSlots = 5;

public boardItems: BoardItemState[] = [];                // 棋盘剩余物品（按配置顺序）
public remainingSceneItems = 0;

public elapsedSeconds = 0;
public threeStarTime = 90;
public twoStarTime = 150;
public isPaused = false;
public isSettled = false;
public reviveCount = 0;
```

### 方法（行为必须与下文一致）

**`initLevel(config: LevelConfig): void`**（同步，取代原 `startLevel` 的加载职责；配置由 GameLayer 用 `ConfigLoader.loadLevel` 先读好传入）
- 写入 `levelId / levelName / levelConfig`；
- `allOrders = (config.orders || []).map(o => ({ type: o.type, count: o.count }))`；`nextOrderIndex = 0`；
- `activeOrders = [null, null, null]`；`unlockedOrderSlots = 2`；`unlockedBasketSlots = 5`；
- `basketItems = []`；`boardItems = (config.content || []).map(...)`；`remainingSceneItems = boardItems.length`；
- `threeStarTime = Math.max(90, Math.round(n * 2.2))`；`twoStarTime = Math.max(150, Math.round(n * 3.5))`（`n = boardItems.length`）；
- `elapsedSeconds = 0`、`isPaused = false`、`isSettled = false`、`reviveCount = 0`、`status = 'playing'`；
- 调用 `fillOrderSlot(0)`、`fillOrderSlot(1)` 填充初始 2 个订单槽；
- `EventManager.instance.emit(GameEvent.LEVEL_INIT_DONE, this)`。

**`tick(dt: number): void`**：`status === 'playing' && !isPaused && !isSettled && dt > 0` 时 `elapsedSeconds += dt`。

**`calculateStars(): number`**：`<= threeStarTime` → 3；`<= twoStarTime` → 2；否则 1。

**`fillOrderSlot(slotIndex: number): ActiveOrderState | null`**
- `nextOrderIndex >= allOrders.length` → `activeOrders[slotIndex] = null` 返回 null；
- 否则取 `allOrders[nextOrderIndex++]`，生成 `{ type, targetCount: count, collectedCount: 0, completed: false }` 放入该槽并返回。

**`findMatchingOrderSlot(type: string): number`**：遍历 `activeOrders`，找第一个非空、未完成、`type` 相同且 `collectedCount < targetCount` 的槽下标；找不到返回 -1。

**`handleSceneItemClick(item: { instanceId: string }): SceneClickResult`**
- 若 `status !== 'playing' || isPaused || isSettled` → `{ target: 'invalid', slotIndex: -1 }`，不改任何数据；
- 在 `boardItems` 中按 `instanceId` 查找，找不到 → `invalid`；
- 找到后先从 `boardItems` 移除并 `remainingSceneItems = Math.max(0, remainingSceneItems - 1)`；
- 若匹配订单槽（`findMatchingOrderSlot(item.type)`）：
  - `slot = activeOrders[idx]!`；`slot.collectedCount++`；
  - `emit(GameEvent.ITEM_COLLECTED_TO_ORDER, idx, slot, item)`；
  - 若 `collectedCount >= targetCount`：`slot.completed = true`；`emit(GameEvent.ORDER_COMPLETED, idx, slot)`；
  - 返回 `{ target: 'order', slotIndex: idx }`。（**不要在这里自动补位**，补位由 GameLayer 在订单完成动画结束后调用 `fillOrderSlot` + `flushBasketForOrder`，与原项目一致。）
- 否则放入暂存篮：
  - 若 `basketItems.length >= unlockedBasketSlots`（仅容量 0 等异常场景会到此）→ 把物品放回 `boardItems` 末尾并恢复 `remainingSceneItems`，返回 `{ target: 'blocked', slotIndex: -1 }`；
  - 否则 push `{ instanceId, type, assetId }`；`emit(GameEvent.ITEM_ADDED_TO_BASKET, idx, item)`；
  - **若 push 后 `basketItems.length >= unlockedBasketSlots`** → `emit(GameEvent.BASKET_FULL)`（原版规则：**放满最后一个已解锁暂存槽即失败**，由 GameLayer 监听后 `settleFail` + 弹 `FailPopup`；不再是“再点一次才失败”）；
  - 返回 `{ target: 'basket', slotIndex: idx }`。

**`flushBasketForOrder(slotIndex: number): BasketSlotItem[]`**
- `slot = activeOrders[slotIndex]`；无或已完成返回 `[]`；
- 遍历 `basketItems`：`type` 匹配且 `slot.collectedCount < targetCount` 时 `collectedCount++`、加入 `matched`，否则保留；
- `basketItems = remaining`；若 `matched.length > 0 && collectedCount >= targetCount`：`slot.completed = true`；`emit(GameEvent.ORDER_COMPLETED, slotIndex, slot)`；
- 返回 `matched`。
- 注意：本方法可能再次触发 `ORDER_COMPLETED`，GameLayer 的完成动画处理会链式继续补位/抵扣，这是原版“连续完成”的实现方式。

**`unlockOrderSlot(): boolean`**：`unlockedOrderSlots >= MAX_ACTIVE_ORDERS` 返回 false；`unlockedOrderSlots++`；`next = fillOrderSlot(新槽下标)`；若 `next` 存在则 `flushBasketForOrder(新槽下标)`；返回 true。

**`unlockBasketSlot(): boolean`**：`unlockedBasketSlots >= MAX_BASKET_SLOTS` 返回 false；`unlockedBasketSlots++`；返回 true。

**`fillOrderFull(slotIndex: number): { type: string; needFromScene: number } | null`**（订单磁铁）
- 槽无效或已完成返回 null；
- `need = max(0, targetCount - collectedCount)`，`need <= 0` 返回 null；
- 先从 `basketItems` 中按顺序扣除同 `type` 的物品（每次 `collectedCount++`、`need--`），剩余保留回 `basketItems`；
- `needFromScene = need`；`collectedCount = targetCount`；`completed = true`；`remainingSceneItems = max(0, remainingSceneItems - needFromScene)`；
- `emit(GameEvent.ORDER_COMPLETED, slotIndex, ord)`；返回 `{ type: ord.type, needFromScene }`。
- 场景侧与 `boardItems` 中对应类型的移除由 GameLayer 完成（见第四节）。

**`isAllOrdersCompleted(): boolean`**：`nextOrderIndex >= allOrders.length && activeOrders.every(o => o === null || o.completed)`。

**`settleWin(): number`**
- `isSettled` 为 true 返回 0；否则 `isSettled = true; status = 'win'`；
- `stars = calculateStars()`；`UserData.instance.recordLevelWin(levelId, stars, Math.floor(elapsedSeconds))`；
- `photo = ConfigLoader.albumPhotos.find(p => p.level === levelId)`；存在则 `UserData.instance.unlockPhoto(photo.photoId)`；
- `emit(GameEvent.LEVEL_WIN, levelId, stars, elapsedSeconds)`；返回 `stars`。

**`settleFail(reason: string): void`**：已结算则返回；`isSettled = true; status = 'fail'`；`emit(GameEvent.LEVEL_FAIL, reason)`。

**`revive(): BasketSlotItem[]`**
- 仅 `status === 'fail'` 时生效，否则返回 `[]`；
- `isSettled = false; status = 'playing'; reviveCount++`；
- `returned = [...basketItems]; basketItems = []`；`remainingSceneItems += returned.length`；
- 把 `returned` 逐项追加回 `boardItems`（`{ instanceId, type, assetId }`，视为上层）；
- `emit(GameEvent.BASKET_CLEARED)`；`emit(GameEvent.LEVEL_REVIVE, returned)`；返回 `returned`。

**`clearBasketToBoard(): BasketSlotItem[]`**（供 `FillBasketTipPopup`“清空暂存篮”）
- 仅 `status === 'playing' && !isSettled` 时生效，否则 `[]`；
- 把全部 `basketItems` 退回 `boardItems` 末尾、`remainingSceneItems += n`、`basketItems = []`；
- `emit(GameEvent.BASKET_CLEARED)`；返回退回物品（**不**触发 `LEVEL_REVIVE`，避免与 `revive()` 流程重复）。

**`forceWin(): boolean`**（供 GM）
- 仅 `status === 'playing' && !isPaused && !isSettled` 时：把所有激活订单标记 `completed = true`、`collectedCount = targetCount`，`nextOrderIndex = allOrders.length`，`status = 'win'`，`isSettled = true`，返回 true；否则返回 false。

说明：

- 第二阶段遗留的 `clickItem / getActiveOrders / currentOrder / getEmptyBasketSlotCount` 等旧接口不再需要，删除并把相关测试按本模型重写。
- 模型不直接改视图，但通过事件通知；GameLayer 必须在 `onAdded` 注册、`onRemoved/onDestroy` 注销这些事件。

## 三、Part1Item / Part2Item / Part3Item / BoardView

### game/Part1Item.ts（移植并适配）

以参考工程 `game/Part1Item.ts` 为蓝本（类名 `Part1Item`、`@ccclass('Part1Item')`、`slotIndex / orderState / setLockedAd / setOrder / refreshCount / playCollectPulse / playCompleteAnim` 全部保留），仅两处适配：

1. 图标与名称查询：`ConfigLoader.instance.itemTypes.get(state.type)` 改为 `ConfigLoader.getItemType(state.type)`（名称回落 `订单#${state.type}`，图标路径仍为 `assets_bundle:texture/type/${typeCfg.icon}`）。
2. `import { ActiveOrderState } from './GameModel'` 用本工程类型；tween / Vec3 与参考一致。

节点与行为保持原样：`ndInfo/ndAd`、`img01` 完成标记、`labIndex` 隐藏、`ndTask/ndLab/lab_1..3` 计数、`btnFull` 在 `!state.completed` 时显示、`setLockedAd` 显示 `ndAd` 隐藏 `ndInfo`、`playCompleteAnim(onDone)` 在缩放到 0 后回调。

### game/Part2Item.ts（移植并适配）

以参考工程 `game/Part2Item.ts` 为蓝本（`itemData / setData(data, locked) / playPopIn` 保留），适配：

1. 类型 `BasketSlotItem` 来自本工程 `GameModel`；
2. 图标纹理路径使用 `data.assetId`（本工程字段）而不是原版 `itemId`：`texture/type/${data.assetId}`，仍按 `assets_bundle` → `assets_items` 顺序尝试，加载后最大边适配 62 的缩放与 `playPopIn` 保持原样。

### game/Part3Item.ts（在现有最小版上扩展）

保持 `@ccclass('Part3Item')` 与现有 meta uuid（物品预制体内嵌该组件）。字段与方法调整：

```ts
public itemData: ContentConfig | null = null;
public collected = false;
public init(data: ContentConfig): void; // 记录 itemData；collected=false；node.active=true；
// setPosition(data.x, data.y, 0)；setScale(data.scaleX ?? 1, data.scaleY ?? 1, 1)；node.angle = data.angle ?? 0；
// 解析 itemSprite（@property(Sprite)，为空时取自身或子节点 Sprite）
```

`hitTest / getWorldRect / setBlocked / playBlockedShake / PolygonHitUtil` 仍留到第八阶段，本阶段不实现。

### game/BoardView.ts（接口改造，交互暂不变）

内部继续沿用当前第六阶段的实现：背景从 `assets_level:texture/gamebg/<bg>`（回退 `assets_bundle:texture/bg/bg_<bg>`、`resources:texture/bg_start1`）加载；物品预制体 `assets_bundle:prefab/type/<assetId>` → `assets_items` → SpriteFrame 回退；整图 contain 缩放到 720×1560 舞台；每个物品节点监听 `TOUCH_END`。只把对外接口改为原版 `GameLayer` 需要的形状：

```ts
// 供 GameLayer.bindUINodes 注入原版 prefab 的节点
public contentRoot: Node | null = null;
public bgSprite: Sprite | null = null;
public itemsContainer: Node | null = null;

public setOnItemClickListener(cb: (item: Part3Item) => void): void;
public async buildBoard(level: LevelConfig): Promise<void>;
public getActiveItems(): Part3Item[];                       // !item.collected && item.node.isValid
public removeItem(item: Part3Item): void;                   // 标记 collected=true、解绑点击；不销毁节点（由 GameLayer 接管做飞行动画）
public async returnItemsToBoard(items: { instanceId: string; type: string; assetId: string }[]): Promise<void>;
```

实现约定：

- `GameLayer.bindUINodes` 会把 `ndPart3/imgBg` 注入 `contentRoot` 与 `bgSprite`，并在其下创建 `items` 容器注入 `itemsContainer`；`buildBoard` 必须使用注入的节点（若测试/独立使用时注入为空，可回退到组件自身创建内部节点，保持既有 BoardView 单测可改造运行）。
- `buildBoard`：
  - 记录 `level.content` 到 `_contentMap`（instanceId → ContentConfig）供退回使用；
  - 把 `contentRoot` 定位并应用 contain 缩放：背景 `SpriteFrame` 原始宽高 `bgW/bgH`，`scale = Math.min(720 / bgW, 1560 / bgH)`，`contentRoot.setScale(scale, scale, 1)`、`setPosition(level.bgPosX || 0, 0, 0)`（原版 prefab 的 `imgBg` 视口为 720×1560、缩放 1；阶段八会改为原版拖拽缩放与 1:1 背景尺寸，本阶段先保证全图可见）；
  - 清空 `itemsContainer` 下旧物品并销毁、清空 `_items`；
  - 逐条创建物品节点（真实预制体 → 回退 Sprite），确保挂/复用 `Part3Item` 组件并 `init(entry)`，按配置顺序加入 `itemsContainer`（后者在上层），绑定 `TOUCH_END` → 回调 `onItemClick(part3Comp)`（每物品一次点击，不依赖 `instanceId` 作节点名也可，但建议 `node.name = entry.instanceId` 便于测试）；
  - 保留 `_buildToken` 防并发：等待资源期间若再次 `buildBoard` 或组件销毁，旧结果丢弃；
  - 背景加载失败仅 `console.warn` 不抛错。
- `removeItem(item)`：`item.collected = true`、解绑该节点点击、从 `_items` 不必删除（`getActiveItems` 过滤）；不 `destroy` 节点；节点由 GameLayer 通过 `flyNode.setParent(...)` 接管并在动画结束后销毁。
- `returnItemsToBoard(items)`：对每个条目用 `_contentMap` 的原始配置重建物品节点（`_contentMap` 无记录时按 `x/y` 随机在舞台中部生成，兼容复活退回），重新 `init` 并绑定点击、加入 `itemsContainer` 末尾（置顶）；重复 `instanceId` 已存在则跳过；等待期间若 rebuild/销毁则放弃。

## 四、layers/GameLayer.ts（重写为原版主界面绑定）

以参考工程 `layers/GameLayer.ts` 为蓝本移植，适配本工程 ConfigLoader/GameModel/GameLayer.current 契约。**不再使用任何代码拼装的占位 UI（背景/标题/返回按钮/设置按钮/暂存篮方块/状态标签全部删除）**，所有界面元素来自原版 `GameLayer.prefab`。

### 生命周期与对外契约（必须保留，供既有弹窗/GM 调用）

```ts
public static current: GameLayer | null = null;
public override async onAdded(params?: { level?: number }): Promise<void>;
public override onRemoved(): void;
protected override onDestroy(): void;
protected update(dt: number): void;                       // this._model.tick(dt)
public async enterLevel(levelId: number): Promise<void>; // 可切换/重进关卡，保持 token 过期丢弃
public setPaused(paused: boolean): void;                  // model.isPaused = paused
public getStarTimes(): { threeStarTime: number; twoStarTime: number };
public getCurrentLevel(): number;                         // model.levelId
public reviveFromFail(): boolean;
public clearBasketToBoard(): boolean;
public restartLevel(): Promise<void>;                     // enterLevel(model.levelId)
public debugInstantWin(): boolean;                        // GM 直接通关
```

- 在 `onAdded` 起始设置 `GameLayer.current = this`、注册事件、重置 `_fillBasketTipShown = false`；`onRemoved` 中若 `current === this` 置空并注销事件（`LEVEL_INIT_DONE` 无需监听；监听 `ORDER_COMPLETED / BASKET_FULL / LEVEL_REVIVE / LEVEL_RESTART`，`onDestroy` 再兜底注销），`_enterToken++`。
- 原有 `BaseComp` 的 `targetOff` 继续生效（事件监听统一以 `this` 为 target，便于注销）。

### 绑定原版预制体节点（参考原版 `bindUINodes/setupSlots`）

- `onAdded(params)`：
  1. `UIOpacity` 置 0；`_levelToPlay = params?.level ?? UserData.instance.data.currentLevel ?? 1`；`GameLayer.current = this`；注册事件；`bindUINodes()`；`await setupSlots()`；`boardView.setOnItemClickListener((item) => this.onSceneItemClicked(item))`；
  2. `await this.enterLevel(this._levelToPlay)`（见下）；失败/过期直接返回；
  3. 加载成功且组件仍有效后 `uiOpacity.opacity = 255`，触发 `AnalyticsMock.trackStartLevel(levelId)` 与第 1 关引导 / 第 2 关提示（保持第六阶段逻辑与存档字段）。
- `bindUINodes()`（与参考一致）：
  - 隐藏：`ndGuide1 / ndGuide2 / ndHint2 / ndHint3 / ndNoAdHint / ndDifficulty / ndTitleImg`、`ndAdapterUI/ndPlayHint1`、`ndAdapterUI/ndPlayHint2`、`ndAdapterUI/btnFeedback`；
  - `ndPart3`：获取/添加 `BoardView`，`contentRoot = ndPart3/imgBg || ndPart3`，`bgSprite = imgBg 的 Sprite`，在 `contentRoot` 下创建（或复用）`items` 节点赋给 `itemsContainer`；
  - `_flyLayer = ndActionTop || ndAction || this.node`；`_levelTitleLabel = ndAdapterUI/levelName 的 Label`；
  - `ndAdapterUI/btnSet` 绑定 `onClickPause`。
- `setupSlots()`（与参考一致）：
  - `ndAdapterUI/ndPart1`：从 `assets_bundle` 加载 `prefab/item/Part1Item`，清空原有子节点，生成 3 个槽位（x = -210 / 0 / 210），取/加 `Part1Item`；`ndInfo/btnFull` 绑定 `onClickOrderMagnet(i)`；`ndAd` 绑定 `onClickUnlockOrderSlot(i)`；
  - `ndAdapterUI/ndPart2`：加载 `prefab/item/Part2Item`，保留名为 `BG` 的子节点销毁其它旧子节点，生成 7 个槽位（x = -270 + i * 90），取/加 `Part2Item`；`ndAd` 绑定 `onClickUnlockBasketSlot`；
  - 槽位引用数组缓存，重复进入关卡不重复创建。

### enterLevel(levelId) 流程

1. `const token = ++this._enterToken; this._fillBasketTipShown = false;`
2. `const config = await ConfigLoader.loadLevel(levelId)`；失败：token 有效时 `console.error` + `toast(\`第 ${levelId} 关加载失败\`)`（本阶段起没有 `StatusLabel`），返回；过期请求直接返回。
3. `this._model.initLevel(config)`；`_levelTitleLabel.string = \`第${config.levelId}关 ${config.levelName}\``（与参考格式 `第N关 名称` 一致）。
4. `await Promise.all([this._boardView.buildBoard(config), this.refreshAllOrders(), this.refreshBasket()])`；期间若 `token !== this._enterToken || !this.isValid` 则丢弃返回。
5. 成功后（且 token 有效）：
   - `AnalyticsMock.trackStartLevel(levelId)`；
   - 第 1 关且 `!UserData.instance.data.guideCompleted` → `LayerManager.instance.open(UIID.Guide)`；
   - 否则第 2 关且 `!UserData.instance.data.level2TipShown` → 置 true、`UserData.instance.save()`、`open(UIID.Level2TipPopup)`；
   - 返回（`onAdded` 负责把 UIOpacity 恢复为 255；`enterLevel` 被 GM/重开直接调用时也保证 opacity 可见）。
6. `refreshAllOrders()`：遍历 3 个订单槽：`i >= unlockedOrderSlots` → `slot.setLockedAd(i)`；否则 `await slot.setOrder(i, activeOrders[i] || null)`。
7. `refreshBasket()`：遍历 7 个槽：`locked = i >= unlockedBasketSlots`；`await slot.setData(locked ? null : basketItems[i] || null, locked)`。

### 物品点击 → 飞行演出（`onSceneItemClicked(sceneItem: Part3Item)`）

按参考工程实现，字段按本工程适配：

1. `sceneItem.itemData` 为空返回；`AudioManager.instance.vibrateShort()`；记录 `worldStart = sceneItem.node.getWorldPosition()`；
2. `const res = this._model.handleSceneItemClick(sceneItem.itemData)`：
   - `invalid` / `blocked`：`AudioManager.instance.playEffect('sound/clickError')`；`invalid` 直接返回；`blocked` 也返回（物品保持棋盘上）；
3. `this._boardView?.removeItem(sceneItem)`；`flyNode = sceneItem.node`；`flyNode.setParent(this._flyLayer || this.node)`；
4. 目标为 `order`：
   - 音效：`const effId = ConfigLoader.getItemEffect(sceneItem.itemData.assetId); AudioManager.instance.playEffect(effId ? \`sound/${effId}\` : 'sound/clickRight1')`；
   - `targetSlot = this._orderSlots[res.slotIndex]`；`worldEnd = targetSlot ? targetSlot.node.getWorldPosition() : new Vec3(0, 500, 0)`；
   - `ProjectileUtil.flyBezier(flyNode, worldStart, worldEnd, 0.32, 120, 0.4, () => { if (flyNode.isValid) flyNode.destroy(); if (!this.isValid) return; targetSlot?.refreshCount(); targetSlot?.playCollectPulse(); })`；
   - 注意：若此次点击导致订单完成，模型已在 `handleSceneItemClick` 内同步 emit `ORDER_COMPLETED`，`onOrderCompleted` 会启动订单完成动画与补位流（见下）。
5. 目标为 `basket`：
   - 音效 `sound/itemFallBox`；`targetSlot = this._basketSlots[res.slotIndex]`；`worldEnd = targetSlot ? targetSlot.node.getWorldPosition() : new Vec3(0, 399, 0)`；
   - `ProjectileUtil.flyBezier(flyNode, worldStart, worldEnd, 0.3, 90, 0.35, async () => { if (flyNode.isValid) flyNode.destroy(); if (!this.isValid) return; await this.refreshBasket(); if (!this.isValid) return; targetSlot?.playPopIn(); if (!this._fillBasketTipShown && this._model.basketItems.length === this._model.unlockedBasketSlots - 1) { this._fillBasketTipShown = true; void LayerManager.instance.open(UIID.FillBasketTipPopup); } })`。
   - 说明：若这一件刚好放满最后一个槽，模型会同步 emit `BASKET_FULL`，`onBasketFull` 立即结算并弹 `FailPopup`；飞行动画仍会结束并刷新篮子（原版一致）。

### 事件监听处理（与参考一致）

- `onOrderCompleted(slotIndex: number)`：
  ```ts
  void AudioManager.instance.playEffect('sound/clickRight1_end');
  const slot = this._orderSlots[slotIndex];
  slot?.playCompleteAnim(async () => {
      if (!this.isValid) return;
      const nextOrder = this._model.fillOrderSlot(slotIndex);
      const flushed = nextOrder ? this._model.flushBasketForOrder(slotIndex) : [];
      await slot?.setOrder(slotIndex, nextOrder);
      if (!this.isValid) return;
      if (flushed.length > 0) {
          await this.refreshBasket();
          slot?.refreshCount();
      }
      this.checkWinCondition();
  });
  ```
  （`flushBasketForOrder` 若把新订单也凑满会再次 emit `ORDER_COMPLETED` → 再次进入本方法形成连续完成链，与原版一致；测试需使用能立即执行回调的 tween 替身或逐步推进。）
- `onBasketFull()`：`playEffect('sound/clickError')`；`this._model.settleFail('basket_full')`；`AnalyticsMock.trackFinishLevel(level, false, 0, floor(elapsed))`；`LayerManager.instance.open(UIID.FailPopup, { level })`。
- `onRevive(returned)`：`if (returned?.length) await this._boardView?.returnItemsToBoard(returned); await this.refreshBasket();`。
- `onRestart()`：`await this.enterLevel(this._model.levelId)`（保留 `_enterToken` 与引导不重弹语义）。
- `checkWinCondition()`：`if (this._model.isAllOrdersCompleted() && !this._model.isSettled)` → `const stars = this._model.settleWin()`；`playEffect('sound/congratulations')`；`AnalyticsMock.trackFinishLevel(level, true, stars, floor(elapsed))`；`open(UIID.WinPopup, { level, stars, elapsed: floor(elapsed), bg: this._model.levelConfig?.bg })`。

### GM / 弹窗对接方法

- `reviveFromFail()`：
  ```ts
  if (this._model.status !== 'fail') return false;
  const returned = this._model.revive(); // 内部 emit LEVEL_REVIVE → onRevive 负责重建视图
  return this._model.status === 'playing' || returned.length > 0;
  ```
- `clearBasketToBoard()`：
  ```ts
  if (this._model.status !== 'playing' || this._model.isSettled) return false;
  const returned = this._model.clearBasketToBoard();
  if (returned.length === 0) return false;
  await this._boardView?.returnItemsToBoard(returned);
  await this.refreshBasket();
  return true;
  ```
  （因 `clearBasketToBoard` 内部不 emit `LEVEL_REVIVE`，这里手动恢复视图，不重复。）
- `debugInstantWin()`：
  ```ts
  if (!this._model.forceWin()) return false;
  const stars = this._model.settleWin();
  if (stars <= 0) return false;
  void AudioManager.instance.playEffect('sound/congratulations');
  AnalyticsMock.trackFinishLevel(this._model.levelId, true, stars, Math.floor(this._model.elapsedSeconds));
  void LayerManager.instance.open(UIID.WinPopup, { level: this._model.levelId, stars, elapsed: Math.floor(this._model.elapsedSeconds), bg: this._model.levelConfig?.bg });
  return true;
  ```
  （`forceWin` 已把 isSettled 置 true，`settleWin` 首行 `if (isSettled) return 0` 会拦截——实现时二选一：`forceWin` 只完成订单与置 win，不置 `isSettled`；由 `settleWin` 负责置 `isSettled` 并发奖。推荐这样处理，确保 `debugInstantWin` 能拿到 stars。）
- `onClickPause()`：`playEffect('sound/clickButton')`；`this._model.isPaused = true`；`open(UIID.SetPopup, { inGame: true })`。

### 解锁与道具（广告）

- `onClickUnlockOrderSlot(slotIndex)`：若 `slotIndex < unlockedOrderSlots` 返回；音效 → `PlatformManager.instance.showRewardedVideoAd('unlock_order_slot')` → `AnalyticsMock.trackAdClick` → 失败 `toast('广告未完整观看，无法解锁')`；成功 `model.unlockOrderSlot()` 后 `await refreshAllOrders(); await refreshBasket(); this.checkWinCondition();`。
- `onClickUnlockBasketSlot()`：若 `unlockedBasketSlots >= MAX_BASKET_SLOTS` 返回；广告流程同上（scene `unlock_basket_slot`，失败 `toast('广告未完整观看，无法解锁')`）；成功 `model.unlockBasketSlot()` + `await refreshBasket()`。
- `onClickOrderMagnet(slotIndex)`：槽无效/已完成返回；音效 → 广告 scene `order_fill_full`，失败 `toast('广告未完整观看')`；成功 `const res = model.fillOrderFull(slotIndex); if (!res) return;` 然后从棋盘移除最多 `res.needFromScene` 件 `type === res.type` 的物品（遍历 `boardView.getActiveItems()`：`item.itemData.type === res.type` → `boardView.removeItem(item)` + `item.node.destroy()`，跳过已收集），`slot?.refreshCount()`，`await refreshBasket()`。（`fillOrderFull` 会 emit `ORDER_COMPLETED`，触发完成动画与后续补位流。）

## 五、Root 与其它既有脚本

- `core/Root.ts`：删除 `import { GameLayer }` 与 `LayerManager.instance.registerFactory(UIID.GameLayer, ...)` 代码块；`start()` 其余（平台配置、用户数据、音频、LayerManager.init、open LoadingLayer）不变。`GameUIConfig[UIID.GameLayer]` 已是 `assets_bundle:prefab/layer/GameLayer`，无需修改。
- `popups/*`、`layers/HomeLayer.ts`、`LevelLayer.ts`、`LoadingLayer.ts`、`AlbumLayer.ts`、`GMLayer.ts`、`Guide.ts`、`ui/*`、`core/*`（除 ConfigLoader）：**不改**；它们只通过 `GameLayer.current` 公开方法与 `LayerManager` 交互，本阶段契约保持不变。
- 需要同步确认的既有行为：
  - `FailPopup.onClickRevive` 调 `GameLayer.current?.reviveFromFail()`；本阶段模型 `revive` 会 emit `LEVEL_REVIVE`，`onRevive` 里 `returnItemsToBoard` 为异步，注意 `isValid` 守卫；
  - `FillBasketTipPopup.onClickClearBasket` 调 `GameLayer.current?.clearBasketToBoard()`；
  - `GMLayer.onClickInstantWin` 调 `GameLayer.current?.debugInstantWin()`；
  - `SetPopup` 调 `setPaused(false)`、`emit(LEVEL_RESTART)`；
  - `WinPopup` 参数 `{ level, stars, elapsed, bg }` 结构不变。
- 第五阶段 `GameLayer` 的 `TimeLabel / Button_返回首页 / Button_设置 / StatusLabel / 篮子方块 UI` 随重写全部删除；原版界面里返回首页/设置入口由原版 `SetPopup` 承担（暂停按钮 `ndAdapterUI/btnSet` → SetPopup（局内）→ 回首页/继续/重开）；不再提供独立的“返回首页”按钮。

## 六、测试替身补充与自动化测试

### `Test/mocks/cc.mjs` 补充

- `Node.setParent(parent)`（从旧父节点移除、设新 parent、加入新父节点 children）；
- `Node.getWorldPosition()` / `Node.setWorldPosition(x, y, z)`（内存存储 worldPosition，初始可由 position 同步；`setWorldPosition` 同时更新 position 或独立字段即可，因为 mock 中无父级变换）；`Node.scale` 提供 `clone()`（返回含 x/y/z 的新对象，支持 `Vec3` 形态），或把 scale 改为带 clone 的对象；
- `tween(target)` 增强：
  - `.to(duration, props, options?)`：支持 `options.onUpdate` 在动画结束时以最终状态调用一次（使 `ProjectileUtil` 的 `state.t` 推进到 1 并触发位置/缩放更新）；支持 `options.easing` 忽略；
  - `.by(duration, props)`、`.call(fn)`、`.start()` 保持同步/微任务按顺序执行；`start()` 后依次应用 props 更新目标对象（如 `state.t = 1`、`node.setPosition` 等可简单 `Object.assign`），调用 `onUpdate`，再执行 `.call` 回调。确保 `ProjectileUtil`、`Part1Item.playCompleteAnim`、`Part2Item.playPopIn`、`LayerManager.toast` 在测试中可确定性推进。
- `Node.getComponentInChildren` 已有；`UITransform` 已有；如 Part1Item/Part2Item 用到 `Label/Sprite/Button/tween/Vec3` 均已具备。
- 无新增 cc 类需要（本阶段不使用 Collider2D / PolygonCollider2D）。

### `Test/helpers.ts` 补充

- `makeNodeTree` 增强：支持 `sprite` 可配置 `spriteFrame`、支持创建 `Part1Item / Part2Item / Part3Item / BoardView` 等组件挂载的工具（或新增 `attachComponent(node, Ctor)` 辅助）；
- `installDefaultBundleLoader` 扩展默认 mock 资源：
  - `assets_bundle:prefab/item/Part1Item` → 返回带 `Part1Item` 组件、内含 `ndInfo(btnFull/imgIcon/labName/img01/labIndex/ndTask/ndLab/lab_1..3)`、`ndAd` 的模拟预制体节点；
  - `assets_bundle:prefab/item/Part2Item` → 返回带 `Part2Item` 组件、内含 `ndInfo/img`、`ndAd`、`ndHint` 的模拟预制体节点；
  - `assets_bundle:texture/type/*`、`texture/main/btn_base04` 等继续保持成功返回模拟 SpriteFrame（若未覆盖默认失败，Part1Item/Part2Item 的 catch 会忽略，测试图标时再显式配置）；
  - 支持用例覆写 `config:json/level/level_90` 等自定义关卡（小订单数/小物品数用于链路测试）。
- 注意：节点树测试辅助需支持 `getChildByPath('ndAdapterUI/ndPart1')` 等深层路径查找（makeNodeTree 已按 children 嵌套生成）。

### 测试文件（更新/新增，并同步根 `package.json` 的 `scripts.test`）

**Test/GameModel.test.ts（按槽位模型重写）**
- `initLevel`：2/3 订单槽激活（activeOrders[0]、[1] 有值，[2] 为 null；nextOrderIndex=2）；unlockedOrderSlots=2、unlockedBasketSlots=5；basketItems 空；boardItems 完整（25 条）；remainingSceneItems=25；阈值 90/150；status playing；tick/isPaused/isSettled/reviveCount 清零；重复 init 不残留上一关数据；发出 `LEVEL_INIT_DONE`。
- `fillOrderSlot`：按 allOrders 顺序填充；槽 0/1 已有订单时填 2 取第 3 条；订单用尽后返回 null 并置 null。
- `handleSceneItemClick`：
  - 匹配激活订单（含第二个槽）→ `{target:'order',slotIndex}`、collectedCount+1、从 boardItems 移除、remainingSceneItems-1；未达目标不 emit ORDER_COMPLETED；达目标 → completed=true 且 emit `ORDER_COMPLETED(slotIndex, order)`；完成后不会自动补位（当前槽仍为 completed）；
  - 不匹配 → `{target:'basket',slotIndex}`、basketItems 追加、emit ITEM_ADDED_TO_BASKET；放满（长度达 unlockedBasketSlots）时 emit `BASKET_FULL`；
  - 暂停/已结算/非 playing/不存在 instanceId → invalid 且数据不变；basket 已满时（构造 unlockedBasketSlots=0 或直接塞满）不匹配点击 → blocked 且物品保留在 boardItems。
- `flushBasketForOrder`：扣匹配物品、返回 matched、不足不加完；凑满则 completed=true 并 emit ORDER_COMPLETED；已完成槽返回空；
- `unlockOrderSlot`：解锁槽 2 并填充下一条订单、同时 flush 其篮子物品；到上限 3 后返回 false 不改状态；`unlockBasketSlot`：到 7 上限返回 false。
- `fillOrderFull`：消耗篮子同类型物品 + 计算 needFromScene；场景不足消耗时 needFromScene 正确；collected=target、completed=true、emit ORDER_COMPLETED；已完成/无效槽返回 null；remainingSceneItems 相应扣减（下限 0）。
- `isAllOrdersCompleted` 各阶段真假。
- `settleWin`：返回星级（按 elapsed 与阈值边界）；`UserData.recordLevelWin` 生效（星级/最佳用时/解锁/currentLevel）；存在 albumPhotos 匹配关卡时解锁照片并 emit ALBUM_PHOTO_UNLOCKED；emit `LEVEL_WIN`；重复调用返回 0 不重复记账。
- `settleFail`：置 isSettled/status 并 emit `LEVEL_FAIL`；重复调用不重复发。
- `revive`：非 fail 返回空数组；fail 后：status playing、isSettled false、reviveCount+1、basket 清空、退回物品追加回 boardItems、remainingSceneItems 增加、emit `BASKET_CLEARED` 与 `LEVEL_REVIVE(returned)`；退回物品可再次点击。
- `clearBasketToBoard`：playing 时退回全部篮子物品并 emit `BASKET_CLEARED`（不 emit LEVEL_REVIVE）；fail/settled 时返回空数组。
- `forceWin`：满足条件时把激活订单全部标记 completed、nextOrderIndex 到末尾、status win（isSettled 由 settleWin 负责——按实现约定断言）；非 playing/暂停/已结算返回 false。

**Test/Part1Item.test.ts（新增）**
- 构造带 Part1Item 的最小节点（按 `ensureRefs` 路径）；
- `setOrder(0, {type:'422',targetCount:5,collectedCount:2,completed:false})`：显示节点 active、ndInfo active、ndAd 隐藏、img01 隐藏、btnFull 显示、labName 为 `杂志`、计数 `2 / 5`、请求 `assets_bundle:texture/type/422-1` 图标并赋给 imgIcon；
- `completed: true` 时 btnFull 隐藏；
- `state=null` 时节点 active=false；
- `setLockedAd(2)`：ndInfo 隐藏、ndAd 显示；`refreshCount` 在 collected 超过 target 时按 target 截断；`playCollectPulse`/`playCompleteAnim` 在 tween 替身下正常执行并回调 onDone。

**Test/Part2Item.test.ts（新增）**
- `setData(null, false)`：ndInfo 显示、ndAd 隐藏、图标 spriteFrame 置空；
- `setData(null, true)`：ndAd 显示、ndInfo 隐藏、图标置空；
- `setData({instanceId:'i', type:'103', assetId:'103-2'}, false)`：请求 `assets_bundle:texture/type/103-2`（失败后回退 `assets_items`），设置 spriteFrame 并按最大边 62 缩放（大图缩放 ≤1，小图保持原始比例）、`playPopIn` 正常执行；`itemData` 记录正确。

**Test/ProjectileUtil.test.ts（新增）**
- `flyBezier(node, start, end, duration, arcHeight, scale, onDone)`：tween 替身推进后：`node` 最终位置接近 `end`、缩放接近 `targetScale`、`onDone` 被调用一次；中途 `onUpdate` 位置在起点与终点之间（可断言在弧线中点时 y 高于两端）；`node` 销毁/isValid=false 时 `onUpdate` 不抛错。

**Test/BoardView.test.ts（按新接口改写）**
- 注入 `contentRoot/bgSprite/itemsContainer`（模拟原版 ndPart3/imgBg/items）后 `buildBoard(level)`：背景请求 `assets_level:texture/gamebg/1`、物品真实预制体/回退逻辑保留、Items 数量 25、节点名为 instanceId、挂有 `Part3Item` 组件且 `itemData.instanceId` 对应、坐标/缩放/角度正确、contain 缩放应用到 contentRoot；
- 点击物品节点触发 `setOnItemClickListener` 回调并收到对应 `Part3Item`（不再是 instanceId 字符串）；
- `removeItem(item)`：`collected=true`、节点不再触发点击、`getActiveItems()` 减少、节点未被 destroy（GameLayer 接管飞行）；
- `returnItemsToBoard(items)`：按原配置位置重建并追加置顶、可重新点击、重复 instanceId 跳过、未知 instanceId（或注入前无 map）使用随机位置不抛错；重建期间并发 buildBoard 时旧恢复结果丢弃；
- 背景回退、物品缺失告警、buildToken 并发保护等旧断言按新 API 适配。

**Test/GameLayer.test.ts（按原版主界面重写）**
- 测试准备：构造最小 GameLayer 节点树（`ndAdapterUI/{levelName,btnSet,btnFeedback,ndPart1,ndPart2,ndPlayHint1,ndPlayHint2}`、`ndPart3/{imgBg}`、隐藏节点若干、`ndActionTop`），挂 `GameLayer` 组件；通过 `registerFactory(UIID.GameLayer, () => node)` 或直接调用 `onAdded({ level })`；`installDefaultBundleLoader` 提供 Part1/Part2 模拟预制体与真实 config JSON；
- 启动第 1 关：调用了 `prefab/item/Part1Item` 与 `Part2Item`；生成 3 个 Part1Item 槽（前 2 个为真实订单、第 3 个为锁定广告态）、7 个 Part2Item 槽（前 5 个正常、后 2 个锁定）；标题 `第1关 我的书房`；棋盘 25 个 Part3Item；
- 点击匹配订单物品（通过 `boardView` 的点击回调触发 `onSceneItemClicked`）：模型 collectedCount+1、物品标记 collected、节点从棋盘容器移出并转到 `ndActionTop`（飞行父节点）、动画结束后节点销毁、订单槽 refreshCount 调用/计数正确；
- 订单完成链路（用 tween 替身立即推进）：点击最后一件匹配物品 → 订单完成动画 → 下一订单补位到同一槽 → 若篮子有匹配物品自动抵扣并刷新篮子 → 全部完成时 `WinPopup` 打开且参数 `{level,stars,elapsed,bg}` 正确、`UserData` 已记账、`LEVEL_WIN` 触发、`AnalyticsMock` 输出 `level_finish`；
- 非匹配物品进暂存篮：飞向对应 Part2Item 槽、`refreshBasket` 后 `itemData` 正确、`playPopIn`；放到第 `unlockedBasketSlots - 1` 件时首次打开 `FillBasketTipPopup` 且只开一次；放到第 5 件（放满）触发 `BASKET_FULL` → `FailPopup` 打开、status fail、`isSettled=true`、`AnalyticsMock` 记失败；
- 复活：`reviveFromFail()` → 篮子清空、退回物品经 `returnItemsToBoard` 回到棋盘且可点击、status playing、`LEVEL_REVIVE` 触发；`clearBasketToBoard()` 类似且不改变 status；
- 解锁订单槽：点击第 3 槽 `ndAd` → 广告 Mock 成功 → `unlockedOrderSlots` 变 3、槽 3 填充下一条订单并自动抵扣篮子；`onClickUnlockBasketSlot` → `unlockedBasketSlots` 变 6、槽位刷新；
- 订单磁铁：点击订单槽 `btnFull` → 广告成功 → `fillOrderFull` 生效、场景中同类型物品被从棋盘移除（最多 needFromScene 件）、篮子与槽位刷新；
- `btnSet` 点击：`isPaused=true` 并打开 `SetPopup {inGame:true}`；暂停期间点击物品为 invalid（无移除/无飞行）；
- `LEVEL_RESTART` 事件：重新 enterLevel 重置模型/槽位/棋盘且 `_fillBasketTipShown` 重置；`LEVEL_RESTART` 通过 SetPopup 流程触发验证；
- 引导/提示/埋点：第 1 关首次弹 Guide、第 2 关首次弹 Level2Tip 并写入标记（沿用第六阶段断言）；`level_start` 日志；加载不存在关卡时无 `StatusLabel`，断言 `toast` 被调用（或控制台错误）且不破坏当前画面；
- GM：`debugInstantWin()` 在 playing 时结算并打开 WinPopup、返回 true；已结算/暂停返回 false；`GMLayer` 配合测试保持通过；
- 并发：连续 `enterLevel(2)` 与较早返回的请求不覆盖最新关卡（沿用 token 语义）。

**既有测试适配**
- `Root.test.ts`：断言 `start()` 不再注册 GameLayer 工厂、打开 LoadingLayer；从首页/选关打开 GameLayer 时请求的是 `assets_bundle:prefab/layer/GameLayer`（如原有工厂断言需更新）。
- `HomeLayer / LevelLayer / WinPopup / FailPopup / SetPopup / FillBasketTipPopup / GMLayer / Guide / LoadingLayer / LayerManager / ConfigLoader / UserData / StorageManager / AudioManager / PlatformManager / AnalyticsMock / RankPopup / AlbumLayer / PhotoPopup / StarStandardPopup / AddEnergyPopup / EventManager`：断言应保持通过；若个别测试用假 `GameLayer.current` 对象，只需保留相同方法名即可。
- `package.json` 的 `scripts.test` 增加 `Test/Part1Item.test.ts Test/Part2Item.test.ts Test/ProjectileUtil.test.ts`。

## 七、运行验收

1. 打开 Cocos Creator：`assets_bundle/prefab/layer/GameLayer.prefab` 根节点脚本已识别为 `GameLayer`（不再 Missing Script；全部 layer/popup 预制体均无脚本丢失）；`Part1Item.prefab`、`Part2Item.prefab` 脚本识别正常。
2. 主场景预览（清空存档后）：
   - 加载页 → 首页 → 开始游戏进入第 1 关：界面为原版玩法布局——顶部显示两张订单卡（彩色分类图标 + `杂志` `0 / 5`、`照片` `0 / 5` 及磁铁按钮）、下方暂存篮区域 5 个槽、下方“我的书房”真实背景与 25 件真实物品；第 1 关首次仍有引导遮罩，点击后关闭；
   - 点击一件杂志：物品从棋盘飞到“杂志”订单卡并消失，订单计数 `1 / 5`，卡片有脉冲反馈，音效为 `itemeffect.json` 对应音效（或默认 `clickRight1`）；
   - 点击一件不在激活订单里的物品（如衣物）：飞入暂存篮槽并显示衣物图标与弹入动画；放到第 4 件时弹 `FillBasketTipPopup`；继续放到第 5 件立即判定失败并弹 `FailPopup`；
   - `FailPopup` 点“复活”：暂存篮清空，5 件物品回到棋盘并保持可点，继续游戏；再失败后点“重新开始”关卡重置；点“回首页”返回首页；
   - 集齐杂志 5 件：订单卡播放完成动画后消失/补入下一张订单（照片或后续），若暂存篮里有匹配照片会自动抵扣计数；连续完成直到所有 5 张订单完成 → 弹出 `WinPopup`（星级按时间阈值、用时、房间背景预览），下一关/回首页正常；
   - 观察锁定槽位：第 3 个订单槽与暂存篮第 6、7 槽显示锁定/广告样式；点击广告位在 Mock 模式下直接解锁并刷新（订单槽 3 自动补入下一条订单；篮子槽 6/7 可用）；点击订单卡上的磁铁（`btnFull`）看广告后订单被直接填满、棋盘上对应分类物品被移除；
   - 顶部设置按钮 `btnSet` 打开局内 `SetPopup`：计时暂停、继续/重开/回首页/音量/震动正常；
   - 第 2 关首次进入弹出 `Level2TipPopup`；第 2 关 39 件物品与 8 条订单、2 个初始订单槽显示正常；
   - 引导、GM（`?gm=1` 自动弹出、加体力、跳关、直接通关）、存档/体力/相册/排行全部不回归。
3. 控制台无资源加载失败、无脚本报错；`Analytics:Mock` 出现 `level_start / level_finish / ad_reward`。
4. 根目录执行 `npm test`：全部测试通过（重写 + 新增 + 既有适配），无失败、无跳过。

## 八、交付记录

完成后按以下格式记录：

- 新增/重写脚本清单与 `.meta` 处理（特别注明 `GameLayer.ts.meta` 已替换为原版 uuid `0ef2bbec-...`；`Part1Item/Part2Item/ProjectileUtil` 复制了参考 meta）。
- 取消 `Root` 工厂、`GameLayer` 旧占位 UI 删除项、`GameModel` 规则变化（槽位、放满即失败、事件流）。
- 测试替身（`setParent / worldPosition / scale.clone / tween onUpdate`）与 helpers 补充点。
- `npm test` 命令与结果统计（tests / pass / fail）。
- 逐项对照“运行验收”记录实际看到的结果；无法在编辑器中验证的项明确标为“未验证（仅自动化测试覆盖）”。
- 与原项目/本施工文档的差异说明（本阶段已知差异：`BoardView` 仍为整图 contain + 节点直接点击，未实现原版拖拽/缩放/遮挡/多边形命中，留待第八阶段；暂无原版 `PolygonHitUtil`/`Part3Item` 的遮挡抖动；`GameLayer.current` 为适配本工程弹窗/GM 保留的静态入口；与原版 `GameModel` 的差异为配置使用归一化 `LevelConfig`、GameLayer 持有实例而非全局单例、`forceWin`/`clearBasketToBoard` 为适配 GM/提示弹窗新增）；与文档偏差若无写“无偏差”。

---

## 附：第八阶段（后续）范围预告

- `PolygonHitUtil.ts`（参考工程原样）与完整版 `Part3Item.ts`（`hitTest` / `getWorldRect` / `setBlocked` / `playBlockedShake`、`PolygonCollider2D` 顶点读取）；
- `BoardView.ts` 重写为原版交互：单指拖拽、双指缩放、鼠标滚轮、内容边界钳制（`clampRootPosition`）、`refreshOcclusionState` 遮挡判定、`handleTap` 自上而下命中检测与被压住物品的抖动/错误音效；`removeItem` 后刷新遮挡；
- 原版 `GameLayer.prefab` 视口 720×1560 下背景按原尺寸 1:1 呈现与 `contentRoot` 平移限制（背景 1220×1560 左右可拖动查看），物品/背景坐标不再使用 contain 缩放；
- `returnItemsToBoard` 使用原版随机位置（或保持原位置，按原项目为随机）；
- 相关测试与验收。
