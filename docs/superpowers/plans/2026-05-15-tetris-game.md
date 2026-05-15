# 俄罗斯方块 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a React + Vite + TypeScript Tetris game with Game Boy console styling, deployable to Vercel.

**Architecture:** Pure-function game engine (`engine/`) drives state via `useReducer` + `Context`; React components render the board and on-screen D-pad/buttons; touch and keyboard inputs dispatch actions.

**Tech Stack:** React 18, Vite 5, TypeScript 5, Tailwind CSS 3, Vitest (tests)

---

### Task 1: Project Initialization

**Files:**
- Create: `package.json`, `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json`, `vite.config.ts`, `tailwind.config.js`, `postcss.config.js`, `index.html`, `src/main.tsx`, `src/App.tsx`, `src/index.css`, `src/vite-env.d.ts`

- [ ] **Step 1: Create Vite React TypeScript project**

Run:
```bash
npm create vite@latest . -- --template react-ts
```

Expected: Scaffolds project files in current directory.

- [ ] **Step 2: Install additional dependencies**

Run:
```bash
npm install && npm install -D tailwindcss @tailwindcss/vite vitest @testing-library/react @testing-library/jest-dom jsdom
```

Expected: All packages installed.

- [ ] **Step 3: Configure Tailwind CSS**

Write `src/index.css`:
```css
@import "tailwindcss";

:root {
  --shell-bg: #C0C0C0;
  --shell-border: #808080;
  --shell-shadow: #666666;
  --lcd-bg: #9BBC0F;
  --lcd-dark: #306230;
  --lcd-text: #0F380F;
  --btn-a: #DC3545;
  --btn-b: #DC3545;
  --dpad: #2C2C2C;
}

* {
  touch-action: manipulation;
  -webkit-user-select: none;
  user-select: none;
}

html, body, #root {
  height: 100%;
  margin: 0;
  background: #1a1a2e;
  display: flex;
  justify-content: center;
  align-items: center;
}
```

Write `vite.config.ts`:
```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
})
```

- [ ] **Step 4: Verify dev server starts**

Run:
```bash
npm run dev
```

Expected: Vite dev server starts, opens browser showing React default page.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "chore: init Vite + React + TS + Tailwind project"
```

---

### Task 2: Core Types

**Files:**
- Create: `src/types/game.ts`

- [ ] **Step 1: Write types**

```typescript
export type TetrominoType = 'I' | 'O' | 'T' | 'S' | 'Z' | 'J' | 'L'

export interface ActivePiece {
  type: TetrominoType
  shape: number[][]
  x: number
  y: number
  rotation: number
}

export interface GameState {
  screen: 'cover' | 'game'
  board: number[][]
  currentPiece: ActivePiece | null
  score: number
  highScore: number
  rowsCleared: number
  status: 'playing' | 'gameover'
}

export type GameAction =
  | { type: 'START_GAME' }
  | { type: 'TICK' }
  | { type: 'MOVE_LEFT' }
  | { type: 'MOVE_RIGHT' }
  | { type: 'SOFT_DROP' }
  | { type: 'HARD_DROP' }
  | { type: 'ROTATE' }
  | { type: 'BACK_TO_COVER' }
```

- [ ] **Step 2: Verify TypeScript compiles**

Run:
```bash
npx tsc --noEmit
```

Expected: No type errors.

- [ ] **Step 3: Commit**

```bash
git add src/types/game.ts
git commit -m "feat: add core game types"
```

---

### Task 3: Engine — Constants

**Files:**
- Create: `src/engine/constants.ts`

- [ ] **Step 1: Write constants**

```typescript
export const COLS = 10
export const ROWS = 20
export const LINES_PER_LEVEL = 5

export const TICK_INTERVALS: number[] = [
  800, 700, 600, 500, 400, 300, 250, 200, 150, 100,
]

export function getTickInterval(rowsCleared: number): number {
  const idx = Math.min(Math.floor(rowsCleared / LINES_PER_LEVEL), TICK_INTERVALS.length - 1)
  return TICK_INTERVALS[idx]
}
```

- [ ] **Step 2: Verify**

Run:
```bash
npx tsc --noEmit
```

- [ ] **Step 3: Commit**

```bash
git add src/engine/constants.ts
git commit -m "feat: add engine constants"
```

---

### Task 4: Engine — Tetrominos

**Files:**
- Create: `src/engine/tetrominos.ts`
- Create: `src/engine/__tests__/tetrominos.test.ts`

- [ ] **Step 1: Write failing test**

`src/engine/__tests__/tetrominos.test.ts`:
```typescript
import { describe, it, expect } from 'vitest'
import { SHAPES, getShape, randomTetrominoType, TETROMINO_TYPES } from '../tetrominos'

describe('SHAPES', () => {
  it('has 7 tetromino types', () => {
    expect(Object.keys(SHAPES)).toHaveLength(7)
  })

  it('each tetromino has 4 rotation states', () => {
    for (const type of TETROMINO_TYPES) {
      expect(SHAPES[type]).toHaveLength(4)
    }
  })

  it('I piece rotation 0 is correct', () => {
    expect(SHAPES.I[0]).toEqual([
      [0, 0, 0, 0],
      [1, 1, 1, 1],
      [0, 0, 0, 0],
      [0, 0, 0, 0],
    ])
  })

  it('O piece all rotations are same', () => {
    for (let i = 0; i < 4; i++) {
      expect(SHAPES.O[i]).toEqual([
        [1, 1],
        [1, 1],
      ])
    }
  })

  it('T piece rotation 0 is correct', () => {
    expect(SHAPES.T[0]).toEqual([
      [0, 1, 0],
      [1, 1, 1],
      [0, 0, 0],
    ])
  })
})

describe('getShape', () => {
  it('returns the shape for given rotation', () => {
    const shape = getShape('T', 0)
    expect(shape).toEqual(SHAPES.T[0])
  })
})

describe('randomTetrominoType', () => {
  it('returns a valid tetromino type', () => {
    const type = randomTetrominoType()
    expect(TETROMINO_TYPES).toContain(type)
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

Run:
```bash
npx vitest run
```

Expected: FAIL — module not found.

- [ ] **Step 3: Write implementation**

`src/engine/tetrominos.ts`:
```typescript
import { TetrominoType } from '../types/game'

export const TETROMINO_TYPES: TetrominoType[] = ['I', 'O', 'T', 'S', 'Z', 'J', 'L']

export const SHAPES: Record<TetrominoType, number[][][]> = {
  I: [
    [[0,0,0,0],[1,1,1,1],[0,0,0,0],[0,0,0,0]],
    [[0,0,1,0],[0,0,1,0],[0,0,1,0],[0,0,1,0]],
    [[0,0,0,0],[0,0,0,0],[1,1,1,1],[0,0,0,0]],
    [[0,1,0,0],[0,1,0,0],[0,1,0,0],[0,1,0,0]],
  ],
  O: [
    [[1,1],[1,1]],
    [[1,1],[1,1]],
    [[1,1],[1,1]],
    [[1,1],[1,1]],
  ],
  T: [
    [[0,1,0],[1,1,1],[0,0,0]],
    [[0,1,0],[0,1,1],[0,1,0]],
    [[0,0,0],[1,1,1],[0,1,0]],
    [[0,1,0],[1,1,0],[0,1,0]],
  ],
  S: [
    [[0,1,1],[1,1,0],[0,0,0]],
    [[0,1,0],[0,1,1],[0,0,1]],
    [[0,0,0],[0,1,1],[1,1,0]],
    [[1,0,0],[1,1,0],[0,1,0]],
  ],
  Z: [
    [[1,1,0],[0,1,1],[0,0,0]],
    [[0,0,1],[0,1,1],[0,1,0]],
    [[0,0,0],[1,1,0],[0,1,1]],
    [[0,1,0],[1,1,0],[1,0,0]],
  ],
  J: [
    [[1,0,0],[1,1,1],[0,0,0]],
    [[0,1,1],[0,1,0],[0,1,0]],
    [[0,0,0],[1,1,1],[0,0,1]],
    [[0,1,0],[0,1,0],[1,1,0]],
  ],
  L: [
    [[0,0,1],[1,1,1],[0,0,0]],
    [[0,1,0],[0,1,0],[0,1,1]],
    [[0,0,0],[1,1,1],[1,0,0]],
    [[1,1,0],[0,1,0],[0,1,0]],
  ],
}

export function getShape(type: TetrominoType, rotation: number): number[][] {
  return SHAPES[type][rotation % 4]
}

export function randomTetrominoType(): TetrominoType {
  return TETROMINO_TYPES[Math.floor(Math.random() * TETROMINO_TYPES.length)]
}
```

- [ ] **Step 4: Run test to verify it passes**

Run:
```bash
npx vitest run
```

Expected: All tetromino tests PASS.

- [ ] **Step 5: Commit**

```bash
git add src/engine/
git commit -m "feat: add tetromino shapes and rotations"
```

---

### Task 5: Engine — Board Operations (TDD)

**Files:**
- Create: `src/engine/board.ts`
- Create: `src/engine/__tests__/board.test.ts`

- [ ] **Step 1: Write failing tests**

`src/engine/__tests__/board.test.ts`:
```typescript
import { describe, it, expect } from 'vitest'
import {
  createEmptyBoard,
  isColliding,
  lockPiece,
  clearFullRows,
  isGameOver,
  spawnPiece,
  rotatePiece,
} from '../board'
import { COLS, ROWS } from '../constants'
import { ActivePiece } from '../../types/game'

function makePiece(type: string, shape: number[][], x: number, y: number, rotation = 0): ActivePiece {
  return { type: type as any, shape, x, y, rotation }
}

describe('createEmptyBoard', () => {
  it('creates board with correct dimensions', () => {
    const board = createEmptyBoard()
    expect(board.length).toBe(ROWS)
    expect(board[0].length).toBe(COLS)
  })

  it('all cells are zero', () => {
    const board = createEmptyBoard()
    for (let r = 0; r < ROWS; r++) {
      for (let c = 0; c < COLS; c++) {
        expect(board[r][c]).toBe(0)
      }
    }
  })
})

describe('isColliding', () => {
  it('returns false for empty board with piece in bounds', () => {
    const board = createEmptyBoard()
    const piece = makePiece('T', [[0,1,0],[1,1,1],[0,0,0]], 3, 0)
    expect(isColliding(board, piece, 0, 0)).toBe(false)
  })

  it('returns true when piece goes out of left bound', () => {
    const board = createEmptyBoard()
    const piece = makePiece('T', [[0,1,0],[1,1,1],[0,0,0]], 0, 0)
    expect(isColliding(board, piece, -1, 0)).toBe(true)
  })

  it('returns true when piece goes out of right bound', () => {
    const board = createEmptyBoard()
    const piece = makePiece('T', [[0,1,0],[1,1,1],[0,0,0]], 7, 0)
    expect(isColliding(board, piece, 1, 0)).toBe(true)
  })

  it('returns true when piece hits bottom', () => {
    const board = createEmptyBoard()
    const piece = makePiece('T', [[0,1,0],[1,1,1],[0,0,0]], 3, ROWS - 2)
    expect(isColliding(board, piece, 0, 1)).toBe(true)
  })

  it('returns true when piece hits locked blocks', () => {
    const board = createEmptyBoard()
    board[5][4] = 1
    const piece = makePiece('T', [[0,1,0],[1,1,1],[0,0,0]], 3, 3)
    expect(isColliding(board, piece, 0, 0)).toBe(true)
  })
})

describe('lockPiece', () => {
  it('writes piece cells to board', () => {
    const board = createEmptyBoard()
    const piece = makePiece('O', [[1,1],[1,1]], 0, 0)
    const result = lockPiece(board, piece)
    expect(result.board[0][0]).toBe(1)
    expect(result.board[0][1]).toBe(1)
    expect(result.board[1][0]).toBe(1)
    expect(result.board[1][1]).toBe(1)
    expect(result.board[2][0]).toBe(0)
  })
})

describe('clearFullRows', () => {
  it('clears a full row', () => {
    const board = createEmptyBoard()
    for (let c = 0; c < COLS; c++) board[ROWS - 1][c] = 1
    board[ROWS - 1][0] = 0 // make one row NOT full
    for (let c = 1; c < COLS; c++) board[ROWS - 1][c] = 3
    // ROWS-2 is full
    for (let c = 0; c < COLS; c++) board[ROWS - 2][c] = 2
    const result = clearFullRows(board)
    expect(result.cleared).toBe(1)
    // old full row is now empty
    expect(result.board[ROWS - 1][0]).toBe(0)
  })

  it('returns 0 cleared when no full rows', () => {
    const board = createEmptyBoard()
    board[ROWS - 1][0] = 1
    const result = clearFullRows(board)
    expect(result.cleared).toBe(0)
  })
})

describe('isGameOver', () => {
  it('returns false when new piece fits in spawn area', () => {
    const board = createEmptyBoard()
    const piece = makePiece('T', [[0,1,0],[1,1,1],[0,0,0]], 3, 0)
    expect(isGameOver(board, piece)).toBe(false)
  })

  it('returns true when new piece collides at spawn', () => {
    const board = createEmptyBoard()
    for (let c = 3; c <= 5; c++) board[0][c] = 1
    const piece = makePiece('T', [[0,1,0],[1,1,1],[0,0,0]], 3, 0)
    expect(isGameOver(board, piece)).toBe(true)
  })
})

describe('spawnPiece', () => {
  it('creates piece at top center', () => {
    const piece = spawnPiece('T')
    expect(piece.type).toBe('T')
    expect(piece.x).toBe(Math.floor((COLS - piece.shape[0].length) / 2))
    expect(piece.y).toBe(0)
    expect(piece.rotation).toBe(0)
  })
})

describe('rotatePiece', () => {
  it('returns piece with incremented rotation on valid rotation', () => {
    const board = createEmptyBoard()
    const piece = makePiece('T', [[0,1,0],[1,1,1],[0,0,0]], 3, 0, 0)
    const result = rotatePiece(board, piece)
    expect(result).not.toBeNull()
    expect(result!.rotation).toBe(1)
  })

  it('returns null when rotation would collide', () => {
    const board = createEmptyBoard()
    // fill surrounding area so wall kicks fail
    for (let r = 0; r < 2; r++) {
      for (let c = 0; c < 4; c++) {
        if (r === 0 && c === 1) continue
        board[r][c + 3] = 1
      }
    }
    const piece = makePiece('T', [[0,1,0],[1,1,1],[0,0,0]], 3, 0, 0)
    const result = rotatePiece(board, piece)
    expect(result).toBeNull()
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

Run:
```bash
npx vitest run
```

Expected: FAIL — module not found.

- [ ] **Step 3: Write implementation**

`src/engine/board.ts`:
```typescript
import { COLS, ROWS } from './constants'
import { ActivePiece, TetrominoType } from '../types/game'
import { getShape } from './tetrominos'

export function createEmptyBoard(): number[][] {
  return Array.from({ length: ROWS }, () => Array(COLS).fill(0))
}

export function isColliding(
  board: number[][],
  piece: ActivePiece,
  offsetX: number,
  offsetY: number,
): boolean {
  const { shape, x, y } = piece
  for (let row = 0; row < shape.length; row++) {
    for (let col = 0; col < shape[row].length; col++) {
      if (!shape[row][col]) continue
      const newX = x + col + offsetX
      const newY = y + row + offsetY
      if (newX < 0 || newX >= COLS || newY >= ROWS) return true
      if (newY >= 0 && board[newY][newX] !== 0) return true
    }
  }
  return false
}

export function lockPiece(
  board: number[][],
  piece: ActivePiece,
): { board: number[][] } {
  const newBoard = board.map(row => [...row])
  const { shape, x, y, type } = piece
  const colorMap: Record<string, number> = { I:1, O:2, T:3, S:4, Z:5, J:6, L:7 }
  const color = colorMap[type]
  for (let row = 0; row < shape.length; row++) {
    for (let col = 0; col < shape[row].length; col++) {
      if (!shape[row][col]) continue
      const boardRow = y + row
      const boardCol = x + col
      if (boardRow >= 0 && boardRow < ROWS && boardCol >= 0 && boardCol < COLS) {
        newBoard[boardRow][boardCol] = color
      }
    }
  }
  return { board: newBoard }
}

export function clearFullRows(
  board: number[][],
): { board: number[][]; cleared: number } {
  const newBoard = board.filter(row => row.some(cell => cell === 0))
  const cleared = ROWS - newBoard.length
  while (newBoard.length < ROWS) {
    newBoard.unshift(Array(COLS).fill(0))
  }
  return { board: newBoard, cleared }
}

export function isGameOver(board: number[][], piece: ActivePiece): boolean {
  return isColliding(board, piece, 0, 0)
}

export function spawnPiece(type: TetrominoType): ActivePiece {
  const shape = getShape(type, 0)
  const x = Math.floor((COLS - shape[0].length) / 2)
  return { type, shape, x, y: 0, rotation: 0 }
}

export function rotatePiece(
  board: number[][],
  piece: ActivePiece,
): ActivePiece | null {
  const newRotation = (piece.rotation + 1) % 4
  const newShape = getShape(piece.type, newRotation)
  // Wall kick offsets: try [0,0], [-1,0], [1,0], [0,-1], [-2,0], [2,0]
  const kicks = [[0,0],[-1,0],[1,0],[0,-1],[-2,0],[2,0]]
  for (const [dx, dy] of kicks) {
    const testPiece: ActivePiece = { ...piece, shape: newShape, rotation: newRotation }
    if (!isColliding(board, testPiece, dx, dy)) {
      return { ...testPiece, x: piece.x + dx, y: piece.y + dy }
    }
  }
  return null
}
```

- [ ] **Step 4: Run test to verify it passes**

Run:
```bash
npx vitest run
```

Expected: All board tests PASS.

- [ ] **Step 5: Commit**

```bash
git add src/engine/
git commit -m "feat: add board operations engine"
```

---

### Task 6: Engine — Scoring (TDD)

**Files:**
- Create: `src/engine/scoring.ts`
- Create: `src/engine/__tests__/scoring.test.ts`

- [ ] **Step 1: Write failing tests**

`src/engine/__tests__/scoring.test.ts`:
```typescript
import { describe, it, expect, beforeEach, vi } from 'vitest'
import { calcScore, getHighScore, setHighScore } from '../scoring'

describe('calcScore', () => {
  it('returns 0 for 0 lines', () => {
    expect(calcScore(0)).toBe(0)
  })

  it('returns 100 for 1 line', () => {
    expect(calcScore(1)).toBe(100)
  })

  it('returns 400 for 4 lines', () => {
    expect(calcScore(4)).toBe(400)
  })
})

describe('getHighScore / setHighScore', () => {
  beforeEach(() => {
    localStorage.clear()
  })

  it('returns 0 when no score saved', () => {
    expect(getHighScore()).toBe(0)
  })

  it('returns saved score', () => {
    setHighScore(500)
    expect(getHighScore()).toBe(500)
  })

  it('overwrites previous score', () => {
    setHighScore(300)
    setHighScore(700)
    expect(getHighScore()).toBe(700)
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

Run:
```bash
npx vitest run
```

Expected: FAIL.

- [ ] **Step 3: Write implementation**

`src/engine/scoring.ts`:
```typescript
const HIGH_SCORE_KEY = 'tetris_high_score'

export function calcScore(linesCleared: number): number {
  return linesCleared * 100
}

export function getHighScore(): number {
  try {
    const val = localStorage.getItem(HIGH_SCORE_KEY)
    return val ? JSON.parse(val) : 0
  } catch {
    return 0
  }
}

export function setHighScore(score: number): void {
  try {
    localStorage.setItem(HIGH_SCORE_KEY, JSON.stringify(score))
  } catch {
    // localStorage unavailable
  }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run:
```bash
npx vitest run
```

Expected: All scoring tests PASS.

- [ ] **Step 5: Commit**

```bash
git add src/engine/
git commit -m "feat: add scoring engine with localStorage persistence"
```

---

### Task 7: State — GameContext (useReducer)

**Files:**
- Create: `src/state/GameContext.tsx`

- [ ] **Step 1: Write GameContext**

`src/state/GameContext.tsx`:
```typescript
import { createContext, useContext, useReducer, ReactNode } from 'react'
import { GameState, GameAction, ActivePiece } from '../types/game'
import { createEmptyBoard, isColliding, lockPiece, clearFullRows, isGameOver, spawnPiece, rotatePiece } from '../engine/board'
import { calcScore, getHighScore, setHighScore } from '../engine/scoring'
import { randomTetrominoType } from '../engine/tetrominos'

function initialGameState(): GameState {
  return {
    screen: 'cover',
    board: createEmptyBoard(),
    currentPiece: null,
    score: 0,
    highScore: getHighScore(),
    rowsCleared: 0,
    status: 'playing',
  }
}

function gameReducer(state: GameState, action: GameAction): GameState {
  switch (action.type) {
    case 'START_GAME': {
      const board = createEmptyBoard()
      const type = randomTetrominoType()
      const piece = spawnPiece(type)
      return {
        screen: 'game',
        board,
        currentPiece: piece,
        score: 0,
        highScore: getHighScore(),
        rowsCleared: 0,
        status: 'playing',
      }
    }

    case 'TICK': {
      if (state.status !== 'playing' || !state.currentPiece) return state
      const { board, currentPiece, score, rowsCleared } = state
      if (!isColliding(board, currentPiece, 0, 1)) {
        return { ...state, currentPiece: { ...currentPiece, y: currentPiece.y + 1 } }
      }
      // Piece landed
      const { board: lockedBoard } = lockPiece(board, currentPiece)
      const { board: clearedBoard, cleared } = clearFullRows(lockedBoard)
      const newRowsCleared = rowsCleared + cleared
      const newScore = score + calcScore(cleared)
      const newHighScore = Math.max(newScore, state.highScore)
      setHighScore(newHighScore)
      const nextType = randomTetrominoType()
      const nextPiece = spawnPiece(nextType)
      if (isGameOver(clearedBoard, nextPiece)) {
        return {
          ...state,
          board: clearedBoard,
          currentPiece: null,
          score: newScore,
          highScore: newHighScore,
          rowsCleared: newRowsCleared,
          status: 'gameover',
        }
      }
      return {
        ...state,
        board: clearedBoard,
        currentPiece: nextPiece,
        score: newScore,
        highScore: newHighScore,
        rowsCleared: newRowsCleared,
      }
    }

    case 'MOVE_LEFT': {
      if (state.status !== 'playing' || !state.currentPiece) return state
      if (!isColliding(state.board, state.currentPiece, -1, 0)) {
        return { ...state, currentPiece: { ...state.currentPiece, x: state.currentPiece.x - 1 } }
      }
      return state
    }

    case 'MOVE_RIGHT': {
      if (state.status !== 'playing' || !state.currentPiece) return state
      if (!isColliding(state.board, state.currentPiece, 1, 0)) {
        return { ...state, currentPiece: { ...state.currentPiece, x: state.currentPiece.x + 1 } }
      }
      return state
    }

    case 'SOFT_DROP': {
      if (state.status !== 'playing' || !state.currentPiece) return state
      if (!isColliding(state.board, state.currentPiece, 0, 1)) {
        return { ...state, currentPiece: { ...state.currentPiece, y: state.currentPiece.y + 1 } }
      }
      return state
    }

    case 'HARD_DROP': {
      if (state.status !== 'playing' || !state.currentPiece) return state
      let dropY = 0
      while (!isColliding(state.board, state.currentPiece, 0, dropY + 1)) {
        dropY++
      }
      const droppedPiece = { ...state.currentPiece, y: state.currentPiece.y + dropY }
      // Lock and continue as in TICK
      const { board: lockedBoard } = lockPiece(state.board, droppedPiece)
      const { board: clearedBoard, cleared } = clearFullRows(lockedBoard)
      const newRowsCleared = state.rowsCleared + cleared
      const newScore = state.score + calcScore(cleared)
      const newHighScore = Math.max(newScore, state.highScore)
      setHighScore(newHighScore)
      const nextType = randomTetrominoType()
      const nextPiece = spawnPiece(nextType)
      if (isGameOver(clearedBoard, nextPiece)) {
        return {
          ...state,
          board: clearedBoard,
          currentPiece: null,
          score: newScore,
          highScore: newHighScore,
          rowsCleared: newRowsCleared,
          status: 'gameover',
        }
      }
      return {
        ...state,
        board: clearedBoard,
        currentPiece: nextPiece,
        score: newScore,
        highScore: newHighScore,
        rowsCleared: newRowsCleared,
      }
    }

    case 'ROTATE': {
      if (state.status !== 'playing' || !state.currentPiece) return state
      const rotated = rotatePiece(state.board, state.currentPiece)
      if (rotated) {
        return { ...state, currentPiece: rotated }
      }
      return state
    }

    case 'BACK_TO_COVER': {
      return {
        ...initialGameState(),
        highScore: getHighScore(),
      }
    }

    default:
      return state
  }
}

interface GameContextValue {
  state: GameState
  dispatch: React.Dispatch<GameAction>
}

const GameContext = createContext<GameContextValue | null>(null)

export function GameProvider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(gameReducer, undefined, initialGameState)
  return (
    <GameContext.Provider value={{ state, dispatch }}>
      {children}
    </GameContext.Provider>
  )
}

export function useGameContext(): GameContextValue {
  const ctx = useContext(GameContext)
  if (!ctx) throw new Error('useGameContext must be used within GameProvider')
  return ctx
}
```

- [ ] **Step 2: Verify TypeScript compiles**

Run:
```bash
npx tsc --noEmit
```

Expected: No type errors.

- [ ] **Step 3: Commit**

```bash
git add src/state/GameContext.tsx
git commit -m "feat: add game state management with useReducer + Context"
```

---

### Task 8: Hook — useHighScore

**Files:**
- Create: `src/hooks/useHighScore.ts`

- [ ] **Step 1: Write useHighScore hook**

`src/hooks/useHighScore.ts`:
```typescript
import { useGameContext } from '../state/GameContext'

export function useHighScore() {
  const { state } = useGameContext()
  return {
    score: state.score,
    highScore: state.highScore,
  }
}
```

- [ ] **Step 2: Verify**

Run:
```bash
npx tsc --noEmit
```

- [ ] **Step 3: Commit**

```bash
git add src/hooks/useHighScore.ts
git commit -m "feat: add useHighScore hook"
```

---

### Task 9: Hook — useGameLoop

**Files:**
- Create: `src/hooks/useGameLoop.ts`

- [ ] **Step 1: Write useGameLoop hook**

`src/hooks/useGameLoop.ts`:
```typescript
import { useEffect, useRef } from 'react'
import { useGameContext } from '../state/GameContext'
import { getTickInterval } from '../engine/constants'

export function useGameLoop() {
  const { state, dispatch } = useGameContext()
  const timerRef = useRef<ReturnType<typeof setInterval> | null>(null)

  useEffect(() => {
    if (timerRef.current) {
      clearInterval(timerRef.current)
      timerRef.current = null
    }

    if (state.screen === 'game' && state.status === 'playing') {
      const interval = getTickInterval(state.rowsCleared)
      timerRef.current = setInterval(() => {
        dispatch({ type: 'TICK' })
      }, interval)
    }

    return () => {
      if (timerRef.current) {
        clearInterval(timerRef.current)
      }
    }
  }, [state.screen, state.status, state.rowsCleared, dispatch])
}
```

- [ ] **Step 2: Verify**

Run:
```bash
npx tsc --noEmit
```

- [ ] **Step 3: Commit**

```bash
git add src/hooks/useGameLoop.ts
git commit -m "feat: add game loop hook"
```

---

### Task 10: Hook — useKeyboard

**Files:**
- Create: `src/hooks/useKeyboard.ts`

- [ ] **Step 1: Write useKeyboard hook**

`src/hooks/useKeyboard.ts`:
```typescript
import { useEffect } from 'react'
import { useGameContext } from '../state/GameContext'
import { GameAction } from '../types/game'

const KEY_MAP: Record<string, GameAction['type']> = {
  ArrowLeft: 'MOVE_LEFT',
  a: 'MOVE_LEFT',
  A: 'MOVE_LEFT',
  ArrowRight: 'MOVE_RIGHT',
  d: 'MOVE_RIGHT',
  D: 'MOVE_RIGHT',
  ArrowUp: 'ROTATE',
  w: 'ROTATE',
  W: 'ROTATE',
  ' ': 'ROTATE',
  ArrowDown: 'SOFT_DROP',
  s: 'SOFT_DROP',
  S: 'SOFT_DROP',
  Enter: 'HARD_DROP',
  Escape: 'BACK_TO_COVER',
}

const REPEAT_KEYS = new Set(['MOVE_LEFT', 'MOVE_RIGHT', 'SOFT_DROP'])
const REPEAT_START_MS = 150
const REPEAT_INTERVAL_MS = 50

export function useKeyboard() {
  const { state, dispatch } = useGameContext()

  useEffect(() => {
    const repeatTimers: Record<string, ReturnType<typeof setInterval>> = {}
    const startTimers: Record<string, ReturnType<typeof setTimeout>> = {}

    const getActionType = (e: KeyboardEvent): GameAction['type'] | null => {
      if (state.screen === 'cover') {
        if (e.key === 'Enter') return 'START_GAME'
        return null
      }
      if (state.status === 'gameover') {
        if (e.key === 'Enter') return 'START_GAME'
        if (e.key === 'Escape') return 'BACK_TO_COVER'
        return null
      }
      return KEY_MAP[e.key] ?? null
    }

    const handleKeyDown = (e: KeyboardEvent) => {
      const actionType = getActionType(e)
      if (!actionType) return
      e.preventDefault()

      if (actionType === 'START_GAME') {
        dispatch({ type: 'START_GAME' })
        return
      }
      if (actionType === 'BACK_TO_COVER') {
        dispatch({ type: 'BACK_TO_COVER' })
        return
      }

      dispatch({ type: actionType } as GameAction)

      if (REPEAT_KEYS.has(actionType) && !repeatTimers[actionType]) {
        startTimers[actionType] = setTimeout(() => {
          repeatTimers[actionType] = setInterval(() => {
            dispatch({ type: actionType } as GameAction)
          }, REPEAT_INTERVAL_MS)
        }, REPEAT_START_MS)
      }
    }

    const handleKeyUp = (e: KeyboardEvent) => {
      const actionType = getActionType(e)
      if (!actionType) return
      if (startTimers[actionType]) {
        clearTimeout(startTimers[actionType])
        delete startTimers[actionType]
      }
      if (repeatTimers[actionType]) {
        clearInterval(repeatTimers[actionType])
        delete repeatTimers[actionType]
      }
    }

    window.addEventListener('keydown', handleKeyDown)
    window.addEventListener('keyup', handleKeyUp)

    return () => {
      window.removeEventListener('keydown', handleKeyDown)
      window.removeEventListener('keyup', handleKeyUp)
      Object.values(startTimers).forEach(clearTimeout)
      Object.values(repeatTimers).forEach(clearInterval)
    }
  }, [state.screen, state.status, dispatch])
}
```

- [ ] **Step 2: Verify**

Run:
```bash
npx tsc --noEmit
```

- [ ] **Step 3: Commit**

```bash
git add src/hooks/useKeyboard.ts
git commit -m "feat: add keyboard input hook with repeat"
```

---

### Task 11: Component — ConsoleShell

**Files:**
- Create: `src/components/ConsoleShell.tsx`

- [ ] **Step 1: Write ConsoleShell**

`src/components/ConsoleShell.tsx`:
```typescript
import { ReactNode } from 'react'

interface Props {
  children: ReactNode
}

export function ConsoleShell({ children }: Props) {
  return (
    <div
      style={{
        width: '100%',
        maxWidth: 420,
        background: 'var(--shell-bg)',
        borderRadius: 24,
        border: '4px solid var(--shell-border)',
        boxShadow: '0 8px 32px rgba(0,0,0,0.5), inset 0 2px 4px rgba(255,255,255,0.3)',
        padding: 16,
        display: 'flex',
        flexDirection: 'column',
        alignItems: 'center',
        gap: 12,
      }}
    >
      {children}
    </div>
  )
}
```

- [ ] **Step 2: Verify**

Run:
```bash
npx tsc --noEmit
```

- [ ] **Step 3: Commit**

```bash
git add src/components/ConsoleShell.tsx
git commit -m "feat: add ConsoleShell component"
```

---

### Task 12: Component — Board

**Files:**
- Create: `src/components/Board.tsx`

- [ ] **Step 1: Write Board**

`src/components/Board.tsx`:
```typescript
import { useMemo } from 'react'
import { useGameContext } from '../state/GameContext'
import { COLS, ROWS } from '../engine/constants'

const PIECE_COLORS: Record<number, string> = {
  0: 'transparent',
  1: '#0F380F', // I
  2: '#0F380F', // O
  3: '#0F380F', // T
  4: '#0F380F', // S
  5: '#0F380F', // Z
  6: '#0F380F', // J
  7: '#0F380F', // L
}

export function Board() {
  const { state } = useGameContext()

  const displayBoard = useMemo(() => {
    const board = state.board.map(row => [...row])
    if (state.currentPiece) {
      const { shape, x, y, type } = state.currentPiece
      const colorMap: Record<string, number> = { I:1, O:2, T:3, S:4, Z:5, J:6, L:7 }
      const color = colorMap[type]
      for (let row = 0; row < shape.length; row++) {
        for (let col = 0; col < shape[row].length; col++) {
          if (!shape[row][col]) continue
          const boardRow = y + row
          const boardCol = x + col
          if (boardRow >= 0 && boardRow < ROWS && boardCol >= 0 && boardCol < COLS) {
            board[boardRow][boardCol] = color
          }
        }
      }
    }
    return board
  }, [state.board, state.currentPiece])

  return (
    <div
      style={{
        display: 'grid',
        gridTemplateColumns: `repeat(${COLS}, 1fr)`,
        gridTemplateRows: `repeat(${ROWS}, 1fr)`,
        width: '100%',
        aspectRatio: `${COLS} / ${ROWS}`,
        background: 'var(--lcd-bg)',
        border: '3px solid var(--lcd-dark)',
        borderRadius: 4,
        gap: 1,
        padding: 2,
      }}
    >
      {displayBoard.map((row, r) =>
        row.map((cell, c) => (
          <div
            key={`${r}-${c}`}
            style={{
              background: cell === 0 ? 'var(--lcd-bg)' : 'var(--lcd-text)',
              border: cell !== 0 ? '1px solid var(--lcd-dark)' : '1px solid rgba(48,98,48,0.15)',
              borderRadius: 1,
            }}
          />
        ))
      )}
    </div>
  )
}
```

- [ ] **Step 2: Verify**

Run:
```bash
npx tsc --noEmit
```

- [ ] **Step 3: Commit**

```bash
git add src/components/Board.tsx
git commit -m "feat: add Board component"
```

---

### Task 13: Component — GameInfo

**Files:**
- Create: `src/components/GameInfo.tsx`

- [ ] **Step 1: Write GameInfo**

`src/components/GameInfo.tsx`:
```typescript
import { useHighScore } from '../hooks/useHighScore'

export function GameInfo() {
  const { score, highScore } = useHighScore()

  return (
    <div style={{
      display: 'flex',
      justifyContent: 'space-between',
      width: '100%',
      padding: '0 4px',
      fontFamily: 'monospace',
      fontSize: 14,
      fontWeight: 'bold',
      color: 'var(--lcd-text)',
    }}>
      <span>SCORE: {String(score).padStart(6, '0')}</span>
      <span>BEST: {String(highScore).padStart(6, '0')}</span>
    </div>
  )
}
```

- [ ] **Step 2: Verify**

Run:
```bash
npx tsc --noEmit
```

- [ ] **Step 3: Commit**

```bash
git add src/components/GameInfo.tsx
git commit -m "feat: add GameInfo component"
```

---

### Task 14: Component — DPad

**Files:**
- Create: `src/components/DPad.tsx`

- [ ] **Step 1: Write DPad**

`src/components/DPad.tsx`:
```typescript
import { useCallback, useRef } from 'react'
import { useGameContext } from '../state/GameContext'

export function DPad({ disabled = false }: { disabled?: boolean }) {
  const { dispatch } = useGameContext()
  const repeatRef = useRef<ReturnType<typeof setInterval> | null>(null)
  const startRef = useRef<ReturnType<typeof setTimeout> | null>(null)

  const startRepeat = useCallback((action: 'MOVE_LEFT' | 'MOVE_RIGHT' | 'SOFT_DROP') => {
    if (disabled) return
    dispatch({ type: action })
    if (startRef.current) return
    startRef.current = setTimeout(() => {
      repeatRef.current = setInterval(() => {
        dispatch({ type: action })
      }, 50)
    }, 150)
  }, [dispatch, disabled])

  const stopRepeat = useCallback(() => {
    if (startRef.current) { clearTimeout(startRef.current); startRef.current = null }
    if (repeatRef.current) { clearInterval(repeatRef.current); repeatRef.current = null }
  }, [])

  const btnStyle: React.CSSProperties = {
    width: 36,
    height: 36,
    background: 'var(--dpad)',
    border: 'none',
    borderRadius: 4,
    cursor: disabled ? 'default' : 'pointer',
    opacity: disabled ? 0.4 : 1,
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center',
    color: '#888',
    fontSize: 18,
    fontWeight: 'bold',
    touchAction: 'manipulation',
  }

  return (
    <div style={{ display: 'grid', gridTemplateColumns: '36px 36px 36px', gridTemplateRows: '36px 36px 36px', gap: 2 }}>
      <div />
      <button style={btnStyle} onTouchStart={() => startRepeat('ROTATE' as any)} onMouseDown={() => disabled ? null : dispatch({ type: 'ROTATE' })}>▲</button>
      <div />
      <button style={btnStyle} onTouchStart={() => startRepeat('MOVE_LEFT')} onMouseDown={() => startRepeat('MOVE_LEFT')} onMouseUp={stopRepeat} onMouseLeave={stopRepeat} onTouchEnd={stopRepeat}>◀</button>
      <div style={{ ...btnStyle, background: 'transparent', border: 'none', cursor: 'default', opacity: 1 }} />
      <button style={btnStyle} onTouchStart={() => startRepeat('MOVE_RIGHT')} onMouseDown={() => startRepeat('MOVE_RIGHT')} onMouseUp={stopRepeat} onMouseLeave={stopRepeat} onTouchEnd={stopRepeat}>▶</button>
      <div />
      <button style={btnStyle} onTouchStart={() => startRepeat('SOFT_DROP')} onMouseDown={() => startRepeat('SOFT_DROP')} onMouseUp={stopRepeat} onMouseLeave={stopRepeat} onTouchEnd={stopRepeat}>▼</button>
      <div />
    </div>
  )
}
```

- [ ] **Step 2: Verify**

Run:
```bash
npx tsc --noEmit
```

- [ ] **Step 3: Commit**

```bash
git add src/components/DPad.tsx
git commit -m "feat: add DPad component with repeat"
```

---

### Task 15: Component — ActionButtons

**Files:**
- Create: `src/components/ActionButtons.tsx`

- [ ] **Step 1: Write ActionButtons**

`src/components/ActionButtons.tsx`:
```typescript
import { useGameContext } from '../state/GameContext'

interface Props {
  disabled?: boolean
  aAction: 'HARD_DROP' | 'START_GAME'
  bAction: 'ROTATE' | 'BACK_TO_COVER'
}

export function ActionButtons({ disabled = false, aAction, bAction }: Props) {
  const { dispatch } = useGameContext()

  const btnStyle = (size: number): React.CSSProperties => ({
    width: size,
    height: size,
    borderRadius: '50%',
    background: 'var(--btn-a)',
    border: '3px solid #a71d2a',
    color: '#fff',
    fontSize: size > 50 ? 16 : 12,
    fontWeight: 'bold',
    cursor: disabled ? 'default' : 'pointer',
    opacity: disabled ? 0.4 : 1,
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center',
    touchAction: 'manipulation',
    boxShadow: '0 4px 0 #8b0000',
  })

  return (
    <div style={{ display: 'flex', gap: 16, alignItems: 'flex-end' }}>
      <button
        style={btnStyle(36)}
        onClick={() => disabled ? null : dispatch({ type: bAction })}
      >
        B
      </button>
      <button
        style={btnStyle(50)}
        onClick={() => disabled ? null : dispatch({ type: aAction })}
      >
        A
      </button>
    </div>
  )
}
```

- [ ] **Step 2: Verify**

Run:
```bash
npx tsc --noEmit
```

- [ ] **Step 3: Commit**

```bash
git add src/components/ActionButtons.tsx
git commit -m "feat: add ActionButtons component"
```

---

### Task 16: Component — GameOverOverlay

**Files:**
- Create: `src/components/GameOverOverlay.tsx`

- [ ] **Step 1: Write GameOverOverlay**

`src/components/GameOverOverlay.tsx`:
```typescript
export function GameOverOverlay() {
  return (
    <div style={{
      position: 'absolute',
      inset: 0,
      background: 'rgba(0,0,0,0.7)',
      display: 'flex',
      flexDirection: 'column',
      alignItems: 'center',
      justifyContent: 'center',
      borderRadius: 4,
      zIndex: 10,
    }}>
      <p style={{
        fontFamily: 'monospace',
        fontSize: 24,
        fontWeight: 'bold',
        color: '#fff',
        margin: 0,
        marginBottom: 16,
        textShadow: '0 2px 4px rgba(0,0,0,0.5)',
      }}>
        GAME OVER
      </p>
      <p style={{
        fontFamily: 'monospace',
        fontSize: 12,
        color: '#ccc',
        margin: 0,
      }}>
        A: RESTART &nbsp;|&nbsp; B: MENU
      </p>
    </div>
  )
}
```

- [ ] **Step 2: Verify**

Run:
```bash
npx tsc --noEmit
```

- [ ] **Step 3: Commit**

```bash
git add src/components/GameOverOverlay.tsx
git commit -m "feat: add GameOverOverlay component"
```

---

### Task 17: Component — CoverScreen

**Files:**
- Create: `src/components/CoverScreen.tsx`

- [ ] **Step 1: Write CoverScreen**

`src/components/CoverScreen.tsx`:
```typescript
import { ConsoleShell } from './ConsoleShell'
import { DPad } from './DPad'
import { ActionButtons } from './ActionButtons'

export function CoverScreen() {
  return (
    <ConsoleShell>
      {/* LCD Screen Area */}
      <div style={{
        width: '100%',
        aspectRatio: '10 / 12',
        background: 'var(--lcd-bg)',
        border: '3px solid var(--lcd-dark)',
        borderRadius: 4,
        display: 'flex',
        flexDirection: 'column',
        alignItems: 'center',
        justifyContent: 'center',
        gap: 16,
        position: 'relative',
        overflow: 'hidden',
      }}>
        {/* Title */}
        <h1 style={{
          fontFamily: 'monospace',
          fontSize: 36,
          fontWeight: 'bold',
          color: 'var(--lcd-text)',
          margin: 0,
          letterSpacing: 4,
          textShadow: '2px 2px 0 rgba(48,98,48,0.5)',
        }}>
          TETRIS
        </h1>

        {/* Blinking prompt */}
        <p style={{
          fontFamily: 'monospace',
          fontSize: 12,
          color: 'var(--lcd-text)',
          margin: 0,
          animation: 'blink 1s step-end infinite',
        }}>
          PRESS A TO START
        </p>

        <style>{`
          @keyframes blink {
            50% { opacity: 0; }
          }
        `}</style>

        {/* Copyright */}
        <p style={{
          fontFamily: 'monospace',
          fontSize: 8,
          color: 'var(--lcd-dark)',
          margin: 0,
          position: 'absolute',
          bottom: 8,
        }}>
          © 2026 TETRIS
        </p>
      </div>

      {/* Button Area */}
      <div style={{
        display: 'flex',
        justifyContent: 'space-between',
        alignItems: 'flex-end',
        width: '100%',
        padding: '4px 24px',
      }}>
        <DPad disabled />
        <ActionButtons disabled aAction="START_GAME" bAction="ROTATE" />
      </div>
    </ConsoleShell>
  )
}
```

- [ ] **Step 2: Verify**

Run:
```bash
npx tsc --noEmit
```

- [ ] **Step 3: Commit**

```bash
git add src/components/CoverScreen.tsx
git commit -m "feat: add CoverScreen component"
```

---

### Task 18: Component — GameScreen

**Files:**
- Create: `src/components/GameScreen.tsx`

- [ ] **Step 1: Write GameScreen**

`src/components/GameScreen.tsx`:
```typescript
import { useGameContext } from '../state/GameContext'
import { useGameLoop } from '../hooks/useGameLoop'
import { useKeyboard } from '../hooks/useKeyboard'
import { ConsoleShell } from './ConsoleShell'
import { Board } from './Board'
import { GameInfo } from './GameInfo'
import { GameOverOverlay } from './GameOverOverlay'
import { DPad } from './DPad'
import { ActionButtons } from './ActionButtons'

export function GameScreen() {
  const { state } = useGameContext()
  useGameLoop()
  useKeyboard()

  return (
    <ConsoleShell>
      {/* LCD Screen Area */}
      <div style={{
        width: '100%',
        aspectRatio: '10 / 12',
        background: 'var(--lcd-bg)',
        border: '3px solid var(--lcd-dark)',
        borderRadius: 4,
        display: 'flex',
        flexDirection: 'column',
        gap: 4,
        padding: 4,
        position: 'relative',
      }}>
        <GameInfo />
        <Board />
        {state.status === 'gameover' && <GameOverOverlay />}
      </div>

      {/* Button Area */}
      <div style={{
        display: 'flex',
        justifyContent: 'space-between',
        alignItems: 'flex-end',
        width: '100%',
        padding: '4px 24px',
      }}>
        <DPad disabled={state.status === 'gameover'} />
        <ActionButtons
          disabled={state.status === 'gameover'}
          aAction="HARD_DROP"
          bAction="ROTATE"
        />
      </div>
    </ConsoleShell>
  )
}
```

- [ ] **Step 2: Verify**

Run:
```bash
npx tsc --noEmit
```

- [ ] **Step 3: Commit**

```bash
git add src/components/GameScreen.tsx
git commit -m "feat: add GameScreen component"
```

---

### Task 19: App Integration

**Files:**
- Modify: `src/App.tsx`
- Modify: `src/main.tsx`
- Modify: `index.html`

- [ ] **Step 1: Update index.html**

`index.html`:
```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
    <meta name="apple-mobile-web-app-capable" content="yes" />
    <title>TETRIS</title>
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

- [ ] **Step 2: Update main.tsx**

`src/main.tsx`:
```typescript
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { GameProvider } from './state/GameContext'
import App from './App'
import './index.css'

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <GameProvider>
      <App />
    </GameProvider>
  </StrictMode>,
)
```

- [ ] **Step 3: Update App.tsx**

`src/App.tsx`:
```typescript
import { useGameContext } from './state/GameContext'
import { CoverScreen } from './components/CoverScreen'
import { GameScreen } from './components/GameScreen'

export default function App() {
  const { state } = useGameContext()

  if (state.screen === 'game') {
    return <GameScreen />
  }

  return <CoverScreen />
}
```

- [ ] **Step 4: Verify dev server works**

Run:
```bash
npm run dev
```

Expected: See CoverScreen with Game Boy shell, TETRIS title, blinking prompt.

- [ ] **Step 5: Commit**

```bash
git add src/App.tsx src/main.tsx index.html
git commit -m "feat: integrate App with screen switching"
```

---

### Task 20: Vercel Configuration

**Files:**
- Create: `vercel.json`

- [ ] **Step 1: Write vercel.json**

`vercel.json`:
```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

- [ ] **Step 2: Commit**

```bash
git add vercel.json
git commit -m "chore: add vercel deployment config"
```

---

### Task 21: Integration Smoke Test

- [ ] **Step 1: Run full type check**

```bash
npx tsc --noEmit
```
Expected: No errors.

- [ ] **Step 2: Run all engine tests**

```bash
npx vitest run
```
Expected: All tests pass.

- [ ] **Step 3: Build for production**

```bash
npm run build
```
Expected: Build succeeds, outputs to `dist/`.

- [ ] **Step 4: Manual test checklist**

Open `npm run dev` and verify:
1. Cover screen shows with Game Boy shell, TETRIS title, blinking "PRESS A TO START"
2. Press Enter → game starts with falling piece
3. Arrow keys move/rotate piece
4. Piece locks at bottom, new piece spawns
5. Filling a row clears it, score increments
6. When pieces reach top → GAME OVER overlay shows
7. Press Enter on game over → new game starts
8. Press Esc on game over → returns to cover
9. Cover shows previous high score (best)

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "chore: final integration verification"
```
