# Czym jest `exported.txt`

Ten artykuł opisuje **sam plik**: po co powstaje i co znaczy każda jego kolumna. Co się z nim dzieje po wgraniu do TMS, opisują [Import exported.txt do TMS](Import-do-TMS) i [Mechanizm diff](Mechanizm-diff).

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

> **Stan produktu na 23.11.2026:** w TMS nie ma jeszcze pola do zmiany kolejności argumentów. Tłumacz wpisuje wyłącznie polski tekst, a `args_order` w `polish.txt` jest zawsze przepisane z eksportu, więc dziś nie da się tego zrobić ze strony.
>
> **Decyzja właściciela z 23.11.2026:** tłumacz ma móc zmieniać kolejność. W edytorze pod polskim tekstem z co najmniej dwoma placeholderami będzie lista przy każdym z nich („Znacznik 1 = argument nr …”). Ticket #1532; czeka na test w grze (#1433) i dwie poprawki Patchera (#1409, #1525).

## Kolumna 5 — `args_id`

Ta kolumna niczym nie steruje przy wgrywaniu. Eksport wpisuje tu to samo co w `args_order`, a program tylko sprawdza, czy format jest poprawny. Wchodzi za to do skrótu z kolumny 7 (skrót liczy się z tekstu i **obu** kolumn argumentów), więc ręczna zmiana tej kolumny psuje skrót i wywala import. Zostawiamy ją bez zmian i nigdy nie edytujemy. (Zaplanowana do usunięcia z formatu — ticket #739.)

## Kolumna 6 — `approved` (zatwierdzone)

Flaga: `1` = tłumaczenie zatwierdzone, wolno wgrać do gry; `0` = niezatwierdzone, Patcher pomija taki wiersz.

Eksport z gry zawsze daje `1` (to oryginalny angielski, nie ma czego zatwierdzać). W TMS tłumaczenie dostaje `1` dopiero po przejściu review. W drugą stronę ta kolumna nic nie znaczy: przy imporcie `exported.txt` jest ignorowana i żadnych statusów w bazie nie ustawia. Może w niej stać tylko `0` albo `1`: każda inna wartość oznacza uszkodzoną linię, więc import odrzuca cały plik i podaje numer tej linii (nowa reguła, wchodzi z #1857).

## Kolumna 7 — `source_digest` (odcisk tekstu źródłowego)

16 znaków (cyfry i litery a–f), np. `3f9a1c0e7b2d4a55`. To skrót („hash”) tekstu źródłowego, z którego powstało tłumaczenie — liczony z treści oraz obu kolumn argumentów. Ten sam tekst zawsze daje ten sam skrót; zmiana jednej litery daje zupełnie inny.

**Po co:** SSG co jakiś czas wydaje update gry i część angielskich tekstów się zmienia (np. quest dostaje nowy opis). Nasze polskie tłumaczenie jest wtedy nieaktualne — opisuje coś, czego już w grze nie ma.

**Jak działa:** przy wgrywaniu tłumaczeń Patcher dla każdego wiersza liczy skrót tekstu, który **teraz** siedzi w plikach gry, i porównuje go z `source_digest` z wiersza.

- Zgadza się → angielski się nie zmienił → polski tekst zostaje wgrany.
- Różni się → SSG zmieniło ten tekst → polski **nie** jest wgrywany, gracz widzi angielski. Lepszy aktualny angielski niż nieaktualny polski.

Patcher pamięta też, co sam ostatnio wpisał do pliku gry (mały plik obok `polish.txt`), więc własny polski tekst z poprzedniego wgrania nie jest traktowany jak zmiana od SSG. Gdy tej pamięci brakuje (inna kopia Patchera, nowy folder, przeniesiona gra), Patcher rozpoznaje swój starszy tekst po odciskach starszych zatwierdzonych tekstów, które serwer wysyła w pliku razem z tłumaczeniem (#1728).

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

## Powiązane artykuły

- **[Import exported.txt do TMS](Import-do-TMS)** — kto importuje, co import sprawdza, kiedy odrzuca cały plik i co widać po udanym imporcie.
- **[Mechanizm diff](Mechanizm-diff)** — co porównanie robi z pojedynczym tekstem: los tekstu nowego, zmienionego, usuniętego i przywróconego.
- **[Wersja gry — GameVersion](Wersja-gry-‐-GameVersion)** — numeracja wersji, statusy i po co wersja jest wybierana przy imporcie.
- **[Opóźniony import](Opóźniony-import)** — dlaczego eksport jest wąskim gardłem i co realnie kosztuje zwłoka.

## Co jest planem, a nie stanem obecnym

Zbiorczo dla całej dokumentacji importu — świadomie, żeby czytelnik nie wziął tego za funkcję:

- watcher z mailem o nowej wersji (ticket #85, post-MVP) — oznaczony „docelowo” w [Wersji gry](Wersja-gry-‐-GameVersion);
- odcisk zawartości plików gry w eksporcie (nie istnieje, nie ma ticketu) — oznaczony „gdybyśmy kiedyś chcieli” w [Wersji gry](Wersja-gry-‐-GameVersion);
- ślad po użyciu checkboxa „Zezwól na masowe usuwanie” (nie istnieje) — oznaczony wprost w sekcji o progu 20% w [Imporcie do TMS](Import-do-TMS);
- zmiana kolejności argumentów przez tłumacza (decyzja właściciela z 23.11.2026: będzie, ticket #1532) — oznaczona wyżej, w sekcji o `args_order`.

Szkic notatek, z którego powstał [Mechanizm diff](Mechanizm-diff), jest w historii tej strony (rewizja z 26.08.2026, sprzed poprawki) — nie zostaje w treści, bo część zapisanych tam założeń nie zgadza się z tym, co produkt robi dzisiaj, a czytelnik czyta tę stronę jak stan faktyczny.
