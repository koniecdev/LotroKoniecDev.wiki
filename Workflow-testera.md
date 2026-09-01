# Workflow testera

Ta strona jest **jedynym źródłem prawdy** o tym, jak pracujemy przy testach manualnych. Jeżeli ktoś powiedział Ci coś innego na Discordzie, w komentarzu albo pół roku temu — **wygrywa ta strona**. Jeżeli czegoś tu nie ma, napisz o to pytanie w komentarzu do ticketu, a odpowiedź wyląduje tutaj.

Testujemy **wyłącznie na środowisku staging**, **wyłącznie przez przeglądarkę**. Nie potrzebujesz repozytorium, Dockera ani niczego instalować.

## 0. Zanim zaczniesz sesję testów

**Wklej tę stronę do swojego asystenta (Gemini, ChatGPT, Claude — obojętnie), zanim wkleisz mu ticket.** Otwórz ją, `Ctrl+A`, `Ctrl+C`, wklej w rozmowie jako pierwszą wiadomość. Robisz to raz na sesję, nie raz na ticket.

Asystent bez tej strony zgaduje — i zgaduje źle. Podpowie „sprawdź zakładkę Network" (u nas nic tam nie ma), wymyśli status, którego nie mamy, napisze raport po polsku zamiast po angielsku albo każe Ci założyć zgłoszenie na rzecz zamierzoną. Ticket opisuje **co** sprawdzić; ta strona mówi **jak** to zaraportować. Ticket nie powtarza tych zasad i nie będzie ich powtarzał.

**Nie pozwól asystentowi przerabiać linków.** Adresy wklejaj gołe: `https://…`. Gemini potrafi zawinąć każdy URL w `google.com/search?q=…` i podwoić nawiasy markdown — taki link w zgłoszeniu jest martwy.

---

## 1. Słownik — przeczytaj raz, wróć gdy trzeba

| Nazwa | Co to jest | Kto to tworzy |
|---|---|---|
| **Ticket QA** | Zgłoszenie na GitHubie z etykietą `qa`, tytuł `QA-FE-nn: ...`. To Twoje zadanie. Zawiera scenariusze do wykonania. | właściciel |
| **Scenariusz** (`S01`, `S02`…) | Jeden obszar do przetestowania, np. „Zmiana adresu e-mail”. Grupuje kilka kroków. **Nieobowiązkowy** — krótki ticket bywa samą listą kroków, bez podziału na scenariusze. | właściciel |
| **Test case** (`TC01`, `TC02`…) | Jeden konkretny krok. To najmniejsza rzecz, która może dostać status. Numer jest unikalny w całym tickecie i nie zmienia się, gdy ticket zostanie poprawiony — patrz [sekcja 5](#5-arkusz-testowy). | właściciel |
| **AC** (*Acceptance criteria*, „Kryteria akceptacji”) | Sekcja na **dole** ticketu. Podsumowanie: co musi być prawdą, żeby cały ticket uznać za zaliczony. To **nie** jest lista kroków do wykonania — zaznaczasz ją dopiero przy zamykaniu. | właściciel |
| **Arkusz testowy** | Twój arkusz Google z przebiegiem testów. Jeden arkusz = jeden ticket QA. | **tester** |
| **Bug ticket** | Osobne zgłoszenie na GitHubie z etykietą `type-bug`. Jeden błąd = jedno zgłoszenie. | **tester** |
| **Etykieta `qa-blocked`** | Znacznik: „ten przebieg stoi, bo czegoś brakuje od właściciela”. | **tester** |
| **Retest** | Ponowne sprawdzenie po naprawie. Trafia do ticketu buga, nie do starego ticketu QA. | właściciel zleca |

**Zapamiętaj jedno zdanie:** *scenariusze wykonujesz krok po kroku, AC podsumowujesz na koniec — i tylko to, co sam pokryłeś.*

---

## 2. Przebieg pracy — od początku do końca

```
1. Dostajesz ticket QA
2. Czytasz go w całości  →  czegoś brakuje?  →  etykieta qa-blocked + komentarz
3. Tworzysz arkusz i wklejasz link w komentarzu
4. Wykonujesz test case'y i wpisujesz wyniki do arkusza
5. Każdy FAILED  →  osobny ticket buga
6. Zaznaczasz checkboxy przy tym, co PASSED
7. Piszesz komentarz podsumowujący
8. Zamykasz ticket QA — zgłoszone bugi żyją dalej osobno
```

Rozwinięcie każdego kroku jest niżej.

### Krok 1–2: zanim zaczniesz klikać

Przeczytaj **cały** ticket. Sprawdź, czy masz wszystko, czego wymaga: konto, drugą skrzynkę e-mail, telefon, plik od właściciela.

Czegoś brakuje? **Nie improwizuj i nie szukaj zamiennika.** Nadaj ticketowi etykietę `qa-blocked` (masz do tego uprawnienia) i napisz w komentarzu, czego dokładnie brakuje. Właściciel to zobaczy na swojej liście i dostarczy. Resztę scenariuszy możesz normalnie wykonać.

Czytając ticket, zaznacz sobie od razu, które kroki są **jednorazowe** — import, usunięcie, zmiana statusu. Te kroki wymagają dowodu (screenshota) **także przy `PASSED`** — zasada jest w [sekcji 5](#dowód--kiedy-jest-obowiązkowy). Lepiej wiedzieć przed startem niż żałować po.

### Krok 3: arkusz

Zakładasz arkusz Google **na starcie, nie na końcu**, i od razu wklejasz link w komentarzu do ticketu. Szczegóły: [sekcja 5](#5-arkusz-testowy).

### Krok 4–5: wykonanie

Idziesz test case po test casie, po kolei. Do arkusza wpisujesz status i to, co **naprawdę zobaczyłeś** — nie to, co powinno się pojawić. Gdy coś nie zgadza się z ticketem, zajrzyj najpierw do [sekcji 10 — pułapki](#10-pułapki-które-już-nas-kosztowały).

### Krok 6–7: raport

Zaznaczasz checkboxy ([sekcja 3](#3-checkboxy--kto-co-zaznacza)) i piszesz komentarz podsumowujący ([sekcja 7](#7-komentarze--co-i-kiedy-pisać)).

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
- **`FAILED` zostawiasz niezaznaczone.** Wynik jest w arkuszu i w tickecie buga — checkbox nie jest do tego.
- **`BLOCKED` zostawiasz niezaznaczone.** Plus etykieta `qa-blocked` i komentarz.
- **Nigdy nie odznaczasz cudzej pracy** przy retestach ani przy poprawkach ticketu.
- **AC oznaczonych `(owner-assisted)` lub `(owner-only)` nie zaznaczasz.** Nie wykonałeś ich, więc nie masz czym ich potwierdzić. Odhaczony warunek, którego nikt nie sprawdził, jest gorszy niż pusty — wygląda jak dowód, a nim nie jest.

Checkbox nie odróżnia „nie zdałem” od „nie mogłem wykonać”. Od tego jest arkusz i komentarz — dlatego sam checkbox nigdy nie wystarczy.

---

## 4. Statusy — cztery, ani jednego więcej

| Status | Znaczenie | Co musisz zrobić |
|---|---|---|
| `PASSED` | Wykonane, wynik zgodny z oczekiwaniem. | Zaznacz checkbox w tickecie. |
| `FAILED` | Wykonane, wynik inny niż oczekiwany. | Wpisz do kolumny „Rzeczywisty rezultat”, załóż ticket buga, wpisz jego numer do arkusza. |
| `BLOCKED` | **Nie dało się wykonać** — brakuje konta, pliku, danych, roli. | Napisz czego brakuje, nadaj ticketowi `qa-blocked`, napisz komentarz. |
| `NOT RUN` | Nie wykonane z Twojej decyzji — np. krok `(owner-assisted)`, albo zabrakło czasu. | Napisz powód w kolumnie „Uwagi”. |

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

## 5. Arkusz testowy

### Gdzie jest mój arkusz?

**Nie ma „Twojego” stałego arkusza.** Zakładasz nowy dla każdego ticketu QA. Tak działa to od początku i tak zostaje: jeden ticket = jeden arkusz = jeden przebieg testów.

Dzięki temu arkusz jest zamkniętym raportem z jednego przebiegu, z datą i wersją aplikacji — a nie rosnącym plikiem, w którym po miesiącu nikt nie odróżni, co było testowane kiedy.

### Jak go założyć

1. Google Sheets → nowy arkusz.
2. Nazwa: `QA-FE-24 — kyomeo — 2026-08-21` (numer ticketu — Twój nick — data startu).
3. Dwie zakładki: **`Przebieg`** i **`Podsumowanie`**.
4. Udostępnianie: **„Każdy, kto ma link — Przeglądający”**. Link trafia do publicznego zgłoszenia na GitHubie.
5. Wklej link w komentarzu do ticketu, zanim zaczniesz testować.

> **Nigdy nie wklejaj do arkusza haseł, tokenów ani linków aktywacyjnych z maila.** Adresy e-mail używane w teście maskuj: `you+lotro-a@…`.

### Zakładka `Przebieg` — kolumny

Skopiuj ten wiersz nagłówka do arkusza:

```
Test ID	Scenariusz	Warunki wstępne	Kroki	Oczekiwany rezultat	Rzeczywisty rezultat	Status	Środowisko	Dowód	Bug	Uwagi
```

| Kolumna | Co wpisujesz | Uwagi |
|---|---|---|
| **Test ID** | `QA-FE-24-TC06` | Numer ticketu + id kroku, **przepisane z ticketu**. Ten sam ciąg trafia potem do tytułu buga. |
| **Scenariusz** | `S03 — Zmiana adresu e-mail` | Przepisz z ticketu. Gdy ticket nie grupuje kroków, wpisz krótko, czego krok dotyczy. |
| **Warunki wstępne** | `Zalogowany, dostęp do dwóch skrzynek` | Co musi być prawdą, zanim zaczniesz krok. |
| **Kroki** | Przepisz treść `TC06` z ticketu. | Skracaj sensownie, nie zmieniaj znaczenia. |
| **Oczekiwany rezultat** | To, czego ticket wymaga. | Jedno zdanie. |
| **Rzeczywisty rezultat** | To, co **naprawdę** się stało. | Obowiązkowe przy `FAILED` **i przy `PASSED` kroku jednorazowego** (patrz niżej). Przy zwykłym, powtarzalnym `PASSED` możesz zostawić puste. |
| **Status** | `PASSED` / `FAILED` / `BLOCKED` / `NOT RUN` | Wielkimi literami, bez wariantów typu „ok”. |
| **Środowisko** | `Firefox 154 / Windows 11` albo `iPhone 17 / Safari` | Obowiązkowe przy `FAILED` — bez tego błąd może być nie do odtworzenia. |
| **Dowód** | Link do zrzutu ekranu lub skopiowany tekst komunikatu. | Obowiązkowe przy `FAILED` **i przy `PASSED` kroku jednorazowego** — zasada niżej. Cytuj komunikaty 1:1, razem z polskimi znakami. |
| **Bug** | `#719` | Numer zgłoszenia, które założyłeś dla tego `FAILED`. |
| **Uwagi** | `(owner-assisted) — pominięte` | Obowiązkowe przy `NOT RUN` — wpisz powód. Poza tym miejsce na krótkie notatki. |

**`Test ID` przepisujesz z ticketu — nie wymyślasz go sam.** Każdy checkbox w tickecie zaczyna się
od swojego id (`TC01`, `TC02`, …). Do arkusza wpisujesz numer ticketu i to id: `QA-FE-24-TC06`.

- **Id należy do kroku, a nie do jego miejsca na liście.** Numery nie zmieniają się, gdy ticket
  zostanie poprawiony: skasowany krok zostawia dziurę, a nowy dostaje pierwszy wolny numer. Dzięki
  temu `QA-FE-24-TC06` w tytule buga wskazuje ten sam krok także za miesiąc.
- **Nazwa scenariusza (`S01 — …`) nie wchodzi do `Test ID`.** Część ticketów grupuje kroki
  nagłówkami `### S01 — nazwa`, część nie. Grupa idzie do kolumny `Scenariusz`, a id zostaje jedno
  i zawsze wygląda tak samo: `QA-FE-nn-TCkk`.
- **Ticket bez id** (napisany, zanim ta zasada powstała): numerujesz po kolei — `TC01` to pierwszy
  checkbox — i **piszesz o tym w komentarzu startowym**, żeby było wiadomo, skąd wzięły się numery.

Przykład wypełnionego wiersza:

| Test ID | Scenariusz | Status | Rzeczywisty rezultat | Środowisko | Bug |
|---|---|---|---|---|---|
| `QA-FE-24-TC06` | S03 — Zmiana e-maila | `FAILED` | Adres zmienił się poprawnie, ale komunikat „Adres e-mail Twojego konta został zmieniony” jest w czerwonej ramce. Sesja nie została zamknięta. | Firefox 154 / Windows 11 | #719 |

### Dowód — kiedy jest obowiązkowy

Dowód jest obowiązkowy w dwóch sytuacjach:

1. **Zawsze przy `FAILED`** — jak dotąd, bez zmian.
2. **Przy `PASSED`, gdy krok jest jednorazowy** — czyli zmienia albo niszczy stan aplikacji:
   import, usunięcie wiersza, zmiana statusu. Taki krok zużywa własne warunki wstępne — po
   zakończeniu przebiegu nie da się już pokazać, jak było „przed”.

Reguła kciuka: **jeśli jutro nie da się tego pokazać drugi raz jednym kliknięciem — screenshot
dziś.** Zwykły `PASSED` (otwarcie strony, walidacja formularza, treść listy) dowodu nie
potrzebuje — aplikacja sama pokaże to jutro za darmo.

Przy kroku jednorazowym **„Rzeczywisty rezultat” też przestaje być opcjonalny** — wpisz, co
zobaczyłeś, oprócz linku w kolumnie `Dowód`.

**Formy dowodu:**

- **Screenshot** — domyślna forma. Najtańszy w zrobieniu i najtańszy w przejrzeniu.
- **Nagranie ekranu** — akceptowane przy przepływach wielokrokowych, np. imporcie, który trwa
  kilka minut. Nie zastępuje screenshotów tam, gdzie jeden obraz wystarczy.

**Gdzie trzymać dowody:** załóż folder na Google Drive o nazwie **takiej samej jak arkusz**
(`QA-FE-nn — nick — data`), udostępnij „Każdy, kto ma link — Przeglądający” i wklejaj do kolumny
`Dowód` linki do plików z tego folderu. Jeden przebieg = jeden arkusz = jeden folder. Obowiązuje
ta sama zasada co przy arkuszu: **żadnych haseł, tokenów ani linków aktywacyjnych na zrzutach**,
adresy e-mail maskuj.

### Zakładka `Podsumowanie` — nagłówek przebiegu i liczby

To jest ta część, która robi różnicę: raport z przebiegu, a nie sama lista kroków.

| Pole | Przykład |
|---|---|
| Ticket QA | `#701 — QA-FE-24` |
| Tester | `@kyomeo` |
| Środowisko | `https://staging.lotro-translator.pl` |
| Przeglądarki / urządzenia | `Firefox 154 (Win 11)`, `iPhone 17 / Safari` |
| Data startu / zakończenia | `2026-08-20` / `2026-08-21` |
| Test case'ów łącznie | `18` |
| PASSED / FAILED / BLOCKED / NOT RUN | `16 / 2 / 0 / 0` |
| Wykonane (PASSED + FAILED) | `18` |
| **Pass rate** | `89%` |
| Zgłoszone błędy | `#719` |
| Wniosek | jedno–dwa zdania: czy obszar nadaje się do wydania |

Liczby licz formułami, nie ręcznie — ręczne psują się przy każdej poprawce:

```
=COUNTIF(Przebieg!G:G;"PASSED")
=COUNTIF(Przebieg!G:G;"FAILED")
Pass rate:  =COUNTIF(Przebieg!G:G;"PASSED") / (COUNTIF(Przebieg!G:G;"PASSED")+COUNTIF(Przebieg!G:G;"FAILED"))
```

*(W polskiej wersji Arkuszy funkcja nazywa się `LICZ.JEŻELI`. Kolumna `G` to `Status` — sprawdź, czy u Ciebie też.)*

**Pass rate liczymy tylko z wykonanych kroków.** `BLOCKED` i `NOT RUN` nie wchodzą do mianownika — nie zostały wykonane, więc nie mówią nic o jakości aplikacji.

---

## 6. Zamykanie — kto co zamyka

| Zgłoszenie | Kto zamyka | Kiedy |
|---|---|---|
| **Ticket QA** (`qa`) | **tester** | gdy przebieg jest zaraportowany i nic nie jest `BLOCKED` |
| **Ticket buga** (`type-bug`) | **właściciel** | gdy poprawka jest wdrożona **i** retest zdany |
| **Epic** (`QA-FE-00`) | **właściciel** | po całej serii |

Zamykasz **swój przebieg**, nie cudzą pracę. Buga, którego zgłosiłeś, nie zamykasz **nigdy** — nawet gdy po naprawie sam sprawdziłeś, że działa. O tym decyduje właściciel, bo tylko on wie, czy poprawka jest wdrożona na wszystkich środowiskach.

### Zanim zamkniesz — trzy warunki

Ticket QA to zapis **wykonania testów**, a nie lista błędów do naprawy. Możesz go zamknąć, gdy:

1. każdy test case ma status,
2. każdy `FAILED` ma własny ticket buga,
3. jest komentarz podsumowujący z linkiem do arkusza.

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

**Id kroku cytujesz 1:1 z ticketu** — tak samo w komentarzu, jak w tytule buga. Nie skracasz go
i nie przenumerowujesz pod swój arkusz: to jest ten ciąg, po którym właściciel odnajdzie krok.

W tickecie QA piszesz dokładnie trzy rodzaje komentarzy.

**1. Start — link do arkusza** (przy rozpoczęciu):

```markdown
Start. Test sheet: <link>
```

**2. Pytanie** — zawsze, gdy coś wygląda dziwnie, a nie jesteś pewien, czy to błąd. Jeden taki komentarz jest tańszy niż zgłoszenie, które okaże się działaniem zamierzonym. Puste komunikaty przy logowaniu i publiczne linki do pobierania **zwykle są celowe** — zapytaj, które to.

**3. Podsumowanie** (na koniec):

```markdown
Run complete.

Sheet: <link>
Result: 16 PASSED / 2 FAILED / 0 BLOCKED / 0 NOT RUN — pass rate 89%
Environment: Firefox 154 (Win 11), iPhone 17 / Safari

Failed:
- TC06 → #719
- TC07 → #686 (same session issue)

Blocked: none
```

### Czego **nie** robić w komentarzach

- **Nie opisuj tam znalezionego błędu.** Komentarz w tickecie QA ginie. Błąd = osobne zgłoszenie, zawsze.
- **Nie wklejaj samego arkusza jako całego raportu.** Arkusz jest dowodem, komentarz jest raportem. Muszą być oba.

---

## 8. Zgłaszanie błędu

### Zanim założysz zgłoszenie

1. Czy to na pewno błąd, a nie działanie zamierzone? Jak masz wątpliwość — **najpierw pytanie w komentarzu**. Wyjątek: **niespójność wewnątrz produktu to zawsze błąd** i zakładasz zgłoszenie bez pytania — regulamin mówiący co innego, niż robi aplikacja, dwa ekrany z różnymi zasadami, e-mail obiecujący coś, czego w UI nie ma. Cytujesz obie strony i piszesz, która Twoim zdaniem jest prawdziwa.
2. Czy taki błąd już nie istnieje? Sprawdź: `is:issue label:type-bug` i poszukaj po słowie kluczowym.
3. Czy umiesz to powtórzyć? Spróbuj drugi raz, najlepiej po odświeżeniu strony.

### Kształt zgłoszenia

- **Tytuł:** `BUG: QA-FE-24-TC06 — Success message after e-mail change is red instead of green`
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
```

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

---

## 11. Rytm pracy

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
Sam, zaraz po komentarzu podsumowującym — o ile każdy krok ma status i żaden nie jest `BLOCKED`.

**Czy mogę zamknąć buga, którego sam zgłosiłem?**
Nie. Bugi zamyka właściciel, po wdrożeniu poprawki i zdanym reteście.

**Zgłosiłem błąd — czy mam czekać z zamknięciem ticketu QA na poprawkę?**
Nie. Przebieg jest wykonany, więc zamykasz ticket QA. Błąd żyje we własnym zgłoszeniu i to je zamknie właściciel.

**Gdzie jest mój arkusz?**
Zakładasz nowy do każdego ticketu. Nazwa: `QA-FE-nn — nick — data`. Link wklejasz w komentarzu na starcie.

**Co ma być w arkuszu?**
Dwie zakładki. `Przebieg` — jedenaście kolumn z [sekcji 5](#5-arkusz-testowy). `Podsumowanie` — nagłówek przebiegu i liczby.

**Wystarczy sam arkusz, bez zaznaczania w tickecie?**
Nie. Arkusz jest dowodem, ticket jest zapisem stanu. Muszą być oba.

**Czy prawdziwi testerzy używają arkuszy, czy to nasza prowizorka?**
Używają, masowo. W ankietach branżowych arkusze od lat są na szczycie odpowiedzi „w czym zarządzacie
testami" — przed większością nazwanych narzędzi. Dedykowane systemy (Xray, TestRail, Zephyr) siedzą
głównie tam, gdzie ktoś z zewnątrz może zażądać dowodu: medycyna, finanse, automotive, duże
zespoły. Sporo nowoczesnych zespołów produktowych nie ma żadnego — testy siedzą w kodzie, reszta
w ticketach. Wrażenie „wszyscy mają Xraya" bierze się z ogłoszeń o pracę, a te wymieniają narzędzia,
żeby filtrować kandydatów, nie żeby opisać rzeczywistość.

**To dlaczego arkusz tak uwiera?**
Bo skleja **definicję** testu z jego **wynikiem** w jednym pliku, który kopiujesz na każdy przebieg.
Historia się nie odkłada, stary arkusz gnije, a wiedza zostaje w głowie tego, kto klikał. To jest
prawdziwy problem i nie jest Twoim wymysłem. My rozcinamy to inaczej niż płatne narzędzie, ale w tym
samym miejscu: kroki żyją w tickecie QA, wynik w checkboxach i komentarzu, dowód w komentarzu.
Ticket zamykasz raz i już go nie edytujesz — dlatego zostaje z niego zapis, a nie snapshot.

**Krok przeszedł (`PASSED`) — czy muszę robić screenshot?**
Zależy od kroku. Powtarzalny (otwarcie strony, walidacja) — nie. Jednorazowy (import, usunięcie,
zmiana statusu) — tak, screenshot do folderu na Drive i link w kolumnie `Dowód`.
Reguła kciuka: jeśli jutro nie da się tego pokazać drugi raz jednym kliknięciem — screenshot dziś.

**Znalazłem coś dziwnego, ale poza zakresem mojego ticketu. Co robię?**
Zakładasz normalne zgłoszenie buga. W polu `Affects` piszesz „found while testing #701, outside its scope”.

**Powtórzyłem test po naprawie i teraz działa. Gdzie to zapisać?**
W komentarzu do **ticketu buga**, nie do starego ticketu QA.

**Krok jest oznaczony `(owner-assisted)`. Mam go spróbować?**
Nie. `NOT RUN` i idziesz dalej.

**Aplikacja robi coś innego, niż mówi ticket. Błąd czy nie?**
Najpierw pytanie w komentarzu. Ticket bywa nieaktualny częściej niż aplikacja.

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
     z ticketu do arkusza, do tytułów bugów i do innych ticketów, więc przenumerowanie po cichu
     psuje wszystkie te odwołania. Dziura jest nieszkodliwa, powtórzony numer nie jest.
   - **Grupowanie w `### S01 — nazwa` jest opcjonalne.** Pomaga na długim tickecie z kilkoma
     obszarami (tak zrobiono w `QA-FE-24`); na krótkim, jednowątkowym tickecie to zbędny
     ceremoniał. Nazwa grupy **nie wchodzi do id** — pełny identyfikator kroku to zawsze
     `QA-FE-nn-TCkk`.

   Kroki niewykonalne z przeglądarki oznaczasz
   `_(owner-assisted — SKIP unless the owner runs it)_`.
5. **`## Acceptance criteria`** — podsumowanie na dole. To nie jest lista kroków do wykonania —
   patrz [sekcja 1](#1-słownik--przeczytaj-raz-wróć-gdy-trzeba).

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
- **Kroki jednorazowe możesz oznaczyć jako wymagające dowodu.** Autor ticketu może dopisać przy
  konkretnym TC „screenshot → kolumna `Dowód`” (tak robi to np. `QA-FE-27` przy krokach
  „przed” i „po”). To tylko podkreślenie — domyślna zasada z
  [sekcji 5](#dowód--kiedy-jest-obowiązkowy) obowiązuje także wtedy, gdy nic nie jest oznaczone.
- **Oceniaj zachowanie, nie brzmienie.** Nie cytuj w tickecie komunikatów, które pojawiają się
  dopiero **po wykonaniu akcji** — pisząc ticket, nie masz jak ich zweryfikować, a to one zmieniają
  się najczęściej. Wolno cytować **statyczne etykiety widoczne na stronie**: nazwę strony, napis na
  przycisku, nagłówek kolumny. Zamiast „pojawia się komunikat »Hasło zostało zmienione«” napisz
  „pojawia się potwierdzenie zmiany hasła”.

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
