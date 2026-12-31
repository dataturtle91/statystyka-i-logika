# S09. Przestrzeń wyników i działania na zdarzeniach

**Na festynie uczestnik rzuca czerwoną i białą kostką. Dostaje jeden żeton, jeśli wyrzuci dublet lub więcej niż osiem oczek łącznie. Czy organizator może obiecać, że szansa na żeton wynosi co najmniej 40%?**

Po lekcji odróżnisz pojedynczy wynik od zdarzenia, policzysz szansę spełnienia przynajmniej jednego warunku i rozpoznasz pułapkę podwójnego liczenia. Przydadzą się [odsetki z S04](liczebnosci-odsetki-i-dominanta.md) i znaczenie [„lub” z L02](../logika/negacja-koniunkcja-i-alternatywa.md).

## Co zapisujemy po rzucie?

Wynik $(5,4)$ oznacza pięć oczek na czerwonej kostce i cztery na białej. Wynik $(4,5)$ ma tę samą sumę, ale inne kolory przy liczbach. Oba dają żeton. Przy $(5,5)$ uczestnik spełnia oba warunki i wciąż dostaje tylko jeden żeton.

Jedna próba to wspólny rzut dwiema kostkami. Jednostką pomiaru jest oczko. Zakładamy, że każda kostka ma sześć jednakowo prawdopodobnych ścian i że wynik jednej nie zmienia szans drugiej. Rozważamy wszystkie możliwe odczyty obu kostek. W modelu nie ma braków. W rzeczywistej grze nieczytelny rzut wymaga osobnej zasady, np. ponownego rzutu obiema kostkami.

**Przestrzeń wyników** $\Omega$ to zbiór wszystkich możliwych wyników pojedynczej próby. Każdej z sześciu liczb na czerwonej kostce odpowiada sześć możliwości na białej. Stąd

$$
\Omega=\{(i,j): i,j\in\{1,2,3,4,5,6\}\},\qquad |\Omega|=6\cdot6=36.
$$

Pionowe kreski oznaczają liczbę elementów zbioru. **Zdarzenie** to podzbiór przestrzeni wyników. Zachodzi wtedy, gdy uzyskany wynik do niego należy. Niech $A$ oznacza dublet ($i=j$), a $B$ sumę większą niż osiem ($i+j>8$).

| Działanie | Kiedy zachodzi? | Przykład |
| --- | --- | --- |
| Suma $A\cup B$ | Zachodzi przynajmniej jedno zdarzenie | $(5,4)$ lub $(5,5)$ |
| Iloczyn $A\cap B$ | Zachodzą oba | $(5,5)$ |
| Różnica $A\setminus B$ | Zachodzi tylko pierwsze | $(4,4)$ |
| Dopełnienie $A^c$ | Nie zachodzi pierwsze | $(5,4)$ |

## Jeden kwadrat, jeden wynik

Wiersz wskazuje czerwoną kostkę, kolumna białą. Litera oznacza spełniony warunek, **AB** oznacza oba, a kropka brak wygranej.

| Czerwona / biała | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | A | · | · | · | · | · |
| 2 | · | A | · | · | · | · |
| 3 | · | · | A | · | · | B |
| 4 | · | · | · | A | B | B |
| 5 | · | · | · | B | **AB** | B |
| 6 | · | · | B | B | B | **AB** |

1. Na przekątnej leży sześć dubletów. To wszystkie wyniki z $A$.
2. Sumy 9, 10, 11 i 12 występują odpowiednio w 4, 3, 2 i 1 polach. Daje to 10 wyników z $B$.
3. Pola $(5,5)$ i $(6,6)$ policzyliśmy po dwa razy. Każde z nich wymaga odjęcia jednej kopii.

$$
|A\cup B|=|A|+|B|-|A\cap B|=6+10-2=14.
$$

W skończonej przestrzeni **jednakowo prawdopodobnych** wyników prawdopodobieństwo zdarzenia $E$ wynosi $P(E)=|E|/|\Omega|$. Dzielimy przez 36, bo każde pole ma taką samą szansę. Zatem

$$
P(A\cup B)=\frac{14}{36}=\frac{7}{18}\approx 38{,}89\%.
$$

Pozostałe 22 pola dają przegraną. Z [prawa de Morgana](../logika/prawa-de-morgana-i-upraszczanie-warunkow.md) wynika, że $(A\cup B)^c=A^c\cap B^c$. Przegrana wymaga różnych liczb **i** sumy co najwyżej osiem.

## Dwie pułapki przy ustalaniu szans

Dodanie $6/36+10/36$ dałoby ponad 44%. Takie dodawanie wprost zakłada **rozłączność** zdarzeń, czyli brak wspólnych wyników. Wystarczy dublet piątek, by obalić to założenie. Ogólna reguła działa także przy nierównych szansach poszczególnych wyników.

$$
P(A\cup B)=P(A)+P(B)-P(A\cap B).
$$

Można też zapisywać tylko sumy od 2 do 12. Błędem byłoby wówczas przyznanie każdej z jedenastu sum szansy $1/11$. Sumę 2 daje wyłącznie $(1,1)$, a sumę 7 aż sześć par. Ponadto z samej sumy 8 nie da się rozpoznać, czy wypadło $(4,4)$, czy $(3,5)$. W pierwszym przypadku przysługuje żeton.

**Odpowiedź.** Obecna reguła nie osiąga 40%. Organizator powinien zmienić komunikat albo dopuścić dodatkowe wyniki. Nawet przy uczciwych kostkach odsetek zwycięstw w krótkiej serii może odbiegać od obliczonej szansy.

**Zasada do zapamiętania.** Najpierw ustal, co odróżnia wyniki i czy mają równe szanse. Przy nagrodzie za „co najmniej jeden warunek” każdy zwycięski wynik policz raz.

## Źródła

Hossein Pishro-Nik, *Introduction to Probability, Statistics, and Random Processes*, [1.3.1, Random Experiments](https://www.probabilitycourse.com/chapter1/1_3_1_random_experiments.php) oraz [1.3.3, Finding Probabilities](https://www.probabilitycourse.com/chapter1/1_3_3_finding_probabilities.php).

[Przejdź do ćwiczeń](../../cwiczenia/statystyka/przestrzen-wynikow-i-dzialania-na-zdarzeniach.Rmd)
