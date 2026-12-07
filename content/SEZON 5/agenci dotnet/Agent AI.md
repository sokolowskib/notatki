Agent -> byt programowy, który dostaje cel, obserwuje środowisko, podejmuje decyzje i wykonuje działania.
Agent AI -> agent, który do decyzji wykorzystuje LLM.

## Pętla agenta

środowisko -> obserwacja -> decyzja -> działanie -> środowisko

Przykład: "Upewnij się, że lampka jest włączona".

1. Obserwacja: odczytuje stan lampki.
2. Decyzja: jest zgaszona, więc trzeba ją włączyć.
3. Działanie: włącza.
4. Znowu obserwacja: sprawdza, czy naprawdę świeci.

## Autonomia

Zdolność do działania bez ciągłego kierowania przez człowieka i bez programowania każdego kroku. Człowiek podaje cel, agent wybiera kroki.

Cena: decyzje przestają być w pełni deterministyczne i przewidywalne. Ten sam prompt może dać inny wynik, więc trudniej to testować. Agent może też osiągnąć cel w sposób, którego nikt nie chciał. Przykład z wykładu: miał zarezerwować siłownię, więc anulował rezerwację komuś innemu.

## Cechy agenta

- orientacja na cel
- planowanie i wnioskowanie
- pozyskiwanie informacji i działanie
- adaptacja

## LLM a agent

LLM -> generuje odpowiedź
Chatbot -> rozmawia
Agent -> realizuje cel

Chatbot: "Sala 204 jest na drugim piętrze". Agent: sprawdza gdzie jesteś, znajduje salę, wyznacza trasę i prowadzi cię krok po kroku.

**Agent nie musi mieć LLM-a.** Decyzja może pochodzić z reguł, automatu stanów, algorytmu planowania, heurystyki albo klasycznego ML. Agenci istnieli długo przed ChatemGPT, np. postacie w grach.

W drugą stronę też: LLM z dostępem do narzędzi to jeszcze nie cały agent, patrz [[Tool calling#Granice tool callingu]].

## Kiedy w ogóle używać AI

Pytanie nie brzmi "jak użyć tutaj AI", tylko "która część problemu rzeczywiście wymaga AI".

- klasyczny algorytm -> jasne reguły, wynik ma być jednoznaczny. Najkrótsza ścieżka to Dijkstra, nie LLM
- uczenie maszynowe -> wzorce z danych, klasyfikacja, predykcja
- LLM -> język naturalny, niejednoznaczne treści

Zazwyczaj się to łączy: LLM rozumie, o co chodzi zgubionemu studentowi, a trasę liczy zwykły algorytm.

## Halucynacja

Model podaje zmyśloną treść, która brzmi wiarygodnie. Wiarygodna forma != prawdziwa treść.

## Historia w skrócie

1. 2017 - "Attention Is All You Need", powstaje Transformer (architektura)
2. 2018 - GPT, generative pre-training
3. instruction following - model wykonuje polecenie, a nie tylko dokańcza tekst
4. 2022 - ChatGPT
5. reasoning + tools - model wnioskuje i sięga po narzędzia
