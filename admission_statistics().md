Funkcja na podstawie danych indywidualnych o rekrutacjach, danych o wynikach maturalnych oraz o limitach przyjęć przygotowuje zestaw statystyk opisujących przebieg rekrutacji na poszczególne kierunki studiów.
Funkcja zawiera pewne mechanizmy kontrolujące jakość danych. W celu sprawdzenia i poprawienia danych o rejestracjach i punktach rekrutacyjnych warto skorzystać z funkcji [prepare_regsitrations()](https://github.com/ZajacT/ASIA1/wiki/prepare_regsitrations()).

[Argumenty funkcji](https://github.com/ZajacT/ASIA1/wiki/admission_statistics()#argumenty-funkcji)

[Pliki wsadowe - wymagane zmienne](https://github.com/ZajacT/ASIA1/wiki/admission_statistics()#pliki-wsadowe---wymagane-zmienne)

[Opis działania funkcji](https://github.com/ZajacT/ASIA1/wiki/admission_statistics()#opis-działania-funkcji)

[Plik wynikowy](https://github.com/ZajacT/ASIA1/wiki/admission_statistics()#plik-wynikowy)

# Argumenty funkcji

* groupingVariable - nazwa kolumny zawierającej kody kierunków studiów w pliku z rejestracjami. Domyślnie jest to kolumna "studia". Dzięki temu możliwe jest podanie w zbiorach kilku zmiennych grupujących i wybranie, która ma być użyta w danym momencie.
* registrations - ścieżka do pliku csv lub xlsx z danymi o rejestracjach w tym o punktach rekrutacyjnych.
* exams - ścieżka do pliku csv lub xlsx z danymi o wynikach egzaminów maturalnych.
* output - ścieżka do pliku w którym mają być zapisane wyniki (plik musi istnieć, zostanie nadpisany)
* limits - ścieżka do pliku csv lub xlsx z limitami przyjęć na studia

Przykładowe wywołanie funkcji z podaniem wszystkich argumentów (wszystkie pliki znajdują się katalogu roboczym):

`admission_statistics(groupingVariable = "studia", 
                     registrations = "pr_pop_rek.csv",
                     exams = "as_egzaminy.xlsx", 
                     limits = "as_limity.xlsx", 
                     output = "as_wyniki2.csv")`

Możliwe jest wywołanie funkcji bez wskazywania plików 

``admission_statistics()`

lub wskazanie tylko części plików

`admission_statistics(groupingVariable = "studia", 
                     registrations = "pr_pop_rek.csv",
                     exams = "as_egzaminy.xlsx")`

Jeśli ścieżki do plików nie zostaną zadeklarowane od razu, program poprosi użytkownika o wskazanie lokalizacji niezbędnych plików. Niewskazanie plików prowadzi do przerwania działania funkcji.

# Pliki wsadowe - wymagane zmienne

### registrations - plik z danymi o rejestracjach
- pesel - numer pesel lub inny unikalny identyfikator kandydata
- zmienna wskazująca kod kierunku studiów, na który kandydat się rekrutuje - domyślnie "studia". 
* rej – liczba rejestracji – ile razy została dokonana opłata rekrutacyjna na dany kierunek. Zasadniczo zmienna powinna przyjmować tylko wartość 1. 0 oznacza brak rejestracji na kierunek, więc obserwacja nie powinna znajdować się w zbiorze. Dopuszczalne są wartości większe od 1 zarezerwowane są dla przypadków, gdy kandydat kilkukrotnie rekrutował się na ten sam kierunek, np. w ramach kilku tur rekrutacji. Nie powinny to być wartości zbyt duże. Program ostrzeże użytkownika, jeśli wystąpią wartości większe niż 10. Z punktu widzenia funkcji nie ma różnicy pomiędzy wartością 1 a wartościami większymi od 1. Funkcja zlicza kandydatów, którzy dokonali choć jednej rejestracji. 
* zak – liczba zakwalifikowań – ile razy kandydat został zakwalifikowany. Za normalne uznawane są wartości od 0 do 10. W przypadku występowania innych program ostrzeże użytkownika. Wartość 0 oznacza brak zakwalifikowania. Wartość 1 lub więcej oznacza, iż kandydat został zakwalifikowany.
* prz – liczba przyjęć – ile razy kandydat został przyjęty. Zbiór wartości analogiczny jak w przypadku zmiennej zak. 
* pkt - wynik rekrutacyjny (punkty rekrutacyjne). Zmienna nie powinna przyjmować wartości ujemnych. 

Struktura pliku odpowiada strukturze pliku generowanego przez funkcję [prepare_regsitrations()](https://github.com/ZajacT/ASIA1/wiki/prepare_regsitrations())

### exams - plik z wynikami egzaminów maturalnych
- pesel
- egzamin - nazwa egzaminu - tekst w postaci M_przedmiot, np. M_Matematyka. Nazwy egzaminów nie rozpoczynające się od "M_" nie zostaną uwzględnione w obliczeniach.
- wynik_p - wynik z egzaminu na poziomie podstawowym 
- wynik_r - wynik z egzaminu na poziomie rozszerzonym 
Struktura pliku odpowiada strukturze pliku, który można pobrać z systemu IRK.

### limits - plik z danymi o limitach przyjęć
- zmienna wskazująca kod kierunku studiów, na który kandydat się rekrutuje - domyślnie "studia". 
- limitog - limit przyjęć ogółem. Dopuszczalne wartości: od 0 do 10000.
- (opcjonalnie) limitp - limit przyjęć w rekrutacji dla obywateli polskich. Dopuszczalne wartości: od 0 do 10000.
- (opcjonalnie) limitc - limit przyjęć w rekrutacji dla obcokrajowców. Dopuszczalne wartości: od 0 do 10000.
- maxpkt - maksymalna możliwa do osiągnięcia liczba punktów rekrutacyjnych. Nie może być ujemna.

# Opis działania funkcji
## Wczytywanie danych
Dane są wczytywane, sprawdzane są listy zmiennych oraz czy zmienne przyjmują dopuszczalne wartości. 
W przypadku wykrycia nieprawidłowości program wyświetli ostrzeżenie i spyta użytkownika, czy obliczenia mają być kontynuowane.
## Obliczanie podstawowych statystyk dla kierunków
* Ustalenie czy na danym kierunku liczba osób przyjętych ze znanym wynikiem rekrutacyjnym wynosi przynajmniej 10. Jeśli jest mniejsza, to program nie poda wartości statystyk (średniej itp.) liczby punktów rekrutacyjnych. 
* Obliczenie liczby kandydatów - zliczenie osób, które dokonały choć jednej rejestracji na dany kierunek
* Obliczanie liczby zakwalifikowanych - zliczanie osób, które choć raz zakwalifikowały się na dany kierunek
* Obliczanie liczby przyjętych - zliczanie osób, które choć raz zostały przyjęte na dany kierunek
* Obliczanie liczby osób przyjętych, dla których jest znana liczba punktów rekrutacyjnych
* Obliczanie wartości 1 decyla, 1 kwartyla, 3 kwartyla i 9 decyla i średniej liczby punktów rekrutacyjnych
## Obliczanie statystyk wyników maturalnych osób przyjętych
* Usunięcie danych dotyczących egzaminów o nazwie niezaczynającej się od "M_".
* Ustalenie które przedmioty (każdy poziom traktowany jest osobno) były zdawane przynajmniej przez 10 osób spośród przyjętych na dany kierunek. Jeśli liczba zdających jest mniejsza niż 10, to program nie poda statystyk dla danego przedmiotu. 
* Obliczenie liczby osób przyjętych zdających dany przedmiot i odsetka jaki te osoby stanowią wśród ogółu przyjętych.
* Obliczenie średniej, 1 decyla, 1 kwartyla, 3 kwartyla i 9 decyla wyników z poszczególnych egzaminów wśród przyjętych na dany kierunek. Uwzględniane są tylko osoby, które zdawały określony przedmiot. Wyniki są zaokrąglane do liczb całkowitych. 
## Dopisywanie danych o limitach 
* Jeśli zmienna grupująca (groupingVariable) nie przyjmuje unikalnych wartości w pliku o limitach, to poszczególne limity dla danego kodu studiów zostaną zsumowane, a MAXPKT przyjmie wartość równą najwyższej obserwowanej dla danego kodu. 
* Dołączanie informacji o limitach do pliku z danymi na temat kierunków.
## Wyliczanie wskaźników selekcyjności:
* liczby kandydatów na miejsce - liczba kandydatów / limit ogółem
* odsetka zakwalifikowanych kandydatów - liczba zakwalifikowanych / liczba kandydatów
* odsetka przyjętych wśród zakwalifikowanych - liczba przyjętych / liczba zakwalifikowanych 

# Plik wynikowy
Wiersze odpowiadają kierunkom studiów (tak jak zostały zdefiniowane w zmiennej gruopingVariable przez użytkownika). 

* studia - kod kierunku studiów
* LIM_OG - limit przyjęć
* LIM_P - limit przyjęć w rekrutacji dla obywateli polskich
* LIM_C - limit przyjęć w rekrutacji dla cudzoziemców 
* MAXPKT - maksymalna możliwa do osiągnięcia liczba punktów rekrutacyjnych.
* NREJ - liczba kandydatów
* NZAK - liczba zakwalifikowanych
* NPRZ - liczba przyjętych
* PRZ_PKT_NNa - liczba przyjętych dla których znana jest liczba punktów rekrutacyjnych. Jeśli wartość ta jest niższa niż 10, to statystyki punktów rekrutacyjnych nie są obliczane.
* PRZ_PKT_D1 - pierwszy decyl liczby punktów rekrutacyjnych wśród przyjętych
* PRZ_PKT_Q1 - pierwszy kwartyl liczby punktów rekrutacyjnych wśród przyjętych
* PRZ_PKT_Q3 - trzeci kwartyl liczby punktów rekrutacyjnych wśród przyjętych
* PRZ_PKT_D9 - dziewiąty decyl liczby punktów rekrutacyjnych wśród przyjętych
* PRZ_PKT_MEA - średnia liczby punktów rekrutacyjnych wśród przyjętych

Statystyki dla przedmiotów maturalnych. Nazwy zmiennych zaczynają się od "M_". Następny człon to nazwa przedmiotu (taka jak występuje w pliku z egzaminami). Potem występuje "_p" dla przedmiotów na poziomie podstawowym i "_r" dla przedmiotów na poziomie rozszerzonym. Ostatni człon oznacza parametr. Poniżej opisy zmiennych na przykładzie egzaminu z historii na poziomie podstawowym. 
* M_HISTORIA_p_PN - liczba przyjętych zdających dany egzamin maturalny
* M_HISTORIA_p_PPROC - procent przyjętych zdających dany egzamin maturalny
* M_HISTORIA_p_PSR - średni wynik z egzaminu wśród przyjętych 
* M_HISTORIA_p_PD1 - pierwszy decyl wyników z egzaminu wśród przyjętych 
* M_HISTORIA_p_PQ1 - pierwszy kwartyl wyników z egzaminu wśród przyjętych 
* M_HISTORIA_p_PQ3 - trzeci kwartyl wyników z egzaminu wśród przyjętych 
* M_HISTORIA_p_PD9 - dziewiąty decyl wyników z egzaminu wśród przyjętych 

* KM - liczba kandydatów na miejsce
* ZK - odsetek zakwalifikowanych kandydatów
* PZ - odsetek zakwalifikowanych, którzy podjęli studia.