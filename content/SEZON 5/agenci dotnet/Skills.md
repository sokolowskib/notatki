Skill -> spakowana wiedza proceduralna (instrukcje, zasady, przykłady, opcjonalnie skrypty), którą agent ładuje wtedy, gdy jest potrzebna.

Tool -> co mogę zrobić
Skill -> jak mam to zrobić

Agent z narzędziami `find_building`, `propose_entrance` i `confirm_entrance` nie wie, że przed zapisem trzeba zapytać użytkownika, ani co zrobić przy kilku wynikach. To właśnie opisuje skill.

## Budowa

Skill to katalog:

- `SKILL.md` -> instrukcje i metadane, jedyny wymagany plik
- `references/` -> szczegółowe zasady
- `scripts/` -> deterministyczne operacje, np. walidacja
- `assets/` -> szablony, schematy

```markdown
---
name: campus-entrance
description: >
  Oznaczanie wejść do budynków kampusu PW. Użyj, gdy użytkownik chce
  znaleźć, dodać lub poprawić wejście do budynku na mapie.
---
1. Znajdź budynek narzędziem `find_building`. Jeśli wyników jest kilka, zapytaj.
2. ...
```

Wymagane pola to `name` i `description`. Na podstawie `description` model decyduje, czy w ogóle sięgnąć po skill, więc ma tam być **co** robi i **kiedy** go użyć. Przy opisie "Skill do budynków" model nie użyje go wcale albo użyje nie wtedy, kiedy trzeba.

## Progressive disclosure

Stopniowe ładowanie, żeby dziesiątki skilli nie zapchały kontekstu.

![[obrazki/agenci_progressive_disclosure.png]]

Pod spodem to zwykły [[Tool calling]]: agent wywołuje np. `load_skill`.

## Skill a MCP prompt

MCP prompt:

- szablon pojedynczej interakcji
- wybierany jawnie przez użytkownika lub aplikację, np. `/energy-report`
- udostępnia go serwer [[MCP]], zwraca wiadomości

Skill:

- procedura wieloetapowego zadania
- wybierany przez model na podstawie opisu
- katalog plików przy agencie, może mieć skrypty

Skille i MCP się uzupełniają. MCP daje ręce, skill daje przepis.

## Czemu nie gdzie indziej

- system prompt -> rośnie z każdą procedurą i zajmuje kontekst w każdym zapytaniu
- opis narzędzia -> dotyczy jednego narzędzia, a procedura kilku
- workflow w kodzie -> deterministyczny i testowalny, ale sztywny

## Skill czy workflow w kodzie

Kod -> kroki stałe, pełna powtarzalność, kosztowny błąd. Np. księgowanie płatności.
Skill -> kroki zależą od sytuacji, potrzebny dialog, błąd da się wykryć i poprawić.

Często najlepiej połączyć: skill prowadzi rozmowę, kod pilnuje reguł.

## Dobry skill

1. Jedno zadanie, nie encyklopedia.
2. Krótki `SKILL.md`, szczegóły w `references/`.
3. Pisze to, czego model nie wie: zasady, wyjątki, konwencje.
4. Mówi kiedy zapytać, kiedy przerwać i po czym poznać, że skończone.
5. Obliczenia i walidacja w skryptach.

## Bezpieczeństwo

Wygląda jak dokumentacja, działa jak kod. Cudzy skill traktujemy jak zależność: czytamy przed instalacją, skrypty odpalamy w sandboxie.

**Skill sugeruje, nie gwarantuje.** Jeśli `SKILL.md` każe poczekać na potwierdzenie, model może to zignorować. Potwierdzenie musi wymusić aplikacja.
