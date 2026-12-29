# 性能分析工具 Profiles 实操笔记

> 配套阅读：[性能测量与指标笔记.md](./性能测量与指标笔记.md)、[CPU与渲染优化笔记.md](./CPU与渲染优化笔记.md)、[内存泄漏与GC笔记.md](./内存泄漏与GC笔记.md)
> 工具：抖音开发者工具 → 调试器 → **Profiles**（Chromium DevTools 风格，与 Chrome DevTools → Performance/Memory 基本同源）

---

## 一、打开位置

- 抖音开发者工具底部「调试器」区域 → 顶部标签 `Console / Sources / Network / Profiles / Storage / Mock / Sensors`；
- 点 **Profiles**。

## 二、四种 Profiling 类型

| 类型 | 作用 | 什么时候用 |
|---|---|---|
| **Record JavaScript CPU Profile** | 录一段时间 JS 执行，统计函数耗时（火焰图） | 找“哪段代码卡帧”：`update`、`BoardView.setup`、tween 回调 |
| **Heap snapshot** | 给当前 JS 堆拍快照，看对象类型/数量/占用 | 查内存泄漏：操作前拍一张、操作后拍一张对比 |
| **Allocation instrumentation on timeline** | 按时间轴记录内存分配，可框选时间段看“分配了且结束时仍活着”的对象 | 查泄漏最直接：找谁不断创建不释放 |
| **Allocation sampling** | 采样记录内存分配（开销低、精度略低） | 长时间运行的分配概况 |

- `Record allocation stacks`：勾上会记录调用栈（额外开销大些），查泄漏时勾；
- 左侧 `CPU PROFILES` 列表是已录制的 profile，点条目看结果；
- 左上红点开始，`Stop`（或红点）结束，垃圾桶删除。

## 三、通用操作流程

**选类型 → 红点开始 → 模拟器里固定操作 5~10 秒 → Stop → 点左侧条目看结果**。

固定测试动作（可重复对比）：

- 第 1 关连点 10 颗钉子，等飞行动画结束；
- 重开 / 切关 3 次；
- 打开设置/道具页 → 关闭，重复几次。

## 四、每类结果怎么看

### 1. CPU Profile（火焰图 / Bottom-Up）

- **Flame Chart**：横轴时间，竖块宽度 = 耗时；越宽的块越值得查，从下往上找自己代码（`BoardView`、`PinView`、`PresentationDirector`、`HomeView.update` 等）；
- **Bottom-Up**：按函数聚合耗时排序，看 **Self Time / Total Time**，自己函数排在前面就是优化目标；
- **Call Tree**：看调用链；
- 重点找**自己脚本里的长函数**；引擎内部耗时（渲染、tween 驱动）多数正常。

### 2. Heap snapshot（泄漏排查）

1. 操作前拍 S1（如刚进 Home）；
2. 来回切关 3 次 / 开关弹窗 3 次；
3. 再拍 S2；
4. 选 S2，切 **Comparison** 对比 S1，按 `Size Delta` / `# New` 排序；
5. 看 `Node`、`Texture2D`、`SpriteFrame`、`PinView` 等是否只增不减；
6. 点对象看 **Retainers**（谁还引用它）→ 找泄漏源头（数组、Map、闭包、事件、定时器）。

### 3. Allocation instrumentation on timeline

1. 勾 `Record allocation stacks` → 开始；
2. 反复切关 / 开关界面 → Stop；
3. 框选一段时间段，看“在该时段分配、结束时仍存活”的对象；
4. 持续存在的旧节点/组件/闭包就是泄漏源，按调用栈定位创建位置。

### 4. 选 JS VM 实例与堆大小数字

截图中的：

```
49.3 MB ↓91.9 kB/s 127.0.0.1:7044
Total JS heap size
```

- **49.3 MB** = 该 JS 虚拟机当前 **JS 堆大小**（`127.0.0.1:7044` 是模拟器里运行游戏的 JS VM）；
- **↓91.9 kB/s / ↑4.8 kB/s** = 堆变化速率（下降表示 GC 刚回收；上升表示在增长）；
- **只包含 JS 对象**（脚本对象、数组、Map、字符串、闭包、引擎 JS 侧包装对象）。

**它不等于游戏全部内存**：

| 内存类型 | 在哪里看 |
|---|---|
| GPU 纹理显存 | Cocos Stats `GFX Texture Mem` |
| GPU Buffer 显存 | Cocos Stats `GFX Buffer Mem` |
| 引擎原生/WASM 内存、音频缓冲 | 任务管理器 / PerfDog / 真机工具 |
| 宿主/模拟器/DevTools 开销 | 系统任务管理器 |

**看趋势而非绝对值**：反复切关/开关弹窗后基线抬高不回落 → 疑似泄漏；频繁大幅波动 → GC 频繁（热路径分配多）。录制 profile 本身会增加少量内存，属正常。

## 五、注意事项

- 这是 **JS 侧**分析，不显示 FPS/DrawCall；看帧率/DrawCall 用 Cocos Stats（预览 Stats 或临时 `director.setDisplayStats(true)`）或抖音「实验室 → 性能测试工具」；
- 模拟器数据用于定位代码，真机性能用「真机调试」和平台性能测试；
- 别挂着录制长时间不操作；
- 每次测试前停掉旧录制、删掉无用 profile，保持动作一致便于对比。

---

## 一句话

> CPU Profile 找“谁耗时”，Heap Snapshot / Allocation timeline 找“谁只分配不释放”；红色 ↓/↑ 表示 JS 堆变化速率；49MB 只是 JS 堆，不是整包内存。工具不必背菜单，会按“录 → 操作 → 停 → 看排序/对比”用起来就行。
