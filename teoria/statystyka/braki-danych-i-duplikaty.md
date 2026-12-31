# S03. Braki danych i duplikaty

**Dyspozytor widzi sześć wpisów w dzienniku i dwa puste pola. Czy trzeba odzyskać pomiary z dwóch kursów?**

Po lekcji odróżnisz brak pomiaru od zera, rozpoznasz kopie wpisów i ustalisz, kiedy potrzebna jest weryfikacja u źródła. Przydadzą się [jednostka obserwacji z S01](populacja-proba-i-jednostka-obserwacji.md) oraz [rozróżnienie etykiet i pomiarów z S02](rodzaje-zmiennych-i-skale-pomiaru.md).

## Sześć wpisów z jednego dnia

Każdy z czterech wykonanych kursów ma w tym dniu własny numer. Rejestrator czasem przesyła ten sam komunikat ponownie. Mierzymy opóźnienie na końcowym przystanku w pełnych minutach. Zero oznacza przyjazd o czasie, kreska oznacza brak pomiaru.

| Wpis | Numer kursu | Opóźnienie (min) |
| ---: | ---: | ---: |
| 1 | 11 | 0 |
| 2 | 12 | 0 |
| 3 | 11 | 0 |
| 4 | 13 | — |
| 5 | 14 | 7 |
| 6 | 13 | — |

Wpisy 1 i 2 opisują dwa punktualne kursy. Wpisy 1 i 3 opisują ten sam kurs. Dopiero numer pozwala rozróżnić te sytuacje.

## Co się powtarza, a czego brakuje

**Klucz** to cecha lub zestaw cech, które jednoznacznie wskazują jednostkę. W dzisiejszym raporcie kluczem kursu jest jego numer. Jeśli jutro numeracja zaczyna się od nowa, w raporcie tygodniowym potrzebujemy także daty. Numer wpisu identyfikuje komunikat.

**Duplikat** to nadmiarowy zapis tej samej jednostki przy założeniu, że powinna wystąpić raz. **Brak danych** oznacza, że nie znamy wartości danej cechy. Możemy wiedzieć, że kurs się odbył, choć nie znamy opóźnienia.

1. Wśród $m=6$ wpisów są $n=4$ różne klucze kursów. Dla kursów 11 i 13 mamy po jednej zbędnej kopii. Liczba nadmiarowych wpisów wynosi $m-n=2$. Wzór zakłada znane, poprawne klucze i jeden docelowy wiersz na jednostkę.
2. Po pozostawieniu jednego wpisu na kurs otrzymujemy kolejno $0,0,\text{brak},7$. Liczba znanych pomiarów to $k=3$. Liczba kursów bez pomiaru to $n-k=1$. Dwa puste pola dotyczyły tej samej podróży.
3. Dla $n>0$ kompletność pomiarów wynosi $k/n$. Tutaj $3/4=75\%$. Liczenie wprost z dziennika dałoby $4/6\approx 66{,}7\%$, czyli kompletność **wpisów**. Powtórzone komunikaty zmieniłyby wagę niektórych kursów.

## Kiedy zachować oba wpisy

Załóżmy, że dla kursu 14 pojawił się jeszcze wpis z opóźnieniem 2 minuty. Odrzucenie go jako kopii zachowałoby 7 minut, a wybór ostatniego wpisu dałby 2 minuty. Przy granicy punktualności 5 minut decyzje byłyby przeciwne.

Zawiodło założenie, że wszystkie wpisy o tym samym kluczu przekazują tę samą informację. To **konflikt wartości**. Do rozstrzygnięcia potrzebujemy na przykład oznaczenia zatwierdzonej korekty. Sama kolejność odbioru komunikatów może wynikać z opóźnienia transmisji. Do wyjaśnienia zachowujemy oba wpisy źródłowe i oznaczamy wynik kursu jako sporny.

## Czy można już ogłosić punktualność?

W pierwotnej tabeli przy granicy 5 minut dwa z trzech zmierzonych kursów były punktualne. Wśród wszystkich czterech kursów możliwe są dwa wyniki.

| Rzeczywisty przyjazd kursu 13 | Punktualne kursy | Udział |
| --- | ---: | ---: |
| Powyżej 5 minut opóźnienia | 2 z 4 | 50% |
| Najwyżej 5 minut opóźnienia | 3 z 4 | 75% |

Wpisanie zera z góry wybiera drugi wariant. Jeśli celem jest co najmniej 70%, decyzja zależy od brakującego pomiaru. Można już podać wynik dla zmierzonych kursów z wyraźnie opisanym mianownikiem, jak w [S04](liczebnosci-odsetki-i-dominanta.md). Nie wiadomo, czy pomiary przepadają częściej przy dużych opóźnieniach. Nie wolno też wnioskować z tej tabeli o innych dniach.

**Odpowiedź.** Trzeba odzyskać jeden pomiar, dla kursu 13. **Najpierw ustal, co identyfikuje jednostkę, potem sprawdź zgodność wpisów i dopiero wtedy policz braki.** Żeby wykryć kurs całkiem pominięty w dzienniku, potrzebna byłaby jeszcze niezależna lista wykonanych kursów.

## Źródło

GOV.UK, [The Government Data Quality Framework](https://www.gov.uk/government/publications/the-government-data-quality-framework/the-government-data-quality-framework), część *Data quality dimensions*, zwłaszcza *Completeness*, *Uniqueness* i *Consistency*.

[Przejdź do ćwiczeń](../../cwiczenia/statystyka/braki-danych-i-duplikaty.Rmd)
