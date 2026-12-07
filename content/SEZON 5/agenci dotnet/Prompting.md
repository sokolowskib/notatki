Prompt -> instrukcja lub zestaw informacji przekazywanych modelowi.

- prompt systemowy -> ustawia programista, kim model jest i jakie ma zasady
- prompt użytkownika -> konkretne polecenie na teraz

## Co może zawierać prompt

1. opis zadania
2. kontekst
3. ograniczenia, np. "nie zgaduj brakujących informacji"
4. oczekiwany format odpowiedzi
5. przykłady

## Zero-shot, one-shot, few-shot

Różnią się liczbą przykładów w prompcie:

- zero-shot -> sama instrukcja
- one-shot -> instrukcja i jeden przykład
- few-shot -> instrukcja i kilka przykładów

Few-shot:

```text
Notatka: Parter, bez windy.
Wynik: {"floor": 0, "hasElevator": false}

Notatka: Czwarte piętro, jest winda.
Wynik: {"floor": 4, "hasElevator": true}

Notatka: Drugie piętro, windy brak.
Wynik:
```

Przykłady nie trenują modelu, jego wagi się nie zmieniają. To po prostu część kontekstu. Więcej przykładów nie zawsze znaczy lepiej: zajmują kontekst, a złe przykłady uczą złego wzorca.

## Przykład z Minionka

Prompt miał wyciągać fakty z dokumentów. W v1 było "wyciągnij konkretne informacje" i model sam wybierał co ważne, gubiąc godziny zajęć i numery sal. Pomogło:

1. Zakaz selekcji wprost.
2. Przykład dobrego i złego faktu.
3. Oczekiwana liczba faktów i polecenie, żeby sprawdził się sam.
4. Osobne prompty dla różnych typów dokumentów.

Wniosek: nie zostawiać modelowi miejsca na domysły.

## Czego prompt nie załatwi

Prompt nie zastępuje poprawnej architektury. Jeśli model nie zna aktualnych danych, potrzebuje narzędzia ([[Tool calling]]) albo wiedzy z zewnątrz ([[RAG]]), a nie lepszego promptu.
