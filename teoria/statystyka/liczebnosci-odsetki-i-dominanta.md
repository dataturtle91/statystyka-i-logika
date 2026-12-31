# S04. Liczebności, odsetki i dominanta

**Linia A jest najczęściej wybierana w całym tygodniu. Czy to wystarczy, żeby właśnie na niej uruchomić dodatkowy kurs w sobotę?**

Po lekcji odczytasz tabelę liczebności, dobierzesz mianownik do pytania i rozpoznasz remis na pierwszym miejscu. Przydadzą się [skale pomiaru z S02](rodzaje-zmiennych-i-skale-pomiaru.md) i [braki danych z S03](braki-danych-i-duplikaty.md).

## Dziesięć przejazdów

W tygodniowym dzienniku zapisano po jednym wierszu na przejazd pasażera jedną linią. Ta sama osoba może podróżować kilka razy. Znamy linię i rodzaj dnia dla każdego przejazdu. Oto cały dziennik w dwóch grupach.

| Kiedy | Linie w kolejnych przejazdach |
| --- | --- |
| Od poniedziałku do piątku | A, A, B, C, A, C |
| Sobota i niedziela | B, A, B, C |

W całym tygodniu A pojawia się cztery razy. W weekend pojawia się raz, a B dwa razy. Już samo liczenie kresek daje innych liderów.

## Od liczby do odsetka

**Liczebność** $n_i$ to liczba obserwacji w kategorii $i$. Dla grupy liczącej $n>0$ obserwacji **częstość względna** (udział) to $f_i=n_i/n$. **Odsetek** podaje ten sam udział w procentach, czyli $100 f_i\%$. Dla pustej grupy odsetek jest nieokreślony.

1. Dla A sumujemy trzy przejazdy w dni robocze i jeden w weekend. To $n_A=3+1=4$ przejazdy w tygodniu. Udział wynosi $4/10=0{,}4$, czyli 40%.
2. W pytaniu o weekend ograniczamy **zarówno licznik, jak i mianownik**. A ma $1/4=25\%$ przejazdów weekendowych. Iloraz $1/10$ odpowiada innemu pytaniu. Jaka część całego tygodniowego ruchu przypadła na A w weekend?
3. Tak samo zliczamy pozostałe linie. Każdy przejazd należy do jednej z trzech kategorii, więc liczebności sumują się do wielkości grupy, a udziały do jedności przed zaokrągleniem.

| Linia | Tydzień (przejazdy) | % tygodnia | Weekend (przejazdy) | % weekendu |
| --- | ---: | ---: | ---: | ---: |
| A | 4 | 40% | 1 | 25% |
| B | 3 | 30% | 2 | 50% |
| C | 3 | 30% | 1 | 25% |
| Razem | 10 | 100% | 4 | 100% |

Udział B w weekend jest o $50-30=20$ **punktów procentowych** większy od udziału w całym tygodniu. Weekend wchodzi w skład tygodnia. Porównanie weekendu wyłącznie z dniami roboczymi dałoby inną różnicę, bo w dni robocze B ma $1/6\approx16{,}7\%$.

## Kto prowadzi i czy ma większość?

**Dominanta** (moda) to wartość o największej liczebności. W tygodniu dominantą jest A, w weekend B. Przy remisie podajemy wszystkie kategorie z największą liczebnością. Gdyby dodatkowy weekendowy przejazd odbył się linią A, liczebności wyniosłyby 2, 2 i 1. Wtedy A i B byłyby dwiema dominantami.

Zdanie „większość przejazdów odbyła się linią A” jest fałszywe. A wyprzedza każdą inną linię z osobna, lecz B i C razem mają sześć przejazdów. Zawiodło założenie, że pierwsze miejsce gwarantuje udział powyżej połowy. Nawet dokładnie 50% dla B w weekend nie daje większości bezwzględnej.

## Gdy część danych jest nieznana

W [przykładzie z S03](braki-danych-i-duplikaty.md) znamy trzy opóźnienia wśród czterech kursów. Dwa wynoszą najwyżej 5 minut. Wśród **zmierzonych** kursów punktualnych jest $2/3\approx66{,}7\%$. Wśród **wszystkich** kursów potwierdziliśmy punktualność $2/4=50\%$. Rzeczywisty odsetek może sięgać 75%.

Reguła włączenia do licznika jest równie ważna jak mianownik. Jeśli za punktualny uznajemy tylko kurs z pomiarem i opóźnieniem najwyżej 5 minut, oba wymogi muszą być spełnione jednocześnie. To [koniunkcja z L02](../logika/negacja-koniunkcja-i-alternatywa.md). Brak pomiaru warto wykazać osobno.

**Odpowiedź.** W weekend prowadzi B. To dobry powód, by najpierw sprawdzić obłożenie jej sobotnich kursów. Cztery przejazdy z całego weekendu nie mówią, ile osób jechało w sobotę o konkretnej godzinie ani czy zabrakło miejsc. **Przy każdym odsetku nazwij grupę, która stanowi 100%, a przy dominancie podaj jej liczebność.**

## Źródła

OpenStax, *Introductory Statistics 2e*, rozdziały [1.3 o liczebnościach i częstościach względnych](https://openstax.org/books/introductory-statistics-2e/pages/1-3-frequency-frequency-tables-and-levels-of-measurement) i [2.5 o dominancie i remisach](https://openstax.org/books/introductory-statistics-2e/pages/2-5-measures-of-the-center-of-the-data).

[Przejdź do ćwiczeń](../../cwiczenia/statystyka/liczebnosci-odsetki-i-dominanta.Rmd)
