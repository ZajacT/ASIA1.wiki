**Witamy na wiki pakietu ASIA!**

Pakiet ASIA ma wspomagać uczelnie w przygotowywaniu sprawozdań z przebiegu procesu rekrutacji. System został zaprojektowany przede wszystkim z myślą o uczelniach korzystających z systemu Internetowej Rejestracji Kandydatów (IRK), ale część funkcji może być wykorzystana także przez uczelnie używające innych systemów do obsługi procesu naboru na studia.

# Obecnie system zawiera funkcje służące do:
## Kontroli poprawności danych wprowadzanych przez komisje rekrutacyjne działające w jednostkach dydaktycznych:

* [check_data()](https://github.com/ZajacT/ASIA1/wiki/check_data()) - Funkcja pozwalająca na bieżącą kontrolę danych wyeksportowanych z IRK 

* [foreginers()](https://github.com/ZajacT/ASIA1/wiki/foreginers()) - Funkcja generująca listę rejestracji dokonanych przez obcokrajowców wraz z informacją o przebiegu rekrutacji# 

## Przygotowania danych na stronę asia.edu.pl (i ewentualnych pogłębionych analiz procesu rekrutacji)

* [prepare_regsitrations()](https://github.com/ZajacT/ASIA1/wiki/prepare_regsitrations()) - Funkcja pozwalająca na wstępną obróbkę danych wyeksportowanych z systemów IRK oraz USOS. Funkcja sprawdza spójność danych. Pozwala na wprowadzenie pewnych korekt lub zapisanie zbiorów ze wskazanymi błędami. W przypadku braku błędów w danych przygotowany zostanie zbiór danych indywidualnych dotyczących rejestracji i wyników rekrutacyjnych, które mogą zostać wykorzystane do przygotowania zestawień statystycznych.

* [admission_statistics()](https://github.com/ZajacT/ASIA1/wiki/admission_statistics()) – Funkcja, która na podstawie danych indywidualnych generuje statystyki podsumowujące przebieg rekrutacji na poszczególne kierunki w formacie odpowiednim do publikacji na stronie asia.edu.pl. 