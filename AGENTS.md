# Statystyka i logika

## Cel repozytorium

Twórz po polsku przystępne materiały dla osoby, która uczy się statystyki i logiki oraz zna podstawy R i SQL. Po każdym temacie czytelnik powinien umieć wyjaśnić pojęcie własnymi słowami, zastosować je w obu językach i ocenić, co wynika z otrzymanego rezultatu.

## Organizacja materiałów

- Przy planowaniu kolejności nauki zacznij od podstaw. W statystyce przejdź od opisu danych przez prawdopodobieństwo i rozkłady do estymacji, testowania hipotez oraz analizy zależności. W logice zacznij od zdań i spójników, a następnie wprowadź reguły wnioskowania, predykaty i kwantyfikatory.
- **Każdy temat opracuj w dwóch osobnych plikach.** Lekcję zapisz w Markdown w katalogu `teoria/`, a ćwiczenia z rozwiązaniami w notebooku R Markdown w katalogu `cwiczenia/`. W obu katalogach zachowaj ten sam dział i nazwę tematu.

  | Lekcja | Notebook ćwiczeniowy |
  | --- | --- |
  | `teoria/statystyka/srednia-i-mediana.md` | `cwiczenia/statystyka/srednia-i-mediana.Rmd` |
  | `teoria/logika/implikacja.md` | `cwiczenia/logika/implikacja.Rmd` |

- Nazwy katalogów i tematów zapisuj małymi literami, bez polskich znaków, z łącznikami. W treści zachowuj polską pisownię i kodowanie UTF-8.
- Przy pierwszym temacie utwórz w `README.md` spis treści i instrukcję uruchamiania notebooków. Dla każdego tematu dodaj osobne linki „Teoria” i „Ćwiczenia”. Zachowaj kolejność nauki. Tematy wspólne dla obu działów opracuj raz i dodaj odsyłacze.
- Dodawaj tylko materiały objęte zadaniem. Nie twórz pustych notebooków na zapas. Pomijaj wygenerowane pliki HTML, pamięć podręczną, pliki sesji R i lokalne bazy danych.

## Teoria w plikach Markdown

Lekcja ma być zrozumiała bez znajomości programowania i bez otwierania notebooka. Używaj przykładów z pełnym wyjaśnieniem, które można prześledzić na papierze. Polecenia do samodzielnego wykonania, kod i rozwiązania umieszczaj wyłącznie w notebooku.

1. **Pytanie i cel.** Zacznij od konkretnej sytuacji. Napisz, czego czytelnik się nauczy i co powinien już znać. Podlinkuj potrzebne wcześniejsze tematy, jeśli istnieją.
2. **Intuicja i definicja.** Pokaż mały przykład, który można sprawdzić ręcznie. Następnie podaj precyzyjną definicję, wyjaśnij symbole i wskaż założenia. Wzory zapisuj w LaTeX.
3. **Rozumowanie i granice.** Rozwiąż przykład krok po kroku. Po każdym ważnym obliczeniu lub przekształceniu objaśnij jego sens. Wskaż kuszący, lecz błędny wniosek, podaj kontrprzykład i nazwij założenie, które zawiodło.
4. **Zastosowanie i powiązania.** Pokaż, jak wynik zmienia konkretną decyzję. Połącz temat z innym zagadnieniem, także z drugiego działu, jeśli pomaga to zrozumieć problem. Wyjaśnij związek. Linkuj tylko do istniejących plików.
5. **Podsumowanie i źródła.** Wróć do pytania otwierającego i odpowiedz na nie prostym językiem. Wyróżnij zasadę, którą czytelnik może przenieść na nowy problem. Wskaż źródła teorii z właściwym rozdziałem lub bezpośrednim odnośnikiem. Na końcu dodaj link „Przejdź do ćwiczeń”, np. do `../../cwiczenia/logika/implikacja.Rmd`.

### Na co zwracać uwagę

- **Statystyka.** Określ, co oznacza jedna obserwacja, jakie są jednostki i jak traktujesz braki danych. Gdy ma to znaczenie, rozróżnij próbę i populację, opisz wybór mianownika lub metody wyznaczania kwantyli. Przy wnioskowaniu omów niepewność i ograniczenia. Sama korelacja nie uzasadnia wniosku o przyczynowości.
- **Logika.** Określ dziedzinę, znaczenie symboli i dopuszczalne wartości logiczne. W rachunku zdań wykorzystuj tabele prawdy, a przy kwantyfikatorach podawaj przykłady i kontrprzykłady. Wyjaśniaj, kiedy sprawdzenie skończonego zbioru przypadków stanowi dowód.

## Ćwiczenia w notebookach R Markdown

Na początku podaj cel praktyczny i link „Wróć do teorii”, np. do `../../teoria/logika/implikacja.md`. Nie powtarzaj wykładu. Zadbaj, by notebook zawierał wszystkie dane i kod potrzebne do samodzielnego uruchomienia.

### Pięć poziomów pracy

Zacznij od krótkich pytań kontrolnych i zadania do rozwiązania na papierze. Następnie przygotuj co najmniej po jednym ćwiczeniu na każdym poziomie.

1. **Odtworzenie przykładu.** Czytelnik sprawdza ręczny wynik i tłumaczy go własnymi słowami.
2. **Zmiana założenia.** Czytelnik przewiduje skutek zmiany danych, definicji lub progu przed obliczeniami.
3. **Samodzielne rozwiązanie.** Zmień kontekst lub zbiór danych. Podaj cel i postać odpowiedzi, pozostawiając wybór metody czytelnikowi.
4. **Analiza błędu.** Przedstaw wiarygodny błędny raport lub regułę. Poproś o kontrprzykład, diagnozę i poprawioną wersję.
5. **Studium przypadku.** Postaw otwarte pytanie wymagające decyzji. Połącz kilka pojęć. Poproś o uzasadnienie, ograniczenia i wskazanie potrzebnych informacji. Oddziel wynik obliczeń od oceny rekomendacji i dopuść inne uzasadnione odpowiedzi.

Na końcu części zadaniowej zaplanuj powtórkę bez podglądania rozwiązań. Nawiąż do wcześniejszego tematu albo do drugiego działu. Podaj źródła danych i odnośniki do dokumentacji, gdy wynik zależy od nietypowego zachowania funkcji.

### Standard ćwiczenia

- Zbierz wszystkie polecenia i dane przed sekcją „Rozwiązania referencyjne”. Zapewnij miejsce na własne próby. Podaj klucz do pytań kontrolnych, pracy ręcznej i powtórki dopiero w części z odpowiedziami.
- Każde ćwiczenie rozwiąż w **SQL i R** na tych samych danych. Pokaż wykonywalne zapytanie SQL oraz niezależne obliczenie w R. Wyjaśnij najważniejsze kroki rozwiązania.
- Porównaj wyniki automatycznie. Sprawdź również wartość ustaloną ręcznie lub znaną własność, aby wykryć błąd wspólny dla obu implementacji. Dla liczb zmiennoprzecinkowych stosuj tolerancję, a zaokrąglaj dopiero przy prezentacji.
- Przy porównywaniu tabel uporządkuj wiersze po jednoznacznym kluczu w obu językach. Uwzględnij duplikaty, typy kolumn i sposób obsługi `NULL` oraz `NA`. Wyjaśnij ewentualne różnice.
- W ćwiczeniach z logiki obejmujących brakujące dane pokaż, czym wynik `UNKNOWN` w SQL i wartość `NA` w R różnią się od prawdy i fałszu w logice klasycznej.
- Zakończ odpowiedzią na pytanie z polecenia. Wskaż, co oznacza wynik i czego nie można z niego wywnioskować.
- Podaj kryteria samooceny uzasadnienia. Zapewnij sposób sprawdzenia własnych wyników obliczeniowych bez edytowania wzorców.

## Uruchamianie notebooków

- W nowych notebookach ustaw w nagłówku YAML `title` i `output: html_notebook`. Zachowaj istniejące ustawienia renderowania przy aktualizacji materiałów. Nadaj blokom kodu unikalne, opisowe etykiety. Pozostaw kod rozwiązań widoczny w części referencyjnej.
- Korzystaj domyślnie z R, `rmarkdown`, `knitr`, `DBI` i DuckDB w pamięci. Dodatkowe zależności oraz wymagania dotyczące wersji opisz w `README.md`. Nie instaluj pakietów z poziomu notebooka.
- Przygotuj dane raz w R i udostępnij je SQL przez `DBI::dbWriteTable()`. Używaj małych zbiorów wbudowanych lub tworzonych w kodzie. Dla symulacji ustaw `set.seed()` i wyjaśnij, co jest losowane.
- Potrzebne pliki danych przechowuj w `dane/` z opisem pochodzenia i warunków użycia. Ścieżki podawaj względem katalogu notebooka. Unikaj `setwd()`, zależności od sieci i obiektów z wcześniejszych sesji.
- Otwórz połączenie w bloku przygotowawczym i zamknij je na końcu notebooka. Nie ukrywaj błędów ani nie wyłączaj wykonywania rozwiązań.

### Fragment przykładowego rozwiązania z kontrolą wyniku

Ile minut trwała przeciętnie podróż w dniach, dla których zapisano czas? Mamy dwa pomiary, 10 i 20 minut, oraz jeden brak. Przed uruchomieniem kodu oblicz średnią i zastanów się, jak zmieniłby ją wpis zastępczy równy zero.

```{r przygotowanie}
con <- DBI::dbConnect(duckdb::duckdb(), dbdir = ":memory:")
podroze <- data.frame(minuty = c(10, 20, NA_real_))
DBI::dbWriteTable(con, "podroze", podroze, overwrite = TRUE)
```

#### Rozwiązanie w SQL

```{sql srednia-sql, connection=con, output.var="wynik_sql"}
SELECT AVG(minuty) AS srednia
FROM podroze
WHERE minuty IS NOT NULL
```

#### Rozwiązanie w R i sprawdzenie

```{r srednia-r}
wynik_r <- mean(podroze$minuty, na.rm = TRUE)
stopifnot(
  isTRUE(all.equal(wynik_sql$srednia, wynik_r)),
  isTRUE(all.equal(wynik_r, 15))
)
wynik_r
```

Średnia z dwóch zmierzonych czasów wynosi 15 minut. Wpisanie zera obniżyłoby ją do 10 minut i oznaczałoby, że trzecia podróż trwała zero minut. Jej rzeczywistego czasu nie znamy.

```{r zamkniecie}
DBI::dbDisconnect(con, shutdown = TRUE)
```

## Kontrola przed zakończeniem pracy

1. Uruchom każdy zmieniony notebook od początku w nowej sesji R. Z katalogu głównego repozytorium wykonaj poniższe polecenie, podstawiając właściwą ścieżkę. Do sprawdzenia użyj `html_document`, aby wykonać wszystkie bloki kodu.

   ```sh
   Rscript --vanilla -e "rmarkdown::render('cwiczenia/statystyka/srednia-i-mediana.Rmd', output_format = 'html_document', output_dir = tempdir(), clean = TRUE)"
   ```

2. Sprawdź ostrzeżenia, wyniki testów, czytelność wzorów, tabel i wykresów oraz zgodność wniosków z obliczeniami.
3. Dla każdego zmienionego tematu sprawdź spójność pojęć, wszystkie pięć poziomów, kompletność klucza i działanie kontroli własnych odpowiedzi dla dobrego i błędnego wyniku. Zweryfikuj wzajemne odsyłacze i oba linki w spisie treści.
4. W podsumowaniu wymień zmienione tematy i wykonane kontrole. Jeśli którejś kontroli nie udało się przeprowadzić, podaj przyczynę.
