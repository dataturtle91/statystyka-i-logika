# S01. Populacja, próba i jednostka obserwacji

**W piątek rano czytnik zarejestrował sześć przejazdów. Czy autobusem jechało sześć osób?**

Po tej lekcji rozpoznasz, co liczy pojedynczy wiersz tabeli i do jakiej grupy możesz odnieść wynik. Na początek wystarczy umiejętność odczytania prostej tabeli.

## Sześć przejazdów pod lupą

Przewoźnik chce opisać wszystkie przejazdy pasażerów linii 7 w piątek. Na razie ma tylko poranny wyciąg z rejestru. Każda osoba używa własnej karty, a czytnik zapisuje dokładnie jeden wiersz na przejazd jednej osoby. Dane są fikcyjne i kompletne dla pokazanego okresu.

| Przejazd | Pasażer | Godzina wejścia |
| --- | --- | --- |
| 1 | Ada | 06:40 |
| 2 | Bartek | 06:40 |
| 3 | Celina | 07:10 |
| 4 | Ada | 07:25 |
| 5 | Dawid | 08:05 |
| 6 | Ada | 09:15 |

Ada pojawia się trzy razy. Bartek, Celina i Dawid pojawiają się po jednym razie. Razem daje to sześć przejazdów i **cztery różne osoby**. Dwa wpisy z godziny 06:40 też są poprawne. Do tego samego autobusu mogło wsiąść dwoje pasażerów.

## Trzy decyzje przed liczeniem

| Pojęcie | Pytanie pomocnicze | Odpowiedź w tym badaniu |
| --- | --- | --- |
| **Jednostka obserwacji** | Kogo lub co opisuje pojedyncza obserwacja? | Jeden przejazd jednej osoby. |
| **Populacja** | O jakim pełnym zbiorze jednostek chcemy coś powiedzieć? | Wszystkie przejazdy pasażerów linii 7 przez cały piątek. |
| **Próba** | Które jednostki z populacji rzeczywiście zbadaliśmy? | Sześć przejazdów z porannego wyciągu. |

Liczebność próby zwykle oznaczamy przez $n$, a liczebność skończonej populacji przez $N$. Tutaj $n=6$. Ile wynosi $N$? Brakuje danych z pozostałej części dnia.

Gdyby pytanie dotyczyło wyłącznie przejazdów w objętym rejestrem porannym przedziale, te same sześć wierszy opisywałoby **całą populację**. O granicach populacji decyduje pytanie badawcze.

## Jak zmiana jednostki zmienia odpowiedź

Załóżmy, że Ada jako jedyna ma bilet miesięczny. Dwa podobnie brzmiące pytania prowadzą do różnych obliczeń.

- Jaka część **przejazdów** odbyła się z biletem miesięcznym? Ada odbyła trzy z sześciu przejazdów, więc wynik to $3/6=50\%$.
- Jaka część **pasażerów** miała bilet miesięczny? Ada jest jedną z czterech osób, więc wynik to $1/4=25\%$.

W drugim obliczeniu trzeba zebrać wpisy tej samej osoby i policzyć ją raz. W pierwszym takie połączenie usunęłoby informację o częstotliwości podróży.

**Jednostka analizy** to obiekt, którego dotyczy wniosek. W rejestrze obserwujemy przejazdy. Kiedy opisujemy posiadaczy biletów, jednostką analizy staje się pasażer. Aby przejść od jednego poziomu do drugiego, grupujemy przejazdy według osoby. Zakładamy przy tym, że status biletu nie zmienił się w ciągu poranka.

| Osoba | Liczba przejazdów | Bilet miesięczny |
| --- | ---: | --- |
| Ada | 3 | tak |
| Bartek | 1 | nie |
| Celina | 1 | nie |
| Dawid | 1 | nie |

Udział osób z biletem można zapisać jako $k/m$, gdzie $k$ oznacza liczbę osób z biletem, a $m$ liczbę wszystkich zaobserwowanych osób. Tutaj $k=1$ oraz $m=4$. Dla przejazdów liczymy w liczniku i mianowniku przejazdy. Iloraz $3/4$ miesza te jednostki i nie odpowiada na żadne z obu pytań.

## Dlaczego kolejny zapis może niewiele zmienić

Wyobraźmy sobie, że czytnik zapisze jeszcze sześć prawdziwych przejazdów Ady. Udział przejazdów na bilet miesięczny wzrośnie do $9/12=75\%$. Udział posiadaczy wśród osób pozostanie równy $1/4$. Te dodatkowe wpisy niosą informację o aktywności Ady. O wyborach pozostałych mieszkańców wciąż wiemy tyle samo.

Pomiary tej samej osoby mogą być ze sobą powiązane. Jeśli przy szacowaniu niepewności potraktujemy każdą podróż Ady jak niezależną decyzję o zakupie biletu, możemy przecenić dokładność oszacowania.

## Gdzie kończy się wniosek

Poranny wyciąg pomija osoby podróżujące wyłącznie po południu. Nawet idealny zapis poranka nie gwarantuje, że udział biletów miesięcznych będzie taki sam w całym dniu. Jeśli kilka osób używa wspólnej karty, liczba różnych kart również przestaje wystarczać do ustalenia liczby osób.

**Reprezentatywność** dotyczy tego, jak dobrze próba odzwierciedla populację pod względem cech istotnych dla pytania. Gdy rano dominują dojazdy do pracy, a wieczorem okazjonalne przejazdy, poranny udział biletów miesięcznych może być zawyżony. Dodanie kolejnych poranków nadal pomija wieczory. Przy planowaniu badania warto zapewnić udział różnych pór dnia i sprawdzić, kto ma szansę znaleźć się w próbie.

## Decyzja przewoźnika

Przewoźnik chce zapytać każdego porannego pasażera o jakość obsługi. System wysyłający ankietę po każdym przejeździe zaprosiłby Adę trzy razy, a pozostałe osoby po jednym razie. Jeżeli każda osoba odpowie na każde zaproszenie, opinia Ady złoży się na połowę wyniku. Przy jednej ankiecie na osobę jej głos ma wagę jednej czwartej. Wybór sposobu wysyłki zależy więc od tego, czy przewoźnik chce ocenić poszczególne podróże, czy poznać opinię każdego pasażera.

Jeżeli ktoś nie odpowie, nie znamy jego oceny. [Lekcja L01](../logika/zdanie-logiczne-i-wartosc-logiczna.md) wyjaśnia, dlaczego brak informacji nie pozwala uznać zdania „pasażer był zadowolony” za fałszywe.

**Odpowiedź.** W porannym rejestrze są cztery osoby i sześć przejazdów. Z tej tabeli nie da się ustalić liczby pasażerów z całego piątku. Przed podaniem odsetka nazwij jednostkę liczenia oraz grupę, której dotyczy wynik.

## Źródła

- Penn State, STAT 505, [Repeated Measures Analysis](https://online.stat.psu.edu/stat505/Lesson09) — zależność między wielokrotnymi pomiarami tej samej jednostki.
- Penn State, STAT 200, [Collecting Data](https://online.stat.psu.edu/stat200/Lesson01) — jednostka obserwacji, populacja i próba.
- OpenStax, *Introductory Statistics 2e*, [1.2 Data, Sampling, and Variation in Data and Sampling](https://openstax.org/books/introductory-statistics-2e/pages/1-2-data-sampling-and-variation-in-data-and-sampling) — dobór próby i jego ograniczenia.

[Przejdź do ćwiczeń](../../cwiczenia/statystyka/populacja-proba-i-jednostka-obserwacji.Rmd)
