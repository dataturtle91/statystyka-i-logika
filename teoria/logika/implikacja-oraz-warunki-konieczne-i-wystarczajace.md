# L04. Implikacja oraz warunki konieczne i wystarczające

**Pasażerka ma prawo do ulgi, ale kupiła bilet pełnopłatny. Czy złamała zasadę „Jeżeli pasażer korzysta z ulgi, to ma do niej uprawnienie”?**

Po lekcji rozpoznasz kierunek implikacji, nazwiesz warunek konieczny i wystarczający oraz wskażesz naruszenie reguły. Przydadzą się [spójniki z L02](negacja-koniunkcja-i-alternatywa.md) i [grupowanie warunków z L03](nawiasy-i-kolejnosc-wykonywania-dzialan.md).

## Kogo dotyczy wymóg?

Rozpatrujemy pojedyncze kontrole biletów. Podczas każdej znamy dwa fakty dotyczące tej samej osoby, tej samej ulgi i chwili przejazdu. Oznaczamy prawdę przez 1, fałsz przez 0.

- $p$ oznacza „pasażer korzysta z ulgi”.
- $q$ oznacza „pasażer ma ważne uprawnienie do tej ulgi”.

Osoba z biletem pełnopłatnym może mieć uprawnienie albo go nie mieć. W obu przypadkach nie skorzystała z ulgi, więc ten konkretny wymóg nie daje podstaw do zakwestionowania przejazdu.

**Implikacja materialna** $p\to q$ to zdanie „jeżeli $p$, to $q$”. Zdanie $p$ nazywamy poprzednikiem, a $q$ następnikiem. Implikacja jest fałszywa dokładnie wtedy, gdy poprzednik jest prawdziwy i następnik fałszywy. Przy fałszywym poprzedniku jest prawdziwa niezależnie od następnika. Mówimy wtedy o prawdziwości pustej.

| $p$ | $q$ | Reguła $p\to q$ | Naruszenie $p\land\neg q$ | Odwrotność $q\to p$ |
| --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 0 | 1 |

## Dwie drogi do tej samej decyzji

Dla pasażera z ulgą bez uprawnienia mamy $p=1$ i $q=0$.

1. Brak uprawnienia daje $\neg q=1$. Warunek naruszenia $p\land\neg q$ przyjmuje wartość $1\land1=1$. To przypadek do wyjaśnienia.
2. Zgodność z regułą można wyrazić jako $\neg p\lor q$. Daje to $0\lor0=0$. Pasażer ani nie zrezygnował z ulgi, ani nie ma do niej prawa.
3. Dla pasażerki z początku lekcji otrzymujemy $\neg p\lor q=1\lor1=1$. Warunek naruszenia wynosi $0\land0=0$. Ten przypadek jest zgodny z regułą.

W każdym z czterech wierszy prawdziwa jest dokładnie jedna z dwóch ocen, zgodność lub naruszenie. Zapisujemy to jako

$$
(p\to q)\equiv(\neg p\lor q),\qquad
\neg(p\to q)\equiv(p\land\neg q).
$$

Symbol $\equiv$ oznacza zgodność wartości przy każdym wartościowaniu. Cztery wiersze wyczerpują wszystkie $2^2$ możliwości, więc wystarczają do dowodu obu zależności w logice klasycznej.

## W którą stronę biegnie warunek?

Jeżeli zakładamy przestrzeganie reguły $p\to q$, wykluczamy trzeci wiersz tabeli. Pozostałe trzy pokazują dwie strony tego samego wymogu.

- $q$ jest **konieczne dla** $p$. Z ulgi wolno korzystać **tylko wtedy, gdy** ma się uprawnienie.
- $p$ jest **wystarczające dla** $q$. Wśród przejazdów zgodnych z regułą informacja o skorzystaniu z ulgi wystarcza do wywnioskowania, że pasażer ma uprawnienie. Zakup biletu ulgowego sam w sobie nie nadaje uprawnień.

Odwrócenie strzałki daje $q\to p$. Taka zasada nakazywałaby każdej uprawnionej osobie skorzystać z ulgi. Pasażerka z drugiego wiersza spełnia pierwotną regułę, a łamie odwrotną. Błąd polega na potraktowaniu warunku koniecznego jako wystarczającego do stwierdzenia, że ktoś faktycznie wybrał ulgę.

## Decyzja kontrolera

Do wyjaśnienia trafiają przypadki z trzeciego wiersza. Jeśli rejestr zawiera wyłącznie bilety pełnopłatne, wszystkie kontrole spełniają regułę, ale żadna nie pokazuje, jak sprawdzano korzystających z ulgi. [Odsetek z S04](../statystyka/liczebnosci-odsetki-i-dominanta.md) naruszeń wśród korzystających z ulgi ma wtedy zerowy mianownik. Nie można podać 0%.

Brak wpisu o uprawnieniu wymaga osobnego sprawdzenia. Dopóki nie wiemy, czy uprawnienie istnieje, nie możemy utożsamiać braku informacji z $q=0$. Nawet pełna zgodność w skontrolowanej próbie nie dowodzi zgodności wszystkich przyszłych przejazdów.

**Odpowiedź.** Pasażerka mogła zapłacić pełną cenę. **Szukając kontrprzykładu dla „jeżeli…, to…”, szukaj spełnionego poprzednika i niespełnionego następnika w tym samym przypadku.**

## Źródło

Oscar Levin, *Discrete Mathematics: An Open Introduction*, [Mathematical Statements](https://discrete.openmathbooks.org/dmoi3/sec_intro-statements.html), fragmenty o implikacji, zdaniu odwrotnym i warunkach koniecznych oraz wystarczających.

[Przejdź do ćwiczeń](../../cwiczenia/logika/implikacja-oraz-warunki-konieczne-i-wystarczajace.Rmd)
