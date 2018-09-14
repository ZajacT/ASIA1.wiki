Funkcja wczytuje kolejne pliki z danymi. Następnie sprawdzana jest poprawność danych. W razie wykrycia błędów użytkownik może zdecydować czy wprowadzić automatyczne poprawki, czy zapisać pliki ze wskazaniem wierszy wymagających poprawy. Funkcja daje możliwość zmiany kodów studiów, np. w celu analizowania kilku tur rekrutacji (oryginalnie o osobnych kodach) łącznie. Istnieje także możliwość zastąpienia informacji o przyjęciach w pliku pochodzącym z IRK informacjami pochodzącymi z USOS. Wykorzystanie danych USOS jest zalecane w przypadku podejrzeń, że komisje rekrutacyjne nie aktualizowały danych o przyjęciach w tym osobach rezygnujących z podjęcia studiów w systemie IRK. Dodatkowe opcje wymagają przygotowania odpowiednich plików wsadowych.

[Parametry funkcji](https://github.com/ZajacT/ASIA1/wiki/prepare_regsitrations()#parametry-funkcji)

[Pliki wsadowe - wymagane zmienne](https://github.com/ZajacT/ASIA1/wiki/prepare_regsitrations()#Pliki-wsadowe---wymagane-zmienne)

[Opis działania funkcji](https://github.com/ZajacT/ASIA1/wiki/prepare_regsitrations()#Opis-działania-funkcji)

[Plik wynikowy](https://github.com/ZajacT/ASIA1/wiki/prepare_regsitrations()#Plik_wynikowy)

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

### registrations - plik z danymi o rejestracjach
- pesel - numer pesel lub inny unikalny identyfikator kandydata
- studia - kod kierunku studiów, na który kandydat się rekrutuje
- czy_oplacony - informacja, czy kandydat wniósł opłatę. Watość 1 oznacza wniesienie opłaty. Najlepiej jeśli w pliku pozostaną tylko osoby z opłaconą rekrutacją. 
- zakwalifikowany - informacja o zakwalifikowaniu na studia - po zakończonej rekrutacji powinny występować tylko kody 0 - niezakwalifikowany, 1 - zakwalifikowany. W wypadku niepodjęcia studiów przez zakwalifikowanego kandydata wartość zmiennej powinna pozostać 1.  
- przyjety - informacja o przyjęciu na studia - po zakończonej rekrutacji powinny występować tylko kody 0 - nieprzyjęty, 1 - zakwalifikowany.

Plik z zestawem zmiennych można pobrać z systemu IRK.

### scores - plik z danymi o wynikach (punktach) rekrutacyjnych
- pesel - numer pesel lub inny unikalny identyfikator kandydata
- studia - kod kierunku studiów, na który kandydat się rekrutuje (ten sam co w pliku registrations)
- wynik - liczba uzyskanych punktów rekrutacyjnych. Nie powinny występować wartości ujemne. 
Nie powinna zdarzać się sytuacja, że istnieje niezakwalifikowany kandydat o liczbie punktów wyższej niż ostatni z zakwalifikowanych kandydatów. 

Plik z zestawem zmiennych można pobrać z systemu IRK.

### recRegistrations - plik ze słownikiem kierunków w danych IRK potrzebnym do zmiany kodów studiów w pliku IRK
- studia - oryginalny kod kierunku studiów
- studia_rec - stworzony przez użytkownika kod kierunku studiów, który ma być używany w analizach
W słowniku w kolumnie studia powinny występować wszystkie kody, jakie występują w pliku z rejestracjami i punktami rekrutacyjnymi. 
Jeśli użytkownik chce analizować łącznie kilka kodów z kolumny studia, to musi im nadać jeden kod w kolumnie studia_rec. Przykładowo, jeśli każda tura rekrutacji na studia ma osobny kod (1 tura - S1-KTS, 2 tura - S1-KTS-II), to obu należy nadać taki sam kod w kolumnie studia_rec, np. S1-KTS.

**studia**|**studia_rec**
:-----:|:-----:
S1-STA|S1-STA
S1-KTS|S1-KTS
S1-KTS-II|S1-KTS
S1-KTS-III|S1-KTS
S1-KTS-C|S1-KTS

Plik musi zostać stworzony przez użytkownika.

### usosAdmission - plik z danymi z USOS o przyjęciach
- pesel - numer pesel lub inny unikalny identyfikator kandydata
- program - kod USOS programu studiów, na który student został przyjęty
- etap - kod USOS etapu studiów, na który student został przyjęty (etap służy do identyfikacji specjalizacji w ramach programów studiów). 

Plik z zestawem zmiennych można pobrać z systemu USOS.

### recUsos - plik ze słownikiem kierunków w danych USOS
- program - oryginalny kod USOS programu studiów
- etap - oryginalny kod USOS etapu studiów
- studia_rec - stworzony przez użytkownika kod programu, który ma być używany w analizach

Wszystkie kombinacje kodów programów i etapów występujące w pliku usosAdmission powinny znaleźć się także w pliku recUsos. Kombinacje, dla których nie został stworzony nowy kod, nie zostaną uwzględnione przy łączeniu danych IRK i USOS. 
Nowe kody zapisane w kolumnie studia_rec muszą odpowiadać kodom nadanym kierunkom w danych IRK. 

**program**|**etap**|**studia_rec**
:-----:|:-----:|:-----:
S1-STA|STA|S1-STA
S1-WDS|WDS|S1-WDS
SJ-TRW|TRW|SJ-TRW
S1-EPC|EPC|S1-EPC
S1-KTS|KTS|S1-KTS
S1-KTS|KTS1|S1-KTS
S2-MET|MBI|S2-MBI
S2-MET|MBJ|S2-MBJ
NW2-FIL|FIL|NW2-FIL
S2-EKO1|EKO1|S2-EKO
S2-EKO2|EKO2|S2-EKO

Plik musi zostać stworzony przez użytkownika.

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

# Plik wynikowy
Wiersze odpowiadają kandydatowi ubiegającemu się o przyjęcie na program studiów. Liczba wierszy, w których występuje kandydat, odpowiada liczbie kierunków, na które próbował się dostać. 
Plik zawiera następujące kolumny:
* pesel
* studia – kod studiów z uwzględnieniem ewentualnych przekodowań
* rej – liczba rejestracji – ile razy została dokonana opłata. Dla pojedynczego pierwotnego kodu IRK nie może być większa niż 1. Jeśli kody zostały zmienione, np. kody odpowiadające różnym turom rekrutacji zostały połączone w jeden kod lub kilka kierunków traktowanych ma być jako jeden, możliwe staje się dokonanie więcej niż jednej rejestracji.
* zak – liczba zakwalifikowań – ile razy kandydat został zakwalifikowany
* prz – liczba przyjęć – ile razy kandydat został przyjęty
* pkt - wynik rekrutacyjny (punkty rekrutacyjne). Jeśli kandydat ma kilka wyników, np. z powodu udziału w kilku turach rekrutacji, które zostały połączone w jeden program na potrzeby analiz, to zapisywany jest najwyższy uzyskany wynik. 