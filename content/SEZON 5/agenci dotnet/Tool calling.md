Mechanizm, w którym model wskazuje narzędzie i argumenty potrzebne do jego wywołania.

**Model niczego nie wykonuje, robi to aplikacja.**

- tool calling -> model wskazuje narzędzie i argumenty
- function invocation -> aplikacja wykonuje wskazaną funkcję

## Przebieg

1. Użytkownik wydaje polecenie.
2. Aplikacja wysyła do modelu polecenie i definicje narzędzi.
3. Model zwraca nazwę narzędzia i argumenty.
4. Aplikacja sprawdza żądanie i wykonuje funkcję.
5. Wynik wraca do modelu.
6. Model odpowiada albo wskazuje kolejne narzędzie.

![[obrazki/agenci_agent_loop.png]]

## Jak model wybiera narzędzie

Na podstawie polecenia, kontekstu i definicji narzędzia: nazwy, opisu, parametrów i ich typów. Kodu funkcji nie widzi.

Opis jest więc częścią interfejsu. Porównaj:

- `Changes light state.`
- `Turns on the lamp connected to the Shelly smart plug. Does not support brightness adjustment.`

Przy "zrób trochę jaśniej" dopiero drugi opis pozwala modelowi stwierdzić, że jasności nie ureguluje. Jeśli model myli narzędzia, to najpierw poprawiamy opisy.

## Sekwencje wywołań

"Przełącz lampkę", a nie ma funkcji `toggle_light`. Model łączy to, co ma:

1. `get_light_status`
2. Jeśli włączona -> `turn_off_light`, jeśli nie -> `turn_on_light`

![[obrazki/agenci_wywolania.png]]

- sekwencyjnie -> gdy kolejny krok zależy od wyniku poprzedniego
- równolegle -> gdy wywołania są od siebie niezależne

## Granice tool callingu

Sam tool calling nie jest kompletną architekturą agenta. Aplikacja musi pilnować:

- liczby wywołań
- warunku zakończenia
- powtarzających się operacji
- błędów i ponawiania prób

Jeśli agentowi brakuje możliwości, to lepszy model ani prompt nie pomoże. "Włącz lampkę na 5 sekund" wymaga dodatkowego narzędzia, np. czekania.

## Co może pójść nie tak

- błąd wyboru -> złe narzędzie
- błąd argumentów -> dobre narzędzie, złe parametry
- błąd wykonania -> urządzenie nie odpowiada
- błąd interpretacji -> model ogłasza sukces mimo porażki

Poprawny wybór narzędzia != wykonane zadanie. Trzeba zwracać modelowi prawdziwy wynik, także błąd, i sprawdzać stan po operacji. Warto logować polecenia, wybrane narzędzia, argumenty, wyniki i błędy.

## Bezpieczeństwo

Model proponuje, aplikacja kontroluje. Im poważniejszy skutek, tym więcej kontroli:

1. Odczyt, np. stan lampki -> uprawnienia dostępu
2. Zmiana stanu, np. włączenie lampki -> walidacja i autoryzacja
3. Istotne skutki, np. przelew -> dodatkowe potwierdzenie człowieka

Do tego zasada najmniejszych uprawnień: agent dostaje tylko te narzędzia, których potrzebuje. Zakaz wpisany w prompt to nie zabezpieczenie.
