Dwa sposoby na to, co zamieniamy na embedding w [[RAG]].

- chunking -> tniemy dokument na fragmenty, jeden chunk = jeden embedding
- ekstrakcja faktów -> LLM przepisuje dokument na samodzielne zdania, jeden fakt = jeden embedding

## Chunking

Rozmiar to kompromis:

- za duży -> miesza tematy, właściwa informacja ginie. Chunk z planu zajęć miał 20-30 zajęć różnych grup
- za mały -> traci kontekst. "Termin ten wynosi 3 miesiące", ale jaki termin i dla kogo?

Overlap -> sąsiednie chunki nachodzą na siebie, np. 500 znaków z zakładką 100. Zmniejsza ryzyko, że ważne zdanie zostanie przecięte na granicy.

Lepiej ciąć po strukturze (akapity, paragrafy, wypowiedzi w rozmowie) niż na sztywno co n znaków.

## Fakty

Fakt ma być atomowy i zrozumiały bez kontekstu:

- dobrze: "Egzamin dyplomowy na Wydziale MiNI PW musi odbyć się w ciągu 3 miesięcy od złożenia pracy."
- źle: "3 miesiące od złożenia pracy."

Zalety: precyzyjne trafienia, pełny kontekst w zdaniu, szum z menu i stopek wypada.
Wady: trzeba przepuścić wszystko przez LLM, a ten może coś pominąć albo przekręcić.

Wniosek z Minionka: fakty wygrywają precyzją i szybkością, chunki na krótkich, ogólnych pytaniach.

## Najpierw zrozum strukturę źródła

Plan zajęć z USOS spłaszczony do Markdowna zgubił informację, która komórka należy do którego dnia. Wyszedł fakt, że zajęcia są w piątek, a były we wtorek. Nie pomógł lepszy model, tylko własny scraper, który odtworzył siatkę tabeli.

Dlatego sprawdzaj wynik przetwarzania, a nie tylko odpowiedzi chatbota. Śmieci na wejściu => śmieci na wyjściu.
