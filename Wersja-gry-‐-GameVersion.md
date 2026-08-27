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

O kolejności wersji decyduje data rejestracji: **"starsza wersja" znaczy "wpisana wcześniej"**, a nie "z niższym numerem".

## Trzy statusy

- **Unprocessed** — nieogarnięta. Wiemy, że taka wersja wyszła, ale nie wgraliśmy jeszcze dla niej tekstów z gry.
- **Processed** — mamy dla niej teksty i tłumaczenia są przeliczone. Takich wersji w bazie jest wiele, to cała nasza historia. Ta najnowsza z nich to po prostu aktualna wersja gry.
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
- Numer wersji może mieć maksymalnie 12 znaków.
- Zera z przodu też są wycinane: wpisane `047` zapisze się jako `47`.
