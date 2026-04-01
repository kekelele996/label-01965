# 俄罗斯方块 AI 系统架构分析 - 代码实际情况

## 概述

俄罗斯方块 AI 自动玩系统由三个核心模块组成。**注意：本文档基于代码实际运行情况编写，不是基于注释的"理想设计"。**

---

## 一、整体架构图（代码真实情况）

```mermaid
%%{ init: { 'theme': 'default', 'themeVariables': { 'fontFamily': 'system-ui' } } }%%
graph TD
    subgraph 游戏主循环 [Game Main Loop]
        GE[GameEngine<br/>游戏引擎]
    end

    subgraph AI 系统层 [AI System Layer - 实际运行状态]
        AC[AIController<br/>AI控制器]
        RLA[RLAgent<br/>强化学习代理]
        SE[StateEvaluator<br/>状态评估器]
    end

    subgraph 数据持久化 [Data Persistence]
        LS[LocalStorage<br/>本地存储]
    end

    %% 实际运行的数据流
    GE -->|1. 棋盘 + 方块| AC
    AC -->|2. 枚举所有放置位置| AC
    AC -->|3. 模拟放置后棋盘| SE
    SE -->|4. 返回评估分数| AC
    AC -->|5. Placements 候选集| RLA
    RLA -->|6. Epsilon-Greedy 选择| AC
    AC -->|7. 生成移动序列| AC
    AC -->|8. 执行移动指令| GE
    
    %% RLA 持久化 - 注意：权重加载断裂
    RLA -->|保存: 权重+统计| LS
    LS -->|加载: 权重→RLA内部| RLA
    
    %% ⚠️ 关键断裂点 - 代码中不存在这个连接
    noteOver RLA,SE: ⚠️ 代码断裂点：RLA.weights<br/>永远不会同步到 SE.weights
    
    %% 游戏结束后实际发生的
    GE -->|游戏结束| RLA
    RLA -->|仅: 记录统计<br/>仅: 衰减epsilon<br/>❌ 不会更新权重| RLA
    RLA -->|保存到存储| LS

    %% 样式
    classDef core fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef evaluator fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    classDef rl fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef storage fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef engine fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    classDef broken fill:#ffcdd2,stroke:#b71c1c,stroke-width:2px,stroke-dasharray:5,5
    
    class AC core
    class SE evaluator
    class RLA rl
    class LS storage
    class GE engine
```

---

## 二、模块职责与代码实际情况

### 1. StateEvaluator.js - 状态评估器

✅ 代码与设计一致，运行正常

| 评估指标 | 默认权重 | 权重方向 | 说明 |
|---------|---------|---------|------|
| `aggregateHeight` | -0.510066 | 负 | 所有列高度之和 |
| `completeLines` | 0.760666 | 正 | 完整行数 |
| `holes` | -0.35663 | 负 | 空洞数 |
| `bumpiness` | -0.184483 | 负 | 相邻列高度差之和 |

---

### 2. RLAgent.js - 强化学习代理

⚠️ **设计 vs 实际运行的重大差异**

| 设计功能 | 代码中实际是否发生 | 备注 |
|---------|------------------|------|
| Epsilon-Greedy 动作选择 | ✅ 是 | `selectAction()` 正常工作 |
| 游戏统计记录 | ✅ 是 | `recordGame()` 更新统计 |
| 探索率自动衰减 | ✅ 是 | `recordGame()` 调用 `decayEpsilon()` |
| 权重自动更新 | ❌ 否 | `updateWeights()` **从未被调用** |
| 权重同步到评估器 | ❌ 否 | 完全没有这个逻辑 |
| LocalStorage 持久化 | ✅ 是 | 但加载后权重不会生效 |

#### Epsilon-Greedy 策略（实际运行）
```mermaid
graph LR
    A[开始] --> B{随机数 < epsilon ?}
    B -->|是 - 探索| C[随机选择放置位置]
    B -->|否 - 利用| D[选择分数最高的位置]
    C --> E[返回选择结果]
    D --> E
```

#### ❗️ 游戏结束后实际发生的流程
```mermaid
sequenceDiagram
    participant GE as GameEngine
    participant Main as main.js
    participant RLA as RLAgent
    
    Note over Main: === 游戏结束 ===
    GE->>Main: onGameOver(score, lines)
    
    Main->>RLA: recordGame(score, lines)
    Note over RLA: 1. gamesPlayed++
    Note over RLA: 2. 更新总分/最高分/平均分
    Note over RLA: 3. 添加到分数历史
    Note over RLA: 4. decayEpsilon() ✅
    Note over RLA: ❌ updateWeights() 不会调用!
    
    Main->>RLA: saveToStorage()
    Note over RLA: RLA 内部的权重被保存了<br/>但它从未影响过实际决策
```

---

### 3. AIController.js - AI 控制器

✅ 代码与设计一致，运行正常

#### 单步决策流程（完全按代码实现）
```mermaid
sequenceDiagram
    participant GE as GameEngine
    participant AC as AIController
    participant SE as StateEvaluator
    participant RLA as RLAgent
    
    GE->>AC: update(board, tetromino, time)
    
    Note over AC: === 决策时间到? ===
    
    alt 移动队列为空
        AC->>AC: evaluateAllPlacements()
        loop 遍历所有 rotation
            loop 遍历所有 X 坐标
                AC->>AC: 模拟方块下落到底部
                AC->>AC: 复制棋盘 + 模拟放置 + 模拟消行
                AC->>SE: evaluate(gridCopy)
                Note over SE: 🔴 永远使用 SE 自己的 weights
                Note over SE: 🔴 与 RLA.weights 完全无关
                SE-->>AC: 返回分数
                AC->>AC: 记录该 placement
            end
        end
        
        alt 有 RLAgent
            AC->>RLA: selectAction(placements)
            Note over RLA: epsilon-greedy 选择
            RLA-->>AC: 返回选中的 placement
        else 无 RLAgent
            AC->>AC: 选择分数最高的 placement
        end
        
        AC->>AC: generateMoveSequence()
        Note over AC: [旋转 → 水平移动 → drop]
    end
    
    AC->>AC: executeNextMove()
    AC-->>GE: callback(move)
```

---

## 三、架构断裂点（代码 vs 设计）

```mermaid
graph TD
    subgraph "初始化流程 main.js:66-70"
        A[1. new StateEvaluator()] --> B[使用 DEFAULT_WEIGHTS]
        C[2. new RLAgent()] --> D[使用 DEFAULT_WEIGHTS]
        E[3. rlAgent.loadFromStorage()] --> F[存储的权重 → RLA.weights]
        G[4. new AIController(SE, RLA)]
    end
    
    subgraph "实际决策时"
        H[AIController.evaluateAllPlacements()] --> I[调用 SE.evaluate()]
        I --> J[使用 SE 自己的 DEFAULT_WEIGHTS]
        K[RLA.selectAction()] --> L[只做随机/贪婪选择<br/>不涉及权重]
    end
    
    noteOver F,J: ⚠️ 重大断裂<br/>RLA.loadFromStorage() 加载的权重<br/>只存在于 RLA 内部<br/>SE 永远使用 DEFAULT_WEIGHTS<br/>存储的权重实际上从未用于决策!
    
    style noteOver fill:#ffcdd2,stroke:#b71c1c
```

### 三个具体的架构断裂点：

**断裂点 1 - 权重更新从未触发**
- `updateWeights(gameResult)` 方法存在
- 但 `recordGame()` 中**没有调用**它
- `main.js` 游戏结束回调中也**没有调用**它
- 只在单元测试中被调用

**断裂点 2 - 两套权重永不同步**
- StateEvaluator 有自己的 `this.weights`
- RLAgent 也有自己的 `this.weights`  
- 代码中**没有任何地方**把 RLAgent.weights 同步到 StateEvaluator
- `AIController.setEvaluator()` 也不会做权重同步

**断裂点 3 - 加载的权重永不生效**
- `RLAgent.loadFromStorage()` 把权重加载到 `RLAgent.weights`
- 但 AIController 使用的是 StateEvaluator
- 所以 LocalStorage 中保存的"学习成果"，重启后实际上**完全不影响 AI 决策**

---

## 四、数据流转时序图（代码真实情况）

```mermaid
sequenceDiagram
    participant Main as main.js
    participant GE as GameEngine
    participant AC as AIController
    participant SE as StateEvaluator
    participant RLA as RLAgent
    participant LS as LocalStorage
    
    Note over Main: === 初始化阶段 ===
    Main->>SE: new StateEvaluator()
    Note over SE: weights = DEFAULT_WEIGHTS
    Main->>RLA: new RLAgent()
    Note over RLA: weights = DEFAULT_WEIGHTS
    Main->>RLA: loadFromStorage()
    Note over RLA: weights = 从存储加载
    Note over SE: weights 仍然 = DEFAULT_WEIGHTS ⚠️
    Main->>AC: new AIController(SE, RLA)
    
    Note over Main: === 游戏运行中 ===
    loop 每帧
        alt AI 已启用
            Main->>AC: update(board, tetromino, time, callback)
            
            alt 无待执行移动
                AC->>AC: evaluateAllPlacements()
                loop 每个 placement
                    AC->>SE: evaluate(gridCopy)
                    Note over SE: 使用 SE 自己的 weights
                    SE-->>AC: score
                end
                AC->>RLA: selectAction(placements)
                Note over RLA: 只做 epsilon-greedy<br/>不碰权重
                RLA-->>AC: 选定 placement
                AC->>AC: 生成移动队列
            end
            
            AC->>AC: executeNextMove()
            AC-->>Main: callback(move)
            Main->>GE: moveLeft/Right/Rotate/Drop()
        end
    end
    
    Note over Main: === 游戏结束 ===
    GE-->>Main: onGameOver(score, lines)
    Main->>RLA: recordGame(score, lines)
    Note over RLA: 1. 更新统计
    Note over RLA: 2. decayEpsilon()
    Note over RLA: ❌ 不调用 updateWeights!
    Main->>RLA: saveToStorage()
    Note over RLA: 保存 RLA.weights 到存储<br/>但这些权重从未影响过决策
```

---

## 五、关键协作模式总结（基于代码）

| 调用方 | 被调用方 | 交互场景 | 实际发生 |
|-------|---------|---------|---------|
| AIController | StateEvaluator | 对每个候选 placement 进行评分 | ✅ 是 |
| AIController | RLAgent | 使用 epsilon-greedy 策略选择动作 | ✅ 是 |
| RLAgent | StateEvaluator | 学习后更新评估权重 | ❌ 否 |
| RLAgent | LocalStorage | 保存权重和统计数据 | ✅ 是 |
| RLAgent | LocalStorage | 加载权重 | ✅ 是，但加载后不生效 |
| GameEngine | AIController | 提供棋盘和方块状态 | ✅ 是 |

---

## 六、总结

### ✅ 真正在运行的功能：
1. **StateEvaluator** - 基于固定启发式权重打分（完全正常）
2. **AIController** - 枚举位置、生成移动、执行（完全正常）
3. **RLAgent.selectAction** - epsilon-greedy 动作选择（探索机制正常）
4. **RLAgent.recordGame** - 统计记录 + epsilon 衰减（正常）
5. **RLAgent.save/load** - 数据持久化（正常）

### ❌ 设计了但没有实际运行的功能：
1. **权重自学习闭环** - `updateWeights()` 方法存在但从未被触发
2. **权重同步机制** - RLAgent 权重永远不会同步到 StateEvaluator

### 💡 本质结论：
当前代码实现的是 **"带探索噪声的启发式 AI"**，而不是一个真正的强化学习系统。RLAgent 提供了探索机制，但没有学习闭环。启发式权重是固定的（写死在 StateEvaluator 中），不会因为游戏结果而改变。
