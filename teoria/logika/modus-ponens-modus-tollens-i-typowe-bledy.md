# L08. Modus ponens, modus tollens i typowe błędy

**Każdy uczestnik warsztatu otrzymuje identyfikator. Czy po samym identyfikatorze można rozpoznać uczestnika? Co można stwierdzić o osobie, która go nie otrzymała?**

Po lekcji zastosujesz dwie poprawne reguły wnioskowania i odróżnisz je od dwóch podobnych błędów. Punktem wyjścia są [implikacja z L04](implikacja-oraz-warunki-konieczne-i-wystarczajace.md) i [kontrprzykład z L07](przeslanki-wniosek-i-wynikanie-logiczne.md).

## Ten sam regulamin, cztery pytania

Mówimy o jednej osobie po zakończeniu rejestracji. Zdanie $p$ oznacza „osoba jest uczestnikiem warsztatu”, a $q$ „osoba otrzymała identyfikator”. Każde ma wartość 1 (prawda) lub 0 (fałsz). Zakładamy, że reguła $p\to q$ jest spełniona bez wyjątków. W tej implikacji $p$ jest **poprzednikiem**, a $q$ **następnikiem**. Symbol $\neg$ oznacza zaprzeczenie.

Ala uczestniczy w warsztacie, więc otrzymała identyfikator. Bartek nie otrzymał identyfikatora, więc nie może być uczestnikiem. Celina otrzymała identyfikator jako tłumaczka. Jej przypadek pokazuje, dlaczego obu rozumowań nie da się swobodnie odwracać.

## Dwie poprawne reguły

**Modus ponens** pozwala stwierdzić następnik po potwierdzeniu poprzednika.

$$
p\to q,\quad p \models q.
$$

Symbol $\models$ mówi, że z przesłanek po lewej wynika wniosek po prawej. Dla Ali znamy $p=1$. Gdyby $q=0$, reguła zostałaby złamana. Przy prawdziwej regule pozostaje $q=1$.

**Modus tollens** pozwala zaprzeczyć poprzednikowi po zaprzeczeniu następnikowi.

$$
p\to q,\quad \neg q \models \neg p.
$$

Dla Bartka znamy $q=0$. Gdyby był uczestnikiem, musiałby otrzymać identyfikator. Dlatego $p=0$. Ważne jest potwierdzenie, że identyfikatora nie wydano. Zgubienie go po odbiorze niczego takiego nie dowodzi.

## Jak odczytać dowód z jednej tabeli?

| Wiersz | $p$ | $q$ | $p\to q$ | $\neg p$ | $\neg q$ |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 1 | 1 | 1 |
| 2 | 0 | 1 | 1 | 1 | 0 |
| 3 | 1 | 0 | 0 | 0 | 1 |
| 4 | 1 | 1 | 1 | 0 | 0 |

Najpierw odrzucamy wiersz 3, bo we wszystkich rozumowaniach przesłanką jest prawdziwa implikacja. Potem korzystamy z drugiej przesłanki.

| Znany fakt | Pozostałe wiersze | Co wiadomo? |
| --- | --- | --- |
| $p$ | 4 | $q$ jest zawsze prawdziwe |
| $\neg q$ | 1 | $\neg p$ jest zawsze prawdziwe |
| $q$ | 2, 4 | $p$ może być fałszywe lub prawdziwe |
| $\neg p$ | 1, 2 | $q$ może być fałszywe lub prawdziwe |

Tabela obejmuje wszystkie cztery wartościowania dwóch zdań. W dwóch pierwszych przypadkach nie ma kontrprzykładu, więc reguły są poprawne dla dowolnych zdań klasycznych.

## Dwa błędy z jednym kontrprzykładem

**Potwierdzanie następnika** prowadzi od $p\to q$ i $q$ do nieuprawnionego wniosku $p$. Celina ma identyfikator, choć nie uczestniczy w zajęciach. To wiersz 2. Błąd polega na potraktowaniu warunku koniecznego jako wystarczającego.

**Zaprzeczanie poprzednikowi** prowadzi od $p\to q$ i $\neg p$ do nieuprawnionego wniosku $\neg q$. Ta sama tłumaczka nie jest uczestniczką, a jednak otrzymała identyfikator. Zawiodło założenie, że uczestnictwo jest jedyną drogą do jego otrzymania.

Oba wnioski dałoby się uzasadnić po dodaniu niezależnie potwierdzonej reguły $q\to p$. Razem z pierwszą tworzyłaby [równoważność z L05](rownowaznosc-tautologia-i-sprzecznosc.md). W naszym przykładzie przeczy jej przypadek Celiny.

## Decyzja przy wejściu

**Odpowiedź.** Sam identyfikator nie potwierdza uczestnictwa. Do wydania materiałów przeznaczonych dla uczestników potrzebna jest np. lista zapisów. Potwierdzone niewydanie identyfikatora wyklucza uczestnictwo przy założeniu bezwyjątkowej reguły. Jeśli lista wskazuje uczestnika bez wydanego identyfikatora, wiersz 3 sygnalizuje problem z regułą lub z zapisem danych.

**Zasada do zapamiętania.** Przy prawdziwej implikacji można przejść od potwierdzenia poprzednika do potwierdzenia następnika albo od zaprzeczenia następnika do zaprzeczenia poprzednika.

## Źródła

- Oscar Levin, *Discrete Mathematics: An Open Introduction*, [3.1, Propositional Logic, sprawdzanie reguł tabelą prawdy](https://discrete.openmathbooks.org/dmoi3/sec_propositional.html).
- Southern Methodist University, [Logic – Good and Bad, porównanie czterech schematów](https://www.physics.smu.edu/pseudo/examples_logic.html).

[Przejdź do ćwiczeń](../../cwiczenia/logika/modus-ponens-modus-tollens-i-typowe-bledy.Rmd)
