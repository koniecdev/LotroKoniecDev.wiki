# Import `exported.txt` do TMS

Co się dzieje po stronie TMS, gdy admin wgrywa plik: kto ma do tego prawo, co system sprawdza, kiedy odrzuca całość i co widać po udanym imporcie. Sam plik i znaczenie jego kolumn opisuje [Czym jest exported.txt](Import-eksportu-z-gry-(exported.txt)); to, co porównanie robi z pojedynczym tekstem — [Mechanizm diff](Mechanizm-diff).

## Kto importuje

Tylko admin. Import jest za nim zamknięty na poziomie API, nie tylko ukryty w interfejsie: komuś bez tych uprawnień panel importu na stronie „Import / Eksport” w ogóle się nie pokazuje.

To świadome zawężenie. Im więcej osób ma prawo importu, tym większa szansa, że ktoś wgra plik, którego sam nie zrobił, do wersji, której nie sprawdził — a system tego nie wyłapie (patrz „Czego nie da się sprawdzić” w [Wersji gry](Wersja-gry-‐-GameVersion)).

Kosztem jest wąskie gardło: patch wychodzi, a admin akurat nie zagląda tu przez tydzień. Trzy możliwe kierunki:

- **pełna automatyzacja eksportu i importu** — najlepsza i najdroższa, bo oznacza stale działającą maszynę z Windowsem;
- **dedykowana rola „importera”** dla zaufanych osób — rozwiązuje sprawę tylko połowicznie: skraca okno niedostępności, ale mnoży ryzyko pomyłki opisane wyżej;
- **mail o nowej wersji** (ticket #85) — nie skraca samej roboty, tylko czas, po którym admin się o patchu dowie.

Skutek opieszałości jest policzony w osobnym artykule [Opóźniony import](Opóźniony-import): gracz nie traci nic, a tłumacz nie traci nic bezpowrotnie — jego tekst czeka po imporcie na spojrzenie recenzenta, czasem na jedno kliknięcie.

Ile to trwa: import pełnego katalogu idzie w minuty, nie w sekundy — plik ma ok. 790 tys. wierszy i jest czytany dwa razy. Strona długo wtedy nie odpowiada. To nie jest zawieszenie i nie ma sensu klikać drugi raz.

Są dwa ograniczenia (decyzja właściciela z 22.12.2026, [#1120](https://github.com/koniecdev/LotroKoniecDev/issues/1120): zostają, bo import robi jedna osoba kilka razy w roku):

- **Strona czeka na wynik importu najwyżej 5 minut.** Potem pokazuje błąd.
- **Na wolnym łączu wysyłanie pliku może Cię wylogować.** Plik ma ok. 80 MB i przy wysyłaniu wolniejszym niż ok. 11 Mbit/s logowanie może wygasnąć w trakcie. Zaloguj się wtedy jeszcze raz.

W obu przypadkach sprawdź najpierw przy wersji gry, czy import się nie zapisał. Jeśli nie, wgraj plik jeszcze raz.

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
| W tym echo patcha | podzbiór „bez zmian”: wiersze, których źródłem był nasz własny polski tekst (patrz [sekcja o echu](Import-eksportu-z-gry-(exported.txt)#eksport-z-gry-w-której-siedzi-już-nasze-tłumaczenie-echo)) |

Uwagi pod spodem informują m.in. o przywróconych wierszach (SSG oddało tekst, który wcześniej zniknął) i o wersjach gry, które ten import oznaczył jako zastąpione.

Czego tam nie ma: liczby wszystkich wierszy w pliku. Sumę można złożyć z „dodane + zmieniony angielski + bez zmian + przywrócone”, ale osobnego licznika „tyle było w `exported.txt`” panel nie pokazuje.

## Czy import od razu zmienia plik dla graczy

Tak, bez niczyjego zatwierdzania. Po udanym imporcie system przelicza gotowy `polish.txt` w tle — kilka sekund po zapisaniu transakcji, a kilka zmian pod rząd łączy się w jedno przeliczenie.

Co się w tym pliku zmienia: wypadają wiersze unieważnione (nowy angielski → status „do ponownego sprawdzenia”) i te usunięte z gry, wracają te, które SSG przywróciło. Nowych tłumaczeń nie przybywa — do pliku trafiają wyłącznie wiersze **zatwierdzone**.

Zatwierdzanie jest w tym miejscu jedyną barierą przed wandalizmem: bez niego wystarczyłby jeden troll wpisujący bzdury, żeby trafiły prosto do gry. Czego przy tym brakuje — system nie prowadzi jawnej historii zmian tłumaczenia, więc po takim incydencie nie ma jak pokazać, kto co zmienił, ani cofnąć tego jednym ruchem (historia zmian jest w drodze: ticket #50, spec 0014).

To jest decyzja, a nie efekt uboczny implementacji: plik dla graczy jest budowany z góry i przeliczany po zatwierdzeniu tłumaczenia, po edycji zatwierdzonego wiersza i po przetworzeniu wersji gry (ustalenie właściciela z 11.06.2026). Endpoint pobierania nigdy nie generuje pliku na żądanie — oddaje gotowy plik i jego ETag, żeby setki Patcherów nie liczyły w kółko tego samego.

> **Zmiana z #1384 (od v0.8.0, 30.11.2026).** Edycja zatwierdzonego wiersza nie przelicza już pliku. Każdy zapis tłumacza jest propozycją, a do `polish.txt` dalej trafia ostatni zatwierdzony tekst. Plik przelicza się dopiero wtedy, gdy recenzent albo admin zatwierdzi nową propozycję (spec 0014, opis w [Mechanizm diff](Mechanizm-diff)).

> **Uzupełnienie z #1728.** Po każdym starcie serwera (czyli po każdym wdrożeniu) system przelicza też plik, który już jest zapisany, żeby nowa wersja systemu nie czekała z nowym formatem pliku do najbliższego zatwierdzenia. Wiersze w pliku zostają te same, nadal wyłącznie zatwierdzone teksty, a gdy od ostatniego przeliczenia nic się nie zmieniło, plik i jego ETag są dokładnie takie same. Na żądanie plik dalej nigdy nie powstaje.

## Ponowny import do wersji przetworzonej

Jest możliwy — import przyjmuje każdą wersję poza zastąpioną. Powód: pomyłka. Ktoś wgrywa przez przypadek stary `exported.txt` (np. z 48, z własnego dysku) do wersji 49.4, która właśnie wyszła. Ponowny import poprawnego pliku do tej samej wersji jest wtedy naprawą: porównanie zobaczy różnicę między starym a nowym angielskim i ustawi teksty tak, jak powinny być.

Drugi import nie „dokłada”. To nie jest doładowanie brakujących wierszy do poprzedniego — za każdym razem liczy się cały plik naraz i to on wyznacza stan: czego w nim nie ma, tego nie ma w grze.

Czego ponowny import nie naprawia: pracy, którą ktoś w międzyczasie wykonał na fałszywych danych. Skasowana nie zostanie — po poprawnym imporcie takie tłumaczenia albo trafią do „Do ponownego sprawdzenia” (bo angielski wraca do prawdziwej postaci), albo znikną razem z tekstami, których w grze nie ma i które fałszywy import na chwilę wskrzesił. Tak czy inaczej ktoś tłumaczył pod angielski, którego w grze nie było, i trzeba to obejrzeć jeszcze raz. Nie ma tu innej odpowiedzi niż: zauważyć pomyłkę szybko.

Cofanie bazy do stanu sprzed importu (przywracanie z kopii) **nie jest** rozwiązaniem. Cofnęłoby wszystko, co zdarzyło się w międzyczasie — w tym np. usunięcie konta przez użytkownika, do którego ma prawo. Wymazanie z historii faktu, że konto zostało usunięte, to problem prawny, nie techniczny.

## Powiązane artykuły

- **[Czym jest exported.txt](Import-eksportu-z-gry-(exported.txt))** — format wiersza i znaczenie każdej kolumny.
- **[Mechanizm diff](Mechanizm-diff)** — los pojedynczego tekstu: nowego, zmienionego, usuniętego, przywróconego.
- **[Wersja gry — GameVersion](Wersja-gry-‐-GameVersion)** — statusy wersji, wersje pominięte i czego przy imporcie nie da się sprawdzić.
- **[Opóźniony import](Opóźniony-import)** — co kosztuje zwłoka między patchem SSG a wgraniem pliku.
