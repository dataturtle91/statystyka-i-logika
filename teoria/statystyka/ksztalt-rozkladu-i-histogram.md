# S08. Kształt rozkładu i histogram

**Na wykresie czasów podróży widać dwie grupy. Po zmianie szerokości słupków przerwa między nimi znika. Który wykres pokazać osobie układającej rozkład jazdy?**

Po lekcji odtworzysz histogram z listy pomiarów, rozpoznasz skupienia i sprawdzisz wpływ granic przedziałów. Przydadzą się [liczebności z S04](liczebnosci-odsetki-i-dominanta.md) oraz [miary środka z S05](srednia-mediana-i-srednia-wazona.md).

## Co ukrywa mediana

Każda obserwacja to czas jednego przejazdu w minutach. Mamy dwanaście kompletnych pomiarów z jednego dnia, uporządkowanych rosnąco.

$$
2,\ 4,\ 5,\ 6,\ 7,\ 9,\ 20,\ 21,\ 22,\ 24,\ 26,\ 28.
$$

Mediana to $(9+20)/2=14{,}5$ minuty. Żaden przejazd nie trwał nawet w przybliżeniu tyle. Sześć czasów mieści się poniżej 10 minut, sześć osiąga co najmniej 20 minut. Żeby dostrzec przerwę, potrzebujemy informacji o rozmieszczeniu obserwacji.

**Rozkład empiryczny** opisuje, jakie wartości wystąpiły i jak często. **Histogram** przedstawia ten rozkład w przedziałach liczbowych. Na osi poziomej leżą przedziały, a pola stykających się prostokątów są proporcjonalne do liczebności. Przy równych szerokościach za wysokość można przyjąć liczbę obserwacji. Pusty przedział zachowuje na osi swoje miejsce.

## Sześć przedziałów po pięć minut

Przyjmujemy przedziały lewostronnie domknięte $[a,b)$. Należą do nich czasy $x$ spełniające $a\leq x<b$. Zakres od 0 do poniżej 30 minut obejmuje wszystkie dane w przykładzie. Czas równy 30 wymagałby kolejnego przedziału.

| Przedział (min) | Czasy (min) | Liczebność |
| --- | --- | ---: |
| $[0,5)$ | 2, 4 | 2 |
| $[5,10)$ | 5, 6, 7, 9 | 4 |
| $[10,15)$ | brak przejazdów | 0 |
| $[15,20)$ | brak przejazdów | 0 |
| $[20,25)$ | 20, 21, 22, 24 | 4 |
| $[25,30)$ | 26, 28 | 2 |

1. Czas 5 minut rozpoczyna drugi przedział. Podobnie 20 minut trafia do piątego. Wspólna granica należy zawsze do jednego przedziału.
2. Suma wysokości to $2+4+0+0+4+2=12$. Każdy znany przejazd ma swoje miejsce. Gdyby brakowało czasu, wykazalibyśmy go osobno. Zero obserwacji w przedziale oznacza, że żaden znany czas tam nie trafił.
3. Dwa najwyższe słupki rozdziela pusty odcinek od 10 do 20 minut. To obraz dwóch skupień. Wysokość 4 w drugim przedziale oznacza cztery różne przejazdy. Żaden pojedynczy czas nie występuje cztery razy.

## Dwa przedziały po piętnaście minut

Po połączeniu trzech sąsiednich przedziałów dostajemy $2+4+0=6$ przejazdów w $[0,15)$ i $0+4+2=6$ w $[15,30)$. Dwa słupki mają równą wysokość. Wniosek „czasy wypełniają cały zakres równomiernie” wymagałby wiedzy o rozmieszczeniu pomiarów **wewnątrz** słupków. Pierwotna lista z jedenastominutową różnicą między 9 a 20 jest kontrprzykładem.

Również przesunięcie początku podziału może zmienić kształt. Warto porównać kilka rozsądnych ustawień. Bardzo wąskie przedziały potrafią rozbić niewielką próbę na wiele pojedynczych słupków.

### Kiedy wysokość nie wystarcza

Gdy przedziały mają różne szerokości, na osi pionowej można umieścić **gęstość częstości względnej**

$$
d_i=\frac{n_i}{n\,h_i}.
$$

Liczba $n_i$ to liczebność przedziału, $n>0$ to liczba znanych obserwacji, a $h_i>0$ to szerokość przedziału. Pole $d_i h_i=n_i/n$ daje udział obserwacji. Przykładowo przedziały $[0,10)$ i $[10,30)$ zawierają po sześć czasów. Pierwszy ma gęstość $0{,}05$ na minutę, drugi $0{,}025$ na minutę. Dwukrotnie szerszy słupek jest o połowę niższy i oba zajmują pole $0{,}5$.

## Jak odczytać kształt

W rozkładzie w przybliżeniu symetrycznym lewa i prawa strona są podobne. Przy asymetrii prawostronnej dłuższy ogon ciągnie się ku dużym wartościom, przy lewostronnej ku małym. Kilka wyraźnych szczytów może skłonić do porównania grup, na przykład kursów bezpośrednich i z przesiadką. Sam kształt nie dowodzi istnienia dwóch tras ani przyczyny różnic.

**Odpowiedź.** Układającemu rozkład pokazałbym podział co 5 minut obok podziału co 15 minut oraz listę czasów. Przed zmianą rozkładu sprawdziłbym trasy, godziny i kolejne dni. **Wniosek o kształcie sprawdź na surowych wartościach i przy innym podziale osi.**

## Źródła

NIST, *e-Handbook of Statistical Methods*, [1.3.3.14 Histogram](https://www.itl.nist.gov/div898/handbook/eda/section3/histogra.htm) oraz [przykład histogramu z dwoma szczytami](https://www.itl.nist.gov/div898/handbook/eda/section3/eda33e5.htm).

[Przejdź do ćwiczeń](../../cwiczenia/statystyka/ksztalt-rozkladu-i-histogram.Rmd)
