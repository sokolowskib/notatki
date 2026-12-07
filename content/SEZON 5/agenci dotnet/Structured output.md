Zwracanie przez model danych w określonej strukturze, np. JSON zgodny ze schematem, żeby aplikacja mogła je dalej przetworzyć.

```json
{"floor": 3, "hasElevator": false}
```

## Trzy różne rzeczy

1. Instrukcja w prompcie -> prosimy o JSON. Zero gwarancji.
2. Structured output -> mechanizm API wymusza lub ogranicza strukturę odpowiedzi.
3. Walidacja -> aplikacja sprawdza, czy dane spełniają wymagania.

**Poprawny JSON nie oznacza poprawnych danych.** Model może zwrócić idealną strukturę z piętrem 7 w budynku, który ma 3 piętra. Dlatego structured output nie zastępuje walidacji.

## Brak informacji

"Wejście od podwórka, kod 1234" nic nie mówi o windzie. Wtedy `hasElevator` ma być `null`, a nie `false`:

- `false` -> wiemy, że windy nie ma
- `null` -> nie wiemy

Schemat musi dopuszczać `null`, inaczej zmuszamy model do zgadywania.
