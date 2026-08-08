# Orkiestracja Cron

## Przegląd

40+ zautomatyzowanych zadań cyklicznych zarządzanych przez Hermes Cron Scheduler. Zadania pokrywają synchronizację danych, alerty, briefingi, backupy, health-checki i pipeline propozycji. Scheduler działa jako osobny proces, niezależny od sesji Telegram.

## Architektura schedulera

```
┌──────────────────────────────────────────────────────────────────┐
│                    CRON SCHEDULER                                │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │ Scheduler    │  │ Job Store    │  │ Execution Engine     │   │
│  │ (ticker)     │  │ (jobs.json)  │  │ (3-min hard limit)   │   │
│  └──────┬───────┘  └──────────────┘  └──────────┬───────────┘   │
│         │                                       │               │
│  ┌──────▼───────────────────────────────────────▼───────────┐  │
│  │                    Tick Lock                               │  │
│  │            (.tick.lock — anti-duplicate)                  │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│  Delivery:                                                       │
│    • local  → ~/.hermes/cron/output/ (cicho, logi)              │
│    • telegram → Home channel (user-facing)                      │
│    • origin → bieżący chat                                      │
└──────────────────────────────────────────────────────────────────┘
```

## Wszystkie cron jobs (40+)

### eMU Sync & Monitoring (14)

| Job | Schedule | Opis | Delivery |
|-----|----------|------|----------|
| `eMU Events Incremental Sync` | `0 20 * * *` | Pełny sync wydarzeń | local |
| `eMU Events Morning Sync` | `45 6 * * 1-5` | Poranny sync | local |
| `eMU Cancellation Check` | `30 8 * * 1-5` | Sprawdzenie anulowanych | telegram |
| `eMU Mid-Day Change Alert` | `15 12 * * 1-5` | Alerty zmian w ciągu dnia | telegram |
| `eMU Data Prune` | `0 6 * * 1` | Czyszczenie starych danych | local |
| `emu-comment-notification-scan` | `3-48/15 8-16 * * 1-5` | Skan komentarzy | telegram |
| `emu-comment-reminder` | `10 9-16 * * 1-5` | Przypomnienia komentarzy | telegram |
| `eMU assigned task tech scan` | `1-46/15 8-16 * * 1-5` | Skan przypisanych zadań | local |
| `emu-return-briefing` | `0 8 * * 1-5` | Poranny briefing zwrotny | telegram |
| `eMU SQLite Dual-Read Diagnostic` | `10 7,12,20 * * 1-5` | Diagnostyka dual-read | local |
| `emu-msg-enrich-batch` | `every 30m` | Enrichment wiadomości | local |
| `eMU Changelog Monitor (wt)` | `30 16 * * 2` | Monitor changelog (wt) | telegram |
| `eMU Changelog Monitor (czw)` | `5 8 * * 4` | Monitor changelog (czw) | telegram |
| `customer-fingerprint-weekly-monitor` | `20 9 * * 1` | Tygodniowy fingerprint | local |

### Email Pipeline (4)

| Job | Schedule | Opis | Delivery |
|-----|----------|------|----------|
| `email-draft-generator` | `10 8-15 * * 1-5` | Generowanie draftów odpowiedzi | telegram |
| `mailops-email-alert` | `5 7-16 * * 1-5` | Alerty o nowych mailach | telegram |
| `email-to-task-scan` | `3-48/15 8-15 * * 1-5` | Skan maili → propozycje zadań | telegram |
| `sent-feedback-daily` | `0 18 * * *` | Raport wysłanych odpowiedzi | telegram |

### Knowledge Base (5)

| Job | Schedule | Opis | Delivery |
|-----|----------|------|----------|
| `emu-kb-full-sync-batch` | `every 15m` | Sync z eMU → SQLite | local |
| `emu-kb-embedding-batch` | `every 180m` | Generowanie embeddings | local |
| `emu-kb-progress-report` | `0 7 * * *` | Raport postępu KB | telegram |
| `emu-knowledge-weekly-report` | `0 12 * * 0` | Tygodniowy raport KB | telegram |
| `ERP KB FTS5 auto-rebuild` | `0 6 * * *` | Rebuild FTS5 indeksu | local |

### Briefingi & Raporty (6)

| Job | Schedule | Opis | Delivery |
|-----|----------|------|----------|
| `morning-briefing` | `0 7 * * *` | Poranny briefing | telegram |
| `evening-reminder` | `0 17 * * 1-5` | Wieczorne przypomnienie | telegram |
| `weekly-report` | `0 15 * * 5` | Tygodniowy raport (pt 15:00) | telegram |
| `weekly-planning` | `0 18 * * 0` | Planowanie tygodnia (nd 18:00) | telegram |
| `sent-feedback-daily` | `0 18 * * *` | Raport wysłanych | telegram |
| `s14-execution-monitor` | `5 14 * * 1-5` | Monitor egzekucji S14 | telegram |

### Infrastructure & Health (8)

| Job | Schedule | Opis | Delivery |
|-----|----------|------|----------|
| `db-daily-backup` | `45 4 * * *` | Backup baz danych | local |
| `pipeline-health-check` | `30 6 * * *` | Health check pipeline'ów | local |
| `proposal-store-health-check` | `35 6 * * *` | Health check proposal store | local |
| `wiki-nightly-healthcheck` | `0 0 * * *` | Health check wiki | local |
| `weekend-skill-maintenance` | `0 2 * * 6,0` | Konserwacja skilli (weekend) | local |
| `hindsight-health-check` | `17 */4 * * *` | Health check Hindsight | local |
| `hindsight-daily-logical-backup` | `20 3 * * *` | Backup Hindsight | local |
| `hermes-infra-watchdog` | `0,30 * * * *` | Watchdog infrastruktury | local |

### Proposals (4)

| Job | Schedule | Opis | Delivery |
|-----|----------|------|----------|
| `proposal-notifier` | `5-50/15 8-15 * * 1-5` | Notyfikacje propozycji | telegram |
| `emu-proposal-deep-analyzer` | `30 21 * * 1-5` | Głęboka analiza propozycji | local |
| `tech-worker-proposal-router` | `7-52/15 8-16 * * 1-5` | Router propozycji → tech-worker | local |
| `tech-worker-orchestrator-review` | `12-57/15 8-17 * * 1-5` | Review orkiestratora | local |

### ERP Vault (2)

| Job | Schedule | Opis | Delivery |
|-----|----------|------|----------|
| `erp-vault-git-pull` | `15 8-16/2 * * 1-5` | Git pull vault ERP | local |
| `comarch-optima-monitoring` | `every 10080m` | Monitor Comarch Optima (tyg.) | local |

### Tech Pipeline (1)

| Job | Schedule | Opis | Delivery |
|-----|----------|------|----------|
| `tech-pipeline-watchdog` | `0 8-17/2 * * 1-5` | Watchdog pipeline tech | local |

## Harmonogram dzienny (pn–pt)

```
04:45  DB backup
06:00  FTS5 rebuild
06:30  Pipeline health check
06:35  Proposal store health
06:45  eMU Morning Sync
07:00  Morning briefing + KB progress report
08:00  eMU return briefing
08:30  eMU Cancellation Check
────────── co 15 min ──────────
08:03–15:48  email-to-task scan
08:05–15:50  proposal notifier
08:07–16:52  tech-worker proposal router
08:10–15:10  email draft generator (co 60 min)
08:10–16:10  comment reminder
08:01–16:46  assigned task tech scan
──────────────────────────────
12:15  eMU Mid-Day Change Alert
14:05  S14 execution monitor
17:00  Evening reminder
18:00  Sent feedback daily
20:00  eMU Events Incremental Sync
21:30  eMU proposal deep analyzer
```

## Mechanizmy schedulera

### Tick Lock

Plik `.tick.lock` zapobiega równoczesnemu uruchomieniu dwóch ticków schedulera — ważne gdy Hermes działa jako gateway (systemd) i jednocześnie jest otwarta sesja CLI.

### 3-minutowy hard interrupt

Każde zadanie cron ma 3 minuty na wykonanie. Po tym czasie jest przerywane. Zapobiega to blokowaniu schedulera przez zawieszone zadania.

### no_agent mode

Dla skryptów deterministycznych (backup, health check, git pull) — `no_agent: true` oznacza, że skrypt jest całością zadania, bez wywołania LLM. Oszczędza tokeny i czas.

### Delivery modes

- `local` — cicho, zapis do `~/.hermes/cron/output/`, brak notyfikacji
- `telegram` — dostawa do Home channel na Telegram
- `origin` — dostawa do bieżącego chatu

### context_from (job chaining)

Zadania mogą być łańcuchowane — output zadania A jest wstrzykiwany jako kontekst do zadania B. Przykład: sync zbiera dane → raport je analizuje.

### Skills preloading

Każde zadanie może określić listę skilli do załadowania przed wykonaniem:
```json
"skills": ["emu-data-reading", "emu-login-session"]
```

### Model override

Każde zadanie może nadpisać model/provider:
```json
"model": "deepseek-v4-flash",
"provider": "deepseek"
```

## Statystyki

| Metryka | Wartość |
|---------|---------|
| Łączna liczba cron jobs | 40+ |
| User-facing (telegram delivery) | ~18 |
| Infrastructure (local delivery) | ~22 |
| no_agent (script-only) | ~15 |
| Najczęstszy interwał | 15 min |
| Dziennie uruchomień (pn–pt) | ~200+ |