# AI 模块协作分析（代码级）

## 文件列表

- `state-evaluator.js` - `StateEvaluator` 类
- `rl-agent.js` - `RLAgent` 类
- `ai-controller.js` - `AIController` 类

---

## 模块创建关系

```mermaid
graph LR
    A[AIController] -->|1. 内部创建<br>或传入| B[StateEvaluator]
    A[AIController] -->|2. 可选传入| C[RLAgent]
    C[RLAgent] -.->|仅导入常量<br>DEFAULT_WEIGHTS| D[state-evaluator.js]
```

> 注意：RLAgent 只导入了 DEFAULT_WEIGHTS 常量，与 StateEvaluator 实例没有直接交互

### 代码对应

**AIController 构造函数** (`ai-controller.js:174-224`):
```javascript
constructor(evaluator = null, rlAgent = null) {
    this.evaluator = evaluator || new StateEvaluator();  // 创建或使用传入的
    this.rlAgent = rlAgent;  // 可选，不自动创建
}
```

**RLAgent 导入** (`rl-agent.js:44`):
```javascript
import { DEFAULT_WEIGHTS } from './state-evaluator.js';
```

---

## 核心调用链

```mermaid
sequenceDiagram
    participant AC as AIController
    participant SE as StateEvaluator
    participant RA as RLAgent(可选)
    
    Note over AC: 入口：findBestPlacement()
    AC->>AC: evaluateAllPlacements()
    
    loop 遍历每个 (x, rotation)
        AC->>AC: _evaluatePlacement()
        AC->>AC: _simulateAndEvaluate()
        AC->>SE: evaluate(grid)
        SE-->>AC: score
    end
    
    alt 有 rlAgent
        AC->>RA: selectAction(placements)
        RA-->>AC: placement
    else 无 rlAgent
        AC->>AC: 选 score 最高的
    end
    
    AC->>AC: generateMoveSequence()
```

---

## 详细数据流向

### 1. AIController → StateEvaluator

**调用点**: `ai-controller.js:497`
```javascript
// _simulateAndEvaluate() 内
return this.evaluator.evaluate(gridCopy);
```

**输入**: `gridCopy` (二维数组，模拟放置后的棋盘)
**输出**: `number` (评估分数)

---

### 2. AIController → RLAgent (可选)

**调用点**: `ai-controller.js:561-563`
```javascript
if (this.rlAgent && typeof this.rlAgent.selectAction === 'function') {
    return this.rlAgent.selectAction(placements);
}
```

**输入**: `placements` (数组，每个元素 `{x, rotation, score, y}`)
**输出**: `placement` (选中的单个放置位置对象)

---

## RL 回写权重问题

### 代码中的相关部分

**RLAgent.updateWeights()** (`rl-agent.js:487-504`):
```javascript
updateWeights(gameResult) {
    // ... 调整 this.weights ...
    this._adjustWeightsFromMetrics(finalBoardMetrics, performance);
    this._adjustWeightsFromPerformance(performance);
}
```

**但是** —— **关键问题**:
- `RLAgent` 有自己的 `this.weights` (`rl-agent.js:290`)
- 但 `RLAgent` **从未调用** `StateEvaluator.setWeights()`
- `AIController` 也没有把 `RLAgent.weights` 同步给 `StateEvaluator`

### 结论

**RLAgent 的权重调整不会影响 StateEvaluator 的评估** —— 两者的权重是独立管理的。

---

## StateEvaluator 的调用链路

```
AIController.evaluateAllPlacements()
  ↓
AIController._evaluatePlacement()
  ↓
AIController._simulateAndEvaluate()
  ↓
StateEvaluator.evaluate()
  ↓
  ├─ calculateAggregateHeight()
  ├─ calculateCompleteLines()
  ├─ calculateHoles()
  └─ calculateBumpiness()
```

---

## 三个文件的核心方法互调表

| 调用方 | 被调用方 | 方法 | 位置 |
|--------|----------|------|------|
| AIController | StateEvaluator | `evaluate()` | ai-controller.js:497 |
| AIController | RLAgent (可选) | `selectAction()` | ai-controller.js:562 |
| RLAgent | StateEvaluator | (无，仅导入 DEFAULT_WEIGHTS) | rl-agent.js:44 |
