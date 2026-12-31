# L03. Nawiasy i kolejność wykonywania działań

**W sobotę o 10.00 pasażer z biletem jednorazowym chce przewieźć rower bez dopłaty. Na plakacie widzi napis „W weekend lub od 18.00 z biletem miesięcznym”. Czy potrzebuje biletu miesięcznego także w sobotę?**

Po lekcji zapiszesz obie interpretacje, ustalisz zakres każdego warunku i znajdziesz przypadki, w których decyzje się różnią. Przydadzą się [spójniki z L02](negacja-koniunkcja-i-alternatywa.md).

## Dwa możliwe regulaminy

Rozpatrujemy przejazdy z ważnym biletem. Liczy się lokalny dzień i godzina rozpoczęcia przejazdu. Każde z trzech zdań ma jedną z dwóch wartości, prawdę (1) lub fałsz (0).

- $w$ oznacza „jest sobota lub niedziela”.
- $g$ oznacza „jest co najmniej 18.00, jeszcze przed północą”.
- $b$ oznacza „pasażer ma bilet miesięczny”.

W pierwszej wersji w weekend korzystają wszyscy. Poza weekendem trzeba rozpocząć podróż od 18.00 i mieć bilet miesięczny. W drugiej wersji bilet miesięczny jest wymagany zawsze, a wystarczy jedna z dwóch okoliczności czasowych. Oznaczmy decyzje odpowiednio przez $A$ i $B$.

$$
A=w\lor(g\land b),\qquad B=(w\lor g)\land b.
$$

W sobotę o 10.00 z biletem jednorazowym mamy $w=1$, $g=0$, $b=0$.

1. W $A$ warunek wieczorny daje $0\land0=0$. Pozostaje $1\lor0=1$. Sam weekend wystarcza do zwolnienia z dopłaty.
2. W $B$ pora przejazdu spełnia wymóg, bo $1\lor0=1$. Jednak $1\land0=0$. Brakuje wymaganego biletu.

## Co wiąże się najmocniej

**Pierwszeństwo spójników** to umowa, jak odtworzyć grupowanie w zapisie bez nawiasów. Nawiasy wyznaczają podformułę, którą traktujemy jako całość. W tej lekcji przyjmujemy następującą kolejność od najsilniej wiążącego spójnika.

| Pierwszeństwo | Spójnik | Jak odczytać zapis |
| --- | --- | --- |
| 1 | negacja $\neg$ | $\neg w\land g$ oznacza $(\neg w)\land g$ |
| 2 | koniunkcja $\land$ | $w\lor g\land b$ oznacza $w\lor(g\land b)$ |
| 3 | alternatywa $\lor$ | łączy gotowe części, jeśli nawiasy nie stanowią inaczej |

Dlatego zapis bez nawiasów w drugim wierszu wyraża $A$. Umowa o symbolach nie rozstrzyga, co autor plakatu miał na myśli. Równie ważny jest zakres negacji. W poniedziałek wieczorem „nie jest weekendem lub jest wieczór” jest prawdziwe, bo $(\neg 0)\lor1=1$. Zaprzeczenie całego warunku czasowego daje $\neg(0\lor1)=0$.

## Które przejazdy zmienią decyzję?

| $w$ | $g$ | $b$ | $g\land b$ | $w\lor g$ | $A$ | $B$ |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 0 | 0 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 | 1 | 1 |

Różnią się wiersze piąty i siódmy. W obu jest weekend i pasażer nie ma biletu miesięcznego. Godzina nie zmienia tej różnicy. Gdy $w=0$, obie reguły wymagają $g\land b$. Gdy $w=1$, pierwsza daje zawsze 1, a druga przyjmuje wartość $b$.

Przekonanie „wystarczy sprawdzić przejazdy po 18.00 w dni robocze” opiera się na założeniu, że te przejazdy ujawnią każdy skutek przesunięcia nawiasu. Sobotni poranek z początku lekcji jest kontrprzykładem. Pełna tabela obejmuje $2^3=8$ wartościowań i dowodzi, że znaleźliśmy wszystkie różnice dla tych trzech zdań dwuwartościowych.

Dwie różnice na osiem kombinacji nie oznaczają zmiany dla 25% pasażerów. Każda kombinacja może wystąpić inną liczbę razy. Do obliczenia [odsetka z S04](../statystyka/liczebnosci-odsetki-i-dominanta.md) potrzebujemy liczebności w rzeczywistym rejestrze.

**Odpowiedź.** Według $A$ rower jedzie bez dopłaty, według $B$ dopłata jest konieczna. Jeśli przewoźnik zamierza stosować $B$, może napisać „Oferta tylko z biletem miesięcznym. Obowiązuje przez cały weekend oraz w pozostałe dni od 18.00”. **Wspólny wymóg powinien obejmować całą grupę możliwości.**

## Źródło

Clayton Cafiero, University of Vermont, [Propositional logic](https://www.uvm.edu/~cbcafier/cs-fundamentals/05_logic/propositional_logic.html), fragmenty o pierwszeństwie spójników i tabelach prawdy.

[Przejdź do ćwiczeń](../../cwiczenia/logika/nawiasy-i-kolejnosc-wykonywania-dzialan.Rmd)
