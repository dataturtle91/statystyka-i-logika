# S05. Średnia, mediana i średnia ważona

**Cztery przejazdy trwały po kilkanaście minut. Piąty trwał 98 minut. Jaką liczbę podać pasażerowi, a jaką wykorzystać do planowania łącznego czasu pracy kierowcy?**

Po lekcji dobierzesz miarę do pytania i odtworzysz średnią z wyników grup. Przydadzą się [rodzaje zmiennych z S02](rodzaje-zmiennych-i-skale-pomiaru.md) i [liczebności z S04](liczebnosci-odsetki-i-dominanta.md).

## Co znaczy „przeciętnie”?

Jeden pomiar opisuje czas jednego zakończonego przejazdu w minutach. Każdy kurs liczymy raz. Cztery pierwsze czasy, od najkrótszego do najdłuższego, to 10, 12, 14 i 16. Razem dają 52 minuty. Gdyby ten czas rozdzielić po równo, na każdy kurs przypadłoby 13 minut. Tyle samo otrzymujemy w połowie drogi między dwiema środkowymi wartościami, 12 i 14. Po dopisaniu piątej podróży odpowiedzi się rozchodzą.

**Średnia arytmetyczna** z $n>0$ znanych pomiarów $x_1,\ldots,x_n$ wynosi

$$
\bar{x}=\frac{x_1+\cdots+x_n}{n}.
$$

Każda minuta zwiększa sumę o tyle samo, niezależnie od tego, którego kursu dotyczy. Mnożąc średnią przez liczbę uwzględnionych kursów, odzyskujemy ich łączny czas.

**Mediana** dzieli uporządkowane dane tak, że co najmniej połowa wartości jest od niej nie większa i co najmniej połowa nie mniejsza. Dla nieparzystej liczby pomiarów wybieramy środkową pozycję. Dla parzystej liczby czasów przyjmujemy średnią dwóch środkowych wartości. Wynik może nie występować wśród pomiarów.

| Znane czasy (min) | Suma (min) | Średnia (min) | Mediana (min) |
| --- | ---: | ---: | ---: |
| 10, 12, 14, 16 | 52 | 13 | 13 |
| 10, 12, 14, 16, 98 | 150 | 30 | 14 |

1. Piąty przejazd podnosi sumę do $52+98=150$ minut. Równy podział daje $150/5=30$ minut na kurs. Cztery z pięciu przejazdów były krótsze od średniej.
2. Środkowa jest teraz trzecia pozycja, czyli 14 minut. Gdyby ostatni kurs trwał 198 minut, nadal byłby ostatni, więc mediana pozostałaby równa 14. Średnia wzrosłaby o $100/5=20$ minut.
3. Iloczyn $5\cdot14=70$ minut zaniżyłby łączny czas o 80 minut. Mediana dobrze opisuje środek uporządkowanych czasów, lecz nie zachowuje ich sumy.

## Gdy dostępne są tylko podsumowania

Kierownik dostał dwa raporty. Pierwszy obejmuje cztery kursy ze średnią 13 minut, drugi jeden kurs ze średnią 98 minut. Prosta średnia raportów to $(13+98)/2=55{,}5$ minuty. To wynik dla dwóch raportów o jednakowym znaczeniu. Założenie, że każdy raport reprezentuje tyle samo kursów, jest fałszywe.

**Średnia ważona** przypisuje wartości $a_j$ wagę $w_j$. Wagi są nieujemne i przynajmniej jedna musi być dodatnia. Dla $k$ grup otrzymujemy

$$
\bar{x}_w=\frac{\sum_{j=1}^k w_j a_j}{\sum_{j=1}^k w_j}
=\frac{4\cdot13+1\cdot98}{4+1}=30\ \text{min}.
$$

Znak $\sum$ oznacza dodawanie po wszystkich grupach. Tu każda średnia razy liczebność odtwarza czas danej grupy. Grupy muszą rozdzielać te same przejazdy bez pominięć i podwójnego liczenia. Potrzebne są średnie sprzed zaokrąglenia.

Jeśli w pierwszym raporcie jest też szósty kurs bez pomiaru, jego czas pozostaje nieznany. Waga pierwszej średniej nadal wynosi 4. Wynik 30 minut dotyczy pięciu zmierzonych kursów. [Brak z S03](braki-danych-i-duplikaty.md) może dotyczyć wyjątkowo długiej podróży. Sama średnia znanych czasów nie rozstrzyga, ile trwało wszystkich sześć.

## Decyzja

**Pasażerowi podałbym medianę 14 minut i ostrzeżenie o przejeździe trwającym 98 minut.** Kierowca spędził w trasie 150 minut, średnio 30 minut na kurs. Do prognozy kolejnej zmiany przyda się informacja, czy przyczyna długiego przejazdu może się powtórzyć.

**Gdy liczy się suma, zachowaj wagę każdej obserwacji. Gdy liczy się środek uporządkowanych danych, zacznij od mediany.** Żadna z tych liczb nie gwarantuje czasu konkretnej następnej podróży.

## Źródła

- OpenStax, *Introductory Statistics 2e*, [2.5 Measures of the Center of the Data](https://openstax.org/books/introductory-statistics-2e/pages/2-5-measures-of-the-center-of-the-data).
- NIST, [Weighted Mean](https://www.itl.nist.gov/div898/software/dataplot/refman2/ch2/weigmean.pdf), wzór na średnią ważoną.

[Przejdź do ćwiczeń](../../cwiczenia/statystyka/srednia-mediana-i-srednia-wazona.Rmd)
