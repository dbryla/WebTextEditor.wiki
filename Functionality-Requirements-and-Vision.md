Zakres funkcjonalności:
- wyswietlanie dokumentów
- tworzenie nowych dokumentów
- import/export z znanych rozszerzeń
- zapisywanie/wczytywanie dokumentów z bazy
- obsługa kont
- prosty toolkit 
- zaproszenia do edycji
- wyszukiwanie tekstu
- formatowanie tekstu 
- wstawianie obrazków
- tryb offline
- integracja z googledocs

Model przesyłanych danych(pseudo-json):

Zmiana w dokumencie:

`{`

    `id: 204 // id dokumentu`

    `action: "msg"`

    `op: { // struktura określająca operacje`

        `type: ‘i’ // insert (i), remove (r) `

        `pos: 42 // pozycja w pliku`

        `text: ‘f’ // tekst do w wstawienia`

    `}`

`}`

W przypadku wstawienia/usunięcia większej ilości tekstu za pomoca jednej operacji (wklejenie tekstu, obrazka, usunięcie zaznaczonego tekstu) w polu text zostanie wstawione wiecej danych.

Pobranie dokumentu:

`{`

    `id: 204 // id dokumentu`

    `action: "doc"` // oznacza pobranie calego dokumentu

    `text: "Ala ma kota..."`

`}`

Dane będą trzymane w bazie MongoDB, gdyż jest do niej dużo wsparcia.

Każdy dokument będzie zawierał następujące atrybuty(pseudo-json):

{

    doc_id: 32 // identyfikator dokumentu

    author_id: -1 // identyfikator autora, -1 w razie publicznego dokumentu

    last_change: YYYY-MM-DDThh:mm:ss

    text: “Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras non justo tellus.”

    (dodatkowe pola w ramach rozwoju funkcjonalności)

}

Dodatkowo będzie odpowiednio struktura w bazie definiująca użytkownika.

Wykorzystanie biblioteki socket.io (po stronie serwera django-socketio) do komunikacji poprzez WebSocket.

Diagram architektury systemu:
![](http://student.agh.edu.pl/~jlasisz/arch_diag_cloud.jpg)
Opis:
Klient (javascript, po stronie przeglądarki z użyciem AngularJS, JQuery) oraz serwer (django) komunikują się przy pomocy WebSocketów (biblioteka socket.io po stronie klienckiej, django_socketio po stronie serwera). Dla każdego nowego klienta, który uruchomi aplikację jest tworzony socket przez który komunikuje się z serwerem. Serwer przechowuje dane w bazie dokumentowej (mongoDB) z użyciem biblioteki mongoengine.django.
W ramach pracy w trybie offline zmiany użytkownika na dokumentach będą zapisywane lokalnie i synchronizowane z serwerem w momencie uzyskania połączenia.
Dodatkowo serwer komunikuje się z chmurą Google Drive poprzez API, dzięki czemu klient może korzystać z możliwości pracy z chmurą (wszystkie żądania od klienta do chmury przechodzą przez serwer)