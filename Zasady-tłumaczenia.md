# Zasady tłumaczenia

Jak zapisać polski tekst, żeby działał w grze i przeszedł przegląd. Przeczytaj tę stronę przed pierwszym tłumaczeniem. Ustalone nazwy są na osobnej stronie: **[Słownik](Słownik)**.

Ta strona jest wiążąca. Na Discordzie dyskutujemy, a gdy coś ustalimy, trafia tutaj albo do Słownika. Jeśli Discord i wiki mówią co innego, obowiązuje wiki.

## Jak wygląda praca

1. Załóż konto na [lotro-translator.pl](https://lotro-translator.pl) i potwierdź adres e-mail. Każde nowe konto może od razu tłumaczyć.
2. Każdy zapis to propozycja, która czeka na recenzenta albo admina. Do pliku dla graczy trafia dopiero po zatwierdzeniu, a do tego czasu gracze dostają ostatni zatwierdzony tekst tego wiersza (opis w [Mechanizm diff](Mechanizm-diff)).
3. Dołącz do [Discorda „LOTRO po polsku”](https://discord.gg/sncXwa64Ex). Kanały **#do-sprawdzenia** i **#słownik** może czytać każdy, a pisać każdy może na **#ogólny**. Role na Discordzie przychodzą za pracę na stronie, nie na prośbę (decyzja z 2.12.2026):
   - **Tłumacz** (pisanie na kanałach tłumaczy): po 100 zatwierdzonych tekstach zapisanych w co najmniej 3 różnych dniach. Na stronie rolę Tłumacz ma każde konto od rejestracji, to co innego.
   - **Recenzent** (na Discordzie i na stronie): po 200 zatwierdzonych tekstach zapisanych w co najmniej 3 różnych tygodniach. Kto przez 30 dni nic nie zapisze, traci tę rolę i odzyskuje ją, gdy wróci do tłumaczenia.

   Tekst wpisany jednym kliknięciem do wszystkich identycznych wierszy liczy się raz. Progi sprawdzamy przy każdym przeglądzie i role nadajemy sami.
4. Uwagi z przeglądu pojawiają się na kanale **#do-sprawdzenia**. Wiersz bez uwagi zostaje zatwierdzony. Wiersz z uwagą czeka na poprawkę autora **najwyżej 14 dni** od dnia, w którym uwaga pojawiła się na Discordzie. Potem poprawia go recenzent według uwagi, a jego poprawka czeka na zatwierdzenie jak każdy zapis (decyzja z 7.12.2026). Teksty, które czekały już 6.12.2026, liczymy od tego dnia, więc recenzent przejmuje je od 20.12.2026. Wiersz, który czeka na decyzję w Słowniku, ma ten sam limit (zobacz [Słownik](Słownik), część „Do ustalenia”).
5. Poprawka zatwierdzonego tekstu nie cofa go do wersji roboczej. Wiersz zostaje zatwierdzony, gracze dalej dostają ostatni zatwierdzony tekst, a poprawka czeka na zatwierdzenie z etykietą „Poprawka czeka”.

Edytor sam ostrzega przed drobnymi błędami: spacją na początku lub końcu, dwiema spacjami z rzędu, znakiem `"`, inną liczbą `\n`, innym znakiem lub znacznikiem na końcu i brakującym apostrofem. Ostrzega też przed błędami w środku tekstu: spacją na początku akapitu, brakującym lub zbędnym apostrofem i innym znakiem na końcu akapitu, brakiem spacji po przecinku lub wielokropku oraz własnym wyborem `#N:{…}` bez oznaczenia przed `<--DO_NOT_TOUCH!-->`. Ostrzeżenie nie blokuje zapisu: pierwsze kliknięcie „Zapisz” zatrzymuje się na nim, a „Zapisz mimo to” zapisuje tekst. Zwykle ostrzeżenie oznacza błąd, który recenzent cofnie, więc popraw go od razu. Czasem jednak zasady każą odejść od angielskiego, na przykład gdy tekst zaczyna się nazwą w „…” zamiast w apostrofach ([Mowa postaci i cudzysłowy](Mowa-postaci-i-cudzysłowy)). Wtedy zapisz mimo to. Tekstu z inną liczbą `<--DO_NOT_TOUCH!-->` niż w angielskim strona w ogóle nie zapisze.

## Znaczniki techniczne

Gra czyta te znaczniki jak polecenia. Przepisz je dokładnie, a tłumacz tylko tekst wokół nich.

### `<--DO_NOT_TOUCH!-->`

W tym miejscu gra wstawia tekst: imię postaci gracza, liczbę, nazwę przedmiotu albo nazwę klasy.

- Przepisz znacznik bez zmian, tyle razy, ile jest w angielskim.
- Kolejność znaczników musi na razie zostać taka jak w angielskim, bo strona nie pozwala jeszcze jej zmienić. Jeśli polskie zdanie potrzebuje innej kolejności, przebuduj zdanie. Przestawienie oznaczeń `#1:` i `#2:` niczego nie zmienia: gra wstawia teksty po kolei, według miejsca w zdaniu (test w grze z 8.12.2026).
- Gra wstawia tekst w mianowniku i go nie odmienia. Zbuduj zdanie tak, żeby mianownik pasował.
- Imię gracza w zwrocie do niego oddzielamy przecinkiem.

```
EN: 'Well done, <--DO_NOT_TOUCH!-->.'
PL: 'Dobra robota, <--DO_NOT_TOUCH!-->.'

EN: He wishes for you to learn from a <--DO_NOT_TOUCH!--> who can help hone your skills.
źle:   Pragnie, aby nauka u <--DO_NOT_TOUCH!--> pomogła ci...      (gra wstawi „u Strażnik”)
dobrze: Pragnie, aby nauka u przedstawiciela klasy <--DO_NOT_TOUCH!--> pomogła ci...
```

### `\n`: nowa linia

`\n` to dwa wpisane znaki: ukośnik i litera n. Gra robi z nich nową linię. Wstaw tyle samo `\n`, ile ma angielski, w tych samych miejscach. **Nie naciskaj Enter** w polu tekstu: Enter to inny znak niż `\n` i recenzent cofnie taki wiersz.

### `\q`: cudzysłów w grze

Gra zapisuje cudzysłów jako `\q`. Przepisz `\q` tam, gdzie jest w angielskim. Znaku `"` nie używamy nigdy. Więcej: [Mowa postaci i cudzysłowy](Mowa-postaci-i-cudzysłowy).

### Kolory i podkreślenia

Znaczniki takie jak `<rgb=#FF0000>`…`</rgb>` albo `<u>`…`</u>` zostają. Tłumaczysz tylko tekst między nimi.

```
EN: <rgb=#FF0000>NOTE: Select Harthalín and type '/mumble' to advance the quest.</rgb>
PL: <rgb=#FF0000>UWAGA: Zaznacz Harthalín i wpisz '/mumble', aby kontynuować zadanie.</rgb>
```

### Znaczniki na końcu nazw: `[m]`, `[f]`, `[e]`, `[ps]` i inne

Litery w nawiasach na końcu nazwy mówią grze, jaka to nazwa: `m` męska, `f` żeńska, `n` imię własne, `p` liczba mnoga i tak dalej. Gra czyta je z naszego tekstu, a nie z angielskiego. Inne zdania wybierają według nich właściwą formę, na przykład „he” albo „she”. Test w grze z 8.12.2026 pokazał to wprost: postać ze znacznikiem `[fn]` zamiast `[mn]` gra uznała za kobietę, a postać bez znacznika straciła płeć w każdym zdaniu.

- **Przepisz znacznik dokładnie**, z tą samą wielkością liter i ze spacją przed nim, jeśli jest w angielskim. Nie usuwaj z niego żadnej litery. Dotyczy to także nazw ras i klas, na przykład `Krasnolud[D]`: z tego znacznika gra wybiera wersje zdań dla danej rasy. W teście wysoka elfka ze znacznikiem `[D]` w nazwie rasy miała w grze literę krasnoluda (`D`), a nie elfa (`L`).
- **Możesz dopisać `m` albo `f`** do znacznika z małych liter, gdy polski rzeczownik ma rodzaj, a angielski znacznik go nie ma: `Tarcza[e]` może zostać `Tarcza[ef]`. W teście w grze taki przedmiot miał obie litery, `e` i `f`. Wtedy polskie zdanie może się odmienić według rodzaju (zobacz „Własny wariant płci” niżej). Rodzaju nijakiego nie oznaczamy: dla niego jest wersja domyślna. Litera `n` znaczy „imię własne”, a nie rodzaj nijaki (decyzja z 8.12.2026). Edytor na razie ostrzega przy każdym znaczniku innym niż angielski, także przy dopisanym `m` albo `f`. To jedno ostrzeżenie możesz zostawić, a recenzent nie cofnie za nie wiersza.
- Gra rozróżnia wielkość liter: `e` i `E` to dwie różne litery (test w grze z 8.12.2026). Do znacznika z wielkich liter, na przykład `[E]` albo `[P]`, na razie nic nie dopisuj, bo takiego połączenia jeszcze nie sprawdziliśmy.

`[f]` oznacza postać kobiecą, więc zawsze piszemy formę żeńską, także gdy brzmi mniej zwyczajnie (decyzja z 6.12.2026). `[m]` oznacza formę męską. Para `[m]`/`[f]` jednej postaci to jedno słowo w dwóch formach.

```
EN: Vault-keeper[f]      PL: Skarbniczka[f]
EN: Minstrel Trainer[f]  PL: Trenerka Minstreli[f]
EN: Wooden Spear[E]      PL: Drewniana Włócznia[E]
```

### Warianty `#1:{…|…}`

Tekst w klamrach to kilka wersji zdania, a gra wybiera jedną z nich, na przykład według rasy gracza. Przetłumacz każdą wersję. Znaczniki `#1:` albo `#-1:`, klamry, kreski `|` i dopiski w nawiasach, takie jak `[O]` czy `[U,D,L]`, zostają bez zmian.

```
EN: #-1:{Speak with Mundo Sackville-Baggins[O]|Speak with Jon Brackenbrook in Archet[U,D,L]}
PL: #-1:{Porozmawiaj z Mundo Sackville-Bagginsem[O]|Porozmawiaj z Jonem Brackenbrookiem w Archet[U,D,L]}
```

Gdy w klamrach stoi tylko angielskie „the”, polski nie ma odpowiednika, więc klamry zostają puste (decyzja z 30.11.2026). Bez tego gra pokaże „Użyto the Miecz”.

```
EN: Used #1:{the[!n]} #1:<--DO_NOT_TOUCH!-->
PL: Użyto #1:{[!n]} #1:<--DO_NOT_TOUCH!-->

EN: Collected #1:{ [P]| [p]| the } #1:<--DO_NOT_TOUCH!-->
PL: Zebrano #1:{ [P]| [p]| } #1:<--DO_NOT_TOUCH!-->
```

Jak gra wybiera wersję (test w grze z 8.12.2026): wersja pasuje, gdy ma choć jedną literę wspólną ze znacznikiem wstawionego tekstu. Gdy pasuje kilka, wygrywa ta, która ma najwięcej wspólnych liter, a nie ta, która stoi pierwsza. Ostatnia wersja, bez nawiasu, to wersja domyślna.

### Własny wariant płci

Możesz dopisać wybór według płci przy imieniu gracza, imieniu postaci z gry albo nazwie przedmiotu, który ma `m` lub `f` w znaczniku (decyzja z 8.12.2026). Postaw oznaczenie, na przykład `#2:`, tuż przed `<--DO_NOT_TOUCH!-->` i to samo oznaczenie przed klamrami. Weź numer, którego tekst jeszcze nie używa.

```
EN: Hello, <--DO_NOT_TOUCH!-->. You have come a long way.
PL: Witaj, #2:<--DO_NOT_TOUCH!-->. #2:{Przebyłeś[m]|Przebyłaś[f]} długą drogę.
```

- Wybór działa tylko w zdaniu, które ma `<--DO_NOT_TOUCH!-->`. W tekście bez niego gra cały wybór po cichu usuwa.
- Imię gracza ma płeć, także w dialogach zadań: w teście w grze z 8.12.2026 elf dostał wersję męską, a wysoka elfka żeńską. Imię z listy przyjaciół płci nie ma, więc tam wybór zawsze pokaże wersję domyślną.

### Liczby

Gra rozróżnia tylko „jeden” i „inne”: działa `[1]`, czyli dokładnie jeden. `[2]`, `[3]` i `[4]` nic nie robią, także przy 22, 23 i 24 (test w grze z 8.12.2026). Polskiej odmiany „2 sekundy / 5 sekund” nie da się więc zapisać wariantami. Ułóż zdanie tak, żeby rzeczownik nie zależał od liczby:

```
EN: You will be logged out in <--DO_NOT_TOUCH!--> seconds...
PL: Sekund do wylogowania: <--DO_NOT_TOUCH!-->...
```

Skrót, który się nie odmienia („za 5 s”), też jest dobry.

## Styl

- **Do gracza mówimy na „ty”** (decyzja z 17.11.2026). Zwroty do gracza piszemy małą literą: „cię”, „twój” (decyzja z 6.12.2026).
- **Do gracza nie piszemy w samej formie męskiej**, bo postać gracza może być kobietą (decyzja z 13.12.2026). Domyślnie piszemy bez rodzaju: „Zdobyto” albo „Udało ci się zdobyć” zamiast „Zdobyłeś”, „Porozmawiaj z…” zamiast „Powinieneś porozmawiać z…”, „Czy na pewno chcesz…?” zamiast „Jesteś pewien, że chcesz…?”. Tekst z imieniem gracza może zamiast tego mieć wybór `[m]`/`[f]` (zobacz „Własny wariant płci” wyżej). Gdy postać mówi do innej postaci, a nie do gracza, forma zależy od płci tej postaci.
- **„Friend” do gracza** (decyzja z 17.12.2026). Gdy w tekście jest imię gracza, dajemy wybór `#1:{mój przyjacielu[m]|moja przyjaciółko[f]}`, a przed `<--DO_NOT_TOUCH!-->` z imieniem dopisujemy `#1:`. Gdy imienia nie ma, piszemy inaczej albo pomijamy zwrot: „Miło cię widzieć” zamiast „Witaj, przyjacielu”. Gdy postać mówi tak do innej postaci („Amdirze, przyjacielu”), nic się nie zmienia.
- **Tytuły postaci gracza** (decyzja z 17.12.2026). Tekst tytułu zaczyna się od `#1:<--DO_NOT_TOUCH!-->` i ma przecinek przed samym tytułem, a `#2:` to w nim imię postaci. Wybór płci robimy więc na `#2`, bez nowego numeru, tak jak gra po angielsku (`#2:{Kinswoman[f]|Kinsman}`): `…#3:<--DO_NOT_TOUCH!-->, #2:{Kucharka Umbaru[f]|Kucharz Umbaru}`. Opis tytułu nie ma imienia, więc piszemy go bezosobowo: „Opanowano kuchnię Umbaru.” zamiast „Jesteś Kucharzem Umbaru.”. Nazwy poziomów, mistrzostw i przepisów mówią o rzemiośle, a nie o osobie: „Mistrzostwo w kuchni Umbaru”.
- **Bez dopisków, których nie ma w oryginale.** Wolno dodać tylko słowa, których wymaga polskie zdanie, na przykład „przedstawiciela klasy” przed `<--DO_NOT_TOUCH!-->` (decyzja z 6.12.2026).
- **Cele zadań piszemy w trybie rozkazującym:** „Pokonaj”, „Porozmawiaj z…”, „Zbierz”, a nie „Pokonać” (decyzja z 17.11.2026).
- **Slay, Kill i Defeat w celach zadań:** czasownik wybieramy według angielskiego słowa, nie według tego, czy cel to zwierzę. `Defeat` to „Pokonaj”, `Kill` i `Slay` to „Zabij”. W opisach i w mowie postaci słowo dobieramy swobodnie („zabić”, „zgładzić”, „rozprawić się”) (decyzja z 10.12.2026).
- **Mowa postaci zostaje w apostrofach `'`.** Każdy akapit wypowiedzi zaczyna się od `'`, a zamyka się tylko ostatni. Szczegóły: [Mowa postaci i cudzysłowy](Mowa-postaci-i-cudzysłowy).
- **Znak na końcu jak w oryginale:** kropka, wykrzyknik, pytajnik, wielokropek albo brak znaku. Po wielokropku przed następnym słowem stawiamy spację.
- **Myślnik w zdaniu** to krótszy „–” ze spacją z obu stron, a nie dłuższy „—” (decyzja z 23.12.2026). Znak możesz skopiować stąd. Zatwierdzonych tekstów z „—” na razie nie poprawiamy.
- **Polska interpunkcja:** przecinek przed „aby”, „by”, „że”, „który”, „gdy”, „jakby”, a także przed zwrotem do kogoś i po nim. W zwrocie do kogoś używamy wołacza: „Trzymaj się, Amdirze!”, „Podoba ci się mój but, Kluczniku?”.
- **Żadnych angielskich słów w polskim tekście**, chyba że Słownik mówi, że dana nazwa zostaje po angielsku.
- **Ten sam angielski tekst tłumaczymy tak samo.** Edytor pokazuje panel z wierszami, które mają ten sam angielski tekst: sprawdź go przed zapisem.

### Ekrany bez polskich liter

W kilku miejscach gra używa czcionki bez polskich liter i zamiast nich pokazuje „?”. Dobrze widać tylko „ó”. Na ekranie tworzenia postaci dotyczy to tych tekstów:

- opis rasy,
- opis klasy,
- nazwy cech rasy, czyli krótkie nazwy obok ikon, na przykład „Upadek Ludzkości”,
- opis pochodzenia postaci,
- wskazówki do imion.

Dopóki tego nie naprawimy ([#1810](https://github.com/koniecdev/LotroKoniecDev/issues/1810)), w tekstach z tej listy najpierw szukaj słowa bez polskich liter. Jeśli takiego nie ma, napisz słowo bez nich: „Upadek Ludzkosci” (decyzja z 27.11.2026, zawężona do tej listy 23.12.2026). Teksty, które są już zatwierdzone, zostają bez zmian. Po naprawie wszystkie te wiersze będą miały polskie litery.

Wszystko inne pisz normalnie, z polskimi literami. Reszta ekranu tworzenia postaci (nagłówki, przyciski, nazwy ras, klas i pochodzeń, nazwy suwaków) i ekran wyboru postaci pokazują je dobrze. Dziennik czynów oraz kilka tekstów rzemiosła, aukcji i domów prawdopodobnie też pokazują „?”, ale nikt tego jeszcze nie zgłosił, a naprawa je obejmie.

## Nazwy

- **Nazwy zbudowane z angielskich słów tłumaczymy na polski według ich znaczenia** (decyzja z 26.11.2026). W powieści angielski gra rolę Wspólnej Mowy Śródziemia, a Tolkien prosił tłumaczy, żeby takie nazwy przekładali na swój język. Przykłady: Blackwold to „Czarnolesi”, Neekerbreeker to „Skręcikark”.
- **Jeśli nazwa jest w polskim przekładzie książek, bierzemy ją stamtąd.** Zatwierdzone teksty idą za przekładem Marii Skibniewskiej: Obieżyświat, Shire, Rivendell, Ostatni Przyjazny Dom, Strażnicy.
- **Spór o nazwę można rozstrzygnąć polską wiki [lotr.fandom.com](https://lotr.fandom.com/pl/)** (decyzja z 28.11.2026). Gdy nazwy nie ma w Słowniku, a zespół się nie zgadza, jej polska nazwa jest dobrą podstawą decyzji.
- **Nazwy w innych językach Śródziemia zostają bez zmian**, a tylko je odmieniamy: Othrongroth, Skorgrím, „Amdir” i „Amdirowi”.
- **Imiona i nazwiska postaci zostawiamy, jak u Skibniewskiej**, i odmieniamy po polsku: Baggins i „Bagginsem”, Brackenbrook i „Brackenbrooka”.
- **Jedna nazwa wszędzie.** Przed użyciem nowej nazwy sprawdź Słownik i wyszukiwarkę na liście tłumaczeń. Jeśli nazwy tam nie ma, zapytaj na kanale **#słownik**.

## Komendy czatu i emotki

To, co gracz wpisuje po „/”, działa tylko w dokładnie takiej postaci, jaką ma tekst w grze. Sprawdziliśmy to w grze (#1581): polskie litery działają (`/tańcz`, `/położenie`), ale `/tancz` bez ogonka już nie. Takie słowo poznasz po tym, że to jedno słowo małymi literami, bez kropki, czasem kilka po przecinku (`finditems,fi`).

- **Emotki tłumaczymy.** Słowo emotki stoi w małym pliku razem z opisem „Using this emote causes you to…”. Polskie słowo zastępuje angielskie: po zmianie `dance` na `tańcz` działa `/tańcz`, a `/dance` już nie. Emotki dalej da się wybrać z menu. Piszemy jedno słowo w trybie rozkazującym, z polskimi literami: `tańcz`, `pomachaj`, `przytul`. Bez przecinków, bo przecinek psuje emotkę i nie działa wtedy żadna wersja.
- **Komendom czatu dopisujemy polski alias po przecinku.** Angielskie słowo zostaje na początku bez zmian, potem przecinek bez spacji i polskie słowo: `loc,położenie`. Wtedy działają obie komendy. Nie zastępuj angielskiego słowa polskim, bo gracze stracą angielską komendę. Komendy czatu są w pliku 620757419.
- **Słowa, które idą po komendzie, zostają po angielsku**, na przykład `quit` w `/kinship quit`, a także `create`, `range`, `on`, `off`, `add` i `list`. Aliasów w nich jeszcze nie sprawdziliśmy. Jeśli nie wiesz, czy słowo jest komendą, czy idzie po komendzie, zostaw je po angielsku i zapytaj na **#tłumacze**.
- **Każde polskie słowo musi być inne** niż słowa pozostałych emotek i komend. Przed zapisem sprawdź je w wyszukiwarce listy, z dopasowaniem „Całe słowo”.

## Czego nie tłumaczymy

- **Tytuł gry:** „The Lord of the Rings Online” zostaje po angielsku.
- **Nazwy klawiszy:** „Page Up”, „Delete” i inne zostają po angielsku, jak na klawiaturze (decyzja z 6.12.2026).
- **Słowa, które idą po komendzie czatu**, na przykład `quit` w `/kinship quit` (zobacz „Komendy czatu i emotki”).
- **Znaczniki techniczne** opisane wyżej.

## Gdy nie wiesz

Nie wiesz, gdzie gra używa tekstu albo w jakim przypadku go zapisać? Zobacz **[Jak sprawdzić kontekst tekstu](Jak-sprawdzić-kontekst-tekstu)**.

Pytanie o nazwę zadaj na kanale **#słownik**, każde inne na **#tłumacze**. Bez roli Tłumacz pisz na **#ogólny**. Wiersz, w którym nie masz pewności, możesz zostawić bez tłumaczenia albo zapisać i napisać o nim na Discordzie. Recenzent wstrzyma go do czasu ustalenia.

## Powiązane artykuły

- **[Jak sprawdzić kontekst tekstu](Jak-sprawdzić-kontekst-tekstu)**: gdzie gra używa tekstu, mianownik i powtarzające się teksty.
- **[Słownik](Słownik)**: ustalone tłumaczenia nazw, które wracają w wielu tekstach.
- **[Mowa postaci i cudzysłowy](Mowa-postaci-i-cudzysłowy)**: apostrofy, `"` i polskie „…”.
- **[Czym jest exported.txt](Import-eksportu-z-gry-(exported.txt))**: skąd biorą się teksty gry, dla ciekawych techniki.
