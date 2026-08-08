# Hermes Agent w ERP — Portfolio Case Study

> Jak zbudowałem w pełni zautomatyzowany system operacyjny dla firmy wdrożeniowej ERP na bazie Hermes Agent — od obsługi poczty, przez integrację z systemem eMU, po bazę wiedzy z embeddings i automatyczne orkiestrowanie 40+ zadań cyklicznych.

**Autor:** Artur Kozłowski  
**GitHub:** [wujcio1988](https://github.com/wujcio1988)  
**Stack:** Hermes Agent (Nous Research) · WSL2 · Telegram Gateway · eMU ERP · Comarch ERP Optima · SQLite · Ollama · Mixture of Agents

---

## 📋 Spis treści

- [Opis projektu](#opis-projektu)
- [Problem biznesowy](#problem-biznesowy)
- [Architektura](#architektura)
- [Kluczowe workflowy](#kluczowe-workflowy)
- [Stack technologiczny](#stack-technologiczny)
- [Metryki i rezultaty](#metryki-i-rezultaty)
- [Dokumentacja szczegółowa](#dokumentacja-szczegółowa)
- [English summary](#english-summary)

---

## Opis projektu

System operacyjny zbudowany na **Hermes Agent** — open-source'owym frameworku AI agent od Nous Research — który automatyzuje codzienne operacje firmy wdrożeniowej ERP (Comarch ERP Optima / eMU). Agent działa jako asystent operacyjny dostępny przez Telegram, z pełnym dostępem do systemu plików, bazy danych, poczty elektronicznej i portalu eMU.

### Co robi system

| Obszar | Funkcjonalność |
|--------|---------------|
| **Poczta elektroniczna** | Automatyczne pobieranie, analiza, kategoryzacja i generowanie draftów odpowiedzi na maile od klientów — z akceptacją przez Telegram Mini App |
| **Portal eMU** | Synchronizacja wydarzeń, zadań serwisowych, komentarzy; alerty o zmianach; read-only dostęp do danych klientów |
| **Baza wiedzy** | SQLite + LLM classification + vector embeddings (nomic-embed-text) + FTS5 full-text search — automatyczna synchronizacja z eMU co 15 minut |
| **Orkiestracja** | 40+ cron jobs zarządzających synchronizacją, alertami, briefingami, backupami i health-checkami |
| **Multi-profil** | Trzy niezależne profile Hermes: orkiestrator (Telegram), tech-worker (SQL/ERP), API/docs |
| **Mixture of Agents** | MoA z presetami balanced/code/premium — dynamiczny dobór modeli LLM do typu zadania |

---

## Problem biznesowy

Firma wdrożeniowa ERP obsługuje dziesiątki klientów jednocześnie. Codziennie napływają:

- **Maile od klientów** z problemami, zapytaniami, wnioskami — każdy wymaga analizy, sprawdzenia w systemie, znalezienia rozwiązania i odpowiedzi
- **Zmiany w portalu eMU** — nowe wydarzenia, zadania, komentarze, zmiany statusów — które trzeba monitorować
- **Zapytania do bazy wiedzy** — klienci pytają o te same problemy wielokrotnie, a wiedza jest rozproszona w ticketach, dokumentacji i głowach konsultantów
- **Raporty i analizy SQL** — zapytania do Comarch ERP Optima, które wymagają znajomości schematu bazy (CDN_MIETEX)

**Ręczna obsługa tego** oznacza godziny dziennie na rutynowe czynności: czytanie maili, przeszukiwanie historii, sprawdzanie kalendarza, pisanie odpowiedzi. Czas reakcji rośnie, a wiedza nie jest systematyzowana.

---

## Architektura

```
┌─────────────────────────────────────────────────────────────────┐
│                        Telegram Gateway                          │
│                   (interfejs użytkownika)                        │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│                     Hermes Agent (WSL2)                          │
│                                                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐    │
│  │ Profile:  │  │ Profile:  │  │ Profile:  │  │  MoA Presets │    │
│  │ default   │  │ tech-    │  │ optima_   │  │ balanced     │    │
│  │ (orkiest. │  │ worker   │  │ api       │  │ code         │    │
│  │  + TG)    │  │ (SQL/ERP)│  │ (docs)    │  │ premium      │    │
│  └─────┬────┘  └─────┬────┘  └──────────┘  └──────────────┘    │
│        │              │                                           │
│  ┌─────▼──────────────▼────────────────────────────────────┐    │
│  │                    Cron Scheduler                        │    │
│  │              (40+ zautomatyzowanych jobs)                │    │
│  └─────┬──────────┬──────────┬──────────┬───────────────────┘    │
│        │          │          │          │                         │
│  ┌─────▼────┐ ┌──▼──────┐ ┌─▼────────┐ ┌▼──────────────┐        │
│  │  Email    │ │  eMU    │ │ Knowledge│ │  ERP Vault    │        │
│  │ Pipeline  │ │ Portal  │ │ Base     │ │  (SQL/Optima) │        │
│  │           │ │         │ │          │ │               │        │
│  │himalaya   │ │Playwr. │ │ SQLite   │ │ MSSQL         │        │
│  │SMTP       │ │REST API│ │ nomic    │ │ CDN_MIETEX    │        │
│  │Mini Apps  │ │        │ │ FTS5     │ │               │        │
│  └───────────┘ └────────┘ └──────────┘ └───────────────┘        │
└──────────────────────────────────────────────────────────────────┘
```

Szczegóły: [docs/architecture.md](docs/architecture.md)

---

## Kluczowe workflowy

### 1. Pipeline poczty elektronicznej

```
IMAP (himalaya)
  → Pobranie nowych maili
  → Analiza treści (LLM)
  → Kontekst: eMU kalendarz + baza wiedzy + Optima SQL
  → Generowanie draftu odpowiedzi
  → Telegram Mini App (HTML artifact)
  → Akceptacja: /draft-ok_<id> lub /draft-skip_<id>
  → Wysyłka SMTP (HTML, Reply-All, podpis firmowy)
```

- Cron: co 60 min, 8:10–15:10, pn–pt
- Mini App: responsywny HTML z motywem Telegram, przyciski decyzyjne
- State management: `pending_drafts.json` — zapobiega regeneracji zaakceptowanych draftów
- Bezpieczeństwo: agent **nigdy** nie wysyła maila samodzielnie — zawsze wymaga akceptacji

Szczegóły: [docs/email-pipeline.md](docs/email-pipeline.md) · [Przykład](examples/email-draft-flow.md)

### 2. Integracja z portalem eMU

```
eMU Portal (Playwright + REST API)
  → Logowanie sesji (zarządzanie wygasaniem)
  → Synchronizacja wydarzeń (incremental sync)
  → Odczyt zadań serwisowych i komentarzy
  → Alerty o zmianach (mid-day, cancellations)
  → Read-only dostęp do danych klientów
  → Powiązania dwukierunkowe: wydarzenia ↔ zadania
```

- 15+ dedykowanych skilli Hermes
- Incremental sync z checkpointami
- Alerty: anulowanie wydarzeń, zmiany statusu, nowe komentarze
- Select2 dropdown automation przez jQuery

Szczegóły: [docs/emu-workflow.md](docs/emu-workflow.md) · [Przykład](examples/emu-event-sync.md)

### 3. Baza wiedzy

```
eMU Portal
  → Pełny sync (emu_kb_full_sync.py)
  → LLM classification (gemma4:31b-cloud / DeepSeek)
  → Vector embeddings (nomic-embed-text, 768D)
  → SQLite store + FTS5 index
  → Query API (emu_kb_api.py)
  → Telegram: zapytania natural-language → SQL → odpowiedź
```

- Cron: pełny sync co 15 min, embeddings co 3h
- Embedding model: `nomic-embed-text` (768 wymiarów)
- Quality LLM: `gemma4:31b-cloud` (Ollama Cloud)
- Backup: codzienny dump SQLite

Szczagóły: [docs/knowledge-base.md](docs/knowledge-base.md) · [Przykład](examples/kb-query.md)

### 4. Orkiestracja cron

40+ zautomatyzowanych zadań pogrupowanych w kategorie:

| Kategoria | Liczba | Przykłady |
|-----------|--------|-----------|
| eMU sync & monitoring | 14 | Events sync, cancellation check, mid-day alert, comment scan |
| Email pipeline | 4 | Draft generator, email alert, email-to-task scan, sent feedback |
| Knowledge base | 5 | Full sync, embeddings, progress report, weekly report, FTS5 rebuild |
| Briefingi & raporty | 6 | Morning briefing, evening reminder, weekly report, weekly planning |
| Infrastructure | 8 | DB backup, health checks, pipeline watchdog, hindsight backup |
| Proposals | 4 | Notifier, deep analyzer, store health, router |
| ERP vault | 2 | Git pull, Comarch monitoring |

Szczegóły: [docs/cron-orchestration.md](docs/cron-orchestration.md)

---

## Stack technologiczny

| Warstwa | Technologia |
|---------|------------|
| **AI Agent** | Hermes Agent (Nous Research) — open-source, Python |
| **LLM Orchestration** | Mixture of Agents (MoA) — DeepSeek, Kimi, Qwen, GLM, Grok |
| **Runtime** | WSL2 (Ubuntu) na Windows |
| **Gateway** | Telegram Bot API |
| **Email** | himalaya CLI (IMAP/SMTP), MIME HTML |
| **eMU Portal** | Playwright (browser automation), REST API |
| **ERP** | Microsoft SQL Server (MSSQL), sqlcmd z WSL |
| **Baza wiedzy** | SQLite, FTS5, nomic-embed-text (Ollama) |
| **Memory** | Hindsight (vector memory), built-in persistent memory |
| **Mini Apps** | Telegram Web Apps (HTML artifacts) |
| **MCP** | Windows MCP (desktop automation), native MCP client |
| **Scheduling** | Hermes Cron (cron expressions + intervals) |
| **Profiles** | 3 niezależne instancje Hermes z izolowanym state |

Szczegóły: [docs/tech-stack.md](docs/tech-stack.md)

---

## Metryki i rezultaty

| Metryka | Wartość |
|---------|---------|
| Zautomatyzowanych cron jobs | 40+ |
| Dedykowanych skilli Hermes | 60+ (15+ eMU, 4+ ERP, 2+ email, pozostałe devops/research) |
| Profilów Hermes | 3 (default, tech-worker, optima_api) |
| Częstotliwość sync bazy wiedzy | co 15 minut |
| Częstotliwość sync eMU | co 15 minut (incremental) + poranny + wieczorny |
| Pipeline email | co 60 min (8–15, pn–pt) |
| Modele LLM w MoA | 5+ (DeepSeek, Kimi, Qwen, GLM, Grok) |
| Embedding dimensions | 768 (nomic-embed-text) |
| Platforma dostępu | Telegram (24/7 z telefonu) |

---

## Dokumentacja szczegółowa

- [Architektura systemu](docs/architecture.md)
- [Pipeline poczty elektronicznej](docs/email-pipeline.md)
- [Integracja z eMU](docs/emu-workflow.md)
- [Baza wiedzy](docs/knowledge-base.md)
- [Orkiestracja cron](docs/cron-orchestration.md)
- [Stack technologiczny](docs/tech-stack.md)

### Przykłady przepływów

- [Flow draftu maila](examples/email-draft-flow.md)
- [Synchronizacja wydarzeń eMU](examples/emu-event-sync.md)
- [Zapytanie do bazy wiedzy](examples/kb-query.md)

---

## English Summary

This portfolio showcases a fully automated operational system built on **Hermes Agent** (by Nous Research) for an ERP implementation company. The system automates:

1. **Email handling** — IMAP fetch → LLM analysis → draft generation → Telegram Mini App approval → SMTP send
2. **eMU portal integration** — event/task sync, comment monitoring, cancellation alerts, read-only customer data access via Playwright + REST API
3. **Knowledge base** — SQLite + LLM classification + vector embeddings (nomic-embed-text, 768D) + FTS5 full-text search, synced every 15 minutes
4. **Cron orchestration** — 40+ scheduled jobs managing syncs, alerts, briefings, backups, and health checks
5. **Multi-profile architecture** — 3 isolated Hermes instances (orchestrator, tech-worker, API/docs)
6. **Mixture of Agents** — dynamic LLM selection across 5+ models (DeepSeek, Kimi, Qwen, GLM, Grok)

**Tech stack:** Hermes Agent · WSL2 · Telegram Gateway · SQLite · Ollama · Playwright · MSSQL · himalaya CLI · MCP

---

## Licencja

MIT — dokumentacja tego repo może być używana jako referencja i inspiracja.  
Hermes Agent: [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) (MIT)

## O autorze

**Artur Kozłowski** — konsultant ERP (Comarch ERP Optima / eMU), automatyzujący codzienne operacje przez AI agents.  
GitHub: [wujcio1988](https://github.com/wujcio1988)