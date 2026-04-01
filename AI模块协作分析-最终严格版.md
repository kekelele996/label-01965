# 俄罗斯方块AI模块协作分析（严格按代码）

---

## 一、架构图（100%按代码）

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
    
    M -->|1. new StateEvaluator()| SE
    M -->|2. new RLAgent()| RL
    M -->|3. new AIController(SE, RL)| AC
    
    AC -->|持有引用| SE
    AC -->|持有引用| RL
    
    RL -.->|❌ 代码中无调用| SE
    
    note over RL: 只负责selectAction<br/>不影响评分
    
    style AC fill:#e1f5ff
    style RL fill:#fff4e1
    style SE fill:#e8f5e8
    style M fill:#fce4ec
```

---

## 二、真实调用顺序（严格按代码行）

### 初始化阶段 (main.js 第67-70行)

```javascript
// main.js:67-70
this.stateEvaluator = new StateEvaluator();    // 1. 独立实例化，用DEFAULT_WEIGHTS
this.rlAgent = new RLAgent();                  // 2. 独立实例化，也用DEFAULT_WEIGHTS
this.rlAgent.loadFromStorage();                // 3. 加载存储，只改RL自己的weights
this.aiController = new AIController(
    this.stateEvaluator,                       // 4. 两个对象分别传进去
    this.rlAgent
);
```

---

### 运行阶段调用链

```mermaid
sequenceDiagram
    participant M as main.js
    participant AC as AIController
    participant RL as RLAgent
    participant SE as StateEvaluator

    Note over M,SE: 游戏运行中，每帧
    M->>AC: update() 第128行
    
    AC->>AC: evaluateAllPlacements()
    
    loop 每个旋转 × 每个X坐标
        AC->>AC: _simulateAndEvaluate()
        AC->>SE: evaluate(grid) ✅ 只用SE的weights
        SE-->>AC: 返回分数
    end
    
    alt 有RLAgent
        AC->>RL: selectAction(placements) ✅ 仅这一个调用
        RL-->>AC: 返回选好的位置
    else 无RLAgent
        AC->>AC: 选分数最高的
    end
    
    AC->>AC: generateMoveSequence()
    AC->>M: 执行移动
```

**代码证据** (ai-controller.js 第561-563行):
```javascript
// 这是AIController对RLAgent的唯一调用
if (this.rlAgent && typeof this.rlAgent.selectAction === 'function') {
    return this.rlAgent.selectAction(placements);
}
```

---

### 游戏结束阶段 (main.js 第206-209行)

```javascript
// main.js:206-209
if (this.aiController.isEnabled()) {
    this.rlAgent.recordGame(score, lines);    // ✅ 只调用recordGame
    this.rlAgent.saveToStorage();             // ✅ 只调用saveToStorage
    this.controlPanel.updateAIStats();
}
```

---

## 三、三个模块的真实职责

### 1. StateEvaluator
**实际做的事：**
- 计算4个棋盘指标：高度、消行、空洞、凹凸
- 用固定的weights加权求和
- weights初始化后就不再变化

**代码证据** (state-evaluator.js 第177行):
```javascript
constructor(weights = null) {
    this.weights = weights ? { ...weights } : { ...DEFAULT_WEIGHTS };
}
// 全文件没有其他地方修改this.weights
```

---

### 2. AIController
**实际做的事：**
- 枚举所有可能的放置位置
- 调用StateEvaluator给每个位置打分
- 如果有RLAgent，交给RLAgent选位置
- 生成移动序列，按时间间隔执行

**代码证据** (ai-controller.js 第187-194行):
```javascript
this.evaluator = evaluator || new StateEvaluator();
this.rlAgent = rlAgent;
// 没有任何代码同步两者的weights
```

---

### 3. RLAgent
**实际做的事：**
- epsilon-greedy策略选动作（探索或利用）
- 每局结束记录分数，衰减epsilon
- 自己维护一套weights，存到localStorage

**不做的事（代码里完全没有）：**
- ❌ 不把自己的weights回写给StateEvaluator
- ❌ 每局结束不更新权重（updateWeights方法存在但没人调用）

**代码证据** (全代码库搜索结果):
```bash
# 没有任何地方调用 rlAgent.updateWeights()
# 没有任何地方调用 evaluator.setWeights()
```

---

## 四、最终结论（100%和代码一致）

| 调用关系 | 是否存在 | 代码位置 |
|---------|---------|----------|
| main.js → AIController.update() | ✅ 有 | main.js:128 |
| AIController → StateEvaluator.evaluate() | ✅ 有 | ai-controller.js:497 |
| AIController → RLAgent.selectAction() | ✅ 有 | ai-controller.js:562 |
| main.js → RLAgent.recordGame() | ✅ 有 | main.js:207 |
| main.js → RLAgent.saveToStorage() | ✅ 有 | main.js:208 |
| RLAgent → StateEvaluator.setWeights() | ❌ 没有 | 不存在 |
| 任何地方 → RLAgent.updateWeights() | ❌ 没有 | 不存在 |

---

## 总结

**现状就是：**
1.  StateEvaluator 用固定权重打分，永远不变
2.  RLAgent 只负责在选位置的时候要不要随机探索
3.  两套weights各管各的，互不干涉
4.  updateWeights方法写了但没人调用，属于死代码
