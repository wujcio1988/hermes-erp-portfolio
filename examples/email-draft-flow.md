# Przykład: Flow draftu maila

## Scenariusz

Klient pisze maila o problemie z fakturą w Comarch ERP Optima. System automatycznie pobiera maila, analizuje treść, sprawdza kontekst w eMU i bazie wiedzy, generuje draft odpowiedzi i prezentuje go przez Telegram Mini App.

## Krok po kroku

### 1. Mail przychodzi (IMAP)

```
Od: klient@example-firma.pl
Do: serwis@cti.pl
Temat: Problem z fakturą sprzedaży - błąd przy księgowaniu
Treść: Dzień dobry, przy próbie zaksięgowania faktury sprzedaży
w Optima pojawia się błąd "Nie można połączyć z bazą danych".
Proszę o pilną pomoc.
```

### 2. Cron pobiera maila (8:10, pn–pt)

```
Cron: email-draft-generator (10 8-15 * * 1-5)
  → himalaya fetch INBOX (strict=True)
  → Sprawdzenie Sent: czy już odpowiedziano? (Nie)
  → Sprawdzenie pending_drafts.json: czy już przetworzono? (Nie)
  → Przekazanie do analizy LLM
```

### 3. Analiza LLM (MoA balanced)

Agent analizuje treść używając Mixture of Agents:

```
Analiza:
  - Typ: Problem (błąd techniczny)
  - Pilność: Wysoka (błąd blokuje pracę)
  - Klient: Example Firma Sp. z o.o. (fingerprint z stopki)
  - Produkt: Comarch ERP Optima — Faktury sprzedaży
  - Kategoria: Baza danych / połączenie
```

### 4. Lookup kontekstowy

System sprawdza trzy źródła jednocześnie:

```
eMU kalendarz:
  → emu_live_availability.py (Playwright)
  → Artur dostępny: jutro 10:00-12:00
  → Status: 42 (Spotkanie potwierdzone) z klientem X

Baza wiedzy:
  → FTS5 search: "faktura sprzedaży błąd baza danych"
  → Vector search: nomic-embed-text (768D, cosine similarity)
  → Znaleziono 3 podobne zgłoszenia:
    1. [KB-234] Błąd połączenia z bazą — rozwiązanie: restart usługi SQL
    2. [KB-189] Faktura sprzedaży — problem z uprawnieniami
    3. [KB-412] Konfiguracja connection string w Optima

ERP Optima (MSSQL):
  → SELECT konfiguracja_bazy FROM CDN_MIETEX...
  → Klient: konfiguracja standardowa, wersja 2025.2
```

### 5. Generowanie draftu

Agent generuje profesjonalny draft:

```html
<html>
<body>
<p>Szanowny Kliencie,</p>

<p>Dziękujemy za zgłoszenie. Na podstawie opisu problemu
z przykrością informujemy, że błąd "Nie można połączyć z bazą danych"
wskazuje na problem z połączeniem z serwerem SQL.</p>

<p><b>Proponowane rozwiązanie:</b></p>
<ol>
  <li>Restart usługi SQL Server na serwerze</li>
  <li>Sprawdzenie connection string w konfiguracji Optima</li>
  <li>Weryfikacja uprawnień konta bazy danych</li>
</ol>

<p>Jesteśmy w kontakcie — w razie potrzeby zdalnej pomocy,
proponujemy sesję jutro w godzinach 10:00-12:00.</p>

<p>Pozdrawiam,<br>
Artur Kozłowski<br>
CTI — Comarch ERP Optima</p>
</body>
</html>
```

### 6. Telegram Mini App

Draft jest prezentowany jako interaktywny HTML artifact:

```
┌─────────────────────────────────────┐
│  📧 Draft odpowiedzi                │
│                                     │
│  Od: klient@example-firma.pl        │
│  Temat: Problem z fakturą...        │
│                                     │
│  ┌─────────────────────────────────┐│
│  │ Szanowny Kliencie,             ││
│  │                                ││
│  │ Dziękujemy za zgłoszenie...    ││
│  │                                ││
│  │ Propozycja: restart SQL...     ││
│  │                                ││
│  │ Pozdrawiam,                    ││
│  │ Artur Kozłowski                ││
│  └─────────────────────────────────┘│
│                                     │
│  [✅ Wyślij]  [❌ Odrzuć]           │
│                                     │
│  /draft-ok_12345                    │
│  /draft-skip_12345                  │
└─────────────────────────────────────┘
```

### 7. Akceptacja i wysyłka

Użytkownik klika **[✅ Wyślij]** → komenda `/draft-ok_12345`:

```
draft_cmd.py:
  → Wczytaj draft z pending_drafts.json (msg_id=12345)
  → MIMEText("html") + formataddr() + Reply-All headers
  → SMTP send (hasło z ~/.config/himalaya/.cti-password)
  → Status → "sent" w pending_drafts.json
  → Potwierdzenie na Telegram: "✅ Wysłano do klient@example-firma.pl"
```

### 8. State update

```json
{
  "12345": {
    "status": "sent",
    "generated_at": "2026-08-08T08:10:00",
    "sent_at": "2026-08-08T08:15:32",
    "expires_at": "2026-08-08T16:00:00"
  }
}
```

Następny tick crona (9:10) pominie ten mail — checkpoint został zapisany.

## Podsumowanie przepływu

```
IMAP fetch → LLM analysis → eMU + KB + SQL lookup → Draft generation
  → Mini App (HTML) → Telegram → /draft-ok_ → SMTP send → State update
```

**Czas całkowity:** ~2 minuty od pobrania maila do prezentacji draftu.  
**Interwencja człowieka:** 1 kliknięcie (akceptacja).  
**Bezpieczeństwo:** Agent nigdy nie wysyła bez akceptacji.