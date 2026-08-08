# Architektura systemu

## Przegląd

System składa się z jednej instancji Hermes Agent działającej na WSL2, komunikującej się z użytkownikiem przez Telegram Gateway. Hermes orkiestruje 40+ zadań cyklicznych (cron), integruje się z portalem eMU (Playwright + REST API), obsługuje pocztę (himalaya CLI), zarządza bazą wiedzy (SQLite + embeddings) i łączy się z Microsoft SQL Server (Comarch ERP Optima).

## Diagram architektury

```
┌─────────────────────────────────────────────────────────────────────┐
│                         TELEGRAM (Mobile/Desktop)                    │
│                                                                      │
│  ┌──────────┐  ┌──────────────┐  ┌─────────────┐  ┌──────────────┐  │
│  │ Chat DM   │  │ Mini Apps    │  │ Quick Cmds  │  │ Topics      │  │
│  │ (natural  │  │ (HTML draft  │  │ (/draft-ok_│  │ (thread per │  │
│  │  language)│  │  artifacts)  │  │  <id>)      │  │  session)   │  │
│  └─────┬─────┘  └──────┬───────┘  └──────┬──────┘  └─────────────┘  │
└────────┼───────────────┼─────────────────┼──────────────────────────┘
         │               │                 │
         └───────────────┼─────────────────┘
                         │  Telegram Bot API
┌────────────────────────┼─────────────────────────────────────────────┐
│                        ▼                                             │
│              ┌─────────────────┐                                    │
│              │  Hermes Gateway │  ← nasłuchuje wiadomości TG         │
│              │  (systemd svc)  │                                    │
│              └────────┬────────┘                                    │
│                       │                                             │
│              ┌────────▼────────┐                                    │
│              │  Hermes Agent   │                                    │
│              │  (Python, WSL2) │                                    │
│              │                 │                                    │
│              │  ┌───────────┐  │                                    │
│              │  │ MoA Hub   │  │  ← Mixture of Agents               │
│              │  │ balanced  │  │    (DeepSeek + Kimi + Qwen → GLM)  │
│              │  │ code      │  │                                    │
│              │  │ premium   │  │                                    │
│              │  └───────────┘  │                                    │
│              │                 │                                    │
│              │  ┌───────────┐  │     ┌───────────┐                 │
│              │  │ Profile:  │  │     │ Profile:  │                 │
│              │  │ default   │──┼────►│tech-worker│                 │
│              │  │ (orkiest.)│  │     │(SQL/ERP)  │                 │
│              │  └───────────┘  │     └───────────┘                 │
│              │       │         │          │                          │
│              │  ┌───────────┐  │     ┌───────────┐                 │
│              │  │ Profile:  │  │     │  Cron     │                 │
│              │  │ optima_api│  │     │ Scheduler │                 │
│              │  └───────────┘  │     │ (40+ jobs)│                 │
│              └─────────────────┘     └─────┬─────┘                 │
│                                            │                        │
│  ┌──────────────────┬──────────────────────┼──────────────────┐    │
│  │                  │                      │                  │    │
│  ▼                  ▼                      ▼                  ▼    │
│┌─────────┐  ┌──────────────┐  ┌──────────────────┐  ┌──────────┐  │
││ Email   │  │ eMU Portal   │  │ Knowledge Base   │  │ ERP SQL  │  │
││ Pipeline│  │              │  │                  │  │          │  │
││         │  │ Playwright   │  │ SQLite           │  │ MSSQL    │  │
││himalaya │  │ REST API     │  │ nomic-embed      │  │sqlcmd    │  │
││IMAP/SMTP│  │ Select2 auto │  │ FTS5             │  │CDN_MIETEX│  │
││Mini Apps│  │ Session mgmt │  │ LLM classify     │  │          │  │
│└─────────┘  └──────────────┘  └──────────────────┘  └──────────┘  │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                    Infrastruktura                            │  │
│  │  Hindsight (vector memory) · DB backup · Health checks      │  │
│  │  ERP vault (git) · Artifact server (WSL:9877)               │  │
│  └──────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

## Warstwy systemu

### 1. Warstwa dostępu (Telegram Gateway)

Użytkownik komunikuje się z systemem wyłącznie przez Telegram. To zapewnia:

- **Dostęp 24/7 z telefonu** — żadnego SSH, terminala, ani VPN
- **Mini Apps** — HTML artifacts renderowane w Telegram Web App (drafty maili, raporty)
- **Quick commands** — komendy z podkreślnikiem (`/draft-ok_<msg_id>`, `/emuack_<id>`)
- **Topics** — osobne wątki Telegram dla różnych sesji/tematów
- **Voice** — transkrypcja wiadomości głosowych (faster-whisper)

### 2. Warstwa agenta (Hermes Agent)

Centralny komponent — Python process na WSL2:

- **MoA (Mixture of Agents)** — dynamiczne dobieranie modeli LLM:
  - `balanced` — DeepSeek-flash + Kimi + Qwen → GLM (codzienne zadania)
  - `code` — DeepSeek-pro + Kimi-code + GLM → Kimi (SQL, kod, eMU)
  - `premium` — DeepSeek-pro + Kimi + Qwen → Grok (audyt, planowanie strategiczne)
- **Skills** — 60+ procedur zapisanych jako pliki YAML+MD, ładowane kontekstowo
- **Memory** — persistent cross-session (built-in + Hindsight vector memory)
- **Delegation** — subagenty dla zadań równoległych (SQL, GUS, analizy)

### 3. Warstwa profili

Trzy niezależne instancje Hermes z izolowanym state:

| Profil | Rola | Model | State |
|--------|------|-------|-------|
| `default` | Orkiestracja, Telegram, crony, email, eMU | MoA balanced/premium | `~/.hermes/` |
| `tech-worker` | SQL/ERP/Produkcja GUI (Windows MCP) | DeepSeek-v4-pro | `~/.hermes/profiles/tech-worker/` |
| `optima_api` | Optima API/docs | GLM-5.2 | `~/.hermes/profiles/optima_api/` |

Profile komunikują się przez **Kanban board** (SQLite) — orkiestrator deleguje zadania, tech-worker wykonuje.

### 4. Warstwa integracji

| Integracja | Technologia | Kierunek |
|------------|-------------|----------|
| Email | himalaya CLI (IMAP/SMTP) | Bidirectional |
| eMU Portal | Playwright + REST API | Read + Write (z approval) |
| ERP Optima | MSSQL via sqlcmd (WSL→Windows) | Read-only |
| Knowledge Base | SQLite + Python scripts | Bidirectional |
| Windows Desktop | Windows MCP (computer_use) | Automation |
| Artifact Server | HTTP server (WSL:9877) | Telegram Mini Apps |

### 5. Warstwa orkiestracji (Cron)

40+ zadań cyklicznych zarządzanych przez Hermes Cron Scheduler:

- **Cron expressions** — standardowe (`0 7 * * *`) i interwały (`every 15m`)
- **Per-job knobs** — skills, model override, script pre-run, delivery target
- **Delivery** — `local` (cicho, logi), `telegram` (user-facing)
- **no_agent** — dla skryptów deterministycznych (nie wymaga LLM)
- **3-minute hard interrupt** — żadne zadanie nie blokuje schedulera

## Przepływ danych

```
Email (IMAP) ──► Hermes Cron ──► LLM Analysis ──► eMU Lookup ──► KB Query
                                                                      │
                                                                      ▼
                                                              Draft Generation
                                                                      │
                                                                      ▼
                                                              Telegram Mini App
                                                                      │
                                                          ┌───────────┤
                                                          ▼           ▼
                                                    /draft-ok_   /draft-skip_
                                                          │
                                                          ▼
                                                    SMTP Send
```

## Bezpieczeństwo

| Zasada | Implementacja |
|--------|---------------|
| Read-only default | eMU: zero write bez explicit zgody w sesji |
| Secret isolation | API keys w `.env`, hasła w `dotenv_values()`, nigdy w terminalu |
| Draft approval | Agent nigdy nie wysyła maila samodzielnie |
| Data isolation | Baza wiedzy eMU = prywatna, ERP KB = publiczna dokumentacja |
| Credential pools | Rotacja kluczy API, exhaustion detection |
| Command approval | `manual` mode — prompt przed destruktywnymi komendami |