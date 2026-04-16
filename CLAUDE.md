# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

LINER-styled calculator web application. Single-page HTML app with no build tools or dependencies — just open `calculator.html` in a browser.

## Development

No build step required. To run:
```bash
# Open directly in browser
start calculator.html
```

## Architecture

- **Single file**: `calculator.html` contains all HTML, CSS, and JavaScript inline
- **Design system**: LINER brand colors — purple gradient (#7C5CFC → #A78BFA), dark theme (#0F0F14 background)
- **Font**: Inter (loaded from Google Fonts)

## Language

모든 결과값과 설명은 반드시 한글로 작성한다.

## Calculator Logic

State is managed via four module-level variables: `currentValue`, `previousValue`, `operator`, `shouldResetDisplay`. Operations are chained — entering a new operator after a pending operation triggers evaluation of the previous one.

- Supports: +, −, ×, ÷, %, sign toggle, backspace
- Division by zero returns "Error"
- Precision handled via `toPrecision(12)` to avoid floating-point display artifacts
- Full keyboard input support (0-9, operators, Enter, Escape, Backspace)
