# Czym jest `exported.txt`

## Skrót

Nasze repozytorium zawiera dwie rzeczy:

- **TMS (Translation Management System)** — system, który tworzymy i testujemy: tu tłumaczymy i zatwierdzamy teksty.
- **Patcher** — osobny program na Windows. Potrafi odczytać pliki gry LOTRO, wyciągnąć z nich **wszystkie** teksty do jednego pliku tekstowego i później wgrać tłumaczenia z powrotem do gry.

Plik, który powstaje z takiego wyciągnięcia, nazywa się **`exported.txt`**.

## Po co istnieje eksport

`export` to jedna z funkcji Patchera. Wyciąga z prawdziwych plików gry wszystkie teksty, dokładnie tak, jak są tam zapisane.

SSG (firma utrzymująca LOTRO) trzyma teksty w swoich własnych archiwach binarnych — plikach `.dat`. Gra ma trzy takie pliki językowe: angielski, niemiecki i francuski.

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

W grze: `Ariteku has received Narsil`. Po polsku chcemy `Narsil trafia do gracza Ariteku` — najpierw przedmiot (argument 2 - Narsil), potem gracz (argument 1 - Ariteku). Tłumacz pisze:

```
<--DO_NOT_TOUCH!--> trafia do gracza <--DO_NOT_TOUCH!-->
```

i w `args_order` wpisuje `2-1`. Czytamy to tak: *pierwszy placeholder w moim tekście to oryginalny argument nr 2, drugi to argument nr 1*. Patcher przy wgrywaniu tłumaczenia przestawia argumenty w pliku gry według tej listy.

| Wartość | Znaczenie |
|---|---|
| `NULL` | tekst nie ma placeholderów |
| `1-2` | dwa argumenty, kolejność bez zmian (tak zapisuje eksport) |
| `2-1` | dwa argumenty, zamienione miejscami |
| `1-3-2` | trzy argumenty, dwa ostatnie zamienione |

Zasady: liczba pozycji = liczba placeholderów w tekście, każdy numer dokładnie raz, numeracja od 1. Cokolwiek innego = wiersz odrzucony.

## Kolumna 5 — `args_id`

Ta kolumna **nic nie robi**. Eksport wpisuje tu to samo co w `args_order`, a program tylko sprawdza, czy format jest poprawny. Zostawiamy ją bez zmian i nigdy nie edytujemy. (Zaplanowana do usunięcia z formatu — ticket #739.)

## Kolumna 6 — `approved` (zatwierdzone)

Flaga: `1` = tłumaczenie zatwierdzone, wolno wgrać do gry; `0` = niezatwierdzone, Patcher pomija taki wiersz.

Eksport z gry zawsze daje `1` (to oryginalny angielski, nie ma czego zatwierdzać). W TMS tłumaczenie dostaje `1` dopiero po przejściu review.

## Kolumna 7 — `source_digest` (odcisk tekstu źródłowego)

16 znaków (cyfry i litery a–f), np. `3f9a1c0e7b2d4a55`. To skrót („hash”) angielskiego tekstu, z którego powstało tłumaczenie. Ten sam angielski tekst zawsze daje ten sam skrót; zmiana jednej litery daje zupełnie inny.

**Po co:** SSG co jakiś czas wydaje update gry i część angielskich tekstów się zmienia (np. quest dostaje nowy opis). Nasze polskie tłumaczenie jest wtedy nieaktualne — opisuje coś, czego już w grze nie ma.

**Jak działa:** przy wgrywaniu tłumaczeń Patcher dla każdego wiersza liczy skrót tekstu, który **teraz** siedzi w plikach gry, i porównuje go z `source_digest` z wiersza.

- Zgadza się → angielski się nie zmienił → polski tekst zostaje wgrany.
- Różni się → SSG zmieniło ten tekst → polski **nie** jest wgrywany, gracz widzi angielski. Lepszy aktualny angielski niż nieaktualny polski.

Patcher pamięta też, co sam ostatnio wpisał do pliku gry (mały plik obok polish.txt), więc własny polski tekst z poprzedniego wgrania nie jest traktowany jak zmiana od SSG.

Tej kolumny nigdy nie edytujemy ręcznie — wylicza ją program.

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
5.  Patcher pobiera go z API TMS (adres endpointu odczytuje z dokumentu wejściowego API, nie ma go wpisanego na sztywno) i wstrzykuje polskie teksty do plików gry, nadpisując oryginał.

## Co musi być prawdą o `exported.txt`

- **Zawiera zawsze wszystkie teksty z gry** — bo LOTRO trzyma wszystkie teksty jednego języka w jednym pliku `.dat`. Jeśli ktoś ręcznie usunie z `exported.txt` choć jeden wiersz, plik nie nadaje się do użytku.
- **Reprezentuje teksty z jednej, konkretnej wersji gry.** Teoretycznie można by trzymać w archiwum na dysku google kolejne wersje (`exported-49.txt`, `exported-49_1.txt`, …), ale nie ma takiej potrzeby.

## Eksport to wąskie gardło projektu

Skoro eksport wymaga Windowsa z kartą graficzną, potrzebny jest prawdziwy komputer albo dobrze skonfigurowana maszyna wirtualna w chmurze.

- Własny komputer jest prawie darmowy, ale `exported.txt` z nowej wersji gry (np. 50.0.1) trafi do TMS dopiero wtedy, gdy admin ręcznie go wgra - co może potrwać.
- Automat (VM lub komputer chodzący 24/7) jest technicznie możliwy, ale to realny, stały koszt.

Ważne: nawet pełny automat przyspiesza tylko **dostarczenie nowego angielskiego** do TMS. Przetłumaczenie i zatwierdzenie zmienionych tekstów i tak zajmuje ludziom czas. Dlatego zawsze będzie okno, w którym gra ma już nowy angielski tekst, a my mamy stare polskie tłumaczenie. Automatyzacja tego problemu z AI nie jest odpowiednia i profesjonalna, ponieważ nie ma gwarancji że AI wpuściłby dobry kontekstowo tekst. Maximum automatyzacji to mogła by być propozycja od AI do zatwierdzenia przez tłumacza, co i tak nie rozwiązuje problemu.

To okno zabezpiecza `source_digest` (ostatnia kolumna). Przykład:

```
wersja 49.1 (stan przy tłumaczeniu)
123||321||We go to Mordor         → PL: Idziemy do Mordoru

wersja 49.2 (update od SSG)
123||321||We won't go to Mordor   → PL: Idziemy do Mordoru   ← polski tekst od teraz kłamie. Jeżeli to opis questa, zblokowałby komuś gameplay doszczętnie.
```

Skrót angielskiego tekstu w grze już nie zgadza się ze skrótem zapisanym przy tłumaczeniu, więc Patcher nie wgrywa polskiego wiersza. Gracz widzi prawdziwy, aktualny angielski, a nie nieaktualny polski. Gdy tłumacze zaktualizują ten tekst w TMS, nowy `polish.txt` dostanie nowy skrót i polski wróci. Wszystko dzięki braku zgodnosci `source_digest` po aktualizacji tekstu przez SSG.

## `exported.txt` nie wie, z której wersji gry pochodzi

Plik nie zawiera żadnej informacji o wersji gry. Mając dwa pliki `exported.txt` z różnych wersji, nie da się z nich samych wywnioskować, który jest nowszy. Odpowiedzialność za wiedzę „to jest eksport z 49.4” spoczywa na osobie, która go robi i importuje.

Przy jednym adminie to nie jest problem. Przy dwóch osobach albo przy nieuwadze da się wgrać eksport z 48.1 do wersji 48.2 — system tego nie zauważy, bo nie ma czego porównać. Więcej o tym niżej, w „Czego nie da się sprawdzić”.

## Po co w takim razie wersja gry przy imporcie

Technicznie import działa na treści: porównuje przychodzący plik z tym, co jest w bazie, i sam widzi, które teksty są nowe, zmienione, bez zmian, a które zniknęły. Do tego numer wersji nie jest potrzebny. Bezpieczeństwo gracza też od niego nie zależy — to robi `source_digest`.
Wersja gry robi dwie inne rzeczy:

1. **Daje wspólny język.** „Tłumaczenie pokrywa 49.4”, „ten tekst zniknął w 48.1 i wrócił w 49” — bez numeru mamy tylko daty importów, co działa tak samo, ale rozmawia się o tym o wiele gorzej. Porządek w głowie i w komunikacji z
testerami i graczami.
2. **Zmusza człowieka do zadania sobie pytania.** Bez wersji założenie „importowany plik jest z najnowszej gry” jest ukryte — nikt go nie wypowiada, więc nikt go nie sprawdza. Z wersją admin musi wybrać z listy, do której wersji
wgrywa. To moment, w którym ma szansę pomyśleć: „chwila, ten plik robiłem przed patchem”. System nadal nic nie sprawdza, ale wymusza sprawdzenie na człowieku.

Z punktu 2 wynika, dlaczego wersję rejestruje się ręcznie, a nie automatycznie. Ta sama osoba w tym samym momencie: widzi ogłoszenie o 48.2, wpisuje 48.2 i wie, że musi zrobić świeży eksport. Jedna osoba, jeden ciąg czynności. Automat
rejestrujący wersje sam rozerwałby ten ciąg: 48.2 pojawia się na liście, admin widzi „jest wersja do zrobienia” i wgrywa plik, który ma pod ręką.

## Wersje pominięte

Mamy działającą stronę na 49.1 z udanym importem — 49.1 jest przetworzona. Wychodzi 49.2, a godzinę później 49.3, i nikt nie zdążył zareagować. Robimy eksport z 49.3, rejestrujemy 49.3, importujemy — 49.3 staje się przetworzona, a
49.2 automatycznie staje się zastąpiona (`Superseded`).

Nawet gdyby ktoś miał `exported.txt` z 49.2, import do niej nie ma sensu i system go nie przyjmie. Nie da się grać w nieaktualne LOTRO, więc to, co było prawdą dla 49.2, nikogo już nie obchodzi. Interesuje nas wyłącznie tłumaczenie
dla wersji, w którą ludzie grają.

## Ponowny import do wersji przetworzonej

Jest możliwy — import przyjmuje każdą wersję poza zastąpioną. Powód: pomyłka. Ktoś wgrywa przez przypadek stary `exported.txt` (np. z 48, z własnego dysku) do wersji 49.4, która właśnie wyszła. Ponowny import poprawnego pliku do
tej samej wersji jest wtedy naprawą: diff zobaczy różnicę między starym a nowym angielskim i ustawi teksty tak, jak powinny być.

Co nie jest naprawione przez ponowny import: praca, którą ktoś w międzyczasie wykonał na fałszywych danych. Jeśli tłumacz zdążył przetłumaczyć teksty, które fałszywy import „przywrócił” z 48, to po poprawnym imporcie te teksty znów
znikną albo zostaną unieważnione — praca idzie do kosza. Nie ma tu innej odpowiedzi niż: zauważyć pomyłkę szybko.

Cofanie bazy do stanu sprzed importu (przywracanie z kopii) **nie jest** rozwiązaniem. Cofnęłoby wszystko, co zdarzyło się w międzyczasie — w tym np. usunięcie konta przez użytkownika, do którego ma prawo. Wymazanie z historii
faktu, że konto zostało usunięte, to problem prawny, nie techniczny.

## Czego nie da się sprawdzić — i dlaczego

Naturalne pytanie: skoro pomyłka „stary plik do nowej wersji” jest realna, to niech `exported.txt` sam niesie numer wersji, a import odmawia, gdy się nie zgadza.                                                                                                                                                                                                            Problem: **nie ma skąd wziąć tego numeru na komputerze gracza.** Sprawdziliśmy to (25.08.2026):

- Pliki gry nie zawierają numeru „49.4”. Znane pola wersji w plikach `.dat` to wersja formatu pliku, niezmienne od lat.
- Launcher gry też go nie zna. Jego „jest aktualizacja” bierze się z porównania stempli poszczególnych plików na dysku ze stemplami na serwerze SSG. Wynik brzmi „te pliki się różnią”, nigdy „masz 49.3, jest 49.4”. Konfiguracja,
którą launcher pobiera z serwera, ma pole z numerem wersji — ale to numer obrazu instalatora, to samo od ponad roku mimo dziesięciu aktualizacji.
- Gry to nie obchodzi. Numer „49.4” istnieje wyłącznie w ogłoszeniach SSG (release notes). Jest etykietą dla ludzi.

Wniosek: numer wersji zawsze będzie **etykietą przyklejoną przez człowieka**, nie właściwością pliku. Dlatego wersja w systemie jest checkpointem dla człowieka (punkt wyżej), a nie mechanizmem, który coś udowadnia.

Gdybyśmy kiedyś chcieli, żeby plik sam informował, z jakiego stanu gry powstał, to nie za pomocą numeru wersji, tylko przez odcisk zawartości plików gry policzony przy eksporcie (te same stemple, których używa launcher). Taki odcisk jest
deterministyczny i nie zależy od niczyjej uwagi. Na dziś tego nie ma — jedna osoba z uprawnieniami admina wystarcza, żeby pomyłka była mało prawdopodobna.

## Skąd wiemy, że wyszła nowa wersja

Skoro nie z gry, to z ogłoszenia SSG. SSG publikuje każde „Update X Release Notes” równolegle na swoim forum i jako ogłoszenie na Steamie. Steam udostępnia to jako zwykłe API (JSON, bez logowania, z datami i pełną historią), więc
to jest nasze źródło; forum zostaje jako zapas.

Docelowo TMS będzie sam sprawdzał to ogłoszenie i wysyłał adminowi maila „wyszło 49.5”. Sam mail nie rejestruje wersji ani nic nie importuje — rejestracja zostaje ręczna, z powodów opisanych wyżej. Mail tylko skraca czas między
patchem a momentem, w którym admin się o nim dowie.

## Czym grozi opóźniony import — a czym nie

**Graczowi — niczym.** Dzięki `source_digest` tekst, którego angielski się zmienił, nie zostaje wgrany. Gracz widzi aktualny angielski, niezależnie od tego, czy admin coś zrobił.

**Tłumaczom — zmarnowaną pracą.** Do czasu importu TMS nie wie, że wyszła nowa wersja, więc:

- tłumacz może dalej tłumaczyć i zatwierdzać teksty, których angielski już nie istnieje w tej postaci — praca do kosza;
- nowych tekstów nie ma w systemie, więc nikt ich nie tłumaczy;
- plik dla graczy jest pełen wierszy, które Patcher i tak odrzuci.

Import to nie mechanizm bezpieczeństwa. Import to moment, w którym statusy w TMS znów odzwierciedlają rzeczywisty stan i tłumacze siadają do tego, co realnie się zmieniło. Właśnie dlatego statusy tłumaczeń są prawdziwe: nikt nie tłumaczy tego, co
zostało zaktualizowane, bo po imporcie system to wie.

Dwie rzeczy, które napisałem jako plan, a nie jako stan obecny — świadomie: watcher z mailem (to #85, post-MVP) i odcisk zawartości w pliku (nie istnieje, nie ma ticketu). W artykule są oznaczone „docelowo” / „gdybyśmy kiedyś chcieli”, żeby
tester nie wziął ich za funkcję.


Importuje tylko admin. Więcej jak jedna osoba może wprowadzić zamieszanie w tym temacie, a najlepiej, lecz najdrożej, byłoby to zautowamatyzować. Bottleneck admina jest taki że patch może wyjść a admin tego nie zaimportuje. Automatyzacja by to naprawiła, a potencjalna dedykowana rola importera dla zaufanych użytkowników tylko połowicznie rozwiązuje problem, bo raczej tylko zmniejsza potencjalne okno niedostępności admina. Istnieje ticket na stworzenie powiadomienia mailowego dla administratora o wykryciu nowej wersji z steam api - tam SSG ogłasza publicznie nową wersję najwcześniej. Na dzień dzisiejszy stanem oczekiwanym jest że opieszałość administratora po prostu otwiera 1% szansy na to że SSG zaktualizowało tekst, który gracz w oknie wykryty update -> wgrany exported.txt by przetłumaczył, a on i tak jest do re-przetłumaczenia. 

Na czym faktycznie operuje import?
W bazie danych w ogóle nie zapisujemy importów. Like serio, wcale. Co najwyżej po logach dałoby się dojść że miał miejsce.
Załóżmy pustą bazę. Nowiutki postawiony pod prawdziwych użytkowników, czysty prod.
Mamy wersję 49.1 lotro. Używając patchera ekstrahujemy z gry teksty do pliku "exported.txt". Logujemy się na konto admina, tworzymy wersję gry (GameVersion) "49.1", przechodzimy do zakładki import, i podajemy plik exported i wskazujemy że jest to import wersji "49.1" (innej i tak nie mamy dostepnej w TMS).

Wszystkie teksty zostaną zaimportowane do bazy danych - a właściwie, każdy pojedyńczy tekst, zostanie osobno zapisany jako jedna "Translacja" (Translation w języku wszechobecnym), do bazy danych, do tabeli o nazwie "Translations". Oto jak wygląda ta tabela:
`Translations`
FileId|GossipId|TranslationSourceText|TranslationSourceArgsOrder|TranslationSourceArgsId|TranslatedText|PreviousSourceText|Status|IntroducedInVersion|LastSourceChangeInVersion|RemovedInVersion|CreatedAt|UpdatedAt|SubmittedById|ApprovedById
|--------------|

Jak widać, to informacje każdego wiersza które są zawarte w exported.txt. Po takim imporcie pola TranslatedText, PreviousSourceText, LastSourceChangeInVersion, RemovedInVersion, UpdatedAt, ApprovedById - wszystkie te wymienione są po prostu puste. 

Od tego momentu to co żyło w exported.txt, żyje w naszej bazie danych - i każdy z `Translation` - posiada status `Untranslated`.

Statusy tłumaczenia są następujące:

TranslationStatus
{
    Unset,
    Untranslated,
    Draft,
    Approved,
    NeedsReview
}

Załóżmy że zewnętrzny tłumacz przetłumaczy trzy opisy questów, i jedną nazwe broni. Cztery translacje będą miały status - Draft.

Admin (w przyszłości pewnie dedykowana rola zatwierdzającego tłumaczenia) - może kliknąć Approve. To zmieni status przetłumaczonej translacji z draft - na approved. 

Jak wiemy, patcher pobiera plik exported.txt w formie polish.txt - czyli pobiera tłumaczenia z bazy.
Do pliku polish.txt trafiają tłumaczenia TYLKO ze statusem Approved.

Zapobiega to trollom którzy zmienią tłumaczenia w systemie na "JP2". Bez takiego mechanizmu system mógłby mieć problemy. Osobną kwestią jest że wandalizm tłumaczeń na dzień dzisiejszy nie ma żadnej jawnej historii - jest już na to issue.

Załóżmy że lotro wydaje update. Hipotetycznie - I z niewiadomych przyczyn od teraz każdy tekst każdego questa rozpoczyna się teraz od nicku gracza. Lotro zmieniło właśnie jakieś 400 tysięcy tekstów. Jest to wersja gry 49.2. Nasz import tej wersji zauważy przez tzw "Mechanizm diff (inaczej - differ)", że 400k tekstów w naszej bazie danych jest nieaktualne.

Różne scenariusze:
Translation w bazie nie miał tłumaczenia polskiego. Jego status to był po prostu Untranslated. Nic się nie dzieje - nowy angielski nadpisuje stary angielski - a stary angielski trafia do kolumny `Previous Soruce Text` - tak by pokazać różnicę na gołe oko.

Translation w bazie miał status draft - czyli ktoś go realnie przetłumaczył. Skoro SSG nadpisało tekst bazowy angielski, te tłumaczenie należałoby usunąć, bo jest ono nieaktualne. ALE - jeżeli to opis questa, a SSG jedyne co robi to prefixuje teraz tekst nicknamem, to samo tłumaczenie w teorii jest poprawne i czymś złym byłoby je usuwać w cholere. To byłaby prosta droga do utraty użytkowników. System powinien pokazywać stary angielski, oraz draftowy polski - czyli przyjąć status NeedsReview, i pozwolić poprawić co trzeba, i dać do ponownej weryfikacji admina - czyli przywrócić status draftu. 

Nowy tekst dodany w nowym quest packu lotro - po prostu wlatuje do systemu jako untranslated.

Usunięty tekst w grze - imo powinien zostać zarchiwizowany w systemie. Jeżeli jakimś cudem to był fuckup ze strony SSG, i wróci on w kolejnej wersji gry, to byłoby cumbersome by go usuwać. Minimalnym stanem powinno być przynajmniej przejście usuniętego z exported.txt tekstu do statusu `NeedsReview`.

Admin po imporcie powinien widzieć ile było tłumaczeń w exported.txt, i jaki jest bilans dodanych, nadpisanych, i usuniętych `Translation` w systemie po tej operacji.

Jeżeli jakikolwiek tekst w "exported.txt" jest wadliwy, lub jakimś cudem coś tam poszło jakkolwiek nie tak, calutki import jest odrzucany. Nigdy nie dopuszczamy do stanu pośredniego - nawet jeżeli wadliwy jest ostatni tekst w exported.txt, i system poradzi sobie przy imporcie ze wszystkimi poprzednimi - transakcja bazodanowa nie zostaje zapisana i nic się nie dzieje. Zapewnia to brak syfu i przejrzystość procesu.

Wiem że istnieje bezpiecznik masowego usunięcia, nie mam jednak pojęcia dlaczego to powstało i co to ma zmienić.
Pusty plik zostanie odrzucony. Taki tylko z nagłówkiem również.

exported.txt z...jednym tekstem, technicznie symbolizowałby że SSG usunęło wszystkie teksty z gry, co jest kompletnie bez sensu. Na obecny stan rzeczy zapewne jest to wykonalny scenariusz. Nie mam pomysłu na ominięcie takiego problemu. W teorii można by założyć bezpieczny próg - przy 700k tekstów w jednym pliku, drop nawet 100k, jest mocno podejrzany, i powinien informować że może lepiej przeczytać release notes od ssg na steamie.

Za duży plik nie powinien mieć miejsca. Dopóki admin tym zarządza, to też byłoby bardzo podejrzane że jakikolwiek update lotro by wprowadził np. nowe 100k tekstów. Major updejty lotro z nowymi obszarami wychodzą co około pół roku. Istnieje jakiś próg, i nie jest raczej konieczne go nawet mocno weryfikować, o ile nie istnieje pole na atak endpointu importu z zewnątrz.

Każdy tekst który staje się - `NeedsReview` - traci pole akceptacji, i nie trafia do polish.txt. User nie widzi takiego tekstu dopóki nie powstanie aktualna zatwierdzona translacja dla danego tekstu dla najnowszej wersji lotro.
