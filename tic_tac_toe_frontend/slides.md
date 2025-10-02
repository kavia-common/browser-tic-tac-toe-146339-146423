---
# Global deck settings
theme: default
title: "Tic Tac Toe — Ocean Professional"
info: |
  Interactive two-player Tic Tac Toe built with Slidev and Vue 3.
  Clean, modern design with blue and amber accents.
class: text-left
mdc: true
transition: fade-out
fonts:
  sans: Inter, ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica Neue, Arial
  mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace
css: |
  @import "./style.css";
---

# Tic Tac Toe
<div class="game-wrap with-hero-glow">
  <div class="game-card">
    <div class="game-header">
      <div class="pill">Ocean Professional</div>
      <h2 class="text-hero">Two Player Tic Tac Toe</h2>
      <p class="muted">Play locally in your browser — Player X vs Player O</p>
    </div>

    <div class="board-row">
      <TicTacToe />
    </div>

    <div class="controls">
      <div class="scoreboard">
        <div class="score-card">
          <div class="label">
            Player <span class="icon icon-x" aria-hidden="true">♞</span>
            <span class="sr-only">Knight</span>
          </div>
          <div class="value score-x">{{ state.score.X }}</div>
        </div>
        <div class="score-card">
          <div class="label">Ties</div>
          <div class="value score-t">{{ state.score.T }}</div>
        </div>
        <div class="score-card">
          <div class="label">
            Player <span class="icon icon-o" aria-hidden="true">♛</span>
            <span class="sr-only">Queen</span>
          </div>
          <div class="value score-o">{{ state.score.O }}</div>
        </div>
      </div>

      <div class="actions">
        <button class="btn-primary" @click="resetRound" :disabled="state.animation.busy">Reset Round</button>
        <button class="btn-secondary" @click="resetMatch" :disabled="state.animation.busy">Restart Match</button>
      </div>

      <div class="status-row">
        <div v-if="state.winner" class="status-banner win" :class="state.winnerClass" :key="'w-'+state.statusKey">
          <span v-if="state.winner === 'T'">It’s a tie! 🤝</span>
          <span v-else>
            Player
            <strong class="turn-indicator" :class="state.winnerClass">
              <span v-if="state.winner === 'X'" class="icon icon-x" aria-hidden="true">♞</span>
              <span v-else class="icon icon-o" aria-hidden="true">♛</span>
              <span class="sr-only" v-if="state.winner === 'X'">Knight</span>
              <span class="sr-only" v-else>Queen</span>
            </strong>
            wins! 🏆
          </span>
        </div>
        <div v-else class="status-banner turn" :key="'t-'+state.statusKey">
          <span>Turn:
            <strong class="turn-indicator" :class="state.turnClass">
              <span v-if="state.current === 'X'" class="icon icon-x" aria-hidden="true">♞</span>
              <span v-else class="icon icon-o" aria-hidden="true">♛</span>
              <span class="sr-only" v-if="state.current === 'X'">Knight</span>
              <span class="sr-only" v-else>Queen</span>
            </strong>
          </span>
        </div>
      </div>
    </div>
  </div>
</div>

<script setup lang="ts">
import { reactive, computed } from 'vue'
import TicTacToe from './components/TicTacToe.vue'

// PUBLIC_INTERFACE
function createInitialState() {
  /** This creates and returns the reactive game state for the page (score + UI flags). */
  return reactive({
    score: { X: 0, O: 0, T: 0 },
    current: 'X' as 'X' | 'O',
    winner: '' as '' | 'X' | 'O' | 'T',
    statusKey: 0, // to retrigger transitions
    animation: { busy: false },
  })
}

const state = createInitialState()

const stateColors = {
  primary: '#2563EB', // blue
  secondary: '#F59E0B', // amber
  error: '#EF4444',
  text: '#111827',
}

// PUBLIC_INTERFACE
function resetRound() {
  /** Reset the board for a new round but keep the scoreboard. */
  state.winner = ''
  state.statusKey++
  // Emit an event to child via window event for simplicity in Slidev single-file context
  window.dispatchEvent(new CustomEvent('ttt:reset-round'))
}

// PUBLIC_INTERFACE
function resetMatch() {
  /** Reset both board and scores for an entirely new match. */
  state.score.X = 0
  state.score.O = 0
  state.score.T = 0
  state.current = 'X'
  state.winner = ''
  state.statusKey++
  window.dispatchEvent(new CustomEvent('ttt:reset-match'))
}

// Listen for board events to sync scoreboard and turn
window.addEventListener('ttt:round-end', (e: Event) => {
  const detail = (e as CustomEvent).detail as { winner: 'X' | 'O' | 'T' }
  state.winner = detail.winner
  if (detail.winner === 'X') state.score.X += 1
  else if (detail.winner === 'O') state.score.O += 1
  else state.score.T += 1
  state.statusKey++
})

window.addEventListener('ttt:turn', (e: Event) => {
  const detail = (e as CustomEvent).detail as { current: 'X' | 'O' }
  state.current = detail.current
  state.statusKey++
})

const turnClass = computed(() => (state.current === 'X' ? 'turn-x' : 'turn-o'))
const winnerClass = computed(() => (state.winner === 'X' ? 'win-x' : state.winner === 'O' ? 'win-o' : ''))
Object.defineProperty(state, 'turnClass', { get() { return turnClass.value }})
Object.defineProperty(state, 'winnerClass', { get() { return winnerClass.value }})
</script>

<style scoped>
.game-wrap {
  display: grid;
  place-items: center;
  min-height: calc(100vh - 120px);
  padding: 24px;
}
.game-card {
  width: min(920px, 92vw);
  background: var(--surface, #ffffff0d);
  border: 1px solid var(--line, rgba(255,255,255,0.08));
  border-radius: 20px;
  padding: 24px;
  box-shadow: 0 20px 60px rgba(0,0,0,0.35);
  background: linear-gradient(180deg, rgba(37,99,235,0.06), rgba(255,255,255,0.02));
}
.game-header {
  text-align: center;
  margin-bottom: 12px;
}
.board-row {
  display: grid;
  place-items: center;
  padding: 12px 0 6px;
}
.controls {
  display: grid;
  gap: 14px;
  margin-top: 4px;
}
.scoreboard {
  display: grid;
  grid-template-columns: repeat(3, minmax(0,1fr));
  gap: 12px;
}
.score-card {
  background: var(--theme-bg-elevated);
  border: 1px solid var(--line);
  border-radius: 14px;
  padding: 12px 16px;
  text-align: center;
  box-shadow: 0 10px 28px rgba(0,0,0,0.22);
}
.score-card .label {
  color: var(--theme-text-secondary);
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: .08em;
  font-size: 12px;
}
.score-card .value {
  margin-top: 6px;
  font-size: 28px;
  font-weight: 800;
  letter-spacing: -0.02em;
}
.score-x { color: #2563EB; }
.score-o { color: #F59E0B; }
.score-t { color: #9CA3AF; }

.actions {
  display: flex;
  gap: 10px;
  justify-content: center;
}
.status-row {
  display: grid;
  place-items: center;
}
.status-banner {
  margin-top: 2px;
  padding: 12px 16px;
  border-radius: 12px;
  border: 1px solid var(--line);
  background: rgba(255,255,255,0.06);
  backdrop-filter: blur(6px);
  box-shadow: 0 8px 24px rgba(0,0,0,0.25);
  transition: all 220ms ease;
}
.status-banner.turn .turn-indicator.turn-x { color: #2563EB; }
.status-banner.turn .turn-indicator.turn-o { color: #F59E0B; }
.status-banner.win.win-x { border-color: #2563EB55; background: linear-gradient(90deg, #2563EB22, transparent); }
.status-banner.win.win-o { border-color: #F59E0B55; background: linear-gradient(90deg, #F59E0B22, transparent); }

@media (max-width: 760px) {
  .game-card { padding: 18px; }
  .scoreboard { grid-template-columns: 1fr; }
}
</style>

<style scoped>
/* Additional helpers for icons and accessibility within the page */
.sr-only {
  position: absolute;
  width: 1px; height: 1px;
  padding: 0; margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap; border: 0;
}
.icon {
  display: inline-block;
  font-size: 1.1em;
  line-height: 1;
  vertical-align: -2px;
  filter: drop-shadow(0 2px 6px rgba(0,0,0,0.25));
}
.icon-x { color: #2563EB; }
.icon-o { color: #F59E0B; }
</style>
