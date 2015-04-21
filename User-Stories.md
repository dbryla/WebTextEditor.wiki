### Historyjki użytkownika
1. Jako użytkownik chcę wyświetlić dokument w celu jego modyfikacji.
2. Jako użytkownik chcę wyświetlić listę swoich dokumentów naciskając przycisk w celu wybrania jednego do edytowania/usunięcia.
3. Jako użytkownik chcę utworzyć nowy dokument naciskając przycisk w celu zapisania go i możliwości późniejszego edytowania.
4. Jako użytkownik chcę zapisać dokument pod inną nazwą w celu utworzenia jego kopii.
5. Jako użytkownik chcę wczytać wybrany dokument z listy(2.) aby go edytować.
6. Jako użytkownik chcę formatować zaznaczony tekst aby sformatować dokument.
7. Jako użytkownik chcę pracować w trybie offline aby móc edytować dokument bez dostępu do Internetu i móc zapisać zmiany w systemie po przejściu w tryb online.
8. Jako użytkownik chcę założyć konto aby tworzyć własne dokumenty.
9. Jako użytkownik chcę się zalogować aby mieć dostęp do własnych dokumentów.
10. Jako użytkownik chcę wyświetlić link do formularza aby móc zaprosić innych użytkowników do jego edycji.
11. Jako użytkownik chcę wybrać miejsce w dokumencie i przejrzeć w osobnym okienku dysk aby dodać obrazek.
12. Jako użytkownik chcę wybrać miejsce na dysku aby zapisać dokument na dysku.
13. Jako użytkownik chcę wybrać dokument znajdujący się na dysku aby otworzyć go w systemie.
14. Jako użytkownik chcę wybrać dokument znajdujący się w chmurze google aby zaimportować go do systemu.
15. Jako użytkownik chcę wybrać miejsce w chmurze google aby zapisać mój dokument w chmurze.

### Przypadki użycia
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
4. Stworzenie akcji przełączającej widok na inny dokument oraz subskrybującej na nowym kanale.<br/>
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
3. Stworzenie metody po stronie klienta wysyłającej żądanie o zapisanie dokumentu i zmieniającej wartość elementu z tytułem dokumentu.<br/>
4. Stworzenie testów do stworzonego kodu.<br/>

## V **Użytkownik może wczytać dokument z serwera.**
Use case:<br/>
1. Użytkownik wyświetla listę swoich dokumentów. <br/>
2. Użytkownik wybiera jeden dokument z listy do wczytania.<br/>
3. System wyświetla dokument wybrany przez użytkownika.<br/>

Przewidywany czas: 1 dzień.

Zadania:<br/>
1. Podpięcie akcji pod listę do wczytania dokumentu.<br/>
2. Stworzenie testów do stworzonego kodu.<br/>

## VI **Użytkownik może formatować dokument za pomocą widocznego narzędnika.**
Use case:<br/>
1. Użytkownik otwiera dokument. <br/>
2. System wyświetla użytkownikowi narzędnik z przyciskami do formatowania.<br/>
3. Użytkownik zaznacza tekst, który ma być sformatowany.<br/>
4. Użytkownik naciska przycisk odpowiedzialny za formatowanie tekstu.<br/>
5. System wyświetla użytkownikowi dokument odpowiednio sformatowany.<br/>

Przewidywany czas: 1 tydzień.

Zadania: <br/>
1. Dodanie opcji do GUI z możliwością formatowania tekstu. <br/>
2. Dodanie akcji odpowiednio pod każdy przycisk. <br/>
3. Stworzenie testów do stworzonego kodu.<br/>

## VII **Użytkownik może zsynchronizować zmiany w dokumencie dokonane w trybie offline z serwerem.**
Use case:<br/>
1. Użytkownik otwiera dokument.<br/>
2. Użytkownik dokonuje zmian w dokumencie bez podłączenia do Internetu.<br/>
3. Użytkownik zostaje podłączony do Internetu.<br/>
4. System wyświetla informację, że użytkownik pracował w trybie offline i daje możliwość użytkownikowi zapisania swoich zmian przed otwarciem dokumentu z serwera.<br/>
5a. Użytkownik nadaje dokumentowi nazwę i zatwierdza synchronizację.<br/>
6a. System zapisuje zmiany użytkownika pod zadaną nazwą.<br/>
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

Przewidywany czas: 1 tydzień.

Zadania: <br/>
1. Stworzenie opcji w GUI do tworzenia konta. <br/>
2. Stworzenie serwisu do tworzenia kontu. <br/>
3. Stworzenie systemu autentykacji.  <br/>
4. Stworzenie metody po stronie klienta wysyłającej żądania do tworzenia klienta. <br/>
5. Przetestowanie stworzonego kodu. <br/>

## IX **Użytkownik może logować się na swoje konto, tworzyć i oglądać dokumenty przypisane do konta.**
Use case:<br/>
1. Użytkownik otwiera stronę startową. <br/>
2. Użytkownik naciska przycisk logowania, wypełnia wymagane pola i zatwierdza logowanie przyciskiem. <br/>
3. System uwierzytelnia użytkownika.<br/>
3a. System wyświetla użytkownikowi informację o błędzie wynikającym z nieprawidłowych danych logowania.<br/>
4. System wyświetla użytkownikowi stronę z przyciskami do tworzenia nowych dokumentów i przeglądania listy istniejących.<br/>

Przewidywany czas: 1 tydzień.

Zadania: <br/>
1. Stworzenie panelu do logowania zapewniającego autentykacje z systemem. <br/>
2. Zedytowanie model dokumentu i akcji dla listy dla prywatnych dokumentów. <br/>
3. Przetestowanie stworzonego kodu. <br/>

## X **Użytkownik może wysyłać zaproszenie do edycji dokumentu.**
Use case:<br/>
1. Użytkownik otwiera dokument. <br/>
2. Użytkownik naciska przycisk udostępnienia dokumentu innemu użytkownikowi. <br/>
3. System wyświetla użytkownikowi okienko z linkiem do dokumentu, dzięki któremu inni użytkownicy mogą otworzyć ten dokument.<br/>

Przewidywany czas: 2 dni.

## XI **Użytkownik może wstawiać obrazki do dokumentu.**
Use case:<br/>
1. Użytkownik otwiera dokument. <br/>
2. Użytkownik wybiera myszką miejsce w którym chce wstawić obrazek.<br/>
3. Użytkownik naciska przycisk dodania obrazka do dokumentu.<br/>
4. System wyświetla użytkownikowi okienko z wyborem obrazka z dysku.<br/>
5. Użytkownik przechodzi do katalogu w którym znajduje się obrazek, wybiera obrazek i zatwierdza jego wstawienie.<br/>
6a. System wstawia wybrany obrazek w wybrane miejsce dokumentu.<br/>
6b. System wyświetla informację, że wybrany plik ma zły format.<br/>

Przewidywany czas: 3 dni.

Zadania: <br>
1. Stworzenie panelu do wybrania obrazka. <br>
2. Stworzenie metody wstawiającej obrazek do edytora. <br>
3. Stworzenie serwisu przechowywującego obrazek w aplikacji. <br>
4. Przetestowanie stworzonego kodu. <br>

## XII **Użytkownik może zaimportować dokument popularnego rozszerzenia z dysku.**
Use case:<br/>
1. Użytkownik otwiera stronę startową. <br/>
2. Użytkownik naciska przycisk importu dokumentu z dysku.<br/>
3. System wyświetla użytkownikowi okienko z wyborem dokumentu z dysku.<br/>
4. Użytkownik przechodzi do katalogu w którym znajduje się dokument, wybiera dokument i zatwierdza jego import.<br/>
5a. System wyświetla użytkownikowi wybrany dokument i zapisuje go.<br/>
5b. System wyświetla informację, że wybrany plik ma zły format lub informację, że nie udało się zaimportować pliku.<br/>

Przewidywany czas: 3 dni.

## XIII **Użytkownik może wyeksportować dokument do popularnego rozszerzenia na dysk.**
Use case:<br/>
1. Użytkownik otwiera dokument. <br/>
2. Użytkownik naciska przycisk exportu dokumentu na dysk.<br/>
3. System wyświetla użytkownikowi okienko z wyborem miejsca na dysku do zapisu dokumentu.<br/>
4. Użytkownik przechodzi do katalogu w którym chce zapisać dokument, nazywa go, wybiera rozszerzenie i zatwierdza jego export.<br/>
5a. System zapisuje dokument na dysku i wyświetla informację o powodzeniu akcji.<br/>
5b. System wyświetla informację, że nie udało się wyeksportować pliku.<br/>

Przewidywany czas: 3 dni.

## XIV **Użytkownik może przeglądać google drive w celu znalezienia dokumentów w chmurze.**
Use case:<br/>
1. Użytkownik otwiera stronę startową. <br/>
2. Użytkownik naciska przycisk przeszukiwania chmury.<br/>
3. System wyświetla użytkownikowi formularz logowania do chmury.<br/>
4. Użytkownik wypełnia dane logowania i zatwierdza przyciskiem.<br/>
5. System dokonuje autentykacji użytkownika w chmurze.<br/>
6a. System wyświetla użytkownikowi informację, że podano nieprawidłowe dane logowania.<br/>
6b. System wyświetla użytkownikowi okienko z listą plików i katalogów w chmurze z możliwością przechodzenia po drzewie katalogów.<br/>

Przewidywany czas: 4 dni.

Zadania:<br>
1. Stworzenie opcji w GUI do wyświetlenia dokumentu.<br>
2. Stworzenie systemu odpowiedzialnego za autentykację z GoogleAPI i pobranie potrzebnych danych.<br>
3. Przetestowanie stworzonego kodu.<br>

## XV **Użytkownik może otwierać dokumenty z dysku google.**
Use case:<br/>
1. Użytkownik loguje się do swojej chmury.<br/>
2. Użytkownik wybiera dokument który ma być wczytany z chmury i zatwierdza przyciskiem.<br/>
3a. System wyświetla informację, że nie udało się zaimportować pliku z chmury.<br/>
3b. System wczytuje plik z chmury, wyświetla go użytkownikowi i zapisuje.<br/>

Przewidywany czas: 1 tydzień.

Zadania:<br>
1. Stworzenie metody podmieniającej zawartość dokumentu na dokument chmury.<br>
2. Przetestowanie stworzonego kodu.<br>

## XVI **Użytkownik może zapisywać dokumenty na dysk google.**
Use case:<br/>
1. Użytkownik otwiera dokument.<br/>
2. Użytkownik dokonuje zmian w dokumencie.<br/>
3. Użytkownik naciska przycisk zapisania dokumentu w chmurze.<br/>
4. System wyświetla użytkownikowi okienko z wyborem katalogu w chmurze i polem na nazwę dokumentu.<br/>
5. Użytkownik wybiera katalog, nazywa dokument i zatwierdza zapis przyciskiem.<br/>
6a. System zapisuje plik w chmurze i wyświetla komunikat o powodzeniu akcji.<br/>
6b. System wyświetla komunikat, że zapis dokumentu w chmurze nie powiódł się.<br/>

Przewidywany czas: 3 dni.

Zadania:<br>
1. Stworzenie opcji w GUI do zapisania dokumentu.<br>
2. Stworzenie metody wysyłającej zawartość dokumentu do chmury.<br>
3. Przetestowanie stworzonego kodu.<br>
