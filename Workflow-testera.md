# Workflow testera

Ta strona jest **jedynym źródłem prawdy** o tym, jak pracujemy przy testach manualnych. Jeżeli ktoś powiedział Ci coś innego na Discordzie, w komentarzu albo pół roku temu — **wygrywa ta strona**. Jeżeli czegoś tu nie ma, napisz o to pytanie w komentarzu do ticketu, a odpowiedź wyląduje tutaj.

## Trzy rodzaje zadań

Jak w firmie z osobnym zespołem QA, masz trzy rodzaje zadań. Różnią się tym, **co** sprawdzasz, **skąd** wiesz, że czeka, i **gdzie** zapisujesz wynik.

| Zadanie | Co sprawdzasz | Skąd wiesz, że czeka | Gdzie zapisujesz wynik | Gdzie testujesz |
|---|---|---|---|---|
| **Ticket QA** (`QA-FE-nn`) | cały obszar aplikacji, według scenariuszy z ticketu | ticket jest przypisany do Ciebie | raport z przebiegu pod ticketem — sekcje 2–13 | staging, przeglądarka |
| **Sprawdzenie zmiany na stagingu** | jedną zmianę, która już działa na stagingu (mergnięty PR) | jesteś przypisany do mergniętego PR | komentarz pod PR — [sekcja 14](#14-sprawdzenie-zmiany-na-stagingu) | staging, przeglądarka |
| **Sprawdzenie PR przed merge** | zmianę, której jeszcze nie ma na `main` | właściciel prosi Cię o review PR | review PR: *Approve* / *Request changes* — [sekcja 15](#15-sprawdzenie-pr-przed-merge-localhost) | **localhost** — wyjątek |

**Regułą jest staging i sama przeglądarka.** Do ticketów QA i sprawdzeń na stagingu nie potrzebujesz repozytorium, Dockera ani niczego instalować. Jedyny wyjątek to sprawdzenie PR przed merge — i tylko wtedy, gdy właściciel wprost o nie poprosi.

**Gdy czeka kilka rzeczy naraz:** najpierw sprawdzenie PR przed merge, potem sprawdzenie zmiany na stagingu, na końcu ticket QA. Na sprawdzenie zmiany właściciel czeka z decyzją o wydaniu na produkcję; ticket QA może poczekać dzień.

> Workflow jest **identyczny** jak w projekcie TheKittySaver. Jeśli testujesz oba, uczysz się tego raz. Różnią się adres środowiska, przykłady i dwie rzeczy przy PR: w LOTRO sprawdzenie zmiany nie kończy się etykietą (w TheKittySaver kończy się `staging-checked`), a lokalny stack nie potrzebuje sekretu od właściciela.

## 0. Zanim zaczniesz sesję testów

**Wklej tę stronę do swojego asystenta (Gemini, ChatGPT, Claude — obojętnie), zanim wkleisz mu ticket albo opis PR.** Otwórz ją, `Ctrl+A`, `Ctrl+C`, wklej w rozmowie jako pierwszą wiadomość. Robisz to raz na sesję, nie raz na ticket.

Asystent bez tej strony zgaduje — i zgaduje źle. Podpowie „sprawdź zakładkę Network" (u nas nic tam nie ma), wymyśli status, którego nie mamy, napisze raport po polsku zamiast po angielsku albo każe Ci założyć zgłoszenie na rzecz zamierzoną. Ticket opisuje **co** sprawdzić; ta strona mówi **jak** to zaraportować. Ticket nie powtarza tych zasad i nie będzie ich powtarzał.

**Nie pozwól asystentowi przerabiać linków.** Adresy wklejaj gołe: `https://…`. Gemini potrafi zawinąć każdy URL w `google.com/search?q=…` i podwoić nawiasy markdown — taki link w zgłoszeniu jest martwy.

---

## 1. Słownik — przeczytaj raz, wróć gdy trzeba

| Nazwa | Co to jest | Kto to tworzy |
|---|---|---|
| **Ticket QA** | Zgłoszenie na GitHubie z etykietą `qa`, tytuł `QA-FE-nn: ...`. To Twoje zadanie. Zawiera scenariusze do wykonania. | właściciel |
| **Scenariusz** (`S01`, `S02`…) | Jeden obszar do przetestowania, np. „Zmiana adresu e-mail”. Grupuje kilka kroków. **Nieobowiązkowy** — krótki ticket bywa samą listą kroków, bez podziału na scenariusze. | właściciel |
| **Test case** (`TC01`, `TC02`…) | Jeden konkretny krok. To najmniejsza rzecz, która może dostać status. Numer jest unikalny w całym tickecie i nie zmienia się, gdy ticket zostanie poprawiony — patrz [sekcja 5](#5-raport-z-przebiegu). | właściciel |
| **AC** (*Acceptance criteria*, „Kryteria akceptacji”) | Sekcja na **dole** ticketu. Podsumowanie: co musi być prawdą, żeby cały ticket uznać za zaliczony. To **nie** jest lista kroków do wykonania — zaznaczasz ją dopiero przy zamykaniu. | właściciel |
| **Raport z przebiegu** | Jeden komentarz pod ticketem QA z wynikami całego przebiegu: nagłówek, linia `Result`, jedna linia na każdy test case, dowody pod liniami, które ich wymagają. Jeden przebieg = jeden komentarz. Nie ma arkusza ani folderu na dowody. | **tester** |
| **Bug ticket** | Osobne zgłoszenie na GitHubie z etykietą `type-bug`. Jeden błąd = jedno zgłoszenie. | **tester** |
| **Etykieta `qa-blocked`** | Znacznik: „ten przebieg stoi, bo czegoś brakuje od właściciela”. | **tester** |
| **Retest** | Ponowne sprawdzenie po naprawie. Trafia do ticketu buga, nie do starego ticketu QA. | właściciel zleca |
| **PR** (*pull request*) | Propozycja zmiany w kodzie. Po *merge* zmiana trafia na `main` i sama wdraża się na staging. Kroki, po których widać ją w przeglądarce, są w sekcji `## How to check on staging` w opisie PR. | właściciel |
| **Sprawdzenie zmiany na stagingu** | Przejście kroków z `## How to check on staging` na stagingu, po merge. Wynik: jeden komentarz pod PR. | **tester**, gdy właściciel go przypisze |
| **Sprawdzenie PR przed merge** | Te same kroki, ale na localhost, zanim PR trafi na `main`. Wynik: review PR. | **tester**, tylko na prośbę właściciela |

**Zapamiętaj jedno zdanie:** *scenariusze wykonujesz krok po kroku, AC podsumowujesz na koniec — i tylko to, co sam pokryłeś.*

---

## 2. Przebieg pracy — od początku do końca

```
1. Dostajesz ticket QA
2. Czytasz go w całości  →  czegoś brakuje?  →  etykieta qa-blocked + komentarz
3. Kopiujesz szkielet raportu z dołu ticketu i wklejasz go jako komentarz
4. Wykonujesz test case'y i wpisujesz wyniki do tego komentarza
5. Każdy FAILED  →  osobny ticket buga
6. Zaznaczasz checkboxy przy tym, co PASSED
7. Domykasz raport: linia Result i Conclusion
8. Zamykasz ticket QA — zgłoszone bugi żyją dalej osobno
```

Rozwinięcie każdego kroku jest niżej.

### Krok 1–2: zanim zaczniesz klikać

Przeczytaj **cały** ticket. Sprawdź, czy masz wszystko, czego wymaga: konto, drugą skrzynkę e-mail, telefon, plik od właściciela.

Czegoś brakuje? **Nie improwizuj i nie szukaj zamiennika.** Nadaj ticketowi etykietę `qa-blocked` (masz do tego uprawnienia) i napisz w komentarzu, czego dokładnie brakuje. Właściciel to zobaczy na swojej liście i dostarczy. Resztę scenariuszy możesz normalnie wykonać.

Czytając ticket, zaznacz sobie od razu, które kroki są **jednorazowe** — import, usunięcie, zmiana statusu. Te kroki wymagają dowodu (screenshota) **także przy `PASSED`** — zasada jest w [sekcji 5](#dowód--kiedy-jest-obowiązkowy). Lepiej wiedzieć przed startem niż żałować po.

### Krok 3: szkielet raportu

Na dole ticketu jest sekcja `## Run report` z gotowym szkieletem. Kopiujesz go i wklejasz jako komentarz **na starcie, nie na końcu** — od tej chwili właściciel widzi, że przebieg trwa. Szczegóły: [sekcja 5](#5-raport-z-przebiegu).

### Krok 4–5: wykonanie

Idziesz test case po test casie, po kolei. Edytujesz swój komentarz z raportem: wpisujesz status i to, co **naprawdę zobaczyłeś** — nie to, co powinno się pojawić. Gdy coś nie zgadza się z ticketem, zajrzyj najpierw do [sekcji 10 — pułapki](#10-pułapki-które-już-nas-kosztowały).

### Krok 6–7: raport

Zaznaczasz checkboxy ([sekcja 3](#3-checkboxy--kto-co-zaznacza)) i domykasz raport: linia `Result` z liczbami i `Conclusion` ([sekcja 5](#liczby--linia-result)).

### Krok 8: koniec

**Ticket QA zamykasz Ty** — gdy przebieg jest zaraportowany i nic nie zostało zablokowane. Zgłoszone bugi zostają otwarte; te zamyka właściciel po naprawie. Więcej: [sekcja 6](#6-zamykanie--kto-co-zamyka).

---

## 3. Checkboxy — kto co zaznacza

To jest pytanie numer jeden, więc odpowiedź jest krótka i bez wyjątków.

| Sekcja ticketu | Kto zaznacza | Kiedy |
|---|---|---|
| `## Test scenarios` (scenariusze i test case'y) | **tester** | gdy krok wyszedł zgodnie z oczekiwaniem (`PASSED`) |
| `## Acceptance criteria` (AC) | **tester** — tylko te, które pokrył własnym przebiegiem | przy zamykaniu ticketu |
| Lista w epiku (`QA-FE-00`) | **właściciel** | przy zamykaniu ticketu |

Zasady:

- **Zaznaczasz tylko to, co zaliczone.** Checkbox = „wykonałem i było dobrze”.
- **`FAILED` zostawiasz niezaznaczone.** Wynik jest w raporcie z przebiegu i w tickecie buga — checkbox nie jest do tego.
- **`BLOCKED` zostawiasz niezaznaczone.** Plus etykieta `qa-blocked` i komentarz.
- **Nigdy nie odznaczasz cudzej pracy** przy retestach ani przy poprawkach ticketu.
- **AC oznaczonych `(owner-assisted)` lub `(owner-only)` nie zaznaczasz.** Nie wykonałeś ich, więc nie masz czym ich potwierdzić. Odhaczony warunek, którego nikt nie sprawdził, jest gorszy niż pusty — wygląda jak dowód, a nim nie jest.

Checkbox nie odróżnia „nie zdałem” od „nie mogłem wykonać”. Od tego jest raport z przebiegu — dlatego sam checkbox nigdy nie wystarczy.

---

## 4. Statusy — cztery, ani jednego więcej

| Status | Znaczenie | Co musisz zrobić |
|---|---|---|
| `PASSED` | Wykonane, wynik zgodny z oczekiwaniem. | Zaznacz checkbox w tickecie. |
| `FAILED` | Wykonane, wynik inny niż oczekiwany. | Załóż ticket buga, wpisz jego numer w linii kroku, a pod nią — co naprawdę się stało i zrzut ekranu. |
| `BLOCKED` | **Nie dało się wykonać** — brakuje konta, pliku, danych, roli. | Napisz czego brakuje, nadaj ticketowi `qa-blocked`, napisz komentarz. |
| `NOT RUN` | Nie wykonane z Twojej decyzji — np. krok `(owner-assisted)`, albo zabrakło czasu. | Napisz powód w linii kroku, po myślniku. |

### Najważniejsza różnica w całym workflow

> **`FAILED` to wynik. `BLOCKED` to brak wyniku.**
>
> `FAILED` znaczy, że praca została wykonana i wiemy coś nowego o aplikacji. Taki ticket QA może zostać zamknięty — błąd żyje dalej we własnym zgłoszeniu.
>
> `BLOCKED` znaczy, że tej wiedzy nadal nie mamy. Taki ticket QA **zostaje otwarty**, bo pokrycie testowe nie powstało.

Dlatego nie wpisuj `FAILED`, gdy po prostu nie miałeś konta. I nie wpisuj `BLOCKED`, gdy aplikacja zachowała się źle.

### Kroki oznaczone `(owner-assisted)`

W ticketach zobaczysz kroki opisane jako `_(owner-assisted — SKIP unless the owner runs it)_`. Wymagają wyłączenia serwera albo zmiany kluczy — z przeglądarki się tego nie da. **Pomijasz je** (`NOT RUN`), chyba że właściciel siedzi z Tobą i je odpala. Nie próbuj ich udawać przez DevTools.

---

## 5. Raport z przebiegu

### Gdzie piszę wyniki?

**W komentarzu pod ticketem QA.** Jeden przebieg = jeden komentarz. Nie ma arkusza i nie ma
folderu na dowody — wszystko, co dotyczy przebiegu, siedzi w tym jednym komentarzu, a zrzuty
ekranu wklejasz prosto do niego (GitHub sam je hostuje).

Dzięki temu raport jest zamkniętym zapisem jednego przebiegu, z datą i testerem, przypiętym do
ticketu, którego dotyczy. Drugi przebieg tego samego ticketu (inna przeglądarka, powtórka po
poprawce ticketu) to **drugi komentarz**, nie edycja pierwszego.

### Jak zacząć

1. Na dole ticketu jest sekcja `## Run report` z gotowym szkieletem w bloku kodu. Najedź na blok
   i kliknij ikonę kopiowania w jego prawym górnym rogu.
2. Wklej szkielet jako **nowy komentarz** pod ticketem — na starcie, nie na końcu. Właściciel
   widzi, że przebieg trwa, a Ty masz gdzie wpisywać wyniki.
3. W trakcie **edytujesz ten sam komentarz** (menu `…` → *Edit*): zmieniasz `NOT RUN` na właściwy
   status, dopisujesz to, co trzeba, wklejasz zrzuty. GitHub pamięta historię edycji.
4. Na koniec poprawiasz linię `Result` i dopisujesz `Conclusion`.

**Nie musisz pisać tego sam.** Podaj asystentowi wyniki po polsku, jak leci („1–5 ok, 6 padł:
lista dalej pokazuje stary tytuł, 9 pomijam”), a on odda gotowy komentarz do wklejenia — wystarczy,
że ma tę stronę i ticket. Ty dokładasz tylko zrzuty ekranu: przeciągasz plik w miejsce, które
asystent oznaczył. Kto pracuje w repozytorium z Claude Code, ma to samo jako `/qa-run <numer> report`.

Ticket bez sekcji `## Run report` (napisany, zanim ta sekcja powstała): szkielet piszesz sam —
nagłówek jak w przykładzie niżej i jedna linia `- TCkk NOT RUN` na każdy checkbox, w kolejności
z ticketu. Wklejony ticket wystarczy, żeby asystent napisał go za Ciebie.

> **Nigdy nie wklejaj do raportu haseł, tokenów ani linków aktywacyjnych z maila** — komentarz jest
> publiczny. Adresy e-mail używane w teście maskuj: `you+lotro-a@…`. To samo dotyczy zrzutów ekranu.

### Kształt raportu

Raport piszesz **po angielsku**, jak wszystko na GitHubie; komunikaty z aplikacji cytujesz po
polsku, 1:1. Tak wygląda skończony raport:

````markdown
## Run — 2026-09-03 — @kyomeo

**Environment:** https://staging.lotro-translator.pl — Firefox 154 / Windows 11
**Result:** 16 PASSED / 2 FAILED / 1 BLOCKED / 1 NOT RUN — pass rate 89%

- TC01 PASSED
- TC02 PASSED
- TC03 FAILED #719
  - Actual: the success message is shown in a red box.
  - ![screenshot](https://github.com/user-attachments/assets/…)
- TC04 PASSED — one-time
  - ![screenshot](https://github.com/user-attachments/assets/…)
- TC05 NOT RUN — owner-assisted
- TC06 BLOCKED — no admin account handed over
- TC07 PASSED
…

**Conclusion:** the e-mail change flow is ready; the red success box (#719) is the only open point.
````

Jedna linia na każdy test case, zawsze w tej samej gramatyce:

| Kawałek linii | Co to jest | Uwagi |
|---|---|---|
| `TC06` | id kroku, **przepisane z ticketu** | Nie wymyślasz go i nie przenumerowujesz. Ten sam ciąg trafia potem do tytułu buga jako `QA-FE-24-TC06`. |
| `PASSED` / `FAILED` / `BLOCKED` / `NOT RUN` | status | Wielkimi literami, bez wariantów typu „ok”. Znaczenie: [sekcja 4](#4-statusy--cztery-ani-jednego-więcej). |
| `#719` | numer buga | **Obowiązkowy przy `FAILED`.** Jeden `FAILED` = jeden numer. |
| `— powód` | dlaczego nie ma wyniku | **Obowiązkowy przy `BLOCKED` i `NOT RUN`**: `— owner-assisted`, `— no admin account handed over`, `— out of time`. |
| `— one-time` | znacznik kroku jednorazowego | Dopisujesz przy `PASSED`, gdy krok zmienia lub niszczy stan; pod spodem idzie dowód (zasada niżej). |
| wcięty podpunkt `- Actual: …` | co **naprawdę** się stało | Obowiązkowy przy `FAILED` i przy `PASSED` kroku jednorazowego. Nie to, co powinno się pojawić — to, co zobaczyłeś. |
| wcięty podpunkt ze zrzutem | dowód | Przeciągnij plik do pola komentarza albo wklej ze schowka — GitHub sam wstawi `![…](…)`. |

Środowisko i przeglądarkę podajesz raz, w nagłówku. Gdy jeden krok sprawdzałeś w innej
przeglądarce niż resztę, dopisz to w jego podpunkcie.

### Test ID — skąd bierzesz numer kroku

**Id przepisujesz z ticketu — nie wymyślasz go sam.** Każdy checkbox w tickecie zaczyna się od
swojego id (`TC01`, `TC02`, …). W raporcie piszesz samo id; w tytule buga — numer ticketu i id:
`QA-FE-24-TC06`.

- **Id należy do kroku, a nie do jego miejsca na liście.** Numery nie zmieniają się, gdy ticket
  zostanie poprawiony: skasowany krok zostawia dziurę, a nowy dostaje pierwszy wolny numer. Dzięki
  temu `QA-FE-24-TC06` w tytule buga wskazuje ten sam krok także za miesiąc.
- **Nazwa scenariusza (`S01 — …`) nie wchodzi do id.** Część ticketów grupuje kroki nagłówkami
  `### S01 — nazwa`, część nie. W raporcie możesz wstawić nagłówek grupy nad jej liniami, ale id
  zostaje jedno i zawsze wygląda tak samo: `QA-FE-nn-TCkk`.
- **Ticket bez id** (napisany, zanim ta zasada powstała): numerujesz po
  kolei — `TC01` to pierwszy checkbox — i **piszesz o tym pod nagłówkiem raportu**
  („ids counted by position"), żeby było wiadomo, skąd wzięły się numery.

### Dowód — kiedy jest obowiązkowy

Dowód jest obowiązkowy w dwóch sytuacjach:

1. **Zawsze przy `FAILED`.**
2. **Przy `PASSED`, gdy krok jest jednorazowy** — czyli zmienia albo niszczy stan aplikacji:
   import, usunięcie wiersza, zmiana statusu. Taki krok zużywa własne
   warunki wstępne — po zakończeniu przebiegu nie da się już pokazać, jak było „przed”. Autor
   ticketu oznacza takie kroki `_(one-time — screenshot even on PASSED)_`, ale zasada obowiązuje
   także wtedy, gdy nic nie jest oznaczone — to Ty widzisz, co krok robi.

Reguła kciuka: **jeśli jutro nie da się tego pokazać drugi raz jednym kliknięciem — screenshot
dziś.** Zwykły `PASSED` (otwarcie strony, walidacja formularza, treść listy) dowodu nie
potrzebuje — aplikacja sama pokaże to jutro za darmo.

Przy kroku jednorazowym **podpunkt `Actual` też przestaje być opcjonalny** — wpisz, co
zobaczyłeś, oprócz zrzutu.

**Formy dowodu:**

- **Screenshot** — domyślna forma. Najtańszy w zrobieniu i najtańszy w przejrzeniu.
- **Nagranie ekranu** — akceptowane przy przepływach wielokrokowych. Nie zastępuje screenshotów
  tam, gdzie jeden obraz wystarczy. GitHub przyjmuje `.mp4` i `.mov` tak samo jak obrazki.
- **Cytat komunikatu** — uzupełnienie, nie zamiennik: komunikat przepisujesz 1:1, z polskimi
  znakami, w podpunkcie `Actual`.

**Gdzie trzymać dowody:** w raporcie, pod linią kroku, którego dotyczą. Przeciągasz plik do pola
edycji komentarza (albo wklejasz ze schowka), GitHub wgrywa go i wstawia link. Żadnych folderów,
żadnych linków do Drive. Ta sama zasada, co dla tekstu: **żadnych haseł, tokenów ani linków
aktywacyjnych na zrzutach**, adresy e-mail maskuj.

### Liczby — linia `Result`

To jest ta część, która robi z listy kroków raport. Na koniec przebiegu poprawiasz drugą linię
nagłówka:

```
**Result:** 16 PASSED / 2 FAILED / 1 BLOCKED / 1 NOT RUN — pass rate 89%
```

- Liczysz po liście — po jednej linii na krok, więc suma czterech liczb to liczba test case'ów
  w tickecie. Asystent policzy to za Ciebie z wklejonego raportu; właściciel i tak przeliczy.
- **Pass rate liczymy tylko z wykonanych kroków:** `PASSED / (PASSED + FAILED)`. `BLOCKED`
  i `NOT RUN` nie wchodzą do mianownika — nie zostały wykonane, więc nie mówią nic o jakości
  aplikacji.
- **`Conclusion`** to jedno–dwa zdania: czy obszar nadaje się do wydania i co jest jedynym
  otwartym punktem. To pierwsza rzecz, którą właściciel czyta.

---

## 6. Zamykanie — kto co zamyka

| Zgłoszenie | Kto zamyka | Kiedy |
|---|---|---|
| **Ticket QA** (`qa`) | **tester** | gdy przebieg jest zaraportowany i nic nie jest `BLOCKED` |
| **Ticket buga** (`type-bug`) | **właściciel** | gdy poprawka jest wdrożona **i** retest zdany |
| **Epic** (`QA-FE-00`) | **właściciel** | po całej serii |
| **Twoje sprawdzenie zmiany na stagingu** (mergnięty PR) | **tester** — usuwa się z *Assignees* | gdy nic nie jest `BLOCKED` ani `NOT RUN — out of time` — [sekcja 14](#werdykt--co-robisz-na-końcu) |
| **PR przed merge** | **właściciel** — merge albo zamknięcie | Twoje review to werdykt, nie merge — [sekcja 15](#werdykt) |

Zamykasz **swój przebieg**, nie cudzą pracę. Buga, którego zgłosiłeś, nie zamykasz **nigdy** — nawet gdy po naprawie sam sprawdziłeś, że działa. O tym decyduje właściciel, bo tylko on wie, czy poprawka jest wdrożona na wszystkich środowiskach.

### Zanim zamkniesz — trzy warunki

Ticket QA to zapis **wykonania testów**, a nie lista błędów do naprawy. Możesz go zamknąć, gdy:

1. każdy test case ma status,
2. każdy `FAILED` ma własny ticket buga,
3. raport z przebiegu jest domknięty: linia `Result` zgadza się z listą, każdy `FAILED` ma numer buga i dowód, każdy `BLOCKED` i `NOT RUN` ma powód.

Którykolwiek warunek niespełniony — zostawiasz otwarty.

**Nie czekamy z zamknięciem na naprawę błędów.** Błędy żyją we własnych zgłoszeniach — tam ktoś na nie patrzy. Ticket QA z 6 zaliczonymi i 2 oblanymi krokami zostaje zamknięty, a te dwa błędy idą dalej osobno.

**Jedyny wyjątek: `BLOCKED`.** Zablokowany krok nie dał żadnej informacji, więc ticket QA zostaje otwarty razem z etykietą `qa-blocked`.

### Zamkniętych ticketów QA nie otwieramy ponownie

Aplikacja idzie do przodu, więc stary ticket po miesiącu jest już nieaktualny. Kolejne sprawdzenie to **nowy, świeży ticket QA**, a nie wznowiony stary. Retest pojedynczej poprawki to zaś warunek w tickecie buga („powtórzyć `QA-FE-24-TC06`”) — tam go szukaj.

---

## 7. Komentarze — co i kiedy pisać

Komentarze na GitHubie piszesz **po angielsku** — tak jak zgłoszenia błędów i wszystko inne w
repozytorium. Komunikaty z aplikacji cytujesz **po polsku, 1:1, dokładnie tak, jak są na ekranie**
(ta sama zasada co przy [zgłaszaniu błędu](#8-zgłaszanie-błędu)).

**Id kroku cytujesz 1:1 z ticketu** — tak samo w raporcie, jak w tytule buga. Nie skracasz go
i nie przenumerowujesz: to jest ten ciąg, po którym właściciel odnajdzie krok.

W tickecie QA piszesz dokładnie dwa rodzaje komentarzy. **Pod PR** piszesz tylko wynik sprawdzenia — komentarz ([sekcja 14](#14-sprawdzenie-zmiany-na-stagingu)) albo review ([sekcja 15](#15-sprawdzenie-pr-przed-merge-localhost)) — pytania o jego kroki i, po poprawce, krótką notkę o ponownym sprawdzeniu kroku ([sekcja 14](#po-poprawce)).

**1. Raport z przebiegu** — jeden komentarz: wklejony ze szkieletu **na starcie**, edytowany
w trakcie, domknięty linią `Result` i `Conclusion` na końcu. Kształt i zasady:
[sekcja 5](#5-raport-z-przebiegu). Ten komentarz zastępuje dawny „Start" i dawne
„Podsumowanie" — nie piszesz ich osobno.

**2. Pytanie** — zawsze, gdy coś wygląda dziwnie, a nie jesteś pewien, czy to błąd. Jeden taki
komentarz jest tańszy niż zgłoszenie, które okaże się działaniem zamierzonym. Puste komunikaty
przy logowaniu i publiczne linki do pobierania **zwykle są celowe** — zapytaj, które to.

### Czego **nie** robić w komentarzach

- **Nie opisuj tam znalezionego błędu.** Komentarz w tickecie QA ginie. Błąd = osobne zgłoszenie, zawsze.
- **Nie zakładaj drugiego komentarza dla tego samego przebiegu.** Wyniki dopisujesz, edytując
  raport. Drugi komentarz-raport pod tym samym ticketem to drugi przebieg — inna przeglądarka
  albo powtórka po poprawce ticketu — i tak go czyta właściciel.
- **Nie wklejaj raportu zamiast zaznaczania checkboxów.** Raport mówi, jak poszło; checkboxy
  pokazują stan na pierwszy rzut oka. Muszą być oba.

---

## 8. Zgłaszanie błędu

### Zanim założysz zgłoszenie

1. Czy to na pewno błąd, a nie działanie zamierzone? Jak masz wątpliwość — **najpierw pytanie w komentarzu**. Wyjątek: **niespójność wewnątrz produktu to zawsze błąd** i zakładasz zgłoszenie bez pytania — regulamin mówiący co innego, niż robi aplikacja, dwa ekrany z różnymi zasadami, e-mail obiecujący coś, czego w UI nie ma. Cytujesz obie strony i piszesz, która Twoim zdaniem jest prawdziwa.
2. Czy taki błąd już nie istnieje? Sprawdź: `is:issue label:type-bug` i poszukaj po słowie kluczowym.
3. Czy umiesz to powtórzyć? Spróbuj drugi raz, najlepiej po odświeżeniu strony.

### Kształt zgłoszenia

- **Tytuł:** `Success message after e-mail change is red instead of green (QA-FE-24-TC06)` — bez `BUG:` na początku (to mówi etykieta `type-bug`), id kroku na końcu w nawiasie
- **Etykiety:** `type-bug` + **severity** (`severity-*`) + **priorytet** (`priority-*`) — to dwie różne osie, patrz niżej
- **Język:** angielski. Komunikaty z aplikacji cytujesz **po polsku, dokładnie tak, jak są na ekranie**.
- **Jeden błąd = jedno zgłoszenie.** Dwa problemy w jednym kroku to dwa zgłoszenia.

### Szablon do skopiowania

```markdown
**Affects:** TC06 — e-mail address change (QA ticket: #701)

#### Environment
- **Browser:** Firefox 154.0 (64-bit) / Windows 11
- **URL:** https://staging.lotro-translator.pl
- **Environment:** Staging
- **Time:** 2026-08-21 20:15

#### Steps to Reproduce
1. Log in and open `/account`.
2. ...

#### Actual Behavior
The message "Adres e-mail Twojego konta został zmieniony" is shown in a **red** box.

#### Expected Behavior
This is a success message, so it should use the green success style.

#### Evidence
<screenshot>

#### Related
- QA ticket: #701
- Test ID: QA-FE-24-TC06
- Run report: <link to your run comment — menu `…` → Copy link>
```

### Błąd ze sprawdzenia zmiany na stagingu

Szablon jest ten sam. Zmieniają się trzy miejsca:

- **Tytuł:** zamiast id kroku — numer PR i kroku: `Success message after e-mail change is red instead of green (PR #456, step 3)`.
- **`Affects`:** `Step 3 of "How to check on staging" (PR: #456)`.
- **`Related`:** link do PR i do Twojego komentarza ze sprawdzeniem — zamiast ticketu QA i test ID.

Błąd znaleziony **przed merge** zwykle nie dostaje zgłoszenia — idzie do review ([sekcja 15](#czym-różni-się-od-sprawdzenia-na-stagingu)).

### Severity i priorytet — dwie różne osie

Do tej pory mieliśmy tylko priorytet i wrzucaliśmy w niego dwie różne rzeczy naraz. Rozdzielamy je, bo się rozjeżdżają — i to jest normalne, nie błąd.

**Severity — jak groźne dla użytkownika.** To Twoja ocena i dla Ciebie ta ważniejsza, bo widzisz aplikację jego oczami.

| Etykieta | Kiedy |
|---|---|
| `severity-critical` | Utrata danych, dziura bezpieczeństwa, aplikacji nie da się używać. |
| `severity-major` | Główna funkcja nie działa i nie ma obejścia. |
| `severity-minor` | Działa, ale źle. Jest obejście. **Domyślny wybór.** |
| `severity-trivial` | Użytkownik nic nie traci — kosmetyka, literówka, drobiazg wizualny. |

**Priorytet — jak pilne dla nas.** To decyzja o kolejce pracy, nie ocena błędu.

| Etykieta | Kiedy |
|---|---|
| `priority-critical` | Blokuje produkcję albo wydanie. |
| `priority-high` | Robione przed wszystkim, co średnie i niskie. |
| `priority-medium` | Domyślne dla planowanej pracy. |
| `priority-low` | Warto zrobić, nic od tego nie zależy. |

**Dlaczego to nie to samo.** Literówka na stronie głównej bywa `priority-critical`, bo wstyd przed użytkownikami — i jednocześnie `severity-trivial`, bo nikt przez nią nic nie traci. Odwrotnie też: utrata danych w panelu, z którego korzysta pięć osób, to `severity-critical` przy `priority-medium`. Bez rozdzielenia tych dwóch rzeczy nie da się sensownie ustawić kolejki.

**Co robisz w praktyce:** `severity-*` nadajesz zawsze, bo to Twoja ocena i nikt nie zrobi jej lepiej. `priority-*` — jak nie wiesz, dajesz `priority-medium` i piszesz w zgłoszeniu, jak bardzo to przeszkadza. Właściciel poprawi.

Jest jeszcze `escaped-to-prod` — **tej nie nadajesz.** Właściciel oznacza nią błędy znalezione przez użytkownika, a nie przez QA i nie przez CI. To licznik tego, ile nam ucieka mimo testów.

---

## 9. Etykieta `qa-blocked`

Otwarty ticket sam z siebie nie mówi, **dlaczego** jest otwarty. Przebieg wstrzymany przez brakujące konto wygląda dokładnie tak samo jak ticket, którego nikt nie zaczął. Od tego jest ta etykieta.

| | |
|---|---|
| **Kto nadaje** | tester, samodzielnie (masz uprawnienia) |
| **Kiedy** | gdy choć jeden krok ma status `BLOCKED` |
| **Co dopisujesz** | komentarz: czego dokładnie brakuje i do którego scenariusza |
| **Kto zdejmuje** | właściciel, gdy dostarczy brakujący element |
| **Co to znaczy dla Ciebie** | zdjęta etykieta = sygnał, żeby dokończyć przebieg |

Etykieta dotyczy **całego ticketu**. Schodzi dopiero wtedy, gdy nic w nim już nie jest zablokowane.

---

## 10. Pułapki, które już nas kosztowały

To nie są teoretyczne przestrogi. Każda z nich to prawdziwe zgłoszenie, które ktoś musiał zamknąć jako nieprawdziwe. Z pierwszej serii testów tylko 2 z 8 zgłoszeń były prawdziwymi błędami.

| Pułapka | Dlaczego to nie działa |
|---|---|
| **Zablokowanie sieci w DevTools („Offline”)** | Aplikacja jest renderowana na serwerze. „Offline” odcina przeglądarkę od strony — nie da się wtedy dostarczyć **żadnej** strony, więc żaden komunikat o awarii nie ma prawa się pokazać. To nie jest symulacja awarii API. |
| **Szukanie wywołań `/api/*` w zakładce Network** | Wszystkie zapytania do API idą serwer–serwer i są **niewidoczne** w przeglądarce. Ich brak niczego nie dowodzi. |
| **Podstawienie brakującego warunku wstępnego** | Nie ma wiersza w potrzebnym stanie? Nie szukaj „podobnego”. Tak powstało zgłoszenie #547 — o brakującym bloku, którego dla tego wiersza celowo nie ma. |
| **Zgłoszenie działania zamierzonego** | Publiczny link do pliku, ogólny komunikat błędu logowania, ostrzeżenie tylko informacyjne — to decyzje projektowe. Najpierw pytanie. |
| **Ściganie dokładnego brzmienia napisów** | Jeśli ticket mówi „powinien pojawić się komunikat o błędnym haśle”, a aplikacja pisze to innymi słowami, ale poprawnie — to jest `PASSED`. Wyjątek: gdy ticket wyraźnie każe skopiować dokładny tekst. |
| **Założenie, że ticket ma rację** | Tickety pisane są z dokumentacji, a produkt idzie dalej. Gdy aplikacja przeczy **ticketowi**, to zwykle ticket jest stary — zgłoś to jako pytanie, nie jako błąd. Co innego, gdy aplikacja przeczy **sama sobie** (regulamin kontra zachowanie, dwa ekrany z różnymi zasadami): to jest błąd, zakładasz zgłoszenie — [sekcja 8](#zanim-założysz-zgłoszenie). |
| **`PASSED` bez screenshota przy kroku jednorazowym** | Jedyny wiersz na stagingu z przejściem Unprocessed → Superseded (67.6) przeszedł test bez zrzutu ekranu, a późniejszy scenariusz go usunął. Twierdzenie „przed importem był Unprocessed” opiera się dziś wyłącznie na słowie testera i **nie da się go już nigdy zweryfikować** — wiersza nie ma. Trzeba było założyć osobny ticket (#730), żeby pokazać przejście jeszcze raz. Dlatego kroki jednorazowe wymagają dowodu także przy `PASSED` — [sekcja 5](#dowód--kiedy-jest-obowiązkowy). |
| **`502` albo strona błędu w trakcie wdrożenia** | Staging wdraża się po każdym merge i na czas podmiany wersji znika na kilka–kilkanaście sekund. W TheKittySaver 14.09, przy sprawdzaniu zmiany, strona odpowiedziała `502` dokładnie w tych sekundach — żeby to ustalić, trzeba było czytać logi serwera. Jednorazowy `502`, który po minucie i F5 znika, zapisujesz z godziną w podpunkcie `Actual` i idziesz dalej. Powtarza się po odświeżeniu → normalne zgłoszenie. |

---

## 11. Rytm pracy

- **Najpierw sprawdzenia PR, potem tickety QA** — kolejność jest [na górze strony](#trzy-rodzaje-zadań). Sprawdzenie zmiany na stagingu zrób najlepiej w dniu, w którym Cię przypisano: właściciel czeka na nie z decyzją o wydaniu na produkcję.
- **Maksymalnie 3 tickety QA naraz na osobę.** Ticket sprawdzony dziś, a wykonany za trzy tygodnie, jest znowu nieaktualny.
- **Każde zgłoszenie dostaje werdykt tego samego dnia** — `valid` / `by design + dlaczego` / `needs retest`. To zobowiązanie właściciela. Jeśli werdyktu nie ma po dobie, przypomnij w komentarzu.
- **Kolejność ticketów bywa istotna.** Jeśli ticket mówi „wykonaj po #269”, to nie jest sugestia — import potrafi przestawić dane, na których opiera się inny scenariusz.

---

## 12. FAQ — dokładnie te pytania, które padają najczęściej

**Mam zaznaczać checkbox przy kroku, który oblał?**
Nie. Checkbox zaznaczasz tylko przy `PASSED`.

**A przy zablokowanym?**
Też nie. Zostawiasz pusty, nadajesz `qa-blocked` i piszesz komentarz.

**Czy mam zaznaczać AC na dole ticketu?**
Tak, przy zamykaniu — ale tylko te, które faktycznie pokryłeś. Linie `(owner-assisted)` i `(owner-only)` zostawiasz puste.

**Kiedy zamykam ticket QA?**
Sam, zaraz po domknięciu raportu z przebiegu (linia `Result` i `Conclusion`) — o ile każdy krok ma status i żaden nie jest `BLOCKED`.

**Czy mogę zamknąć buga, którego sam zgłosiłem?**
Nie. Bugi zamyka właściciel, po wdrożeniu poprawki i zdanym reteście.

**Zgłosiłem błąd — czy mam czekać z zamknięciem ticketu QA na poprawkę?**
Nie. Przebieg jest wykonany, więc zamykasz ticket QA. Błąd żyje we własnym zgłoszeniu i to je zamknie właściciel.

**Gdzie piszę wyniki?**
W jednym komentarzu pod ticketem QA — szkielet kopiujesz z sekcji `## Run report` na dole ticketu, wklejasz na starcie i edytujesz do końca przebiegu.

**Co ma być w raporcie?**
Nagłówek (data, nick, środowisko, przeglądarka), linia `Result`, jedna linia na każdy test case z [sekcji 5](#5-raport-z-przebiegu), dowody pod liniami, które ich wymagają, `Conclusion` na końcu.

**Wystarczy sam raport, bez zaznaczania w tickecie?**
Nie. Raport mówi, jak poszło, checkboxy pokazują stan na pierwszy rzut oka. Muszą być oba.

**Czy prawdziwi testerzy używają arkuszy? Bo my już nie.**
Używają, masowo. W ankietach branżowych arkusze od lat są na szczycie odpowiedzi „w czym zarządzacie
testami" — przed większością nazwanych narzędzi. Dedykowane systemy (Xray, TestRail, Zephyr) siedzą
głównie tam, gdzie ktoś z zewnątrz może zażądać dowodu: medycyna, finanse, automotive, duże
zespoły. Sporo nowoczesnych zespołów produktowych nie ma żadnego — testy siedzą w kodzie, reszta
w ticketach. Wrażenie „wszyscy mają Xraya" bierze się z ogłoszeń o pracę, a te wymieniają narzędzia,
żeby filtrować kandydatów, nie żeby opisać rzeczywistość.

**To dlaczego z arkusza zrezygnowaliśmy?**
Bo skleja **definicję** testu z jego **wynikiem** w jednym pliku, który kopiujesz na każdy przebieg.
Historia się nie odkłada, stary arkusz gnije, a wiedza zostaje w głowie tego, kto klikał. To jest
prawdziwy problem i nie jest Twoim wymysłem. Rozcinamy to tak samo jak płatne narzędzie, tylko
w GitHubie: kroki żyją w tickecie QA, wynik w checkboxach i w raporcie z przebiegu, dowód w tym
samym komentarzu ([sekcja 5](#5-raport-z-przebiegu)). Ticket zamykasz raz i już go nie edytujesz —
dlatego zostaje z niego zapis, a nie snapshot. Od 2026-09-03 arkusza nie ma w ogóle.

**Krok przeszedł (`PASSED`) — czy muszę robić screenshot?**
Zależy od kroku. Powtarzalny (otwarcie strony, walidacja) — nie. Jednorazowy (import, usunięcie, zmiana statusu) — tak: zrzut wklejasz w raporcie pod linią kroku i dopisujesz `— one-time`. Reguła kciuka: jeśli jutro nie da się tego pokazać drugi raz jednym kliknięciem — screenshot dziś.

**Znalazłem coś dziwnego, ale poza zakresem mojego ticketu. Co robię?**
Zakładasz normalne zgłoszenie buga. W polu `Affects` piszesz „found while testing #701, outside its scope”.

**Powtórzyłem test po naprawie i teraz działa. Gdzie to zapisać?**
W komentarzu do **ticketu buga**, nie do starego ticketu QA.

**Krok jest oznaczony `(owner-assisted)`. Mam go spróbować?**
Nie. `NOT RUN` i idziesz dalej.

**Aplikacja robi coś innego, niż mówi ticket. Błąd czy nie?**
Najpierw pytanie w komentarzu. Ticket bywa nieaktualny częściej niż aplikacja.

**Mam sprawdzać PR? Przecież nie testujemy PR-ów.**
Nie testujesz PR-a, tylko zmianę, która już działa na stagingu. PR to miejsce, gdzie ta zmiana ma kroki (`## How to check on staging`) i gdzie zostaje wynik. W firmie z tablicą zadań to kolumna „Ready for QA” — u nas jej rolę gra mergnięty PR. Szczegóły: [sekcja 14](#14-sprawdzenie-zmiany-na-stagingu).

**Czemu nie osobny ticket QA na każdy PR?**
Bo byłby drugim zapisem tej samej rzeczy — kroki i wynik już są w PR. Osobny ticket QA powstaje tylko wtedy, gdy sprawdzenie jest większe niż kroki z PR — [sekcja 14](#kiedy-jednak-osobny-ticket-qa).

**Skąd wiem, które PR czekają na mnie?**
Z dwóch wyszukiwań: mergnięte PR przypisane do Ciebie (sprawdzenie na stagingu) — https://github.com/koniecdev/LotroKoniecDev/pulls?q=is%3Apr+is%3Amerged+assignee%3A%40me — i otwarte PR, w których ktoś prosi Cię o review (sprawdzenie przed merge) — https://github.com/koniecdev/LotroKoniecDev/pulls?q=is%3Apr+is%3Aopen+review-requested%3A%40me . Przypisanie albo prośba o review to cały sygnał; GitHub wyśle Ci też powiadomienie.

**Co kończy sprawdzenie zmiany, skoro w LOTRO nie ma etykiety?**
Komentarz z wynikiem i usunięcie się z *Assignees*. Na produkcję wypuszcza właściciel — Twój komentarz jest dla niego dowodem.

**Czy mogę sam z siebie sprawdzić PR na localhost?**
Nie. Tylko wtedy, gdy właściciel poprosi Cię o review — [sekcja 15](#15-sprawdzenie-pr-przed-merge-localhost).

---

## 13. Pisanie ticketu QA

Tickety QA normalnie pisze właściciel. Gdy piszesz go sam (tak powstał `QA-FE-26`), trzymaj się
kształtu poniżej.

Istniejące tickety QA pokazują właściwy ton, poziom szczegółu i układ nagłówków — i recenzja
porówna Twój ticket z nimi pod tym względem. **Nie kopiuj z nich formatu kroków.** 29 z 30
napisanych przed 27.08.2026 to płaskie listy checkboxów bez id, a jedyny wyjątek (#701) zaczyna
numerację od nowa w każdym scenariuszu, czego zasada 1 w punkcie 4 zabrania; kroki bierzesz
wyłącznie z punktu 4 poniżej.

### Kształt ticketu

Tytuł `QA-FE-nn: ...`, etykieta `qa`. Treść, od góry:

1. **Jedna linijka wskazująca tę stronę** — dokładnie taka, jak niżej. Żadnych zasad w tickecie:
   statusy, dowody, raport i kwalifikacja błędu żyją **wyłącznie** tutaj.
2. **`## Context`** — po co jest ten ticket i co obejmuje. Kilka zdań, nie esej.
3. **`### Environment & accounts (staging — browser only)`** — czego tester potrzebuje: konta, role,
   druga skrzynka, pliki od właściciela. Wszystko, czego brak skończyłby się etykietą `qa-blocked`.
4. **`## Test scenarios`** — każdy krok to checkbox, który **zaczyna się od swojego id**:
   `- [ ] **TC01** — …`. Numeracja rządzi się trzema zasadami:
   - **Id jest unikalne w całym tickecie.** Nie zaczyna się od nowa w kolejnym scenariuszu.
   - **Id należy do kroku, a nie do jego miejsca na liście.** Skasowany krok zostawia dziurę,
     a nowy dostaje pierwszy wolny numer. Numeru raz użytego nie nadajesz drugi raz. Id wychodzi
     z ticketu do raportu z przebiegu, do tytułów bugów i do innych ticketów, więc przenumerowanie po cichu
     psuje wszystkie te odwołania. Dziura jest nieszkodliwa, powtórzony numer nie jest.
   - **Grupowanie w `### S01 — nazwa` jest opcjonalne.** Pomaga na długim tickecie z kilkoma
     obszarami (tak zrobiono w `QA-FE-24`); na krótkim, jednowątkowym tickecie to zbędny
     ceremoniał. Nazwa grupy **nie wchodzi do id** — pełny identyfikator kroku to zawsze
     `QA-FE-nn-TCkk`.

   Kroki niewykonalne z przeglądarki oznaczasz
   `_(owner-assisted — SKIP unless the owner runs it)_`.
5. **`## Acceptance criteria`** — podsumowanie na dole. To nie jest lista kroków do wykonania —
   patrz [sekcja 1](#1-słownik--przeczytaj-raz-wróć-gdy-trzeba).
6. **`## Run report`** — szkielet raportu do skopiowania, w bloku kodu: nagłówek z [sekcji 5](#kształt-raportu)
   i jedna linia `- TCkk NOT RUN` na każdy krok, w kolejności z ticketu; kroki `(owner-assisted)`
   dostają od razu `— owner-assisted`. W repozytorium generuje go polecenie `/qa-ticket`
   (i `/qa-run` dla starszych ticketów); pisząc ticket ręcznie, przepisujesz id z listy kroków.

Ticket piszesz **po angielsku**, jak wszystko na GitHubie.

### Wskaźnik do skopiowania

Ticket **nie powtarza** zasad z tej strony. Nie wklejaj do niego ramki „Read this before testing" —
ta ramka była kopią sekcji 10 i za każdą zmianą zasady trzeba było poprawiać kilkanaście ticketów.
Na górę ticketu idzie jedna linijka:

```markdown
> **Before you start:** paste the whole [tester workflow](https://github.com/koniecdev/LotroKoniecDev/wiki/Workflow-testera)
> into your assistant first. That page owns every rule — statuses, evidence, the report, when something
> is a bug. This ticket only says **what** to check.
```

### Dwie zasady treści

- **Każda linia scenariusza musi być sprawdzalna z przeglądarki na stagingu.** Krok, który wymaga
  serwera, kluczy albo danych, których tester nie ma, dostaje `_(owner-assisted)_` — albo nie
  wchodzi do ticketu.
- **Kroki jednorazowe oznaczasz `_(one-time — screenshot even on PASSED)_`** — przy krokach,
  które zmieniają albo niszczą stan (import, usunięcie, zmiana statusu). To
  podkreślenie dla testera i sygnał dla sprawdzenia raportu; domyślna zasada z
  [sekcji 5](#dowód--kiedy-jest-obowiązkowy) obowiązuje także wtedy, gdy nic nie jest oznaczone.
- **Oceniaj zachowanie, nie brzmienie.** Nie cytuj w tickecie komunikatów, które pojawiają się
  dopiero **po wykonaniu akcji** — pisząc ticket, nie masz jak ich zweryfikować, a to one zmieniają
  się najczęściej. Wolno cytować **statyczne etykiety widoczne na stronie**: nazwę strony, napis na
  przycisku, nagłówek kolumny. Zamiast „pojawia się komunikat »Hasło zostało zmienione«” napisz
  „pojawia się potwierdzenie zmiany hasła”.

---

## 14. Sprawdzenie zmiany na stagingu

### Co to jest

Każda zmiana w aplikacji przychodzi jako **PR**. Po *merge* trafia na `main` i sama wdraża się na staging. Na produkcję idzie dopiero wtedy, gdy właściciel zatwierdzi wdrożenie w GitHubie — a przy zmianie, którą widać w przeglądarce, chce przed tym wiedzieć, że ktoś ją sprawdził.

W firmie z zespołem QA to krok „Ready for QA”: zadanie wdrożone na środowisko testowe czeka, aż tester je sprawdzi. U nas tę rolę gra **mergnięty PR**:

- ma kroki — sekcję `## How to check on staging` w opisie PR, po angielsku, z polskimi napisami z aplikacji; w LOTRO dopisuje ją właściciel, zanim Cię przypisze,
- pod nim zapisujesz wynik, a właściciel czyta go przed wydaniem na produkcję.

W LOTRO nie ma etykiety `staging-checked` (jest w TheKittySaver) — Twój komentarz jest jedynym zapisem sprawdzenia.

**Nie testujesz PR-a. Sprawdzasz zmianę, która już działa na stagingu.** Ticket, którego dotyczy PR, zostawiasz w spokoju: nie otwierasz go ponownie i nie zakładasz nowego ticketu QA.

### Skąd wiesz, co czeka

Właściciel **przypisuje Cię** do mergniętego PR (pole *Assignees*), a GitHub wysyła Ci powiadomienie. Twoja kolejka to jedno wyszukiwanie — zapisz je w zakładkach:

https://github.com/koniecdev/LotroKoniecDev/pulls?q=is%3Apr+is%3Amerged+assignee%3A%40me

Po skończonym sprawdzeniu usuwasz się z *Assignees*, więc PR znika z tej listy. PR, do którego nikt Cię nie przypisał, zostawiasz.

**PR bez sekcji `## How to check on staging`?** Nie wymyślasz kroków. Napisz pytanie pod PR i zostań przypisany, dopóki właściciel jej nie dopisze.

### Zanim zaczniesz — dwie rzeczy

**1. Czy zmiana jest już na stagingu?** Stopka LOTRO nie pokazuje wersji, więc sam tego nie sprawdzisz. Dlatego właściciel przypisuje Cię dopiero wtedy, gdy wdrożenie na staging się skończyło. Gdy kroki zupełnie nie pasują do tego, co widzisz (nie ma przycisku z pierwszego kroku), najpierw pytanie pod PR — to może być stara wersja, a nie błąd.

**2. Czy masz wszystko, czego wymagają kroki?** Konto w odpowiednim stanie, dane, plik `exported.txt` od właściciela, konto admina — autor PR wypisuje to nad krokami. Brakuje czegoś, czego nie zrobisz sam w przeglądarce → ten krok jest `BLOCKED`.

### Kształt komentarza

Jeden komentarz pod PR. Statusy znaczą to samo co w [sekcji 4](#4-statusy--cztery-ani-jednego-więcej), dowody — jak w [sekcji 5](#dowód--kiedy-jest-obowiązkowy). Inne jest tylko to, co robisz po wyniku: PR nie ma checkboxów, a na PR **nie nadajesz `qa-blocked`** — co robisz przy każdym wyniku, mówi [werdykt niżej](#werdykt--co-robisz-na-końcu). Zmieniają się nagłówek i to, że zamiast `TCkk` piszesz numer kroku z opisu PR. Asystentowi wklejasz tę stronę i sekcję `## How to check on staging` — napisze komentarz tak samo jak raport z przebiegu.

````markdown
## Staging check — 2026-09-14 — @kyomeo

**Environment:** https://staging.lotro-translator.pl — Firefox 155 / Windows 11 — started 20:05
**Result:** 3 PASSED / 1 FAILED / 0 BLOCKED / 1 NOT RUN

- Step 1 PASSED
- Step 2 PASSED
  - Extra: an address without "@" is refused with a message under the field.
- Step 3 FAILED #123
  - Actual: the success message is shown in a red box.
  - ![screenshot](https://github.com/user-attachments/assets/…)
- Step 4 PASSED — one-time
  - Actual: the confirmation is shown, and the account page shows the new address.
  - ![screenshot](https://github.com/user-attachments/assets/…)
- Step 5 NOT RUN — owner-assisted

**Conclusion:** the e-mail change works, but the success message looks like an error (#123).
````

Zasady:

- **Godzina startu w nagłówku jest obowiązkowa.** Stopka nie pokazuje wersji, więc czas jest jedynym, co wiąże sprawdzenie z wdrożeniem.
- **Jedna linia na każdy krok z PR**, z numerem przepisanym z opisu PR. Nie łączysz kroków („Steps 1–2”) i żadnego nie pomijasz — krok bez wyniku dostaje `NOT RUN` z powodem.
- **Linia `Result` jak w [sekcji 5](#liczby--linia-result), ale bez pass rate** — przy kilku krokach nic nie mówi.
- **To, co sprawdziłeś poza krokami**, wpisujesz jako podpunkt `- Extra: …` pod krokiem, którego dotyczy. Nie wchodzi do `Result`. Błąd znaleziony w ten sposób to normalne zgłoszenie ([sekcja 8](#8-zgłaszanie-błędu)).
- **Krok jest niejasny albo aplikacja przeczy tylko krokowi?** Najpierw pytanie w komentarzu pod PR — opis PR bywa nieprecyzyjny tak samo jak ticket ([sekcja 10](#10-pułapki-które-już-nas-kosztowały)).
- **`Conclusion` mówi wprost**, czy zmiana działa, a jeśli nie — co jest otwarte.

### Werdykt — co robisz na końcu

| Wynik | *Assignees* | Co jeszcze |
|---|---|---|
| Każdy krok `PASSED` | usuwasz się | nic — właściciel przeczyta komentarz |
| Choć jeden `FAILED`, nic `BLOCKED` | usuwasz się | każdy `FAILED` to osobne zgłoszenie ([sekcja 8](#błąd-ze-sprawdzenia-zmiany-na-stagingu)), jego numer w linii kroku |
| Choć jeden `BLOCKED` | **zostajesz** | w `Conclusion` napisz, czego brakuje; gdy właściciel dostarczy, dokańczasz **w tym samym komentarzu** |
| Reszta `PASSED`, ale krok `NOT RUN — owner-assisted` | usuwasz się | w `Conclusion`: „step N waits for the owner” |

Nie zdążyłeś (`NOT RUN — out of time`)? Zostajesz przypisany i kończysz w tym samym komentarzu.

### Po poprawce

`FAILED` wraca do właściciela jako zgłoszenie. Poprawka przychodzi w **nowym PR** i właściciel przypisze Cię do jego sprawdzenia — jego kroki zawierają ten, który oblał. Gdy nowy PR przejdzie, pod pierwotnym PR piszesz krótki komentarz: `Step 3 re-checked on #789 — PASSED: <link to the comment>`.

### Kiedy jednak osobny ticket QA

Tylko wtedy, gdy sprawdzenie jest większe niż kroki z PR: wymaga kilku sesji, danych od właściciela albo obu środowisk. Taki ticket pisze właściciel ([sekcja 13](#13-pisanie-ticketu-qa)). Sam nie zamieniasz kroków z PR na ticket QA.

---

## 15. Sprawdzenie PR przed merge (localhost)

### Co to jest i kiedy

Wyjątek od reguły „staging i przeglądarka”. Przechodzisz te same kroki `## How to check on staging`, ale na własnym komputerze i **zanim** PR trafi na `main`. Właściciel prosi o to przy zmianach ryzykownych — takich, w których błąd wykryty dopiero na stagingu kosztowałby kolejną rundę poprawek i wdrożeń. W TheKittySaver tak było z #819: review przed merge znalazło błąd, zanim trafił na `main`.

W firmie to „testowanie na branchu”. Robi się je rzadko, bo jest drogie: środowisko stawiasz sam.

- **Tylko na wyraźną prośbę.** Sygnałem jest prośba o review: właściciel dodaje Cię w polu *Reviewers*, a GitHub wysyła powiadomienie. Kolejka:
  https://github.com/koniecdev/LotroKoniecDev/pulls?q=is%3Apr+is%3Aopen+review-requested%3A%40me
- **Nie recenzujesz kodu.** Oceniasz zachowanie aplikacji. Jeśli przy okazji zobaczysz w kodzie możliwą przyczynę błędu, dopisz ją jako `Hint (not verified)` — to podpowiedź, nie obowiązek.
- **Nie zastępuje sprawdzenia na stagingu.** Localhost to nie staging: maile lądują w Mailpit zamiast w skrzynce, serwer logowania i baza są lokalne, dane są tylko Twoje. Po merge i tak może przyjść sprawdzenie zmiany ([sekcja 14](#14-sprawdzenie-zmiany-na-stagingu)).

### Środowisko

Instrukcja uruchomienia jest w repozytorium: https://github.com/koniecdev/LotroKoniecDev#run-the-tms-locally-dev. W skrócie: Docker Desktop i .NET SDK, potem `pwsh ./scripts/up.ps1`, jednorazowo `dotnet dev-certs https --trust`, a na końcu trzy aplikacje w osobnych terminalach — logowanie (`src/AuthSystem/LotroKoniecDev.AuthSystem.API`), TMS (`src/TranslationSystem/LotroKoniecDev.TranslationSystem.API`) i frontend (`src/Frontend/LotroKoniecDev.Frontend`) → https://localhost:7017.

- **Sprawdzasz dokładnie ten commit, którego dotyczy prośba.** Przed startem: `git fetch`, `git switch <branch z PR>`, `git pull`. Skrót commita (`git rev-parse --short HEAD`) idzie do nagłówka review. Właściciel dopisał poprawkę → pobierasz ją, zanim zaczniesz retest.
- **Konto zakładasz lokalnie.** Lokalny stack ma własny serwer logowania i własną bazę, więc konto ze stagingu tu nie działa. Maile (np. potwierdzenie konta) czytasz w Mailpit: http://localhost:8025.
- **Konto admina i pliki `exported.txt`**, jeśli kroki ich wymagają, dostarcza właściciel — brak = `BLOCKED`.

### Sekrety

Do lokalnego stacku LOTRO **nie potrzebujesz żadnego sekretu od właściciela** — `scripts/up.ps1` sam tworzy lokalny plik `.env` z wartościami do pracy na własnym komputerze. Ten plik zostaje u Ciebie: nie commitujesz go i nie wklejasz jego zawartości do review ani do asystenta. Gdyby ktoś poprosił Cię o sekret ze stagingu albo produkcji do pracy lokalnej, to pomyłka — napisz do właściciela.

### Kształt review

Review wysyłasz z PR: zakładka **Files changed** → przycisk review (*Review changes* / *Submit review*) → treść → werdykt → wysłanie. Linie kroków piszesz tak samo jak w [sekcji 14](#kształt-komentarza); inne są nagłówek, commit zamiast godziny i opis błędu.

````markdown
## Pre-merge check — 2026-09-13 — @kyomeo

**Environment:** local stack (`scripts/up.ps1` + auth, TMS and frontend on the host, https://localhost:7017) — commit `e4129a6` — Firefox 155 / Windows 11
**Scope:** all 5 steps of "How to check on staging"
**Result:** 4 PASSED / 1 FAILED / 0 BLOCKED / 0 NOT RUN

- Step 1 PASSED
- Step 2 PASSED
- Step 3 FAILED
  - Steps to reproduce: sign in, open `/account`, change the e-mail address and confirm it from the mail in Mailpit.
  - Actual: the message „Adres e-mail Twojego konta został zmieniony” is shown in a red box.
  - Expected (PR body, step 3): a green success message.
  - ![screenshot](https://github.com/user-attachments/assets/…)
- Step 4 PASSED — one-time
  - ![screenshot](https://github.com/user-attachments/assets/…)
- Step 5 PASSED

**Hint (not verified):** the message seems to be rendered with the error style.
**Conclusion:** the e-mail change works; only the success message looks like an error.
````

### Czym różni się od sprawdzenia na stagingu

- **`FAILED` nie dostaje zgłoszenia.** Tego błędu nie ma na `main`, więc nie ma czego zgłaszać: kroki, `Actual`, `Expected` i dowód idą do review, pod linię kroku. Właściciel poprawia go w tym samym PR.
- **Wyjątek: błąd, który już jest na `main`.** Podejrzewasz, że jest starszy niż PR? Sprawdź go na stagingu. Powtarza się tam → normalne zgłoszenie ([sekcja 8](#8-zgłaszanie-błędu)) i jego numer w linii. Nie masz jak sprawdzić → napisz to w review wprost; właściciel zdecyduje.
- **`Scope`** mówi, które kroki przeszedłeś. Przy reteście zwykle nie wszystkie.

### Werdykt

| Wynik kroków ze `Scope` | Werdykt w GitHubie |
|---|---|
| wszystkie `PASSED` | **Approve** |
| choć jeden `FAILED` | **Request changes** |
| nic `FAILED`, ale coś `BLOCKED` albo `NOT RUN` | **Comment** — w `Conclusion` napisz, czego brakuje |

- **Approve to nie merge.** Merge robi właściciel. Twoje Approve jest werdyktem testera, który właściciel czyta przed merge.
- **Retest po poprawce:** właściciel pisze pod PR, co zmienił i które kroki powtórzyć, i ponownie prosi Cię o review. Robisz **nowe review** — nie edytujesz starego — z nowym commitem w nagłówku i `Scope` ograniczonym do tych kroków. Jedno review = jeden przebieg, jak raport w [sekcji 5](#5-raport-z-przebiegu).
- **Numery kroków się nie przesuwają.** Gdy poprawka wymaga nowego kroku, właściciel dopisuje go na końcu listy, więc numer z Twojego pierwszego review dalej wskazuje ten sam krok.

---

## Środowisko i konta (LOTRO — staging)

| | |
|---|---|
| **Aplikacja** | https://staging.lotro-translator.pl |
| **Logowanie, rejestracja, linki z maili** | https://auth.staging.lotro-translator.pl |
| **Konto tłumacza** | rejestrujesz sam, na **prawdziwą skrzynkę**, do której masz dostęp — staging wysyła prawdziwe maile |
| **Konto admina** | wydaje właściciel; jest jedno, nie da się go nadać samodzielnie |
| **Role** | tylko `Admin` i `Translator` |
| **Pliki `exported.txt`** | dostarcza właściciel — nie da się ich wygenerować z przeglądarki |

**O mailach ze stagingu:** wychodzą przez Brevo. Nadawca wygląda jak `@…brevosend.com`, a na dole maila jest stopka z wypisem. **To jest normalne i nie jest błędem.** Zaglądaj też do spamu.

**Podpowiedź:** jeśli scenariusz wymaga dwóch adresów, użyj aliasu z plusem — `ty+lotro-a@gmail.com` i `ty+lotro-b@gmail.com` to dla aplikacji dwa różne adresy, a maile lądują w jednej skrzynce.
