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

