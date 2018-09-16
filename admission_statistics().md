Funkcja na podstawie danych indywidualnych o rekrutacjach, danych o wynikach maturalnych oraz o limitach przyjęć przygotowuje zestaw statystyk opisujących przebieg rekrutacji na poszczególne kierunki studiów.
Funkcja zawiera pewne mechanizmy kontrolujące jakość danych. W celu sprawdzenia i poprawienia danych o rejestracjach i punktach rekrutacyjnych warto skorzystać z funkcji [prepare_regsitrations()](https://github.com/ZajacT/ASIA1/wiki/prepare_regsitrations()).

[Parametry funkcji](https://github.com/ZajacT/ASIA1/wiki/admission_statistics()#parametry-funkcji)

[Pliki wsadowe - wymagane zmienne](https://github.com/ZajacT/ASIA1/wiki/admission_statistics()#pliki-wsadowe---wymagane-zmienne)

[Opis działania funkcji](https://github.com/ZajacT/ASIA1/wiki/admission_statistics()#opis-działania-funkcji)

[Plik wynikowy](https://github.com/ZajacT/ASIA1/wiki/admission_statistics()#plik-wynikowy)

# Parametry funkcji

Parametry funkcji to:
* groupingVariable - nazwa kolumny zawierającej kody kierunków studiów w pliku z rejestracjami. Domyślnie jest to kolumna "studia". 
* registrations - ścieżka do pliku csv lub xlsx z danymi o rejestracjach w tym o punktach rekrutacyjnych.
* exams - ścieżka do pliku csv lub xlsx z danymi o wynikach egzaminów maturalnych.
* output - ścieżka do pliku w którym mają być zapisane wyniki (plik musi istnieć, zostanie nadpisany)
* limits - ścieżka do pliku csv lub xlsx z limitami przyjęć na studia

Przykładowe wywołanie funkcji z podaniem wszystkich parametrów (wszystkie pliki znajdują się katalogu roboczym):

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

Struktura pliku odpowiada strukturze pliku, który można pobrać z systemu IRK.

### limits - plik z danymi o limitach przyjęć
- zmienna wskazująca kod kierunku studiów, na który kandydat się rekrutuje - domyślnie "studia". 
- limitog - limit przyjęć ogółem. Dopuszczalne wartości: od 0 do 10000.
- limitp - limit przyjęć w rekrutacji dla obywateli polskich. Dopuszczalne wartości: od 0 do 10000.
- limitc - limit przyjęć w rekrutacji dla obcokrajowców. Dopuszczalne wartości: od 0 do 10000.
- maxpkt - maksymalna możliwa do osiągnięcia liczba punktów rekrutacyjnych. Nie może być ujemna.