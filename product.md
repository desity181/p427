# 俄罗斯方块 - 产品设计文档

## 1. 项目概述

实现一个基于 React 技术栈的俄罗斯方块游戏，部署到 Vercel 平台。面向移动端使用，界面仿照上世纪90年代掌机外观（Game Boy 经典布局），提供实体化的触摸按键操作体验。

---

## 2. 技术栈

| 分类       | 选型                    | 理由                         |
| ---------- | ----------------------- | ---------------------------- |
| 框架       | React 18 + Vite         | 快速构建，Vercel 天然友好     |
| 状态管理   | useReducer + Context    | 零依赖，游戏状态机天然契合   |
| 样式方案   | Tailwind CSS            | 原子化CSS，快速搭建复古UI    |
| 构建部署   | Vite → Vercel           | 一键部署，CDN 加速           |
| 语言       | TypeScript              | 类型安全，减少运行时错误     |

---

## 3. 界面设计

### 3.1 布局方案：Game Boy 经典竖版布局

```
┌──────────────────────────┐
│      ████████████        │  ← 掌机外壳（圆角边框，灰色塑料质感）
│      █  游戏区  █        │
│      █ 10×20格 █        │
│      █         █        │
│      ████████████        │
│  分数: 0000  等级: 01    │  ← 状态栏
│  ◄ 十字键 ►    A  B     │  ← 触摸按键区
└──────────────────────────┘
```

### 3.2 两个界面

**封面页（Cover Screen）**
- 游戏标题 "TETRIS" 大字体居中
- 副标题 "PRESS A TO START" 闪烁动画
- 底部年份/© 标识
- 视觉：Game Boy 外壳 + 绿色液晶屏背景

**游戏页（Game Screen）**
- 游戏区域：10×20 格矩阵，位于"液晶屏"内
- 预览区：右上角显示下一个方块
- 状态栏：分数 / 等级 / 消除行数
- 触摸按键区：
  - 左侧：十字方向键（上、下、左、右）
  - 右侧：A 键（大圆按钮，红色）、B 键（小圆按钮，红色）

### 3.3 操作映射

| 操作   | 触摸按键  | 键盘快捷键 | 功能                 |
| ------ | --------- | ---------- | -------------------- |
| 左移   | 十字键 ←  | ← / A      | 方块左移一格         |
| 右移   | 十字键 →  | → / D      | 方块右移一格         |
| 旋转   | 十字键 ↑  | ↑ / W      | 方块顺时针旋转90°    |
| 旋转   | B 键      | 空格       | 方块顺时针旋转90°    |
| 软降   | 十字键 ↓  | ↓ / S      | 方块加速下落         |
| 硬降   | A 键      | Enter      | 方块直落到底         |
| 开始   | A 键      | Enter      | 封面页进入游戏       |
| 暂停   | （预留）  | P          | 暂停/恢复游戏        |

---

## 4. 游戏逻辑设计

### 4.1 核心数据结构

```typescript
// 方块类型（I, O, T, S, Z, J, L）
type TetrominoType = 'I' | 'O' | 'T' | 'S' | 'Z' | 'J' | 'L'

// 游戏盘面 10×20，每个格子: 0=空, 1~7=对应颜色方块
type Board = number[][]  // board[row][col]

// 当前活动方块
interface ActivePiece {
  type: TetrominoType
  shape: number[][]      // 旋转矩阵
  position: { x: number; y: number }  // 当前左上角坐标
  rotation: number       // 0-3 当前旋转状态
}

// 游戏状态
interface GameState {
  board: Board
  currentPiece: ActivePiece | null
  nextPiece: TetrominoType
  score: number
  level: number          // 1-20
  lines: number          // 累计消除行数
  status: 'idle' | 'playing' | 'paused' | 'gameover'
  screen: 'cover' | 'game'
}
```

### 4.2 游戏循环

```
┌─ cover 页 ──────────────────────────────────────────┐
│  等待用户按 A 键                                     │
│  → dispatch({ type: 'START_GAME' })                  │
└──────────────────┬──────────────────────────────────┘
                   ↓
┌─ 初始化 ────────────────────────────────────────────┐
│  清空 board[20][10]                                  │
│  生成 currentPiece（随机方块，初始位置顶部居中）     │
│  生成 nextPiece（预先生成下一个）                     │
│  score=0, level=1, lines=0                           │
│  启动定时器（下落间隔 = f(level)）                   │
└──────────────────┬──────────────────────────────────┘
                   ↓
┌─ 主循环（每帧/定时） ──────────────────────────────┐
│  1. 下落计时器触发 → piece.y += 1                    │
│  2. 碰撞检测 → 是否落地？                            │
│     ├─ 是 → 锁定方块到 board → 消除满行 → 生成新方块 │
│     └─ 否 → 继续下落                                 │
│  3. 游戏结束检测 → 新方块能否放置？                  │
│     └─ 否 → status = 'gameover'                      │
│  4. 键盘/触摸事件 → 移动/旋转/硬降                   │
└─────────────────────────────────────────────────────┘
```

### 4.3 碰撞检测

```typescript
// 检测方块在 board 上的 (x,y) 位置是否合法
function isValidPosition(board: Board, piece: ActivePiece, offsetX: number, offsetY: number): boolean {
  for (let row = 0; row < piece.shape.length; row++) {
    for (let col = 0; col < piece.shape[row].length; col++) {
      if (piece.shape[row][col]) {
        const newX = piece.position.x + col + offsetX
        const newY = piece.position.y + row + offsetY
        if (newX < 0 || newX >= COLS || newY >= ROWS) return false
        if (newY >= 0 && board[newY][newX]) return false
      }
    }
  }
  return true
}
```

### 4.4 方块定义（SRS 旋转系统）

```typescript
// 7种标准方块，每种4个旋转状态
const TETROMINOS: Record<TetrominoType, number[][][]> = {
  I: [ [[0,0,0,0],[1,1,1,1],[0,0,0,0],[0,0,0,0]], /* ... 3 more rotations */ ],
  O: [ [[1,1],[1,1]], /* ... all same */ ],
  T: [ [[0,1,0],[1,1,1],[0,0,0]], /* ... 3 more */ ],
  S: [ [[0,1,1],[1,1,0],[0,0,0]], /* ... 3 more */ ],
  Z: [ [[1,1,0],[0,1,1],[0,0,0]], /* ... 3 more */ ],
  J: [ [[1,0,0],[1,1,1],[0,0,0]], /* ... 3 more */ ],
  L: [ [[0,0,1],[1,1,1],[0,0,0]], /* ... 3 more */ ],
}
```

### 4.5 计分规则

| 操作     | 得分                      |
| -------- | ------------------------- |
| 单消     | 100 × level               |
| 双消     | 300 × level               |
| 三消     | 500 × level               |
| 四消     | 800 × level               |
| 软降     | 每格 +1                   |
| 硬降     | 每格 +2                   |

### 4.6 下落速度

| Level | 下落间隔(ms) | Level | 下落间隔(ms) |
| ----- | ------------ | ----- | ------------ |
| 1     | 800          | 6     | 300          |
| 2     | 700          | 7     | 250          |
| 3     | 600          | 8     | 200          |
| 4     | 500          | 9     | 150          |
| 5     | 400          | 10+   | 100          |

---

## 5. 状态管理设计（useReducer + Context）

### 5.1 Action 定义

```typescript
type GameAction =
  | { type: 'START_GAME' }
  | { type: 'MOVE_LEFT' }
  | { type: 'MOVE_RIGHT' }
  | { type: 'SOFT_DROP' }
  | { type: 'HARD_DROP' }
  | { type: 'ROTATE' }
  | { type: 'TICK' }           // 自动下落心跳
  | { type: 'PAUSE' }
  | { type: 'RESTART' }
  | { type: 'BACK_TO_COVER' }
```

### 5.2 Context 结构

```typescript
interface GameContextValue {
  state: GameState
  dispatch: React.Dispatch<GameAction>
}
```

---

## 6. 组件树

```
App
├── GameProvider（Context 包裹）
│   ├── CoverScreen         ← 封面页
│   │   ├── ConsoleShell    ← 掌机外壳（SVG/Div）
│   │   │   └── LCDScreen   ← 液晶屏
│   │   │       ├── Title
│   │   │       └── StartPrompt（闪烁"PRESS A"）
│   │   └── ButtonPad       ← 按键区
│   │       ├── DPad（十字键，装饰+触摸）
│   │       └── ActionButtons（A/B键）
│   │
│   └── GameScreen          ← 游戏页
│       ├── ConsoleShell
│       │   └── LCDScreen
│       │       ├── Board          ← 游戏盘面（10×20格渲染）
│       │       └── GameInfo       ← 分数/等级/下一块
│       └── ButtonPad
│           ├── DPad（可操作十字键）
│           └── ActionButtons（A/B键）
│
├── hooks/
│   ├── useGameLoop.ts      ← 游戏主循环 hook
│   ├── useKeyboard.ts      ← 键盘事件监听
│   └── useTouch.ts         ← 触摸事件监听
│
├── utils/
│   ├── tetrominos.ts       ← 7种方块定义
│   ├── board.ts            ← 盘面操作（锁定、消除、碰撞）
│   └── constants.ts        ← 常量（行列数、速度表）
│
└── types/
    └── game.ts             ← 所有类型定义
```

---

## 7. 项目文件结构

```
xyq_p427/
├── index.html
├── package.json
├── vite.config.ts
├── tsconfig.json
├── tailwind.config.js
├── postcss.config.js
├── vercel.json              # Vercel 部署配置（SPA fallback）
├── product.md               # 本设计文档
├── public/
│   └── favicon.ico
└── src/
    ├── main.tsx
    ├── App.tsx
    ├── index.css             # Tailwind 入口 + 全局样式
    ├── context/
    │   └── GameContext.tsx    # useReducer + Context Provider
    ├── components/
    │   ├── ConsoleShell.tsx   # 掌机外壳组件
    │   ├── LCDScreen.tsx      # 液晶屏组件
    │   ├── DPad.tsx           # 十字键
    │   ├── ActionButtons.tsx  # A/B 按键
    │   ├── Board.tsx          # 游戏盘面渲染
    │   ├── GameInfo.tsx       # 分数/等级/预览
    │   ├── CoverScreen.tsx    # 封面页
    │   └── GameScreen.tsx     # 游戏页
    ├── hooks/
    │   ├── useGameLoop.ts
    │   ├── useKeyboard.ts
    │   └── useTouch.ts
    ├── utils/
    │   ├── tetrominos.ts
    │   ├── board.ts
    │   └── constants.ts
    └── types/
        └── game.ts
```

---

## 8. 视觉风格指南

### 8.1 Game Boy 配色方案

| 元素           | 颜色           | 色值     |
| -------------- | -------------- | -------- |
| 掌机外壳       | 浅灰塑料色     | #C0C0C0  |
| 掌机边框       | 深灰塑料色     | #808080  |
| 液晶屏背景     | "绿幕"色       | #9BBC0F  |
| 液晶屏阴影     | 深绿           | #306230  |
| 液晶屏高亮     | 浅绿           | #8BAC0F  |
| 游戏方块       | 深灰绿         | #0F380F  |
| 格子线         | 半透明绿       | rgba(48,98,48,0.3) |
| A键            | 红色           | #DC3545  |
| B键            | 红色           | #DC3545  |
| 十字键         | 深灰           | #2C2C2C  |

### 8.2 字体

- 标题/分数：像素字体（如 "Press Start 2P" 或 CSS `monospace` + 粗体）
- 封面提示文字：像素字体，使用 CSS animation 实现闪烁

### 8.3 响应式适配

- 最大宽度 420px，水平居中
- 游戏盘面格子大小根据视口高度自适应：`cellSize = min((vh - 按键区高度) / 20, (vw - padding) / 10)`
- 按键区固定比例，使用 `touch-action: manipulation` 防止双击缩放

---

## 9. Vercel 部署配置

```json
// vercel.json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

部署命令：`vercel --prod`（或关联 GitHub 仓库自动部署）

---

## 10. 开发计划

| 阶段 | 内容                                           | 预估 |
| ---- | ---------------------------------------------- | ---- |
| 1    | 项目初始化（Vite + React + TS + Tailwind）      | 小   |
| 2    | 游戏核心逻辑（reducer、方块、碰撞、消除）      | 中   |
| 3    | 掌机 UI 外壳（ConsoleShell、LCDScreen、按键）   | 中   |
| 4    | 封面页 + 游戏页界面组装                         | 小   |
| 5    | 触摸/键盘操作接入                               | 中   |
| 6    | 游戏循环 + 计分 + 等级系统                      | 小   |
| 7    | 游戏结束 + 重新开始逻辑                         | 小   |
| 8    | 响应式适配 + 精细调校                           | 小   |
| 9    | Vercel 部署验证                                 | 小   |

---

## 11. 成功标准

- [ ] 方块按 SRS 规则正确旋转、移动、碰撞
- [ ] 满行自动消除，计分正确
- [ ] Game Boy 风格掌机外壳视觉还原度高
- [ ] 触摸按键响应灵敏，无延迟
- [ ] 封面页到游戏页切换流畅
- [ ] 移动端屏幕适配正常（iPhone SE ~ iPad）
- [ ] Vercel 部署成功，公网可访问
