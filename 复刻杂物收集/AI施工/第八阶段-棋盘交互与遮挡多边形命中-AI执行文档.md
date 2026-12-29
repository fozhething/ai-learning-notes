# 第八阶段 AI 执行文档：棋盘交互升级（拖拽缩放、遮挡判定、多边形命中）

## 交付目标

第七阶段已经换回原版玩法主界面、订单卡/暂存篮槽位与飞行动画，但 `BoardView` 内部仍是临时方案：整张背景被 contain 缩小、物品靠节点自身 `TOUCH_END` 点击、没有拖拽/缩放/遮挡/多边形命中。本阶段把棋盘交互 1:1 对齐原项目：

1. **整图还原显示**：去掉第七阶段的 contain 缩放；按原项目方式把背景图以原始尺寸（如 1220×1560）放进 `contentRoot`（原版预制体 `ndPart3` 自带 `Mask` 裁剪到 720×1560 视口，`imgBg` 的 `Sprite` 是 `RAW` 尺寸模式，赋 `spriteFrame` 后自动按原图尺寸撑开），通过平移查看两侧。
2. **单指拖拽 / 双指缩放 / 鼠标滚轮**：单指移动超过 10px 才算拖拽（避免误触点击）；双指捏合缩放；桌面滚轮缩放；缩放范围 `[1.0, 2.2]`；内容不会拖出背景边界（`clampRootPosition`）。
3. **遮挡判定**：上层物品压住下层物品超过较小者面积的 8%（内缩 14% 后计算）时，下层物品变灰（`setBlocked(true)`）且不可点击；点击被压住的物品会播放抖动动画与 `sound/clickError`，不触发收集；移走上层物品后遮挡状态自动刷新。
4. **多边形/矩形精确命中**：棋盘层统一处理“点击”（抬手且未拖拽），按显示层级从上到下用 `Part3Item.hitTest` 判断命中；物品预制体带 `PolygonCollider2D` 顶点时按多边形射线法命中，否则按 `UITransform` 矩形命中。
5. **复活/清篮退回**：退回的物品按原项目逻辑在棋盘下半区随机位置重新生成（`x ∈ [-220,220]`、`y ∈ [-450,70]`），并立即刷新遮挡与命中。
6. **暂停/结算期间锁定棋盘**：拖拽、缩放、点击全部禁用（`GameLayer` 注入交互守卫）。
7. 第七阶段的订单卡/暂存篮/槽位解锁/磁铁/飞行动画/结算弹窗/引导/GM/存档等全部保持不变；`npm test` 全部通过。

本阶段是原项目玩法层复刻的最后一块：完成后，从配置、资源、界面框架到棋盘手感均与原项目一致。

## 给执行 AI 的说明

- 工作目录：`e:\cocos\Cocos Project\杂物收集（复刻）`；测试在根 `Test/`，根目录 `npm test`。
- 参考工程（只读参考，禁止改动）：`E:\cocos\Cocos Project\疯狂收杂物3_8_8ts\疯狂收杂物`。
- 本阶段以参考工程的 `scripts/game/BoardView.ts`、`scripts/game/Part3Item.ts`、`scripts/game/PolygonHitUtil.ts` 为蓝本移植，只做数据/API 适配（本工程配置为归一化 `LevelConfig`，字段是 `assetId / type / instanceId`，而不是原版 `id`）。
- 不修改任何预制体与其它脚本的对外接口；`layers/GameLayer.ts` 只加一处“注入交互守卫”，其余不改。
- 保持分层：棋盘只负责显示、交互与命中上报；规则仍在 `GameModel`；`GameLayer` 仍通过 `setOnItemClickListener` 接收命中的 `Part3Item` 并驱动模型/演出。

## 一、文件清单与 `.meta`

| 文件 | 处理方式 | `.meta` 要求 |
|---|---|---|
| `assets/scripts/game/PolygonHitUtil.ts` | **新增**，照参考工程 `game/PolygonHitUtil.ts` 原样（`isPointInPolygon` 射线法、`hitTestNode` 先 `UITransform.convertToNodeSpaceAR` 再做多边形/矩形判断） | 复制参考 `.meta`（uuid `57bf5d7a-fb60-5985-a5cc-99080cea8c93`，无预制体绑定，保持一致即可） |
| `assets/scripts/game/Part3Item.ts` | **重写为完整版**（参考 `game/Part3Item.ts`，`init` 参数改为本工程 `ContentConfig`，其余字段/方法一致） | **保持现有 meta**（uuid `f17798c1-3270-5572-b9b9-4827b410e484`，原版物品预制体内嵌该脚本组件，不能变） |
| `assets/scripts/game/BoardView.ts` | **重写为原版交互实现**（参考 `game/BoardView.ts` 移植，适配 `LevelConfig` 与本工程资源加载/守卫） | 保持现有 meta |
| `assets/scripts/layers/GameLayer.ts` | **仅一处小改**：`bindUINodes` 注入 `BoardView` 交互守卫（见第四节） | 保持现有 meta |

`assets_bundle/prefab/layer/GameLayer.prefab` 中的 `ndPart3` 已带 `cc.ScrollView`、`cc.Mask`、`cc.Widget`、`cc.Graphics`；其子节点 `imgBg` 的 `Sprite` 为 `type=SIMPLE, sizeMode=RAW`。本阶段**不要改预制体**，通过代码禁用 ScrollView（原版做法）。

## 二、PolygonHitUtil（原样移植）

照参考工程实现，签名与行为保持一致：

```ts
export class PolygonHitUtil {
    /** 射线法：点是否在多边形内（顶点数 < 3 返回 false） */
    public static isPointInPolygon(point: Vec2, polygon: Vec2[]): boolean;
    /** 世界坐标点是否命中节点：优先多边形（局部坐标），否则按 contentSize + anchor 矩形判断 */
    public static hitTestNode(worldPos: Vec3, uiTransform: UITransform, localPolygon?: Vec2[]): boolean;
}
```

- `hitTestNode` 必须使用 `uiTransform.convertToNodeSpaceAR(worldPos)` 转换到节点局部坐标再参与判断。
- 矩形判断按锚点计算：`minX = -w * anchor.x`、`maxX = w * (1 - anchor.x)`、`minY = -h * anchor.y`、`maxY = h * (1 - anchor.y)`，闭区间。

## 三、Part3Item 完整版

以参考工程 `game/Part3Item.ts` 为准（`@ccclass('Part3Item')`，`extends Component`），保留现有 meta：

```ts
@property(Sprite) public itemSprite: Sprite | null = null;

/** 可选自定义多边形碰撞顶点（局部坐标） */
public hitPolygon: Vec2[] = [];
public itemData: ContentConfig | null = null;
public collected = false;
public isBlocked = false;

private _polyTransform: UITransform | null = null;
private _baseX = 0;
```

- **`init(data: ContentConfig)`**：
  - 记录 `itemData`、`collected = false`、`isBlocked = false`、`_baseX = data.x`；
  - `node.active = true`；`setPosition(data.x, data.y, 0)`；`setScale(data.scaleX ?? 1, data.scaleY ?? 1, 1)`；`node.angle = data.angle ?? 0`；
  - `itemSprite` 为空时取自身或子节点的 `Sprite`（`getComponent(Sprite) || getComponentInChildren(Sprite)`）；
  - 在自身或子节点找 `PolygonCollider2D`：若存在且 `points.length >= 3`，记录 `hitPolygon = poly.points`、`_polyTransform = poly.getComponent(UITransform)`；否则 `hitPolygon = []`、`_polyTransform = null`。
- **`hitTest(worldPos: Vec3): boolean`**：`collected || !node.activeInHierarchy` 返回 false；取 `tf = _polyTransform || getComponent(UITransform) || itemSprite?.getComponent(UITransform)`，为空返回 false；返回 `PolygonHitUtil.hitTestNode(worldPos, tf, hitPolygon)`。
- **`getWorldRect(): Rect | null`**：`collected || !node.activeInHierarchy` 返回 null；取同上 `tf`，为空返回 null；`box = tf.getBoundingBoxToWorld()`；四周各内缩 14%（`padX = box.width * 0.14`、`padY = box.height * 0.14`），返回 `new Rect(box.x + padX, box.y + padY, max(4, box.width - padX * 2), max(4, box.height - padY * 2))`。
- **`setBlocked(blocked: boolean)`**：`isBlocked = blocked`；`itemSprite` 有效时设置颜色：被遮挡 `Color(170,170,170,255)`，正常 `Color(255,255,255,255)`。
- **`playBlockedShake()`**：以 `_baseX` 与当前 `y` 为基准，`tween(node)` 依次 `x-8 (0.04s)`、`x+8 (0.05s)`、`x (0.04s)` 后结束（与参考一致）。

说明：本工程在第七阶段 `BoardView._prepareItemNode` 里曾把子节点 `img` 的真实尺寸同步到物品根节点 `UITransform`；本阶段重写 `BoardView` 后不再需要该补丁——物品根节点自带 `Part3Item`（来自预制体内嵌）与 `UITransform`，子节点 `img` 带 `Sprite` 与 `PolygonCollider2D`。若预制体根节点没有 `UITransform`，由 `BoardView` 保留原版做法即可（原版 `Part3Item.hitTest` 会回退到 `_polyTransform` 即 `img` 的 `UITransform`，能正常命中）。

## 四、BoardView 原版交互实现

以参考工程 `game/BoardView.ts` 为蓝本移植，类的对外属性/方法保持第七阶段 `GameLayer` 已依赖的契约，并补上交互能力：

```ts
@ccclass('BoardView')
export class BoardView extends Component {
    public contentRoot: Node | null = null;
    public bgSprite: Sprite | null = null;
    public itemsContainer: Node | null = null;

    public minScale = 1.0;
    public maxScale = 2.2;

    /** 交互守卫：返回 true 时禁用拖拽/缩放/点击（由 GameLayer 注入：非 playing 或暂停或已结算） */
    public setInteractionGuard(guard: (() => boolean) | null): void;

    public setOnItemClickListener(cb: (item: Part3Item) => void): void;
    public async buildBoard(level: LevelConfig): Promise<void>;
    public getActiveItems(): Part3Item[];
    public removeItem(item: Part3Item): void;
    public async returnItemsToBoard(items: { instanceId: string; type: string; assetId: string }[]): Promise<void>;
    public refreshOcclusionState(): void;
}
```

### 1. 生命周期与输入监听

- `onLoad()`：
  - 禁用本节点上的 `ScrollView`（`const sv = this.getComponent(ScrollView); if (sv) sv.enabled = false;`）避免拦截触摸；
  - 在本节点（`this.node`，即原版 `ndPart3`）注册：`TOUCH_START` → `onTouchStart`、`TOUCH_MOVE` → `onTouchMove`、`TOUCH_END` → `onTouchEnd`、`TOUCH_CANCEL` → `onTouchEnd`、`MOUSE_WHEEL` → `onMouseWheel`（target 用 `this`）。
- `onDestroy()`：注销以上监听（`this.node.off(...)`）。测试/界面销毁后不再响应输入。
- 内部字段：`_items: Part3Item[] = []`、`_onItemClicked: ((item: Part3Item) => void) | null`、`_isDragging = false`、`_touchMoved = false`、`_touchStartPos = new Vec2()`、`_lastPinchDist = 0`、`_interactionGuard: (() => boolean) | null = null`、`_buildToken = 0`。
- `_isLocked()`：`!!this._interactionGuard?.() || !this.isValid`；所有触摸/滚轮处理先判断锁定直接返回（对应原版 `GameModel.instance.isPaused || isSettled` 判断）。

### 2. `buildBoard(level: LevelConfig): Promise<void>`

- `token = ++_buildToken`；
- 解析宿主节点：`contentRoot = this.contentRoot || this.node`；`container = this.itemsContainer || contentRoot`；`bgSprite = this.bgSprite`（为空时可取 `contentRoot.getComponent(Sprite)`）；测试/独立使用时若注入节点为空，允许在 `this.node` 下建立内部 `contentRoot/bg/items` 回退节点（与第七阶段相同的兜底思想，但 bg 不强制 contain）。
- `contentRoot.setPosition(level.bgPosX || 0, 0, 0)`；`contentRoot.setScale(1, 1, 1)`（**删除第七阶段的 contain 缩放逻辑，不再按 720×1560 缩放背景**）。
- 清空 `container` 下旧子节点并销毁、清空 `_items`；
- **背景**：按顺序尝试 `assets_level:texture/gamebg/${level.bg}` → `assets_bundle:texture/bg/bg_${level.bg}` → `resources:texture/bg_start1`，成功后 `bgSprite.spriteFrame = sf`（原版 `Sprite` 为 `RAW` 尺寸模式，赋值后 `contentRoot` 的 `UITransform` 自动变为原图尺寸如 1220×1560，拼接到 `ndPart3` 的 `Mask` 被裁剪为 720×1560 视口）；全部失败 `console.warn('[BoardView] 背景加载失败：...')`，不抛错、不阻塞物品加载。
- **物品**（与第七阶段资源加载链一致）：
  - 按 `assets_bundle` → `assets_items` 尝试 `prefab/type/${entry.assetId}` 预制体；
  - 都失败则回退同两 Bundle 的 `texture/type/${entry.assetId}` SpriteFrame：新建节点 + `UITransform`（尺寸取 `sf.originalSize`）+ `Sprite`；
  - 仍失败 `console.warn('[BoardView] 缺少物品资源：${entry.assetId}')` 并跳过；
  - 实例化后：`node.name = entry.instanceId`、`node.layer = Layers.Enum.UI_2D`；取或添加 `Part3Item` 组件并调用 `comp.init(entry)`（位置/缩放/角度都在 `init` 内完成）；按配置顺序加入 `container`（后者在上层），`this._items.push(comp)`；
  - 此阶段**不再**给每个物品节点绑定 `TOUCH_END`（点击统一由棋盘节点 `handleTap` 处理）。
- 全部物品创建完并确认 `token === _buildToken && this.isValid` 后，调用 `this.refreshOcclusionState()`。
- 等待资源期间若 `buildBoard` 被再次调用或组件销毁：丢弃本次结果并销毁已创建节点。

### 3. `getActiveItems / removeItem / returnItemsToBoard`

- `getActiveItems(): Part3Item[]`：`this._items.filter(i => !i.collected && i.node.isValid)`。
- `removeItem(item: Part3Item): void`：
  ```ts
  if (!item) return;
  item.collected = true;
  item.setBlocked(false);
  this.refreshOcclusionState();
  ```
  （不再解绑单节点事件；不销毁节点——GameLayer 会 `setParent` 到飞行层做动画，结束后自行销毁。）
- `returnItemsToBoard(items)`（原版位置策略）：
  - 对每个条目：若 `container.getChildByName(entry.instanceId)` 已存在则跳过；
  - 按 `entry.assetId` 用上面的资源加载链创建节点；构造随机定位配置：
    ```ts
    const data: ContentConfig = {
        instanceId: entry.instanceId,
        type: entry.type,
        assetId: entry.assetId,
        x: Math.round((Math.random() - 0.5) * 440),
        y: Math.round(-450 + Math.random() * 520),   // 下半区 [-450, 70]
        scaleX: 1, scaleY: 1, angle: 0,
    };
    ```
  - 添加 `Part3Item` 并 `init(data)`、加入 `container` 末尾（置顶）、push 到 `_items`；
  - 全部创建后 `refreshOcclusionState()`；
  - 保留并发保护（记录进入时 `_buildToken`，等待后若变化或组件销毁则销毁已创建节点并放弃）。

### 4. 遮挡判定 `refreshOcclusionState(): void`

与参考工程一致：

```ts
const rects = this._items.map((it) => it.getWorldRect());
for (let i = 0; i < this._items.length; i++) {
    const item = this._items[i];
    const rectA = rects[i];
    if (!rectA || item.collected) { if (item.node.isValid) item.setBlocked(false); continue; }
    const areaA = rectA.width * rectA.height;
    let covered = false;
    for (let j = i + 1; j < this._items.length; j++) {
        const rectB = rects[j];
        if (!rectB || this._items[j].collected) continue;
        // 交集面积
        const ix = Math.max(0, Math.min(rectA.xMax, rectB.xMax) - Math.max(rectA.xMin, rectB.xMin));
        const iy = Math.max(0, Math.min(rectA.yMax, rectB.yMax) - Math.max(rectA.yMin, rectB.yMin));
        if (ix > 0 && iy > 0) {
            const areaB = rectB.width * rectB.height;
            if (ix * iy >= 0.08 * Math.min(areaA, areaB)) { covered = true; break; }
        }
    }
    item.setBlocked(covered);
}
```

- 只需考虑“索引更靠后（更上层）”的物品遮挡当前物品；被收集的跳过；非遮挡状态应能恢复为 `false`（原版循环里未覆盖时 `setBlocked(false)`；已收集物品保持 false）。

### 5. 触摸 / 缩放 / 滚轮（与参考一致）

- `onTouchStart(event: EventTouch)`：锁定直接返回；取 `touches = event.getTouches()`：
  - 1 指：`_isDragging = true; _touchMoved = false; touches[0].getUILocation(_touchStartPos)`（或 `const p = touches[0].getUILocation(); _touchStartPos = new Vec2(p.x, p.y)`）；
  - ≥2 指：`_isDragging = false; _touchMoved = true;` 记录两指 `getUILocation()` 距离到 `_lastPinchDist`。
- `onTouchMove(event: EventTouch)`：锁定直接返回；`root = contentRoot || node`：
  - ≥2 指：计算新距离 `dist`，`factor = dist / _lastPinchDist`（`_lastPinchDist > 0` 时），`nextScale = clamp(root.scale.x * factor, minScale, maxScale)`，`root.setScale(nextScale, nextScale, 1)`，`clampRootPosition(root)`；更新 `_lastPinchDist = dist`；`_touchMoved = true`；返回；
  - 1 指且 `_isDragging`：`delta = touches[0].getUIDelta()`、`cur = touches[0].getUILocation()`；`distance(cur, _touchStartPos) > 10` 时置 `_touchMoved = true`；`_touchMoved` 为 true 时 `root.setPosition(pos.x + delta.x, pos.y + delta.y, 0)` 并 `clampRootPosition(root)`。
- `onTouchEnd(event: EventTouch)`：
  - `touches = event.getTouches()`；
  - 若 `!_touchMoved && touches.length <= 1 && !_isLocked()`：`const ui = event.getUILocation(); this.handleTap(new Vec3(ui.x, ui.y, 0));`
  - 若 `touches.length <= 1`：`_isDragging = false; _lastPinchDist = 0;`（复制参考行为，兼容触摸结束后触点数变 0/1）。
  - 注意 `TOUCH_CANCEL` 也走 `onTouchEnd`，但取消时不应触发点击：可复用参考实现（CANCEL 不点击更稳妥：为 `TOUCH_CANCEL` 单独绑定只重置状态、不调用 `handleTap`；若严格按参考统一处理也可，文档建议 CANCEL 仅重置，避免拖拽被系统取消时误触）。
- `onMouseWheel(event: EventMouse)`：锁定返回；`step = event.getScrollY() > 0 ? 1.08 : 0.92`；`nextScale = clamp(root.scale.x * step, minScale, maxScale)`；`root.setScale(nextScale, nextScale, 1)`；`clampRootPosition(root)`。
- `clampRootPosition(root: Node): void`（参考实现）：
  ```ts
  const s = root.scale.x;
  const rootTf = root.getComponent(UITransform);
  const viewTf = this.node.getComponent(UITransform);
  const imgW = rootTf?.contentSize.width || 1440;
  const imgH = rootTf?.contentSize.height || 1560;
  const viewW = viewTf?.contentSize.width || 720;
  const viewH = viewTf?.contentSize.height || 1560;
  const maxX = Math.max(0, (imgW * s - viewW) * 0.5);
  const maxY = Math.max(0, (imgH * s - viewH) * 0.5);
  const p = root.position;
  const cx = Math.max(-maxX, Math.min(maxX, p.x));
  const cy = Math.max(-maxY, Math.min(maxY, p.y));
  if (cx !== p.x || cy !== p.y) root.setPosition(cx, cy, 0);
  ```
  （真实运行时 `imgW/imgH` 来自 `imgBg` 赋 `spriteFrame` 后 RAW 模式更新的 `UITransform`：例如背景 1220×1560、缩放 1 → `maxX = 250, maxY = 0`；缩放 2 → `maxX = 860, maxY = 780`。）

### 6. `handleTap(worldPos: Vec3): void`

与参考一致，从数组末尾（最上层）向前遍历：

```ts
for (let i = this._items.length - 1; i >= 0; i--) {
    const item = this._items[i];
    if (item.collected || !item.node.isValid) continue;
    if (item.hitTest(worldPos)) {
        if (item.isBlocked) {
            item.playBlockedShake();
            void AudioManager.instance.playEffect('sound/clickError');
            return;
        }
        this._onItemClicked?.(item);
        return;
    }
}
```

- 命中最上层的可点击/被遮挡物品即停止向下穿透（与原版一致：被遮挡的顶层物品吸收点击并抖动，不会点到下面）。
- 未命中任何物品：无操作。
- 这里传入的 `worldPos` 是 UI 坐标（`event.getUILocation()` 构造的 `Vec3`），与原版 `Part3Item.hitTest` 中 `convertToNodeSpaceAR` 配套使用。

## 五、GameLayer 唯一改动

在 `bindUINodes`（第七阶段重写后的版本）里，把 `BoardView` 挂到 `ndPart3` 并注入节点后，补一行交互守卫：

```ts
this._boardView.setInteractionGuard(
    () => this._model.status !== 'playing' || this._model.isPaused || this._model.isSettled
);
```

其余 `GameLayer` 代码（`onSceneItemClicked / onOrderCompleted / onBasketFull / refreshBasket / 解锁广告 / 磁铁 / GM / 引导 / 结算`）完全不变。`onSceneItemClicked` 中原来对 `res.target === 'blocked'` 的处理保留（模型理论兜底），被遮挡物品的点击在 `BoardView.handleTap` 内已被拦截，不会到达 `GameLayer`。

## 六、测试替身补充与自动化测试

### `Test/mocks/cc.mjs` 补充

- `Vec2` 类：`x, y`；`clone()`；静态 `Vec2.distance(a, b)`。
- `Rect` 类：`constructor(x=0,y=0,width=0,height=0)`；getter `xMin = x`、`xMax = x + width`、`yMin = y`、`yMax = y + height`。
- `PolygonCollider2D` 组件：`points: Vec2[] = []`（测试里可挂到子节点上作为多边形顶点来源）。
- `UITransform` 补充：
  - `convertToNodeSpaceAR(worldPos: {x,y,z?})`：mock 按简单规则返回局部坐标——取节点（或父节点）世界位置（`node.getWorldPosition()`）与缩放（`node.getWorldScale?.()` 或逐级 `scale.x/y`、这里为测试可控可简化为 `local = (world - nodeWorld) / nodeScale`，旋转忽略并在文档/测试中按无旋转场景断言）；若测试对具体坐标敏感，可在测试中直接用固定结点世界位置 (0,0)、缩放 (1,1) 让转换等价于 `world - nodePos`。
  - `getBoundingBoxToWorld()`：根据节点世界位置/逐级累加位置、缩放与 `contentSize`、`anchorPoint` 返回 `Rect`（mock 中父级缩放累乘即可，满足无旋转场景的遮挡测试）。
- `EventTouch` 扩展：
  - 构造参数支持 `{ touches?: MockTouch[]; location?: {x,y}; delta?: {x,y} }`；
  - `getTouches()` 返回 `touches` 数组（每个 touch 具备 `getUILocation(): Vec2`、`getUIDelta(): Vec2`）；`getUILocation()`、`getUIDelta()` 返回对应 Vec2；兼容无参旧构造。
- `EventMouse` 类：`getScrollY()` 返回配置值；`Node.EventType.MOUSE_WHEEL = 'mouse-wheel'`（若现有 mock 没有该静态字段需补上；同时确认 `TOUCH_START/MOVE/END/CANCEL` 已存在）。
- `Sprite`：确认有 `color` 属性（`setBlocked` 读写）；`UITransform.setAnchorPoint` 已有。
- `tween` 替身已支持同步推进 `.to/.by/.call/.start`（第七阶段补充）；`playBlockedShake` 只依赖 `.to().to().to().start()`，mock 需确保 `to(duration, { position: new Vec3(...) })` 会把 `node.position` 更新为最终值（若第七阶段 tween 未处理 position/scale 属性赋值，请补齐通用 `Object.assign` 或按属性应用）。

### `Test/helpers.ts` 补充

- `makeTouchEvent(touches | location, delta?)`、`makeMouseWheelEvent(scrollY)` 辅助构造；
- `installDefaultBundleLoader` 保持第七阶段对 Part1Item/Part2Item/物品资源/背景的实现；可新增选项让指定物品预制体带 `PolygonCollider2D` 子节点（用于测试多边形命中）或自定义节点尺寸（用于遮挡/重叠测试）；
- 提供 `setBoardViewport(view, { contentW, contentH, viewW, viewH })` 或直接在测试里给 `contentRoot` 的 `UITransform` 设置尺寸（如 1220×1560）与 `board`（`ndPart3`）设 720×1560，使拖拽 clamp 计算可控；
- 新增 `placePart3Item(view, item, x, y)` 等便捷函数可按需在测试中直接改节点位置后调用 `view.refreshOcclusionState()`。

### 新增/重写测试文件（同步根 `package.json` 的 `scripts.test`）

**Test/PolygonHitUtil.test.ts（新增）**
- `isPointInPolygon`：正方形/三角形内点返回 true、外点 false、顶点数 <3 返回 false、凹多边形凹槽中的点返回 false；
- `hitTestNode`：无多边形时按 `contentSize + anchor(0.5)` 矩形判断（节点原点处命中、超出边界不命中、自定义 anchor 时边界正确）；有多边形（≥3 点）时仅多边形内命中（矩形内但多边形外的“透明角落”不命中），且测试需使 `convertToNodeSpaceAR` 转换关系明确（如节点世界位置 (100,50)、缩放 1，worldPos 减去后判断）。

**Test/Part3Item.test.ts（新增）**
- `init(data)`：设置 `itemData`、`collected=false`、`isBlocked=false`、`active=true`、位置/缩放/角度与 `data` 一致（含 `scaleX/scaleY/angle` 缺省 1/1/0）、`itemSprite` 自动解析、带 `PolygonCollider2D`（≥3 点）子节点时 `hitPolygon` 被读取，否则为空数组；
- `hitTest`：未收集时按矩形/多边形命中；`collected=true` 或节点 `active=false` 时返回 false；无任何 UITransform 返回 false；
- `getWorldRect`：返回内缩 14% 的矩形（断言宽高与位置），最小宽高不低于 4；已收集或不可见返回 null；
- `setBlocked(true/false)`：`isBlocked` 切换且 `itemSprite.color` 变为 `(170,170,170,255)` / `(255,255,255,255)`；`itemSprite` 为空时不报错；
- `playBlockedShake`：tween 替身下节点最终回到 `(baseX, y)` 且中间经历 `baseX-8`、`baseX+8` 的 `position` 变更（mock 若同步执行只断言最终回到 `_baseX` 且不抛错也可）。

**Test/BoardView.test.ts（按原版交互重写/扩充）**
- 原有资源加载类测试适配并保留：背景回退顺序、物品预制体/贴图回退与缺失告警、并发 `buildBoard` 丢弃旧结果、物品按配置顺序添加（改断言 `Part3Item` 列表/容器子节点，无 contain 缩放断言）；
- `buildBoard` 后：`contentRoot.scale` 为 `(1,1,1)`、`contentRoot.position.x === bgPosX`；**不再应用 contain 缩放**（背景原图 1220×1560 时 `scale` 仍为 1）；物品节点均挂 `Part3Item` 且 `itemData.instanceId` 正确；不再给物品节点绑定 TOUCH_END（`node._listeners` 中无 TOUCH_END 或点击节点不直接触发回调）；
- 遮挡判定：两件物品重叠 ≥8% → 索引小的 `isBlocked === true`、索引大的 false；重叠 <8% 或仅边缘轻微接触（内缩 14% 后无交集）→ 不被遮挡；三件叠放时中间/底层按上层覆盖判断；`removeItem(上层)` 后下层 `isBlocked` 变回 false、颜色恢复、`getActiveItems()` 排除已收集；`collected=true` 物品不参与遮挡；
- 点击命中 `handleTap`（通过 `TOUCH_START` 后同点 `TOUCH_END` 事件或直接调用处理函数）：点中未遮挡物品 → `onItemClick` 收到该 `Part3Item`；点中两物品重叠处 → 只回调最上层；点中被遮挡物品 → 不回调、触发 `playBlockedShake`（节点位置变化）与 `sound/clickError` 音效（可用 AudioManager mock 断言或至少不报错）；点空白 → 不回调；
- 拖拽：单指按下 → 移动超过 10px → 抬手：`contentRoot.position` 随 `getUIDelta()` 平移、**不触发**点击回调；移动 ≤10px 抬手：不平移、触发点击（若命中物品）；
- 边界钳制：`contentRoot` 尺寸 1220×1560、棋盘视口 720×1560、scale 1：向右拖超过 250 被钳制在 250、向左 -250、y 钳制为 0；scale 2 时 maxX=860、maxY=780；
- 缩放：两指触摸移动改变 `_lastPinchDist` → `contentRoot.scale` 在 `[1.0, 2.2]` 内按比例变化并触发钳制；小于 1 钳到 1、大于 2.2 钳到 2.2；`MOUSE_WHEEL` 上滚放大、下滚缩小且钳制范围与位置；
- 交互守卫：`setInteractionGuard(() => true)` 后拖拽/缩放/滚轮/点击全部无效（位置、缩放、回调均不变化）；守卫恢复 false 后正常；
- `returnItemsToBoard`：按随机位置生成（`x ∈ [-220,220]`、`y ∈ [-450,70]`）并加入 `_items`、刷新遮挡（新物品压住旧物品时旧物品变灰）、可被 `handleTap` 命中；重复 `instanceId` 跳过；空数组无操作；等待期间 rebuild/销毁则放弃；
- `onDestroy` 后节点事件不再触发处理逻辑（可选）。

**Test/GameLayer.test.ts（适配点击模拟方式）**
- 第七阶段所有 `clickItemNode(root, instanceId)` 通过物品节点 `emit(TOUCH_END)` 模拟点击的辅助函数需改为原版输入路径：对 `ndPart3`（`boardView` 所在节点）依次触发 `TOUCH_START` 与同位置 `TOUCH_END`（使用增强后的 `EventTouch`，位置取物品节点或其子 `img` 的世界坐标，使其命中该物品），或直接构造点击世界坐标调用 `boardView.handleTap(worldPos)`（若保持 private 可在测试内 `(boardView as any).handleTap(worldPos)`；推荐前者以覆盖事件绑定）；
- 原断言保持不变并重新跑通：订单交付飞行动画、订单完成链、暂存篮与 FillBasketTip、放满即失败、复活/清篮退回（退回物品随机位置后通过 `getActiveItems()` 数量断言，不再按原 instanceId 节点名查找位置）、解锁订单/暂存槽、订单磁铁、暂停期间点击无效（现在由交互守卫在 BoardView 层拦截）、引导/提示/埋点、GM 直接通关、并发切关；
- 新增：暂停后（SetPopup 打开时）拖拽/滚轮/点击均不改变棋盘节点/模型；恢复后正常；被遮挡物品在 GameLayer 集成下点击不触发模型计数；
- 既有 `Part1Item/Part2Item/ProjectileUtil/GameModel` 测试保持不变。

## 七、运行验收

1. 打开 Cocos Creator 预览第 1 关（原版 GameLayer.prefab + 原版 Part1/Part2）：
   - 背景按原尺寸 1:1 铺满竖屏高度，左右两侧超出部分被裁剪（`ndPart3` 的 Mask 生效）；单指/鼠标按住拖拽可平移看到完整的“我的书房”背景；拖到边缘时停住不露出空白；**拖拽超过约 10px 后抬手不会误收集物品**，轻点才收集；
   - 双指捏合（真机/支持多点触摸的预览）或桌面鼠标滚轮缩放，范围 1.0～2.2，放大后仍可拖拽且边界被正确钳制；
2. 遮挡效果：第 1 关中有重叠摆放的物品，压在下面的物品显示为灰色；点击灰色物品会左右抖动并播放错误音效、不会被收集；把上面的物品收集/飞走或清篮退回后，下面物品恢复正常颜色且可点击；被遮挡物品位于上层重叠区域时点击只作用于最上面的那件；
3. 多边形命中：点击物品透明角落（PolygonCollider2D 多边形以外、矩形以内）不会收集该物品，点击物品主体则正常收集并飞向订单/暂存篮；
4. 复活/清篮退回：`FailPopup` 复活或 `FillBasketTipPopup` 清空暂存篮后，物品出现在棋盘下半区随机位置（不超出 `x∈[-220,220]`、`y∈[-450,70]`），遮挡状态即时刷新，可正常点击收集；
5. 暂停/结算锁定：打开 `SetPopup` 暂停时拖拽、缩放、点击物品均无反应；继续游戏后恢复；`WinPopup`/`FailPopup` 显示期间棋盘输入被锁定；
6. 第七阶段全部功能不回归：订单卡图标/计数/完成动画/补位自动抵扣、暂存篮图标/弹入、放满即失败、槽位广告解锁、订单磁铁、飞行动画与音效、结算、引导、第二关提示、GM（`?gm=1`）、相册、排行、存档/体力全部正常；
7. 控制台无报错；根目录 `npm test` 全部测试通过（含新增 `PolygonHitUtil.test.ts`、`Part3Item.test.ts` 与重写的 `BoardView.test.ts`、适配后的 `GameLayer.test.ts`）。

## 八、交付记录

完成后按以下格式记录：

- 新增/重写脚本与 `.meta` 处理（`PolygonHitUtil`、`Part3Item`、`BoardView` 重写；`GameLayer` 注入守卫一行；确认未改预制体）。
- 测试替身（`Vec2/Rect/PolygonCollider2D/EventTouch/EventMouse/UITransform 坐标与包围盒/Sprite color/tween position`）与 helpers 补充点。
- `npm test` 命令与结果统计（tests / pass / fail）。
- 逐项对照“运行验收”记录实际看到的结果；无法在编辑器中验证的项明确标为“未验证（仅自动化测试覆盖）”。
- 与原项目/本施工文档的差异说明（已知：`BoardView` 通过 `setInteractionGuard` 取代原版对 `GameModel.instance` 的直接访问，以适配本工程 GameLayer 持有模型实例的结构；`returnItemsToBoard` 使用原版随机位置；其余交互逻辑与参考工程一致）；与文档偏差若无写“无偏差”。

---

## 附：八个阶段完成后的整体状态

- 第 1 阶段：配置/模型/棋盘生成/切关骨架。
- 第 2 阶段：点击与收集闭环（交付/暂存/补位/胜负）。
- 第 3 阶段：真实 `config` 资源包、原版背景与物品美术。
- 第 4 阶段：`Root / EventManager / BaseComp / LayerManager / GameUIConfig` 界面框架与加载→首页→选关→玩法流程。
- 第 5 阶段：`StorageManager / UserData / AudioManager / PlatformManager / AnalyticsMock`、体力、结算与全部外围弹窗、相册、排行。
- 第 6 阶段：新手引导、第二关提示、侧边栏/反馈/占位弹窗、GM 调试面板、埋点补齐。
- 第 7 阶段：原版 `GameLayer.prefab`、`Part1Item / Part2Item` 订单卡与暂存篮、槽位模型（3 订单槽 / 7 暂存槽、广告解锁、订单磁铁）、`ProjectileUtil` 飞行动画与 `itemeffect` 音效。
- 第 8 阶段：原版棋盘交互（1:1 背景与 Mask 视口、拖拽平移、双指缩放、鼠标滚轮、边界钳制、遮挡判定与抖动提示、多边形精确命中、退回物品随机落点）。

至此，原项目的核心玩法、界面、存档、音效、平台 Mock、引导与调试工具均已复刻完成；如需继续打磨，可做的仅剩真实微信后台配置（真实广告位 ID、分享图、真机适配与埋点上报）或代码/资源体积优化等非结构性问题。
