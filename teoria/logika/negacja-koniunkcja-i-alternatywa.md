# L02. Negacja, koniunkcja i alternatywa

**Na prom można wejść z biletem papierowym lub elektronicznym. Co z pasażerem, który ma obie wersje?**

Po tej lekcji odczytasz tabelę prawdy i rozróżnisz „co najmniej jeden” od „dokładnie jeden”. Przyda się pojęcie [wartości logicznej z L01](zdanie-logiczne-i-wartosc-logiczna.md).

## Dwa zdania, cztery możliwości

Rozpatrujemy jednego pasażera w chwili kontroli. Znamy odpowiedzi na oba pytania o ważne bilety. Przyjmijmy dwa oznaczenia.

- $p$ oznacza „pasażer ma ważny bilet papierowy”.
- $q$ oznacza „pasażer ma ważny bilet elektroniczny”.

**Spójnik logiczny** pozwala zbudować zdanie, którego wartość zależy od wartości zdań składowych.

| Nazwa | Zapis | Kiedy wynik jest prawdziwy? |
| --- | --- | --- |
| Negacja | $\neg p$ | Gdy $p$ jest fałszywe. |
| Koniunkcja | $p \land q$ | Gdy oba zdania są prawdziwe. |
| Alternatywa nierozłączna | $p \lor q$ | Gdy co najmniej jedno zdanie jest prawdziwe. |
| Alternatywa rozłączna (XOR) | $p \oplus q$ | Gdy dokładnie jedno zdanie jest prawdziwe. |

## Jak czytać tabelę prawdy

W tabeli **1** oznacza prawdę, a **0** fałsz. Pierwsze dwie kolumny opisują stan biletów, kolejne pokazują wartości zdań złożonych.

| $p$ | $q$ | $\neg p$ | $p \land q$ | $p \lor q$ | $p \oplus q$ |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 | 0 |

W drugim wierszu pasażer ma tylko bilet elektroniczny. Zdanie „nie ma papierowego” jest prawdziwe. Wymóg obu wersji nie jest spełniony. Zarówno „co najmniej jedna”, jak i „dokładnie jedna” pozwalają wejść.

W ostatnim wierszu pasażer ma oba bilety. Tylko tutaj dwie alternatywy dają różne wyniki. Można to też wyrazić wzorem

$$
p \oplus q \equiv (p \lor q) \land \neg(p \land q).
$$

Symbol $\equiv$ oznacza, że obie strony mają zawsze tę samą wartość logiczną. Warunek $p \lor q$ wymaga co najmniej jednej wersji biletu, a $\neg(p \land q)$ wyklucza posiadanie obu naraz.

## Dwie pułapki językowe

**„Nie ma papierowego”** nie oznacza „nie ma żadnego”. Pasażer z drugiego wiersza jest kontrprzykładem. Żeby wykluczyć obie wersje, trzeba stwierdzić brak każdej z nich.

**„Lub”** w mowie potocznej bywa nieprecyzyjne. W logice symbol $\lor$ dopuszcza obie możliwości jednocześnie. Przy wyborze jednego z dwóch upominków regulamin może wymagać dokładnie jednej opcji. Wtedy pasuje $\oplus$.

Dla dwóch zdań dwuwartościowych są $2^2=4$ możliwe pary wartości. Tabela obejmuje je wszystkie, więc rozstrzyga porównanie reguł dla dowolnych takich zdań. Samo sprawdzenie czterech losowo wybranych pasażerów mogłoby pominąć któryś przypadek.

## Od regulaminu do warunku

Biblioteka wysyła przypomnienie osobom, które przetrzymują książkę, ale jeszcze jej nie oddały. Precyzyjniej, w chwili sporządzania listy termin zwrotu już minął i biblioteka nie zarejestrowała zwrotu. Zakładamy kompletny rejestr.

1. Rozdzielamy dwa fakty. Niech $a$ oznacza „termin już minął”, a $b$ oznacza „zwrot zarejestrowano”.
2. Negacja dotyczy tylko zwrotu, więc zapisujemy $\neg b$.
3. Słowo „ale” wyraża tutaj dodatkowy warunek. Cała reguła ma postać $a \land \neg b$.
4. Dla książki oddanej wczoraj po terminie oba fakty są prawdziwe. Wynik to $1 \land 0=0$. Błędna reguła $a \lor \neg b$ wysłałaby kolejne przypomnienie po zwrocie.

W praktyce wiadomość może dotyczyć kilku książek. Gdy wysyłamy jedno przypomnienie na czytelnika, po sprawdzeniu warunku dla każdej książki grupujemy wyniki według osoby. To ten sam wybór [jednostki analizy co w S01](../statystyka/populacja-proba-i-jednostka-obserwacji.md).

## Dlaczego „lub” może zawyżyć sumę

Na dziesięciu pasażerów sześciu ma papierową wersję biletu, pięciu elektroniczną, a trzech obie. Dodanie liczebności daje jedenaście, bo trzy osoby policzyliśmy dwa razy. Warunek $p \lor q$ spełnia $6+5-3=8$ osób. Warunek $p \oplus q$ spełnia $8-3=5$ osób. Tabela prawdy ustala, które przypadki wliczyć. Liczebności mówią, ile razy każdy z nich wystąpił.

**Odpowiedź.** Jeśli regulamin wymaga co najmniej jednej ważnej wersji biletu, pasażer z obiema wersjami może wejść. Warunek „dokładnie jedna” wykluczyłby go. Przy przekładaniu regulaminu na formułę warto sprawdzić szczególnie przypadki „oba” i „żaden”.

## Źródło

Oscar Levin, *Discrete Mathematics: An Open Introduction*, [Mathematical Statements](https://discrete.openmathbooks.org/dmoi3/sec_intro-statements.html) — spójniki logiczne i znaczenie alternatywy.

[Przejdź do ćwiczeń](../../cwiczenia/logika/negacja-koniunkcja-i-alternatywa.Rmd)
