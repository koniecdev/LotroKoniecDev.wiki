# Mechanizm diff

Co system robi z tekstami w momencie importu: porównuje wgrany `exported.txt` z tym, co ma w bazie, i każdemu tekstowi przypisuje jeden z kilku losów. Sam plik opisuje [Czym jest exported.txt](Import-eksportu-z-gry-(exported.txt)), a to, kiedy import w ogóle się nie uda — [Import exported.txt do TMS](Import-do-TMS).

## Gdzie mieszkają teksty

Po imporcie każdy pojedynczy tekst z gry jest jednym wierszem w tabeli `Translations`. Nie ma osobnego wpisu na wersję gry — jest **jeden wiersz na tekst**, który zmienia się w czasie.

| Kolumna | Co trzyma |
|---|---|
| `FileId` + `GossipId` | klucz tekstu w grze; nigdy się nie zmienia |
| `SourceText` | aktualny angielski, prosto z ostatniego importu |
| `ArgsOrder`, `ArgsId` | kolumny argumentów z eksportu |
| `TranslatedText` | polskie tłumaczenie, jeśli już powstało |
| `PreviousSourceText` | poprzedni angielski — wypełniany tylko wtedy, gdy jest co porównywać (patrz niżej) |
| `Status` | jeden z pięciu statusów |
| `IntroducedInVersion` | wersja gry, w której ten tekst pojawił się u nas pierwszy raz |
| `LastSourceChangeInVersion` | wersja gry, w której SSG ostatnio zmieniło mu angielski |
| `RemovedInVersion` | wersja gry, w której tekst zniknął z gry; puste = tekst jest w grze |
| `SubmittedById`, `ApprovedById` | kto wpisał tłumaczenie i kto je zatwierdził |
| `CreatedAt`, `UpdatedAt` | kiedy wiersz powstał i kiedy ostatnio się zmienił |

Po pierwszym imporcie na czystą bazę wypełnione są tylko: klucz, angielski, kolumny argumentów, `IntroducedInVersion` i daty. Reszta jest pusta, a każdy wiersz ma status `Nieprzetłumaczone`.

## Pięć statusów

| Status w bazie | Etykieta na stronie | Znaczenie |
|---|---|---|
| `Untranslated` | Nieprzetłumaczone | jest angielski, nie ma polskiego |
| `Draft` | Wersja robocza | ktoś wpisał polski, nikt tego jeszcze nie zatwierdził |
| `Approved` | Zatwierdzone | polski przeszedł review |
| `NeedsReview` | Do ponownego sprawdzenia | polski istnieje, ale angielski pod spodem się zmienił |
| `NothingToTranslate` | Nie do tłumaczenia | w angielskim nie ma nic do przetłumaczenia, a polskiego nie ma (patrz niżej) |

**Do `polish.txt` trafiają wyłącznie wiersze `Zatwierdzone`, które nie zniknęły z gry.** To jedyna bariera przed wandalizmem: bez niej wystarczyłby jeden troll wpisujący bzdury, żeby poszły prosto do gry. Czego przy tym brakuje — dziś nie ma jawnej historii zmian tłumaczenia, więc po takim incydencie nie da się pokazać, kto co zmienił, ani cofnąć tego jednym ruchem. Historia i przywracanie wcześniejszej wersji są w drodze (#50).

> **Nowa etykieta, wchodzi z #1384 (jeszcze nie działa na produkcji).** Wiersz `Zatwierdzone`, który ma nowszą propozycję czekającą na zatwierdzenie, dostaje na liście etykietę **Poprawka czeka** i ma swój filtr. To nie jest nowy status: wiersz zostaje `Zatwierdzone`, a do `polish.txt` dalej trafia jego ostatni zatwierdzony tekst (ustalenie właściciela z 28.11.2026).

> **Wyjątek, wchodzi z #1388 (jeszcze nie działa na produkcji).** Tuż po wdrożeniu #1384 poprzednia wersja aplikacji może jeszcze przez chwilę zapisywać zmiany. Jeśli w tym czasie wiersz wypadnie z `polish.txt` (np. tłumacz zapisze poprawkę według starej reguły), a w propozycjach ma już zatwierdzony tekst, to po naprawie takich wierszy (#1388) dostanie status **Do ponownego sprawdzenia**, nawet jeśli angielski się nie zmienił. System nie wie już wtedy, pod który angielski ten tekst zatwierdzono, a automatyczne zatwierdzenie mogłoby wpuścić do gry polski napisany pod starszy angielski. Taki wiersz zostaje poza `polish.txt`, dopóki ktoś nie kliknie „Zatwierdź”, jak każdy inny tekst do ponownego sprawdzenia (spec 0014, „The deploy-window exception to the status rules”).

### Wiersze bez niczego do tłumaczenia

> **Nowa reguła, wchodzi z #1421 i #1422 (jeszcze nie działa na produkcji).**

Część tekstów gry nie ma w sobie nic do przełożenia na polski. Są puste, mają same kropki albo sam znak nowej linii, albo są notatkami, które twórcy gry zostawili dla siebie (`DNT`, `TBD`). Bez osobnego statusu wiszą na liście jako praca do zrobienia i zaniżają postęp. W listopadzie 2026 było ich około 57 tysięcy, czyli 7% wszystkich tekstów.

- Status **Nie do tłumaczenia** nadaje import, sam, wierszowi bez polskiego. Dzieje się tak, kiedy po usunięciu placeholderów `<--DO_NOT_TOUCH!-->` i znaczników gramatycznych (na przykład `[ps]`) nie zostaje żadna litera, albo kiedy angielski jest na stałej liście notatek twórców gry: zaczyna się od słowa `DNT`, jest dokładnie `TBD` albo dokładnie `This is your objective description.`.
- Wiersz z polskim nigdy nie dostaje tego statusu od reguły. Nic nie zastępuje tekstu, który napisał człowiek.
- Admin może ten status nadać albo zdjąć ręcznie, tylko na wierszu bez polskiego. Zmiana trafia do historii wiersza.
- Takiego wiersza nie ma na liście tłumaczy (filtr statusu dalej go pokazuje), nie liczy się do żadnego licznika postępu i nie trafia do `polish.txt`. Tłumacz nie może wpisać do niego polskiego. Jeśli tekst jednak trzeba przetłumaczyć, admin najpierw zdejmuje status.
- Gdy gra zmieni angielski takiego wiersza, reguła sprawdza nowy tekst od nowa. Ręczna decyzja admina dotyczyła starego tekstu i nie przechodzi na nowy.

## Co się dzieje z tekstem przy imporcie

Porównanie idzie po kluczu `FileId` + `GossipId`, a treść porównuje się skrótami, nie znak po znaku.

### Tekst nowy (klucza nie było w bazie)

Wpada jako `Nieprzetłumaczone` ze stemplem `IntroducedInVersion`. Tak wygląda nowy quest pack. Tekst, w którym nie ma nic do przetłumaczenia, wpada jako `Nie do tłumaczenia` (#1421).

### Tekst bez zmian

Nic się nie dzieje. To jest normalny los zdecydowanej większości wierszy przy każdym patchu.

### Tekst, którego angielski się zmienił

Angielski w bazie zostaje nadpisany nowym i dostaje stempel `LastSourceChangeInVersion`. Co dalej — zależy od tego, czy było już polskie tłumaczenie:

- **Był `Nieprzetłumaczone`** — tylko podmiana angielskiego. `PreviousSourceText` zostaje pusty, bo nie ma czego z czym porównywać. Jeśli w nowym angielskim nie ma nic do przetłumaczenia, wiersz dostaje `Nie do tłumaczenia` (#1421).
- **Był `Nie do tłumaczenia`** — reguła sprawdza nowy angielski od nowa: wiersz zostaje przy tym statusie albo wraca do `Nieprzetłumaczone` (#1421).
- **Był `Wersja robocza` albo `Zatwierdzone`** — status leci na `Do ponownego sprawdzenia`, a stary angielski ląduje w `PreviousSourceText`. Tłumaczenia **nie kasujemy**: bardzo często nadal jest w większości dobre (SSG dopisało jedno zdanie albo przestawiło szyk) i wyrzucenie go byłoby marnowaniem cudzej pracy.
- **Był już `Do ponownego sprawdzenia`** — status zostaje, a `PreviousSourceText` **nie** jest nadpisywany. Celowo: tłumacz ma dalej widzieć ten angielski, pod który pisał swój tekst, a nie wersję pośrednią, której nigdy nie widział.

**Zmiana jest zerojedynkowa.** Porównujemy skróty, więc jeden przecinek waży tyle samo co przepisany akapit: wiersz idzie do „Do ponownego sprawdzenia” i **wypada z `polish.txt`, dopóki ktoś go ponownie nie zatwierdzi**. System nie ma jak ocenić, czy zmiana jest kosmetyczna — od tego jest recenzent, który w takim wypadku klika „Zatwierdź” bez żadnej edycji i tłumaczenie wraca do gry tego samego dnia. Nic nie jest kasowane, ale nic też nie wraca samo.

### Tekst, który zniknął z gry

Dostaje `RemovedInVersion` i tyle. **Status zostaje nietknięty, wiersz nie jest kasowany.** Znika za to z listy tłumaczeń, ze statystyk postępu i z `polish.txt`.

To jest właśnie archiwum: jeżeli SSG odda ten tekst w kolejnej wersji, wraca ze swoim starym statusem — łącznie z `Zatwierdzone`, więc tłumaczenie od razu wraca do gry, bez niczyjej pracy.

### Tekst, który wrócił

- **Wrócił z tym samym angielskim** — `RemovedInVersion` się czyści, status zostaje taki, jaki był. Panel importu liczy takie wiersze w uwagach.
- **Wrócił ze zmienionym angielskim** — obsługiwany jak zwykła zmiana angielskiego, z regułami wyżej.

### Tekst, którego „angielskim” jest nasz polski (echo)

Piąty przypadek, wynikający z tego, że admin eksportuje z własnej, spatchowanej gry. Liczy się jak **bez zmian**. Opisany na stronie [Czym jest exported.txt](Import-eksportu-z-gry-(exported.txt)#eksport-z-gry-w-której-siedzi-już-nasze-tłumaczenie-echo).

## Co z tego widzi tłumacz

Nic go nie powiadamia — ani mail, ani komunikat po zalogowaniu. Zmiana jest widoczna w danych:

- tekst dostaje czerwoną plakietkę **Do ponownego sprawdzenia** na liście tłumaczeń (można po niej filtrować);
- w edytorze pojawia się dodatkowy panel **„Poprzednia wersja angielska (do porównania)”**, czyli dokładnie ten angielski, pod który powstał obecny polski tekst;
- teksty usunięte z gry po prostu znikają z listy i z licznika postępu.

> **Nowa reguła, wchodzi z #1384 (jeszcze nie działa na produkcji).** Zapis tłumacza nie zmienia tego, co dostają gracze. Każdy zapis to propozycja, która czeka na recenzenta albo admina. Do `polish.txt` dalej trafia ostatni zatwierdzony tekst, dopóki ktoś nie zatwierdzi nowej propozycji. Nowy zapis zastępuje propozycję, która jeszcze czeka, a stara zostaje w historii jako „zastąpiona”.
>
> Zapis nie zdejmuje też statusu **Do ponownego sprawdzenia**, więc panel „Poprzednia wersja angielska” trzyma angielski z pierwszego unieważnienia, dopóki ktoś nie zatwierdzi wiersza. Przykład: polski powstał pod angielski A, aktualizacja zmienia angielski na B, tłumacz zapisuje nowy polski pod B, a kolejna aktualizacja zmienia angielski na C. Panel dalej pokazuje A, nie B. Decyzja właściciela z 29.11.2026 w #1384: tak zostaje, bo dokładny panel wymagałby zapamiętania angielskiego przy każdej propozycji.
>
> Do czasu wdrożenia #1384 działa stara reguła: kiedy tłumacz zapisze poprawkę, wiersz wraca do statusu **Wersja robocza** — niezależnie od tego, z czego startował — i wypada z `polish.txt`, dopóki ktoś go znowu nie zatwierdzi.

Zatwierdzenie kasuje `PreviousSourceText`, bo od tego momentu nie ma już starego angielskiego do porównywania.

## Zatwierdzanie tekstu „Do ponownego sprawdzenia”

Recenzent może zatwierdzić taki wiersz **bez żadnej edycji**. To świadoma ścieżka: „przeczytałem nowy angielski, stare tłumaczenie nadal pasuje”. Tak działa scenariusz, w którym SSG tylko dopisało przed tekstem nick gracza.

Gdy wejdzie reguła, że nikt nie zatwierdza własnego tekstu (#1368), ten przypadek będzie z niej wyjęty: tekst był już w grze, więc ponownie zatwierdzić go może także jego autor.

Ma to swoją cenę i warto ją znać: zatwierdzony wiersz dostaje odcisk **nowego** angielskiego, więc Patcher wgra go graczom. Kliknięcie „Zatwierdź” na tekście do ponownego sprawdzenia jest decyzją, a nie formalnością.

Dotyczy to również zaznaczania wielu wierszy na liście i przycisku **„Zatwierdź zaznaczone”** (do 100 naraz). Lista pokazuje obok siebie nowy angielski i istniejący polski, więc jest na czym oceniać — ale to jedyne miejsce w systemie, gdzie jednym kliknięciem wypuszcza się do gry tłumaczenia napisane pod inny angielski.

## Czego diff nie robi

- Nie kasuje niczego na stałe. Usunięcie tekstu z gry to zawsze oznaczenie wiersza, nigdy `DELETE`.
- Nie zna wersji gry inaczej niż jako stempel. Całe porównanie działa na treści; numer wersji tylko się przy wierszach zapisuje.
- Nie prowadzi historii tłumaczeń i nie dopisze do niej niczego także po wejściu propozycji (#1384): import zmienia tylko angielski i status. Dziś wiadomo, kto wpisał i kto zatwierdził **ostatnią** wersję tekstu, i nic poza tym; historia jest w drodze (#50).
- Nie zapisuje samego faktu importu. Nie ma tabeli importów ani listy „co zrobił import z 25.08” — bilans widać tylko raz, na ekranie zaraz po imporcie.
