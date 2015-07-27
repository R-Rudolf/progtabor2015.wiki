#A szerver elindításához szükséges lépések

##Szükséges szoftverek:

 - Python 2.7
  - [link](https://www.python.org/downloads/release/python-2710/)
 - Git (opcionális)
  - [link](https://git-scm.com/downloads)
 - Microsoft Visual C++ Compiler for Python 2.7
  - [link](https://www.microsoft.com/en-us/download/details.aspx?id=44266)

##Teendő lépések:

 - Letölteni és telepíteni a fent felsorolt szoftvereket
 - A Python saját könyvtártelepítőjével a következő szoftvereket telepíteni:
  - **zmq**: A kommunikációs csatorna kiépítéséért felel.
  - **numpy**: Matematikai könyvtár, képmanipulációkhoz használja a szerver. (Ennek a telepítése sokáig eltarthat)
  - **pillow**: Képek betöltéséhez szükséges.
 - Ezt a következő módon tudod kivitelezni:
  - Elindítasz egy parancssort és a következő minta alapján mindegyiket telepíted:
  - `pip install zmq`
 - A 2.0 verziótól kezdve a szervernek része a webes felület is, amihez a web.py modult kell telepíteni:
  - `easy_install web.py`
 - Letöltöd a szerver forráskódját:
  - Vagy a git verziókezelő segítségével: `git clone https://github.com/R-Rudolf/progtabor2015.git`
  - Vagy csak egyszerűen letöltöd zip fájlban és kitömöríted: [link](https://github.com/R-Rudolf/progtabor2015/archive/master.zip)
 - Ezt követően már csak el kell indítani:
  - Vagy duplán kattintasz a **Server.py** fájlra
  - Vagy parancssorból kiadod a `python Server.py` parancsot
 - A szervered az 5555 porton fog figyelni a bejövő kérésekre