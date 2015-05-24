Lista potrzebnych zależności dla serwera:
* Django (1.6.1)
* django-jenkins (0.16.4)
* django-socketio (0.3.8)
* gevent (0.13.6)
* gevent-socketio (0.2.1)
* gevent-websocket (0.2.3)
* greenlet (0.4.5)
* mongoengine (0.8.7)
* Pillow (2.0.0)
* coverage (3.5)
* html5lib (0.90)
* httplib2 (0.7.6)
* nose (1.0.0)
* pyPdf2 (1.19)
* reportlab (2.5)

Aby zainstalować zależności wystarczy zainstalować pipa i użyć komendy:
> pip install -r requirements.txt

W przypadku błędów z kompilacją gevent, należy ściągnąć odpowiednie pliki nagłówkowe dla systemu operacyjnego do Pythona, np dla Ubuntu: 
> sudo apt-get install python-all-dev

Dla poprawnego działania convertera odt należy zainstalować moduły Pythona: libxml2, libxslt, np dla Ubuntu:
> sudo apt-get install python-libxml2

> sudo apt-get install python-libxslt1

Potrzebny jest pakiet npm do zaciągania zależności. W tym celu uruchamiamy npm install -g bower (instaluje bower globalnie - odpowiednik mavena) i bower install. Konfiguracje zależności dla npm i bowera są odpowiednio w plikach package.json i bower.json.

Aby uruchomić bazę należy użyć polecenia: _mongod_.

W przypadku wystąpienia poniższego błędu:
> ERROR: dbpath (/data/db/) does not exist.

należy uruchomić bazę opcją _--dbpath_, a jako argument podać ścieżkę, gdzie chcemy aby baza się zapisała.

Aby uruchomić serwer należy wykonać poniższą komende:
> sudo python manage.py runserver_socketio

Aby zainstalować bibliotekę xhtml2pdf do eksportu do pdfa należy użyć polecenia:
> git clone https://github.com/chrisglass/xhtml2pdf.git

Następnie przejść do katalogu xhtml2pdf/ poprzez komendę:
> cd xhtml2pdf/

Następnie uruchomić skrypt do instalacji:
> sudo python setup.py install

