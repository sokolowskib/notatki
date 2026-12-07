LLM -> duży model językowy, zazwyczaj oparty na Transformerze. Generuje tekst na podstawie kontekstu i wiedzy z treningu. Nie zna aktualnego stanu świata.

**Nie istnieje jeden najlepszy model do wszystkiego.** Najlepszy to ten, który spełnia wymagania zadania, a nie największy. Do wyciągnięcia piętra z notatki kuriera może wystarczyć mały model lokalny.

## Podstawowe pojęcia

- token -> kawałek tekstu, na którym pracuje model
- kontekst -> to, co model widzi teraz
- okno kontekstowe -> ile tokenów maksymalnie się tam mieści

## Po czym wybierać model

- jakość odpowiedzi i rozumowania
- obsługiwane języki
- wielkość okna kontekstowego
- szybkość, koszt, wymagania sprzętowe
- wsparcie dla [[Structured output]] i [[Tool calling]]

## Lokalny czy chmurowy

Lokalny (np. przez Ollamę):

- dane mogą zostać u ciebie
- działa bez internetu
- większa kontrola nad środowiskiem
- płacisz za sprzęt i prąd, wydajność zależy od sprzętu

Chmurowy:

- dane lecą do zewnętrznego dostawcy
- zazwyczaj potrzebny internet
- płacisz za użycie API
- nie potrzebujesz mocnego sprzętu

Reguła z Minionka (chatbot MiNI): dane osobowe i duży budżet -> model lokalny. Dane osobowe i mały budżet -> API, ale z anonimizacją przed wysłaniem. Dane publiczne i mały budżet -> API.

## Temperatura

Parametr generowania, steruje losowością odpowiedzi.

- niska -> bardziej przewidywalnie, dobra np. do ekstrakcji danych
- wysoka -> bardziej różnorodnie, dobra np. do wymyślania pomysłów

**Niska temperatura nie gwarantuje poprawności.** Model może za każdym razem powtarzalnie zwracać tę samą głupotę.

## Jak porównywać modele

Na wielu przykładach, a nie na jednej odpowiedzi. Mierzymy:

- poprawność
- zgodność ze schematem
- czas odpowiedzi i koszt
- stabilność przy kolejnych uruchomieniach
- czy przy braku danych przyznaje, że nie wie

LLM-as-a-judge -> jeden model ocenia odpowiedzi drugiego. W Minionku wyszło, że woli odpowiedzi dłuższe, a nie bardziej merytoryczne, więc sam nie wystarczy.
