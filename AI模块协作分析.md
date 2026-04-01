# 俄罗斯方块AI模块协作分析

## 一、模块整体架构

```mermaid
graph TB
    subgraph "游戏主循环"
        GE[GameEngine<br/>游戏引擎]
    end
    
    subgraph "AI 控制层"
        AC[AIController<br/>AI控制器]
    end
    
    subgraph "强化学习层"
        RL[RLAgent<br/>强化学习代理]
    end
    
    subgraph "状态评估层"
        SE[StateEvaluator<br/>状态评估器]
    end
    
    GE -->|调用update| AC
    AC -->|选择动作| RL
    AC -->|评估棋盘| SE
    RL -->|优化权重| SE
    
    style AC fill:#e1f5ff
    style RL fill:#fff4e1
    style SE fill:#e8f5e8
    style GE fill:#fce4ec
```

---

## 二、三个核心模块详解

### 1. StateEvaluator - 状态评估器 (底层)

**文件**: `src/ai/state-evaluator.js`

**核心职责**:
- 计算棋盘状态的4个关键指标
- 提供加权评分机制
- 是AI决策的基础

**评估指标**:

| 指标 | 说明 | 权重方向 | 默认权重 |
|------|------|----------|----------|
| **聚合高度** | 所有列高度的总和 | 负 | -0.510066 |
| **完整行数** | 完全填满的行数 | 正 | 0.760666 |
| **空洞数** | 上方有方块覆盖的空单元格 | 负 | -0.35663 |
| **凹凸度** | 相邻列高度差的绝对值之和 | 负 | -0.184483 |

**核心公式**:
```
score = w1×高度 + w2×消行 + w3×空洞 + w4×凹凸
```

---

### 2. AIController - AI控制器 (中层)

**文件**: `src/ai/ai-controller.js`

**核心职责**:
- 枚举所有可能的放置位置
- 调用StateEvaluator评估每个位置
- 生成从当前位置到目标位置的移动序列
- 按时间间隔执行移动，与游戏速度同步

**决策流程**:

```mermaid
sequenceDiagram
    participant GE as GameEngine
    participant AC as AIController
    participant SE as StateEvaluator
    
    GE->>AC: update(timestamp)
    Note over AC: 检查决策间隔
    
    alt 移动队列为空
        AC->>AC: evaluateAllPlacements()
        loop 遍历所有旋转×位置
            AC->>AC: _simulateAndEvaluate()
            AC->>SE: evaluate(grid)
            SE-->>AC: 返回分数
        end
        AC->>AC: findBestPlacement()
        AC->>AC: generateMoveSequence()
    end
    
    AC->>GE: executeMove(移动指令)
```

**关键算法**:
1. **位置枚举**: 遍历所有旋转状态 × X坐标组合
2. **模拟放置**: 创建棋盘副本，模拟下落和消行
3. **移动生成**: 先旋转 → 再水平移动 → 最后硬降

---

### 3. RLAgent - 强化学习代理 (上层)

**文件**: `src/ai/rl-agent.js`

**核心职责**:
- 使用Epsilon-Greedy策略平衡探索与利用
- 根据游戏结果动态调整评估权重
- 持久化学习数据到LocalStorage

**Epsilon-Greedy策略**:

```mermaid
graph TD
    A[选择动作] --> B{随机数 < ε?}
    B -->|是| C[探索: 随机选择位置]
    B -->|否| D[利用: 选择最高分位置]
    E[每局游戏后] --> F[ε = max(εmin, ε × 衰减系数)]
```

**学习流程**:
1. **探索阶段** (ε≈1): 大量尝试不同策略
2. **中期阶段**: 探索率逐渐降低
3. **成熟阶段** (ε≈0.01): 主要使用最佳策略

**权重更新机制**:
- 根据游戏表现计算性能指标(归一化到0-1)
- 表现好时强化当前权重方向
- 表现差时减弱权重方向
- 添加小幅度随机扰动跳出局部最优

---

## 三、模块协作关系详解

### 3.1 依赖关系

```mermaid
classDiagram
    class AIController {
        -StateEvaluator evaluator
        -RLAgent rlAgent
        +findBestPlacement()
        +generateMoveSequence()
        +update()
    }
    
    class RLAgent {
        -Object weights
        +selectAction()
        +updateWeights()
        +recordGame()
    }
    
    class StateEvaluator {
        -Object weights
        +evaluate()
        +calculateAggregateHeight()
        +calculateHoles()
    }
    
    AIController --> StateEvaluator: 持有实例
    AIController --> RLAgent: 可选持有
    RLAgent --> StateEvaluator: 引用DEFAULT_WEIGHTS
```

### 3.2 数据流

```
                ┌───────────────────────────────────┐
                │           GameEngine              │
                └───────────────┬───────────────────┘
                                │
                    ┌───────────▼───────────┐
                    │      AIController      │
                    └───────────┬───────────┘
                                │
            ┌───────────────────┼───────────────────┐
            │                   │                   │
┌───────────▼───────────┐       │       ┌───────────▼───────────┐
│    StateEvaluator     │       │       │       RLAgent         │
│  - 计算棋盘指标       │       │       │  - ε-greedy策略       │
│  - 加权评分           │       │       │  - 动态调整权重        │
└───────────────────────┘       │       └───────────┬───────────┘
                                │                   │
                                └───────────────────┘
```

### 3.3 两种运行模式

#### 模式1: 纯启发式AI (默认)
```
AIController + StateEvaluator
- 使用固定的DEFAULT_WEIGHTS
- 总是选择分数最高的放置位置
- 不进行学习和权重调整
```

#### 模式2: 强化学习AI
```
AIController + StateEvaluator + RLAgent
- 使用epsilon-greedy策略选择动作
- 每局游戏后更新权重
- 学习数据持久化存储
```

---

## 四、关键协作点

### 4.1 AIController ↔ StateEvaluator
- **调用点**: `AIController._simulateAndEvaluate()` (ai-controller.js:474-498)
- **作用**: 对每个模拟放置的棋盘进行评分
- **频率**: 每个方块约30-40次评估

### 4.2 AIController ↔ RLAgent
- **调用点**: `AIController.findBestPlacement()` (ai-controller.js:561-563)
- **作用**: 替代默认的贪心选择，使用epsilon-greedy策略
- **可选性**: 非必须，可插拔设计

### 4.3 RLAgent ↔ StateEvaluator
- **关联点**: `RLAgent` 导入 `DEFAULT_WEIGHTS` 作为初始权重
- **作用**: RLAgent优化后的权重可以注入到StateEvaluator
- **数据流向**: RLAgent → weights → StateEvaluator

---

## 五、设计亮点

1. **分层清晰**: 评估-决策-学习三层分离，职责明确
2. **可插拔架构**: RLAgent是可选组件，不影响基础AI功能
3. **面向接口**: 三个模块通过清晰的接口交互
4. **可配置**: 权重、探索率、学习率等参数均可调整
5. **可持久化**: 学习数据可保存和加载

---

## 六、调用链示例

```
游戏循环调用 ai.update()
    ↓
检查是否到决策时间
    ↓
移动队列为空 → 开始规划
    ↓
evaluateAllPlacements()
    ├─ 遍历4种旋转
    │   └─ 遍历所有X坐标
    │       └─ _evaluatePlacement()
    │           └─ _simulateAndEvaluate()
    │               └─ evaluator.evaluate() ← StateEvaluator
    ↓
findBestPlacement()
    └─ 有RLAgent ? rlAgent.selectAction() : 选最高分 ← RLAgent
    ↓
generateMoveSequence()
    ↓
executeNextMove()
    ↓
回调游戏引擎执行移动
```
