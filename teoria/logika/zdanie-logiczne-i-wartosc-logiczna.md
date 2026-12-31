# L01. Zdanie logiczne i wartość logiczna

**Na tablicy widnieje godzina 08:10. Czy to wystarczy, żeby uznać, że autobus odjechał za późno?**

Po tej lekcji odróżnisz zdanie logiczne od pytania, polecenia i warunku z niewskazanym obiektem. Zobaczysz też, dlaczego brak informacji o zdarzeniu nie przesądza o jego przebiegu. Nie potrzebujesz wcześniejszej wiedzy z logiki.

## Od wypowiedzi do zdania

W logice klasycznej **zdanie logiczne** to wypowiedź, której w ustalonym znaczeniu i kontekście przysługuje dokładnie jedna z dwóch wartości logicznych, prawda albo fałsz. Fałszywa wypowiedź też jest zdaniem logicznym.

Rozważmy jeden poniedziałek i jeden przystanek. Godziny dotyczą tego samego dnia i są dokładne do minuty. Uznajemy odjazd za spóźniony, jeśli odbył się później, niż przewiduje rozkład.

| Kurs | Planowany odjazd | Rzeczywisty odjazd |
| --- | --- | --- |
| A | 08:10 | 08:10 |
| B | 08:05 | 08:10 |
| C | 08:15 | 08:10 |

| Wypowiedź | Ocena | Uzasadnienie |
| --- | --- | --- |
| „Kurs B odjechał za późno.” | Prawda | Odjechał pięć minut po planie. |
| „Kurs A odjechał za późno.” | Fałsz | Odjechał dokładnie o planowanej godzinie. |
| „Czy kurs C odjechał przed czasem?” | Pytanie | Można na nie odpowiedzieć, ale samo niczego nie stwierdza. |
| „Poczekaj na kurs A!” | Polecenie | Można je wykonać lub zignorować. |

## Czego brakuje w zdaniu „kurs jest spóźniony”?

Jeśli rozmówcy wskazują ten sam kurs na tablicy, kontekst może wystarczyć. Jeśli do wyboru są trzy kursy, potrzebujemy informacji, o który chodzi.

Możemy zapisać ten warunek jako $P(x)$, gdzie $x$ oznacza jeden z kursów A, B lub C. Takie wyrażenie z wolną zmienną nazywamy **formą zdaniową**. Po podstawieniu konkretnego kursu otrzymujemy zdanie. W naszym rozkładzie $P(A)$ jest fałszywe, $P(B)$ prawdziwe, a $P(C)$ fałszywe.

## Wartość zdania a nasza wiedza

Załóżmy, że z raportu zniknęła rzeczywista godzina odjazdu kursu B. Wiemy, że odjechał. Zdanie „kurs B odjechał po 08:05” nadal opisuje konkretne zdarzenie. Z niepełnego raportu nie ustalimy, czy jest prawdziwe. Wpisanie „fałsz” oznaczałoby, że mamy podstawę wykluczyć odjazd po 08:05.

Podobna pułapka dotyczy słowa „późno”. Jeśli przewoźnik liczy jako spóźnione dopiero odjazdy **o więcej niż pięć minut** po planie, kurs B nie spełnia tego warunku. Zmieniliśmy kryterium, choć zdarzenie pozostało takie samo.

## Cztery powody, dla których trudno odpowiedzieć

| Wypowiedź | Gdzie leży trudność? | Co pozwala ją rozstrzygnąć? |
| --- | --- | --- |
| „Jutro mam wolne.” | Kontekst | Ustalenie osoby i daty wypowiedzi, a potem sprawdzenie grafiku. |
| „Wszyscy nie zdążyli.” | Dwa możliwe znaczenia | Rozróżnienie między „nikt nie zdążył” a „nie wszyscy zdążyli”. Gdy jedna z trzech osób zdążyła, tylko drugie zdanie jest prawdziwe. |
| „Przejazd był wygodny.” | Ocena zależy od osoby i kryterium | Zdanie „Ada zaznaczyła w ankiecie odpowiedź «wygodny»” opisuje sprawdzalny fakt o jej opinii. |
| „Tysięczna cyfra po przecinku w rozwinięciu liczby $\pi$ jest parzysta.” | Możemy nie znać cyfry | Pozycja i zapis dziesiętny jednoznacznie ją określają. Zdanie ma wartość logiczną także przed sprawdzeniem tej cyfry. |

Przy opinii łatwo pomylić dwa pytania. Potwierdzenie, że Ada wybrała daną odpowiedź, nie dowodzi, że wszyscy pasażerowie uznali fotel za wygodny. W [S02](../statystyka/rodzaje-zmiennych-i-skale-pomiaru.md) odpowiedź z ankiety staje się wartością zmiennej porządkowej, gdy dostępne odpowiedzi mają ustaloną kolejność.

## Od słów do kryterium w raporcie

1. Ustalamy obiekt, np. poniedziałkowy kurs B na wskazanym przystanku.
2. Oznaczamy godzinę planową przez $t_p$, a rzeczywistą przez $t_r$. Obie mierzymy w minutach od tego samego początku.
3. Zapisujemy regułę „po planie” jako $t_r > t_p$. Dla kursu B po 08:00 mamy $10 > 5$, czyli prawdę.
4. W raporcie z nieznanym czasem rzeczywistym zaznaczamy brak wyniku oceny. Osobno podajemy liczbę kursów, które udało się sprawdzić. Dzięki temu awaria rejestratora nie poprawi pozornie punktualności.

**Odpowiedź.** Sama godzina 08:10 nie wystarcza. W przykładzie oznacza kolejno odjazd zgodny z planem, spóźniony i przedwczesny. Najpierw doprecyzuj znaczenie zdania, a potem sprawdź, czy masz dane potrzebne do jego oceny.

## Źródło

Oscar Levin, *Discrete Mathematics: An Open Introduction*, [Mathematical Statements](https://discrete.openmathbooks.org/dmoi3/sec_intro-statements.html) — zdania, wartości logiczne i predykaty.

[Przejdź do ćwiczeń](../../cwiczenia/logika/zdanie-logiczne-i-wartosc-logiczna.Rmd)
