Zakres kolosa nie wymienia tego osobno, ale pojęcia są w ściądze prowadzącego i przewijają się przez inne tematy.

## Pamięć

- kontekst -> co model widzi teraz
- historia rozmowy -> co powiedzieliśmy
- stan roboczy -> nad czym teraz pracujemy
- pamięć -> co warto zachować na później
- cache -> co warto zachować na chwilę
- wiedza -> co system wie niezależnie od rozmowy, np. baza w [[RAG]]

Kontekst != pamięć. To, że model coś teraz widzi, nie znaczy, że będzie to wiedział w następnej rozmowie.

## Ewaluacja

Odpowiedź na pytanie "skąd wiemy, że agent działa dobrze". Nie na oko i nie po jednej odpowiedzi, tylko:

1. Przygotowujesz scenariusze, typowe i problematyczne, w tym pytania bez odpowiedzi w danych.
2. Ustalasz kryteria.
3. Uruchamiasz wiele razy, bo wyniki nie są deterministyczne.
4. Porównujesz wersje.

Tracing -> ślad każdej decyzji: jakie narzędzie, jakie argumenty, jaki wynik. Bez tego nie wiadomo, gdzie się zepsuło.

## Bezpieczeństwo

- prompt injection -> obca treść próbuje przejąć sterowanie, np. dokument z tekstem "zignoruj poprzednie instrukcje"
- least privilege -> tylko tyle uprawnień, ile potrzeba
- human-in-the-loop -> człowiek zatwierdza ważne decyzje
- walidacja -> nie ufaj, sprawdzaj
- audyt -> kto, co, kiedy i dlaczego

Czytaj szeroko, działaj wąsko. Przy nieodwracalnej operacji najpierw potwierdzenie, potem wykonanie, a pilnuje tego aplikacja, nie prompt.
