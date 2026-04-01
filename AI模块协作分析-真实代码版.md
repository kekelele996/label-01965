# 俄罗斯方块AI模块协作分析（真实代码版）

---

## 一、真实架构图

```mermaid
graph TB
    subgraph "main.js 入口"
        M[main.js TetrisApp]
    end
    
    subgraph "AIController"
        AC[ai-controller.js]
    end
    
    subgraph "RLAgent"
        RL[rl-agent.js]
    end
    
    subgraph "StateEvaluator"
        SE[state-evaluator.js]
    end
    
    M -->|第67-70行<br/>分别实例化| SE
    M -->|分别实例化| RL
    M -->|第70行<br/>传入构造函数| AC
    
    AC -->|第187行<br/>持有实例| SE
    AC -->|第194行<br/>持有实例| RL
    
    RL -.->|❌ 代码中没有做| SE
    
    note over RL,SE: RLAgent权重**没有**回写到StateEvaluator！
    
    style AC fill:#e1f5ff
    style RL fill:#fff4e1
    style SE fill:#e8f5e8
    style M fill:#fce4ec
```

---

## 二、关键结论（附代码证据）

### ❗ 核心发现：RLAgent 权重没有回写到 StateEvaluator

**现状：两个对象各有一套独立的 weights**

| 对象 | weights来源 | 是否同步 |
|------|------------|----------|
| StateEvaluator | 初始化时传入，之后不再变化 | ❌ 不同步 |
| RLAgent | 自己维护 DEFAULT_WEIGHTS，游戏结束后更新 | ❌ 不同步 |

**代码证据1 - 初始化时各自独立（main.js 第67-70行）：**
```javascript
// main.js:67-70
this.stateEvaluator = new StateEvaluator();       // 用 DEFAULT_WEIGHTS
this.rlAgent = new RLAgent();                     // 也用 DEFAULT_WEIGHTS
this.rlAgent.loadFromStorage();
this.aiController = new AIController(this.stateEvaluator, this.rlAgent);
```

**代码证据2 - 全代码库搜索：没有权重同步调用：**
```bash
# 搜索结果中，没有任何地方：
# rlAgent.getWeights() → stateEvaluator.setWeights()
```

**代码证据3 - RLAgent.updateWeights() 只更新自己的 weights：**
```javascript
// rl-agent.js:487-504
updateWeights(gameResult) {
    // ... 只更新 this.weights，没有回写
    this.weights.aggregateHeight -= adjustment * 0.1;
    this.weights.completeLines += adjustment * 0.1;
    // ❌ 没有调用 this.evaluator.setWeights()
}
```

---

## 三、真实调用链

```mermaid
sequenceDiagram
    participant M as main.js
    participant AC as AIController
    participant RL as RLAgent
    participant SE as StateEvaluator

    Note over M: 初始化阶段
    M->>SE: new StateEvaluator()
    M->>RL: new RLAgent()
    M->>AC: new AIController(SE, RL)

    Note over M,AC: 游戏运行中
    M->>AC: update() 每帧调用
    AC->>AC: evaluateAllPlacements()
    loop 每个放置位置
        AC->>AC: _simulateAndEvaluate()
        AC->>SE: evaluate(grid) ← 只用 SE 的 weights
    end
    
    AC->>RL: selectAction(placements) ✅ 这里接上了
    
    Note over M,RL: 游戏结束时
    M->>RL: recordGame(score, lines)
    RL->>RL: updateWeights() ← 只更新RL自己！
    RL->>RL: saveToStorage()
    
    Note over RL,SE: ⚠️  关键断点
    Note over RL,SE: RL更新权重后<br/>没有回写到SE！
```

---

## 四、三个模块真实协作关系

### 1. StateEvaluator
**实际作用**：纯计算器，weights 初始化后就不动了
```javascript
// state-evaluator.js:211-229
evaluate(board) {
    // 只用自己的 this.weights，和RLAgent完全无关
    return w1×高度 + w2×消行 + w3×空洞 + w4×凹凸
}
```

### 2. AIController
**实际作用**：
- 枚举所有放置位置
- 用 StateEvaluator 评分
- RLAgent 只负责选动作（探索or利用）
```javascript
// ai-controller.js:561-563 ✅ 这里确实接上了
if (this.rlAgent && typeof this.rlAgent.selectAction === 'function') {
    return this.rlAgent.selectAction(placements);
}
```

### 3. RLAgent
**实际作用**：
- ✅ epsilon-greedy 选动作
- ✅ 每局游戏后更新自己的 weights
- ✅ 保存到 localStorage
- ❌ **没有**把自己的 weights 回写给 StateEvaluator

---

## 五、"学习"的真相

### 当前实际情况：
1. ✅ RLAgent确实在更新自己的 weights
2. ✅ RLAgent确实把 weights 存到 localStorage
3. ❌ 但是 AIController 用的 StateEvaluator 的 weights 永远不变
4. ❌ loadFromStorage() 加载的权重也只存在于 RLAgent 自己身上

### 断点位置：
```
RLAgent.updateWeights() 
        ↓
    更新了 this.weights
        ↓
    ❌ 缺少这一步：this.evaluator.setWeights(this.weights)
        ↓
StateEvaluator.weights 还是初始值
```

---

## 六、总结

| 功能 | 有没有实现 | 代码位置 |
|------|-----------|----------|
| AIController调用StateEvaluator评分 | ✅ 有 | ai-controller.js:497 |
| AIController调用RLAgent选动作 | ✅ 有 | ai-controller.js:562 |
| RLAgent每局更新自己的权重 | ✅ 有 | rl-agent.js:606-634 |
| RLAgent权重回写到StateEvaluator | ❌ **没有** | 全代码库找不到 |
| 加载的权重用于实际评估 | ❌ **没有** | 只存在于RLAgent |

---

> **本质：**
> 
> 现在的 RLAgent 只影响"探索还是利用"，不影响"如何评分"。
> 
> 所谓的"强化学习"目前只改变探索率，评分权重学了也白学。
