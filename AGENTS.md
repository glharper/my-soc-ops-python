# AGENTS.md

## Mandatory Pre-Commit Checklist

Before finishing any task, run **all three** from the repo root:

1. **Lint:** `uv run ruff check .`
2. **Build/sync:** `uv sync` (only if deps changed)
3. **Test:** `uv run pytest`

All must pass. Use `uv` for everything — never bare `pip`/`python`.

## Project Snapshot

**Soc Ops** — Social Bingo for in-person mixers. Server-rendered HTMX (no SPA/build step). Python 3.13, FastAPI, Jinja2, Pydantic. Entry: [app/main.py](app/main.py) → `app.main:app`. Workshop content in [workshop/](workshop/).

Dev server: `uv run uvicorn app.main:app --reload --reload-dir app --host 0.0.0.0 --port 8000`. **`--reload-dir app` is required** — default `--reload` watches `.venv/` and crashes on Windows.

## Architecture

```
app/
  main.py          # FastAPI routes; HTMX endpoints return template fragments
  game_service.py  # GameSession + in-memory _sessions dict (lost on restart)
  game_logic.py    # Pure functions: generate_board, toggle_square, check_bingo
  models.py        # Pydantic (frozen=True) + GameState StrEnum
  data.py, templates/{base,home,components/}, static/{css,js}/
tests/{test_api.py, test_game_logic.py}
```

- HTMX routes (`POST /start`, `/toggle/{id}`, `/reset`, `/dismiss-modal`) render fragments from `templates/components/` via `templates.TemplateResponse(request, ...)` — never JSON.
- Keep `game_logic.py` free of FastAPI/session imports.
- Pydantic models are `frozen=True`; mutate by constructing new instances.
- Session state lives in a process-local dict keyed by a signed-cookie UUID.

## Conventions & Where to Add Code

- snake_case, full type hints. Ruff `E, F, I, N, W`, line length 88.
- New HTMX route → [app/main.py](app/main.py) + fragment in [app/templates/components/](app/templates/components/) + test in [tests/test_api.py](tests/test_api.py).
- New game rule → pure fn in [app/game_logic.py](app/game_logic.py) + test in [tests/test_game_logic.py](tests/test_game_logic.py).
- CSS utilities: extend [app/static/css/app.css](app/static/css/app.css) — see [.github/instructions/css-utilities.instructions.md](.github/instructions/css-utilities.instructions.md).
- Visual work: [.github/instructions/frontend-design.instructions.md](.github/instructions/frontend-design.instructions.md). Never open the VS Code Simple Browser ([.github/instructions/general.instructions.md](.github/instructions/general.instructions.md)).

## References

[workshop/00-overview.md](workshop/00-overview.md) · [.solutions/finished/](.solutions/finished/) (reference, don't copy) · [CONTRIBUTING.md](CONTRIBUTING.md)
