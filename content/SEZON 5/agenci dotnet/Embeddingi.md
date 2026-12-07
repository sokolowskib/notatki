Embedding -> wektor liczb reprezentujący znaczenie tekstu (albo np. obrazu). Teksty o podobnym znaczeniu dostają wektory leżące blisko siebie.

## Ręczny wektor cech

Sami wybieramy cechy i wpisujemy 1 za "tak", 0 za "nie". Cechy: jabłko, czerwone, ma pestkę jak wiśnia.

- czerwone jabłko -> $(1,1,0)$
- zielone jabłko -> $(1,0,0)$
- wiśnia -> $(0,1,1)$

Odległość Hamminga -> liczba pozycji, na których wektory się różnią. Czerwone jabłko i zielone: 1, czerwone jabłko i wiśnia: 2. Czyli zielone jabłko jest bliżej.

Wynik zależy od wybranych cech. Gdyby patrzeć tylko na kolor, wygrałaby wiśnia.

## Wektor słów

Każda pozycja to słowo ze słownika, 1 gdy występuje w zdaniu. Problemy:

- gubi szyk zdania
- gubi słowa spoza słownika. "Jabłko jest czerwone" i "jabłko nie jest czerwone" mają ten sam wektor, jeśli w słowniku nie ma "nie"
- parafraza bez wspólnych słów wychodzi jako zupełnie niepodobna

## Embedding z modelu

Wektor liczy wytrenowany model, np. `embeddinggemma` (768 wymiarów) albo `bge-m3` (1024). Pojedyncza współrzędna nie ma czytelnego znaczenia, liczy się położenie względem innych wektorów.

Dzięki temu "zrobić przerwę w studiach" i "zawiesić naukę" mogą być blisko mimo braku wspólnych słów.

## Wyszukiwanie semantyczne

Szukanie po znaczeniu, a nie po słowach.

1. Liczysz embeddingi dokumentów i zapisujesz je, np. w [[Bazy wektorowe|bazie wektorowej]].
2. Liczysz embedding zapytania **tym samym modelem**.
3. Liczysz [[Podobieństwo cosinusowe]] zapytania z dokumentami.
4. Sortujesz malejąco i bierzesz k najlepszych.

Wektory z różnych modeli żyją w różnych przestrzeniach i nie da się ich porównywać, nawet przy tym samym wymiarze. Zmiana modelu = liczymy wszystkie embeddingi od nowa.

## Ograniczenia

- zawsze coś zwróci, nawet jak nic nie pasuje. Najbliższy != trafny
- podobny temat != ta sama odpowiedź, zdanie i jego zaprzeczenie potrafią być blisko
- słabo radzi sobie z dokładnymi ciągami: numery sal, kody grup, nazwiska. Tu lepsze jest wyszukiwanie po słowach, patrz [[RAG#Wyszukiwanie hybrydowe]]

Samo wyszukiwanie zwraca fragmenty, a nie odpowiedź. Odpowiedź generuje dopiero [[RAG]].
