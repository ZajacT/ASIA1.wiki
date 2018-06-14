Witamy na wiki pakiety ASIA1. 

Pakiet ASIA1 ma wspomagać uczelnie w przygotowywaniu sprawozdań z przebiegu procesu rekrutacji. System został zaprojektowany z myślą o uczelniach korzystających z systemu Internetowej Rejestracji Kandydatów (IRK). 

Obecnie system zawiera funkcje służące kontroli poprawności danych wprowadzanych przez komisje rekrutacyjne działające w jednostkach dydaktycznych.

Lista zbiorów i zmiennych potrzebnych do uruchomienia pakietu (pojawienie się dodatkowych zmiennych nie ma wpływu na działanie pakietu):
Rejestracje - plik eksportowany z systemu IRK zawierający dane na temat rejestracji dokonanych przez kandydatów oraz charakterystyki kandydatów:
- pesel - numer pesel lub inny unikalny identyfikator kandydata.
- studia - kod kierunku studiów, na który kandydat się rekrutuje.
- czy_oplacony - informacja, czy kandydat wniósł opłatę. Watość 1 oznacza wniesienie opłaty.
- sciezka - rodzaj certyfikatu uprawniającego do podjęcia studiów (np. matura).
- obywatelstwo - obywatelstwo kandydata w formie kodu kraju, np. PL dla obywateli Polskich. 
- zakwalifikowany - informacja o zakwalifikowaniu na studia - po zakończonej rekrutacji powinny występować tylko kody 0 - niezakwalifikowany, 1 - zakwalifikowany. Pakiet sprawdza, czy w pliku znajdują się inne kody.
- przyjety - informacja o przyjęciu na studia - po zakończonej rekrutacji powinny występować tylko kody 0 - nieprzyjęty, 1 - zakwalifikowany. Pakiet sprawdza, czy w pliku znajdują się inne kody.

Punkty - plik eksportowany z systemu IRK zawierający dane na temat wyniku rekrutacji oraz liczby punktów rekrutacyjnych:
- pesel - numer pesel lub inny unikalny identyfikator kandydata
- studia - kod kierunku studiów, na który kandydat się rekrutuje
- wynik - informacja o liczbie uzyskanych punktów rekrutacyjnych

Egzaminy - plik eksportowany z systemu IRK zawierający dane na temat wyników egzaminów (w ASIA1 używany wyłącznie do identyfikacji stypendystów zagranicznych):
- pesel - numer pesel lub inny unikalny identyfikator kandydata
- egzamin - nazwa egzaminu. W przypadku stypendystów zagranicznych wyszukiwane są rekordy z pustą nazwą egzaminu)
- studia - kod studiów, w ramach rekrutacji na które kandydat uzyskał zwolnienie. W przypadku stypendystów zagranicznych wyszukiwane są rekordy kończące się "-C".
- wynik - wynik egzamin. W przypadku stypendystów zagranicznych wyszukiwane są rekordy z wynikiem równym 100.

Słownik kierunków - plik zawierający informację o tym jakie kody kierunków występują w danych, w jaki sposób kody mają być ewentualnie zbijane oraz jakie są limity miejsc na poszczególne kierunki studiów. Plik musi zostać przygotowany przez użytkownika:
- studia - kolumna zawierająca kody kierunków stosowane w systemie IRK
- kierunek, kierunek1, kierunek2 itd. - użytkownik może uznać, że nie chce raportów osobno dla każdego kodu występującego w IRK. Wedy możliwe jest stworzenie zmiennych kierunek (dowolnej liczby). W tej kolumnie użytkownik definiuje nowe kody, jakie mają być przypisane poszczególnym kodom z kolumny "studia". Jeśli określone kody z kolumny "studia" mają być traktowane jako jeden kierunek, to należy w kolumnie "kierunek" nadać im ten sam kod. Możliwe jest zdefiniowanie dowolnej liczby kolumn kierunek. Typowe zastosowania: kody kierunków bez rozróżniania na tury rekrutacji, kody kierunków bez rozróżniania na nabór dla obywateli polskich i obcokrajowców. 
- R - informuje czy w kolumnie "studia" znajduje się kod rekrutacji na studia równoległe (wartości: 0 - nie, 1 - tak).
- C - informuje czy w kolumnie "studia" znajduje się kod rekrutacji dla obcokrajowców (wartości: 0 - nie, 1 - tak).
- numer_tury - informacja o tym, której turze naboru odpowiada kod znajdujący się w kolumnie "studia" (wartości: 1 - pierwsza tura, 2 - druga tura itd.)
- limitOG - łączny limit przyjęć na dany kierunek. Limit przyjęć dla kierunku należy podać tylko raz - dla pierwszej tury rekrutacji.
- limitP - limit przyjęć w rekrutacji dla obywateli polskich. Limit przyjęć dla kierunku należy podać tylko raz - dla pierwszej tury rekrutacji.
- limitC - limit przyjęć w rekrutacji dla obcokrajowców. Limit przyjęć dla kierunku należy podać tylko raz - dla pierwszej tury rekrutacji.
-maxPKT - maksymalna liczba punktów jaką można uzyskać w rekrutacji na dany kierunek.