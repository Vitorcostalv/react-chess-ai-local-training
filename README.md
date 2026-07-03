# Grand Gambit

Grand Gambit is a local-first chess game built with React, TypeScript, Vite and TensorFlow.js.

The project focuses on stable chess gameplay, consistent UI across all screens, local AI training, persistent player progression and deterministic validation scripts.

## Overview

Grand Gambit includes:

* Human vs AI matches
* Local two-player matches
* AI vs AI exhibition matches
* PGN export
* Move review after finished games
* Player profile, achievements and rating
* Adaptive opening memory based on finished games
* Local neural training through the Training Lab

The application runs fully in the browser. Game data, player progress, training metadata and AI strategy tables are stored locally.

## Tech Stack

* React
* TypeScript
* Vite
* TensorFlow.js
* IndexedDB
* LocalStorage
* Web Workers

## Main Features

### Chess Gameplay

Grand Gambit supports legal chess move generation, turn validation, captures, check, checkmate, draw states, move history, clocks and post-game review.

The chess runtime is split into:

* Core chess engine
* Game state wrapper
* SAN notation helpers
* PGN export helpers
* Local save and review system

### Game Modes

Available match modes:

* Human vs AI
* Human vs Human
* AI vs AI exhibition

AI vs AI exhibition matches are for observation only and do not train the neural model.

### Classic AI

The classic AI uses iterative-deepening alpha-beta search with quiescence.

Available difficulty levels:

* Novice
* Club
* Expert
* Master

AI personas vary behavior so repeated matches do not feel identical.

### Neural AI

Grand Gambit also includes a neural AI layer powered by TensorFlow.js.

The neural decision path combines:

* Policy/value model output
* Tactical priors
* Opening-book hints
* Classic-engine fallback

When TensorFlow.js or the trained model is unavailable, the game falls back safely to the classic AI.

### Adaptive Player Memory

The game learns from finished player games and builds local opening-memory insights.

This data is used for:

* Profile summaries
* AI adaptation
* Opening-memory achievements
* Long-term progression feedback

### Training Lab

The Training Lab is used to train and evaluate the local neural model.

It supports two training flows:

#### Quick Batch

A short training run used for smoke checks and fast learning tests.

#### Training Season

A longer self-play workflow with:

* Curriculum progression
* Replay buffer updates
* Checkpoint saves
* Baseline evaluation
* League standings
* Trend charts
* Heatmaps
* Final report generation

Training runs are local-only.

## Screens

| Screen   | Description                                                             |
| -------- | ----------------------------------------------------------------------- |
| Menu     | Main entrypoint with continue-save state, profile summary and shortcuts |
| Setup    | Match creation with mode, color, AI difficulty and time control         |
| Game     | Live board, clocks, captures, move list, PGN export and review          |
| Profile  | Local stats, match history, achievements and opening-memory summary     |
| Settings | Audio, display, board, autosave, neural model import/export and reset   |
| Training | Training Lab for quick batches and full training seasons                |
| How To   | Player-facing explanation of rules, modes and AI behavior               |

## Project Structure

```txt
src/
  app/
    App.tsx
    store.tsx

  screens/
    MenuScreen.tsx
    SetupScreen.tsx
    GameScreen.tsx
    ProfileScreen.tsx
    SettingsScreen.tsx
    TrainingScreen.tsx
    HowToScreen.tsx

  components/
    ChessBoard.tsx
    ui.tsx

  game/
    chess/
      engine.ts
      game.ts
      notation.ts

    ai/
      engineAi.ts
      neuralBridge.ts
      playerModel.ts
      ml/

    storage.ts

  styles/
    global.css

scripts/
  perft-check.ts
  ai-smoke.ts
  simulate.ts
  simulate-ai-learning.ts
  simulate-training-season.ts
```

## Important Runtime Files

### App Shell

```txt
src/app/App.tsx
```

Top-level app shell, background layers and screen routing.

### Global Store

```txt
src/app/store.tsx
```

Global UI state, settings/profile persistence, save metadata and game-store bridge.

### Chess Board

```txt
src/components/ChessBoard.tsx
```

Board rendering, square interaction, coordinates and captured-piece display.

### Chess Engine

```txt
src/game/chess/engine.ts
```

Core move generation, legal move validation, board state and end conditions.

### Game Wrapper

```txt
src/game/chess/game.ts
```

Tracks clocks, move history, captures, result, serialization and review positions.

### Classic AI

```txt
src/game/ai/engineAi.ts
```

Iterative-deepening alpha-beta AI with quiescence and difficulty/persona variation.

### Neural Bridge

```txt
src/game/ai/neuralBridge.ts
```

Connects the game runtime to the neural model and falls back to the classic AI when needed.

### Training Client

```txt
src/game/ai/ml/trainingClient.ts
```

Main-thread singleton that owns the training worker and exposes training stats to React.

### Training Worker

```txt
src/game/ai/ml/trainingWorker.ts
```

Worker entrypoint where heavy ML and self-play training work runs.

## Persistence

Grand Gambit uses browser-local persistence.

### LocalStorage

Used for:

* Settings
* Profile
* Save metadata
* Cached active save

### IndexedDB

Used for:

* Active match mirror
* Neural strategy tables
* Training seasons
* Training reports
* Run logs

The app should continue working even if some persistence reads fail. Corrupted JSON or unavailable browser storage should not crash the UI.

## Installation

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

Build the production bundle:

```bash
npm run build
```

## Validation Scripts

Run general chess-rule and engine verification:

```bash
npm run simulate
```

Run neural AI smoke checks:

```bash
npm run simulate:ai
```

Run a minimal training-season simulation:

```bash
npm run simulate:season
```

Recommended validation before committing changes:

```bash
npm run build
npm run simulate
npm run simulate:ai
npm run simulate:season
```

## Product Rules

* Exhibition matches never train the neural model.
* Training Lab runs are local-only.
* Neural features must degrade gracefully to the classic AI.
* The game should remain playable before visual polish.
* Board and move list must not escape the viewport.
* Build and simulation scripts should stay green after UI, gameplay or AI changes.

## Current Engineering Priorities

* Keep CSS and layout stable on desktop and mobile.
* Preserve reliable chess gameplay.
* Improve Training Lab feedback and report clarity.
* Keep local persistence resilient.
* Maintain deterministic verification scripts.
* Avoid UI regressions around board sizing, clocks and move history.

## Development Notes

This project started from another game prototype and was migrated into a chess application.

Because of that, some older naming, structure or UI assumptions may still need cleanup. New changes should prioritize clarity, chess-specific language and stable behavior.

## License

No license has been selected yet.
