# 第五阶段 AI 执行文档：存档、体力与外围系统

## 交付目标

在第四阶段（界面框架与页面流程）已完成的基础上，把第四阶段留下的“内存占位进度 + 暂未开放入口”升级为原项目的完整外围系统：

1. **本地存档与体力**：引入 `StorageManager`、升级为完整版 `UserData`（读写本地存档、5 分钟恢复 1 点体力、体力消耗、关卡星级与最佳用时、相册照片解锁标记、音量/震动设置、通关解锁下一关）。刷新页面后进度、体力、设置、相册不丢失。
2. **音频**：引入 `AudioManager`（背景音乐 + 音效 + 震动），接入主页/选关/弹窗按钮音效、关卡内点击与结算音效、背景音乐，并受设置里的音乐/音效/震动开关与音量滑条控制。
3. **平台基础**：引入 `platform/PlatformManager` 与 `platform/AnalyticsMock`（离线 Mock 模式），供广告复活、补充体力、清篮、分享、Banner 调用。真实的微信适配细节与其余平台能力留到第六阶段继续扩展。
4. **真实结算与外围弹窗**（全部复用工程里已有的原版预制体，脚本从参考工程适配并保留 `.meta` uuid）：
   - 结算：`WinPopup`（星级/用时/房间预览/下一关/回首页）、`FailPopup`（复活/重开/回首页）、`StarStandardPopup`（星级标准说明）；
   - 局内：`SetPopup`（暂停 + 设置，局内 `ndGame` 与首页 `ndCommon` 两套面板；继续/重开/回首页/震动/音乐音效滑条）、`FillBasketTipPopup`（暂存篮快满时提示“观看广告清空暂存篮”）、复活与清篮把暂存篮物品退回场景；
   - 首页入口：`AlbumLayer` + `PhotoPopup`（原版相册与照片详情）、`RankPopup`（离线 Mock 排行）、`AddEnergyPopup`（看广告 +2 体力）、`ReminderCommonPopup`（通用提醒，供后续使用）。
5. **玩法页补齐结算所需能力**：计时、星级阈值计算、暂停、胜负结算状态、复活（暂存篮物品退回场景）、重开、篮满提示；仍保持现有代码构建的 `GameLayer`（原版 `GameLayer.prefab` + `Part1Item/Part2Item` 真实订单与暂存篮 UI、拖拽缩放/遮挡/飞行动画不在本阶段）。
6. 所有已有测试继续通过（按新 API 适配），并新增存档、体力、音频、平台、弹窗、相册等测试。

本阶段“完成”的标准：编辑器预览能从加载页 → 首页（真实体力与倒计时）→ 选关 → 玩法页（计时/设置/暂停）→ 通关结算（星级/解锁下一关/相册解锁）或失败（复活/重开）→ 首页的完整闭环；刷新页面后进度与设置保留；`npm test` 全部通过。

## 给执行 AI 的说明

- 工作目录：`e:\cocos\Cocos Project\杂物收集（复刻）`；测试在根 `Test/`，根目录执行 `npm test`。
- 参考工程（只读参考，禁止改动）：`E:\cocos\Cocos Project\疯狂收杂物3_8_8ts\疯狂收杂物`。
- 保持分层：**规则只在 GameModel（纯 TS、不依赖 cc）**；资源加载只在 ConfigLoader / AssetsManager；节点操作只在 BoardView / 各 Layer / 弹窗；GameLayer 只做协调与展示。
- 所有弹窗/相册的原版预制体已经存在，**不要修改预制体**，只需新增适配脚本并复制参考工程的 `.ts.meta`（保住 uuid，预制体根节点脚本绑定依赖它）。
- 本阶段**不做**：原版 `GameLayer.prefab` 及 `Part1Item/Part2Item` 真实订单/暂存篮/提示 UI、拖拽缩放/遮挡/多边形命中/飞行动画、`Guide` 新手指引、`FirstPromptPopup`、`Level2TipPopup`、`SidebarPopup`、`FeedbackPopup`、`ComingSoonPopup`、`GMLayer`、微信真机适配与埋点上报（留给第六阶段）。
- 现有 `GameLayer` 仍由 `Root` 注册的工厂以代码构建，`GameUIConfig[UIID.GameLayer]` 仍保留原版路径但不使用。

## 一、新增 / 修改文件清单与 meta 处理

### 新增脚本

| 文件 | 来源 / 说明 | `.meta` 要求 |
|---|---|---|
| `assets/scripts/core/StorageManager.ts` | 照参考工程实现（wx 优先、否则 `sys.localStorage`，key 前缀 `fkszw_offline_`） | 新 meta |
| `assets/scripts/core/AudioManager.ts` | 照参考工程实现（单例、双 AudioSource、AudioClip 缓存、按 `UserData.data.settings` 过滤、`vibrateShort` 走 wx） | 新 meta |
| `assets/scripts/platform/PlatformManager.ts` | 照参考工程实现（`mockMode` 默认 true，非微信或 mock 下激励视频/分享直接成功；`configure/isWechat/showRewardedVideoAd/showBannerAd/hideBannerAd/showInterstitialAd/shareAppMessage/navigateToSidebar`） | 新 meta |
| `assets/scripts/platform/AnalyticsMock.ts` | 照参考工程实现（`enabled`、`track/trackStartLevel/trackFinishLevel/trackAdClick`，`console.log` 输出） | 新 meta |
| `assets/scripts/layers/AlbumLayer.ts` | 参考工程 `layers/AlbumLayer.ts` 适配（见下文） | **复制参考工程 `AlbumLayer.ts.meta`**（uuid `f7ff88e7-9c29-53b2-882e-d8340e832bc4`） |
| `assets/scripts/popups/WinPopup.ts` | 参考工程 `popups/WinPopup.ts` 适配 | 复制参考 `.meta`（uuid `714f346a-5ed8-52c6-9d0a-1ecfca74c978`） |
| `assets/scripts/popups/FailPopup.ts` | 参考工程 `popups/FailPopup.ts` 适配 | 复制参考 `.meta`（uuid `fd0ae5af-8315-5b55-8558-43f6d2b504db`） |
| `assets/scripts/popups/SetPopup.ts` | 参考工程 `popups/SetPopup.ts` 适配 | 复制参考 `.meta`（uuid `349335cc-633d-5932-a27b-73967d41bc21`） |
| `assets/scripts/popups/RankPopup.ts` | 参考工程 `popups/RankPopup.ts`（基本原样） | 复制参考 `.meta`（uuid `ab942e08-2339-40cb-ad7e-225d12dcc97c`） |
| `assets/scripts/popups/AddEnergyPopup.ts` | 参考工程 `popups/AddEnergyPopup.ts`（基本原样） | 复制参考 `.meta`（uuid `98b2fbef-1e0e-5685-8f08-7a80e7ed60aa`） |
| `assets/scripts/popups/StarStandardPopup.ts` | 参考工程 `popups/StarStandardPopup.ts` 适配 | 复制参考 `.meta`（uuid `3c9ca283-ec15-5126-bebd-5ebd541c3577`） |
| `assets/scripts/popups/FillBasketTipPopup.ts` | 参考工程 `popups/FillBasketTipPopup.ts` 适配 | 复制参考 `.meta`（uuid `09a854e3-e51f-4ab7-9559-641774fc82a0`） |
| `assets/scripts/popups/ReminderCommonPopup.ts` | 参考工程原样 | 复制参考 `.meta`（uuid `3d650f93-0f81-4883-9dbc-0f8d6e3e8a2c`） |
| `assets/scripts/popups/PhotoPopup.ts` | 参考工程 `popups/PhotoPopup.ts` 适配 | 复制参考 `.meta`（uuid `919267e9-9af2-5a44-ac6a-b4d1f3155d9b`） |

> 以上 13 个预制体在工程 `assets_bundle/prefab/popup/*.prefab` 与 `assets_bundle/prefab/layer/AlbumLayer.prefab` 中均已存在，且已核对压缩 uuid 与参考脚本一一对应。不复制 meta 会出现 Missing Script。

### 修改脚本

| 文件 | 改动概要 |
|---|---|
| `assets/scripts/core/UserData.ts` | 由第四阶段简化内存版升级为参考工程完整版（保留 `reset()` 测试辅助方法，见下文） |
| `assets/scripts/core/Root.ts` | 初始化音频与平台；监听设置变化；预加载后播放背景音乐 |
| `assets/scripts/game/GameModel.ts` | 计时、星级阈值、暂停/结算状态、复活、清篮退回、`tick` |
| `assets/scripts/game/BoardView.ts` | 新增 `restoreItems(items)` 把退回来的物品重新生成到棋盘 |
| `assets/scripts/layers/GameLayer.ts` | 计时、设置按钮、事件监听、结算弹窗、音效、篮满提示、复活/重开、静态 `current` |
| `assets/scripts/layers/HomeLayer.ts` | 恢复真实体力扣减/倒计时、Banner、分享；相册/排行/设置/加体力入口接真实弹窗/界面；音效 |
| `assets/scripts/layers/LevelLayer.ts` | 选关与首页一致的真实体力扣减、星级标准弹窗、音效 |
| `assets/scripts/layers/LoadingLayer.ts` | 无需大改（确认仍能走通 bootstrap 与新 Root） |

## 二、核心数据层

### core/StorageManager.ts

按参考工程原样：

- `PREFIX = 'fkszw_offline_'`；
- `setItem(key, value)`：对象 JSON.stringify，字符串原样；优先 `globalThis.wx.setStorageSync`，否则 `sys.localStorage.setItem`；异常 `console.warn`；
- `getItem<T>(key, defaultValue)`：读不到/空串返回默认值；`typeof defaultValue === 'string'` 时直接返回原始字符串，否则 `JSON.parse`；异常返回默认值；
- `removeItem(key)`。

### core/UserData.ts（完整版）

按参考工程 `core/UserData.ts` 实现，接口与字段名保持原样：

```ts
export interface UserSettings { music: boolean; effect: boolean; vibrate: boolean; musicVolume: number; effectVolume: number; }
export interface UserSaveData {
    currentLevel: number; maxUnlockedLevel: number;
    energy: number; maxEnergy: number; lastEnergyRecoverTime: number;
    levelStars: Record<number, number>; levelBestTimes: Record<number, number>;
    unlockedPhotos: string[];
    guideCompleted: boolean; level2TipShown: boolean;
    settings: UserSettings;
}
```

- `DEFAULT_SAVE`：currentLevel 1、maxUnlockedLevel 1、energy 5、maxEnergy 5、lastEnergyRecoverTime 0、空对象/空数组、`guideCompleted:false`、`level2TipShown:false`、settings 全 true、音量 1。
- 单例 `UserData.instance`：首次获取时 `new UserData()` 并立即 `load()`；`SAVE_KEY = 'user_save_v1'`；`ENERGY_RECOVER_SECONDS = 300`。
- `load()`：`StorageManager.getItem<Partial<UserSaveData>>(SAVE_KEY, {})`，与默认值浅合并（settings 再单独合并），随后 `refreshEnergyRecovery()`。
- `save()`：写回 `StorageManager`。
- `refreshEnergyRecovery()`：满体力时刷新 `lastEnergyRecoverTime = now`；未满且 elapsed ≥ 300 秒时按 `floor(elapsed / 300)` 恢复（不超过 maxEnergy），更新时间戳、`save()`、`emit(ENERGY_CHANGED, energy)`（与参考工程一致）。
- `consumeEnergy(amount = 1)`：先刷新恢复；体力不足返回 false；扣减；由满变非满时记录恢复起点；`save()` + emit；返回 true。
- `addEnergy(amount)`：`min(maxEnergy + 10, energy + amount)`；`save()` + emit。
- `recordLevelWin(level, stars, elapsedSeconds = 0)`：星级取历史最大值；最佳用时取更小值；`maxUnlockedLevel = max(maxUnlockedLevel, level + 1)`；`currentLevel = level + 1`；`save()`；`emit(LEVEL_PROGRESS_CHANGED, level, stars)`。
- `getTotalStars()`：累加 `levelStars`。
- `unlockPhoto(photoId)`：已解锁返回 false；否则 push、`save()`、`emit(ALBUM_PHOTO_UNLOCKED, photoId)`、返回 true。
- `updateSetting(key, value)`：写入 settings；`musicVolume` 同步 `music = value > 0.02`，`effectVolume` 同步 `effect = value > 0.02`；`save()`；`emit(SETTING_CHANGED, key, value)`。
- `resetAll()`：恢复默认并 `save()`。
- **保留第四阶段已有的 `reset()`（测试隔离用）**：把 `_data` 重置为默认值，并 `StorageManager.removeItem(SAVE_KEY)`，不触发事件。
- 注意：第四阶段的 `completeLevel(level)` 不再保留，由 `recordLevelWin(level, stars, elapsedSeconds)` 取代；同步修改 GameLayer、HomeLayer/LevelLayer 测试与 `UserData.test.ts`。

### core/AudioManager.ts

按参考工程原样实现（可把失败提示保留原样）：

- 单例；`init(hostNode)`：挂两个 `AudioSource`（music：`playOnAwake=false, loop=true`；effect：`playOnAwake=false, loop=false`），重复调用不重复挂。
- `playMusic(path = 'sound/background')`：读取 settings；`music` 为 false 或 `musicVolume <= 0.02` 直接返回；`tryLoadClip` 成功后设 `clip`、`volume = 0.6 * vol`，未播放时 `play()`。
- `stopMusic()`、`syncMusicState()`（开：有播放则更新音量，否则 `playMusic()`；关：`stopMusic()`）。
- `playEffect(path, volume = 1.0)`：settings 关闭时返回；加载 clip 后 `playOneShot(clip, volume)`（`_effectSource.volume = vol`）。
- `vibrateShort()`：settings.vibrate 为 false 返回；`wx.vibrateShort({ type: 'light' })`。
- `tryLoadClip(path)`：按顺序尝试 `assets_level` → `assets_bundle` → `resources` 加载 `AudioClip`，缓存命中直接返回；全失败返回 null（静默降级）。
- 音频素材已存在：`assets/assets_level/sound/*.mp3`（background、clickButton、clickError、clickRight1、clickRight1_end、itemFallBox、congratulations、turnPage、begin 等）。

### platform/PlatformManager.ts 与 platform/AnalyticsMock.ts

照参考工程原样复制（阶段 6 再扩展真实微信逻辑）：

- `PlatformConfig` / `DEFAULT_PLATFORM_CONFIG` / 单例 / `configure(partial)` / `isWechat`（`globalThis.wx?.getSystemInfoSync` 存在即为微信环境）。
- `showRewardedVideoAd(sceneTag)`：非微信或 `mockMode` 时 `console.log('[PlatformManager:Mock] ...')` 并 `Promise.resolve(true)`；微信真实逻辑保持参考实现。
- `showBannerAd / hideBannerAd / showInterstitialAd / shareAppMessage(query) / navigateToSidebar()` 参考实现（非微信/Mock 下安全空实现或返回 true）。
- `AnalyticsMock`：`enabled = true`，`track` 打印 `[Analytics:Mock] 事件名`，以及 `trackStartLevel / trackFinishLevel / trackAdClick`。

## 三、GameModel 扩展（纯 TS，不依赖 cc）

在现有字段基础上新增：

```ts
public elapsedSeconds = 0;
public threeStarTime = 90;
public twoStarTime = 150;
public isPaused = false;
public isSettled = false;
public reviveCount = 0;

public tick(dt: number): void;
// 仅当 status === 'playing' && !isPaused && !isSettled 时 elapsedSeconds += dt（dt <= 0 不累加）

public calculateStars(): number;
// elapsedSeconds <= threeStarTime → 3；<= twoStarTime → 2；否则 1

public revive(): BasketItemState[];
// 仅 status === 'fail' 时生效，否则返回 []
// status = 'playing'；isSettled = false；reviveCount++；
// returned = [...basketItems]；basketItems = []；
// 把 returned 逐项以 {instanceId,type,assetId} 追加回 boardItems（场景恢复，追加到末尾视为上层）
// 返回 returned（调用方用于重建视图）

public clearBasketToBoard(): BasketItemState[];
// 仅 status === 'playing' 时生效；把暂存篮物品全部退回 boardItems（同上），basketItems 清空，返回退回的物品；不改变 status/isSettled
```

`initLevel(config)` 额外初始化：

- `elapsedSeconds = 0`、`isPaused = false`、`isSettled = false`、`reviveCount = 0`；
- 以本关物品数 `n = boardItems.length` 计算星级阈值（与参考工程一致）：
  `threeStarTime = Math.max(90, Math.round(n * 2.2))`；`twoStarTime = Math.max(150, Math.round(n * 3.5))`；
- 如现有逻辑一样重置订单、暂存篮、棋盘与 `status = 'playing'`。

`clickItem(instanceId)` 调整：

- 首行守卫改为 `if (this.status !== 'playing' || this.isPaused || this.isSettled) return 无效结果;`
- 进入 `win` 时同时 `this.isSettled = true`；进入 `fail`（篮满）时同时 `this.isSettled = true`；
- 其余判定顺序、自动抵扣、返回值结构保持第二/三阶段不变。

> 参考阈值：第 1 关 25 件物品 → `threeStarTime = 90`、`twoStarTime = 150`（`25*2.2=55`、`25*3.5=87.5` 均被下限 90/150 抬高）。

## 四、BoardView 扩展

新增方法：

```ts
/** 把被退回场景的物品（instanceId/type/assetId）重新生成到 Items 容器并绑定点击 */
public async restoreItems(items: { instanceId: string; type: string; assetId: string }[]): Promise<void>;
```

实现约定：

- `buildBoard(level)` 时把 `level.content` 按 `instanceId` 存入 `Map<string, ContentConfig>`（保留原坐标/缩放/角度）；每次重建棋盘时整体替换该 Map（旧关卡退回的物品不会被错误还原到新关卡）。
- `restoreItems` 对每个条目：若 Map 中找不到该 `instanceId` 或节点已存在同 `instanceId`（防重复），跳过并 `warn`；否则用该原始 `ContentConfig` 走现有的节点创建逻辑（真实预制体/贴图回退 + `_setupItemNode` + 点击绑定），追加到 `Items` 容器末尾（`setSiblingIndex` 置顶），并同步调用实例上的 `Part3Item.init(entry)`（若存在）。
- 异步加载期间若发生新的 `buildBoard`（`buildToken` 变化）或组件销毁，则放弃本次恢复结果。
- 不修改 `removeItem`/`onItemClick`/背景加载/缩放等既有逻辑。

## 五、GameLayer 改造（`layers/GameLayer.ts`）

保持第三、四阶段的代码构建 UI 与布局，新增以下内容：

### 1. 静态当前实例与对外方法

```ts
public static current: GameLayer | null = null;
public setPaused(paused: boolean): void;        // this._model.isPaused = paused
public getStarTimes(): { threeStarTime: number; twoStarTime: number }; // 返回模型阈值
public getCurrentLevel(): number;               // this._model.levelId
public reviveFromFail(): boolean;               // 见下
public clearBasketToBoard(): boolean;           // 见下
public restartLevel(): Promise<void>;           // return this.enterLevel(this._model.levelId)
```

- 在 `onAdded` 中（进入关卡前/后）设置 `GameLayer.current = this`；`onRemoved` 中若 `GameLayer.current === this` 则置 null，并 `super.onRemoved()`、`_enterToken++`、注销事件监听。
- `onDestroy()` 额外注销事件监听（`EventManager.instance.targetOff(this)` 已由 BaseComp 处理，GameLayer 只需保证用 `this` 作为 target 注册）。

### 2. 计时与时间显示

- 新增 `protected update(dt: number): void`：调用 `this._model.tick(dt)`，刷新时间标签（若标签存在且秒数变化时更新）。
- `_buildStaticUI` 新增 `TimeLabel`（位置例如 `(270, 660)`，宽 140 高 50，字号 28，颜色同标题，右对齐或居中均可），文本格式 `mm:ss`（如 `00:00`、`01:25`），进入关卡时清零。

### 3. 按钮调整

- 现有 `Button_返回首页`（`(-280, 470)`，180×64）：点击 `AudioManager.instance.playEffect('sound/clickButton')` 后 `this.closeSelf(); void LayerManager.instance.open(UIID.HomeLayer);`（暂停态不影响返回）。
- 新增 `Button_设置`（`(280, 470)`，160×64）：点击 `AudioManager.instance.playEffect('sound/clickButton'); this._model.isPaused = true; void LayerManager.instance.open(UIID.SetPopup, { inGame: true });`。

### 4. 事件监听

- `onAdded` 中注册：`EventManager.instance.on(GameEvent.LEVEL_RESTART, this._onRestartRequested, this)`；
- `_onRestartRequested()`：`void this.enterLevel(this._model.levelId)`（`enterLevel` 会 `_model.initLevel` 重建全部状态，并重置 `_fillBasketTipShown = false`）。
- 监听使用 `this` 作为 target，`onRemoved` 与 `onDestroy` 中调用 `EventManager.instance.off(GameEvent.LEVEL_RESTART, this._onRestartRequested, this)`（重复 off 安全）。

### 5. `enterLevel` 与状态

- `enterLevel(levelId)` 成功进入后：重置 `_fillBasketTipShown = false`、刷新时间标签、`StatusLabel` 清空（沿用现有逻辑）；`onRemoved` 后过期结果丢弃逻辑不变。
- `onAdded`：先 `GameLayer.current = this`，再 `await enterLevel(levelId)`；异常处理保持不变。
- `console.log` 与 `StatusLabel` 提示文案保持第三/四阶段约定；`通关成功！`/`暂存篮已满，挑战失败` 仍保留显示（弹窗同时打开）。

### 6. 类字段

- `private _fillBasketTipShown = false;`

### 7. `_handleItemClick` 强化

流程：`const result = this._model.clickItem(instanceId); if (result.item === null) return;`

1. `AudioManager.instance.vibrateShort();`
2. 移除棋盘节点、刷新界面（现有逻辑）。
3. 按结果补充音效（`void AudioManager.instance.playEffect(...)`）：
   - `result.status === 'fail'`：`sound/clickError`；
   - 否则 `result.target === 'order'`：`sound/clickRight1`；若 `result.completedOrderTypes.length > 0` 再播 `sound/clickRight1_end`；
   - `result.target === 'basket'`：`sound/itemFallBox`。
4. **篮满前提示**：当 `result.target === 'basket'` 且 `!this._fillBasketTipShown` 且 `this._model.basketCapacity > 1` 且 `this._model.basketItems.length === this._model.basketCapacity - 1` 时，置 `_fillBasketTipShown = true` 并 `void LayerManager.instance.open(UIID.FillBasketTipPopup)`（与参考工程一致，每次进关只提示一次）。
5. **通关结算**（`result.status === 'win'`）：
   ```ts
   const levelId = this._model.levelId;
   const stars = this._model.calculateStars();
   const elapsed = Math.floor(this._model.elapsedSeconds);
   EventManager.instance.emit(GameEvent.LEVEL_WIN, levelId, stars, elapsed);
   UserData.instance.recordLevelWin(levelId, stars, elapsed);
   const photo = ConfigLoader.albumPhotos.find((p) => p.level === levelId);
   if (photo) UserData.instance.unlockPhoto(photo.photoId);
   void AudioManager.instance.playEffect('sound/congratulations');
   AnalyticsMock.trackFinishLevel(levelId, true, stars, elapsed);
   void LayerManager.instance.open(UIID.WinPopup, { level: levelId, stars, elapsed, bg: this._currentConfig?.bg });
   ```
   （替换第四阶段的 `UserData.instance.completeLevel(...)` 调用。）
6. **失败结算**（`result.status === 'fail'`）：
   ```ts
   EventManager.instance.emit(GameEvent.LEVEL_FAIL, 'basket_full');
   AnalyticsMock.trackFinishLevel(this._model.levelId, false, 0, Math.floor(this._model.elapsedSeconds));
   void LayerManager.instance.open(UIID.FailPopup, { level: this._model.levelId });
   ```
7. 状态提示文本仍然设置（`_updateClickStatus(result)`，胜利/失败优先）。

### 8. 复活 / 清篮

```ts
public reviveFromFail(): boolean {
    const returned = this._model.revive();
    if (returned.length === 0 && this._model.status !== 'playing') return false;
    void this._boardView?.restoreItems(returned);
    this._refreshLevelUI();
    this._setStatus('已复活，暂存篮物品已退回场景', 'normal');
    return true;
}

public clearBasketToBoard(): boolean {
    const returned = this._model.clearBasketToBoard();
    if (returned.length === 0) return false;
    void this._boardView?.restoreItems(returned);
    this._refreshLevelUI();
    this._setStatus('暂存篮已清空，物品已退回场景', 'normal');
    return true;
}
```

注意 `revive()` 在 `boardItems` 中追加退回物品，BoardView 通过 `restoreItems` 重绘；`_handleItemClick` 若在等待期间被再次触发（`isPaused`/`isSettled` 守卫）会被模型拒绝。

## 六、Root / HomeLayer / LevelLayer 调整

### core/Root.ts

- `start()`：
  1. `PlatformManager.instance.configure({ mockMode: !PlatformManager.instance.isWechat });`
  2. `UserData.instance.load();`（单例 getter 已自动 load，可显式调用保持与原工程一致）
  3. `AudioManager.instance.init(this.node);`
  4. `EventManager.instance.on(GameEvent.SETTING_CHANGED, this._onSettingChanged, this);`（`_onSettingChanged = () => { AudioManager.instance.syncMusicState(); }`）
  5. `LayerManager.instance.init(this.node);` 并注册 GameLayer 工厂（保持不变）
  6. `await LayerManager.instance.open(UIID.LoadingLayer);`
- `onDestroy()`：`view.off(...)` 外增加 `EventManager.instance.targetOff(this)`。
- `bootstrapGame(onProgress)`：预加载核心 Bundle（保持 `['resources','config','assets_bundle']`）→ `ConfigLoader.loadAll()` → `onProgress?.(1.0)` → `void AudioManager.instance.playMusic('sound/background')`。
  （浏览器可能因自动播放策略拦截音频，静默降级即可，不要 throw。）

### layers/HomeLayer.ts

恢复参考工程行为并接真实系统：

- `onAdded()`：静态节点显示/隐藏规则保持第四阶段不变；绑定按钮：
  - `btnStart` → `onClickStartGame`；
  - `btnMoreLevel` → `onClickLevelSelect`；
  - `btnAlbum` → `onClickAlbum`：音效 + `open(UIID.AlbumLayer)`；
  - `btnRank` → `onClickRank`：音效 + `open(UIID.RankPopup)`；
  - `ndTop/btnSet` → 音效 + `open(UIID.SetPopup, { inGame: false })`；
  - `ndTop/btnSidebar` → 保持 `toast('暂未开放')`（侧边栏弹窗第六阶段接入）；
  - `ndTop/btnShare` → 音效 + `PlatformManager.instance.shareAppMessage()`；
  - `ndTop/ndEnergy` → 音效 + `open(UIID.AddEnergyPopup)`；
- `refreshUI()`：与原工程一致：
  - `ud.refreshEnergyRecovery()`；
  - `labEnergy = '${ud.data.energy}'`；
  - `labTime`：满体力显示 `已满`，否则按 `ENERGY_RECOVER_SECONDS` 计算剩余时间显示 `mm:ss`；
  - `labLevel = '第 ${ud.data.currentLevel} 关'`；
  - `AlbumUnread.active = unlockedPhotos.length > 0`。
- `onAdded` 末尾：`this.refreshUI(); this.schedule(this.refreshUI, 1);` 监听 `ENERGY_CHANGED / LEVEL_PROGRESS_CHANGED / ALBUM_PHOTO_UNLOCKED`，并 `PlatformManager.instance.showBannerAd();`。
- `onRemoved()`：`super.onRemoved(); this.unschedule(this.refreshUI); PlatformManager.instance.hideBannerAd();`。
- `onClickStartGame()`（async）：音效 clickButton → `if (!UserData.instance.consumeEnergy(1)) { open(AddEnergyPopup); return; }` → `await open(GameLayer, { level: currentLevel })` → `close(HomeLayer)`（顺序与参考工程一致：先开玩法再关首页，或先关后开均可，需保证最终首页关闭、玩法打开）。
- 所有按钮点击播放 `sound/clickButton`（参考工程一致）。

### layers/LevelLayer.ts

在第四阶段基础上：

- `ndTop/btnDetail` 点击改为 `void LayerManager.instance.open(UIID.StarStandardPopup)`；
- `onSelectLevel(level)`（async）：音效 clickButton → `if (!UserData.instance.consumeEnergy(1)) { open(AddEnergyPopup); return; }` → `await open(GameLayer, { level })` → `close(LevelLayer)` → `close(HomeLayer)`；
- 已解锁关卡点击、翻页、关闭按钮播放对应音效（`clickButton`；锁定关卡提示前播 `clickError`）；
- 其余（分页渲染、锁定逻辑、`ConfigLoader.getLevelConfigs`）保持不变；`btnExit` 关闭音效。

### layers/LoadingLayer.ts

保持第四阶段实现，确认 `Root.bootstrapGame` 新签名兼容、预加载完成能正常进首页。

## 七、外围界面与弹窗规范

以下脚本从参考工程复制后按本工程 API 适配，**类名、`@ccclass`、节点路径、绑定按钮名保持与参考工程一致**；保留复制来的原始 `.meta`。

通用适配规则：

- 原 `GameModel.instance.xxx` 的局内访问改为 `GameLayer.current?.xxx`：
  - `isPaused = true/false` → `GameLayer.current?.setPaused(true/false)`；
  - `revive()` → `GameLayer.current?.reviveFromFail()`；
  - 局内重开 → `EventManager.instance.emit(GameEvent.LEVEL_RESTART)`（GameLayer 监听后自行 `enterLevel`）；
  - 星级阈值 → `GameLayer.current?.getStarTimes()`，为空时用 `{ threeStarTime: 90, twoStarTime: 150 }`；
  - 当前关卡 → `GameLayer.current?.getCurrentLevel() ?? UserData.instance.data.currentLevel`。
- `ConfigLoader.instance.albumPhotos` → `ConfigLoader.albumPhotos`。
- `AudioManager` / `PlatformManager` / `AnalyticsMock` 引用路径改为本工程 `../core/...`、`../platform/...`。

### popups/WinPopup.ts

- 参考实现保留：`BlockInputEvents`、`ndBackdrop` 半透明背景、`imgBg/labTime` 显示 `mm:ss`、隐藏 `imgBg/ndEnergyAct`、`imgBg/ndStar/imgStar1..3` 按星数显示。
- `onAdded(params?: { level: number; stars: number; elapsed: number; bg?: string })`：
  - `_level = params?.level || 1`；`stars = params?.stars || 3`；`elapsed = params?.elapsed || 0`；
  - 房间预览背景：`bgId = params?.bg || ConfigLoader.getLevelSummary(this._level)?.bg || this._level`，依次尝试 `assets_level:texture/gamebg/${bgId}`、`assets_bundle:texture/bg/bg_${bgId}`、`resources:texture/bg_start1`（原有缩放适配逻辑保留）。
- `onClickNextLevel()`：音效 → `consumeEnergy(1)` 失败则 `open(AddEnergyPopup)` 并返回；`next = _level + 1`；若 `next > 315`：`closeSelf(); LayerManager.instance.close(UIID.GameLayer); LayerManager.instance.open(UIID.HomeLayer); toast('已通关全部关卡')`；否则 `closeSelf(); await open(UIID.GameLayer, { level: next })`。
- `onClickHome()`：音效 → `closeSelf(); close(UIID.GameLayer); open(UIID.HomeLayer);`。
- `onRemoved` 走 BaseComp（targetOff）。

### popups/FailPopup.ts

- 节点绑定保持原样：`imgBg/ndEnergyAct` 隐藏、`imgBg/ndBtn/btnExtra`（复活）、`imgBg/ndBtn/btnRestart`（重开）、`imgBg/btnExit`（回首页）。
- `onClickRevive()`：音效 → `const ok = await PlatformManager.instance.showRewardedVideoAd('level_revive'); AnalyticsMock.trackAdClick('level_revive', ok);` → 失败 `toast('广告未完整观看，无法复活')` 返回；成功 `const revived = GameLayer.current?.reviveFromFail(); if (revived) this.closeSelf();`。
- `onClickRestart()`：音效 → `closeSelf(); EventManager.instance.emit(GameEvent.LEVEL_RESTART);`。
- `onClickHome()`：音效 → `closeSelf(); close(UIID.GameLayer); open(UIID.HomeLayer);`。

### popups/SetPopup.ts

- 参考实现保留（`BlockInputEvents`、`ndBackdrop`、`ndGame/ndCommon` 切换、`labVersion`、`labUserID`、隐藏 `ndEnergyAct`、震动按钮 `imgClose/imgOpen`、音乐/音效 `Slider` 的 `slide` 事件与 `Fill` 进度、`syncVisualState`）。
- 适配处：
  - `onToggleVibrate`：音效 → `UserData.updateSetting('vibrate', !cur)` → 开启后 `AudioManager.vibrateShort()` → `syncVisualState()`；
  - 音量滑条：`UserData.updateSetting('musicVolume'/'effectVolume', p)` 后更新填充；音乐滑条额外 `AudioManager.syncMusicState()`（也可依赖 Root 的 `SETTING_CHANGED` 监听，二选一，避免重复调用无副作用即可）；
  - `onClickRestart()`：音效 → `consumeEnergy(1)` 失败 → `open(AddEnergyPopup)` 返回；成功 `GameLayer.current?.setPaused(false); closeSelf(); emit(GameEvent.LEVEL_RESTART);`；
  - `onClickBackHome()`：音效 → `setPaused(false); closeSelf(); close(UIID.GameLayer); open(UIID.HomeLayer);`；
  - `onClickClose()`：音效 → `setPaused(false); closeSelf();`。

### popups/AddEnergyPopup.ts

- 参考实现原样：设置 `title` 文案 `当前体力 X/Y\n点击观看激励视频补充 +2 体力`，点击整个节点触发 `onClickWatchAd`。
- `onClickWatchAd()`：音效 → `PlatformManager.showRewardedVideoAd('add_energy')` → `AnalyticsMock.trackAdClick`；失败 `toast('广告未完整观看')` + 关闭；成功 `UserData.addEnergy(2)` → `toast('获得 2 点体力！')` → 关闭自身。

### popups/FillBasketTipPopup.ts

- 绑定 `imgBg/btnExit`（关闭）、`imgBg/btnSure`（清空暂存篮）。
- `onClickClearBasket()`：音效 → `PlatformManager.showRewardedVideoAd('fill_basket_clear')` + `AnalyticsMock.trackAdClick`；失败 `toast('广告未完整观看')` 返回；成功 `GameLayer.current?.clearBasketToBoard(); this.closeSelf();`。
- `onClickClose()`：音效 + `closeSelf()`。

### popups/StarStandardPopup.ts

- `onAdded`：`const times = GameLayer.current?.getStarTimes() ?? { threeStarTime: 90, twoStarTime: 150 };` 设置 `title` 为 `三星：≤ ${threeStarTime} 秒 | 二星：≤ ${twoStarTime} 秒 | 一星：通关`；点击节点关闭（`this.node.on(Node.EventType.TOUCH_END, this.onClickClose, this)` 与参考一致；注意避免与子节点重复触发导致多次 closeSelf，可保留参考实现即可，close 幂等）。

### popups/PhotoPopup.ts / ReminderCommonPopup.ts / RankPopup.ts

- `PhotoPopup`：参考实现原样（`Content/Acquisition` 切换、`Theme/Hint/PhotoFrame/Image`、关闭按钮；`isValid` 判断保留；图片从 `assets_level`/`assets_bundle` 加载 `cfg.image`）。
- `ReminderCommonPopup`：参考实现原样（`@property(Label) contentLabel`、`onAdded({message})`、`onClickClose`）。
- `RankPopup`：参考实现原样（Mock 18 名玩家 + 自己按 `UserData.getTotalStars()` 排序插入；`imgBg/ndOwnInfo` 渲染自己排名与星星；`imgBg/ndListView` + `imgBg/ndItem` 动态建 ScrollView + Layout 垂直列表，`img_Card1..4`、`img_top1..3`、`labRank/labName/labStarNum`、隐藏 `ndIconRemote`；`imgBg/labDes` 文案；`imgBg/btnExit` 关闭音效）。

### layers/AlbumLayer.ts

参考实现适配：

- `ConfigLoader.instance.albumPhotos` → `ConfigLoader.albumPhotos`；`import { AlbumPhotoConfig } from '../core/ConfigLoader'` 保持类型导入。
- `Content/Book/Theme`、隐藏 `Content/Book/Status`、隐藏 `Content/Book/Retry`、`Content/Back` 关闭按钮、`Content/Book` 左右滑动 `TOUCH_START/TOUCH_END` 判定 ±60 翻页、`Content/Book/Photo1..6` 点击；
- 分页：每页 6 张，`ndPagination` 动态创建（`btnPrev/btnNext/labPage`、`assets_bundle:texture/main/btn_base04`）；`renderPage()`：
  - `Theme = page[0].themeName`；
  - 未解锁：显示 `Locked`、隐藏 `Image`；
  - 已解锁：隐藏 `Locked`、显示 `Image`，依次尝试 `assets_level:${cfg.image}`、`assets_bundle:${cfg.image}`、`assets_bundle:texture/album/img_photo`（相册图片实际是 jpg，已确认 `assets_level/texture/album/img_photo_*.jpg` 存在，AssetsManager.loadSpriteFrame 按 `/spriteFrame` 子资源加载即可）；加载后按 150 最大边缩放（`Math.min(1, 150 / max(w,h))`）；`isValid` 保护保留。
- 点击照片：未解锁 → `toast('通关第 ${cfg.level} 关解锁该照片')`；已解锁 → `open(UIID.PhotoPopup, cfg)`。
- 音效：翻页 `sound/turnPage`、关闭 `sound/clickButton`。

### 首页/选关入口最终表现

- 首页：开始游戏、继续关卡、选关、相册、排行、设置（`{inGame:false}`）、加体力、分享、Banner 全部可用；仅侧边栏入口仍提示 `暂未开放`。
- 选关：`btnDetail` 打开星级标准弹窗；选关消耗 1 体力并进入玩法；体力不足打开加体力弹窗。
- LoadingLayer → 首页流程保持，背景音乐开始播放（受设置控制）。

## 八、测试替身补充与自动化测试

### `Test/mocks/cc.mjs` 补充

- `sys`：`{ localStorage: { getItem/setItem/removeItem } }`（内存 Map 实现，可在 `__mock` 暴露 `clearStorage()`；`__mock.reset()` 是否清空由用例决定，可额外提供 `__mock.resetStorage()`）。
- `AudioSource`（字段 `clip/volume/playing/loop/playOnAwake`，方法 `play/stop/playOneShot`，`play` 时置 `playing=true`，`stop` 置 false）、`AudioClip` 类。
- `BlockInputEvents` 空组件；`Slider`（`progress = 0`）；`ScrollView`（`vertical/horizontal/inertia/elastic/content`）；`Widget/UIOpacity/ProgressBar/Vec3/tween/Mask/Layout/Sprite` 已有；确认 `Sprite` 有 `fillRange`。
- `Node.insertChild(index, child)`（按索引插入并维护 parent）；`Node.getChildByPath` 已有；`Component.schedule/unschedule/scheduleOnce` 已有（若缺失补齐，`unschedule` 能取消定时）。
- `instantiate(prefab)` 保持支持 `prefab.options.build` 自定义建节点。
- 如需可通过 `globalThis.wx` 模拟微信环境（测试后清理）。

### `Test/helpers.ts` 补充

- `clearStorage()` / `makeNodeTree(spec)`（按路径批量建子节点，可给指定路径挂 Label/Sprite/Button 等组件）；
- `installDefaultBundleLoader` 扩展：`assets_level` 支持 `sound/*` 返回模拟 `AudioClip`、`texture/album/*` 返回模拟 `SpriteFrame`、`texture/gamebg/*` 已有；`config` 仍读真实文件；允许用例覆盖 `config:json/level/level_90` 等自定义关卡与 `json/albumphoto`（如需）;
- 每个测试文件 `beforeEach` 里重置：`resetMock()`、`UserData.instance.reset()`、`LayerManager.instance.reset()`（或按现有测试方式）、清除 EventManager 监听。

### 测试文件（并加入根 `package.json` 的 `scripts.test`）

**Test/StorageManager.test.ts**
- 无 wx 环境走 `sys.localStorage`：setItem 对象序列化、getItem 默认值与对象反序列化、字符串默认值原样返回、removeItem、前缀 `fkszw_offline_` 正确；非法 JSON 返回默认值不抛错；模拟 `globalThis.wx` 时走 `wx.setStorageSync/getStorageSync/removeStorageSync`（测试后删除 wx）。

**Test/UserData.test.ts（重写/扩充）**
- 首次 `UserData.instance` 自动 load：无存档时为默认值（含 settings 全 true、音量 1）；
- `consumeEnergy`：扣减并 emit `ENERGY_CHANGED`、保存到 mock storage；体力 0 时返回 false 不扣；恢复逻辑（用 `Date.now` 打桩或直接构造 elapsed）：满体力刷新 `lastEnergyRecoverTime`、未满每 300 秒恢复 1 点、`addEnergy` 上限 `maxEnergy + 10`；
- `recordLevelWin`：星级取最大、最佳用时取最小、解锁下一关、`currentLevel = level + 1`、emit `LEVEL_PROGRESS_CHANGED` 并保存；
- `unlockPhoto`：首次 true、重复 false、emit `ALBUM_PHOTO_UNLOCKED`；`getTotalStars` 累加；
- `updateSetting`：改 `musicVolume` 同步 `music` 布尔、改 `effectVolume` 同步 `effect`、`vibrate` 切换、emit `SETTING_CHANGED` 并保存；
- `reset()` 清空数据与存储；`resetAll()` 恢复默认并保存；
- 跨实例持久化：`save()` 后重新 load 能读回（可通过 reset 后调用 `load()` 验证）。

**Test/AudioManager.test.ts**
- `init(node)` 挂两个 AudioSource（music loop=true，effect loop=false），重复 init 不重复挂；
- 关闭 music/音量 0 时 `playMusic` 不加载不播放；开启时从 `assets_level:sound/background` 加载 clip，设置 `volume = 0.6` 并 `play()`；重复调用缓存 clip 不重复加载；
- `playEffect('sound/clickButton')` 在 effect 开启时调用 `playOneShot`，关闭时不加载；`vibrateShort` 在 vibrate 开启且有 wx 时调用 `wx.vibrateShort`，关闭时不调用；
- `syncMusicState`：关闭时 stop、开启时播放/恢复音量。

**Test/PlatformManager.test.ts**
- 默认非微信环境：`isWechat === false`；`showRewardedVideoAd` resolve true 并打印 Mock 日志；`shareAppMessage` resolve true；`showBannerAd/hideBannerAd/showInterstitialAd/navigateToSidebar` 不抛错；`configure({mockMode:false})` 在非微信环境仍走 Mock；`AnalyticsMock.trackFinishLevel` 输出日志（可临时替换 console.log 断言）。

**Test/GameModel.test.ts 扩充**
- `initLevel` 初始化计时/暂停/结算/复活计数与星级阈值（25 件 → 90/150；39 件 → 理论 85.8/136.5 → 仍为 90/150；有更多件物品的配置时阈值增长，如 100 件 → 三 220、二 350）；
- `tick`：playing 累加；isPaused / isSettled / 非 playing 不累加；`dt <= 0` 不累加；
- `calculateStars`：等于阈值时 3/2 星边界、超过二星阈值返回 1；
- `clickItem` 在 isPaused 或 isSettled 时返回无效；
- 通关时 `status==='win'` 且 `isSettled===true`；失败时 `status==='fail'` 且 `isSettled===true`；
- `revive`：非 fail 状态返回空数组不改状态；fail 后调用：status 回到 playing、isSettled=false、reviveCount+1、basketItems 清空、退回物品追加到 boardItems（顺序与内容正确，且能再次被点击交付）；`clearBasketToBoard`：playing 时清空篮子并退回 boardItems，篮子变空、空余槽恢复。

**Test/BoardView.test.ts 扩充**
- `buildBoard` 后调用 `restoreItems`：按原配置坐标/缩放/角度重建节点、加入 Items 末尾（置顶）、绑定点击（触发 `onItemClick`）、不改变其他物品顺序；未知 instanceId 跳过并告警；已存在同 instanceId 不重复创建；异步期间再次 buildBoard 时旧恢复结果被丢弃。

**Test/GameLayer.test.ts（更新/扩充）**
- 适配 `UserData.recordLevelWin`（原 `completeLevel` 断言替换为：`maxUnlockedLevel=2`、`currentLevel=2`、`levelStars[1]` 已写入、`levelBestTimes[1]` 已写入）；
- 新增强制通关用例：通关后打开 `WinPopup` 并收到 `{ level:1, stars, elapsed, bg:'1' }`（断言 `LayerManager.open` 调用参数或 `UIID.WinPopup` 已被打开并渲染）；若 albumphoto 中存在该关条目（可用自定义 albumphoto mock 或选一个有照片的关卡测试）则 `unlockedPhotos` 增加且 emit `ALBUM_PHOTO_UNLOCKED`；
- 失败：篮满点击后打开 `FailPopup`、`status==='fail'`、`isSettled===true`、emit `LEVEL_FAIL`；
- 篮满提示：自定义小关卡容量 3，放入第 2 件时首次打开 `FillBasketTipPopup`，再放入不重复打开；重进关卡后标志重置；
- `Button_设置`：点击后 `isPaused===true` 并打开 `SetPopup { inGame:true }`；暂停期间点击物品无效；
- `Button_返回首页`：关闭玩法并打开首页（保持）；
- `reviveFromFail()`：调用后状态恢复、棋盘节点数恢复（含退回物品）、暂存篮清空、提示文本正确；
- `clearBasketToBoard()`：退回全部篮子物品并刷新；
- `LEVEL_RESTART` 事件：`enterLevel` 被重新执行（状态/棋盘/时间重置）；
- `update(dt)`：推进计时并刷新 `TimeLabel`；暂停/结算后不再增加；
- 音效调用：物品点击/结算触发对应 `playEffect` 路径（可用替身记录，或只验证不报错）。

**弹窗与相册测试（新建）**
- `Test/WinPopup.test.ts`：渲染星级（imgStar1..3 active）、用时 `mm:ss`、隐藏 `ndEnergyAct`、背景预览按 bg 加载；`onClickNextLevel` 体力充足 → 关闭自身并 `open(GameLayer,{level:2})`；体力 0 → 打开 `AddEnergyPopup` 不进入下一关；level=315 时回首页并 toast；`onClickHome` → 关闭弹窗、关闭 GameLayer、打开 HomeLayer。
- `Test/FailPopup.test.ts`：隐藏 `ndEnergyAct`；`onClickRevive` 广告成功 → 调用 `GameLayer.current.reviveFromFail()` 并关闭弹窗；广告失败（模拟 PlatformManager 返回 false）→ toast 且不关闭；`onClickRestart` → 关闭弹窗并 emit `LEVEL_RESTART`；`onClickHome` → 关闭弹窗/GameLayer 并打开 HomeLayer。
- `Test/SetPopup.test.ts`：`inGame` 切换 `ndGame/ndCommon` 显示、隐藏对应 `ndEnergyAct`、`labVersion/labUserID` 文本；`onToggleVibrate` 取反并写存档、切换 `imgOpen/imgClose`；音乐/音效滑条 `slide` 更新 `settings.musicVolume/effectVolume`（music 同步 `music` 布尔）与 `Fill.fillRange`；`onClickClose` 解除暂停并关闭；`onClickRestart` 体力不足打开 AddEnergyPopup，充足则解除暂停关闭并 emit `LEVEL_RESTART`；`onClickBackHome` 解除暂停、关闭弹窗/GameLayer、打开 HomeLayer。
- `Test/AddEnergyPopup.test.ts`：标题显示当前体力；广告成功 → 体力 +2、toast `获得 2 点体力！`、关闭；广告失败 → toast `广告未完整观看`、关闭。
- `Test/StarStandardPopup.test.ts`：标题按 `GameLayer.current.getStarTimes()`（或 GameLayer 为空时默认 90/150）生成；点击关闭。
- `Test/FillBasketTipPopup.test.ts`：广告成功 → `GameLayer.current.clearBasketToBoard()` 被调用并关闭；失败 → toast 不关闭；btnExit 关闭。
- `Test/RankPopup.test.ts`：使用 `UserData` 预设 `levelStars` 生成总分，按分数插入 18 个 Mock 玩家中，断言自己的排名/星星文本、列表项数 19、前三名卡片与 top 图标显示、`ndIconRemote` 隐藏、关闭按钮音效后关闭。
- `Test/AlbumLayer.test.ts`：真实 `albumphoto` 共 48 张 → 8 页；第 1 页渲染 6 个槽位、主题名 `温馨日常`、分页 `1 / 8`；未解锁槽显示 `Locked` 隐藏 `Image`；解锁某 photoId 后显示 `Image` 并按 `assets_level:${image}` 加载 SpriteFrame（校验 fallback 顺序）；点击未解锁提示 `通关第 X 关解锁该照片`，点击已解锁打开 `PhotoPopup`；翻页更新页码与槽位；`Content/Back` 关闭。
- `Test/PhotoPopup.test.ts`：`{isAcquisition:false}` 显示 Content 隐藏 Acquisition，设置 Theme/Hint 与加载图片（assets_level → assets_bundle 回退）；`isAcquisition:true` 反向；两个关闭按钮都关闭自身。

**HomeLayer / LevelLayer / Root 测试更新**
- `HomeLayer`：开始游戏与选关页选择真实消耗 1 体力（默认 5 → 4、emit `ENERGY_CHANGED`）；体力 0 时不进入而打开 `AddEnergyPopup`；相册/排行/设置/加体力入口打开对应 UIID；按钮点击触发 `sound/clickButton`；`labTime` 倒计时格式（体力未满时显示 `mm:ss`，满时 `已满`）；onAdded 调用 `showBannerAd`、onRemoved 调用 `hideBannerAd` 与 `unschedule`。
- `LevelLayer`：`btnDetail` 打开 `StarStandardPopup`；选关消耗体力，体力 0 打开 `AddEnergyPopup` 且不切页；锁定关卡点击仍 toast 并播 `clickError`。
- `Root`：`start()` 中配置 PlatformManager、初始化 AudioManager（canvas 上出现两个 AudioSource）、打开 LoadingLayer；`bootstrapGame` 完成后触发背景音乐加载/播放（`assets_level:sound/background`）与进度 1；`SETTING_CHANGED` 能触发 `AudioManager.syncMusicState`。

## 九、运行验收

1. 启动预览：加载页 → 首页；首页显示 `第 1 关`、体力 `5`、`已满`；控制台可见 `[PlatformManager:Mock]`/音频加载相关日志（无报错）。
2. 刷新页面后：进度（关卡、星级、最佳用时）、体力、设置、已解锁照片保持（可在浏览器 Application → Local Storage 查看 `fkszw_offline_user_save_v1`）。
3. 首页点“开始游戏”：体力 5 → 4（首页重新进入时显示 4 与倒计时 `04:xx`）；进入第 1 关，右上显示计时 `00:00` 递增；点击物品有交付/暂存/错误音效；左上“返回首页”、右上“设置”可用。
4. 设置：点“设置”打开 SetPopup 局内面板并暂停计时（物品不可点）；拖动音乐/音效滑条即时生效且保存；切震动开关；点“继续游戏”恢复计时；点“重新开始”消耗 1 体力并重置本关；点“回到首页”关闭玩法回首页。
5. 篮满提示：用第 2 关（容量 5）或临时小关，把非激活订单物品放到第 4 件时弹出 `FillBasketTipPopup`；点“清空暂存篮”广告 Mock 成功 → 暂存篮清空、物品回到场景；点关闭继续。
6. 失败与复活：继续往暂存篮放物品直到第 6 件触发失败 → 弹出 `FailPopup`；点“复活” → 弹窗关闭、暂存篮物品回到场景、游戏继续；再失败后点“重新开始” → 关卡重置；点“回首页” → 回首页。
7. 通关结算：打通第 1 关（或使用测试小关）→ 弹出 `WinPopup`：显示用时、三星（按阈值）、房间背景预览；点“下一关”体力 -1 并进入第 2 关；体力耗尽时点任何消耗入口弹出 `AddEnergyPopup`，点击看广告后体力 +2 并提示。
8. 相册：进入相册看到 8 页、主题分组、未解锁照片带锁；通关含照片奖励的关卡（如第 6 关，见 `albumphoto.json`）后，对应照片解锁，首页相册红点出现；点击已解锁照片打开 `PhotoPopup` 查看大图，点击未解锁照片提示解锁关卡；翻页/滑动正常。
9. 排行：首页排行榜弹窗显示 19 行（18 个 Mock 玩家 + 我），自己的星星总数与排名正确；星级标准弹窗（选关页详情按钮）显示当前阈值。
10. 关卡内 `通关成功！`、`暂存篮已满，挑战失败` 状态文本与弹窗同时正常出现；控制台无异常。
11. 根目录执行 `npm test`：全部测试通过（旧测试已按新 API 适配 + 新增测试），无失败、无跳过。

## 十、交付记录

完成后按以下格式记录：

- 新增/修改脚本清单与各脚本 `.meta` 的 uuid 来源（复制自参考工程的逐一列出）。
- 测试替身（cc.mjs / helpers.ts）新增能力说明。
- `npm test` 命令与结果统计（tests / pass / fail）。
- 逐项对照“运行验收”记录实际看到的结果；无法在编辑器中验证的项明确标为“未验证（仅自动化测试覆盖）”。
- 与原项目/本施工文档的差异说明（本阶段已知差异：玩法页仍为代码构建 UI，不含原版 `GameLayer.prefab`/`Part1Item`/`Part2Item`/飞行动画；无新手引导、第二关提示、侧边栏/反馈/ComingSoon 弹窗脚本与真实微信适配；`FillBasketTipPopup` 仅在暂存篮达到 `容量-1` 时触发一次；星级标准弹窗在玩法页未打开时使用默认阈值 90/150）；与文档偏差若无写“无偏差”。
