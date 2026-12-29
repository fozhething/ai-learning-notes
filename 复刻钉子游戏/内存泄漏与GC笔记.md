# 内存泄漏与 GC 笔记

> 配套阅读：[性能测量与指标笔记.md](./性能测量与指标笔记.md)、[合批与DrawCall优化笔记.md](./合批与DrawCall优化笔记.md)
> 项目：Cocos Creator 3.8.3，抖音小游戏方向

---

## 一、先分清两种内存

| 类型 | 谁在占 | 怎么看 |
|---|---|---|
| **纹理 / GPU 显存** | 加载过的图片、图集、RenderTexture、Buffer | Stats 里 `GFX Texture Mem / Buffer Mem` |
| **JS 堆内存** | 脚本对象、数组、JSON、闭包、节点引用 | Chrome DevTools → Memory（Heap Snapshot） |

两边都会导致闪退：iOS 小游戏进程内存超限会被系统直接杀；纹理显存往往是最大头。

### 纹理显存公式

```
显存 = 宽 × 高 × 4 字节（RGBA8）
```

- 与 PNG 文件大小无关：`p_imgs.png` 文件 554KB，但 2036×1792 → 约 **14.6MB** 显存；
- 1024² = 4MB，2048² = 16MB，4096² = 64MB；
- 压缩纹理（ASTC/ETC）可大幅降低（ASTC 6x6 约 3.55bpp，2048² 约 1.8MB）；
- 加载后一直占用，直到 `release` / 卸载 bundle；整张图集整张占，不能只用一小块。

---

## 二、引用（内存泄漏的基础）

**对象是电视机，变量是遥控器。** 变量存的是指向对象的引用，不是对象本身。

```ts
const a = { name: 'pin' };
const b = a;        // b 和 a 指向同一个对象
b.name = 'cat';
console.log(a.name); // 'cat'
```

值类型（number/string/boolean）赋值是复制值，互不影响。

**给变量/属性/数组元素赋一个对象，就多了一个引用。**

### GC 如何判断能回收：可达性

从 roots 出发沿引用链查找：

```
roots（全局对象、当前调用栈变量、定时器、事件注册表、引擎内部引用…）
   └─ 能走到的对象 → 活着，不能回收
   └─ 走不到的对象 → 垃圾，可回收
```

**没人用 ≠ 能回收**：只要还有一条引用链从根能走到它，它就活着。

### 哪些地方会产生引用

| 位置 | 例子 |
|---|---|
| 变量 / 成员属性 | `private boardView: BoardView` |
| 对象属性 | `view.node`、`pin.colorId` |
| 数组 / Map / Set | `this.views.push(view)`、`this.pinVisuals.set(pin.id, visual)` |
| 闭包（回调捕获外部变量） | `button.on(CLICK, () => this.close())` 捕获 `this` |
| 事件监听注册表 | `node.on(...)`、`director.on(...)` 存了回调和 target |
| 定时器 | `schedule`、`scheduleOnce`、`setTimeout` 持有回调 |
| Tween / 动画 | `tween(node)...start()` 持有目标和回调 |
| Promise 回调 | `.then(() => ...)` |
| 节点树 | 父节点 `children` ↔ 子节点 `parent` |
| 引擎/场景系统 | 场景、相机、材质、`assetManager` 缓存表 |

### 项目里的引用例子

- `GameEntry.boardView / controller`：成员变量引用；
- `BoardView.pinVisuals / pinViews` 等 Map：容器引用；
- `button.on(Button.EventType.CLICK, this.onOpen, this)`：事件表引用 `this`；
- `this.scheduleOnce(() => this.hide(), 0.5)`：定时器闭包引用 `this`；
- `tween(node).call(() => this.onDone()).start()`：Tween 引用节点与 `this`。

---

## 三、内存泄漏是什么

**内存泄漏 = 业务上早就不用的对象，因为还被某个地方引用着，GC 无法回收，导致内存只增不减。**

### 和“内存越界”不是一回事

| | 内存泄漏 | 内存越界 |
|---|---|---|
| 含义 | 该释放的内存没释放 | 读写超出分配的内存范围 |
| 后果 | 内存越占越多，最终卡顿/崩溃 | 数据错乱、崩溃 |
| 常见语言 | JS、Java、C# 等托管语言 | C/C++ 指针错误 |

### 常见泄漏来源

**JS / 代码层：**

- 全局变量 / 静态属性里一直 `push` 对象，从不清空；
- 闭包：回调持有对象/节点，回调没注销；
- 事件监听没 `off`；
- 定时器/延迟调用没清；
- 数组 / Map / Set 存了节点，节点销毁后没从容器删掉。

**Cocos 场景层：**

- 节点 `destroy()` 了但业务 Map/数组还保存它 → **Detached 节点**；
- 切关后旧关卡节点没销毁干净或被全局引用拉着；
- 资源加载后从不 `release`，或一直挂在常驻对象上；
- 单例/常驻系统（如 `PresentationDirector` 队列、`setTimeout`）残留已完成任务的引用。

### 项目可疑点（需核查）

- `BoardView.pinViews / pinVisuals / catViews` 等 Map 在 `dispose` 时是否全部 `clear()`；
- `GameEntry.levelListeners / winListeners / loseListeners`：视图是否重复注册且从不注销；
- `PresentationDirector` 队列和 `setTimeout` 回调；
- 各 View 的 `node.on(...)`、`scheduleOnce`、Tween；
- 每次 `loadLevel` 创建的 `BoardView` 旧实例是否仍被某处引用。

---

## 四、内存泄漏的后果

1. **内存持续上涨**：玩得越久越高，短时间测试看不出，上线后“玩一会儿闪退”；
2. **GC 变频繁/变长**：堆对象多 → GC 扫描耗时增加 → 周期性卡顿、掉帧；
3. **闪退**：达到 iOS/小游戏内存上限，进程被系统杀掉；
4. **加载变慢、发热耗电**：设备压力大，低端机最先出问题；
5. **GPU 显存泄漏**（纹理）比 JS 堆更致命，直接占显存；
6. **难复现**：泄漏是累积的。

### 判断“泄漏”还是“正常占用”

- **正常**：进关内存升高、退关回落到相近水平（平台差异允许小浮动）；
- **泄漏**：反复进关/开关弹窗，每次内存都涨、回不到基线；Heap Snapshot 中 `Node`、`Texture2D`、`SpriteFrame`、自定义类实例只增不减，有 Detached 节点。

---

## 五、怎么查（Chrome DevTools → Memory）

### 1. Heap Snapshot 对比法

1. 进入第 1 关 → 拍快照 S1；
2. 反复切关/重开/开关弹窗几次；
3. 拍快照 S2 → 用 **Comparison** 对比；
4. 看 `Node`、`Texture2D`、`SpriteFrame`、`PinView` 等数量是否明显增加；
5. 点进增多的对象 → 看 **Retainers**（谁还引用它）→ 顺着引用链找泄漏源头。

### 2. Detached 节点

已从场景移除但还被引用的节点，通常在：

- 业务数组 / Map 没删元素；
- 闭包 / 事件回调持有 `this`；
- 定时器未清。

### 3. Allocation instrumentation on timeline

录制一段时间，看每帧分配多少内存、哪个函数在分配 → 找热路径频繁 `new` 或拼接字符串。

### 4. 反复切关看显存

反复切关看 `GFX Texture Mem / Buffer Mem` 是否回落到基线；只涨不降 → 资源或节点没释放。

---

## 六、怎么预防/修复

**核心：谁注册谁注销，谁创建谁清理，谁持有谁松手。**

```ts
// 清空容器
this.pinVisuals.clear();
this.pinViews.clear();

// 注销事件
button.off(Button.EventType.CLICK, this.onOpen, this);

// 取消定时器
this.unscheduleAllCallbacks();

// 停止动画
tween.stopAllByTarget(node);

// 置空引用
this.boardView = null;
this.controller = null;
```

补充：

- 在 `onDestroy` / `dispose` / `onDisable` 里对称清理；
- 节点 `destroy()` 后业务容器中的引用一并移除；
- 资源不再使用用 `assetManager.releaseAsset` / `bundle.release` / `bundle.releaseAll()`，注意别释放仍在用的图集；
- 常驻对象/单例不要持有界面节点；
- 对象池设上限，避免池变成“另一种内存增长”（见对象池要点笔记）；
- 反复切关/开关弹窗后抽查内存是否回落。

---

## 七、一句话总结

> 引用就是“谁还拿着这个对象的遥控器”。变量、数组/Map、闭包、事件、定时器、Tween、节点树都会产生引用；GC 只回收“从根出发走不到”的对象。内存泄漏 = 业务不用了但某处还拿着遥控器没松手 → 内存只涨不降 → GC 卡顿 → 闪退。排查靠 Heap Snapshot 对比 + Retainers + Detached；预防靠“谁注册谁注销、谁创建谁清理”。
