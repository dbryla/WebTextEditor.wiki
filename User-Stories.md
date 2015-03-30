## I **Użytkownik może wyświetlić i modyfikować dokument z jego zawartością.**
Use case:<br/>
1. Użytkownik otwiera stronę z edytorem. <br/>
2. System wyświetla dokument.<br/>
3. Użytkownik dokonuje edycji dokumentu.<br/>

Przewidywany czas: 1 tydzień.

Zadania:<br/>
1. Stworzenie globalnego dokumentu w bazie.<br/>
2. Stworzenie warstwy 'persistence' na serwerze.  <br/>
3. Zintegrowanie serwera z klientem. <br/>
4. Stworzenie serwisu po stronie serwera nasłuchującego na zmiany w dokumencie.<br/>
5. Stworzenie połączenie do serwisu do rozprowadzania i przyjmowania zmian w dokumencie.<br/>
6. Stworzenie okienka do wyświetlania dokumentu.<br/>
7. Stworzenie testów do stworzonego kodu.<br/>

## II **Użytkownik może wyświetlić listę dokumentów.**
Use case:<br/>
1. Użytkownik otwiera stronę z edytorem. <br/>
2. Użytkownik naciska przycisk wyświetlenia listy jego dokumentów. <br/>
3. System wyświetla listę dokumentów użytkownika.<br/>

Przewidywany czas 2 dni.

Zadania:<br/>
1. Stworzenie opcji w GUI do wyświetlenia dokumentów.<br/>
2. Stworzenie elementu do wyświetlania listy dokumentów.<br/>
3. Stworzenie serwisu zwracającego listę dokumentów.<br/>
4. Stworzenie metody po stronie klienta wysyłającej żądanie o listę dokumentów.<br/>
5. Stworzenie testów do stworzonego kodu.<br/>

## III **Użytkownik może stworzyć nowy dokument definiując jego nazwę.**
Use case:<br/>
1. Użytkownik otwiera stronę z edytorem. <br/>
2. Użytkownik naciska przycisk dodania nowego dokumentu.<br/>
3. Użytkownik wpisuje nazwę nowego dokumentu.<br/>
4. System tworzy i wyświetla pusty dokument użytkownikowi.<br/>

Przewidywany czas: 2 dni.

Zadania:<br/>
1. Stworzenie opcji w GUI do tworzenia nowego dokumentu.<br/>
2. Stworzenie serwisu umożliwiającego tworzenie nowego dokumentu.<br/>
3. Stworzenie metody po stronie klienta wysyłającej żądanie o utworzenie nowego dokumentu.<br/>
4. Stworzenie akcji przełączającej widok na inny dokument.<br/>
5. Stworzenie testów do stworzonego kodu.<br/>

## IV **Użytkownik może zapisać dokument na serwerze pod inną nazwą.**
Use case:<br/>
1. Użytkownik otwiera dokument. <br/>
2. Użytkownik naciska przycisk zapisania kopii dokumentu.<br/>
3. Użytkownik wpisuje nową nazwę dla kopii swojego dokumentu.<br/>
4. System tworzy i wyświetla użytkownikowi kopię dokumentu z nową nazwą.<br/>

Przewidywany czas: 1 dzień.

Zadania:<br/>
1. Stworzenie opcji w GUI do zapisania dokumentu.<br/>
2. Stworzenie serwisu umożliwiającego zapisanie dokumentu.<br/>
3. Stworzenie metody po stronie klienta wysyłającej żądanie o zapisanie dokumentu.<br/>
4. Stworzenie testów do stworzonego kodu.<br/>

## V **Użytkownik może wczytać dokument z serwera.**
Use case:<br/>
1. Użytkownik wyświetla listę swoich dokumentów. <br/>
2. Użytkownik wybiera jeden dokument z listy do wczytania.<br/>
3. System wyświetla dokument wybrany przez użytkownika.<br/>

Przewidywany czas: 1 dzień.

Zadania:<br/>
1. Stworzenie opcji w GUI do wczytania dokumentu.<br/>
2. Stworzenie serwisu umożliwiającego wczytanie dokumentu.<br/>
3. Stworzenie metody po stronie klienta wysyłającej żądanie o wczytanie dokumentu.<br/>
4. Stworzenie testów do stworzonego kodu.<br/>

## VI **Użytkownik może formatować dokument za pomocą widocznego narzędnika.**
Use case:<br/>
1. Użytkownik otwiera dokument. <br/>
2. System wyświetla użytkownikowi narzędnik z przyciskami do formatowania.<br/>
3. Użytkownik zaznacza tekst, który ma być sformatowany.<br/>
4. Użytkownik naciska przycisk odpowiedzialny za formatowanie tekstu.<br/>
5. System wyświetla użytkownikowi dokument odpowiednio sformatowany.<br/>

Przewidywany czas: 2 tygodnie.

Zadania: <br/>
TODO: po zakończeniu issue: Supported tags from ODF #6 

## VII **Użytkownik może zsynchronizować zmiany w dokumencie dokonane w trybie offline z serwerem.**
Use case:<br/>
1. Użytkownik otwiera dokument.<br/>
2. Użytkownik dokonuje zmian w dokumencie bez podłączenia do Internetu.<br/>
3. Użytkownik zostaje podłączony do Internetu.<br/>
4. System wyświetla informację, że użytkownik pracował w trybie offline i daje możliwość użytkownikowi zapisania swoich zmian przed otwarciem dokumentu z servera.<br/>
5a. Użytkownik zatwierdza synchronizację.<br/>
6a. System zapisuje zmiany użytkownika, chyba, że w międzyczasie ktoś inny modyfikował ten sam dokument.<br/>
7a. System wyświetla użytkownikowi dokument z serwera.<br/>
5b. Użytkownik anuluje synchronizację.<br/>
6b. System wyświetla użytkownikowi dokument z serwera.<br/>

Przewidywany czas: 1 tydzień.

## VIII **Użytkownik może założyć konto.**
Use case:<br/>
1. Użytkownik otwiera stronę startową. <br/>
2. Użytkownik naciska przycisk rejestracji nowego konta. <br/>
3. System wyświetla użytkownikowi formularz z polami do rejestracji w tym login i hasło.<br/>
4. Użytkownik wypełnia wymagane pola i zatwierdza rejestrację przyciskiem.<br/>
5a. System tworzy nowe konto z podanymi przez użytkownika danymi.<br/>
5b. System wyświetla użytkownikowi informację że konto o podanym loginie już istnieje.<br/>

Przewidywany czas: 2 dni.

## IX **Użytkownik może logować się na swoje konto, tworzyć i oglądać dokumenty przypisane do konta.**
Use case:<br/>
1. Użytkownik otwiera stronę startową. <br/>
2. Użytkownik naciska przycisk logowania, wypełnia wymagane pola i zatwierdza logowanie przyciskiem. <br/>
3. System uwierzytelnia użytkownika.<br/>
3a. System wyświetla użytkownikowi informację o błędzie wynikającym z nieprawidłowych danych logowania.<br/>
4. System wyświetla użytkownikowi stronę z przyciskami do tworzenia nowych dokumentów i przeglądania listy istniejących.<br/>

Przewidywany czas: 1 tydzień.

## X **Użytkownik może wysyłać zaproszenie do edycji dokumentu.**
Use case:<br/>
1. Użytkownik otwiera dokument. <br/>
2. Użytkownik naciska przycisk udostępnienia dokumentu innemu użytkownikowi, wypełnia pole z loginem i zatwierdza udostępnianie przyciskiem. <br/>

Przewidywany czas: 2 dni.

## XI **Użytkownik może wstawiać obrazki do dokumentu.**

Przewidywany czas: 3 dni.

## XII **Użytkownik może zaimportować dokument popularnego rozszerzenia z dysku.**

Przewidywany czas: 3 dni.

## XIII **Użytkownik może wyeksportować dokument do popularnego rozszerzenia na dysk.**

Przewidywany czas: 3 dni.

## XIV **Użytkownik może przeglądać google drive w celu znalezienia dokumentów w chmurze.**

Przewidywany czas: 4 dni.

## XV **Użytkownik może otwierać dokumenty z dysku google.**

Przewidywany czas: 1 tydzień.

## XVI **Użytkownik może zapisywać dokumenty na dysk google.**

Przewidywany czas: 3 dni.