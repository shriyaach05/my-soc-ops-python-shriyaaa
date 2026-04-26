# Copilot Workspace Instructions

## Development Checklist

Before committing any changes, ensure:

- [ ] `uv run ruff check .` passes with no errors
- [ ] `uv run pytest` passes
- [ ] Code follows Python conventions (snake_case, type hints)
- [ ] No unused variables or imports

## Project Overview

**Soc Ops** is a Social Bingo game built with Python (FastAPI + Jinja2 + HTMX). Players find people who match questions to mark squares and get 5 in a row.

## Architecture

```
app/
├── templates/       # Jinja2 HTML templates
│   ├── base.html
│   ├── home.html
│   └── components/  # bingo_board, bingo_modal, game_screen, start_screen
├── static/          # CSS & JS assets
├── models.py        # Pydantic models (GameState, BingoSquare)
├── game_logic.py    # Board generation & bingo detection
├── game_service.py  # Session management (GameSession)
├── data.py          # Question bank
└── main.py          # FastAPI routes & HTMX endpoints
tests/
├── test_api.py      # API endpoint tests (httpx + TestClient)
└── test_game_logic.py  # Game logic unit tests
```

## Key Commands

```bash
uv run uvicorn app.main:app --reload --port 8000  # Run dev server
uv run pytest                                       # Run tests
uv run ruff check .                                 # Lint
```

## Styling

Uses custom CSS utility classes (Tailwind-like) in `app/static/css/app.css`:
- Layout: `.flex`, `.grid`, `.items-center`
- Spacing: `.p-4`, `.mb-2`, `.mx-auto`
- Colors: `.bg-accent`, `.bg-marked`, `.text-gray-700`

## State Management

- `GameSession` manages game state server-side
- State persisted via signed cookies (itsdangerous)
- HTMX handles partial page updates without full reloads

## Design Guide

### Frontend Design Principles
Follow the guidelines in `.github/instructions/frontend-design.instructions.md`:
- Create distinctive, creative designs that avoid generic "AI slop" aesthetics
- Choose unique typography (avoid Arial, Inter, Roboto; opt for distinctive fonts)
- Use cohesive color themes with dominant colors and sharp accents; leverage CSS variables
- Incorporate motion and animations for high-impact moments (page loads, micro-interactions)
- Design atmospheric backgrounds with gradients, patterns, or contextual effects
- Match implementation complexity to the aesthetic vision (maximalist vs. minimalist)

### CSS Utilities & Styling
Refer to `.github/instructions/css-utilities.instructions.md` for available utility classes in `app/static/css/app.css`:
- **Layout**: `.flex`, `.grid`, `.items-center`, etc.
- **Spacing**: `.p-4`, `.mb-2`, `.mx-auto`, etc.
- **Colors**: `.bg-accent`, `.bg-marked`, `.text-gray-700`, etc.
- **Typography**: Limited sizes (`.text-xs` to `.text-5xl`), weights, alignment
- **Borders/Shadows**: `.rounded`, `.shadow-sm`, etc.
- **Animation**: `.transition-all`, `.animate-[bounce_0.5s_ease-out]`

**Best Practices**:
- Compose utilities for complex layouts
- Add new utilities to `app.css` following existing patterns
- Use CSS variables for theming
- Keep specificity low; utilities should be single-purpose
