# S06. Kwantyle, rozstęp międzykwartylowy i obserwacje odstające

**Dziewięć osób czekało na obsługę od 4 do 40 minut. Czy najdłuższy czas jest na tyle nietypowy, że trzeba sprawdzić zapis? A co z czasem 28 minut?**

Po lekcji wyznaczysz kwartyle, opiszesz rozrzut środkowej części danych i odróżnisz sygnał do kontroli od dowodu błędu. Punktem wyjścia jest [mediana z S05](srednia-mediana-i-srednia-wazona.md).

## Trzy punkty orientacyjne

Jedna obserwacja to czas od pobrania numerka do rozpoczęcia obsługi jednej osoby. Wszystkie dziewięć pomiarów jest znanych. Po uporządkowaniu otrzymujemy

| Pozycja | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Minuty | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 28 | 40 |

Piąta pozycja dzieli szereg na pół. Jest na niej 12 minut. Połowa drogi od pierwszej do piątej pozycji wypada na trzeciej, a od piątej do ostatniej na siódmej. W tych miejscach odczytujemy 8 i 16 minut.

**Kwantyl rzędu $p$** wskazuje miejsce w uporządkowanym rozkładzie odpowiadające udziałowi $p$ od dolnego końca. Kwartyle $Q_1$, $Q_2$, $Q_3$ to kwantyle rzędów $0{,}25$, $0{,}5$, $0{,}75$. Drugi kwartyl jest medianą. W małej próbie lub przy remisach odsetek pomiarów poniżej kwantyla może różnić się od $100p\%$.

## Gdy pozycja wypada między pomiarami

Stosujemy interpolację liniową zwaną metodą typu 7. Dla $n\geq1$ znanych wartości uporządkowanych rosnąco i $0\leq p\leq1$ pozycja liczona od jedynki wynosi

$$
h=1+(n-1)p.
$$

Liczba $n-1$ to liczba odstępów między pozycjami. Jeżeli $h$ jest całkowite, odczytujemy wskazaną wartość. Jeżeli $h=j+g$, gdzie $j$ jest częścią całkowitą i $0<g<1$, pokonujemy ułamek $g$ drogi między sąsiednimi pomiarami $x_{(j)}$ i $x_{(j+1)}$.

$$
Q(p)=x_{(j)}+g\bigl(x_{(j+1)}-x_{(j)}\bigr).
$$

Dla dziewięciu czasów pierwszy kwartyl ma pozycję $1+8\cdot0{,}25=3$, a trzeci $1+8\cdot0{,}75=7$. Gdyby brakowało ostatniego pomiaru, mielibyśmy osiem czasów. Pierwszy kwartyl wypadłby na pozycji $2{,}75$, czyli $6+0{,}75(8-6)=7{,}5$ minuty. Takiego czasu nikt nie musiał zaobserwować. Inne konwencje wyznaczania kwantyli mogą dać inne wartości, dlatego w raporcie podajemy metodę.

## Jak daleko jest daleko?

1. **Rozstęp międzykwartylowy** to $IQR=Q_3-Q_1=16-8=8$ minut. Opisuje szerokość środkowej części rozkładu w jednostce pomiaru.
2. Reguła $1{,}5\,IQR$ rozszerza przedział między kwartylami w obie strony o $1{,}5\cdot8=12$ minut. Dolna granica to $L=Q_1-1{,}5\,IQR=-4$, górna to $U=Q_3+1{,}5\,IQR=28$ minut. Ujemna granica jest wynikiem rachunku. Ujemny czas oczekiwania nadal wymagałby kontroli.
3. Oznaczamy pomiary, dla których $x<L$ lub $x>U$. Czas 28 minut leży dokładnie na granicy, więc jej nie przekracza. Czas 40 minut jest obserwacją odstającą według tej reguły.

## Czy usunąć 40 minut?

Przerwa w pracy stanowiska mogła rzeczywiście wydłużyć oczekiwanie. Jeśli potwierdzają to godziny wydania numerka i rozpoczęcia obsługi, odrzucenie pomiaru ukryje skutek przerwy. Zawodzi założenie, że każda nietypowa wartość jest błędem. Z drugiej strony omyłkowo wpisane 12 zamiast 14 minut przeszłoby tę kontrolę.

Automatyczne powtarzanie usuwania też ma konsekwencje. Bez 40 minut trzeci kwartyl wyniesie $14+0{,}25(16-14)=14{,}5$. Nowa górna granica to $14{,}5+1{,}5(14{,}5-7{,}5)=25$. Teraz 28 minut przekracza granicę, choć sam pomiar pozostał taki sam.

**Odpowiedź.** W pełnej dziewiątce sprawdzenia według reguły wymaga 40 minut. Czas 28 minut pozostaje na granicy. **Najpierw oznacz nietypowy wynik, potem ustal jego pochodzenie.** Braki zgłaszaj osobno jak w [S03](braki-danych-i-duplikaty.md). Bez żadnego znanego pomiaru nie wyznaczamy kwartylów.

## Źródła

- NIST, [Box Plot, rozdział 1.3.3.7](https://www.itl.nist.gov/div898/handbook/eda/section3/boxplot.htm), granice oparte na rozstępie międzykwartylowym.
- R Core Team, [Sample Quantiles](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/quantile.html), definicja typu 7.

[Przejdź do ćwiczeń](../../cwiczenia/statystyka/kwantyle-rozstep-miedzykwartylowy-i-obserwacje-odstajace.Rmd)
