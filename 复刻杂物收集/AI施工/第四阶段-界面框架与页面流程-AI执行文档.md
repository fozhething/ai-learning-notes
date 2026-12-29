# 第四阶段 AI 执行文档：界面框架与页面流程

## 交付目标

在第三阶段（真实美术与真实关卡配置）已完成的基础上，按原项目的界面框架搭起完整页面流程，并替换第三阶段留下的“第 1 关 / 第 2 关”测试按钮：

1. **脚本目录与分层对齐原项目**：`core / game / ui / layers` 四个目录，移动脚本时连同 `.meta` 一起移动（保留 uuid，原预制体绑定才不会丢）。
2. **引入原项目 UI 框架**：`EventManager`、`BaseComp`、`GameUIConfig`、`LayerManager`、`Root`；场景根节点由 `GameLayer` 改为 `Root`。
3. **原版页面进入流程**：主场景启动 → `Root` 打开 `LoadingLayer`（原版加载页预制体 `resources/prefab/LoadingLayer.prefab`）→ 显示进度并预加载核心 Bundle 与配置 → 自动进入 `HomeLayer`（原版首页预制体 `assets_bundle/prefab/layer/HomeLayer.prefab`）→ 开始游戏进入 `GameLayer`，或进入 `LevelLayer`（原版选关预制体 `assets_bundle/prefab/layer/LevelLayer.prefab`，315 关分页）选择已解锁关卡进入 `GameLayer`。
4. **页面可返回**：`GameLayer` 增加“返回首页”按钮；通关后本局进度更新（解锁下一关、当前关前移），返回首页后显示最新关卡，选关页可见解锁变化。
5. 第三阶段的玩法规则、真实背景、真实物品、真实关卡名/订单名全部保持不变；`npm test` 全部通过（旧测试按目录新路径更新 + 新增框架测试）。

本阶段“完成”的标准：在编辑器从 `assets/main.scene` 预览，能看到“加载页 → 首页 → 选关页 / 玩法页 → 返回首页”的完整流转，控制台无 Missing Script、无资源报错。

## 给执行 AI 的说明

- 工作目录：`e:\cocos\Cocos Project\杂物收集（复刻）`。
- 参考工程（只读参考，禁止改动）：`E:\cocos\Cocos Project\疯狂收杂物3_8_8ts\疯狂收杂物`。
- 测试位于工程根目录 `Test/`，在根目录执行 `npm test`；测试配置在根 `package.json` 的 `scripts.test`。
- 保持分层：**规则只在 GameModel；资源加载只在 ConfigLoader / AssetsManager；节点操作只在 BoardView / 各 Layer；GameLayer 不写规则**。GameModel 仍不依赖 `cc`。
- 本阶段**不做**：真实存档（localStorage）、体力消耗/恢复、音效与背景音乐、平台适配/广告/分享、真实结算弹窗（Win/Fail）、设置/相册/排行/反馈/侧边栏弹窗、引导、GM、原版 `GameLayer.prefab` 及 `Part1Item/Part2Item` 真实订单与暂存篮 UI、拖拽缩放/遮挡/多边形命中。这些分别留到第五、第六阶段。
- 本阶段为支撑首页/选关页，引入一个**简化内存版 `UserData`**（无存储、无体力逻辑），并在第四阶段末统一说明第五阶段如何替换其内部实现。

## 一、脚本目录整理（先做，连同 `.meta` 一起移动）

原项目美术/预制体已经完整存在，不需要再复制任何资源。测试里引用脚本的路径要同步更新。

| 现在的位置 | 调整后位置 | meta / uuid 要求 |
|---|---|---|
| `assets/scripts/AssetsManager.ts` | `assets/scripts/core/AssetsManager.ts` | 原 meta 一起移动 |
| `assets/scripts/ConfigLoader.ts` | `assets/scripts/core/ConfigLoader.ts` | 原 meta 一起移动 |
| `assets/scripts/GameModel.ts` | `assets/scripts/game/GameModel.ts` | 原 meta 一起移动 |
| `assets/scripts/BoardView.ts` | `assets/scripts/game/BoardView.ts` | 原 meta 一起移动 |
| `assets/scripts/Part3Item.ts` | `assets/scripts/game/Part3Item.ts` | 原 meta 一起移动（uuid `f17798c1-3270-5572-b9b9-4827b410e484`，物品预制体依赖） |
| `assets/scripts/GameLayer.ts` | `assets/scripts/layers/GameLayer.ts` | 保留现有 meta（uuid `d1000000-0000-4000-8000-000000000004`） |

新增脚本及位置：

| 文件 | 说明 | meta / uuid 要求 |
|---|---|---|
| `assets/scripts/core/EventManager.ts` | 全局事件中心 | 新 meta 即可 |
| `assets/scripts/core/Root.ts` | 场景入口 | **从参考工程复制 `Root.ts.meta`**（uuid `c0000000-0000-4000-8000-000000000001`），与 main.scene 绑定 |
| `assets/scripts/core/UserData.ts` | 简化内存版玩家进度 | 新 meta 即可 |
| `assets/scripts/ui/BaseComp.ts` | UI 视图基类 | 新 meta 即可 |
| `assets/scripts/ui/GameUIConfig.ts` | UI 编号 / 层级 / 预制体配置 | 新 meta 即可 |
| `assets/scripts/ui/LayerManager.ts` | 分层 UI 管理器 | 新 meta 即可 |
| `assets/scripts/layers/LoadingLayer.ts` | 加载页 | **从参考工程复制 `LoadingLayer.ts.meta`**（uuid `f530c667-c7a8-5222-99ba-0889e25c1ff2`） |
| `assets/scripts/layers/HomeLayer.ts` | 首页 | **从参考工程复制 `HomeLayer.ts.meta`**（uuid `68e37283-4bb3-5881-a5d6-51781b1cfe42`） |
| `assets/scripts/layers/LevelLayer.ts` | 选关页 | **从参考工程复制 `LevelLayer.ts.meta`**（uuid `e6d4fb0e-1889-5608-adcc-cd4363a7b884`） |

> 关键：这三个原版预制体根节点挂载的脚本组件类型分别是 `f530cZnx6hSIpm6CIniXB/y`（LoadingLayer）、`68e37KDS7NYgaXWUXgbHP5C`（HomeLayer）、`e6d4fsOGIlWCK3MzUNjp7iE`（LevelLayer）。必须通过复制原 `.meta` 保住 uuid，预制体才能绑定到新脚本；否则出现 Missing Script。
> 参考预制体 `assets_bundle/prefab/layer/GameLayer.prefab` 绑定的原版 GameLayer（uuid `0ef2bb...`）本阶段**不使用**，保持原文件不动。

业务代码里的相对导入路径随目录调整（如 `layers/GameLayer.ts` 引用 `../game/GameModel`、`../core/ConfigLoader` 等）；测试文件同理（`../assets/scripts/core/ConfigLoader` 等）。

## 二、脚本职责与调用关系

| 脚本 | 职责 | 依赖 |
|---|---|---|
| `EventManager.ts` | 全局事件发布/订阅（on/once/off/targetOff/emit） | 无 |
| `BaseComp.ts` | 所有 UI 页面的基类：`uiId`、`onAdded(params?)`、`onRemoved()`、`closeSelf()`；销毁时自动 `targetOff(this)` | cc、EventManager、GameUIConfig |
| `GameUIConfig.ts` | `LayerType`、`UIID`、`GameUIConfig`：每个界面属于哪一层、从哪个 Bundle 加载哪个预制体 | 无 |
| `LayerManager.ts` | 创建四个层节点（UI/PopUp/Dialog/Notify），按 `UIID` 加载预制体、打开/复用/关闭、toast；本阶段额外支持 `registerFactory` 注册“代码构建层” | cc、AssetsManager、BaseComp、GameUIConfig |
| `Root.ts` | 场景入口：分辨率适配；初始化 LayerManager 并注册 GameLayer 工厂；打开 LoadingLayer；提供 `bootstrapGame` 预加载 | cc、AssetsManager、ConfigLoader、LayerManager、GameUIConfig、GameLayer |
| `UserData.ts` | 简化内存版进度：当前关、最大解锁关、星级/最佳用时、能量（恒定）、`completeLevel` | EventManager |
| `LoadingLayer.ts` | 加载页：进度条 + 隐藏马甲 Logo；跑 `Root.bootstrapGame`，完成后关自己开首页 | BaseComp、Root、LayerManager |
| `HomeLayer.ts` | 首页：刷新关卡/能量显示；开始游戏、选关、其余入口提示“暂未开放” | BaseComp、UserData、EventManager、LayerManager |
| `LevelLayer.ts` | 选关页：315 关分页网格（3×4/页），锁定/解锁状态与回调 | BaseComp、ConfigLoader、UserData、LayerManager、AssetsManager |
| `GameLayer.ts` | 第三阶段的玩法界面：改为继承 BaseComp，由 LayerManager 以 `{ level }` 参数打开 | BaseComp、ConfigLoader、GameModel、BoardView、UserData、LayerManager |

页面流转：

```
main.scene Canvas（挂 Root）
  └─ Root.start()
       ├─ LayerManager.init(canvas)
       ├─ LayerManager.registerFactory(UIID.GameLayer, 代码构建 GameLayer 节点)
       └─ LayerManager.open(UIID.LoadingLayer)
            └─ LoadingLayer.onAdded()
                 ├─ Root.bootstrapGame(onProgress)：preload ['resources','config','assets_bundle'] → ConfigLoader.loadAll()
                 └─ 完成后 close(LoadingLayer) → open(HomeLayer)
                      ├─ btnStart → open(GameLayer, { level: UserData.data.currentLevel }) → close(HomeLayer)
                      ├─ btnMoreLevel → open(LevelLayer)
                      │     └─ 点击已解锁关卡 → open(GameLayer, { level }) → close(LevelLayer) → close(HomeLayer)
                      └─ GameLayer「返回首页」→ close(GameLayer) → open(HomeLayer)
```

## 三、各脚本详细要求

### core/EventManager.ts

直接按参考工程 `scripts/core/EventManager.ts` 实现：

- `export enum GameEvent`：保留原项目完整枚举（CONFIG_LOADED、GAME_ENTER、RETURN_HOME、LOADING_PROGRESS、ENERGY_CHANGED、LEVEL_PROGRESS_CHANGED、ALBUM_PHOTO_UNLOCKED、SETTING_CHANGED、LEVEL_INIT_DONE、ITEM_CLICKED、…、SHOW_NOTIFY 等，1:1 照抄）。
- 单例 `EventManager.instance`（构造函数保持可 `new EventManager()` 便于测试隔离）。
- `on`：同一 `(callback, target)` 去重；`once`：只触发一次；`off` 精确移除；`targetOff(target)` 移除该目标所有监听；`emit` 先拷快照再遍历，once 触发后移除，回调里增删监听不影响本轮。

### ui/BaseComp.ts

与参考工程一致：

```ts
@ccclass('BaseComp')
export class BaseComp extends Component {
    public uiId: UIID | null = null;
    public onAdded(params?: any): void | Promise<void> {}
    public onRemoved(): void { EventManager.instance.targetOff(this); }
    protected onDestroy(): void { EventManager.instance.targetOff(this); }
    public closeSelf(): void {
        if (this.uiId) {
            (globalThis as any).__layerManager?.close(this.uiId);
        } else {
            this.node.destroy();
        }
    }
}
```

### ui/GameUIConfig.ts

按参考工程 `scripts/ui/GameUIConfig.ts` 原样实现 `LayerType`、`UIID`、`UIConfigItem`、`GameUIConfig`（全部条目照抄，路径均已在工程资源中存在）。
注意：`GameUIConfig[UIID.GameLayer]` 仍写原版路径 `assets_bundle:prefab/layer/GameLayer`，但本阶段**不要加载该预制体**——`LayerManager.open` 优先使用通过 `registerFactory` 注册的工厂（见下），该条目留待后续接入原版 GameLayer UI 时启用。

### ui/LayerManager.ts

以参考工程 `scripts/ui/LayerManager.ts` 为基础，新增工厂注册能力：

```ts
export type LayerFactory = () => Node;

export class LayerManager {
    public static get instance(): LayerManager; // 单例；首次创建时设置 globalThis.__layerManager = this（供 BaseComp.closeSelf 使用）

    public init(canvasNode: Node): void;
    // 创建/复用 4 个层节点：LayerUI、LayerPopUp、LayerDialog、LayerNotify
    // 每个层节点：带 UITransform(720×1560) + Widget（上下左右贴边、alignMode=ON_WINDOW_RESIZE），追加到 canvas 末尾

    public registerFactory(uiId: UIID, factory: LayerFactory): void;

    public open(uiId: UIID, params?: any): Promise<Node | null>;
    // 1. 已打开且节点有效：active=true、提到父节点最上层、await onAdded(params)、返回该节点
    // 2. _loading 中（并发重复打开）：返回 null
    // 3. 记录 _loading；节点来源：优先 _factories.get(uiId) 创建，否则按 GameUIConfig 用 AssetsManager 加载预制体 instantiate
    // 4. 加入对应层父节点（层级由 GameUIConfig[uiId].layer 决定），记录 _opened
    // 5. 取节点上的 BaseComp：设置 uiId 并 await onAdded(params)
    // 6. 任何异常：console.error(`[LayerManager] Failed to open ${uiId}:`, e) 并返回 null；finally 移除 _loading
    // 注意：工厂创建节点时若未挂载组件，由工厂负责挂好（Root 注册的 GameLayer 工厂会 addComponent(GameLayer)）

    public close(uiId: UIID): void;
    // 从 _opened 删除；节点有效则调用 BaseComp.onRemoved() 并 destroy

    public closeAllPopups(): void;   // 关闭 PopUp / Dialog 层已打开界面（调用 onRemoved + destroy）
    public async toast(message: string): Promise<void>;
    // 与参考工程一致：从 resources 加载 common/prefab/notify，设文本、上浮淡出后销毁；加载失败 console.log('[Toast]', message)
}
```

toast 依赖 `resources/common/prefab/notify.prefab`（已在工程中），使用 `instantiate / Label / UIOpacity / tween / Vec3`。

### core/Root.ts

参考工程 `scripts/core/Root.ts` 适配（去掉 PlatformManager / AudioManager / UserData.load）：

- `onLoad()`：调用 `_applyResolution()` 并 `view.on('canvas-resize', ...)`；`onDestroy()` 时 `view.off(...)`。分辨率策略与第三阶段 `GameLayer._applyResolution` 完全一致（宽高比 >0.62 → `SHOW_ALL`；> 设计比例 → `FIXED_HEIGHT`；否则 `FIXED_WIDTH`；窗口尺寸无效 → `SHOW_ALL`）。
- `start()`（async）：
  1. `LayerManager.instance.init(this.node)`；
  2. 注册 GameLayer 工厂：
     ```ts
     LayerManager.instance.registerFactory(UIID.GameLayer, () => {
         const node = new Node('GameLayer');
         node.layer = Layers.Enum.UI_2D;
         node.addComponent(UITransform).setContentSize(720, 1560);
         node.addComponent(GameLayer);
         return node;
     });
     ```
  3. `await LayerManager.instance.open(UIID.LoadingLayer)`。
- `public static async bootstrapGame(onProgress?: (ratio: number) => void): Promise<void>`：
  1. `await AssetsManager.instance.preloadCoreBundles((r) => onProgress?.(r * 0.7))`；
  2. `await ConfigLoader.loadAll()`；
  3. `onProgress?.(1.0)`。
  本阶段**不调用** `AudioManager.playMusic`。

### core/AssetsManager.ts（小改动）

新增方法：

```ts
/** 顺序预加载核心 Bundle（默认 ['resources', 'config', 'assets_bundle']），每完成一个回调 (i+1)/n */
public async preloadCoreBundles(onProgress?: (ratio: number) => void, names?: string[]): Promise<void>;
```

其余现有方法（loadBundle 去重缓存、loadAsset、loadPrefab、loadSpriteFrame）保持不变。

### core/UserData.ts（第四阶段临时简化版）

沿用原项目单例与字段命名，内部先不做存储与体力逻辑（第五阶段替换）：

```ts
export interface UserDataShape {
    energy: number;                 // 默认 5
    maxEnergy: number;              // 默认 5
    currentLevel: number;           // 默认 1
    maxUnlockedLevel: number;       // 默认 1
    levelStars: Record<number, number>;      // 默认 {}
    levelBestTimes: Record<number, number>;  // 默认 {}
    unlockedPhotos: string[];       // 默认 []
}

export class UserData {
    public static readonly ENERGY_RECOVER_SECONDS = 300;
    public static get instance(): UserData; // 单例
    public data: UserDataShape;             // 初始为默认值

    public load(): void;              // 本阶段空实现（留接口）
    public refreshEnergyRecovery(): void; // 本阶段空实现
    public consumeEnergy(amount: number): boolean; // 本阶段恒返回 true，不扣减
    public completeLevel(level: number): void;
    // maxUnlockedLevel = max(maxUnlockedLevel, level + 1)（不超过 315）；
    // if (level >= currentLevel) currentLevel = min(315, level + 1)；
    // EventManager.instance.emit(GameEvent.LEVEL_PROGRESS_CHANGED)
}
```

> 说明：本阶段能量恒满（`energy === maxEnergy`），首页显示“已满”，不阻断试玩。星级/最佳用时本阶段不写入，选关页显示 0 星即可。

### layers/LoadingLayer.ts

按参考工程 `scripts/layers/LoadingLayer.ts` 实现（必须保留 `@ccclass('LoadingLayer')` 与复制来的 meta uuid）：

- `extends BaseComp`；`@property(ProgressBar) public loadingBar: ProgressBar | null = null;`。
- `onAdded()`：
  - 仅显示 `img_fkszw`，隐藏其余马甲 Logo 子节点（`img_zjkx`、`img_wlyn`、`img_yzcyg`、`img_kxbxt`、`img_hjzzz`、`img_wzsmf`、`img_btzzz`、`img_jnysh`、`img_nxsgj`，节点不存在则跳过）；
  - `loadingBar` 为空时取子节点 `ProgressBar` 组件；进度文字取子节点 `Label`；
  - `setProgress(0.05)` → `await Root.bootstrapGame((ratio) => this.setProgress(ratio))` → `setProgress(1)`；
  - 成功后 `this.scheduleOnce(() => { LayerManager.instance.close(UIID.LoadingLayer); LayerManager.instance.open(UIID.HomeLayer); }, 0.15)`；
  - 失败：`console.error('[LoadingLayer] bootstrap failed:', e)`，进度文字改为 `加载失败，请重试`。
- `setProgress(ratio)`：`clamp(0, 1)` 写入 `ProgressBar.progress`。

### layers/HomeLayer.ts

以参考工程 `scripts/layers/HomeLayer.ts` 为基础，**去掉** `AudioManager`、`PlatformManager` 调用，其余结构与节点路径保持一致：

- `extends BaseComp`，`@ccclass('HomeLayer')`，保留原 uuid meta。
- `onAdded()`：
  - 隐藏其它马甲 Logo、显示 `img_fkszw`；
  - 取节点引用：`ndTop/ndEnergy/labEnergy`、`ndTop/ndEnergy/labTime`、`labLevel`、`btnAlbum/AlbumUnread`；隐藏 `ndEnergyAct`、`ndTop/ndPlayHint`、`ndTop/btnFeedback`；显示 `btnMoreLevel/ndNewLevel`；
  - 首次绑定点击（用 `bindClick(path, handler)`：有 Button 用 `Button.EventType.CLICK`，否则 `Node.EventType.TOUCH_END`）：
    - `btnStart` → `onClickStartGame`；
    - `btnMoreLevel` → `onClickLevelSelect`；
    - `btnAlbum`、`btnRank`、`ndTop/btnSet`、`ndTop/btnSidebar`、`ndTop/btnShare`、`ndTop/ndEnergy` → 统一 `LayerManager.instance.toast('暂未开放')`（第五/六阶段再接对应弹窗与分享）；
  - `refreshUI()`：能量 `labEnergy = '${energy}'`；`energy >= maxEnergy` 时 `labTime = '已满'`（本阶段恒满）；`labLevel = '第 ${currentLevel} 关'`；`AlbumUnread.active = unlockedPhotos.length > 0`；
  - 监听 `EventManager.instance.on(GameEvent.LEVEL_PROGRESS_CHANGED, this.refreshUI, this)` 与 `GameEvent.ENERGY_CHANGED`；不启动定时器。
- `onRemoved()`：`super.onRemoved()`（基类会 targetOff）。
- `onClickStartGame()`（async）：`const level = UserData.instance.data.currentLevel; await LayerManager.instance.open(UIID.GameLayer, { level }); LayerManager.instance.close(UIID.HomeLayer);`（本阶段不消耗体力）。
- `onClickLevelSelect()`：`void LayerManager.instance.open(UIID.LevelLayer)`。

### layers/LevelLayer.ts

以参考工程 `scripts/layers/LevelLayer.ts` 为基础，去掉 `AudioManager` 调用，其余布局与节点约定保持一致：

- `extends BaseComp`，`@ccclass('LevelLayer')`，保留原 uuid meta；`PAGE_SIZE = 12`。
- `onAdded()`：
  - `ndTop/btnExit` 点击 → `closeSelf()`；
  - `ndTop/btnDetail` 点击 → `LayerManager.instance.toast('暂未开放')`（星级规则弹窗留到第五阶段）；
  - 关卡数据来自 `ConfigLoader.getLevelConfigs()`（下文 ConfigLoader 新增的静态方法，返回 `LevelSummaryConfig[]` 副本）；总页数 `ceil(total / 12)`（315 关 → 27 页）；初始页按 `UserData.data.currentLevel` 定位；
  - `setupGridAndPagination()`、`renderPage()`、`createPageButton()`、`updatePageButtonState()`、`onClickPrevPage()`、`onClickNextPage()` 与参考工程一致（含分页条 `ndPagination` 动态创建、分页按钮用 `assets_bundle:texture/main/btn_base04` 切图、禁用 `ndListView` 的 Mask、复制 `ndItem` 模板并按 `labLevel/labName/ndStar/imgStar{s}2/labTime` 渲染）；
  - 已解锁判定 `cfg.level <= UserData.data.maxUnlockedLevel`；已解锁点击 → `onSelectLevel(cfg.level)`；未解锁点击 → `LayerManager.instance.toast('请先通关前置关卡')`；
  - `onSelectLevel(level)`（async）：`await LayerManager.instance.open(UIID.GameLayer, { level }); LayerManager.instance.close(UIID.LevelLayer); LayerManager.instance.close(UIID.HomeLayer);`。
- `renderPage()` 清空 `_gridNode` 子节点后重建（原实现 `removeAllChildren()` 即可，节点随旧列表销毁）。

### layers/GameLayer.ts（在第三阶段基础上改造）

保留第三阶段所有玩法与美术逻辑，只改生命周期与入口：

1. `export class GameLayer extends BaseComp`（`@ccclass('GameLayer')` 不变、meta uuid 不变）。
2. `onLoad()`：只调用 `this._buildStaticUI()`；**删除 `_applyResolution()`**（已移到 Root），不再调用 `ConfigLoader.loadAll()`。
3. **删除 `protected async start()`**；改为：
   ```ts
   public async onAdded(params?: { level?: number }): Promise<void> {
       const levelId = params?.level ?? 1;
       try {
           await this.enterLevel(levelId);
       } catch (err) { ... 保留原来的初始化失败提示与 console.error ... }
   }
   ```
   注：`enterLevel` 内部已捕获关卡加载与棋盘构建异常并写 `StatusLabel`，`onAdded` 只做兜底。
4. **删除** `_buildStaticUI` 里的 `第 1 关`、`第 2 关` 两个测试按钮；在原按钮区域（例如 `(-280, 470)`，宽 180 高 64）新增一个 `Button_返回首页` 按钮，点击时：
   ```ts
   this.closeSelf();                       // LayerManager.close(UIID.GameLayer)
   void LayerManager.instance.open(UIID.HomeLayer);
   ```
   其余标签坐标（标题 660、订单 570、暂存篮 -540、篮子 -640、状态 -730）与 `_refreshLevelUI/_refreshBasket/_handleItemClick/_updateClickStatus/_setStatus` 逻辑全部沿用第三阶段。
5. 通关进度衔接：`_handleItemClick` 中当 `result.status === 'win'` 且 `result.item !== null`（即真实的一次通关点击）时，调用 `UserData.instance.completeLevel(this._model.levelId)`，再显示 `通关成功！`（模型进入 `win` 后后续点击无效，不会重复调用）。
6. `public enterLevel(levelId: number)` 保持 public（供测试与后续调用）；在 `onRemoved()` 中调用 `super.onRemoved()` 并 `this._enterToken++`，同时在 `enterLevel` 的 `await` 后检查 `token !== this._enterToken || !this.isValid`，避免关闭页面后旧异步结果写回已销毁节点。
7. `onAdded` 被重复调用（若界面被复用，见 LayerManager 复用规则）：每次调用应清空旧棋盘/旧状态重新进入关卡（`enterLevel` 内部 `_model.initLevel` + `buildBoard` 已满足）。

### core/ConfigLoader.ts（小改动）

新增静态方法，其余不动：

```ts
/** 返回关卡总表副本（需先 loadAll；未加载时返回空数组） */
public static getLevelConfigs(): LevelSummaryConfig[];
```

## 四、主场景调整（master scene）

`assets/main.scene` 当前 Canvas 上挂的是 `GameLayer`（组件 `"__type__": "d1000AAAABAAIAAAAAAAAAE"`）。改为挂 `Root`：

- 方式 A（编辑器，推荐人工确认）：在 Cocos Creator 中打开 main.scene，选中 Canvas，移除 GameLayer 组件，添加 Root 组件并保存。
- 方式 B（直接改文件）：将 main.scene 中该组件的 `"__type__"` 改为 `"c0000AAAABAAIAAAAAAAAAB"`（与参考工程 main.scene 中 Root 的压缩 uuid 完全一致）；同时确保 `assets/scripts/core/Root.ts.meta` 的 uuid 为 `c0000000-0000-4000-8000-000000000001`（从参考工程复制）。其余节点（Canvas、Camera、Canvas 组件等）保持不变。
- 场景中不要再引用 `GameLayer`。

## 五、测试基础设施与用例

### 测试替身补充（`Test/mocks/cc.mjs`）

在现有替身基础上补充本阶段脚本用到的 API（保持行为贴近引擎）：

- `Widget`（静态 `AlignMode = { ONCE:0, ON_WINDOW_RESIZE:1, ALWAYS:2 }`，实例属性 `isAlignTop/isAlignBottom/isAlignLeft/isAlignRight/top/bottom/left/right/alignMode`）；
- `UIOpacity`（`opacity = 255`）；`ProgressBar`（`progress = 0`）；
- `Vec3`（`x,y,z` 构造）；`tween(target)` 返回可链式调用对象（`to/by/call/start`），`start()` 时按顺序执行 `.call` 回调（`by/to` 可只做占位或微任务完成，用于 `LayerManager.toast`）；
- `view.on / view.off`（记录回调，测试可断言 canvas-resize 监听注册/注销；`__mock.reset()` 清空）；
- `Component.prototype.scheduleOnce(cb, delay)`（用 `setTimeout` 模拟，返回后可 `unscheduleAllCallbacks()` 取消）、`unschedule/schedule` 空实现；
- `Node.getChildByPath(path)`（按 `/` 分段查找）；`UITransform.setAnchorPoint(x,y)`；`Sprite.Type / Sprite.SizeMode` 静态常量；`Mask`、`Layout`（`Type/AxisDirection/ResizeMode` 常量与字段）；`Node.activeInHierarchy`（可选）；`getComponentInChildren` 现有实现保持；
- `Prefab` 替身支持构造时传入自定义建节点函数（如 `new Prefab('LoadingLayer', { build: () => node })`），`instantiate(prefab)` 若存在 `build` 则调用之，否则保持现有默认 Node；
- `__mock.reset()` 额外清理 `view` 的监听、清空所有 `setTimeout` 定时器（或记录句柄在 afterEach 清理）。

`Test/helpers.ts` 更新：

- 导入路径适配新目录结构；
- 新增 `makeLayerPrefabFromScript(name, ComponentClass, buildChildren?)` 等工具，用于构造挂有指定脚本组件的模拟预制体节点（LoadingLayer/HomeLayer/LevelLayer 规则需要子节点时按各自节点路径搭建最小骨架）；
- 保留 `installDefaultBundleLoader`（`config` 返回真实 JSON、`assets_level`/`assets_bundle`/`assets_items` 返回模拟资源），扩展支持按 `bundle:path` 覆写返回（例如返回上述模拟页面预制体）。

### 新增测试文件（并加入根 `package.json` 的 `scripts.test`）

**Test/EventManager.test.ts**
- on/emit 带 target 与多参数；同一 callback+target 重复 on 只触发一次；once 只触发一次；off 精确移除；targetOff 移除目标全部监听；emit 过程中新增/移除监听不影响本轮快照。

**Test/UserData.test.ts**
- 默认数据：energy=5、maxEnergy=5、currentLevel=1、maxUnlockedLevel=1、空对象/数组；
- `consumeEnergy(1)` 本阶段恒 true 且不扣减；
- `completeLevel(1)` 后 `maxUnlockedLevel=2`、`currentLevel=2` 并 emit `LEVEL_PROGRESS_CHANGED`；`completeLevel(3)` 当 currentLevel=2 → maxUnlocked=4、currentLevel=4；`completeLevel(315)` 不越界（上限 315）。

**Test/LayerManager.test.ts**
1. `init(canvas)` 创建 `LayerUI/LayerPopUp/LayerDialog/LayerNotify` 四个子节点，各带 UITransform(720×1560) 与 Widget（四边对齐、ON_WINDOW_RESIZE）。
2. `open(UIID.HomeLayer)` 通过 AssetsManager 从 `assets_bundle:prefab/layer/HomeLayer` 加载预制体，实例化挂到 `LayerUI` 下；BaseComp.uiId 被设为 `HomeLayer`，`onAdded(params)` 被调用并收到参数。
3. 重复 `open` 已打开界面：不重复加载预制体，节点 active=true、移到同层最上层、再次调用 `onAdded(params)` 并返回原节点。
4. 并发两次 `open` 同一界面：只加载一次，第二次返回 null。
5. 加载/onAdded 抛错：返回 null 且 `console.error` 含 `Failed to open`。
6. `close(uiId)`：调用 `onRemoved()` 并销毁节点，从已打开集合移除；重复 close 无副作用。
7. `closeAllPopups()`：只关闭 `PopUp` 与 `Dialog` 层的界面，`UI` 层界面保留。
8. `registerFactory`：为 `UIID.GameLayer` 注册工厂后 `open(UIID.GameLayer, {level:2})` 使用工厂节点而不请求 `assets_bundle` 的 GameLayer 预制体，节点在 `LayerUI` 下、onAdded 收到 `{level:2}`。
9. `toast('x')`：请求 `resources:common/prefab/notify`，设置 Label 文本并在定时/动画结束后销毁（加载失败时退化为 `console.log('[Toast]', message)` 不抛错）。
10. 不存在的 uiId：输出 `Unknown UIID` 并返回 null。

**Test/Root.test.ts**
1. `onLoad` 三种窗口比例的分辨率策略（与第三阶段 GameLayer 的分辨率测试等价）；`onDestroy` 取消 `view` 的 `canvas-resize` 监听。
2. `start()`：调用 LayerManager.init(canvas)、注册 GameLayer 工厂、打开 LoadingLayer（断言 `layers` 下出现 LoadingLayer 节点/请求了 LoadingLayer 预制体）。
3. `Root.bootstrapGame`：按顺序预加载 `['resources','config','assets_bundle']`，进度回调单调递增且最终到 1；随后 `ConfigLoader.loadAll` 被触发（可断言 `config` bundle 的 JSON 请求）。

**Test/LoadingLayer.test.ts**
1. `onAdded` 隐藏其它马甲 Logo、保留 `img_fkszw`；进度条随 bootstrapGame 回调更新，最终为 1；完成后关闭自身并打开 `HomeLayer`（可用 mock 的 scheduleOnce 立即/定时触发）。
2. `Root.bootstrapGame` reject 时：进度文字为 `加载失败，请重试`、`console.error` 被调用、不打开 HomeLayer。

**Test/HomeLayer.test.ts**
（按 HomeLayer 需要的节点路径构造最小节点树，挂 HomeLayer 组件后调用 onAdded）
1. 显示/隐藏规则：`img_fkszw` 显示、其它 Logo 隐藏；`ndEnergyAct`、`ndTop/ndPlayHint`、`ndTop/btnFeedback` 隐藏；`btnMoreLevel/ndNewLevel` 显示。
2. 刷新显示：`labLevel = '第 1 关'`、`labEnergy = '5'`、`labTime = '已满'`、`AlbumUnread.active = false`；`UserData.completeLevel(1)` 后收到 `LEVEL_PROGRESS_CHANGED` 事件刷新为 `第 2 关`。
3. 点击 `btnStart`：打开 GameLayer 并传入 `{ level: 当前关 }`，随后关闭 HomeLayer（断言请求/工厂参数与 close 调用顺序或最终 opened 状态）。
4. 点击 `btnMoreLevel`：打开 LevelLayer。
5. 点击 `btnAlbum` / `btnRank` / `ndTop/btnSet` / `ndTop/btnSidebar` / `ndTop/btnShare` / `ndTop/ndEnergy`：触发 toast（以请求 `resources:common/prefab/notify` 或日志为准），不抛错。

**Test/LevelLayer.test.ts**
1. `onAdded` 渲染第 1 页：网格中 12 个关卡项，`labLevel` 为 `第1关`…`第12关`、`labName` 来自 levelconfig（如第 1 项 `我的书房`），分页标签 `1 / 27`；初始页按 `UserData.currentLevel` 定位（如 currentLevel=13 → 第 2 页）。
2. 解锁状态：默认仅第 1 关解锁；解锁项显示 `imgBg/imgTitleBg/ndStar/imgTime/labName/labTime`，未解锁项显示 `imgBg1/imgTitleBg1/imgNew` 并隐藏其余；`imgStar1..3_2` 按 `levelStars` 点亮。
3. 点击第 1 关项（已解锁）：打开 GameLayer `{level:1}` 并关闭 LevelLayer 与 HomeLayer；点击第 2 关项（未解锁）：toast `请先通关前置关卡`，不打开 GameLayer。
4. 上一页/下一页：边界不可翻（按钮 `interactable=false`、UIOpacity=130）；翻到第 2 页后 `labLevel` 从 `第13关` 开始、分页标签 `2 / 27`，返回第 1 页恢复。
5. `ndTop/btnExit` 点击触发 `closeSelf`（关闭 LevelLayer）。

**Test/GameLayer.test.ts（在第三阶段测试基础上更新）**
1. 适配新入口：通过 `onLoad()` + `await onAdded({ level: 1 })` 启动（不再调用 `start()`）；删掉“第 1 关/第 2 关按钮”相关断言；若仍测 `enterLevel(2)` 直接调用保持有效。
2. 保留第三阶段全部测试点：真实第 1 关标题/订单/暂存篮/25 件物品、点击交付与暂存、分类中文名来自 itemtype、关卡 99 错误提示与画面保持、加载竞态（较早请求过期不覆盖）、`onAdded()` 不带参数默认进第 1 关。
3. 新增：`Button_返回首页` 存在且点击后关闭 GameLayer 并打开 HomeLayer（断言 LayerManager.open 收到 UIID.HomeLayer）。
4. 新增：用自定义小关卡（`installDefaultBundleLoader` 覆盖 `config:json/level/level_90`）完成通关：最后一次点击后 `status === 'win'`、`StatusLabel` 为 `通关成功！`、`UserData.data.maxUnlockedLevel` 与 `currentLevel` 已推进、`LEVEL_PROGRESS_CHANGED` 已触发；之后继续点击不再改变用户数据（不重复推进）。
5. 新增：切关/关闭后再调用 `enterLevel` 的过期保护仍有效；`onRemoved` 后未完成的 `enterLevel` 结果不会写回。

> 原有 `ConfigLoader / GameModel / BoardView` 测试的断言继续保留，只需按新的脚本目录路径更新 import。

## 六、运行验收

1. 用 Cocos Creator 打开工程并等待导入：控制台无 Missing Script、无脚本编译错误；检查 `assets_bundle/prefab/layer/HomeLayer.prefab`、`LevelLayer.prefab`、`resources/prefab/LoadingLayer.prefab` 根节点脚本已正确识别（分别显示 HomeLayer / LevelLayer / LoadingLayer）。
2. 主场景预览：
   - 先出现加载页（原版 Loading 画面、进度条推进），约 1 秒内自动切到首页（原版首页美术、`第 1 关`、能量显示、品牌 Logo 只显示《疯狂收杂物》）；
   - 点击“开始游戏”→ 进入第 1 关“我的书房”，背景/物品/订单与第三阶段一致，左上区域有“返回首页”按钮；点击物品可正常交付/暂存；
   - 点击“返回首页”→ 回到首页；
   - 首页点击“更多关卡/选关”入口 → 打开选关页：第 1 页 12 个关卡，第 1 关已解锁、其余锁定；翻页可看到 27 页；`第1关` 卡片显示 `我的书房`；点击锁定关卡提示 `请先通关前置关卡`；点击第 1 关进入游戏，选关页与首页关闭；
   - 首页其余入口（相册/排行/设置/侧边栏/分享/能量）点击显示 `暂未开放` 提示，不报错。
3. 通关推进：在游戏中打完第 1 关（25 件物品全部收集，或临时用测试小关验证）→ 出现 `通关成功！` → 点“返回首页” → 首页显示 `第 2 关`；再进选关页第 1 关已解锁、显示 0 星，第 2 关变为可点击；开始游戏进入第 2 关“谁的房间”。
4. 控制台无资源加载失败、无 `Failed to open`。
5. 根目录执行 `npm test`：全部通过（含新增框架测试），无失败、无跳过。

## 七、交付记录

完成后按以下格式记录：

- 目录调整与新增/修改脚本清单（标明各脚本 meta/uuid 处理方式），main.scene 的修改方式（编辑器或改文件）与结果。
- 测试基础设施补充点（cc.mjs / helpers.ts）。
- `npm test` 命令与结果统计（tests / pass / fail）。
- 逐项对照“运行验收”记录实际看到的结果；无法在编辑器中验证的项明确标为“未验证（仅自动化测试覆盖）”。
- 与原项目/本施工文档的差异说明（本阶段已知差异：无存档、无体力扣减、无音频、无平台广告/分享、无真实结算弹窗与外围弹窗、GameLayer 仍为代码构建而非原版 GameLayer.prefab、无拖拽缩放）；与文档偏差若无写“无偏差”。
