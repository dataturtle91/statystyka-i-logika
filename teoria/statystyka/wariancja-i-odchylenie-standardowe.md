# S07. Wariancja i odchylenie standardowe

**Na obu trasach przejazd trwa średnio 20 minut. Na przesiadkę mam 23 minuty. Czy obie trasy są równie dobrym wyborem?**

Po lekcji obliczysz wariancję i odchylenie standardowe, wybierzesz mianownik i przewidzisz skutek zmiany jednostki. Przydadzą się [populacja i próba z S01](populacja-proba-i-jednostka-obserwacji.md) oraz [średnia z S05](srednia-mediana-i-srednia-wazona.md).

## Dlaczego odległości od średniej podnosimy do kwadratu

Jedna obserwacja to czas jednego kursu w minutach. Rozpatrujemy wszystkie trzy kursy każdej trasy z wybranego poranka. Nie ma braków. Każdy kurs ma jednakową wagę.

| Trasa | Czasy (min) | Różnice względem 20 min | Kwadraty różnic (min²) |
| --- | --- | --- | --- |
| A | 18, 20, 22 | −2, 0, 2 | 4, 0, 4 |
| B | 14, 20, 26 | −6, 0, 6 | 36, 0, 36 |

Na obu trasach suma czasów wynosi 60 minut, więc średnia to $60/3=20$ minut. Suma różnic względem średniej wynosi zero nawet na trasie B. Ujemne i dodatnie różnice się znoszą. Po podniesieniu do kwadratu widać, że różnica 6 minut wnosi dziewięć razy tyle co różnica 2 minut.

**Wariancja populacji** to średnia kwadratów odchyleń od jej średniej. **Odchylenie standardowe** to nieujemny pierwiastek z wariancji. Dla całej populacji $N>0$ czasów $x_i$ o średniej $\mu$ zapisujemy

$$
\sigma^2=\frac{1}{N}\sum_{i=1}^{N}(x_i-\mu)^2,\qquad
\sigma=\sqrt{\sigma^2}.
$$

Znak $\sum$ oznacza, że dodajemy wkład każdego kursu. Dzielimy przez liczbę kursów, a pierwiastek przywraca pierwotną jednostkę.

1. Na trasie A suma kwadratów wynosi 8 min². Wariancja to $8/3\approx2{,}67$ min², a odchylenie $\sqrt{8/3}\approx1{,}63$ min.
2. Na trasie B suma kwadratów wynosi 72 min². Wariancja to $72/3=24$ min², a odchylenie $\sqrt{24}\approx4{,}90$ min. Odchylenie jest trzy razy większe, wariancja dziewięć razy większa.
3. Po przeliczeniu każdej minuty na 60 sekund różnice rosną 60 razy. Wariancja B wynosi wtedy $24\cdot60^2=86\,400$ s². Odchylenie to $60\sqrt{24}\approx293{,}94$ s. Zmienia się zapis tej samej zmienności.

## Kiedy odjąć jedynkę w mianowniku?

Jeżeli te kursy traktujemy jako próbę służącą do oszacowania wariancji szerszej populacji, zwykle stosujemy **wariancję z próby** $s^2$ i odchylenie $s$. Dla $n\geq2$ znanych pomiarów o średniej z próby $\bar{x}$ mamy

$$
s^2=\frac{\sum_{i=1}^{n}(x_i-\bar{x})^2}{n-1},\qquad s=\sqrt{s^2}.
$$

Odchylenia od obliczonej średniej muszą sumować się do zera. Gdy znamy dwa z trzech, trzecie jest już ustalone. Stąd dwa stopnie swobody. Przy niezależnym losowaniu z tego samego rozkładu o skończonej wariancji mianownik $n-1$ daje nieobciążony estymator wariancji. Oznacza to, że średnio po wielu takich próbach trafiamy w wariancję populacji. Ta gwarancja nie przenosi się automatycznie na pierwiastek $s$.

Dla A otrzymujemy $s^2=8/2=4$ min² i $s=2$ min. Dla B odpowiednio $36$ min² i $6$ min. Zmiana mianownika nie usuwa ryzyka, że jeden poranek słabo reprezentuje cały rozkład jazdy. Przy jednym pomiarze wariancja jednoelementowej populacji wynosi zero, a wariancja z próby jest nieokreślona. Braki pomijamy w sumie i liczebności, podając ich liczbę.

## Czy odchylenie wyznacza limit?

Na trasie A średnia powiększona o jedno odchylenie populacyjne wynosi około 21,63 minuty, a jeden kurs trwał 22 minuty. To kontrprzykład dla przekonania, że odchylenie standardowe wyznacza maksymalną odległość od średniej. Jest miarą zbiorczą. Jeśli liczy się konkretny termin, potrzebna jest też [liczebność przekroczeń z S04](liczebnosci-odsetki-i-dominanta.md).

**Odpowiedź.** W limicie 23 minut zmieściły się wszystkie trzy kursy A i dwa z trzech kursów B. Na podstawie tego poranka wybrałbym A. Do oceny ryzyka na przyszłość brakuje pomiarów z innych dni i czasu potrzebnego na zmianę peronu. **Podawaj odchylenie w jednostce danych, wariancję w jej kwadracie i wyjaśniaj, jaką zbiorowość opisujesz.**

## Źródło

OpenStax, *Introductory Statistics 2e*, [2.7 Measures of the Spread of the Data](https://openstax.org/books/introductory-statistics-2e/pages/2-7-measures-of-the-spread-of-the-data), wariancja i odchylenie dla próby oraz populacji.

[Przejdź do ćwiczeń](../../cwiczenia/statystyka/wariancja-i-odchylenie-standardowe.Rmd)
