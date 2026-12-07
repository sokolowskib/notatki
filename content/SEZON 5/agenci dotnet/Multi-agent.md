System, w którym zadanie dzielimy między kilku wyspecjalizowanych agentów. Każdy ma własne:

- rolę
- instrukcje
- narzędzia
- kontekst

Np. Programista tworzy kod w edytorze na podstawie wymagań, a Tester szuka błędów w symulatorze na podstawie kodu i testów.

Zyskujemy specjalizację, podział odpowiedzialności i możliwość pracy równoległej.

## Wzorce współpracy

![[obrazki/agenci_wzorce.png]]

- sekwencja -> wynik jednego agenta jest wejściem następnego. Gdy kroki od siebie zależą. Błąd z początku leci dalej
- równolegle -> niezależne podzadania naraz, wyniki scalane na końcu. Skraca czas
- koordynator -> jeden agent rozdziela zadania specjalistom i zbiera wyniki. Gdy podział zależy od zadania. Koordynator to wąskie gardło

## Komunikacja

![[obrazki/agenci_komunikacja.png]]

Agent nie wie tego, co wie drugi, trzeba mu to przekazać. Dobra wiadomość zawiera:

1. cel
2. dane wejściowe
3. oczekiwany wynik

Samo "przetestuj to" nie wystarczy. Tester musi dostać kod **i wymagania**, inaczej nie wie, co znaczy "działa".

## Shelly Lab

1. Programista pisze skrypt.
2. Tester uruchamia go w symulatorze.
3. Błędy wracają do Programisty.
4. Po zaliczonych testach i potwierdzeniu skrypt trafia na urządzenie.

Pętla poprawek potrzebuje limitu, tak samo jak w [[Code execution#Iteracyjne poprawianie kodu]].

## Kiedy nie warto

**Więcej agentów nie oznacza lepszych rezultatów.** Ma to sens przede wszystkim wtedy, gdy podzadania są niezależne i można je robić równolegle. W przeciwnym razie koszty koordynacji, komunikacji i synchronizacji zjadają zysk.

Nowy agent tylko wtedy, gdy wnosi nową rolę. Proste zadanie -> jeden agent.

## MCP a A2A

[[MCP]] -> agent korzysta z narzędzia
A2A -> agent rozmawia z agentem
