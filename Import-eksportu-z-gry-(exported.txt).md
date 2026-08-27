# Czym jest `exported.txt`

## Skrót

Nasze repozytorium zawiera dwie rzeczy:

- **TMS (Translation Management System)** — system, który tworzymy i testujemy: tu tłumaczymy i zatwierdzamy teksty.
- **Patcher** — osobny program na Windows. Potrafi odczytać pliki gry LOTRO, wyciągnąć z nich **wszystkie** teksty do jednego pliku tekstowego i później wgrać tłumaczenia z powrotem do gry.

Plik, który powstaje z takiego wyciągnięcia, nazywa się **`exported.txt`**.

## Po co istnieje eksport

`export` to jedna z funkcji Patchera. Wyciąga z prawdziwych plików gry wszystkie teksty, dokładnie tak, jak są tam zapisane.

SSG (firma utrzymująca LOTRO) trzyma teksty w swoich własnych archiwach binarnych — plikach `.dat`. Gra jest wydawana w trzech wersjach językowych (angielskiej, niemieckiej i francuskiej) i każda ma swój plik. Nas interesuje wyłącznie angielski: `client_local_English.dat`. Tylko ten plik czyta i tylko ten patchuje nasze narzędzie.

Po eksporcie **jeden wiersz `exported.txt` = jeden tekst z pliku `.dat`**.

## Format wiersza

```
file_id||gossip_id||content||args_order||args_id||approved||source_digest
```

Kolumny rozdziela `||` (dwie pionowe kreski). W plikach CSV zwykle jest to przecinek — u nas `||`, bo przecinki występują w tekstach gry.

Przykład z prawdziwego eksportu:

```
620756992||6396484||Trying to repair items too quickly.. Please slow down with your requests.||NULL||NULL||1||3f9a1c0e7b2d4a55
620756992||169390724||<--DO_NOT_TOUCH!-->/<--DO_NOT_TOUCH!-->||1-2||1-2||1||9c02e4d1a7f0b366
```

## Kolumny 1 i 2 — `file_id` i `gossip_id` (klucz)

Razem tworzą identyfikator tekstu w grze (tzw. klucz kompozytowy). Tak właśnie LOTRO odnajduje konkretny tekst: prosi o parę `file_id` + `gossip_id` dla danego języka i wyświetla to, co dostanie. W przykładzie to `620756992||6396484`.

## Kolumna 3 — `content` (tekst)

Sam tekst z gry. Nazwa przedmiotu, opis questa, kwestia NPC — dosłownie każdy tekst, który widać w grze.

Fragment `<--DO_NOT_TOUCH!-->` to **placeholder na argument** — miejsce, w które gra sama wstawia zmienną, np. nazwę gracza. Tekst:

```
Let's go, <--DO_NOT_TOUCH!-->
```

w grze pojawi się jako `Let's go, Ariteku`. Placeholdera nie ruszamy — musi zostać dokładnie w tej formie.

## Kolumna 4 — `args_order` (kolejność argumentów)

W jednym tekście może być kilka placeholderów. Gra podstawia pod nie argumenty po kolei: pod pierwszy placeholder argument nr 1, pod drugi argument nr 2 itd.

Problem: w polskim zdaniu te argumenty czasem muszą stać w innej kolejności niż w angielskim.

Przykład — angielski tekst, gdzie argument 1 = nazwa gracza, argument 2 = nazwa przedmiotu:

```
<--DO_NOT_TOUCH!--> has received <--DO_NOT_TOUCH!-->
```

W grze: `Ariteku has received Narsil`. Po polsku chcemy `Narsil trafia do gracza Ariteku` — najpierw przedmiot (argument 2 - Narsil), potem gracz (argument 1 - Ariteku). Tłumaczenie brzmi:

```
<--DO_NOT_TOUCH!--> trafia do gracza <--DO_NOT_TOUCH!-->
```

a w `args_order` stoi `2-1`. Czytamy to tak: *pierwszy placeholder w tekście to oryginalny argument nr 2, drugi to argument nr 1*. Patcher przy wgrywaniu tłumaczenia przestawia argumenty w pliku gry według tej listy.

| Wartość | Znaczenie |
|---|---|
| `NULL` | tekst nie ma placeholderów |
| `1-2` | dwa argumenty, kolejność bez zmian (tak zapisuje eksport) |
| `2-1` | dwa argumenty, zamienione miejscami |
| `1-3-2` | trzy argumenty, dwa ostatnie zamienione |

Sprawdzane jest to w dwóch miejscach i w dwóch różnych momentach:

- **Przy imporcie** liczy się tylko format kolumny: `NULL` albo liczby rozdzielone `-`. Cokolwiek innego (litera, spacja, przecinek) odrzuca **cały** import.
- **Przy wgrywaniu do gry** Patcher sprawdza, czy te pozycje pasują do konkretnego tekstu — czyli czy jest ich dokładnie tyle, ile argumentów ma ten tekst w grze. Wiersz, który nie pasuje, jest pomijany i zgłoszony jako ostrzeżenie; reszta pliku wchodzi normalnie.

> **Stan produktu na 26.08.2026:** w TMS nie ma pola do zmiany kolejności argumentów. Tłumacz wpisuje wyłącznie polski tekst, a `args_order` w `polish.txt` jest zawsze przepisane z eksportu. Zmiana szyku argumentów po polsku nie jest więc dziś wykonalna ze strony. To rozbieżność wiki ↔ produkt: artykuł jej nie rozstrzyga, decyzja należy do właściciela.

## Kolumna 5 — `args_id`

Ta kolumna niczym nie steruje przy wgrywaniu. Eksport wpisuje tu to samo co w `args_order`, a program tylko sprawdza, czy format jest poprawny. Wchodzi za to do skrótu z kolumny 7 (skrót liczy się z tekstu i **obu** kolumn argumentów), więc ręczna zmiana tej kolumny psuje skrót i wywala import. Zostawiamy ją bez zmian i nigdy nie edytujemy. (Zaplanowana do usunięcia z formatu — ticket #739.)

## Kolumna 6 — `approved` (zatwierdzone)

Flaga: `1` = tłumaczenie zatwierdzone, wolno wgrać do gry; `0` = niezatwierdzone, Patcher pomija taki wiersz.

Eksport z gry zawsze daje `1` (to oryginalny angielski, nie ma czego zatwierdzać). W TMS tłumaczenie dostaje `1` dopiero po przejściu review. W drugą stronę ta kolumna nic nie znaczy: przy imporcie `exported.txt` jest ignorowana i żadnych statusów w bazie nie ustawia.

## Kolumna 7 — `source_digest` (odcisk tekstu źródłowego)

16 znaków (cyfry i litery a–f), np. `3f9a1c0e7b2d4a55`. To skrót („hash”) tekstu źródłowego, z którego powstało tłumaczenie — liczony z treści oraz obu kolumn argumentów. Ten sam tekst zawsze daje ten sam skrót; zmiana jednej litery daje zupełnie inny.

**Po co:** SSG co jakiś czas wydaje update gry i część angielskich tekstów się zmienia (np. quest dostaje nowy opis). Nasze polskie tłumaczenie jest wtedy nieaktualne — opisuje coś, czego już w grze nie ma.

**Jak działa:** przy wgrywaniu tłumaczeń Patcher dla każdego wiersza liczy skrót tekstu, który **teraz** siedzi w plikach gry, i porównuje go z `source_digest` z wiersza.

- Zgadza się → angielski się nie zmienił → polski tekst zostaje wgrany.
- Różni się → SSG zmieniło ten tekst → polski **nie** jest wgrywany, gracz widzi angielski. Lepszy aktualny angielski niż nieaktualny polski.

Patcher pamięta też, co sam ostatnio wpisał do pliku gry (mały plik obok `polish.txt`), więc własny polski tekst z poprzedniego wgrania nie jest traktowany jak zmiana od SSG.

Tej kolumny nigdy nie edytujemy ręcznie — wylicza ją program.

## Eksport z gry, w której siedzi już nasze tłumaczenie („echo”)

Patcher wgrywa polskie teksty do plików gry. Admin robi kolejny eksport z tej samej, spatchowanej gry — więc część wierszy w `exported.txt` to nie angielski od SSG, tylko **nasz własny polski z poprzedniego wgrania**. To normalny stan, nie awaria.

Import to rozpoznaje. Dla każdego wiersza system zna nie tylko angielski, który ma zapisany, ale i polski, który sam wysłał do gry. Wiersz, którego „źródłem” jest dokładnie nasz aktualny polski tekst, liczy się jako **bez zmian**, a nie jako zmiana angielskiego od SSG. Bez tego po każdym imporcie wszystkie nasze tłumaczenia wyglądałyby na unieważnione, a polski tekst wpisałby się do bazy w miejsce angielskiego. Panel importu pokazuje takie wiersze osobno, na kafelku **„W tym echo patcha”**.

Granica tego mechanizmu: rozpoznaje wyłącznie **aktualny** polski tekst. Jeżeli w grze siedzi polski z poprzedniej wersji tłumaczenia (ktoś je potem poprawił w TMS), import zobaczy zwykłą zmianę źródła i zapisze nasz stary polski jako tekst angielski. To już się zdarzyło — 8 wierszy, ticket #564. Pełne rozwiązanie wymaga historii tłumaczeń (#50, post-MVP).

Obie drogi są dopuszczalne, ale eksport z gry bez naszego patcha jest wolny od całego tego problemu.

## Dlaczego TMS nie czyta plików gry sam, tylko przez Patchera

Bo nie ma jak.

LOTRO to gra tylko na Windows. Żeby mieć na maszynie aktualne pliki `.dat`, trzeba odpalić launcher gry (wymaga DirectX), a sama gra waży kilkadziesiąt gigabajtów. W praktyce: potrzebny jest Windows z kartą graficzną.

TMS to aplikacja webowa. Działa w kontenerach — wyizolowanych, maksymalnie odchudzonych środowiskach linuksowych. Taki kontener fizycznie nie jest w stanie ani wyciągnąć tekstów z gry, ani wgrać ich z powrotem.

Stąd podział na trzy elementy:

| Element | Gdzie działa | Co robi |
|---|---|---|
| Klient LOTRO | Windows + DirectX | aktualizuje grę i dostarcza pliki `.dat` |
| Patcher | Windows | eksportuje surowe teksty z `.dat` (`exported.txt`) i wstrzykuje polskie teksty z powrotem do `.dat` |
| TMS | Linux, kontenery | tłumaczenie, review, zatwierdzanie; generuje `polish.txt` |

To poprawna architektura: program konsolowy na Windows bez problemu rozmawia z serwisem internetowym (API TMS). Obieg wygląda tak:

1. Patcher robi `export` → powstaje `exported.txt`.
2. Admin wgrywa `exported.txt` do TMS.
3. Tłumacze tłumaczą i zatwierdzają teksty w TMS.
4. TMS tworzy plik zwrotny **`polish.txt`** — to samo co `exported.txt`, tylko z polskimi tekstami.
5. Patcher pobiera go z API TMS (adres endpointu odczytuje z dokumentu wejściowego API, nie ma go wpisanego na sztywno) i wstrzykuje polskie teksty do plików gry, nadpisując oryginał.

## Co musi być prawdą o `exported.txt`

- **Zawiera wszystkie teksty z gry** — bo LOTRO trzyma wszystkie teksty jednego języka w jednym pliku `.dat`, a eksport przechodzi po nich wszystkich. Ręczne usunięcie jednego wiersza **nie** wywali importu: dla systemu tekst, którego w pliku nie ma, po prostu zniknął z gry i zostanie oznaczony jako usunięty (wypada z pracy tłumaczy i z pliku dla graczy). Dlatego tego pliku nie edytujemy ręcznie — nie ma w nim czego „poprawiać”, a każdy brak jest odczytany jako decyzja SSG.
- **Reprezentuje teksty z jednej, konkretnej wersji gry.** Teoretycznie można by trzymać w archiwum na dysku Google kolejne wersje (`exported-49.txt`, `exported-49_1.txt`, …), ale nie ma takiej potrzeby.

## Kto importuje

Tylko admin. Import jest za nim zamknięty na poziomie API, nie tylko ukryty w interfejsie: komuś bez tych uprawnień panel importu na stronie „Import / Eksport” w ogóle się nie pokazuje.

To świadome zawężenie. Im więcej osób ma prawo importu, tym większa szansa, że ktoś wgra plik, którego sam nie zrobił, do wersji, której nie sprawdził — a system tego nie wyłapie (patrz „Czego nie da się sprawdzić”).

Kosztem jest wąskie gardło: patch wychodzi, a admin akurat nie zagląda tu przez tydzień. Trzy możliwe kierunki:

- **pełna automatyzacja eksportu i importu** — najlepsza i najdroższa, bo oznacza stale działającą maszynę z Windowsem;
- **dedykowana rola „importera”** dla zaufanych osób — rozwiązuje sprawę tylko połowicznie: skraca okno niedostępności, ale mnoży ryzyko pomyłki opisane wyżej;
- **mail o nowej wersji** (ticket #85) — nie skraca samej roboty, tylko czas, po którym admin się o patchu dowie.

Skutek opieszałości jest policzony niżej, w „Czym grozi opóźniony import”: gracz nie traci nic, a tłumacz nie traci nic bezpowrotnie — jego tekst czeka po imporcie na spojrzenie recenzenta, czasem na jedno kliknięcie.

Ile to trwa: import pełnego katalogu idzie w minuty, nie w sekundy — plik ma ok. 790 tys. wierszy i jest czytany dwa razy. Serwer nie przerywa go po żadnym limicie czasu, więc strona długo nie odpowiada. To nie jest zawieszenie i nie ma sensu klikać drugi raz.

## Co import sprawdza w pliku i kiedy odrzuca całość

Zasada nadrzędna: **wszystko albo nic**. Import zapisuje się jedną transakcją bazodanową. Jeżeli cokolwiek pójdzie nie tak — nawet w ostatnim wierszu 790-tysięcznego pliku — nie zapisuje się nic. Nie ma stanu „wczytało się 70% i tyle zostało”. To świadoma decyzja: stan pośredni byłby nie do odróżnienia od prawdziwej zmiany w grze i nikt nie umiałby go potem rozplątać.

| Co jest nie tak z plikiem | Co robi import |
|---|---|
| pusty plik albo same komentarze (`#`) | odrzucony — inaczej wersja gry zostałaby oznaczona jako przetworzona przy zerowej treści |
| choć jeden wiersz nie do sparsowania | odrzucony cały plik; komunikat zbiera do 100 pierwszych błędów |
| dwa wiersze o tym samym kluczu (`file_id` + `gossip_id`) | odrzucony |
| `source_digest` nie zgadza się z treścią wiersza | odrzucony — ktoś edytował tekst ręcznie i nie przeliczył skrótu |
| plik nie jest poprawnym UTF-8 | odrzucony |
| plik większy niż 256 MB | odrzucony przez serwer, zanim cokolwiek zostanie sparsowane |
| import usunąłby więcej niż 20% aktywnych wierszy | wstrzymany (patrz niżej) |

Dlaczego jeden zły wiersz wywala cały plik, skoro resztę dałoby się wczytać: **pominięty wiersz wygląda dokładnie tak samo jak wiersz usunięty z gry.** Import nie ma jak ich rozróżnić. Ucięty plik (przerwany zapis, pełny dysk, zerwane połączenie) unieważniłby wtedy pół katalogu i wyglądałby przy tym na normalną robotę SSG. Patcher przy wgrywaniu jest łagodniejszy — tam zły wiersz jest pomijany z ostrzeżeniem — bo tam pominięcie niczego nie kasuje.

Limit 256 MB to zapas, nie realne ograniczenie: dzisiejszy eksport ma ok. 80 MB i ok. 790 tys. wierszy. Jest ustawieniem serwera, więc da się go podnieść bez zmiany kodu.

### Skąd próg 20%

Próg pilnuje jednego scenariusza: pliku, który nie dopisał się do końca. Taki plik jest formalnie poprawny — po prostu urywa się w połowie — więc żadna z kontroli powyżej go nie złapie, a porównanie odczyta brakującą resztę jako „SSG usunęło pół gry”. Ten sam próg łapie skrajny przypadek pliku z jednym wierszem, który dosłownie znaczyłby „SSG skasowało wszystkie teksty w grze”.

Skalę znamy z pomiaru, nie z sufitu. Między eksportem z 47.1 a eksportem z 47.2 (trzy patche naraz) na 783 487 wierszy ubyło **2 319**, czyli **0,3%**. Próg 20% leży więc ponad sześćdziesiąt razy wyżej niż największe zaobserwowane realne cięcie ze strony SSG. Nie chodzi o to, żeby był „sprawiedliwy” — chodzi o to, żeby nigdy nie zapalił się przy normalnym patchu i zawsze przy uciętym pliku. Jest ustawieniem serwera (domyślnie 20%), więc da się go zmienić bez zmiany kodu.

Obejście: na stronie importu jest checkbox **„Zezwól na masowe usuwanie”**. Zaznaczenie go wyłącza ten jeden próg — wszystkie pozostałe kontrole zostają. Ma go tylko admin, bo importu i tak nie zrobi nikt inny. Legalne przypadki istnieją: kiedyś SSG wytnie z gry duży obszar i wtedy blokada będzie fałszywym alarmem.

Próg liczy się **przy każdym imporcie osobno**, względem tego, co aktualnie jest w bazie — nie jest limitem na miesiąc ani na wersję. Znaczy to, że dziesięć importów po 19% ubytku przejdzie bez mrugnięcia i zostawi w systemie ok. 12% tekstów. To nie jest realny scenariusz (import robi jedna osoba, świadomie, z pliku, który sama wygenerowała), ale warto wiedzieć, że próg jest czujnikiem pojedynczego wypadku, a nie budżetem na kasowanie. Nic przy tym nie ginie na stałe: usunięte wiersze zostają w bazie, więc jeden poprawny `exported.txt` przywraca je wszystkie razem ze statusami.

Czego dziś **nie** ma: obejście nie zostawia śladu. W bazie nie zapisuje się ani sam import, ani to, że ktoś zaznaczył ten checkbox — w logach zostaje wyłącznie bilans importu. Jeśli ślad ma być, to osobna decyzja i osobny ticket.

## Co admin widzi po imporcie

Sześć liczb i listę uwag:

| Kafelek | Znaczenie |
|---|---|
| Dodane | teksty, których wcześniej w systemie nie było (nowy quest pack, nowe przedmioty) |
| Zmieniony angielski | teksty, którym SSG zmieniło treść źródłową |
| Unieważnione | podzbiór powyższych: te, które miały już polskie tłumaczenie i trafiły do ponownego sprawdzenia |
| Usunięte | teksty, których zabrakło w pliku — czyli zniknęły z gry |
| Bez zmian | reszta, czyli normalnie zdecydowana większość |
| W tym echo patcha | podzbiór „bez zmian”: wiersze, których źródłem był nasz własny polski tekst (patrz sekcja o echu) |

Uwagi pod spodem informują m.in. o przywróconych wierszach (SSG oddało tekst, który wcześniej zniknął) i o wersjach gry, które ten import oznaczył jako zastąpione.

Czego tam nie ma: liczby wszystkich wierszy w pliku. Sumę można złożyć z „dodane + zmieniony angielski + bez zmian + przywrócone”, ale osobnego licznika „tyle było w `exported.txt`” panel nie pokazuje.

## Czy import od razu zmienia plik dla graczy

Tak, bez niczyjego zatwierdzania. Po udanym imporcie system przelicza gotowy `polish.txt` w tle — kilka sekund po zapisaniu transakcji, a kilka zmian pod rząd łączy się w jedno przeliczenie.

Co się w tym pliku zmienia: wypadają wiersze unieważnione (nowy angielski → status „do ponownego sprawdzenia”) i te usunięte z gry, wracają te, które SSG przywróciło. Nowych tłumaczeń nie przybywa — do pliku trafiają wyłącznie wiersze **zatwierdzone**.

Zatwierdzanie jest w tym miejscu jedyną barierą przed wandalizmem: bez niego wystarczyłby jeden troll wpisujący bzdury, żeby trafiły prosto do gry. Czego przy tym brakuje — system nie prowadzi jawnej historii zmian tłumaczenia, więc po takim incydencie nie ma jak pokazać, kto co zmienił, ani cofnąć tego jednym ruchem (ticket #50, post-MVP).

To jest decyzja, a nie efekt uboczny implementacji: plik dla graczy jest budowany z góry i przeliczany po zatwierdzeniu tłumaczenia, po edycji zatwierdzonego wiersza i po przetworzeniu wersji gry (ustalenie właściciela z 11.06.2026). Endpoint pobierania nigdy nie generuje pliku na żądanie — oddaje gotowy plik i jego ETag, żeby setki Patcherów nie liczyły w kółko tego samego.

## Eksport to wąskie gardło projektu

Skoro eksport wymaga Windowsa z kartą graficzną, potrzebny jest prawdziwy komputer albo dobrze skonfigurowana maszyna wirtualna w chmurze.

- Własny komputer jest prawie darmowy, ale `exported.txt` z nowej wersji gry (np. 50.0.1) trafi do TMS dopiero wtedy, gdy admin ręcznie go wgra — co może potrwać.
- Automat (VM lub komputer chodzący 24/7) jest technicznie możliwy, ale to realny, stały koszt.

Ważne: nawet pełny automat przyspiesza tylko **dostarczenie nowego angielskiego** do TMS. Przetłumaczenie i zatwierdzenie zmienionych tekstów i tak zajmuje ludziom czas. Dlatego zawsze będzie okno, w którym gra ma już nowy angielski tekst, a my mamy stare polskie tłumaczenie.

Automatyzacja tego problemu przy pomocy AI nie jest ani sensowna, ani profesjonalna — nie ma gwarancji, że AI wypuści tekst poprawny kontekstowo. Maksimum, na co można pozwolić, to propozycja od AI do zatwierdzenia przez tłumacza, co i tak nie usuwa problemu.

To okno zabezpiecza `source_digest` (ostatnia kolumna). Przykład:

```
wersja 49.1 (stan przy tłumaczeniu)
123||321||We go to Mordor         → PL: Idziemy do Mordoru

wersja 49.2 (update od SSG)
123||321||We won't go to Mordor   → PL: Idziemy do Mordoru   ← polski tekst od teraz kłamie. Jeżeli to opis questa, zablokowałby komuś rozgrywkę.
```

Skrót angielskiego tekstu w grze już nie zgadza się ze skrótem zapisanym przy tłumaczeniu, więc Patcher nie wgrywa polskiego wiersza. Gracz widzi prawdziwy, aktualny angielski, a nie nieaktualny polski. Gdy tłumacze zaktualizują ten tekst w TMS, nowy `polish.txt` dostanie nowy skrót i polski wróci.

## `exported.txt` nie wie, z której wersji gry pochodzi

Plik nie zawiera żadnej informacji o wersji gry. Mając dwa pliki `exported.txt` z różnych wersji, nie da się z nich samych wywnioskować, który jest nowszy. Odpowiedzialność za wiedzę „to jest eksport z 49.4” spoczywa na osobie, która go robi i importuje.

Przy jednym adminie to nie jest problem. Przy dwóch osobach albo przy nieuwadze da się wgrać eksport z 48.1 do wersji 48.2 — system tego nie zauważy, bo nie ma czego porównać. Więcej o tym niżej, w „Czego nie da się sprawdzić”.

## Po co w takim razie wersja gry przy imporcie

Technicznie porównanie działa na treści: import zestawia przychodzący plik z tym, co jest w bazie, i sam widzi, które teksty są nowe, zmienione, bez zmian, a które zniknęły. Do samego porównania numer wersji nie jest potrzebny. Bezpieczeństwo gracza też od niego nie zależy — to robi `source_digest`.

Wersja gry robi trzy inne rzeczy:

1. **Daje wspólny język.** „Tłumaczenie pokrywa 49.4”, „ten tekst zniknął w 48.1 i wrócił w 49” — bez numeru mamy tylko daty importów, co działa tak samo, ale rozmawia się o tym o wiele gorzej. Porządek w głowie i w komunikacji z testerami i graczami.
2. **Zmusza człowieka do zadania sobie pytania.** Bez wersji założenie „importowany plik jest z najnowszej gry” jest ukryte — nikt go nie wypowiada, więc nikt go nie sprawdza. Z wersją admin musi wybrać z listy, do której wersji wgrywa. To moment, w którym ma szansę pomyśleć: „chwila, ten plik robiłem przed patchem”. System nadal nic nie sprawdza, ale wymusza sprawdzenie na człowieku.
3. **Zapisuje się przy każdym tekście.** Każdy wiersz w bazie nosi wersję, w której się pojawił, w której ostatni raz zmienił mu się angielski i w której zniknął z gry. Z tego robi się zdanie „ten tekst zniknął w 48.1”.

Jedyna twarda blokada, jaką numer wersji daje, to odmowa importu do wersji **zastąpionej** (`Superseded`) — czyli takiej, którą świadomie przeskoczyliśmy. Wszystko inne jest checkpointem dla człowieka, nie dowodem.

Z punktu 2 wynika, dlaczego wersję rejestruje się ręcznie, a nie automatycznie. Ta sama osoba w tym samym momencie widzi ogłoszenie o 48.2, wpisuje 48.2 i wie, że musi zrobić świeży eksport. Jedna osoba, jeden ciąg czynności. Automat rejestrujący wersje sam rozerwałby ten ciąg: 48.2 pojawia się na liście, admin widzi „jest wersja do zrobienia” i wgrywa plik, który ma pod ręką.

## Wersje pominięte

Mamy działającą stronę na 49.1 z udanym importem — 49.1 jest przetworzona. Wychodzi 49.2, a godzinę później 49.3, i nikt nie zdążył zareagować. Robimy eksport z 49.3, rejestrujemy 49.3, importujemy — 49.3 staje się przetworzona, a 49.2 automatycznie staje się zastąpiona (`Superseded`). Panel importu mówi o tym wprost, w uwagach: „tyle a tyle starszych nieprzetworzonych wersji oznaczono jako zastąpione”.

Zastępowane są wyłącznie wersje **nieprzetworzone i zarejestrowane wcześniej** niż ta właśnie importowana. Wersja raz przetworzona nigdy nie traci tego statusu.

Nawet gdyby ktoś miał `exported.txt` z 49.2, import do niej nie ma sensu i system go nie przyjmie. Nie da się grać w nieaktualne LOTRO, więc to, co było prawdą dla 49.2, nikogo już nie obchodzi. Interesuje nas wyłącznie tłumaczenie dla wersji, w którą ludzie grają.

## Ponowny import do wersji przetworzonej

Jest możliwy — import przyjmuje każdą wersję poza zastąpioną. Powód: pomyłka. Ktoś wgrywa przez przypadek stary `exported.txt` (np. z 48, z własnego dysku) do wersji 49.4, która właśnie wyszła. Ponowny import poprawnego pliku do tej samej wersji jest wtedy naprawą: porównanie zobaczy różnicę między starym a nowym angielskim i ustawi teksty tak, jak powinny być.

Drugi import nie „dokłada”. To nie jest doładowanie brakujących wierszy do poprzedniego — za każdym razem liczy się cały plik naraz i to on wyznacza stan: czego w nim nie ma, tego nie ma w grze.

Czego ponowny import nie naprawia: pracy, którą ktoś w międzyczasie wykonał na fałszywych danych. Skasowana nie zostanie — po poprawnym imporcie takie tłumaczenia albo trafią do „Do ponownego sprawdzenia” (bo angielski wraca do prawdziwej postaci), albo znikną razem z tekstami, których w grze nie ma i które fałszywy import na chwilę wskrzesił. Tak czy inaczej ktoś tłumaczył pod angielski, którego w grze nie było, i trzeba to obejrzeć jeszcze raz. Nie ma tu innej odpowiedzi niż: zauważyć pomyłkę szybko.

Cofanie bazy do stanu sprzed importu (przywracanie z kopii) **nie jest** rozwiązaniem. Cofnęłoby wszystko, co zdarzyło się w międzyczasie — w tym np. usunięcie konta przez użytkownika, do którego ma prawo. Wymazanie z historii faktu, że konto zostało usunięte, to problem prawny, nie techniczny.

## Czego nie da się sprawdzić — i dlaczego

Naturalne pytanie: skoro pomyłka „stary plik do nowej wersji” jest realna, to niech `exported.txt` sam niesie numer wersji, a import odmawia, gdy się nie zgadza.

Problem: **nie ma skąd wziąć tego numeru na komputerze gracza.** Sprawdziliśmy to (25.08.2026):

- Pliki gry nie zawierają numeru „49.4”. Znane pola wersji w plikach `.dat` to wersja formatu pliku, niezmienne od lat.
- Launcher gry też go nie zna. Jego „jest aktualizacja” bierze się z porównania stempli poszczególnych plików na dysku ze stemplami na serwerze SSG. Wynik brzmi „te pliki się różnią”, nigdy „masz 49.3, jest 49.4”. Konfiguracja, którą launcher pobiera z serwera, ma pole z numerem wersji — ale to numer obrazu instalatora, to samo od ponad roku mimo dziesięciu aktualizacji.
- Gry to nie obchodzi. Numer „49.4” istnieje wyłącznie w ogłoszeniach SSG (release notes). Jest etykietą dla ludzi.

Wniosek: numer wersji zawsze będzie **etykietą przyklejoną przez człowieka**, nie właściwością pliku. Dlatego wersja w systemie jest checkpointem dla człowieka (punkt wyżej), a nie mechanizmem, który coś udowadnia.

Gdybyśmy kiedyś chcieli, żeby plik sam informował, z jakiego stanu gry powstał, to nie za pomocą numeru wersji, tylko przez odcisk zawartości plików gry policzony przy eksporcie (te same stemple, których używa launcher). Taki odcisk jest deterministyczny i nie zależy od niczyjej uwagi. Na dziś tego nie ma — jedna osoba z uprawnieniami admina wystarcza, żeby pomyłka była mało prawdopodobna.

## Skąd wiemy, że wyszła nowa wersja

Skoro nie z gry, to z ogłoszenia SSG. SSG publikuje każde „Update X Release Notes” równolegle na swoim forum i jako ogłoszenie na Steamie. Steam udostępnia to jako zwykłe API (JSON, bez logowania, z datami i pełną historią), więc to jest nasze źródło; forum zostaje jako zapas.

Docelowo TMS będzie sam sprawdzał to ogłoszenie i wysyłał adminowi maila „wyszło 49.5”. Sam mail nie rejestruje wersji ani nic nie importuje — rejestracja zostaje ręczna, z powodów opisanych wyżej. Mail tylko skraca czas między patchem a momentem, w którym admin się o nim dowie.

## Czym grozi opóźniony import — a czym nie

**Graczowi — niczym.** Dzięki `source_digest` tekst, którego angielski się zmienił, nie zostaje wgrany. Gracz widzi aktualny angielski, niezależnie od tego, czy admin coś zrobił.

**Tłumaczom — pracą do obejrzenia drugi raz.** Do czasu importu TMS nie wie, że wyszła nowa wersja, więc:

- tłumacz tłumaczy i zatwierdza teksty, których angielski w grze wygląda już inaczej;
- nowych tekstów nie ma w systemie, więc nikt ich nie tłumaczy;
- plik dla graczy jest pełen wierszy, które Patcher i tak odrzuci.

**Nic z tej pracy nie jest kasowane.** Po imporcie taki wiersz dostaje status „Do ponownego sprawdzenia”, polski tekst zostaje na miejscu, a obok niego pojawia się angielski, pod który był pisany. Ile z tej pracy naprawdę przepadło, zależy wyłącznie od tego, co zrobiło SSG:

- przecinek, literówka, dopisany na początku nick gracza — tłumaczenie jest nadal dobre, recenzent zatwierdza je bez jednej zmiany i wraca do gry;
- przepisane zdanie — trzeba je poprawić, ale startuje się z gotowego tekstu, nie z pustego pola.

Cena, którą płacimy zawsze, jest inna: dopóki ktoś tego wiersza nie zatwierdzi ponownie, wypada on z pliku dla graczy i gracz widzi angielski — nawet jeśli poszło o jeden przecinek. To świadomy koszt `source_digest`: system nie ma jak ocenić, czy zmiana angielskiego jest kosmetyczna. Od tej oceny jest człowiek. Szczegóły w [Mechanizmie diff](Mechanizm-diff).

Import to nie mechanizm bezpieczeństwa. Import to moment, w którym statusy w TMS znów odzwierciedlają rzeczywisty stan i tłumacze siadają do tego, co realnie się zmieniło. Właśnie dlatego statusy tłumaczeń są prawdziwe: nikt nie tłumaczy tego, co zostało zaktualizowane, bo po imporcie system to wie.

## Rzeczy opisane jako plan, nie jako stan obecny

Świadomie, żeby tester nie wziął ich za funkcję:

- watcher z mailem o nowej wersji (ticket #85, post-MVP) — oznaczony „docelowo”;
- odcisk zawartości plików gry w eksporcie (nie istnieje, nie ma ticketu) — oznaczony „gdybyśmy kiedyś chcieli”;
- ślad po użyciu checkboxa „Zezwól na masowe usuwanie” (nie istnieje) — oznaczony wprost w sekcji o progu 20%;
- zmiana kolejności argumentów przez tłumacza (rozbieżność wiki ↔ produkt) — oznaczona w sekcji o `args_order`.

## Mechanizm diff — osobny artykuł

Szczegóły samego porównania — tabela `Translations`, statusy tłumaczenia i to, co dzieje się z tekstem nowym, zmienionym, niezmienionym oraz usuniętym — opisuje osobny artykuł: **[Mechanizm diff](Mechanizm-diff)**. Szkic notatek, z którego powstał, jest w historii tej strony (rewizja z 26.08.2026, sprzed poprawki) — nie zostaje w treści, bo część zapisanych tam założeń nie zgadza się z tym, co produkt robi dzisiaj, a tester czyta tę stronę jak stan faktyczny.
