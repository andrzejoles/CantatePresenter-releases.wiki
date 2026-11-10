# 9. Import, eksport i CCLI

W oknie **Import/Eksport** (`⌘I`) zasilisz bazę z istniejących zbiorów:
* **Bazy Holyrics** (`.mufl`, `.muf`, `.hly`, eksport `.xml`): odczyt pełnych archiwów programu Holyrics z tonacją i metadanymi.
* **Pliki i foldery tekstowe** (`.txt`): pojedynczy plik albo **cały folder**; program rozpozna kodowanie (UTF-8, Windows-1250, ISO-8859-2) i naprawi polskie litery.
* **XML** (OpenLyrics, OpenSong) i **JSON** (kopie z tego programu i tablice pieśni z innych systemów).
* **Pliki z CCLI SongSelect** (`.txt`, `.usr`, ChordPro `.pro`): pobierz pieśń na koncie SongSelect parafii (songselect.ccli.com w przeglądarce) i zaimportuj plik. Zapisują się autorzy, prawa autorskie i numer CCLI, a z ChordPro także akordy.
* **Wykrywanie duplikatów**: przed zatwierdzeniem importu program pokazuje pieśni, które już są w bibliotece, i pozwala wybrać, co zrobić z każdą.

Eksport: **Plik → Eksportuj całą bazę (JSON)...**, **Eksportuj pieśni do folderu (.txt)...**, a dla pojedynczej pieśni w jej menu: `.txt`, `.json`, ChordPro i śpiewnik PDF.

### Licencja CCLI
W **Ustawieniach → CCLI** wpisz numer licencji parafii i wybierz, na którym slajdzie pokazywać informację o prawach (tytuł, autorzy, ©, numer pieśni i licencji). Dotyczy pieśni z numerem CCLI (pole w edytorze). Program zapisuje każde wyświetlenie takiej pieśni (raz dziennie); **Eksportuj raport CCLI (CSV)** zapisuje je do pliku, z którym zgłosisz użycie na stronie CCLI.
