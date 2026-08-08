# Stack technologiczny

## Przegląd

System zbudowany jest na Hermes Agent — open-source'owym frameworku AI agent od Nous Research. Działa na WSL2 (Ubuntu na Windows), komunikuje się przez Telegram Gateway i integruje się z wieloma systemami zewnętrznymi.

## Warstwy technologiczne

### 1. AI Agent Framework

| Komponent | Technologia | Wersja/Status |
|-----------|------------|---------------|
| **Agent framework** | Hermes Agent (Nous Research) | Open-source, MIT |
| **Język** | Python 3.11+ | |
| **Runtime** | WSL2 (Ubuntu) na Windows | |
| **Gateway** | Telegram Bot API | systemd service |
| **Source** | [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | |

### 2. LLM Orchestration (Mixture of Agents)

**MoA (Mixture of Agents)** — dynamiczne dobieranie modeli LLM do typu zadania:

| Preset | Modele | Rola |
|--------|--------|------|
| `balanced` | DeepSeek-v4-flash + Kimi + Qwen → GLM-5.2 | Codzienne zadania (default) |
| `code` | DeepSeek-v4-pro + Kimi-k2.7-code + GLM → Kimi-k2.6 | SQL, kod, eMU |
| `premium` | DeepSeek-v4-pro + Kimi + Qwen → Grok-4.5 | Audyt, planowanie strategiczne (VPN USA) |
| `premium_safe` | DeepSeek-v4-pro + Kimi + Qwen → GLM-5.2 | Premium bez VPN |

**Providerzy:**
- DeepSeek (API key)
- OpenCode Go (Kimi, GLM, Qwen, DeepSeek, MiniMax, Grok)
- Ollama Cloud (GLM, DeepSeek, Kimi)
- GitHub Copilot (GPT-5, Claude, Gemini)
- xAI / Grok (API key, VPN)

**Zasada:** Main sesji nie spala premium 24/7 — premium tylko do hard zadań.

### 3. Profile Hermes

| Profil | Rola | Model domyślny | Workdir |
|--------|------|----------------|---------|
| `default` | Orkiestracja, Telegram, crony, email, eMU | MoA balanced | `~/.hermes/` |
| `tech-worker` | SQL/ERP/Produkcja GUI (Windows MCP) | DeepSeek-v4-pro | ERP vault |
| `optima_api` | Optima API/docs | GLM-5.2 | Optima docs |

Profile komunikują się przez **Kanban board** (SQLite) — orkiestrator deleguje, tech-worker wykonuje.

### 4. Email

| Komponent | Technologia |
|-----------|------------|
| **IMAP/SMTP client** | [himalaya](https://github.com/pimalaya/himalaya) CLI (Rust) |
| **Konfiguracja** | `~/.config/himalaya/config.toml` |
| **Hasło SMTP** | `~/.config/himalaya/.cti-password` (secure) |
| **Format** | MIME HTML (`MIMEText(..., "html")`) |
| **Reply-All** | `In-Reply-To` + `References` + CC/To |
| **Podpis** | `~/.config/himalaya/signature.txt` |

### 5. eMU Portal

| Komponent | Technologia |
|-----------|------------|
| **Browser automation** | Playwright (Python) |
| **API** | REST (eMU internal API) |
| **Dropdowns** | Select2 automation via jQuery injection |
| **Session** | Cookie/token management, auto re-login |
| **Credentials** | `dotenv_values()` z `~/.hermes/.env.emu` |
| **Navigation** | Direct URLs (bypass UI clicks) |

### 6. ERP / Database

| Komponent | Technologia |
|-----------|------------|
| **Database** | Microsoft SQL Server (MSSQL) |
| **Dostęp z WSL** | sqlcmd (Windows host, port 56491) |
| **Schema** | CDN_MIETEX (główna), CDN_BACT, CDN_KOMP |
| **Test DB** | localhost:56491 (zapis CDN_MIETEX/CDN_int, read-only CDN_BACT/CDN_KOMP) |
| **ERP vault** | Git repo (local) — SQL patterns, examples |

### 7. Knowledge Base

| Komponent | Technologia |
|-----------|------------|
| **Storage** | SQLite |
| **Full-text search** | FTS5 (SQLite extension) |
| **Embeddings** | nomic-embed-text (768 wymiarów) |
| **Embedding runtime** | Ollama (Cloud lub Local) |
| **LLM classification** | gemma4:31b-cloud (Ollama Cloud) / DeepSeek |
| **Sync** | Python scripts (emu_kb_*.py) |
| **Query** | Natural language → SQL + vector + FTS5 hybrid |

### 8. Memory

| Komponent | Technologia |
|-----------|------------|
| **Built-in memory** | Hermes persistent memory (JSON) |
| **Vector memory** | Hindsight (Docker, PostgreSQL + pgvector) |
| **User profile** | Hermes user profile (preferences, environment) |
| **Session search** | FTS5 over SQLite session store |
| **Activity log** | Daily markdown files (`~/.hermes/logs/activity/`) |

### 9. Mini Apps & Artifacts

| Komponent | Technologia |
|-----------|------------|
| **Artifact server** | HTTP server (WSL :9877) |
| **Exposure** | Windows Tailscale Serve (nie bezpośrednio) |
| **Format** | HTML (responsywny, motyw Telegram) |
| **Delivery** | Telegram Web App (web_app button) |
| **Generator** | `generate-draft-html.py` (JSON → HTML) |

### 10. MCP (Model Context Protocol)

| Komponent | Technologia |
|-----------|------------|
| **Windows MCP** | Desktop automation (Windows host) |
| **Native MCP client** | Hermes built-in (config.yaml) |
| **mcporter** | CLI bridge dla ad-hoc MCP servers |
| **MSSQL MCP** | Opcjonalny (preferowany sqlcmd) |

### 11. Infrastructure

| Komponent | Technologia |
|-----------|------------|
| **OS** | WSL2 (Ubuntu) na Windows 11 |
| **Process manager** | systemd (user service) |
| **Gateway** | `hermes-gateway.service` (systemd) |
| **Backup** | SQLite dump (cron, daily 04:45) |
| **Health monitoring** | `hermes-infra-watchdog` (co 30 min) |
| **Skill maintenance** | Curator (weekend cron) |
| **Tailscale** | VPN dla remote access (Serve + WSL) |

## Diagram relacji

```
                    ┌─────────────┐
                    │  Telegram   │
                    │  (user UI)  │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │   Hermes    │
                    │   Agent     │
                    │   (WSL2)    │
                    └──┬──┬──┬──┬─┘
                       │  │  │  │
          ┌────────────┘  │  │  └────────────┐
          │               │  │               │
    ┌─────▼─────┐  ┌─────▼──▼──┐  ┌─────────▼──┐
    │  MoA Hub  │  │  Cron     │  │  Profiles  │
    │ (5+ LLMs) │  │  (40+ jobs)│  │ (3 izol.)  │
    └───────────┘  └─────┬─────┘  └────────────┘
                        │
          ┌─────────────┼─────────────┐
          │             │             │
    ┌─────▼─────┐ ┌────▼─────┐ ┌────▼──────┐
    │  Email    │ │  eMU     │ │  KB       │
    │  Pipeline │ │  Portal  │ │  (SQLite) │
    │           │ │          │ │           │
    │ himalaya  │ │Playwright│ │ nomic-emb │
    │ SMTP      │ │ REST API │ │ FTS5      │
    │ Mini Apps │ │ Select2  │ │ LLM class │
    └───────────┘ └──────────┘ └───────────┘
                        │
                   ┌────▼─────┐
                   │  MSSQL   │
                   │  (ERP)   │
                   │ sqlcmd   │
                   └──────────┘
```

## Dlaczego ten stack?

| Wybór | Uzasadnienie |
|-------|-------------|
| **Hermes Agent** | Open-source, provider-agnostic, skills system, multi-platform gateway |
| **WSL2** | Dostęp do Linux tools + Windows apps (ERP, MSSQL) jednocześnie |
| **Telegram** | Dostęp 24/7 z telefonu, Mini Apps, quick commands, voice |
| **MoA** | Najlepsze modele z każdego provideru w jednym pipeline |
| **SQLite** | Lekki, niezawodny, FTS5, zero konfiguracji |
| **Ollama** | Lokalne embeddings (nomic-embed-text), Cloud fallback |
| **Playwright** | Jedyny sposób na automatyzację eMU (Select2, JS-heavy) |
| **himalaya** | Terminal-first, IMAP/SMTP, skryptowalny |
| **MCP** | Standard dla integracji z Windows desktop |