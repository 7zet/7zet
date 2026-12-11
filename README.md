<h1 align="center">Ahror</h1>

<p align="center">
  <b>Backend Engineer · Go · Python · TypeScript</b><br>
  Tashkent, Uzbekistan · Developer at <b>AFINITY</b> (Bibo ERP, Elchi Go)
</p>

<p align="center">
  <a href="mailto:ahror20006@gmail.com">Email</a> ·
  <a href="https://t.me/vhror">Telegram</a> ·
  +998 77 037 43 19
</p>

---

```go
type Engineer struct {
    Name     string
    Focus    []string
    Building string
    Rules    []string
}

var me = Engineer{
    Name:     "Ahror",
    Focus:    []string{"Go", "Python", "TypeScript", "PostgreSQL"},
    Building: "backends that move money without losing a single tiyin",
    Rules: []string{
        "money is an integer",
        "balances are derived, not stored",
        "every payment is idempotent",
        "if it can race, there is a test for it",
    },
}
```

## Featured projects

| Project | What it is | Stack | Proof |
|---|---|---|---|
| [**Dealo**](https://github.com/7zet/Dealo) | Voucher marketplace with QR redemption at the till | Go · PostgreSQL · Redis · Next.js | Double-entry ledger, race-tested row locking, 173 Go tests, 16 E2E flows, CI |
| [**Bog'cha OS**](https://github.com/7zet/kindergarden) | Multi-tenant kindergarten management SaaS | Django 5 · Celery · Telegram Mini App | Idempotent billing, HMAC-verified Mini App login, 106 tests, CI |
| [**Royal Move**](https://github.com/7zet/chess-analyzer) | Self-hosted chess analysis platform | Go · Next.js · SQLite · Stockfish | UCI engine control, goroutine job queue, JWT + bcrypt, OpenAPI |
| [**Expense Tracker AI**](https://github.com/7zet/expense_tracker_bot) | Telegram bot that turns "taksi 25k" into an expense | aiogram 3 · FastAPI · Gemini | Parser first, LLM as fallback, 209 tests, ruff + mypy |
| [**Sport ERP**](https://github.com/7zet/gymerp) | Multi-tenant ERP for sports clubs *(in progress)* | NestJS · Next.js · PostgreSQL RLS · BullMQ | Full domain decisions and a 17-step delivery plan |

## Toolbox

**Languages:** Go, Python, TypeScript, SQL<br>
**Backend:** chi, Gin, Django, FastAPI, Celery, aiogram, REST, OpenAPI, JWT<br>
**Data:** PostgreSQL, Redis, SQLite, sqlc, SQLAlchemy<br>
**Frontend and mobile:** Next.js, React, Tailwind CSS, Telegram Mini Apps, mobile apps<br>
**Quality:** go test, pytest, Playwright, Testcontainers, Docker Compose, GitHub Actions<br>
**AI tools:** Claude Code (Max plan), OpenAI Codex, used with tests and code review

## How I work

- **Contract first.** The OpenAPI spec comes before handlers, and clients are generated from it.
- **Correct by construction.** Ledgers instead of balance columns, versioned prices, snapshots at checkout.
- **Proved by tests.** Concurrency tests for every place two requests could collide.
- **Shipped through CI.** Lint, typecheck, vet, test and build on every push.

## Path

`Age 16` Python Telegram bots → web apps and Telegram Mini Apps → `Feb 2026` Go → `Now` Developer at AFINITY

---

<p align="center"><sub>Uzbek (native) · English (A2–B1) · Russian (basic) · TUIT, 3rd year (part-time)</sub></p>
