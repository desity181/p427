# 俄罗斯方块 — 设计文档

> 日期：2026-05-15 | 状态：已验证 | 下一步：writing-plans

---

## 项目概述

基于 React + Vite + TypeScript 的俄罗斯方块游戏，部署到 Vercel。面向移动端，界面仿照 1990 年代 Game Boy 掌机外观（简洁 CSS 实现），触摸按键 + 键盘双输入。

---

## 需求汇总

| # | 需求 | 来源 |
|---|------|------|
| 1 | 传统俄罗斯方块玩法：左右移动、上/B 旋转、下软降、A 硬降 | 原始提示词 |
| 2 | 两个界面：封面（按 A 开始）、游戏界面 | 原始提示词 |
| 3 | 掌机外观，界面绘制手柄（十字键 + A/B 按钮） | 原始提示词 |
| 4 | React 技术栈，推送到 Vercel | 原始提示词 |
| 5 | Game Over 后留在游戏页，显示覆盖层（A 重开 / B 回封面） | 问答 |
| 6 | Game Boy 简洁 CSS 外壳（圆角 div + 配色） | 问答 |
| 7 | localStorage 最高分记录 | 问答 |
| 8 | 触摸 + 键盘双输入 | 问答 |
| 9 | 简化计分：每消一行 +100 分 | 问答 |

---

## 架构方案（方案 B：引擎分离）

**核心原则**：游戏引擎（碰撞、旋转、消行）为纯函数，零 React 依赖；UI 层只负责渲染和派发事件。

### 文件结构

```
src/
├── main.tsx                    # 入口
├── App.tsx                     # screen 选择渲染 CoverScreen | GameScreen
├── index.css                   # Tailwind + Game Boy 配色 CSS 变量
│
├── engine/                     # 游戏引擎（纯 TypeScript，无 React 依赖）
│   ├── constants.ts            # COLS/ROWS/TICK 速度表
│   ├── tetrominos.ts           # 7 种方块形状矩阵 + SRS 旋转
│   ├── board.ts                # createEmptyBoard, isColliding, lockPiece, clearFullRows, spawnPiece, rotatePiece
│   └── scoring.ts              # calcScore, getHighScore, setHighScore
│
├── state/
│   └── GameContext.tsx          # useReducer + Context（GameState + GameAction dispatch）
│
├── hooks/
│   ├── useGameLoop.ts          # 下落定时器，status='playing' 时按速度表 tick
│   ├── useKeyboard.ts          # 键盘监听 → dispatch actions
│   └── useHighScore.ts         # localStorage 最高分读写封装
│
├── components/
│   ├── CoverScreen.tsx         # 封面页
│   ├── GameScreen.tsx          # 游戏页（组装 Board + GameInfo + Buttons + Overlay）
│   ├── Board.tsx               # 10×20 网格渲染
│   ├── GameInfo.tsx            # 当前分数 + 最高分
│   ├── ConsoleShell.tsx        # Game Boy 外壳（圆角边框 + 灰塑料色背景）
│   ├── DPad.tsx                # 十字方向键（4 触摸区域 + 键盘箭头映射）
│   ├── ActionButtons.tsx       # A（红色大圆）/ B（红色小圆）按钮
│   └── GameOverOverlay.tsx     # GAME OVER 半透明覆盖层
│
└── types/
    └── game.ts                 # TetrominoType, ActivePiece, GameState, GameAction
```

### 数据流

```
触摸/键盘事件 → dispatch(GameAction) → reducer 调用 engine 纯函数 → new GameState → React 重渲染
```

### 模块依赖规则

```
                  ┌─────────┐
                  │ engine/ │  ← 零依赖（纯函数）
                  └────┬────┘
                  ┌────┴────┐
                  │ state/  │  ← 依赖 engine/
                  └────┬────┘
          ┌───────────┼───────────┐
     ┌────┴────┐           ┌──────┴──────┐
     │ hooks/  │           │ components/ │  ← 依赖 state/
     └─────────┘           └─────────────┘
```

---

## 游戏引擎

### constants.ts — 核心常量

| 常量 | 值 | 说明 |
|------|-----|------|
| `COLS` | 10 | 盘面列数 |
| `ROWS` | 20 | 盘面行数 |
| `TICK_INTERVALS` | `[800, 700, 600, 500, 400, 300, 250, 200, 150, 100]` | 下落间隔 ms，按累计消除行数分 10 档 |
| `LINES_PER_LEVEL` | 5 | 每消 5 行升一速度档 |

### tetrominos.ts — 方块定义

7 种标准 Tetromino（I/O/T/S/Z/J/L），每种 4 个旋转状态（SRS 规则）。每个旋转状态为最多 4×4 的 0/1 矩阵。

```typescript
type TetrominoType = 'I' | 'O' | 'T' | 'S' | 'Z' | 'J' | 'L'
const SHAPES: Record<TetrominoType, number[][][]>
```

### board.ts — 棋盘操作（全部纯函数）

```typescript
createEmptyBoard(): number[][]                      // 10×20 全 0 矩阵
isColliding(board, piece, offsetX, offsetY): boolean // 方块在偏移位置是否碰撞
lockPiece(board, piece): { board, score }            // 方块锁定到盘面
clearFullRows(board): { board, cleared }             // 消除满行，返回新盘面 + 消除行数
isGameOver(board, piece): boolean                    // 新方块出生即碰撞
spawnPiece(type): ActivePiece                        // 生成方块在顶部居中
rotatePiece(board, piece): ActivePiece | null        // SRS 旋转，含 wall kick。失败返回 null
```

### scoring.ts — 计分 & 持久化

```typescript
calcScore(linesCleared: number): number   // linesCleared × 100
getHighScore(): number                    // JSON.parse(localStorage) || 0
setHighScore(score: number): void         // localStorage.setItem
```

### 游戏循环

```
START_GAME → 初始化 board[20][10], 生成 currentPiece, 启动定时器
         ↓
每个 TICK → currentPiece.y += 1
         ↓
    ┌─ 碰撞检测 ─────────────────────┐
    │  是 → lockPiece → clearRows    │
    │      → 生成新 currentPiece     │
    │      → isGameOver? → GAMEOVER  │
    │  否 → 继续等待下个 TICK         │
    └───────────────────────────────┘
```

---

## 状态管理

### GameState 类型

```typescript
interface ActivePiece {
  type: TetrominoType
  shape: number[][]
  x: number          // 左上角列坐标
  y: number          // 左上角行坐标
  rotation: number   // 0-3
}

interface GameState {
  screen: 'cover' | 'game'
  board: number[][]              // 10×20
  currentPiece: ActivePiece | null
  score: number
  highScore: number
  rowsCleared: number            // 累计消除行数 → 决定速度档
  status: 'playing' | 'gameover'
}
```

### GameAction 类型（8 种）

```typescript
type GameAction =
  | { type: 'START_GAME' }      // 封面按 A → 初始化并切到 game
  | { type: 'TICK' }            // 定时器 → 方块下落
  | { type: 'MOVE_LEFT' }
  | { type: 'MOVE_RIGHT' }
  | { type: 'SOFT_DROP' }       // 下方向 → 加速下落一格
  | { type: 'HARD_DROP' }       // A 键 → 直落到底并锁定
  | { type: 'ROTATE' }          // 上/B 键 → 顺时针旋转
  | { type: 'BACK_TO_COVER' }   // game over 后 B → 回封面
```

### Context

```typescript
const GameContext = createContext<{
  state: GameState
  dispatch: React.Dispatch<GameAction>
} | null>(null)
```

---

## 组件设计

### CoverScreen

- ConsoleShell 包裹外壳
- 液晶屏内：大字 "TETRIS" + "PRESS A TO START"（CSS animation 闪烁）
- 按键区（仅装饰，不响应触摸）
- 键盘 Enter 或 A 键区域 → `dispatch(START_GAME)`

### GameScreen

```
ConsoleShell
├── LCDScreen（绿色液晶屏背景）
│   ├── Board（10×20 格，深绿色已占格）
│   ├── GameInfo（分数 + 最高分）
│   └── GameOverOverlay（status='gameover' 时显示）
└── ButtonPad（触摸操作区，touch-action: manipulation）
    ├── DPad（4 方向，长按连发）
    └── ActionButtons（A=硬降, B=旋转）
```

### 按键连发规则

| 按键 | 行为 |
|------|------|
| 左/右 | 首次按下 150ms 后连发，间隔 50ms |
| 下 | 持续按即连发软降，间隔 50ms |
| 上/B | 单次触发旋转，不连发 |
| A | 单次触发硬降，不连发 |

### GameOverOverlay

- 半透明深色遮罩覆盖 Board
- 居中大字 "GAME OVER"
- 底部提示 "A: RESTART | B: MENU"
- A → 重新开始，B → 回封面

---

## 视觉风格

### Game Boy 配色

| 元素 | 色值 |
|------|------|
| 外壳 | `#C0C0C0` |
| 外壳边框/阴影 | `#808080` / `#666666` |
| 液晶屏背景 | `#9BBC0F` |
| 液晶屏深色 | `#306230` |
| 游戏方块 | `#0F380F` |
| A/B 键 | `#DC3545` |
| 十字键 | `#2C2C2C` |
| 封面/文字 | `#0F380F`（液晶屏色） |

### 响应式

- 最大宽度 `420px`，`margin: 0 auto`
- 格子大小：`cellSize = min((可用高度 - 按键区 120px) / 20, (可用宽度 - padding) / 10)`
- `touch-action: manipulation` 防止双击缩放

---

## 输入

| 操作 | 触摸 | 键盘 |
|------|------|------|
| 左移 | 十字键 ← | ← / A |
| 右移 | 十字键 → | → / D |
| 旋转 | 十字键 ↑ 或 B 键 | ↑ / W / 空格 |
| 软降 | 十字键 ↓ | ↓ / S |
| 硬降 | A 键 | Enter |
| 开始/重开 | A 键 | Enter |
| 回封面 | B 键（game over 时） | Esc |

---

## Vercel 部署

```json
// vercel.json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

Vite 构建为 SPA，Vercel Rewrites 处理客户端路由。

---

## 不在范围内的功能

- 暂停功能
- 下一块预览
- 等级显示
- 音效/音乐
- T-Spin 检测
- Ghost piece
- 多人对战
