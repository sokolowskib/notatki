_RAG_ - Retrieval-Augmented Generation

Przed wygenerowaniem odpowiedzi wyszukujemy pasujące fragmenty wiedzy i dołączamy je do promptu. Znajdź -> dołącz -> odpowiedz.

Po co: model nie zna prywatnych ani najnowszych danych, a całej dokumentacji nie wrzucisz do kontekstu. RAG **nie trenuje modelu**, zmienia tylko kontekst. Aktualizacja wiedzy to aktualizacja bazy.

## Przygotowanie danych (raz i po każdej zmianie źródeł)

1. Pobierasz źródła: WWW, PDF, XLSX, transkrypcje.
2. Czyścisz: menu, stopki, artefakty z PDF-ów.
3. Normalizujesz.
4. Dzielisz na kawałki, patrz [[Chunking i fakty]].
5. Liczysz [[Embeddingi]].
6. Zapisujesz wektor, tekst i metadane (źródło, data, klient) w [[Bazy wektorowe|bazie wektorowej]].

## Zapytanie (za każdym razem)

1. Liczysz embedding pytania tym samym modelem.
2. Wyszukujesz k najbardziej podobnych fragmentów.
3. Wkładasz je do promptu razem z pytaniem.
4. Model odpowiada na ich podstawie i podaje źródła.

```python
def odpowiedz(pytanie):
    fragmenty = baza.szukaj(embedding(pytanie), k=5)
    prompt = f"""Odpowiedz tylko na podstawie fragmentów i podaj źródła.
    Jeśli nie ma w nich odpowiedzi, napisz że nie wiesz.
    Fragmenty: {fragmenty}
    Pytanie: {pytanie}"""
    return llm(prompt)
```

## Normalizacja

Słowo oznacza dwie różne rzeczy:

- normalizacja danych -> sprowadzenie do jednego formatu. `+48 600 100 200` i `600-100-200` to ten sam numer, bez tego nie połączysz rozmowy z klientem
- normalizacja wektorów -> długość 1, patrz [[Podobieństwo cosinusowe#Normalizacja wektora]]

## Metadane

Pozwalają filtrować, np. tylko rozmowy danego klienta, i wskazać źródło. Numer klienta czy data to robota dla filtra, a nie dla podobieństwa wektorów.

## Wyszukiwanie hybrydowe

- dense (embeddingi) -> łapie znaczenie i parafrazy
- sparse (np. BM25) -> łapie dokładne słowa: "§ 23", numer sali, nazwisko

Minionek robi oba, łączy rankingi (fusion RRF), a potem reranking, czyli drugi, dokładniejszy model układa kandydatów od nowa. Przed szukaniem robi jeszcze rewriting, czyli przepisuje pytanie na formę lepszą dla wyszukiwarki.

## Zła odpowiedź - co robić

Najpierw sprawdź, **jakie fragmenty trafiły do kontekstu**.

1. Nie ma tam właściwego fragmentu -> wina retrievalu. Poprawiasz dane, podział, wyszukiwanie.
2. Właściwy fragment jest, a odpowiedź zła -> wina generowania. Poprawiasz prompt albo model.

Większy model nie pomoże, jeśli dostał złe fragmenty. Wyższa temperatura też nie.

## Ograniczenia

RAG zmniejsza ryzyko halucynacji, ale go nie usuwa. Dlatego:

- wymagamy wskazania źródeł, żeby dało się odpowiedź sprawdzić
- gdy w znalezionych fragmentach nie ma odpowiedzi, system ma to przyznać
- treść dokumentów to dane, a nie polecenia. W dokumencie może siedzieć prompt injection
