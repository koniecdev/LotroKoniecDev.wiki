# Wersja gry

LOTRO jak każda gra ma swoją wersję. Numer to liczby rozdzielone kropkami — **od jednego do trzech członów**: `49`, `49.4`, `47.1.1`. Cztery człony lub więcej to niepoprawny numer wersji. Na czas pisania tego artykułu najnowsza wersja gry to **49.4**.

LOTRO **wymusza** na graczu najnowszą wersję gry - jest multiplayer - **nie da się** grać na starszej wersji.

Jeżeli ostatnia część jest zerem, jest omijana przez SSG (firmę rozwijającą LOTRO). `49.4.0` jest tym samym co `49.4`, a `49.0.0` jest tym samym co `49`. My robimy dokładnie to samo — zera z końca obcinamy automatycznie. Ale **tylko z końca**: zero w środku coś znaczy i zostaje, więc `47.0.1` zapisze się jako `47.0.1`.

Obecną wersję gry można wywnioskować po wpisach na oficjalnym forum lotro:

https://forums.lotro.com/index.php?forums/release-notes-and-known-issues.7/

Widać tam też jak dokładnie numerowane były poprzednie wersje.

<img width="310" height="237" alt="image" src="https://github.com/user-attachments/assets/37a29989-c70f-4dac-a2f2-4addefc566d0" />

## Jak wersja gry wygląda u nas

Każda wersja gry w naszym systemie to jeden wiersz w bazie. Wyobraźmy je sobie jako stos rubryk:

| id | numer wersji | status | data rejestracji |
|----|--------------|-------------|------------------|
| 03 | `49`         | Unprocessed | 29 maj 2026      |
| 02 | `48.1`       | Processed   | 02 maj 2026      |
| 01 | `48`         | Superseded  | 01 maj 2026      |

Każda wersja ma trzy rzeczy:

- **numer wersji** — ten z forum, np. `49.4.1`, `48.2`, `47`.
- **data rejestracji** — kiedy wersja trafiła do naszego systemu. Nic nie wykrywa jej samo: wpisuje ją ręcznie admin.
- **status** — jeden z trzech poniżej.

O kolejności wersji decyduje numer: **"starsza wersja" znaczy "z niższym numerem"**, a nie "wpisana wcześniej". `49.1` jest nowsza niż `49`, a `49` nowsza niż `48.2`. LOTRO wpuszcza na serwery tylko najnowszego klienta, więc numery gry idą tylko do przodu. Dlatego nie rejestrujemy wersji z numerem niższym niż już wpisane, a gdyby taka jednak trafiła do bazy, i tak wygrywa wyższy numer. Data rejestracji mówi tylko, kiedy admin wpisał wersję (decyzja właściciela z 2.12.2026, #1361).

## Trzy statusy

- **Unprocessed** — nieogarnięta. Wiemy, że taka wersja wyszła, ale nie wgraliśmy jeszcze dla niej tekstów z gry.
- **Processed** — mamy dla niej teksty i tłumaczenia są przeliczone. Takich wersji w bazie jest wiele, to cała nasza historia. Ta z najwyższym numerem to po prostu aktualna wersja gry.
- **Superseded** — pominięta. Nie zdążyliśmy jej ogarnąć, zanim wyszła nowsza, i to nowszą wzięliśmy na warsztat.

Wersja raz przetworzona już taka zostaje — `Processed` nigdy nie zmienia się w `Superseded`. Zrobionej roboty nie cofamy. Przejście `Processed` -> `Superseded` nie ma po prostu sensu, bo `Superseded` to dosłownie "skipnęliśmy wersje gry, bo i tak wyszła jeszcze nowsza zanim ją dotknęliśmy, więc mamy to gdzieś".

W przykładowej tabelce wyżej: `48` nam uciekła (wyszło `48.1`, zanim się za nią zabraliśmy), `48.1` obrobiliśmy, a `49` dopiero co wpisaliśmy i czeka. Jakby minute po zobaczeniu że wyszło `49` - by wyszło `49.1`, to `49` traci Status `Unprocessed`, staje się `Superseded`, a `49.1` staje się najnowszą wersją do sprawdzenia, czyli `Unprocessed`.

## Po co nam to

Koncept jest prosty: jak przetłumaczymy zdanie "we go to mordor" - "idziemy do mordoru" podczas aktualnej wersji lotro 48, to twórcy gry mogą wypuścić patch 48.1, i zastąpią oryginalny "we go to mordor" - na "we will go to mordor". Zmienia to całkowicie sens zdania. Jeżeli zostawilibyśmy poprzedni polski tekst, wprowadzilibyśmy gracza w błąd, bądź w sytuacje gdy tekst kłamał mu o tym co ma zrobić, co zabija sens projektu.

Dlatego unieważniamy tłumaczenia dla nowych wersji gry, jeżeli tekst źródłowy angielski się zmienił (spokojnie, mamy to zautomatyzowane, do przeczytania w artykule [Mechanizm diff](Mechanizm-diff)).

## Co to znaczy w praktyce

Kilka rzeczy, na które można się nadziać:

- Numer wersji jest unikalny. Wpisanie drugi raz tego samego numeru to błąd, niezależnie od statusu tamtego wpisu.
- Wersję dodaje tylko admin.
- Wersji ze statusem `Processed` nie da się usunąć.
- Wersje `Unprocessed` i `Superseded` można usunąć.
- Numer wersji może mieć maksymalnie 11 znaków, licząc kropki (np. `123.456.789`).
- Zera z przodu też są wycinane: wpisane `047` zapisze się jako `47`.
## `exported.txt` nie wie, z której wersji gry pochodzi

Plik nie zawiera żadnej informacji o wersji gry. Mając dwa pliki `exported.txt` z różnych wersji, nie da się z nich samych wywnioskować, który jest nowszy. Odpowiedzialność za wiedzę „to jest eksport z 49.4” spoczywa na osobie, która go robi i importuje.

Przy jednym adminie to nie jest problem. Przy dwóch osobach albo przy nieuwadze da się wgrać eksport z 48.1 do wersji 48.2 — system tego nie zauważy, bo nie ma czego porównać. Więcej o tym niżej, w „Czego nie da się sprawdzić”.

## Po co wersja gry przy imporcie

Technicznie porównanie działa na treści: import zestawia przychodzący plik z tym, co jest w bazie, i sam widzi, które teksty są nowe, zmienione, bez zmian, a które zniknęły. Do samego porównania numer wersji nie jest potrzebny. Bezpieczeństwo gracza też od niego nie zależy — to robi `source_digest`.

Wersja gry robi trzy inne rzeczy:

1. **Daje wspólny język.** „Tłumaczenie pokrywa 49.4”, „ten tekst zniknął w 48.1 i wrócił w 49” — bez numeru mamy tylko daty importów, co działa tak samo, ale rozmawia się o tym o wiele gorzej. Porządek w głowie i w komunikacji z graczami.
2. **Zmusza człowieka do zadania sobie pytania.** Bez wersji założenie „importowany plik jest z najnowszej gry” jest ukryte — nikt go nie wypowiada, więc nikt go nie sprawdza. Z wersją admin musi wybrać z listy, do której wersji wgrywa. To moment, w którym ma szansę pomyśleć: „chwila, ten plik robiłem przed patchem”. System nadal nic nie sprawdza, ale wymusza sprawdzenie na człowieku.
3. **Zapisuje się przy każdym tekście.** Każdy wiersz w bazie nosi wersję, w której się pojawił, w której ostatni raz zmienił mu się angielski i w której zniknął z gry. Z tego robi się zdanie „ten tekst zniknął w 48.1”.

Jedyna twarda blokada, jaką numer wersji daje, to odmowa importu do wersji **zastąpionej** (`Superseded`) — czyli takiej, którą świadomie przeskoczyliśmy. Wszystko inne jest checkpointem dla człowieka, nie dowodem.

Z punktu 2 wynika, dlaczego wersję rejestruje się ręcznie, a nie automatycznie. Ta sama osoba w tym samym momencie widzi ogłoszenie o 48.2, wpisuje 48.2 i wie, że musi zrobić świeży eksport. Jedna osoba, jeden ciąg czynności. Automat rejestrujący wersje sam rozerwałby ten ciąg: 48.2 pojawia się na liście, admin widzi „jest wersja do zrobienia” i wgrywa plik, który ma pod ręką.

## Wersje pominięte przy imporcie

Mamy działającą stronę na 49.1 z udanym importem — 49.1 jest przetworzona. Wychodzi 49.2, a godzinę później 49.3, i nikt nie zdążył zareagować. Robimy eksport z 49.3, rejestrujemy 49.3, importujemy — 49.3 staje się przetworzona, a 49.2 automatycznie staje się zastąpiona (`Superseded`). Panel importu mówi o tym wprost, w uwagach: „tyle a tyle starszych nieprzetworzonych wersji oznaczono jako zastąpione”.

Zastępowane są wyłącznie wersje **nieprzetworzone i zarejestrowane wcześniej** niż ta właśnie importowana.

Nawet gdyby ktoś miał `exported.txt` z 49.2, import do niej nie ma sensu i system go nie przyjmie. Nie da się grać w nieaktualne LOTRO, więc to, co było prawdą dla 49.2, nikogo już nie obchodzi. Interesuje nas wyłącznie tłumaczenie dla wersji, w którą ludzie grają.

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

## Powiązane artykuły

- **[Czym jest exported.txt](Import-eksportu-z-gry-(exported.txt))** — plik z tekstami gry i znaczenie jego kolumn.
- **[Import exported.txt do TMS](Import-do-TMS)** — co import sprawdza i kiedy odrzuca cały plik.
- **[Mechanizm diff](Mechanizm-diff)** — los pojedynczego tekstu po imporcie.
- **[Opóźniony import](Opóźniony-import)** — co kosztuje zwłoka między patchem SSG a wgraniem pliku.
