# L05. Równoważność, tautologia i sprzeczność

**Kasa przyznaje zniżkę studentom lub członkom klubu. Nowy system pyta o członkostwo tylko osoby, które nie są studentami. Czy po zmianie ktoś straci zniżkę?**

Po lekcji odróżnisz zgodność w jednym przypadku od zgodności reguł dla wszystkich możliwości. Rozpoznasz tautologię i sprzeczność. Przydadzą się [spójniki z L02](negacja-koniunkcja-i-alternatywa.md) i [implikacja z L04](implikacja-oraz-warunki-konieczne-i-wystarczajace.md).

## Jeden klient, dwie decyzje

Rozpatrujemy osoby kupujące bilet. Dla każdej osoby znamy status studenta $p$ oraz członkostwo w klubie $q$. Każde zdanie może być prawdziwe (1) lub fałszywe (0). Można należeć do obu grup. Student otrzymuje zniżkę od razu. Pozostałe osoby muszą wykazać członkostwo.

Stary warunek to $A=p\lor q$. Nowy warunek można odczytać jako „jeżeli osoba nie jest studentem, to musi być członkiem klubu”, czyli $B=(\neg p)\to q$. Obie formuły opisują spełnienie warunku zniżki.

Dla studentki spoza klubu mamy $p=1$, $q=0$. Stary warunek daje $1\lor0=1$. W nowym poprzednik $\neg p$ jest fałszywy. Wymóg członkostwa jej nie dotyczy, więc $0\to0=1$. Zgodność dla tej osoby jest pierwszą wskazówką.

## Kiedy „wtedy i tylko wtedy” jest prawdziwe?

**Równoważność** $p\leftrightarrow q$ jest zdaniem prawdziwym dokładnie wtedy, gdy $p$ i $q$ mają tę samą wartość. Czytamy „$p$ wtedy i tylko wtedy, gdy $q$”. Wymagamy obu kierunków implikacji jednocześnie.

$$
(p\leftrightarrow q)\equiv (p\to q)\land(q\to p).
$$

| $p$ | $q$ | $p\to q$ | $q\to p$ | $p\leftrightarrow q$ |
| --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 |

W pierwszym wierszu obie odpowiedzi są przeczące. Zgadzają się, dlatego równoważność jest prawdziwa. Koniunkcja $p\land q$ w tym samym wierszu jest fałszywa. Zgodność dwóch odpowiedzi i dwie odpowiedzi twierdzące to różne wymagania.

## Jak sprawdzić całe reguły

**Wartościowanie** przypisuje każdemu zdaniu prostemu jedną z dopuszczalnych wartości. **Tautologia** jest prawdziwa przy każdym wartościowaniu, **sprzeczność** jest przy każdym fałszywa. Przykładami są $p\lor\neg p$ oraz $p\land\neg p$. Formuła przyjmująca raz prawdę, raz fałsz jest przygodna.

Dwie formuły są **logicznie równoważne**, co zapisujemy $A\equiv B$, gdy zdanie $A\leftrightarrow B$ jest tautologią. W tabeli osobno zaznaczamy, czy obie decyzje są zgodne, oraz czy pierwsza przyznaje zniżkę, a druga odmawia.

| $p$ | $q$ | $A$ | $\neg p$ | $B$ | $A\leftrightarrow B$ | $A\land\neg B$ |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 1 | 0 | 1 | 1 | 0 |

1. Dla osoby bez obu uprawnień każda reguła odmawia zniżki. Zgodność decyzji ma wartość 1 przy dwóch odmowach.
2. W pozostałych trzech wierszach oba warunki zniżki są spełnione. Kolumna zgodności zawiera same jedynki, a kolumna utraty zniżki same zera.
3. Dwa zdania dwuwartościowe mają $2^2=4$ wartościowania. Tabela obejmuje je wszystkie, więc dowodzi równoważności. Sama reguła $A$ jest przygodna. Tautologią jest porównanie obu decyzji.

## Dlaczego zgodne raporty mogą mylić

Gdyby wczoraj nikt nie łączył obu uprawnień, reguła „dokładnie jedno” też dałaby wczoraj te same decyzje co „co najmniej jedno”. Student należący do klubu jest kontrprzykładem. Zawiodło założenie, że lista zakupów zawiera każde możliwe wartościowanie. Nawet tysiąc powtórzeń pierwszych trzech wierszy nie zastąpi czwartego.

**Odpowiedź.** Przy podanych zasadach nikt nie straci ani nie zyska zniżki. Można ograniczyć liczbę pytań o członkostwo. Nie wiemy, ile czasu to oszczędzi, bo potrzebne są [liczebności z S04](../statystyka/liczebnosci-odsetki-i-dominanta.md). **Jeden kontrprzykład obala równoważność. Do jej potwierdzenia tabelą trzeba pokryć wszystkie dopuszczalne wartościowania.**

## Źródło

Oscar Levin, *Discrete Mathematics: An Open Introduction*, [Propositional Logic](https://discrete.openmathbooks.org/dmoi3/sec_propositional.html), tabele prawdy, tautologie i równoważność logiczna.

[Przejdź do ćwiczeń](../../cwiczenia/logika/rownowaznosc-tautologia-i-sprzecznosc.Rmd)
