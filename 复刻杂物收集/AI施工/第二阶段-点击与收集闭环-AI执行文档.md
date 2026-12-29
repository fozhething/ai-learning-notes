# 第二阶段 AI 执行文档：点击与收集闭环

## 交付目标

在第一阶段（关卡初始化与运行预览）已完成的基础上，为当前工程补上核心玩法闭环：玩家点击棋盘物品后，物品按规则交付当前订单或进入暂存篮；订单集齐后自动补位并用暂存篮自动抵扣；全部订单完成判胜，暂存篮装满且无处可放时判负。界面同步刷新订单进度、暂存篮和剩余物品，并给出可读的结果提示。

本次“完成”的标准：第 1、2 关可在主场景预览中手动点击走通规则，自动化测试覆盖点击、订单完成、暂存篮、连续自动抵扣、胜负判定与异常点击，且原有 34 个测试继续全部通过。

## 给执行 AI 的说明

- 工作目录：`e:\cocos\Cocos Project\杂物收集（复刻）`。
- 先阅读 `assets/scripts/` 下四个脚本与 `Test/` 下现有测试，再动手。
- 严格保持现有分层：**规则只在 GameModel，节点操作只在 BoardView，GameLayer 只做“转交模型 → 同步视图 → 提示结果”**。不要把规则判断写进视图，也不要在 GameModel 里引用 `cc`。
- 第一阶段已确认可用，本次不重做已有功能；不改 `ConfigLoader.ts`、不改 `assets/resources/levels/` 里的两份 JSON、不改主场景和预制体的结构。
- 新增/修改文件仅限：`assets/scripts/GameModel.ts`、`assets/scripts/BoardView.ts`、`assets/scripts/GameLayer.ts`、`Test/mocks/cc.mjs`、`Test/` 下的测试文件。

## 脚本与数据流

| 脚本 | 本次新增职责 | 不负责什么 |
|---|---|---|
| GameModel.ts | `boardItems` 棋盘剩余物品、`getActiveOrders()`、`clickItem(instanceId)` 判定交付/暂存/胜负、订单完成补位与暂存篮自动抵扣 | 不碰节点、不依赖 `cc`、不关心视图刷新 |
| BoardView.ts | 物品节点监听点击并回调 `onItemClick(instanceId)`；`removeItem(instanceId)` 移除并销毁单个物品节点 | 不判断是否匹配订单、不决定放篮子还是失败 |
| GameLayer.ts | 注入 `onItemClick`；收到点击后调用 `model.clickItem`、移除对应节点、刷新订单/篮子、在 `StatusLabel` 显示结果提示 | 不写任何规则判断、不直接改 `orderQueue` / `basketItems` |

调用顺序：物品节点 `TOUCH_END` → `BoardView.onItemClick(instanceId)` → `GameLayer._handleItemClick` → `GameModel.clickItem` → `BoardView.removeItem` → `GameLayer._refreshLevelUI()`（订单 + 篮子）→ `StatusLabel` 提示。

## 规则与数据约定

### 激活订单

- “激活订单”指 `orderQueue` 中前 `N` 个，`N = Math.max(1, activeOrderSlots || 1)`，通过 `GameModel.getActiveOrders()` 提供。
- 订单完成后从 `orderQueue` 中移除，后面的订单依次前移补位；`currentOrder` 始终同步为 `orderQueue[0]`（队列空时为 `null`）。
- 是否匹配只按 `type` 判断，不区分 `assetId`。

### 状态枚举

```ts
export type GameStatus = 'idle' | 'playing' | 'win' | 'fail';
```

| 状态 | 含义 |
|---|---|
| `idle` | 未进关 |
| `playing` | 本局进行中，只在此状态响应点击 |
| `win` | 全部订单完成 |
| `fail` | 暂存篮已满且点击物品无法交付任何激活订单 |

### GameModel 数据结构

```ts
export interface BoardItemState {
    instanceId: string;
    type: string;
    assetId: string;
}

export interface ClickResult {
    target: 'order' | 'basket' | 'none'; // order=交付订单，basket=进暂存篮，none=无效点击或暂存篮已满
    item: BoardItemState | null;         // 被点击并从棋盘移除的物品；无效点击为 null
    completedOrderTypes: string[];       // 本次点击导致完成的订单类型（含自动抵扣带来的连续完成）
    consumedFromBasket: BasketItemState[]; // 本次点击期间从暂存篮自动取用并交付的物品
    status: GameStatus;                  // 点击后的本局状态
}
```

### GameModel 接口

```ts
public boardItems: BoardItemState[] = [];          // 每次 initLevel 从 config.content 拷贝（不共享引用）
public getActiveOrders(): OrderState[];            // 队列前 N 个
public clickItem(instanceId: string): ClickResult; // 规则唯一入口
```

`initLevel(config)` 除原有字段外，还需：

- `boardItems` 由 `config.content || []` 逐项复制 `instanceId / type / assetId`，不修改入参配置对象；
- 每次进关重置 `boardItems`、`basketItems`、订单计数与 `status = 'playing'`。

### clickItem 判定顺序（必须严格按此实现）

1. 若 `status !== 'playing'`，直接返回无效结果：`target: 'none'`、`item: null`、`status` 为当前状态，不改任何数据。
2. 在 `boardItems` 中按 `instanceId` 查找；找不到同样返回无效结果。
3. 找到后先从 `boardItems` 移除该物品，放入结果的 `item`。
4. 在 `getActiveOrders()` 中按 `type` 查找第一个 `collectedCount < targetCount` 的订单：
   - **命中**：`target = 'order'`，该订单 `collectedCount += 1`。
     - 若达到 `targetCount`：将该订单从 `orderQueue` 移除，类型记入 `completedOrderTypes`；若 `orderQueue` 已空则 `status = 'win'`；否则执行“暂存篮自动抵扣循环”（见下）。
   - **未命中**：若 `basketItems.length < basketCapacity`，`target = 'basket'`，把物品 `{ instanceId, type, assetId }` 压入 `basketItems`。
   - **未命中且暂存篮已满**（`basketItems.length >= basketCapacity`，容量为 0 时同样视为已满）：`target = 'none'`，`status = 'fail'`，物品不再进入篮子（已从棋盘移除）。
5. 每次 `clickItem` 结束前同步 `currentOrder = orderQueue[0] ?? null`，并回填 `result.status`。

### 暂存篮自动抵扣循环

仅在某订单完成、新订单补位后触发，规则：

- 循环条件：`status === 'playing'`。
- 每轮遍历 `getActiveOrders()` 中未完成的订单，找到第一个类型能在 `basketItems` 中匹配的物品：
  - 从 `basketItems` 移除该物品并记入 `consumedFromBasket`；
  - 对应订单 `collectedCount += 1`；
  - 若达到 `targetCount`，按“订单完成”处理：从 `orderQueue` 移除、类型记入 `completedOrderTypes`、队列空则 `status = 'win'`；
  - 本轮结束，重新开始下一轮。
- 一轮遍历找不到任何可匹配的“激活订单 + 篮球物品”组合时停止。
- 注意：`getActiveOrders()` 返回的是队列切片拷贝，移除订单后不影响遍历安全；需在移除订单后重新获取激活订单再继续。

### 视图约定

BoardView：

- 新增 `public onItemClick: ((instanceId: string) => void) | null = null;`
- 实例化物品节点时用局部常量保存 `instanceId`，监听 `Node.EventType.TOUCH_END`，回调 `this.onItemClick?.(instanceId)`。点击逻辑不做任何条件判断。
- 新增 `public removeItem(instanceId: string): boolean`：按节点名找到子节点，先 `this.node.removeChild(node)` 再 `node.destroy()`，找不到返回 `false`。

GameLayer：

- 创建 `BoardView` 后注入 `this._boardView.onItemClick = (instanceId) => this._handleItemClick(instanceId);`
- `_refreshLevelUI` 中订单显示改用 `model.getActiveOrders()`（显示文本格式保持原样）。
- `StatusLabel` 文案与颜色约定（可在实现中增加中间态，但以下必须满足）：

| 场景 | 文案 | 颜色类型 |
|---|---|---|
| 进关加载中 | `正在进入第 N 关…` | normal |
| 进关成功 / 初始化 | 空字符串 | normal |
| 加载失败 / 初始化失败 | 保持第一阶段已有文案 | error |
| 交付后订单未完成 | `已交付：{物品中文名}` | normal |
| 放入暂存篮 | `已暂存：{物品中文名}（{已用}/{容量}）` | normal |
| 有订单完成且未胜利 | `订单完成：{完成订单中文名，多个用顿号连接}` | success |
| 全部订单完成 | `通关成功！` | success |
| 暂存篮已满失败 | `暂存篮已满，挑战失败` | error |

颜色建议：normal `(120,110,100)`、error `(180,60,50)`（已有测试依赖此错误色）、success `(60,140,80)`，alpha 均为 255。物品中文名沿用现有 `ITEM_NAMES` 映射，未配置时显示 `type` 原值。胜利/失败提示优先于“订单完成”提示。

- `_handleItemClick` 只处理 `result.item !== null` 的情况：移除节点、刷新界面、设置提示、`console.log` 记录 `instanceId`、去向和状态；无效点击静默忽略，不改界面。

### 测试基础设施约定

- `Test/mocks/cc.mjs` 的 `Node` 需要补充静态事件名，供脚本与测试使用：

```js
Node.EventType = { TOUCH_START: 'touch-start', TOUCH_END: 'touch-end', TOUCH_CANCEL: 'touch-cancel' };
```

- 测试中用 `itemNode.emit(Node.EventType.TOUCH_END)` 模拟点击物品；按钮仍用 `Button.EventType.CLICK`。

### 参考样例（便于单测构造小配置）

```json
{
  "levelId": 90,
  "levelName": "闭环测试",
  "activeOrderSlots": 1,
  "basketCapacity": 1,
  "orders": [
    { "type": "pencil", "count": 1 },
    { "type": "eraser", "count": 1 }
  ],
  "content": [
    { "instanceId": "p1", "type": "pencil", "assetId": "pencil", "x": 0, "y": 0 },
    { "instanceId": "e1", "type": "eraser", "assetId": "eraser", "x": 0, "y": 0 },
    { "instanceId": "r1", "type": "ruler", "assetId": "ruler", "x": 0, "y": 0 }
  ]
}
```

按激活订单 `pencil 0/1`、篮子容量 1 推演：先点 `r1` → 进篮子 `1/1`；再点 `e1` → 不匹配当前订单且篮满 → 失败。若先点 `e1` 进篮（`1/1`）再点 `p1` → 完成 pencil，eraser 订单补位，自动从篮子取走 `e1` 完成 eraser → 胜利，`basketItems` 为空，`consumedFromBasket` 含 `e1`。

## 需要新增的自动化测试

在现有 `Test/` 四个测试文件中补充（保持原有 34 条全部通过）：

### GameModel.test.ts

1. `initLevel` 把 `content` 复制到 `boardItems`，修改模型物品不影响入参配置。
2. 点击匹配激活订单的物品：`target === 'order'`、`item` 正确、`collectedCount + 1`、`status === 'playing'`。
3. 点击不匹配物品进入篮子：`target === 'basket'`、`basketItems` 增加、`getEmptyBasketSlotCount()` 减少。
4. 篮满后点击不匹配物品：`target === 'none'`、`status === 'fail'`，物品已从 `boardItems` 移除，之后任何点击返回 `item === null` 且状态不变。
5. 不存在的 `instanceId`：返回 `item === null`、`target === 'none'`，模型数据不变。
6. 订单完成后：该订单从 `orderQueue` 移除、`currentOrder` 指向下一单、`completedOrderTypes` 记录类型；若队列清空 `status === 'win'`。
7. 多订单槽（`activeOrderSlots: 2`）：匹配第二个激活订单也能交付；完成第一个后下一单补位。
8. 新订单补位自动抵扣：篮中同类型物品被取走抵扣，`consumedFromBasket` 记录；若连续满足后续订单，`completedOrderTypes` 连续记录直至 `win`。
9. 篮子容量为 0 时点击不匹配物品直接 `fail`。
10. `win` / `fail` 后 `clickItem` 不再改变任何数据。
11. `getActiveOrders()` 在 `activeOrderSlots` 大于订单数、订单已清空时返回合理切片（不报错）。

### BoardView.test.ts

1. 物品节点触发 `TOUCH_END` 时，`onItemClick` 收到对应 `instanceId`；点击第二个物品回调其自己的 id。
2. `removeItem` 移除并销毁指定节点并返回 `true`，节点从棋盘 children 中消失；重复移除或移除不存在 id 返回 `false`。
3. `buildBoard` 重建后旧节点点击不再触发回调（旧节点已销毁且被替换）。

### GameLayer.test.ts

1. 第 1 关点击 `p1`：订单标签变为 `当前订单：铅笔 1/2`，棋盘剩 3 个节点，`p1` 节点被销毁，状态文本为 `已交付：铅笔`，再次点击已销毁物品的 id 无变化。
2. 第 1 关完整通关流程：依次点 `e1`、`r1`（进篮，标签 `暂存篮：1/2`、`2/2`）→ `p1`（`铅笔 1/2`）→ `p2`（铅笔完成 → eraser 补位自动抵扣 `e1` 完成 → ruler 补位自动抵扣 `r1` 完成 → 胜利）：最终 `当前订单：无`、`暂存篮：0/2`、棋盘清空、状态文本 `通关成功！`，且提示色为 success。
3. 失败流程（使用加载器返回自定义小配置，规则同上文样例）：先点 `e1` 进篮，再点 `r1` 触发失败：状态文本 `暂存篮已满，挑战失败`，颜色为 error；失败后继续点击其余物品无任何变化。
4. 切关重置：失败或通关后调用 `enterLevel(1)`，订单、暂存篮、状态文本与物品恢复初始显示，可重新开始点击。
5. 订单完成但未胜利时，提示为 `订单完成：{中文名}`（例如第 1 关点 `p2` 完成铅笔但后续还没走完的场景，或使用自定义配置验证）。

## 运行验收

1. 在 Cocos Creator 中从 `assets/main.scene` 预览：默认进入第 1 关，点击 `e1`、`r1` 进入暂存篮，标签分别变为 `已暂存：橡皮（1/2）`、`已暂存：尺子（2/2）`，对应节点消失；点击 `p1`、`p2` 后看到订单补位、暂存篮自动清空、最终显示 `通关成功！`。
2. 第 2 关（2 个订单槽、3 个篮槽）：点击 `c1`、`c2` 交付糖果订单；点击 `j1` 等非当前激活订单物品进入暂存篮；标签 `当前订单：...` 同时显示两条激活订单且各自计数正确。
3. 失败场景可在自动化测试中验证；如需在编辑器手动验证，临时把 `level_1.json` 的 `basketCapacity` 改为 0 或减少可交付物品，验证后改回原值。
4. 在 `Test/` 目录执行 `npm test`，原有 34 条与新增测试全部通过，无失败、无跳过。
5. 切换关卡（第 1 关 ↔ 第 2 关、重复进入同一关）后，点击从零开始，不残留上一次的计数、篮内物品或胜负状态。

## 交付记录

完成后按以下格式记录，区分“代码检查”与“实际运行结果”：

- 修改文件清单与每个文件的改动要点。
- `Test` 执行命令与完整结果统计（tests / pass / fail）。
- 逐项对照“运行验收”记录实际看到的结果；未在编辑器中验证的项目要明确标为“未验证（仅自动化测试覆盖）”。
- 规则实现与本文档的偏差说明（若无则写“无偏差”）。
