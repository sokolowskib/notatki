Model generuje kod, a aplikacja uruchamia go w kontrolowanym środowisku i oddaje modelowi wynik.

- code generation -> powstaje kod źródłowy, nic się nie uruchamia
- code execution -> środowisko wykonawcze ten kod uruchamia

## Kiedy ma sens

Gdy nie da się z góry przewidzieć operacji. Klasyk: plik CSV i pytania o średnią, średnią kroczącą, wartości nietypowe, wykres. Nie napiszesz funkcji na każde z nich.

- włączenie lampki -> [[Tool calling]]
- odczyt z API -> tool calling albo [[MCP]]
- proste, powtarzalne obliczenie -> zwykła funkcja
- analiza danych, przekształcenia, wykresy -> code execution
- operacja wysokiego ryzyka -> dedykowane, kontrolowane narzędzie

Zaleta to elastyczność, wada to trudna kontrola nad tym, co się wykona.

## Jak to działa

Przez zwykły tool calling, z jednym ogólnym narzędziem `ExecutePython(code)`:

1. Model zwraca wywołanie z kodem jako argumentem.
2. Aplikacja przekazuje kod do sandboxa.
3. Sandbox zwraca stdout albo błąd.
4. Wynik wraca do modelu, model odpowiada.

## Iteracyjne poprawianie kodu

1. Model generuje kod.
2. Wykonanie zwraca błąd.
3. Model dostaje komunikat błędu i poprawia kod.
4. Powtarzamy do skutku albo do limitu prób.

Limit prób jest konieczny, bo model potrafi w kółko powtarzać ten sam błąd.

**Brak błędu wykonania nie oznacza poprawnego wyniku.** Kod może się ładnie wykonać i policzyć średnią ze złej kolumny.

## Sandboxing

Uruchamianie kodu w izolowanym środowisku, nigdy bezpośrednio w procesie aplikacji. Wygenerowany kod może mieć nieskończoną pętlę, kasować pliki albo wysyłać dane w świat.

- izolacja procesu -> kod oddzielony od aplikacji
- limit czasu -> nieskończone pętle
- limit pamięci i CPU -> zajechanie maszyny
- brak sieci -> wyciek danych
- ograniczone uprawnienia i kontrola plików -> grzebanie w systemie i danych

Sam Docker nie stanowi pełnej granicy bezpieczeństwa, na produkcji trzeba więcej.

## Code mode

Model pisze kod, który sam wywołuje narzędzia wewnątrz sandboxa. Pętle, warunki i dane pośrednie zostają w sandboxie, a do modelu wraca tylko wybrany wynik.

![[obrazki/agenci_code_mode.png]]
