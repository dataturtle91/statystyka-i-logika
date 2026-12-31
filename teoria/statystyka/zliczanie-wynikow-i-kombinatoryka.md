# S10. Zliczanie wyników i kombinatoryka

**Ala, Bartek, Celina i Daniel mogą poprowadzić spotkanie. Organizator ma sześć kart do losowania. Czy wystarczy po jednej karcie na każdy dwuosobowy zespół? A jeśli karta ma też wskazywać, kto prowadzi, a kto robi notatki?**

Po lekcji dobierzesz sposób liczenia do znaczenia kolejności i możliwości powtórzeń. Przyda się pojęcie [wyniku z S09](przestrzen-wynikow-i-dzialania-na-zdarzeniach.md) oraz umiejętność mnożenia ułamków.

## Czy zamiana miejsc coś zmienia?

Na karcie AB są Ala i Bartek. W losowaniu zespołu BA wskazuje te same osoby. Gdy pierwsza litera oznacza prowadzenie, a druga robienie notatek, BA wyznacza Bartka do prowadzenia. Zmienia się decyzja organizatora.

Jedna obserwacja w wykazie możliwości to jedna dopuszczalna karta. Liczymy karty w sztukach. Mamy kompletną listę czterech różnych osób. Każda może pełnić każdą funkcję, ale jedna osoba nie może dostać obu naraz. Nie brakuje informacji o dostępności.

| Zespół | Pierwsza możliwa obsada | Druga możliwa obsada |
| --- | --- | --- |
| AB | AB | BA |
| AC | AC | CA |
| AD | AD | DA |
| BC | BC | CB |
| BD | BD | DB |
| CD | CD | DC |

## Od obsad do zespołów

**Reguła mnożenia** pozwala policzyć przebiegi kolejnych kroków. Jeśli pierwszy krok ma $a$ możliwości, a po każdej z nich drugi ma $b$ możliwości, łącznie jest $a\cdot b$ przebiegów.

1. Prowadzenie można powierzyć jednej z czterech osób. Po każdym wyborze pozostają trzy osoby do notowania. Otrzymujemy $4\cdot3=12$ obsad.
2. Przy wyborze zespołu obie obsady z tego samego wiersza oznaczają ten sam wynik. Każdy zespół występuje dokładnie dwa razy. Dlatego liczba zespołów wynosi $12/2=6$.
3. Gdyby jedna osoba mogła pełnić obie funkcje, drugi wybór znów miałby cztery możliwości. Powstałoby $4^2=16$ obsad. Cztery dodatkowe karty to AA, BB, CC i DD.

## Jak obliczyć wynik dla większej grupy?

Niech $n$ oznacza liczbę różnych osób, a $k$ liczbę obsadzanych miejsc. Przy wyborze bez powtórzeń mamy $0\leq k\leq n$. Silnia $n!$ to iloczyn liczb całkowitych od 1 do $n$, przy czym $0!=1$.

**Wariacja bez powtórzeń** to uporządkowany wybór $k$ różnych osób. Z każdym wyborem ubywa jedna możliwość. Liczba takich wyborów wynosi

$$
V(n,k)=\frac{n!}{(n-k)!}.
$$

W ilorazie skracają się czynniki od 1 do $n-k$. Dla czterech osób i dwóch funkcji pozostaje $4\cdot3$. Przy wykorzystaniu wszystkich osób ($k=n$) każda kolejność jest **permutacją** całej grupy, a kolejności jest $n!$.

**Kombinacja bez powtórzeń** to wybór grupy bez przypisywania miejsc. Każdą grupę $k$ osób można uporządkować na $k!$ sposobów. Po usunięciu tej wielokrotności otrzymujemy symbol Newtona, czytany „$n$ po $k$”.

$$
\binom{n}{k}=\frac{V(n,k)}{k!}=\frac{n!}{k!(n-k)!}.
$$

Na przykład z pięciu osób można wybrać $5\cdot4\cdot3=60$ obsad trzech funkcji. Jedną trójkę da się ustawić na $3\cdot2\cdot1=6$ sposobów. Zostaje $60/6=10$ różnych trójek. Jeżeli natomiast obsadzamy $k$ różnych miejsc i na każdym wolno ponownie wybrać dowolną z $n$ osób, liczba obsad wynosi $n^k$.

## Kiedy dzielenie przez dwa zawodzi?

Załóżmy, że prowadzić mogą tylko Ala i Bartek. Każde z nich ma trzy osoby do wyboru jako pomoc, więc nadal istnieje $2\cdot3=6$ obsad. Czy to trzy zespoły?

Zespół AB ma dwie obsady. Zespoły AC, AD, BC i BD mają po jednej, bo Celina i Daniel mogą tylko notować. Zespół CD odpada. Łącznie mamy **pięć** zespołów. Zawiodło założenie o jednakowej liczbie obsad każdego zespołu.

Przy jednakowych szansach sześciu kart z rolami zespół AB ma szansę $2/6$, a AC tylko $1/6$. Jeśli celem są równe szanse zespołów, można wylosować jedną z pięciu kart zespołowych, a potem przydzielić dozwolone role. To zastosowanie zasady z S09. Równe szanse kart nie zawsze dają równe szanse grup.

**Odpowiedź.** Przy pełnej dostępności sześć kart wystarczy dla zespołów. Na wszystkie obsady trzeba przygotować dwanaście kart. **Przed dzieleniem liczby ustawień sprawdź, ile ustawień odpowiada każdemu wynikowi, który chcesz policzyć.**

## Źródła

Oscar Levin, *Discrete Mathematics: An Open Introduction*, [1.3, Combinations and Permutations](https://discrete.openmathbooks.org/dmoi3/sec_counting-combperm.html).

[Przejdź do ćwiczeń](../../cwiczenia/statystyka/zliczanie-wynikow-i-kombinatoryka.Rmd)
