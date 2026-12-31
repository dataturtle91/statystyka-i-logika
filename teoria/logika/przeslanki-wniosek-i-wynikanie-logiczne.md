# L07. Przesłanki, wniosek i wynikanie logiczne

**Organizator potwierdza, że zaproszenie wysłano e-mailem lub SMS-em. W rejestrze widać, że e-maila nie wysłano. Czy wiadomo już, że wysłano SMS?**

Po lekcji oddzielisz przesłanki od wniosku, znajdziesz kontrprzykład i ocenisz, kiedy tabela prawdy rozstrzyga sprawę. Przydadzą się [spójniki z L02](negacja-koniunkcja-i-alternatywa.md) oraz [tautologia z L05](rownowaznosc-tautologia-i-sprzecznosc.md).

## Które możliwości pozostają?

Rozważamy jedno zaproszenie do jednej osoby w ustalonym terminie. Niech $p$ oznacza „wysłano e-mail”, a $q$ „wysłano SMS”. Każde zdanie jest prawdziwe (1) lub fałszywe (0). Wysłanie obiema drogami jest możliwe. Chodzi o samo wysłanie, więc odczytanie wiadomości nie ma tu znaczenia.

Pierwsza wiadomość od organizatora pozostawia trzy możliwości. Mógł wysłać tylko e-mail, tylko SMS albo obie wiadomości. Druga informacja wyklucza oba warianty z e-mailem. Zostaje sam SMS.

**Przesłanki** to zdania przyjęte w rozumowaniu. Tutaj są nimi $p\lor q$ oraz $\neg p$. **Wniosek** to zdanie, które chcemy uzasadnić, tutaj $q$. Symbol $\lor$ oznacza „lub” dopuszczające obie możliwości, a $\neg$ oznacza zaprzeczenie.

## Kiedy wniosek wynika z przesłanek?

**Wartościowanie** przypisuje każdej literze wartość 0 albo 1. Zapis

$$
P_1,\ldots,P_k \models W
$$

oznacza, że w każdym wartościowaniu, w którym wszystkie przesłanki $P_1,\ldots,P_k$ są prawdziwe, wniosek $W$ też jest prawdziwy. Mówimy wtedy o **wynikaniu logicznym**. Jedno wartościowanie z prawdziwymi przesłankami i fałszywym wnioskiem to **kontrprzykład**. Szukamy więc prawdy całego warunku

$$
P_1\land\ldots\land P_k\land\neg W,
$$

gdzie $\land$ oznacza „i”. W tabeli $S$ jest skrótem dla łącznego warunku przesłanek $(p\lor q)\land\neg p$.

| $p$ | $q$ | $p\lor q$ | $\neg p$ | $S$ | $S\land\neg q$ |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 0 | 0 | 0 |

1. W pierwszym wierszu wniosek jest fałszywy. Odpada jednak również pierwsza przesłanka, więc wiersz nie podważa rozumowania.
2. Dwa ostatnie wiersze odpadają z powodu wysłanego e-maila. Druga przesłanka jest wtedy fałszywa.
3. Tylko drugi wiersz ma $S=1$. W tym wierszu $q=1$. Ostatnia kolumna składa się z samych zer.

Dwie litery dają $2^2=4$ wartościowania. Rozpatrzyliśmy wszystkie, co stanowi dowód. Równoważnie zdanie $S\to q$ jest tautologią. Strzałka $\to$ łączy zdania w jedną [implikację](implikacja-oraz-warunki-konieczne-i-wystarczajace.md), a $\models$ opisuje relację między przesłankami i wnioskiem.

## Gdy zmieni się jeden fakt

Przypuśćmy, że tym razem potwierdzono wysłanie e-maila. Kusi wniosek „skoro wybrano e-mail, SMS-a nie było”. Przesłankami są teraz $p\lor q$ i $p$. Ostatni wiersz tabeli spełnia obie, a wniosek $\neg q$ jest w nim fałszywy. Ukryte założenie o wyłączności kanałów nie wynika z „lub”. Do takiego wniosku potrzebna byłaby dodatkowa reguła wykluczająca wysyłkę obiema drogami.

Nawet tysiąc wpisów bez podwójnej wysyłki nie zastępuje pełnej tabeli prawdy. [Próba z rejestru](../statystyka/populacja-proba-i-jednostka-obserwacji.md) może nie obejmować możliwego przypadku. Z drugiej strony brak wiersza spełniającego przesłanki też wymaga uwagi. Z $p$ i $\neg p$ formalnie wynika dowolny wniosek, bo żaden wiersz nie spełnia obu. W praktyce taki raport wymaga wyjaśnienia sprzeczności.

**Odpowiedź.** Tak, jeśli obie informacje są prawdziwe, SMS został wysłany. Gdy rejestr jest niepełny, sam brak wpisu o e-mailu nie wystarcza do przyjęcia $\neg p$. Przed zamknięciem zgłoszenia trzeba wtedy sprawdzić historię wysyłki.

**Zasada do zapamiętania.** Najpierw ustal, w których wierszach wszystkie przesłanki są prawdziwe. Dopiero w tych wierszach szukaj fałszu wniosku. Osobno oceń wiarygodność przesłanek.

## Źródła

Oscar Levin, *Discrete Mathematics: An Open Introduction*, [3.1, Propositional Logic, część o poprawności argumentów](https://discrete.openmathbooks.org/dmoi3/sec_propositional.html).

[Przejdź do ćwiczeń](../../cwiczenia/logika/przeslanki-wniosek-i-wynikanie-logiczne.Rmd)
