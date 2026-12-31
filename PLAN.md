# Plan nauki statystyki i logiki

Każdy wiersz planu odpowiada jednej lekcji w `teoria/` i jednemu notebookowi w `cwiczenia/`. Lekcję można przeczytać bez programowania. W notebooku ten sam problem rozwiązujemy w SQL i R, porównujemy wyniki, a następnie zmieniamy dane lub założenia.

## Od czego zacząć

Oba działy można poznawać równolegle. Proponowaną kolejność nauki wyznacza układ tabel. Oznaczenia takie jak S25 i L03 są stałymi identyfikatorami lekcji.

- **[Statystyka](#statystyka)** zaczyna się od pytania, co właściwie mierzymy. Po pierwszych siedmiu lekcjach można już opisać typowy czas podróży i wyjaśnić, jak często zdarzają się duże opóźnienia.
- **[Logika](#logika)** zaczyna się od pytania, kiedy zdanie jest prawdziwe. Po pierwszych sześciu lekcjach można już sprawdzić, czy dwa filtry zawsze wybierają te same wiersze z kompletnymi danymi.
- **Pierwszy wspólny przykład** łączy S04, L03 i L18. Jaki odsetek pociągów przyjechał punktualnie? Reguła punktualności określa, które przejazdy policzymy w liczniku. Decyzja o uwzględnieniu przejazdów bez zapisanego czasu wpływa na mianownik.

## Statystyka

### 1. Opis danych

| Nr | Temat lekcji | Przykład ćwiczenia w SQL i R |
| --- | --- | --- |
| S01 | Populacja, próba i jednostka obserwacji | Policz pasażerów i przejazdy. Sprawdź, którzy pasażerowie pojawiają się w próbie przejazdów więcej niż raz. |
| S02 | Rodzaje zmiennych i skale pomiaru | Zestaw numer linii, ocenę podróży i czas przejazdu. Dla każdej zmiennej wybierz sensowną miarę podsumowującą. |
| S03 | Braki danych i duplikaty | Odróżnij dwukrotny zapis tego samego kursu od dwóch różnych kursów o identycznym czasie. Policz brakujące pomiary. |
| S04 | Liczebności, odsetki i dominanta | Znajdź najczęściej wybieraną linię. Porównaj jej udział we wszystkich przejazdach i w przejazdach weekendowych. |
| S05 | Średnia, mediana i średnia ważona | Dodaj wyjątkowo długą podróż. Porównaj zmianę średniej i mediany, a potem odtwórz średnią ogólną ze średnich grupowych. |
| S06 | Kwantyle, rozstęp międzykwartylowy i obserwacje odstające | Wyznacz kwartyle i granice reguły 1,5 IQR. Sprawdź, czy oznaczony pomiar jest rzeczywiście błędny. |
| S07 | Wariancja i odchylenie standardowe | Porównaj dwie trasy o tej samej średniej i różnej zmienności. Przelicz czasy z minut na sekundy. |
| S08 | Kształt rozkładu i histogram | Zbuduj tabelę liczebności dla dwóch szerokości przedziałów. Oceń, czy w obu podziałach widać dwa skupienia czasów. |

### 2. Prawdopodobieństwo

| Nr | Temat lekcji | Przykład ćwiczenia w SQL i R |
| --- | --- | --- |
| S09 | Przestrzeń wyników i działania na zdarzeniach | Wypisz wyniki rzutu dwiema kostkami. Policz szansę uzyskania pary lub sumy większej niż osiem bez podwójnego liczenia. |
| S10 | Zliczanie wyników i kombinatoryka | Porównaj liczbę sposobów wyboru dwóch osób do zespołu i obsadzenia dwóch różnych funkcji. |
| S11 | Prawdopodobieństwo warunkowe | Jaki odsetek kursów w deszczu miał opóźnienie? Podczas jakiego odsetka opóźnionych kursów padało? Porównaj mianowniki. |
| S12 | Niezależność a rozłączność zdarzeń | Dla dwóch rzutów monetą znajdź parę zdarzeń niezależnych i parę rozłącznych. Sprawdź oba warunki liczbowo. |
| S13 | Prawdopodobieństwo całkowite i twierdzenie Bayesa | Oblicz, jaka część produktów oznaczonych przez czujnik ma wadę. Zmień częstość wad przy tej samej skuteczności czujnika. |

### 3. Zmienne losowe i rozkłady

| Nr | Temat lekcji | Przykład ćwiczenia w SQL i R |
| --- | --- | --- |
| S14 | Zmienna losowa, rozkład i dystrybuanta | Z wyników dwóch kostek zbuduj rozkład ich sumy. Oblicz prawdopodobieństwo, że suma nie przekroczy siedmiu. |
| S15 | Wartość oczekiwana i wariancja zmiennej losowej | Porównaj dwie loterie o tej samej oczekiwanej wypłacie, lecz różnym ryzyku. |
| S16 | Próba Bernoulliego i rozkład dwumianowy | Oblicz szansę co najmniej dwóch trafień w pięciu niezależnych próbach. Zmień prawdopodobieństwo trafienia. |
| S17 | Rozkład Poissona | Oblicz szansę braku zgłoszeń w godzinę i w pół godziny przy stałej intensywności zgłoszeń. |
| S18 | Rozkład normalny i standaryzacja | Przelicz wyniki dwóch testów na jednostki odchylenia standardowego. Porównaj odsetki obserwacji w granicach jednego odchylenia od średniej z modelem normalnym. |

### 4. Od próby do populacji

| Nr | Temat lekcji | Przykład ćwiczenia w SQL i R |
| --- | --- | --- |
| S19 | Dobór próby i błąd selekcji | Porównaj średnią z próby losowej i z ankiety dostępnej tylko rano ze znaną średnią dla wszystkich kursów. |
| S20 | Estymacja punktowa i obciążenie estymatora | W każdej próbie oblicz wariancję z mianownikiem n oraz n − 1. Dla obu metod porównaj średni wynik z rzeczywistą wariancją populacji. |
| S21 | Prawo wielkich liczb | Śledź średnią kolejnych rzutów kostką. Sprawdź, czy każdy dodatkowy rzut zmniejsza błąd. |
| S22 | Rozkład średniej, błąd standardowy i centralne twierdzenie graniczne | Pobieraj próby różnej wielkości z populacji o skośnym rozkładzie. Porównaj kształt i rozrzut rozkładów średnich. |
| S23 | Przedział ufności i poziom ufności | Zbuduj przedziały dla średniej przy znanym odchyleniu populacji. Policz, jaki odsetek przedziałów obejmuje prawdziwą średnią. |
| S24 | Bootstrap | Losuj ze zwracaniem z jednej próby. Oszacuj niepewność mediany i sprawdź wpływ liczby powtórzeń. |

### 5. Testowanie hipotez i testy statystyczne

Zacznij od planowania badania w części 5.1. Następnie wybierz część odpowiadającą pytaniu badawczemu i rodzajowi danych. Na koniec przejdź do interpretacji wyników w części 5.6.

W każdym ćwiczeniu z testem określ hipotezy, poziom istotności i założenia przed analizą wyników. Oblicz statystykę testową oraz wartość p lub porównaj statystykę z wartością krytyczną. Podaj oszacowanie efektu z przedziałem ufności, gdy ma to zastosowanie. Wyjaśnij wniosek w języku problemu.

#### 5.1. Od pytania badawczego do wyboru testu

| Nr | Temat lekcji | Przykład ćwiczenia w SQL i R |
| --- | --- | --- |
| S25 | Hipoteza zerowa i alternatywna, poziom istotności i wartość p | Przeprowadź dokładny test dwumianowy dla uczciwości monety. Porównaj pytania „czy moneta częściej daje orła?” i „czy moneta jest symetryczna?”. |
| S26 | Błędy I i II rodzaju oraz moc testu | Symuluj decyzje dla uczciwej i obciążonej monety. Sprawdź, jak liczba rzutów wpływa na wykrywanie odchylenia od 0,5. |
| S33 | Dobór testu i niezależność obserwacji | Dla trzech badań rozpoznaj rodzaj wyniku, liczbę grup i sposób powiązania pomiarów. Policz, ilu pasażerów wykonało 200 przejazdów. Oceń, czy przejazdy można traktować jako niezależne obserwacje. |
| S34 | Planowanie liczebności próby | Dla testu z S25 znajdź najmniejszą liczbę rzutów dającą co najmniej 80% mocy przy ustalonym prawdopodobieństwie orła. Powtórz obliczenia dla słabszego efektu. |
| S35 | Ocena normalności i test Jarque’a–Bery | Oblicz skośność i kurtozę dla symulowanych prób różnej wielkości. Zestaw wynik testu z kwantylami danych i rozkładu normalnego. Omów ograniczenia przybliżenia dla małych prób. |

#### 5.2. Średnie i zmienność

| Nr | Temat lekcji | Przykład ćwiczenia w SQL i R |
| --- | --- | --- |
| S36 | Test t Studenta dla jednej próby | Sprawdź, czy średni czas przejazdu różni się od deklarowanych 30 minut. Porównaj wynik testu dwustronnego z przedziałem ufności dla średniej. |
| S27 | Porównanie dwóch średnich i test t Welcha | Dla dwóch niezależnych grup oblicz różnicę średnich i statystykę testową. Sprawdź, jak zmienność wpływa na wynik przy tej samej różnicy. |
| S28 | Test t dla prób zależnych | Dopasuj czasy tych samych osób przed szkoleniem i po nim. Przeprowadź test dla różnic w parach i sprawdź, co zmienia błędne dopasowanie. |
| S38 | Jednoczynnikowa analiza wariancji i test F | Porównaj średnie czasy w trzech niezależnych grupach. Rozdziel zmienność wewnątrz grup i między grupami. Wyjaśnij, które pytania o poszczególne pary pozostają otwarte. |
| S37 | Porównanie wariancji i test Browna–Forsythe’a | Zastosuj analizę wariancji z S38 do bezwzględnych odchyleń czasów od median poszczególnych tras. Sprawdź, czy trasy o podobnych średnich różnią się zmiennością. |

#### 5.3. Proporcje i dane kategorialne

| Nr | Temat lekcji | Przykład ćwiczenia w SQL i R |
| --- | --- | --- |
| S39 | Test z dla dwóch niezależnych proporcji | Porównaj odsetki udanych zakupów w dwóch losowo przydzielonych grupach użytkowników. Podaj różnicę w punktach procentowych i sprawdź liczebności potrzebne do przybliżenia normalnego. |
| S29 | Tabele kontyngencji i test niezależności chi-kwadrat | Wyznacz oczekiwane liczebności przy niezależności linii i punktualności. Wskaż komórki o największym wkładzie do statystyki testowej. |
| S40 | Dokładny test Fishera dla tabeli 2 × 2 | Dla małej próby wypisz wszystkie tabele o tych samych sumach brzegowych. Oblicz dokładną wartość p i porównaj ją z przybliżeniem z S29. |
| S41 | Test McNemara dla sparowanych wyników binarnych | Zestaw odpowiedzi „tak” i „nie” tych samych osób przed kampanią i po niej. Sprawdź, czy zmiany w obu kierunkach są równie częste. |
| S42 | Test zgodności chi-kwadrat | Porównaj liczebności wyników rzutu kostką z rozkładem jednostajnym. Wskaż, czym to pytanie różni się od badania niezależności w S29. |

#### 5.4. Testy rangowe, test znaków i permutacje

| Nr | Temat lekcji | Przykład ćwiczenia w SQL i R |
| --- | --- | --- |
| S43 | Test znaków | Dla pomiarów w parach policz poprawy, pogorszenia i remisy. Zastosuj test dwumianowy do niezerowych różnic i wyjaśnij, jaką informację tracisz, pomijając ich wielkość. |
| S44 | Test rangowanych znaków Wilcoxona | Nadaj rangi wartościom bezwzględnym różnic w parach. Porównaj wynik z S43 i omów rolę symetrii rozkładu różnic. |
| S45 | Test U Manna–Whitneya | Porównaj oceny w dwóch niezależnych grupach, uwzględniając remisy. Zbadaj przykład, w którym grupy mają równe mediany, ale różne kształty rozkładów. |
| S46 | Test Kruskala–Wallisa | Porównaj rangi ocen w trzech niezależnych grupach. Oblicz poprawkę na remisy i sprawdź, jak zmienia statystykę testową. |
| S47 | Test permutacyjny | Dla małego eksperymentu z losowym przydziałem do dwóch grup wylicz różnice średnich dla wszystkich dopuszczalnych przydziałów. Porównaj wynik z losową próbą permutacji. |

#### 5.5. Wiele porównań i eksperymenty

| Nr | Temat lekcji | Przykład ćwiczenia w SQL i R |
| --- | --- | --- |
| S48 | Wielokrotne testowanie i korekty Bonferroniego oraz Holma | Symuluj serie testów przy prawdziwych hipotezach zerowych. Porównaj odsetek serii z co najmniej jednym fałszywym odrzuceniem przed korektą i po obu korektach. |
| S49 | Porównania post hoc i test Tukeya | Wróć do trzech grup z S38. Dla równolicznych prób wyznacz jednoczesne przedziały ufności dla wszystkich różnic średnich i wskaż pary, dla których przedział wyklucza zero. |
| S50 | Testy A/B i przedwczesne kończenie eksperymentu | Symuluj eksperymenty, w których obie wersje są równie skuteczne. Porównaj częstość fałszywych alarmów przy jednym teście na końcu i przy codziennym testowaniu wszystkich zebranych danych aż do pierwszego istotnego wyniku lub końca badania. |

#### 5.6. Interpretacja wyników

| Nr | Temat lekcji | Przykład ćwiczenia w SQL i R |
| --- | --- | --- |
| S51 | Wielkość efektu i znaczenie praktyczne | Porównaj badania o tej samej oszacowanej oszczędności czasu i różnych liczebnościach prób. Zestaw wartości p i przedziały ufności z ustalonym wcześniej progiem użytecznej zmiany. |
| S52 | Testowanie równoważności metodą dwóch testów jednostronnych (TOST) | Przyjmij dopuszczalną różnicę czasów od −2 do 2 minut. Znajdź przykład, w którym test dwustronny nie wykrywa różnicy, a dane wciąż nie pozwalają potwierdzić równoważności. |

### 6. Zależności i ich interpretacja

| Nr | Temat lekcji | Przykład ćwiczenia w SQL i R |
| --- | --- | --- |
| S30 | Korelacja Pearsona i korelacja rang Spearmana | Porównaj współczynniki dla zależności rosnącej, lecz nieliniowej. Dodaj skrajną obserwację. |
| S31 | Prosta regresja liniowa i reszty | Oszacuj czas podróży na podstawie odległości. Policz reszty i znajdź odcinki, dla których model systematycznie zaniża czas. |
| S32 | Korelacja, przyczynowość i paradoks Simpsona | Porównaj punktualność dwóch przewoźników ogółem i osobno na każdej trasie. Wyjaśnij, jak udział trudnych tras może odwrócić ranking. |

## Logika

### 1. Rachunek zdań

| Nr | Temat lekcji | Przykład ćwiczenia w SQL i R |
| --- | --- | --- |
| L01 | Zdanie logiczne i wartość logiczna | Sprawdź na rozkładzie jazdy, które zdania o godzinach odjazdu są prawdziwe. Ustal, jakiej informacji wymaga zdanie „kurs jest spóźniony”. |
| L02 | Negacja, koniunkcja i alternatywa | Zbuduj tabelę prawdy dla dwóch warunków. Znajdź wiersz, w którym „lub” różni się od „albo jedno, albo drugie”. |
| L03 | Nawiasy i kolejność wykonywania działań | Porównaj dwa sposoby grupowania warunków dotyczących dnia tygodnia, godziny i rodzaju biletu. Wypisz różniące się decyzje. |
| L04 | Implikacja oraz warunki konieczne i wystarczające | Znajdź naruszenia reguły „jeżeli pasażer korzysta z ulgi, to ma uprawnienie”. Sprawdź, co zmienia odwrócenie reguły. |
| L05 | Równoważność, tautologia i sprzeczność | Wygeneruj wszystkie wartościowania dwóch zdań i sprawdź, czy dwie reguły przyznawania zniżki są równoważne. |
| L06 | Prawa de Morgana i upraszczanie warunków | Przepisz negację złożonego filtra. Sprawdź zgodność wyników dla wszystkich kombinacji wartości prawda i fałsz. |

### 2. Poprawne wnioskowanie

| Nr | Temat lekcji | Przykład ćwiczenia w SQL i R |
| --- | --- | --- |
| L07 | Przesłanki, wniosek i wynikanie logiczne | Wyszukaj wartościowania, w których wszystkie przesłanki są prawdziwe, a wniosek jest fałszywy. |
| L08 | Modus ponens, modus tollens i typowe błędy | Porównaj dwie poprawne reguły z błędem potwierdzania następnika i błędem zaprzeczania poprzednikowi. Znajdź kontrprzykłady. |
| L09 | Dowód wprost, kontrapozycja i dowód nie wprost | Sprawdź na liczbach całkowitych zdanie „jeśli kwadrat liczby jest parzysty, to liczba jest parzysta”. Wyjaśnij, czego nie rozstrzyga test na ograniczonym zakresie. |
| L10 | Spełnialność i spójność zbioru reguł | Wygeneruj wszystkie obsady trzech dyżurów. Sprawdź, po dodaniu którego ograniczenia znika ostatnia dopuszczalna obsada. |

### 3. Predykaty i kwantyfikatory

| Nr | Temat lekcji | Przykład ćwiczenia w SQL i R |
| --- | --- | --- |
| L11 | Predykat, zmienna i dziedzina | Sprawdź warunek „czas przejazdu jest krótszy niż 30 minut” dla wybranej linii i dla wszystkich linii. |
| L12 | Kwantyfikatory „dla każdego” i „istnieje” | Ustal, na których liniach wszystkie kursy były punktualne, a na których przynajmniej jeden. Uwzględnij linię bez kursów. |
| L13 | Negowanie kwantyfikatorów | Porównaj zdania „nie każdy kurs był punktualny” i „żaden kurs nie był punktualny”. Wskaż kurs rozstrzygający pierwsze zdanie. |
| L14 | Kolejność kwantyfikatorów | Odróżnij sytuację, w której każdy student przeczytał jakąś książkę, od sytuacji, w której jedną książkę przeczytali wszyscy. |

### 4. Zbiory, relacje i brak informacji

| Nr | Temat lekcji | Przykład ćwiczenia w SQL i R |
| --- | --- | --- |
| L15 | Zbiory, przynależność i zawieranie | Wyznacz sumę, część wspólną i różnicę zbiorów pasażerów dwóch linii. Sprawdź wpływ powtarzających się przejazdów. |
| L16 | Relacje i ich własności | Dla relacji „istnieje bezpośredni przejazd z A do B” sprawdź zwrotność, symetrię i przechodniość. Wypisz kontrprzykłady. |
| L17 | Relacje równoważności i klasy abstrakcji | Pogrupuj kursy według wspólnej stacji początkowej. Sprawdź, czy każdy kurs należy do dokładnie jednej klasy. |
| L18 | Logika trójwartościowa i brak informacji | Rozszerz tabelę z L02 o brakujące wartości. Porównaj wyniki negacji oraz filtrowania w SQL i R. Sprawdź, czy filtr i jego negacja obejmują wszystkie wiersze. |

## Jak łączyć działy

| Pytanie | Tematy do zestawienia |
| --- | --- |
| Kiedy słowo „lub” prowadzi do podwójnego liczenia? | L02 i L15 przed S09 |
| Czy „jeżeli pada, to kurs jest opóźniony” znaczy tyle samo co „w czasie deszczu opóźnienia są częstsze”? | L04 i L07 przed S11–S12 |
| Czy jeden kontrprzykład wystarczy, by odrzucić twierdzenie ogólne? A co z hipotezą statystyczną? | L09 i L13 przed S25–S26 |
