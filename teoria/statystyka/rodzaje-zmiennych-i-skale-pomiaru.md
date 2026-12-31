# S02. Rodzaje zmiennych i skale pomiaru

**Dwie podróże trwały 10 i 20 minut. Jedna odbyła się linią 10, druga linią 20. Czy obie średnie równe 15 mówią coś o podróży?**

Po tej lekcji rozpoznasz, kiedy liczby nazywają kategorie, kiedy wyrażają kolejność, a kiedy mierzą wielkość. Przyda się pojęcie [jednostki obserwacji z S01](populacja-proba-i-jednostka-obserwacji.md).

## Co opisuje kolumna

**Zmienna** to cecha, której wartość ustalamy dla każdej jednostki obserwacji. Poniżej jednostką jest jeden przejazd pasażera. Oba wiersze są kompletne.

| Linia | Ocena podróży | Temperatura w pojeździe | Czas przejazdu |
| --- | --- | --- | --- |
| 10 | dobra | 18 °C | 10 min |
| 20 | bardzo dobra | 20 °C | 20 min |

Linia i ocena są zmiennymi **jakościowymi**. Przypisują przejazd do kategorii. Temperatura i czas są **ilościowe**. Określają, ile wynosi mierzona wielkość.

Wśród zmiennych ilościowych warto odróżnić dwie sytuacje.

- **Dyskretna** przyjmuje oddzielne wartości. Liczba przesiadek może wynieść 0, 1 lub 2. Pół przesiadki nie jest możliwym wynikiem zliczania.
- **Ciągła** może w modelu przyjąć dowolną wartość z pewnego przedziału. Podróż może trwać 10 minut i 12 sekund, nawet gdy zapisano 10 minut. Zaokrąglenie zmienia dokładność zapisu.

## Cztery skale pomiaru

Skala określa, jakie porównania zachowują sens przy zmianie sposobu zapisu. Każdy kolejny wiersz dodaje możliwość do poprzednich.

| Skala | Co możemy ustalić? | Przykład | Sensowne podsumowanie |
| --- | --- | --- | --- |
| Nominalna | Czy kategorie są takie same? | Numer linii | Liczba przejazdów każdą linią |
| Porządkowa | Która wartość jest wyżej? | Słaba, przeciętna, dobra, bardzo dobra | Odsetek ocen co najmniej dobrych |
| Przedziałowa (interwałowa) | O ile różnią się wartości? | Temperatura w °C | Różnica temperatur, średnia temperatura |
| Ilorazowa (stosunkowa) | Ile razy większa jest jedna wartość od drugiej? | Czas trwania w minutach | Średni czas, stosunek czasów |

### Dlaczego zero ma znaczenie

Podróż trwająca 20 minut trwa dwa razy dłużej niż podróż 10-minutowa. Po przeliczeniu na sekundy stosunek pozostaje taki sam, bo $1200/600=2$. Zero minut oznacza brak upływu czasu.

W skali Celsjusza zero jest umownym punktem odniesienia. Temperatury 10 °C i 20 °C różnią się o 10 stopni. Po przeliczeniu na kelwiny dostajemy 283,15 K i 293,15 K. Różnica nadal wynosi 10 jednostek, ale iloraz jest bliski jedności. Stwierdzenie „dwa razy cieplej” na podstawie liczb w °C byłoby mylące.

### Pułapka kodowania kategorii

Przypiszmy ocenom „słaba”, „przeciętna” i „dobra” kolejno liczby 1, 2 i 3. Średnia ze słabej i dobrej wynosi 2, tyle samo co z dwóch przeciętnych. Jeśli zachowamy kolejność i użyjemy kodów 1, 2 i 9, pierwsza średnia wzrośnie do 5, druga pozostanie równa 2. Opinie pasażerów się nie zmieniły. Sama kolejność nie uzasadnia założenia o równych odstępach między ocenami.

## Które miary zachowują sens?

„Tak” w tabeli oznacza, że sama skala pozwala interpretować miarę. Przy wyborze podsumowania nadal liczą się pytanie, rozkład wartości i braki danych.

| Miara | Nominalna | Porządkowa | Przedziałowa | Ilorazowa |
| --- | :---: | :---: | :---: | :---: |
| Dominanta, czyli najczęstsza wartość | tak | tak | tak | tak |
| Mediana, czyli środek uporządkowanych danych | — | tak | tak | tak |
| Średnia arytmetyczna | — | — | tak | tak |
| Odchylenie standardowe, czyli miara rozrzutu wokół średniej | — | — | tak | tak |
| Współczynnik zmienności, czyli rozrzut względem średniej | — | — | — | warunkowo |

Przy czterech ocenach „słaba, przeciętna, dobra, dobra” środkowe kategorie to „przeciętna” i „dobra”. Można podać obie. Uśrednienie ich kodów wprowadziłoby dodatkowe założenie o odstępach między kategoriami.

Współczynnik zmienności $CV=s/\bar{x}$ dzieli odchylenie standardowe $s$ przez średnią $\bar{x}$. Nadaje się do porównań dodatnich wielkości z naturalnym zerem i średnią dostatecznie odległą od zera. Dla średniej 20 minut i odchylenia 4 minuty otrzymujemy $4/20=20\%$. Po przeliczeniu na sekundy wynik nadal wynosi $240/1200=20\%$. Przy średniej równej zero iloraz nie istnieje.

## Jak raportować opinie

Kierownik chce wiedzieć, czy co najmniej połowa ankietowanych oceniła przejazd dobrze lub bardzo dobrze. Każda z pięciu osób odpowiedziała raz. Dwie oceny są dobre, jedna bardzo dobra, dwie słabe. Trzy spełniają warunek, więc udział wynosi $3/5=60\%$. Do tej decyzji wystarcza kolejność ocen. Gdy jedna osoba wypełnia kilka ankiet, trzeba jeszcze rozstrzygnąć, czy raport dotyczy osób, czy odpowiedzi. To problem [jednostki analizy z S01](populacja-proba-i-jednostka-obserwacji.md).

**Odpowiedź.** Średni czas obu podróży wynosi 15 minut. „Średnia linia 15” jest skutkiem numeracji. Po przemianowaniu linii 20 na 80 otrzymalibyśmy 45, choć oba przejazdy pozostałyby takie same. Dobrym sprawdzianem miary jest próba zmiany zapisu, która zachowuje znaczenie danych.

## Źródła

- NIST, [Coefficient of Variation Test](https://www.itl.nist.gov/div898/software/dataplot/refman1/auxillar/coefvate.htm) — definicja i warunki interpretacji współczynnika zmienności.
- OpenStax, *Introductory Statistics*, [1.3 Frequency, Frequency Tables, and Levels of Measurement](https://openstax.org/books/introductory-statistics/pages/1-3-frequency-frequency-tables-and-levels-of-measurement) — cztery skale pomiaru.
- OpenStax, *Introductory Statistics 2e*, [1.2 Data, Sampling, and Variation in Data and Sampling](https://openstax.org/books/introductory-statistics-2e/pages/1-2-data-sampling-and-variation-in-data-and-sampling) — zmienne jakościowe, dyskretne i ciągłe.

[Przejdź do ćwiczeń](../../cwiczenia/statystyka/rodzaje-zmiennych-i-skale-pomiaru.Rmd)
