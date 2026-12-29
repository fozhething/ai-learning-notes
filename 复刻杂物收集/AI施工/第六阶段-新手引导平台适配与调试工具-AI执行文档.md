# 第六阶段 AI 执行文档：新手引导、平台适配与调试工具

## 交付目标

在第五阶段（存档、体力与外围系统）已完成的基础上，补齐原项目剩余的功能脚本，并让首页“暂未开放”的入口全部接通：

1. **新手引导与一次性提示**：
   - 进入第 1 关且 `guideCompleted` 为 false 时，自动弹出原版 `Guide` 引导遮罩（`assets_bundle/prefab/layer/Guide.prefab`）；点击任意位置标记 `guideCompleted = true` 并保存，之后不再弹出。
   - 进入第 2 关且 `level2TipShown` 为 false 时，设置 `level2TipShown = true` 并保存，弹出原版 `Level2TipPopup`（`assets_bundle/prefab/popup/Level2TipPopup.prefab`）；之后不再弹出。
2. **补齐原项目其余界面脚本**（预制体均已存在，仅缺脚本/`.meta`）：`Guide`、`GMLayer`、`FirstPromptPopup`、`Level2TipPopup`、`SidebarPopup`、`FeedbackPopup`、`ComingSoonPopup`。完成后，除暂不使用的原版 `GameLayer.prefab` 外，`assets_bundle/prefab/layer` 与 `assets_bundle/prefab/popup` 下所有预制体都不再出现 Missing Script。
3. **平台与埋点收口**：
   - 首页侧边栏入口由“暂未开放”改为打开 `SidebarPopup`，点击后调用 `PlatformManager.navigateToSidebar()`；
   - 校验第五阶段引入的 `PlatformManager` 微信分支（激励视频、Banner、分享、侧边栏、震动）与 `AnalyticsMock` 埋点，补齐测试；
   - 进入关卡成功时补上 `AnalyticsMock.trackStartLevel(level)`（参考工程在关卡加载完成后调用）。
4. **GM 调试面板可用**：`GMLayer.ts` 适配本工程的 `GameLayer.current`（不再依赖原版 `GameModel.instance`），支持“直接通关并弹结算”“跳关”“加体力”；为方便人工验收，首页增加本地调试入口（URL 带 `?gm=1` 或本地存储 `fkszw_debug_gm = '1'` 时自动打开 GM 面板，仅浏览器预览用）。
5. 所有已有测试继续通过（按新增弹窗触发适配），新增引导、GM、一次性提示、侧边弹窗、平台微信分支、埋点测试。

本阶段“完成”的标准：在编辑器/浏览器预览时，第 1 关首次进入有引导、第 2 关首次进入有提示、侧边栏弹窗可用、GM 面板可跳关/直接通关/加体力；控制台出现完整 `[Analytics:Mock]` 埋点日志；`npm test` 全部通过，无 Missing Script（原版 GameLayer.prefab 除外）。

## 给执行 AI 的说明

- 工作目录：`e:\cocos\Cocos Project\杂物收集（复刻）`；测试在根 `Test/`，根目录执行 `npm test`。
- 参考工程（只读参考，禁止改动）：`E:\cocos\Cocos Project\疯狂收杂物3_8_8ts\疯狂收杂物`。
- 保持分层：规则只在 GameModel（纯 TS）；节点操作只在 BoardView / 各 Layer / 弹窗；GameLayer 只做协调、展示与结算调用；平台能力只在 `platform/PlatformManager`。
- 不修改任何预制体与资源，只新增脚本并复制参考工程的 `.ts.meta`（保住 uuid，预制体根节点脚本绑定依赖它）。
- 本阶段**不做**：“阶段七候选”的玩法表现层升级——原版 `assets_bundle/prefab/layer/GameLayer.prefab`、`Part1Item`/`Part2Item` 真实订单/暂存篮 UI、订单槽与暂存槽广告解锁、道具（磁铁/洗牌/提示）、`BoardView` 拖拽/双指缩放/遮挡判定/多边形命中、`ProjectileUtil` 飞行动画与完整音效。本阶段继续使用现有代码构建的 `GameLayer`。

## 一、新增脚本与 `.meta` 要求

所有脚本放在 `assets/scripts/` 下对应目录，**`.meta` 从参考工程同名文件复制**：

| 新增文件 | 参考来源 | 必须保留的 meta uuid |
|---|---|---|
| `assets/scripts/layers/Guide.ts` | `layers/Guide.ts` 原样复制 | `1f43d462-23a9-5b91-ab8b-f4274b9f3cd4` |
| `assets/scripts/layers/GMLayer.ts` | `layers/GMLayer.ts` 适配（见下） | `aee0df91-8c98-525d-b60b-abc84db898e1` |
| `assets/scripts/popups/FirstPromptPopup.ts` | `popups/FirstPromptPopup.ts` 原样复制 | `d1e8e3d8-da82-4100-af12-bb80c2a662b1` |
| `assets/scripts/popups/Level2TipPopup.ts` | `popups/Level2TipPopup.ts` 原样复制 | `59ee02d6-5414-49f3-a311-6f337ed0b4a0` |
| `assets/scripts/popups/SidebarPopup.ts` | `popups/SidebarPopup.ts` 原样复制 | `b28df86c-1718-4c60-baaf-a1a64cff7b52` |
| `assets/scripts/popups/FeedbackPopup.ts` | `popups/FeedbackPopup.ts` 原样复制 | `7dad5a14-a935-46be-be40-aca18d0aa46f` |
| `assets/scripts/popups/ComingSoonPopup.ts` | `popups/ComingSoonPopup.ts` 原样复制 | `32794954-103c-4212-a923-a7e755f00abb` |

> 对应预制体位置：`assets_bundle/prefab/layer/Guide.prefab`、`assets_bundle/prefab/layer/GMLayer.prefab`、`assets_bundle/prefab/popup/FirstPromptPopup.prefab`、`Level2TipPopup.prefab`、`SidebarPopup.prefab`、`FeedbackPopup.prefab`、`ComingSoonPopup.prefab`（均已在工程中）。`GameUIConfig.ts` 中的 UIID 与路径在第四阶段已按参考工程配好，无需修改。

## 二、各新增脚本要求

### layers/Guide.ts（原样）

- `extends BaseComp`，`@ccclass('Guide')`。
- `onAdded()`：
  - `OverlayNode/spbg` 监听 `TOUCH_END` → `onClickNext`；
  - `OverlayNode/TouchNode` 置 `active = true` 并监听 `TOUCH_END` → `onClickNext`；
  - 根节点也监听 `TOUCH_END` → `onClickNext`（保证点任意位置可推进）。
- `onClickNext()`：`UserData.instance.data.guideCompleted = true; UserData.instance.save(); this.closeSelf();`。
- 说明：同一次点击可能因冒泡多次调用 `onClickNext`，`closeSelf()` 幂等（LayerManager 已关闭时直接返回），重复 `save()` 无副作用；如担心可加内部 `_closed` 标记，但非必须。

### layers/GMLayer.ts（适配本工程）

参考实现中访问 `GameModel.instance` 的 3 处改为通过 `GameLayer.current`，其余节点路径与行为一致：

- `extends BaseComp`，`@ccclass('GMLayer')`。
- `onAdded()` 绑定（全部 `TOUCH_END`）：
  - `ndTool/btnFinishLevel` → `onClickInstantWin`；
  - `ndTool/btnSelectLevel` → `onClickJumpLevel`；
  - `ndTool/btnShow` → `onClickAddEnergy`；
  - `ndStatistic/btnShow` → `onClickClose`。
- `onClickAddEnergy()`：`UserData.instance.addEnergy(5); LayerManager.instance.toast('GM: 体力 +5');`（与原实现一致）。
- `onClickJumpLevel()`：
  - 读取 `ndTool/EditBox` 上的 `EditBox.string`，`parseInt(str, 10)`，非法则按 `1`；
  - 限制到 `[1, 315]` 合法关卡范围（`Math.max(1, Math.min(315, lv))`）；
  - `this.closeSelf(); LayerManager.instance.close(UIID.HomeLayer); LayerManager.instance.close(UIID.LevelLayer);`（避免选关页残留）
  - `void LayerManager.instance.open(UIID.GameLayer, { level: lv });`
  - 若 `GameLayer` 已打开，`LayerManager.open` 会复用节点并调用 `onAdded({ level })` → `enterLevel(lv)` 重开指定关。
- `onClickInstantWin()`：
  ```ts
  const gm = GameLayer.current;
  if (!gm) {
      void LayerManager.instance.toast('当前不在关卡中');
      return;
  }
  if (gm.debugInstantWin()) {
      this.closeSelf();
  }
  ```
  （`GameLayer.debugInstantWin()` 内部完成结算并打开 `WinPopup`；GM 不再重复打开 WinPopup。若当前未在关卡或已结算，返回 false 不关闭 GM。）
- `onClickClose()`：`this.closeSelf()`。

### popups/Level2TipPopup.ts（原样）

- `extends BaseComp`，`@ccclass('Level2TipPopup')`。
- `onAdded()`：`BG/btn_sure` 监听 `TOUCH_END` → `onClickClose`。
- `onClickClose()`：`void AudioManager.instance.playEffect('sound/clickButton'); this.closeSelf();`。

### popups/FirstPromptPopup.ts（原样）

- `onAdded()`：`imgBg/btnExit` 与 `imgBg/btnSure` 监听 `TOUCH_END` → `onClickClose`。
- `onClickClose()`：音效 `clickButton` + `closeSelf()`。
- 参考工程未找到调用入口，本阶段同样不接触发，仅保证脚本/预制体可用（如需可手动 `LayerManager.instance.open(UIID.FirstPromptPopup)`）。

### popups/SidebarPopup.ts（原样）

- `onAdded()`：根节点监听 `TOUCH_END` → `onClickGoSidebar`。
- `onClickGoSidebar()`：`PlatformManager.instance.navigateToSidebar(); this.closeSelf();`。

### popups/FeedbackPopup.ts（原样）

- `onAdded()`：根节点监听 `TOUCH_END` → `onClickClose`。
- `onClickSubmit()`：`LayerManager.instance.toast('感谢您的反馈（单机离线模式已记录）'); this.closeSelf();`。
- `onClickClose()`：`this.closeSelf()`。
- 与原项目一致：首页/关卡内的 `btnFeedback` 继续保持隐藏，本阶段不给它接入口。

### popups/ComingSoonPopup.ts（原样）

- `onClickClose()`：`this.closeSelf()`。参考工程未接触发，本阶段保留为可用弹窗（例如后续功能占位）。

## 三、既有脚本改动

### game/GameModel.ts

新增方法（仅一个）：

```ts
/** GM 直接通关：仅在正常进行中生效；清空订单队列并进入胜利/已结算状态（棋盘物品不动） */
public forceWin(): boolean {
    if (this.status !== 'playing' || this.isPaused || this.isSettled) return false;
    this.orderQueue = [];
    this.currentOrder = null;
    this.status = 'win';
    this.isSettled = true;
    return true;
}
```

不修改其他规则；`boardItems` 保留（结算弹窗覆盖在棋盘上，关闭/重开时自然重建）。

### layers/GameLayer.ts

1. **结算抽取为私有方法**（供物品点击通关与 GM 直接通关共用），把第五阶段 `_handleItemClick` 里 `result.status === 'win'` 的整段逻辑移到：

```ts
private _settleWin(): void {
    const levelId = this._model.levelId;
    const stars = this._model.calculateStars();
    const elapsed = Math.floor(this._model.elapsedSeconds);
    EventManager.instance.emit(GameEvent.LEVEL_WIN, levelId, stars, elapsed);
    UserData.instance.recordLevelWin(levelId, stars, elapsed);
    const photo = ConfigLoader.albumPhotos.find((p) => p.level === levelId);
    if (photo) UserData.instance.unlockPhoto(photo.photoId);
    void AudioManager.instance.playEffect('sound/congratulations');
    AnalyticsMock.trackFinishLevel(levelId, true, stars, elapsed);
    void LayerManager.instance.open(UIID.WinPopup, {
        level: levelId,
        stars,
        elapsed,
        bg: this._currentConfig?.bg,
    });
}
```

`_handleItemClick` 的 `result.status === 'win'` 分支只保留调用 `this._settleWin();`（不要重复记录战绩/重复弹窗）。其余（音效、篮满提示、失败分支、状态文本）不变。

2. **新增 GM 用的公开方法**：

```ts
/** GM 直接通关：失败时返回 false；成功后刷新界面、结算并打开 WinPopup */
public debugInstantWin(): boolean {
    if (!this._model.forceWin()) return false;
    this._refreshLevelUI();
    this._settleWin();
    this._setStatus('通关成功！', 'success');
    return true;
}
```

3. **进入关卡成功后的埋点与一次性引导/提示**（放在 `enterLevel` 末尾，已通过 `token`/`isValid` 校验并清空 `StatusLabel` 之后）：

```ts
AnalyticsMock.trackStartLevel(config.levelId);

if (config.levelId === 1 && !UserData.instance.data.guideCompleted) {
    void LayerManager.instance.open(UIID.Guide);
} else if (config.levelId === 2 && !UserData.instance.data.level2TipShown) {
    UserData.instance.data.level2TipShown = true;
    UserData.instance.save();
    void LayerManager.instance.open(UIID.Level2TipPopup);
}
```

约定：

- 仅在关卡加载成功时触发；加载失败、过期请求、`buildBoard` 失败均不触发。
- Guide 每次进入第 1 关且未完成时都会弹，直到玩家点击关闭；Level2Tip 在标记设置后就保存，只弹一次。
- 重开/复活不重复弹（标记已写入存档）。
- 引导层属于 `LayerType.Dialog`、提示弹窗属于 `LayerType.PopUp`，均无需暂停计时（引导期间点击会被遮罩拦截；如果希望在 Guide 期间暂停计时，可在打开前 `this._model.isPaused = true` 并在 Guide 关闭时恢复，但参考工程没有这样做，保持一致即可）。

### layers/HomeLayer.ts

1. `onClickSidebar()` 改为：

```ts
public onClickSidebar(): void {
    void AudioManager.instance.playEffect('sound/clickButton');
    void LayerManager.instance.open(UIID.SidebarPopup);
}
```

（替换第五阶段的 `toast('暂未开放')`。）

2. **本地调试 GM 入口（新增，仅开发便利，与原项目差异项）**：

- 新增字段 `private _gmAutoOpened = false;`。
- `onAdded()` 末尾（`showBannerAd()` 之后）检查：

```ts
const search = typeof location !== 'undefined' ? (location.search || '') : '';
const urlFlag = /[?&]gm=1(&|$)/.test(search);
if (urlFlag && !this._gmAutoOpened) {
    this._gmAutoOpened = true;
    this.scheduleOnce(() => {
        if (this.isValid) void LayerManager.instance.open(UIID.GMLayer);
    }, 0.05);
}
```

- 说明：浏览器预览地址末尾加 `?gm=1`（或 `&gm=1`）时，首页出现后自动打开 GM 面板；微信/无 `location` 环境下静默跳过；同一首页实例只自动打开一次。
- 其他按钮（相册、排行、设置、分享、加体力、开始游戏、选关）与隐藏节点逻辑保持不变；`ndTop/btnFeedback` 继续隐藏。

### platform/PlatformManager.ts / AnalyticsMock.ts / Root.ts

- 第五阶段已按参考工程完整引入，本阶段**不需要改实现**，仅做验证与测试补充：
  - `Root.start()` 已有的 `PlatformManager.instance.configure({ mockMode: !PlatformManager.instance.isWechat })` 保持；
  - `AnalyticsMock.trackStartLevel` / `trackFinishLevel` / `trackAdClick` 在本阶段全部接通（`trackStartLevel` 在 GameLayer.enterLevel，后两个第五阶段已接）；
  - `PlatformManager.showInterstitialAd` 参考工程未调用，保持定义即可。

## 四、测试替身补充与自动化测试

### `Test/mocks/cc.mjs` 补充

- 新增 `EditBox` 组件替身：`constructor() { this.string = ''; this.placeholder = ''; }`（GMLayer 读取 `ndTool/EditBox` 的 `EditBox.string`）。
- 确认已有：`sys.localStorage` 内存实现、`AudioSource/AudioClip`、`BlockInputEvents/Slider/ScrollView`、`Sound` 相关、`Widget/UIOpacity/ProgressBar/Vec3/tween`、`Component.schedule/unschedule/scheduleOnce`、`Node.getChildByPath/insertChild`。

### `Test/helpers.ts` 补充

- `makeNodeTree` 支持 `editBox` 字段（如 `editBox: { string: '6' }` 或 `editBox: true`）。
- 测试 GM 自动入口时可用 `(globalThis as any).location = { search: '?gm=1' }`，用例结束恢复/删除 `globalThis.location`（在 `afterEach` 清理）。
- 现有 `installDefaultBundleLoader` 继续可用；测试平台微信分支时临时设置 `(globalThis as any).wx = {...}` 并在 `afterEach` 删除。

### 新增测试文件（并加入根 `package.json` 的 `scripts.test`）

**Test/Guide.test.ts**
- 用最小节点树（`OverlayNode/spbg`、`OverlayNode/TouchNode`）挂 `Guide` 组件（或通过 `LayerManager.registerFactory(UIID.Guide, ...)` + `open`）：
  - `onAdded` 后 `OverlayNode/TouchNode` 变为 active；点击 `spbg`、`TouchNode`、根节点任一都会调用 `onClickNext`；
  - `onClickNext` 后 `UserData.data.guideCompleted === true`，存档已写入（`fkszw_offline_user_save_v1` 中 `guideCompleted` 为 true），引导节点被关闭销毁；
  - 重复触发/再次点击不报错（幂等）。

**Test/GMLayer.test.ts**
- 最小节点树含 `ndTool/btnFinishLevel`、`ndTool/btnSelectLevel`、`ndTool/EditBox`（EditBox.string 可设）、`ndTool/btnShow`、`ndStatistic/btnShow`：
  - 点击 `ndTool/btnShow`：`UserData.data.energy` 增加 5（受 `maxEnergy + 10` 上限约束），toast 包含 `GM: 体力 +5`；
  - 点击 `ndStatistic/btnShow`：自身关闭；
  - 跳关：`EditBox.string = '6'` 点击 `btnSelectLevel` → 自身关闭、`HomeLayer/LevelLayer` 被关闭（如已打开）、`GameLayer` 以 `{ level: 6 }` 打开；非法输入 `'abc'` → 按 1；越界 `'999'` → 钳制为 315；`'0'` → 钳制为 1；
  - 直接通关：`GameLayer.current` 为空时点击 `btnFinishLevel` → toast `当前不在关卡中`、不关闭；有 `GameLayer.current` 且 `debugInstantWin()` 返回 true → 调用一次并关闭自身；返回 false → 不关闭。

**Test/Stage6Popups.test.ts**（或按弹窗拆文件，至少覆盖以下）
- `Level2TipPopup`：点击 `BG/btn_sure` → 播放 `sound/clickButton`、关闭自身；点击其它节点不关闭。
- `FirstPromptPopup`：点击 `imgBg/btnExit`、`imgBg/btnSure` 分别都能播放音效并关闭自身。
- `SidebarPopup`：点击根节点 → `PlatformManager.navigateToSidebar()` 被调用（Mock 日志 `[PlatformManager:Mock] 跳转侧边栏复访`）、关闭自身。
- `FeedbackPopup`：点击根节点关闭；`onClickSubmit()` 触发 toast（含 `感谢您的反馈`）并关闭。
- `ComingSoonPopup`：`onClickClose()` 关闭自身。

**Test/AnalyticsMock.test.ts**
- 临时替换 `console.log` 捕获输出：`track('e',{a:1})` 输出 `[Analytics:Mock] e {...}`；`enabled = false` 时不输出；`trackStartLevel(3)` 输出 `level_start` 与 `{ level: 3 }`；`trackFinishLevel(3,true,2,45)` 输出 `level_finish`；`trackAdClick('x',true)` 输出 `ad_reward`；测试后恢复 `enabled`。

**Test/PlatformManager.test.ts（扩充）**
- 非微信环境已测，新增模拟微信环境（设置 `globalThis.wx`）：
  - `isWechat === true`；`configure({ mockMode: false })` 后：
    - 激励视频：`createRewardedVideoAd` 返回伪造实例（记录 `onClose/offClose/onError/offError/load/show` 调用），`showRewardedVideoAd` 在 `load`→`show` 后通过保存的 `onClose` 回调返回 `{ isEnded: true }` → resolve true；`{ isEnded: false }` → resolve false；`load` reject 时回退 `show` 再 reject → resolve false；
    - Banner：`showBannerAd` 创建并 `show()`，二次调用复用同一实例；`hideBannerAd` 调用 `hide()`；
    - 插屏：`showInterstitialAd` 调用 `createInterstitialAd` 的 `load/show`；
    - 分享：`shareAppMessage('q=1')` 传给 `wx.shareAppMessage` 的 `title/imageUrl/query` 正确并 resolve true；
    - 侧边栏：`navigateToSidebar()` 调用 `wx.navigateToScene({ scene: 'sidebar' })`。
  - 用例结束删除 `globalThis.wx` 并恢复 `mockMode`。
- `AudioManager.vibrateShort` 在 `wx.vibrateShort` 存在且设置开启时被调用（可放在 AudioManager.test 或此处）。

**Test/GameModel.test.ts 扩充**
- `forceWin()`：idle / `isPaused` / `isSettled` / 已 `win` 时返回 false 且状态不变；playing 时返回 true、`orderQueue` 清空、`currentOrder === null`、`status === 'win'`、`isSettled === true`、`boardItems` 数量不变；再次调用返回 false。

**Test/GameLayer.test.ts 扩充与适配**
- 适配：现有进入第 1 关/第 2 关的用例会在首次进入时触发 Guide/Level2TipPopup；在不需要验证引导的用例里，可于 `beforeEach` 预设 `UserData.instance.data.guideCompleted = true; UserData.instance.data.level2TipShown = true;`（或按用例显式断言）。
- 引导触发：`guideCompleted=false` 首次 `onAdded({level:1})` 成功加载后 → `UIID.Guide` 被打开（渲染/请求断言）；`guideCompleted=true` 时不打开；`guideCompleted=false` 进入第 2 关不弹 Guide。
- 第二关提示：`level2TipShown=false` 首次进入第 2 关 → 标记置 true、存档已保存、`UIID.Level2TipPopup` 被打开；再次进入第 2 关不重复打开；`level2TipShown=true` 初始也不打开。
- 埋点：成功进入第 1 关后控制台出现 `[Analytics:Mock] level_start` 且包含 `level: 1`；`enterLevel(99)` 失败不输出 `level_start`。
- `debugInstantWin()`：在 playing 时调用返回 true → 模型 `status === 'win'`、`isSettled === true`、`orderQueue` 为空、`UserData.recordLevelWin` 生效（`maxUnlockedLevel`/`currentLevel`/`levelStars`/`levelBestTimes` 更新）、`LEVEL_WIN` 事件触发、`WinPopup` 被打开、`StatusLabel` 为 `通关成功！`；再次调用返回 false 且不重复写存档/不重复打开 WinPopup；在 `isPaused` 状态下调用返回 false。
- 失败（篮满）流程保持原断言，且新增 `Enter` 关卡时若 guideCompleted 未设置不被误触发（第 2 关首次会弹 Level2Tip，注意适配）。

**Test/HomeLayer.test.ts 扩充**
- `ndTop/btnSidebar` 点击 → 播放 `clickButton`、打开 `UIID.SidebarPopup`（不再 toast 暂未开放）；
- GM 自动入口：`globalThis.location = { search: '?gm=1' }` 时 `onAdded` 后在短延迟内打开 `UIID.GMLayer`；`search` 为 `''` 或 `'?foo=1'` 时不打开；同一实例 `onAdded` 重复调用不重复自动打开。

**Test/Root.test.ts**

- 保持原有断言；如第五阶段遗漏，补充确认 `start()` 调用 `PlatformManager.configure` 与 `AudioManager.init`、`bootstrapGame` 结束触发 `playMusic`。

## 五、运行验收

1. 用 Cocos Creator 打开工程，检查 `assets_bundle/prefab/layer` 下 `Guide.prefab`、`GMLayer.prefab` 及 `assets_bundle/prefab/popup` 下 `FirstPromptPopup / Level2TipPopup / SidebarPopup / FeedbackPopup / ComingSoonPopup` 根节点脚本均已正确识别，无 Missing Script（原版 `GameLayer.prefab` 除外，本阶段不使用）。
2. 清除本地存档（浏览器 Application → Local Storage 删除 `fkszw_offline_user_save_v1` 或新开无痕窗口）后预览：
   - 加载页 → 首页 → 开始游戏进入第 1 关；关卡加载完成后出现原版 `Guide` 引导遮罩，点击任意位置关闭；刷新页面重新进入第 1 关不再出现引导；
   - 用 GM 或正常通关进入第 2 关，首次出现原版 `Level2TipPopup`，点击确定后关闭；再次进入第 2 关不再出现；
   - 通关第 1 关结算后 `localStorage` 中可见 `guideCompleted`、`level2TipShown`、`levelStars`、`maxUnlockedLevel` 等字段被保存。
3. 首页点击侧边栏按钮 → 弹出原版 `SidebarPopup` → 点击任意位置关闭，控制台输出 `[PlatformManager:Mock] 跳转侧边栏复访`。
4. 地址栏加 `?gm=1` 刷新预览：首页出现后自动打开 GM 面板：
   - 点击加体力按钮：提示 `GM: 体力 +5`，体力实际增加（关闭 GM 后首页体力数字同步刷新）；
   - 在跳关输入框输入 `6` 点击跳关：GM 与首页关闭，进入第 6 关“……”（真实关卡名），正常加载背景/物品/订单；再打开 GM 面板点击“直接通关”→ GM 关闭，弹出 `WinPopup` 并显示星级与用时，返回首页后显示第 7 关，第 6 关对应的相册照片（如 `albumphoto.json` 中存在）解锁；
   - 在非关卡页面点击“直接通关”提示 `当前不在关卡中` 且 GM 不关闭；输入 `999` 跳关被限制到第 315 关。
5. 控制台埋点日志完整：进入每关输出 `[Analytics:Mock] level_start`；通关/失败输出 `[Analytics:Mock] level_finish`；观看广告（复活/加体力/清篮 Mock）输出 `[Analytics:Mock] ad_reward`。
6. 原有功能不回归：首页分享、开始/选关体力扣减、设置弹窗、结算下一关/回首页、复活/清篮、相册、排行、强制重开等均可正常使用。
7. 根目录执行 `npm test`：全部测试通过（已有测试适配 + 新增测试），无失败、无跳过。

## 六、交付记录

完成后按以下格式记录：

- 新增脚本清单与 `.meta` uuid 来源；修改的既有脚本与改动要点（特别列出 `_settleWin` 抽取、`debugInstantWin`、`forceWin`、引导触发位置、Home 侧边栏与 `?gm=1` 入口）。
- 测试替身（`EditBox`、`location`、`wx` 模拟）与 helpers 补充点。
- `npm test` 命令与结果统计（tests / pass / fail）。
- 逐项对照“运行验收”记录实际看到的结果；无法在编辑器中验证的项明确标为“未验证（仅自动化测试覆盖）”。
- 与原项目/本施工文档的差异说明（已知：`?gm=1` 自动打开 GM 为新增调试入口；`FirstPromptPopup` / `ComingSoonPopup` 与原项目一样未接触发；`FeedbackPopup` 脚本可用但 `btnFeedback` 保持隐藏；玩法页仍为代码构建 UI，原版 `GameLayer.prefab`、`Part1Item/Part2Item`、槽位解锁/道具、拖拽缩放/遮挡/飞行动画留待后续“玩法表现层升级”）；与文档偏差若无写“无偏差”。

---

## 附：第六阶段之后的剩余差异（供后续规划参考，不属于本阶段交付）

完成第六阶段后，原项目绝大部分系统（配置、美术、界面框架、流程、存档、体力、音频、平台 Mock、结算与外围弹窗、引导、GM）均已复刻，剩余的主要差异集中在**玩法表现层**，可作为后续单独阶段处理：

- 复用原版 `assets_bundle/prefab/layer/GameLayer.prefab`（脚本绑定 uuid `0ef2bb...`）替代当前代码构建的玩法界面；
- `Part1Item` / `Part2Item` 订单槽与暂存篮真实预制作 UI、订单槽第 3 槽与暂存篮第 6/7 槽激励视频解锁、订单磁铁/满单道具；
- `BoardView` 重写为原版交互：单指拖拽、双指缩放、鼠标滚轮、范围钳制、遮挡判定（被压住的物品不可点并抖动）、`PolygonHitUtil` 多边形精确点击；
- `ProjectileUtil` 物品飞向订单/暂存篮动画、`itemeffect.json` 对应音效、订单完成/槽位脉冲动画；
- 如需与原版完全一致的玩法 `GameModel`（单例 `GameModel.instance`、最多 3 订单槽 / 7 暂存槽的槽位模型、`settleWin/revive/unlockOrderSlot` 等），可在该阶段一并对齐。
