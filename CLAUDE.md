# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Pomodoro Focus Hub is a **single-file vanilla web application** (`pomodoro-focus-hub (8).html`). No build system, package manager, or external dependencies exist. Open the HTML file directly in a browser to run it.

## Development

There is no build, lint, or test infrastructure. To develop:
- Edit the single HTML file directly
- Open/refresh in a browser to test changes
- All CSS, HTML, and JavaScript are embedded in one file

## Architecture

The entire application lives in one HTML file organized in three sections:

1. **`<style>` block** — All CSS including animations, responsive layout (CSS Grid/Flexbox), and component styles. Uses a Microsoft Fluent-inspired color scheme (primary `#0078d4`, background `#f3f3f3`).

2. **HTML body** — Single-column layout (`max-width: 600px`) with three main cards:
   - Timer card (compact/expanded views)
   - Tasks card (todo list with import/export)
   - Events card (upcoming events with countdowns)
   - Plus modals: settings, confirm dialog, import, alert

3. **`<script>` block** — All application logic using vanilla ES5 JavaScript with direct DOM manipulation.

### State & Persistence

All state persists to **localStorage** under these keys:
- `pomodoroSettings` — timer durations and cycle count
- `pomodoroStats` — daily statistics (pomodoros completed, focus minutes, streak, points)
- `pomodoroTodos` — task array with priorities, subtasks, status, metadata
- `pomodoroEvents` — upcoming events list
- `taskQueueText` — batch task creation content
- `sortMode` — `"manual"` or `"priority"`

Global JS variables mirror localStorage and drive rendering. The pattern is: mutate state → call `save*()` → call `render*()` to update DOM.

### Key Subsystems

- **Timer**: Work/short break/long break cycle with configurable durations (default 25/5/15 min, 4 cycles). Uses `setInterval` at 1-second ticks.
- **Tasks**: Priority levels P1–P5 with point multipliers (20/10/5/2/1). Supports subtasks, drag-to-reorder, today flag, EZ (zero-effort) marking, and archive of completed tasks. Import/export via TXT/CSV.
- **Events**: Countdown timers with alerts at 10/5/2 minutes before event time.
- **Audio**: Web Audio API generates sounds programmatically (no audio files) — chime, click, completion, and points sounds using oscillator nodes.
- **Points/Gamification**: Points awarded on task completion based on priority. Animated display with pulse effect.
