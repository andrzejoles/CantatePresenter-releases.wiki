# 5. Edytor pieśni

### Dodawanie i edycja
* **Nowa pieśń** otwiera pusty edytor; **Edytuj** (`⌘E`) albo dwuklik na pieśni otwiera edytor wybranej pieśni.
* Pola: tytuł, autor/źródło, tonacja, prawa autorskie (©), numer CCLI, kategorie (tagi, rozdzielone przecinkami; tagi okresu liturgicznego zasilają filtr **Na okres**).
* Widok edytora: **Tekst i Slajdy** (tekst z podglądem podziału na slajdy na żywo), **Chwyty gitarowe / Taby** (rozdział 6) i **Tłumaczenie**.
* Mikrofon przy polu tekstu dyktuje kolejną zwrotkę (rozdział 11).

### Sekcje utworu
Program dzieli tekst na slajdy po pustych liniach i rozpoznaje nagłówki sekcji na początku bloku:
* `[Zwrotka 1]`, `[Zwrotka 2]`, `[1]`, `[2]`, `Zwrotka 2:`, `3.`; `[Zwrotka]` bez numeru (np. z przycisku **+ [Zwrotka]**) dostaje kolejny wolny numer, więc klawisze `1`–`9` prowadzą do kolejnych zwrotek;
* `[Refren]`, `[Refren 1]`, `[R]`, `R:`, `Ref.:`;
* `[Coda]` lub `[Koda]`, `[Bridge]` lub `[Mostek]`, `[Przejście]` lub `[Interlude]`, `[Zakończenie]` lub `[Ending]`, `[Intro]` oraz `[Outro]`.

Sam nagłówek bez tekstu pod nim (np. „Refren:” jako przypomnienie „powtórz refren”) nie tworzy slajdu. Przyciski **+ [Zwrotka]**, **+ [Refren]** itd. nad polem tekstu wstawiają nagłówki.

> [!TIP]
> Jeśli nie chcesz wpisywać znaczników, wystarczy oddzielić zwrotki **pustą linią** — program sam ponumeruje slajdy jako *Zwrotka 1*, *Zwrotka 2* itd.

W polu tekstu nagłówki, które program rozpoznaje, są wyróżnione na pomarańczowo. Linia, która miała być nagłówkiem, a nie jest wyróżniona, trafi na slajd jako zwykły tekst (np. nagłówek bez pustej linii przed nim).

### Porządkowanie znaczników „1.” i „Ref.”
Pieśni zapisane w starszych wersjach programu mogą pokazywać na ekranie numer zwrotki albo „Ref.” w treści („1.Alleluja!”), a ich refren liczy się jako kolejna zwrotka. **Edycja → Uporządkuj znaczniki zwrotek i refrenów...** pokazuje takie pieśni z podglądem każdej zmiany; zaznaczone dostają nagłówki `[Zwrotka 1]` i `[Refren]`. Poprzednia wersja zostaje w historii zmian, a do zamknięcia okna zmianę cofniesz przyciskiem **Cofnij zmianę**.

### Aranżacja (kolejność śpiewu)
Nad podglądem slajdów sekcja **Kolejność śpiewu (aranżacja)** ustala, w jakiej kolejności sekcje idą na ekran, np. *Zwrotka 1, Refren, Zwrotka 2, Refren, Refren*. **Dodaj sekcję** dopisuje sekcję z tekstu, krzyżyk ją usuwa, **Wyczyść** wraca do kolejności tekstu. `Spacja` prowadzi wtedy według aranżacji, a cyfry i `R` do pierwszego wystąpienia sekcji. Sekcja usunięta z tekstu jest przekreślona i przy wyświetlaniu pomijana.

### Tłumaczenie (slajdy dwujęzyczne)
Zakładka **Tłumaczenie** przyjmuje tekst w drugim języku (np. ukraińskim). Na ekranie pojawia się pod tekstem slajdu mniejszą, pochyloną czcionką; widać go też na kartach slajdów i w podglądach. Bloki tłumaczenia dopasowują się do slajdów po nagłówkach (`[Zwrotka 1]`, `[Refren]`), a bez nagłówków po kolejności; powtórzony refren bierze tłumaczenie refrenu. Slajd z tłumaczeniem nie jest dzielony na części.

### Historia zmian
Każdy zapis, który zmienia treść pieśni (tekst, chwyty, tłumaczenie, tytuł, autora, tonację, kategorie, prawa, aranżację), zachowuje poprzednią wersję tej pieśni (najwyżej 10 ostatnich, także w kopii zapasowej). Przycisk **Historia zmian...** pokazuje te wersje z podglądem tekstu i chwytów. **Wczytaj do edytora** wstawia wybraną wersję do pól edytora; **Zapisz** ją przywraca (a wersja sprzed przywrócenia też trafia do historii), **Anuluj** zostawia pieśń bez zmian. Usunięcie pieśni usuwa jej historię.
