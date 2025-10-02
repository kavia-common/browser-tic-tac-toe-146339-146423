<script setup lang="ts">
/**
 * TicTacToe.vue
 * Minimal, documented Tic Tac Toe board with animations and accessible interactions.
 * Emits custom window events to coordinate with Slidev page script:
 *  - ttt:turn { current: 'X' | 'O' }
 *  - ttt:round-end { winner: 'X' | 'O' | 'T' }
 * Listens to:
 *  - ttt:reset-round
 *  - ttt:reset-match
 */
import { onMounted, onUnmounted, reactive, computed, watch } from 'vue'

// PUBLIC_INTERFACE
function createBoardState() {
  /** Create and return the reactive board state for a fresh game round. */
  return reactive({
    cells: Array<string>(9).fill(''),
    current: 'X' as 'X' | 'O',
    winner: '' as '' | 'X' | 'O' | 'T',
    moveCount: 0,
    line: [] as number[], // winning line indices for highlight
    busy: false, // animation lock
  })
}

const state = createBoardState()

const winningLines: number[][] = [
  [0,1,2],[3,4,5],[6,7,8], // rows
  [0,3,6],[1,4,7],[2,5,8], // cols
  [0,4,8],[2,4,6],          // diags
]

// PUBLIC_INTERFACE
function resetRound() {
  /** Reset only the board, keeping no score context (handled by parent). */
  state.cells = Array(9).fill('')
  state.current = 'X'
  state.winner = ''
  state.moveCount = 0
  state.line = []
  state.busy = false
  announceTurn()
}

// PUBLIC_INTERFACE
function resetMatch() {
  /** Alias to resetRound for board-only state. Scoreboard is managed by parent. */
  resetRound()
}

// Handle external events
const onResetRound = () => resetRound()
const onResetMatch = () => resetMatch()

onMounted(() => {
  window.addEventListener('ttt:reset-round', onResetRound)
  window.addEventListener('ttt:reset-match', onResetMatch)
  announceTurn()
})
onUnmounted(() => {
  window.removeEventListener('ttt:reset-round', onResetRound)
  window.removeEventListener('ttt:reset-match', onResetMatch)
})

// PUBLIC_INTERFACE
function handleCellClick(index: number) {
  /** Place current player's mark if valid and evaluate game state. */
  if (state.busy || state.winner) return
  if (state.cells[index] !== '') return

  state.cells[index] = state.current
  state.moveCount++

  // Small "place" animation lock to avoid double clicks
  state.busy = true
  setTimeout(() => { state.busy = false }, 140)

  const { winner, line } = evaluateBoard(state.cells)
  if (winner) {
    state.winner = winner
    state.line = line
    setTimeout(() => {
      window.dispatchEvent(new CustomEvent('ttt:round-end', { detail: { winner } }))
    }, 220)
    return
  }

  // toggle player
  state.current = state.current === 'X' ? 'O' : 'X'
  announceTurn()
}

function announceTurn() {
  window.dispatchEvent(new CustomEvent('ttt:turn', { detail: { current: state.current } }))
}

// PUBLIC_INTERFACE
function evaluateBoard(cells: string[]) {
  /**
   * Determine if there's a winner or a tie.
   * Returns { winner: 'X' | 'O' | 'T' | '', line: number[] }
   */
  for (const line of winningLines) {
    const [a,b,c] = line
    if (cells[a] && cells[a] === cells[b] && cells[a] === cells[c]) {
      return { winner: cells[a] as 'X' | 'O', line }
    }
  }
  if (cells.every(c => c !== '')) return { winner: 'T' as const, line: [] }
  return { winner: '' as const, line: [] }
}

const canInteract = computed(() => !state.busy && !state.winner)

// Accessibility: keyboard support
function onKeydownCell(e: KeyboardEvent, i: number) {
  if (!canInteract.value) return
  const key = e.key.toLowerCase()
  if (key === 'enter' || key === ' ') {
    e.preventDefault()
    handleCellClick(i)
  }
}
</script>

<template>
  <div class="ttt-wrap">
    <div class="ttt-board" :class="{ 'is-locked': !!state.winner }" role="grid" aria-label="Tic Tac Toe Board">
      <button
        v-for="(cell, i) in state.cells"
        :key="i"
        class="ttt-cell"
        :class="{
          'cell-x': cell === 'X',
          'cell-o': cell === 'O',
          'is-winning': state.line.includes(i),
        }"
        role="gridcell"
        :aria-label="'Cell '+(i+1)"
        :disabled="!!cell || !!state.winner || state.busy"
        @click="handleCellClick(i)"
        @keydown="onKeydownCell($event, i)"
      >
        <!-- Use chess icons: X -> Knight ♞, O -> Queen ♛ -->
        <span
          class="mark"
          :class="cell ? 'mark-show' : ''"
          :aria-hidden="cell ? 'false' : 'true'"
          :data-player="cell"
        >
          <template v-if="cell === 'X'">♞</template>
          <template v-else-if="cell === 'O'">♛</template>
        </span>
        <span class="sr-only" v-if="cell">
          <template v-if="cell === 'X'">Knight</template>
          <template v-else>Queen</template>
        </span>
      </button>
    </div>
  </div>
</template>

<style scoped>
.ttt-wrap {
  display: grid;
  place-items: center;
}
.ttt-board {
  --blue: #2563EB;
  --amber: #F59E0B;
  --error: #EF4444;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 120px));
  gap: 12px;
  padding: 12px;
  border-radius: 18px;
  background: color-mix(in oklab, var(--theme-bg-elevated) 86%, #0000);
  border: 1px solid var(--line);
  box-shadow: 0 14px 38px rgba(0,0,0,0.28);
  transition: transform 180ms ease, box-shadow 180ms ease;
}
.ttt-board.is-locked {
  box-shadow: 0 18px 46px rgba(0,0,0,0.34);
}
.ttt-cell {
  width: 120px;
  height: 120px;
  border-radius: 16px;
  background: var(--theme-bg-elevated);
  border: 1px solid var(--line);
  display: grid;
  place-items: center;
  cursor: pointer;
  box-shadow: 0 10px 28px rgba(0,0,0,0.22);
  transition: transform 140ms ease, box-shadow 160ms ease, border-color 160ms ease, background 160ms ease, opacity 140ms ease;
  outline: none;
  position: relative;
}
.ttt-cell:hover {
  transform: translateY(-2px);
  box-shadow: 0 16px 40px rgba(0,0,0,0.3);
  border-color: color-mix(in oklab, var(--blue) 22%, var(--line));
}
.ttt-cell:disabled {
  cursor: default;
}
.ttt-cell:focus-visible {
  box-shadow:
    0 16px 40px rgba(0,0,0,0.3),
    0 0 0 2px var(--theme-bg-canvas),
    0 0 0 4px color-mix(in oklab, var(--blue) 40%, #ffffff10);
}
/* Visually hidden for screen readers */
.sr-only {
  position: absolute;
  width: 1px; height: 1px;
  padding: 0; margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap; border: 0;
}

.mark {
  font-size: 64px; /* bigger to fit chess glyphs nicely */
  font-weight: 700;
  line-height: 1;
  letter-spacing: 0;
  transform: translateY(1px) scale(0.9);
  opacity: 0;
  transition: transform 160ms ease, opacity 160ms ease, color 160ms ease, text-shadow 160ms ease;
  color: #e5e7eb;
  -webkit-font-smoothing: antialiased;
  text-rendering: optimizeLegibility;
}
.mark-show {
  transform: translateY(0) scale(1);
  opacity: 1;
}
.cell-x .mark {
  color: var(--blue);
  text-shadow: 0 8px 22px rgba(37,99,235,0.25);
}
.cell-o .mark {
  color: var(--amber);
  text-shadow: 0 8px 22px rgba(245,158,11,0.25);
}
.is-winning {
  border-color: color-mix(in oklab, var(--blue) 35%, var(--line));
  background: linear-gradient(135deg,
    color-mix(in oklab, var(--blue) 18%, #0000),
    color-mix(in oklab, var(--amber) 12%, #0000)
  );
  animation: pulse 900ms ease-in-out 2;
}
@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.04); }
  100% { transform: scale(1); }
}

@media (max-width: 520px) {
  .ttt-board {
    grid-template-columns: repeat(3, minmax(0, 92px));
    gap: 10px;
  }
  .ttt-cell {
    width: 92px;
    height: 92px;
    border-radius: 14px;
  }
  .mark { font-size: 44px; }
}
</style>
