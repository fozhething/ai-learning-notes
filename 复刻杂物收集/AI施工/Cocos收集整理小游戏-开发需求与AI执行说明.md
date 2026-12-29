# 第一阶段 AI 执行文档：关卡初始化与运行预览

## 交付目标

在用户的新 Cocos Creator 3.8.8 / TypeScript 项目中，实现一个能直接预览的主场景。从主场景点击运行，默认进入第 1 关，屏幕上显示关卡名、当前订单、空暂存槽和按配置摆放的物品。通过两个测试按钮可切换第 1、2 关。此次“运行”以两关都能正确加载、显示、切换和重新初始化为完成标准。

## 给执行 AI 的说明

在用户指定的新工程中工作；若当前打开的是《疯狂收杂物》参考工程，先取得新工程路径。开始实现前，简述四个脚本的调用关系，尤其说明配置数据和本局状态分别由谁持有。实现时连接好场景、脚本、预制体、JSON 和切关入口，确保用户能从编辑器主场景直接运行。

## 脚本与数据流

| 脚本 | 对外职责 | 首轮实现 |
|---|---|---|
| ConfigLoader.ts | loadLevel(levelId) | 根据编号异步读取 JSON，返回有类型的关卡配置。缺失配置时给出可定位到关卡编号的错误。初版可用 resources.load 加载 assets/resources/levels 下的 JsonAsset。 |
| GameModel.ts | initLevel(config) | 从配置创建本局订单队列、当前订单、空篮子和运行状态。每次进关重新创建可变数据。用普通 TypeScript 编写，便于传入小配置单独验证。 |
| BoardView.ts | buildBoard(content) | 清理旧物品节点，实例化新节点，设置父节点、坐标、缩放、角度和显示顺序。相同外观的多个物品分别拥有独立实例。 |
| GameLayer.ts | enterLevel(levelId) | 等待读取配置，调用模型初始化，刷新标题和订单显示，调用棋盘生成。加载期间防止重复切关造成旧数据覆盖新画面。 |

调用顺序：GameLayer.enterLevel → ConfigLoader.loadLevel → GameModel.initLevel → 刷新订单与篮子 → BoardView.buildBoard → 当前关卡显示就绪。初版采用先读配置再传给模型的方案，目的是能独立验证 initLevel。

### 配置约定与可验收样例

以下是本学习项目建议采用的最小格式。type 表示收集分类，assetId 表示外观，instanceId 在本关内唯一。x/y 使用棋盘父节点局部坐标。默认 scaleX、scaleY 为 1，angle 为 0。content 后面的物品显示在上方。订单中的目标数量保持不变，collectedCount 在每次进关时从 0 开始。

```json
{
  "levelId": 1,
  "levelName": "文具桌",
  "activeOrderSlots": 1,
  "basketCapacity": 2,
  "orders": [
    { "type": "pencil", "count": 2 },
    { "type": "eraser", "count": 1 },
    { "type": "ruler", "count": 1 }
  ],
  "content": [
    { "instanceId": "p1", "type": "pencil", "assetId": "pencil", "x": -120, "y": 100 },
    { "instanceId": "p2", "type": "pencil", "assetId": "pencil", "x": 100, "y": 100 },
    { "instanceId": "e1", "type": "eraser", "assetId": "eraser", "x": -120, "y": -100 },
    { "instanceId": "r1", "type": "ruler", "assetId": "ruler", "x": 100, "y": -100 }
  ]
}
```

第二关使用另一套自定的名称、订单和摆放位置，至少有一项与第一关视觉上容易区分。按类型检查场景物品数量能满足订单。上述题材、容量及字段名属于首版建议值，可配合用户自有素材调整。

## 运行验收

1. 进入第一关，显示“文具桌”、铅笔订单 0/2、两个空篮槽和四个独立物品。
2. 依次进入第 1 关、第 2 关、再回第 1 关。名称、订单与物品均匹配当前配置，旧节点清空。重复进入同一关也不会叠加物品或订单。
3. 只修改 JSON 中一个物品的位置，重新进关后可见对应变化。输入不存在的关卡号时可以定位错误，随后仍可进入有效关卡。

## 交付记录

完成后列出主场景路径、四个脚本及两份关卡 JSON 的位置，说明在 Creator 中从哪个场景预览、用什么入口切关。逐项记录验收步骤、实际看到的结果和未验证项，区分代码检查与实际运行结果。