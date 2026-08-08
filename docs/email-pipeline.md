# Pipeline poczty elektronicznej

## Przegląd

System automatyzuje obsługę poczty elektronicznej od klientów ERP — od pobrania maila przez IMAP, przez analizę treści i kontekstową generację draftu odpowiedzi, po akceptację przez Telegram Mini App i wysyłkę SMTP.

## Architektura pipeline

```
┌──────────────────────────────────────────────────────────────────┐
│                        EMAIL PIPELINE                            │
│                                                                  │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐  │
│  │  IMAP    │───►│ Analiza  │───►│ Kontekst │───►│ Draft    │  │
│  │  Fetch   │    │ LLM      │    │ Lookup   │    │ Generate │  │
│  └──────────┘    └──────────┘    └──────────┘    └────┬─────┘  │
│                                                      │         │
│  ┌──────────┐    ┌──────────┐              ┌──────────▼─────┐  │
│  │  SMTP    │◄──│  Send    │◄──┌──────────┤  Mini App      │  │
│  │  Send    │    │ Command │   │Accept/Skip│  (HTML artifact)│  │
│  └──────────┘    └──────────┘   └──────────┘  └───────────────┘  │
│                                                                  │
│  State: pending_drafts.json (msg_id → status)                    │
└──────────────────────────────────────────────────────────────────┘
```

## Komponenty

### 1. Pobieranie maili (IMAP)

**Narzędzie:** `himalaya` — CLI email client (IMAP/SMTP)

**Proces:**
- Cron pobiera nowe maile z INBOX co 60 minut (8:10–15:10, pn–pt)
- Sprawdza również Sent — czy użytkownik już odpowiedział (OTWARTE vs ZAMKNIĘTE)
- Pomija maile już przetworzone (checkpoint w `pending_drafts.json`)
- Współdzielony moduł `email_fetcher.py` — `run_himalaya()`, `fetch_inbox()`, `fetch_sent_replied()`

**Bezpieczeństwo:**
- `strict=True` — puste wyniki, timeout, malformed JSON → `HimalayaError`
- Poprawne `[]` = legalny pusty sukces (nie błąd)

### 2. Analiza treści (LLM)

Agent Hermes analizuje treść maila używając MoA (Mixture of Agents):

- **Kategoryzacja** — typ zgłoszenia (problem, pytanie, wniosek, faktura)
- **Identyfikacja klienta** — fingerprint z treści maila (stopka, NIP, nazwa firmy)
- **Pilność** — czy wymaga natychmiastowej reakcji
- **Kontekst** — czy problem był już zgłaszany (historia w bazie wiedzy)

### 3. Lookup kontekstowy

Przed generacją draftu, system sprawdza:

| Źródło | Cel | Technologia |
|--------|-----|-------------|
| **eMU kalendarz** | Czy Artur jest dostępny? Terminy spotkań | `emu_live_availability.py` (Playwright) |
| **Baza wiedzy** | Czy ten problem już był rozwiązany? | SQLite + FTS5 + embeddings |
| **ERP Optima** | Dane klienta, konfiguracja | MSSQL (sqlcmd z WSL) |
| **Historia maili** | Czy już odpowiedziano? | Sent folder (himalaya) |

### 4. Generowanie draftu

Agent generuje profesjonalny draft odpowiedzi:

- **Format HTML** — `MIMEText(..., "html")` z podpisem firmowym
- **Reply-All** — `In-Reply-To` + `References` + CC/To nagłówki
- **Podpis** — z `~/.config/himalaya/signature.txt`
- **Język** — polski (dopasowany do języka maila oryginalnego)

### 5. Telegram Mini App (HTML Artifact)

Draft jest prezentowany jako **interaktywny HTML artifact** w Telegram Mini App:

```
┌─────────────────────────────────────┐
│  📧 Draft odpowiedzi                │
│                                     │
│  Od: klient@example.com             │
│  Temat: Problem z fakturą           │
│                                     │
│  ┌─────────────────────────────────┐│
│  │ Szanowny Kliencie,              ││
│  │                                 ││
│  │ W odpowiedzi na Pana wiadomość  ││
│  │ ...                             ││
│  │                                 ││
│  │ Pozdrawiam,                     ││
│  │ Artur Kozłowski                 ││
│  └─────────────────────────────────┘│
│                                     │
│  [✅ Wyślij]  [❌ Odrzuć]           │
└─────────────────────────────────────┘
```

**Implementacja:**
- `generate-draft-html.py` — czyta JSON ze stdin, produkuje responsywny HTML z motywem TG
- `send-draft-artifact.sh` — wysyła jako Mini App z `web_app` button + decyzyjne komendy
- Artifact server: WSL `:9877`, wystawiony przez Windows Tailscale Serve

### 6. Akceptacja i wysyłka

**Komendy Telegram:**
- `/draft-ok_<msg_id>` — akceptuje draft, wysyła maila przez SMTP
- `/draft-skip_<msg_id>` — odrzuca draft

**Wysyłka SMTP:**
- `draft_cmd.py` v2 — handler komend Telegram
- Format `formataddr()` + `MIMEText("html")`
- Hasło SMTP z `~/.config/himalaya/.cti-password` (secure, nie w env)
- Po wysłaniu: status → `sent` w `pending_drafts.json`

### 7. State Management

**Problem rozwiązany:** Cron generował draft → użytkownik akceptował → cron przy następnym uruchomieniu generował ten sam draft ponownie.

**Rozwiązanie:** `pending_drafts.json` z `msg_id` jako kluczem:

```json
{
  "<msg_id>": {
    "status": "pending|sent|rejected|expired",
    "generated_at": "2026-08-08T10:10:00",
    "expires_at": "2026-08-08T16:00:00"
  }
}
```

- `draft_state.json` = symlink → `~/.hermes/state/draft_state.json` (kanoniczna ścieżka)
- `_is_expired()` liczy czas przy wywołaniu, nie przy imporcie
- Checkpoint lifecycle: udany `print(result)` → `draft_state` → `draft_generated` → `_write_checkpoint(now)`

## Cron jobs

| Job | Schedule | Opis |
|-----|----------|------|
| `email-draft-generator` | `10 8-15 * * 1-5` | Generowanie draftów (co godzinę, 8–15, pn–pt) |
| `mailops-email-alert` | `5 7-16 * * 1-5` | Alerty o nowych mailach |
| `email-to-task-scan` | `3-48/15 8-15 * * 1-5` | Skanowanie maili → propozycje zadań eMU |
| `sent-feedback-daily` | `0 18 * * *` | Codzienny raport wysłanych odpowiedzi |

## Skrypty

| Skrypt | Funkcja |
|--------|---------|
| `email_draft.py` | Główny pipeline — pobiera, analizuje, generuje draft |
| `email_fetcher.py` | Współdzielony moduł pobierania maili |
| `draft_manager.py` | Zarządzanie stanem draftów |
| `draft_cmd.py` | Handler komend Telegram (/draft-ok_, /draft-skip_) |
| `emu_live_availability.py` | Read-only odczyt dostępności w kalendarzu eMU |
| `generate-draft-html.py` | Generator HTML artefaktów |
| `send-draft-artifact.sh` | Wysyłka draft jako Mini App |

## Bezpieczeństwo

- Agent **nigdy** nie wysyła maila samodzielnie — zawsze wymaga akceptacji przez Telegram
- Hasła SMTP w secure storage, nie w zmiennych środowiskowych
- `strict=True` na wszystkich fetchach — błędy nie są ignorowane
- Import `email_draft.py` wolny od side-effectów — zero live calls przy imporcie