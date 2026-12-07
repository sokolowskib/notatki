_MCP_ - Model Context Protocol

Otwarty protokół, przez który aplikacje udostępniają narzędzia, dane i szablony promptów w ustandaryzowany sposób. Takie USB-C dla narzędzi AI.

Problem, który rozwiązuje: mam sterowanie lampką i chcę go używać w aplikacji desktopowej, w Pythonie i w IDE. Bez MCP piszę trzy osobne integracje, z MCP jeden serwer.

**MCP nie wymaga LLM-a, a [[Tool calling]] nie wymaga MCP.**

## Architektura

- host -> aplikacja, w której to wszystko działa, zarządza połączeniami z serwerami, np. IDE
- client -> komponent w hoście, komunikuje się z jednym konkretnym serwerem
- server -> udostępnia tools, resources i prompts danego systemu

Host z trzema serwerami ma więc trzech klientów.

![[obrazki/agenci_mcp.png]]

## Tools, resources, prompts

- tools -> operacje, "zrób coś", np. włącz lampkę. Wybiera zazwyczaj model
- resources -> dane i kontekst, "przeczytaj coś", np. `shelly://device/info`. Wybiera zazwyczaj aplikacja
- prompts -> szablony interakcji, np. `energy-report` z argumentami `hours` i `pricePerKwh`. Wybiera zazwyczaj użytkownik

### Tool a resource

Tool się wywołuje i może zmieniać stan. Resource się odczytuje. Te same dane można czasem wystawić na oba sposoby, zależy kto ma decydować o ich pobraniu.

Samo udostępnienie resource nie znaczy, że model go zobaczy. Aplikacja musi go dołączyć do kontekstu.

### MCP prompt

Nie uruchamia modelu. Zwraca gotowe wiadomości, które klient może wysłać do LLM-a. Od zwykłego promptu różni się tym, że treścią zarządza serwer, a korzystać może wielu klientów. Porównanie ze skillem: [[Skills#Skill a MCP prompt]].

## Komunikacja

Komunikaty w JSON-RPC 2.0. Klient nie musi z góry znać możliwości serwera, pyta o nie (discovery):

- `tools/list`, `tools/call`
- `resources/list`, `resources/read`
- `prompts/list`, `prompts/get`

### Transport

- stdio -> standardowe wejście i wyjście procesu, serwer lokalny
- Streamable HTTP -> po HTTP, serwer może być zdalny

Transport tylko przesyła komunikaty, protokół określa ich znaczenie. Zmiana transportu nie zmienia definicji narzędzi.

## MCP razem z tool callingiem

1. Client pobiera listę narzędzi z serwera.
2. Aplikacja przekazuje definicje modelowi.
3. Model wybiera narzędzie (tool calling).
4. Aplikacja przekazuje wywołanie do clienta.
5. Client wysyła `tools/call`, serwer wykonuje operację.
6. Wynik wraca do aplikacji i modelu.

## MCP Inspector

Narzędzie do testowania serwera bez LLM-a. Można przeglądać i wywoływać tools, czytać resources, pobierać prompts.

Pozwala rozdzielić dwa problemy. Jeśli w Inspectorze narzędzie działa, a model go nie używa, to wywołanie po stronie serwera jest ok i szukamy w opisie narzędzia, prompcie, modelu albo integracji w aplikacji.

## Bezpieczeństwo

MCP standaryzuje komunikację, nie daje bezpieczeństwa. Zagrożenia:

- za szerokie uprawnienia, brak autoryzacji i walidacji argumentów
- wyciek danych przez resources
- złośliwe instrukcje w treści zasobów i promptów (prompt injection)
- mylące opisy narzędzi

Odkrycie narzędzia != zgoda na jego użycie. Treść resource to dane, a nie zaufane instrukcje.

## WebMCP

Rozwijana propozycja, żeby strona internetowa sama udostępniała agentowi narzędzia w przeglądarce, zamiast żeby ten klikał po DOM-ie. To nie jest kolejny transport MCP.
