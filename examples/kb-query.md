# Przykład: Zapytanie do bazy wiedzy

## Scenariusz

Klient dzwoni z pytaniem o konfigurację wydruków seryjnych w Comarch ERP Optima. Zamiast przeszukiwać dokumentację ręcznie, użytkownik zadaje pytanie przez Telegram i otrzymuje odpowiedź z bazy wiedzy w sekundach.

## Krok po kroku

### 1. Pytanie przez Telegram

```
Użytkownik (Telegram):
  "Jak skonfigurować wydruki seryjne w Optima? Klient pyta
   o wydruki własne seryjne dla faktur."
```

### 2. Hermes odbiera i klasyfikuje

```
Agent:
  → Skill: emu-knowledge-query
  → Intent: knowledge_query
  → Keywords: "wydruki seryjne", "faktury", "Optima"
  → Embedding: nomic-embed-text("jak skonfigurować wydruki seryjne...")
```

### 3. Wyszukiwanie hybrydowe

System wykonuje trzy typy wyszukiwania równolegle:

#### a) FTS5 Full-Text Search

```sql
SELECT id, title, content, bm25(kb_fts) as rank
FROM kb_fts
WHERE kb_fts MATCH 'wydruki seryjne faktury Optima'
ORDER BY rank
LIMIT 10;
```

#### b) Vector Similarity Search

```python
query_embedding = nomic_embed_text("jak skonfigurować wydruki seryjne...")
# 768-dimensional vector

results = sqlite_execute("""
    SELECT id, title, content,
           cosine_similarity(embedding, ?) as similarity
    FROM kb_embeddings
    ORDER BY similarity DESC
    LIMIT 10
""", query_embedding)
```

#### c) Hybrid Ranking

```
Final ranking = 0.4 * FTS5_rank + 0.6 * vector_similarity
```

### 4. Wyniki

```
Znaleziono 5 pasujących wpisów:

1. [KB-156] Wydruki własne seryjne — konfiguracja
   Podobieństwo: 0.89
   Źródło: eMU ticket #4523 (2026-03-15)

2. [KB-089] Konfiguracja wydruków w Optima — przewodnik
   Podobieństwo: 0.84
   Źródło: eMU knowledge article

3. [KB-234] Faktury sprzedaży — wydruki własne
   Podobieństwo: 0.81
   Źródło: eMU ticket #3892 (2026-05-22)

4. [KB-067] Szablony wydruków — modyfikacja
   Podobieństwo: 0.76
   Źródło: eMU ticket #2104 (2026-01-10)

5. [KB-312] Problemy z wydrukami seryjnymi — FAQ
   Podobieństwo: 0.73
   Źródło: eMU ticket #5101 (2026-07-08)
```

### 5. Odpowiedź na Telegram

```
┌──────────────────────────────────────────┐
│  📚 Baza wiedzy — wyniki wyszukiwania     │
│                                          │
│  Pytanie: Jak skonfigurować wydruki      │
│  seryjne w Optima?                        │
│                                          │
│  ── Najlepsze dopasowanie ──             │
│                                          │
│  [KB-156] Wydruki własne seryjne         │
│  Podobieństwo: 89%                       │
│                                          │
│  Konfiguracja wydruków seryjnych w       │
│  Optima wymaga:                          │
│  1. Wejście w Konfiguracja → Wydruki     │
│  2. Wybór typu dokumentu (Faktura)       │
│  3. Zaznaczenie "Wydruk seryjny"         │
│  4. Pobranie szablonu z biblioteki       │
│  5. Mapowanie pól bazy na pola wydruku   │
│                                          │
│  Źródło: ticket #4523 (2026-03-15)       │
│                                          │
│  ── Pozostałe wyniki ──                  │
│  [KB-089] Konfiguracja wydruków (84%)   │
│  [KB-234] Faktury — wydruki własne (81%)│
│  [KB-067] Szablony — modyfikacja (76%)  │
│  [KB-312] Problemy — FAQ (73%)          │
└──────────────────────────────────────────┘
```

### 6. Kontekst dla pipeline email

Jeśli to samo pytanie przyszłoby mailem, pipeline email użyłby tych samych wyników bazy wiedzy do wygenerowania draftu odpowiedzi — automatycznie.

## Architektura wyszukiwania

```
Pytanie (Telegram)
  │
  ├──► FTS5 Search (SQLite)
  │    MATCH: "wydruki seryjne faktury"
  │    Ranking: BM25
  │
  ├──► Vector Search (nomic-embed-text, 768D)
  │    Query embedding → cosine similarity
  │    Semantic match
  │
  └──► Hybrid Ranking
       0.4 * FTS5 + 0.6 * Vector
       Top-K results
         │
         ▼
    Odpowiedź (Telegram)
```

## Metryki

| Metryka | Wartość |
|---------|---------|
| Embedding dimensions | 768 |
| Model | nomic-embed-text |
| Search type | Hybrid (FTS5 + Vector) |
| Sync frequency | co 15 min |
| Embedding frequency | co 3h |
| FTS5 rebuild | codziennie 6:00 |
| Quality LLM | gemma4:31b-cloud |