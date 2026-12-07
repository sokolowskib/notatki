Wszystkie trzy przykładowe pytania na kolosa to sytuacja i ABCD: co powinien zrobić inżynier.

## Co wybrać

- znana, konkretna operacja albo odczyt aktualnego stanu -> [[Tool calling]]
- te same narzędzia dla wielu aplikacji -> [[MCP]]
- dane tylko do odczytu, dołączane przez aplikację -> MCP resource
- szablon wybierany przez użytkownika -> MCP prompt
- wieloetapowa procedura z zasadami -> [[Skills]]
- operacje nie do przewidzenia, analiza CSV, wykresy -> [[Code execution]]
- znaleźć podobne teksty, bez odpowiedzi -> [[Embeddingi]]
- odpowiedź na podstawie dokumentów, ze źródłami -> [[RAG]]
- odpowiedź w formacie dla aplikacji -> [[Structured output]] i walidacja
- niezależne podzadania, różne role -> [[Multi-agent]]
- stałe kroki, jednoznaczny wynik, kosztowny błąd -> zwykły kod

## Po czym poznać w treści zadania

1. "Nikt nie przewidział pytań", "nie da się przygotować osobnej funkcji" -> code execution
2. "Różnymi słowami", "wskazać, z których zgłoszeń korzysta" -> RAG
3. "Kilka różnych aplikacji ma korzystać" -> MCP
4. "Agent ma narzędzia, ale robi kroki w złej kolejności" -> skill
5. "Czy lampka jest teraz włączona" -> tool calling

## Pary, które łatwo pomylić

- tool calling / function invocation -> model wskazuje / aplikacja wykonuje
- tool calling / MCP -> model wybiera narzędzie / protokół je udostępnia
- tool / skill -> co mogę zrobić / jak to zrobić
- skill / MCP prompt -> wybiera model / wybiera użytkownik lub aplikacja
- tool / resource -> wywołanie / odczyt
- code generation / code execution -> powstaje kod / kod się uruchamia
- embeddingi / RAG -> znajdź / znajdź i odpowiedz
- structured output / walidacja -> dobra struktura / dobre dane
- host / client -> cała aplikacja / łącznik z jednym serwerem

## Odpowiedzi, które prawie na pewno są złe

- większy model, bo nie zgaduje
- wyższa temperatura, żeby było poprawniej
- niska temperatura gwarantuje prawdę
- model sam wykonuje funkcję
- MCP wymaga LLM-a
- skill gwarantuje, że agent zapyta o zgodę
- Docker załatwia całe bezpieczeństwo
- kod się wykonał, więc wynik jest dobry
- RAG douczył model
- więcej agentów = lepiej
- ukryć źródła przed użytkownikiem

Zazwyczaj wygrywa ta, gdzie sprawdzamy przyczynę, aplikacja kontroluje wykonanie, a wynik da się zweryfikować.
