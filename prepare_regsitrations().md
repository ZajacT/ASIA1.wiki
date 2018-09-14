Funkcja wczytuje kolejne pliki z danymi. Następnie sprawdzana jest poprawność danych. W razie wykrycia błędów użytkownik może zdecydować czy wprowadzić automatyczne poprawki, czy zapisać pliki ze wskazaniem wierszy wymagających poprawy. Funkcja daje możliwość zmiany kodów studiów, np. w celu analizowania kilku tur rekrutacji (oryginalnie o osobnych kodach) łącznie. Istnieje także możliwość zastąpienia informacji o przyjęciach w pliku pochodzącym z IRK informacjami pochodzącymi z USOS. Wykorzystanie danych USOS jest zalecane w przypadku podejrzeń, że komisje rekrutacyjne nie aktualizowały danych o przyjęciach w tym osobach rezygnujących z podjęcia studiów w systemie IRK. Dodatkowe opcje wymagają przygotowania odpowiednich plików wsadowych.

# Parametry funkcji

Parametry funkcji to:
* registrations - ścieżka do pliku csv lub xlsx z danymi o rejestracjach
* scores - ścieżka do pliku csv lub xlsx z danymi o wynikach (punktach) rekrutacyjnych
* output - ścieżka do pliku w którym mają być zapisane wyniki (plik musi istnieć, zostanie nadpisany)
* (opcjonalnie) recRegistrations - ścieżka do pliku csv lub xlsx ze słownikiem kierunków w danych IRK potrzebnym do zmiany kodów studiów w pliku IRK
* (opcjonalnie) usosAdmission - ścieżka do pliku csv lub xlsx z danymi z USOS o przyjęciach
* (opcjonalnie) recUsos - ścieżka do pliku csv lub xlsx ze słownikiem kierunków w danych USOS

Przykładowe wywołanie funkcji z podaniem wszystkich parametrów (wszystkie pliki znajdują się katalogu roboczym):

`prepare_registrations(registrations = "pr_zapisy.xlsx",
                      scores = "pr_wyniki.xlsx",
                      usosAdmission = "pr_usos.xlsx",
                      recRegistrations = "pr_rek_irk.xlsx",
                      recUsos = "pr_rek_usos.xlsx",
                      output = "pr_test14.csv")`

Możliwe jest wywołanie funkcji bez wskazywania plików 

`prepare_registrations()`

lub wskazanie tylko części plików

`prepare_registrations(registrations = "pr_zapisy.xlsx",
                      scores = "pr_wyniki.xlsx")`

Jeśli ścieżki do plików nie zostaną zadeklarowane od razu, program poprosi użytkownika o wskazanie lokalizacji niezbędnych plików. Niewskazanie plików prowadzi do przerwania działania funkcji.

Podanie ścieżki do niektórych plików oznacza wybór trybu działania funkcji. Podanie ścieżki do pliku ze słownikiem kierunków w danych IRK (recRegistrations) powoduje, że funkcja zmieni kody kierunków studiów. Podanie słownika kierunków w danych USOS (recUsos) powoduje, że funkcja wykorzysta dane o przyjęciach wyeksportowane z USOS zamiast danych z IRK (konieczne będzie też wskazanie słownika do zmiany kodów kierunków w IRK). 

# Pliki wsadowe - wymagane zmienne

* registrations - ścieżka do pliku csv lub xlsx z danymi o rejestracjach
* scores - ścieżka do pliku csv lub xlsx z danymi o wynikach (punktach) rekrutacyjnych
* recRegistrations - ścieżka do pliku csv lub xlsx ze słownikiem kierunków w danych IRK potrzebnym do zmiany kodów studiów w pliku IRK
* usosAdmission - ścieżka do pliku csv lub xlsx z danymi z USOS o przyjęciach
* recUsos - ścieżka do pliku csv lub xlsx ze słownikiem kierunków w danych USOS

# Opis działania funkcji
## Wczytywanie i sprawdzanie danych o rejestracjach:
### Wczytywanie danych z rejestracjami
Sprawdzenie, czy została podana ścieżka do pliku. Jeśli nie została zadeklarowana ścieżka do pliku, to funkcja poprosi o wskazanie pliku z rejestracjami. Niepodanie ścieżki do pliku lub podanie jej w nieprawidłowy sposób spowoduje przerwanie działania funkcji. Wczytywany jest plik z rejestracjami
### Sprawdzenie listy zmiennych. 
Wymagane zmienne to: "pesel", "studia", "czy_oplacony", "zakwalifikowany", "przyjety".
### Sprawdzanie poprawności wprowadzonych danych
* Sprawdzenie, czy w kolumnie „czy_oplacony” występują wartości inne niż 0 i 1. W wypadku wystąpienia innych wartości funkcja daje 3 możliwości:
1. Dodanie do pliku kolumny „blad_oplac” wskazującej obserwacje wymagające uwagi. Koniecznie będzie wskazanie pliku, w którym mają zostać zapisane dane wraz z dodatkową kolumną.
2. Zamienić wszystkie wartości inne niż 0 i 1 na 0.
3. Usunąć ze zbioru wszystkie obserwacje, które nie mają wartości 1.
* Sprawdzenie, czy w kolumnie „przyjety” występują wartości inne niż 0 i 1. W wypadku wystąpienia innych wartości funkcja daje 2 możliwości:
1. Dodaj do zbioru kolumnę 'blad_przyj', wskazującą obserwacje wymagające poprawy. Koniecznie będzie wskazanie pliku, w którym mają zostać zapisane dane wraz z dodatkową kolumną.
2. Zamień wszystkie wartości inne niż '1' na '0'.
* Sprawdzenie, czy w kolumnie „zakwalifikowany” występują wartości inne niż 0 i 1. W wypadku wystąpienia innych wartości funkcja daje 2 możliwości:
1. Dodaj do zbioru kolumnę 'blad_zakw, wskazującą obserwacje wymagające poprawy. Koniecznie będzie wskazanie pliku, w którym mają zostać zapisane dane wraz z dodatkową kolumną.
2. Zamień wszystkie wartości inne niż '1' na '0'.
* Sprawdzenie spójności danych w kolumnach „zakwalifikowany” i „przyjety”, czy w zbiorze występują osoby przyjęte, ale nie zakwalifikowane na studia. W razie niespójności funkcja daje 2 możliwości:
1. Dodaj do zbioru kolumnę 'blad_prz_zak', wskazującą obserwacje wymagające poprawy.
2.Skoryguj wartości zmiennej 'zakwalifikowany' - wstaw '1', jeśli 'przyjety' jest równa '1'.
* Sprawdzenie spójności danych w kolumnach „czy_oplacony” i „zakwalifikowany”, czy w zbiorze występują osoby przyjęte, ale nie zakwalifikowane na studia. W razie niespójności funkcja daje 2 możliwości:
1. Dodaj do zbioru kolumnę 'blad_zak_opl', wskazującą obserwacje wymagające poprawy.
2. Skoryguj wartości zmiennej 'czy_oplacony' - wstaw '1', jeśli 'zakwalifikowany' jest równa '1'.
Jeśli, użytkownik zdecyduje się na dodanie kolumn z błędami, to program poprosi o wskazanie pliku, w którym dana mają zostać zapisane, zapisze dane i przerwie działanie.
## Wczytywanie i sprawdzanie danych z wynikami:
### Wczytywanie danych z wynikami
Jeśli nie została zadeklarowana ścieżka do pliku, to funkcja poprosi o wskazanie pliku z wynikami. Niepodanie ścieżki do pliku lub podanie jej w nieprawidłowy sposób spowoduje przerwanie działania funkcji.
Wczytywany jest plik z wynikami.
### Sprawdzana jest lista zmiennych.
Wymagane zmienne to: "pesel", "studia", "wynik"), "danych o punktach rekrutacyjnych".
### Sprawdzanie poprawności wprowadzonych danych:
* Sprawdzenie czy wyniki rekrutacyjne (punkty) to liczby większe lub równe 0. W razie wykrycia innych wartości funkcja daje 2 możliwości:
1. Dodaj do zbioru kolumnę 'blad_wynik', wskazującą obserwacje wymagające poprawy. Koniecznie będzie wskazanie pliku, w którym mają zostać zapisane dane z nową kolumną.
2. Zamień wszystkie wartości inne niż liczby równe lub większe od 0 na braki danych.
## Łączenie danych o rejestracjach z danymi o punktach rekrutacyjnych. 
Program wyświetli komunikat podsumowujący łączenie danych. Należy zwrócić uwagę, czy nie występuje nadspodziewanie duża liczba obserwacji nie mających odpowiedników w drugim zbiorze.
## Sprawdzenie, spójności dacnych
Program sprawdzi, czy w zbiorze występują osoby, które nie zostały zakwalifikowane mimo uzyskania wyższej liczby punktów niż najgorszy z zakwalifikowanych. W przypadku wykrycia niespójności funkcja daje 2 możliwości:
1. Zignorowania problemu
2. Przypisania wszystkim osobom o wyniku wyższym niż ostatni zakwalifikowany zakwalifikowania, o ile rejestracja została opłacona
## Wybór zakresu wykorzystywanych danych i sposobu agregacji kodów programów studiów
* Wybór czy mają być wykorzystywane dane USOS o przyjęciach
Wskazanie ścieżki do pliku ze słownikiem kierunków w danych USOS (recUsos) przy wywołaniu funkcji oznacza, że użytkownik chce wykorzystać dane USOS. Jeśli użytkownik nie wskazał ścieżki do pliku ze słownikiem kierunków w danych USOS (recUsos), to program daje użytkownikowi dwie możliwości:
1. "Wykorzystywane mają być tylko dane z IRK." – oznaczające, że nie będą wykorzystywane dane USOS
2. "Wykorzystywane mają być dane o przyjęciach pochodzące z USOS." – oznaczające, że informacje o przyjęciach będą pochodzić z pliku wyeksportowanego z USOS. 
Wykorzystanie danych USOS oznacza, że konieczne będzie także przekodowanie programów studiów w IRK i wskazanie pliku z odpowiednim słownikiem.
* Wybór czy kody IRK mają być zmienione
Jeśli użytkownik nie zdecydował się na korzystanie z danych USOS (patrz poprzedni punkt) i nie wskazał wywołując funkcję słownika potrzebnego do zmiany kodów IRK (recRegistrations), to program spyta czy mają być zmienione kody programów studiów. Użytkownik może wybrać:
1. „Nie” - zostaną użyte oryginalne kody występujące w zbiorze
2. „Tak (konieczne będzie wczytanie pliku ze słownikiem" – wtedy program poprosi o wskazanie pliku ze słownikiem.
## Zmiana kodów IRK
Jeśli użytkownik zdecydował się na zmianę kodów IRK lub chce użyć danych z USOS, to program wykorzysta plik ze słownikiem kodów IRK (recRegistrations) do zmiany kodów programów studiów. Pojawi się przy tym komunikat o liczbie wierszy nieposiadających odpowiednika w słowniku. Duża liczba wierszy bez odpowiednika w słowniku powinna być sygnałem, że warto sprawdzić kompletność słownika.
## Wyliczanie wartości zmiennych na podstawie danych IRK
Program przygotowuje przetworzone dane indywidualne. Wiersz odpowiada osobie ubiegającej się o przyjęcie na kierunek/program studiów. Wygenerowane zostaną następujące kolumny:
* pesel
* studia – kod studiów z uwzględnieniem ewentualnych przekodowań
* rej – liczba rejestracji – ile razy została dokonana opłata. Dla pojedynczego pierwotnego kodu IRK nie może być większa niż 1. Jeśli kody zostały zmienione, np. kody odpowiadające różnym turom rekrutacji zostały połączone w jeden kod lub kilka kierunków traktowanych ma być jako jeden, możliwe staje się dokonanie więcej niż jednej rejestracji.
* zak – liczba zakwalifikowań – ile razy kandydat został zakwalifikowany
* prz – liczba przyjęć – ile razy kandydat został przyjęty
* pkt - wynik rekrutacyjny (punkty rekrutacyjne). Jeśli kandydat ma kilka wyników, np. z powodu udziału w kilku turach rekrutacji, które zostały połączone w jeden program na potrzeby analiz, to zapisywany jest najwyższy uzyskany wynik. 

Przyjęte rozwiązania pozwala zatem prowadzić zarówno analizy dotyczące liczby kandydatów jak i liczby procesów administracyjnych. 

## Wyliczanie wartości na podstawie danych USOS
* Jeśli mają być wykorzystane dane z USOS, to program zamieni kody programów w pliku z danymi USOS. Pojawi się przy tym komunikat o liczbie wierszy nieposiadających odpowiednika w słowniku. Duża liczba wierszy bez odpowiednika w słowniku powinna być sygnałem do skontrolowania słownika.
* Następnie program zlicza dla każdej kombinacji pesela i kodu programu studiów w danych USOS liczbę przyjęć. Możliwe jest bowiem, że kandydat został przyjęty na dwa różne programy studiów, które z różnych względów użytkownik chce traktować jako jeden program.
* Informacje o przyjęciu pochodzące z USOS zastąpią informacje o przyjęciu pochodzące z IRK (zmienna 'prz'), przy czym informacja o przyjęciu z USOS zostanie zastąpiona wartością 0, jeśli na danym kierunku kandydat nie został zakwalifikowany ani razu (zak = 0).  

## Zapisanie zbioru
Zbiór zostanie zapisany we wskazanym pliku.