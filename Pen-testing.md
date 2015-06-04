Scenariusz będzie zakładał przeprowadzanie pięć grup ataków:
* Broken Authentication and Session Management - przy użyciu wiresharka zostanie podejrzany link do eksportu prywatnego dokumentu przy pomocy którego będzie można go pozyskać bez logowania się.
* Sensitive Data Exposure - przy pomocy wiresharka przesyłane dane zostaną zapisane, w szczególności przy próbach logowania do aplikacji, ponieważ aplikacja przesyła dane przez protokół HTTP - to jest szansa odczytać hasła, jeśli nie są szyfrowane.
* Username enumeration - zostanie przeprowadzony atak typu 'brute force' mający na celu zaobserwowanie czy dla istniejących i nieistniejących użytkowników przy próbie logowania informacje zwracane są takie same.
* DDoS - przy pomocy paru komputerów zostanie wysłanych wiele zapytań uploadujących pliki, zapytania z uszkodzonymi plikami oraz operacje eksportowania dokumentów.
* XSS - zostaną podjęte próby wykonania zewnętrznego skryptu poprzez pola i serwisy udostępniane przez aplikacje. 

Z powodu nieznalezienia kolejnego możliwego słabego punktu aplikacji, ostatni atak został wybrany z pośród grupy najczęstszych i najbardziej skutecznych ataków. Niestety w naszej aplikacji wydaje się, że szansa na jego powodzenie jest mała, gdyż korzystamy z zewnętrznych bibliotek zabezpieczonych na owe działanie.


[Issue #95](https://github.com/dbryla/WebTextEditor/issues/95)

[Raport](https://github.com/dbryla/WebTextEditor/wiki/ZAP-Scanning-Report)