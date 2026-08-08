# Przykład: Synchronizacja wydarzeń eMU

## Scenariusz

Klient anuluje spotkanie w portalu eMU. System wykrywa zmianę statusu, wysyła alert na Telegram i aktualizuje lokalny cache.

## Krok po kroku

### 1. Wydarzenie istnieje w eMU

```
Wydarzenie #181087
  Tytuł: Spotkanie z klientem — wdrożenie BI
  Data: 2026-08-12 08:00-11:00
  Status: 42 (Spotkanie potwierdzone)
  Uczestnicy: Artur Kozłowski, Krzysztof Szczot
```

### 2. Klient anuluje spotkanie w eMU Portal

Status zmienia się z 42 → 39 (Odwołane).

### 3. Cron wykrywa zmianę

```
Cron: eMU Cancellation Check (30 8 * * 1-5)
  → emu_events_incremental_sync.py
  → Checkpoint: last_sync = 2026-08-08T06:45:00
  → Fetch: /events?modified_since=2026-08-08T06:45:00
  → Znaleziono zmianę: event #181087, status 42 → 39
```

### 4. Alert na Telegram

```
┌──────────────────────────────────────┐
│  ⚠️ ANULOWANE WYDARZENIE              │
│                                      │
│  Wydarzenie: #181087                 │
│  Tytuł: Spotkanie z klientem — BI    │
│  Data: 2026-08-12 08:00-11:00        │
│  Status: 42 → 39 (Odwołane)           │
│  Uczestnicy: Artur K., Krzysztof S.  │
│                                      │
│  Zmiana wykryta: 2026-08-08 08:30    │
└──────────────────────────────────────┘
```

### 5. Aktualizacja lokalnego cache

```sql
UPDATE emu_events
SET status = 39,
    modified_at = '2026-08-08T08:30:00'
WHERE event_id = 181087;
```

### 6. Reakcja orkiestratora

Agent analizuje konsekwencje:

- Czy są inne wydarzenia powiązane? (event-task relations)
- Czy trzeba powiadomić uczestników?
- Czy zwolniony termin można wykorzystać dla innych zadań?

```
Agent: Wydarzenie #181087 zostało anulowane.
  → Powiązane zadania: brak
  → Uczestnicy: Artur (Ty), Krzysztof Szczot
  → Zwolniony termin: 2026-08-12 08:00-11:00
  → Sugestia: Przenieść inne spotkania z listy oczekujących?
```

## Cron jobs zaangażowane

| Job | Kiedy | Rola w tym flow |
|-----|-------|-----------------|
| `eMU Events Morning Sync` | 6:45 pn–pt | Pobiera aktualny stan wydarzeń |
| `eMU Cancellation Check` | 8:30 pn–pt | Wykrywa anulowane wydarzenia |
| `eMU Mid-Day Change Alert` | 12:15 pn–pt | Wykrywa zmiany w ciągu dnia |
| `eMU Events Incremental Sync` | 20:00 | Pełny sync końca dnia |

## Incremental Sync — mechanizm

```
┌─────────────────────────────────────────────┐
│  Checkpoint: last_sync_timestamp             │
│  (zapisany w bazie SQLite)                   │
│                                              │
│  1. Read checkpoint                          │
│  2. Fetch: /events?modified_since=<checkpoint>│
│  3. For each changed event:                  │
│     a. Compare with local cache              │
│     b. Detect status changes                 │
│     c. Emit alert if needed                  │
│     d. Update local cache                    │
│  4. Advance checkpoint to max(modified_at)   │
│  5. Commit                                   │
└─────────────────────────────────────────────┘
```

**Uwaga:** `--offset 0` resetuje checkpoint — używane tylko przy full resync.

## Statusy eMU

| Kod | Status | Reakcja systemu |
|-----|--------|-----------------|
| 35 | Przyjęte | Log, brak alertu |
| 34 | W realizacji | Log, brak alertu |
| 42 | Spotkanie potwierdzone | Log, brak alertu |
| 37 | Zakończone | Log, aktualizacja cache |
| 39 | Odwołane | **Alert Telegram** |