# L06. Prawa de Morgana i upraszczanie warunków

**Paczka może wyjechać, jeśli jest opłacona i ma poprawny adres. Czy na liście wstrzymanych wystarczy umieścić paczki nieopłacone z błędnym adresem?**

Po lekcji zapiszesz zaprzeczenie warunku z „i” albo „lub”, uprościsz zagnieżdżoną regułę i sprawdzisz wynik tabelą prawdy. Przydadzą się [nawiasy z L03](nawiasy-i-kolejnosc-wykonywania-dzialan.md) oraz [równoważność z L05](rownowaznosc-tautologia-i-sprzecznosc.md).

## Wystarczy jedna przeszkoda

Rozpatrujemy paczki w chwili zamykania listy wysyłek. $p$ oznacza „paczka jest opłacona”, $q$ oznacza „adres jest poprawny”. Oba fakty znamy. Każdy ma wartość 1 (prawda) albo 0 (fałsz). To jedyne kryteria wysyłki.

Opłacona paczka z błędnym adresem daje $p=1$, $q=0$. Warunek wysyłki $p\land q$ ma wartość 0. Jego zaprzeczenie ma wartość 1, więc paczkę trzeba wstrzymać. Tymczasem warunek „nieopłacona i z błędnym adresem” daje $0\land1=0$. Takiej paczki zabrakłoby na liście. Błąd polega na założeniu, że do niespełnienia dwóch łącznych wymagań muszą zawieść oba.

## Dwa prawa de Morgana

Negacja całej koniunkcji oznacza, że zawodzi co najmniej jeden składnik. Negacja całej alternatywy oznacza, że zawodzą wszystkie możliwości.

$$
\neg(p\land q)\equiv\neg p\lor\neg q,
$$

$$
\neg(p\lor q)\equiv\neg p\land\neg q.
$$

Symbol $\neg$ oznacza zaprzeczenie, $\land$ koniunkcję, $\lor$ alternatywę dopuszczającą obie możliwości. Symbol $\equiv$ mówi, że strony mają tę samą wartość przy każdym wartościowaniu.

| $p$ | $q$ | $\neg(p\land q)$ | $\neg p\lor\neg q$ | $\neg(p\lor q)$ | $\neg p\land\neg q$ |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 1 | 1 | 1 |
| 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 | 0 |

Kolumny trzecia i czwarta zgadzają się w każdym wierszu. Tak samo piąta i szósta. Cztery wiersze obejmują wszystkie pary wartości, co dowodzi obu praw w logice klasycznej. W drugim prawie dobrym przykładem jest możliwość kontaktu telefonicznego lub mailowego. Dopiero brak obu dróg uniemożliwia taki kontakt.

## Dwa poziomy nawiasów

Punkt odbioru pozwala odebrać przesyłkę po okazaniu kodu lub dokumentu, o ile nie ma blokady. Niech $k$ oznacza poprawny kod, $d$ ważny dokument, a $b$ aktywną blokadę. Wszystkie trzy informacje są znane. Warunek wydania ma postać $(k\lor d)\land\neg b$.

1. Lista odmów wymaga zaprzeczenia **całej** reguły. Otrzymujemy $\neg((k\lor d)\land\neg b)$. Zewnętrzny spójnik w nawiasie to „i”.
2. Pierwsze prawo daje $\neg(k\lor d)\lor\neg\neg b$. Wystarczy problem z potwierdzeniem tożsamości albo blokada. Podwójne zaprzeczenie $\neg\neg b$ ma tę samą wartość co $b$.
3. Drugie prawo pozwala rozwinąć pierwszy składnik. Ostatecznie odmowę opisuje $(\neg k\land\neg d)\lor b$. W tej postaci od razu widać dwie możliwe przyczyny odmowy.

Osoba z ważnym dokumentem, bez kodu i bez blokady otrzyma przesyłkę. We wzorze odmowy mamy $(1\land0)\lor0=0$. Po włączeniu blokady wynik zmienia się na 1 nawet przy ważnym dokumencie.

## Co z informacją, której brakuje?

Przy kompletnych danych każda paczka albo wyjedzie, albo zostanie wstrzymana. Jeśli jednak adres czeka na sprawdzenie, zapis „adres błędny” wykracza poza to, co wiemy. Tabela dwuwartościowa nie opisuje stanu niewiedzy. Osobna lista braków pozwala ustalić, ile decyzji pozostało otwartych, jak przy [brakach danych z S03](../statystyka/braki-danych-i-duplikaty.md).

**Odpowiedź.** Wystarczy brak opłaty lub błędny adres. Lista wymagająca obu przeszkód pomija dwa rodzaje paczek. **Przesuwając negację przez nawias, zamień spójnik i zaneguj oba składniki. Przy kolejnych nawiasach powtórz ten krok od zewnątrz do środka.**

## Źródła

- Oscar Levin, [Propositional Logic, De Morgan’s Laws](https://discrete.openmathbooks.org/dmoi3/sec_propositional.html).
- Clayton Cafiero, University of Vermont, [Propositional logic, De Morgan’s Laws](https://www.uvm.edu/~cbcafier/cs-fundamentals/05_logic/propositional_logic.html).

[Przejdź do ćwiczeń](../../cwiczenia/logika/prawa-de-morgana-i-upraszczanie-warunkow.Rmd)
