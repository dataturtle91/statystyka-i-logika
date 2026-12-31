# Statystyka i logika

Jak policzyć pasażerów, gdy jedna osoba jedzie kilka razy? Kiedy słowo „lub” dopuszcza obie możliwości? Każdy temat zaczyna się od pytania, które można rozstrzygnąć na papierze. W osobnym notebooku sprawdzisz odpowiedź w SQL i R.

## Statystyka

### Opis danych

| Temat | Lekcja | Notebook |
| --- | --- | --- |
| S01. Populacja, próba i jednostka obserwacji | [Teoria](teoria/statystyka/populacja-proba-i-jednostka-obserwacji.md) | [Ćwiczenia](cwiczenia/statystyka/populacja-proba-i-jednostka-obserwacji.Rmd) |
| S02. Rodzaje zmiennych i skale pomiaru | [Teoria](teoria/statystyka/rodzaje-zmiennych-i-skale-pomiaru.md) | [Ćwiczenia](cwiczenia/statystyka/rodzaje-zmiennych-i-skale-pomiaru.Rmd) |
| S03. Braki danych i duplikaty | [Teoria](teoria/statystyka/braki-danych-i-duplikaty.md) | [Ćwiczenia](cwiczenia/statystyka/braki-danych-i-duplikaty.Rmd) |
| S04. Liczebności, odsetki i dominanta | [Teoria](teoria/statystyka/liczebnosci-odsetki-i-dominanta.md) | [Ćwiczenia](cwiczenia/statystyka/liczebnosci-odsetki-i-dominanta.Rmd) |
| S05. Średnia, mediana i średnia ważona | [Teoria](teoria/statystyka/srednia-mediana-i-srednia-wazona.md) | [Ćwiczenia](cwiczenia/statystyka/srednia-mediana-i-srednia-wazona.Rmd) |
| S06. Kwantyle, rozstęp międzykwartylowy i obserwacje odstające | [Teoria](teoria/statystyka/kwantyle-rozstep-miedzykwartylowy-i-obserwacje-odstajace.md) | [Ćwiczenia](cwiczenia/statystyka/kwantyle-rozstep-miedzykwartylowy-i-obserwacje-odstajace.Rmd) |
| S07. Wariancja i odchylenie standardowe | [Teoria](teoria/statystyka/wariancja-i-odchylenie-standardowe.md) | [Ćwiczenia](cwiczenia/statystyka/wariancja-i-odchylenie-standardowe.Rmd) |
| S08. Kształt rozkładu i histogram | [Teoria](teoria/statystyka/ksztalt-rozkladu-i-histogram.md) | [Ćwiczenia](cwiczenia/statystyka/ksztalt-rozkladu-i-histogram.Rmd) |

### Prawdopodobieństwo

| Temat | Lekcja | Notebook |
| --- | --- | --- |
| S09. Przestrzeń wyników i działania na zdarzeniach | [Teoria](teoria/statystyka/przestrzen-wynikow-i-dzialania-na-zdarzeniach.md) | [Ćwiczenia](cwiczenia/statystyka/przestrzen-wynikow-i-dzialania-na-zdarzeniach.Rmd) |
| S10. Zliczanie wyników i kombinatoryka | [Teoria](teoria/statystyka/zliczanie-wynikow-i-kombinatoryka.md) | [Ćwiczenia](cwiczenia/statystyka/zliczanie-wynikow-i-kombinatoryka.Rmd) |

## Logika

### Rachunek zdań

| Temat | Lekcja | Notebook |
| --- | --- | --- |
| L01. Zdanie logiczne i wartość logiczna | [Teoria](teoria/logika/zdanie-logiczne-i-wartosc-logiczna.md) | [Ćwiczenia](cwiczenia/logika/zdanie-logiczne-i-wartosc-logiczna.Rmd) |
| L02. Negacja, koniunkcja i alternatywa | [Teoria](teoria/logika/negacja-koniunkcja-i-alternatywa.md) | [Ćwiczenia](cwiczenia/logika/negacja-koniunkcja-i-alternatywa.Rmd) |
| L03. Nawiasy i kolejność wykonywania działań | [Teoria](teoria/logika/nawiasy-i-kolejnosc-wykonywania-dzialan.md) | [Ćwiczenia](cwiczenia/logika/nawiasy-i-kolejnosc-wykonywania-dzialan.Rmd) |
| L04. Implikacja oraz warunki konieczne i wystarczające | [Teoria](teoria/logika/implikacja-oraz-warunki-konieczne-i-wystarczajace.md) | [Ćwiczenia](cwiczenia/logika/implikacja-oraz-warunki-konieczne-i-wystarczajace.Rmd) |
| L05. Równoważność, tautologia i sprzeczność | [Teoria](teoria/logika/rownowaznosc-tautologia-i-sprzecznosc.md) | [Ćwiczenia](cwiczenia/logika/rownowaznosc-tautologia-i-sprzecznosc.Rmd) |
| L06. Prawa de Morgana i upraszczanie warunków | [Teoria](teoria/logika/prawa-de-morgana-i-upraszczanie-warunkow.md) | [Ćwiczenia](cwiczenia/logika/prawa-de-morgana-i-upraszczanie-warunkow.Rmd) |

### Poprawne wnioskowanie

| Temat | Lekcja | Notebook |
| --- | --- | --- |
| L07. Przesłanki, wniosek i wynikanie logiczne | [Teoria](teoria/logika/przeslanki-wniosek-i-wynikanie-logiczne.md) | [Ćwiczenia](cwiczenia/logika/przeslanki-wniosek-i-wynikanie-logiczne.Rmd) |
| L08. Modus ponens, modus tollens i typowe błędy | [Teoria](teoria/logika/modus-ponens-modus-tollens-i-typowe-bledy.md) | [Ćwiczenia](cwiczenia/logika/modus-ponens-modus-tollens-i-typowe-bledy.Rmd) |

[Pełny plan nauki](PLAN.md) obejmuje również tematy w przygotowaniu. Oba działy możesz poznawać niezależnie.

## Jak korzystać z materiałów

Do czytania teorii wystarczy otworzyć plik `.md`. Do ćwiczeń potrzebujesz R oraz RStudio lub innego środowiska z dostępem do Pandoca. Przykłady korzystają z fikcyjnych danych tworzonych w notebooku. Baza DuckDB działa w pamięci, więc nie potrzebujesz serwera ani konta.

### Od przykładu do samodzielnej decyzji

Zacznij od pytań kontrolnych i obliczeń na papierze. Każdy notebook zawiera pięć zadań w SQL i R. Przed przejściem do odpowiedzi spróbuj również rozwiązać krótką powtórkę.

| Poziom | Co robisz | Przykład |
| --- | --- | --- |
| 1. Odtworzenie przykładu | Sprawdzasz wynik ręczny w obu językach. | Ilu pasażerów wykonało sześć przejazdów? |
| 2. Zmiana założenia | Przewidujesz wpływ nowej reguły. | Który kurs leży dokładnie na granicy spóźnienia? |
| 3. Samodzielne rozwiązanie | Dobierasz metodę do nowych danych. | Jak zapisać regulamin biblioteki za pomocą spójników? |
| 4. Analiza błędu | Szukasz kontrprzykładu i poprawiasz wniosek. | Czy ranking zawsze przetrwa zmianę kodowania ocen? |
| 5. Studium przypadku | Formułujesz rekomendację i wskazujesz jej ograniczenia. | Czy przy brakującym pomiarze można potwierdzić realizację celu? |

Po przerwie wróć do zadania 4 lub 5 i spróbuj rozwiązać je bez podglądania kodu. Sprawdź, czy potrafisz wyjaśnić wynik oraz wskazać założenie, które mogłoby zmienić decyzję.

### Pierwsze uruchomienie

1. Pobierz repozytorium z zachowaniem struktury katalogów. W konsoli R zainstaluj brakujące pakiety. Ten krok wymaga połączenia z internetem.

   ```r
   install.packages(c("rmarkdown", "knitr", "DBI", "duckdb"))
   ```

2. Otwórz plik `.Rmd` w RStudio. Uruchom blok **Dane**, a przed zadaniem 3 także **Drugi zbiór danych**. W sekcji **Własne próby** zapisz kod i uzasadnienie. Przykładowo nazwij wyniki trzeciego zadania `moje_sql3` i `moje_r3`.
3. Przejdź do **Rozwiązań referencyjnych** i uruchamiaj bloki od góry do dołu. Każde zadanie porównuje wyniki SQL, R i wzorzec obliczony ręcznie. Gdy `stopifnot()` nie zgłasza błędu, rozwiązania referencyjne przeszły kontrolę.
4. Po uruchomieniu bloku **Sprawdzenie własnej tabeli** wykonaj w konsoli np. `sprawdz(moje_sql3, wzorzec3)` oraz `sprawdz(moje_r3, wzorzec3)`. Wynik `TRUE` oznacza zgodność. Przy różnicach sprawdź też nazwy kolumn i kolejność wierszy. Rekomendację porównaj z kryteriami samooceny. Kilka różnych decyzji może mieć dobre uzasadnienie.
5. Uruchom ostatni blok, by zamknąć połączenie. Aby powtórzyć ćwiczenia, zacznij ponownie od bloku **Dane**.

Jeśli zmieniasz dane wejściowe w ramach własnego eksperymentu, pamiętaj, że wartości wzorcowe dotyczą pierwotnego przykładu.

### Sprawdzenie całego notebooka

W nowej sesji R otwartej w katalogu głównym repozytorium wykonaj poniższe polecenie. Możesz podstawić ścieżkę dowolnego notebooka ze spisu.

```r
wynik <- rmarkdown::render(
  "cwiczenia/statystyka/populacja-proba-i-jednostka-obserwacji.Rmd",
  output_format = "html_document",
  output_dir = tempdir(),
  clean = TRUE
)
browseURL(wynik)
```

Polecenie wykonuje wszystkie bloki i otwiera raport HTML z katalogu tymczasowego. Linki między teorią a ćwiczeniami odnoszą się do plików źródłowych w repozytorium. Po zmianie materiałów wygeneruj raport ponownie, aby zobaczyć aktualne zadania.
