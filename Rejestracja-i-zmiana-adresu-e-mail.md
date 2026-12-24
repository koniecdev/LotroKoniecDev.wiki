# Rejestracja i zmiana adresu e-mail

Ta strona mówi, co odpowiada formularz rejestracji i formularz zmiany adresu e-mail, i jakie maile wtedy przychodzą. Najważniejsza zasada: **żaden z tych formularzy nie mówi obcej osobie, czy dany adres e-mail ma już konto.** Jeśli formularz odpowiada tak samo dla adresu z kontem i bez konta — to nie jest błąd, tylko celowe zachowanie.

## Dlaczego tak

Gdyby formularz mówił „ten adres ma już konto”, każdy mógłby nim sprawdzić, czy dana osoba korzysta z serwisu — wpisując po kolei cudze adresy. Dlatego odpowiedź na stronie jest zawsze ta sama, a informację dostaje tylko właściciel skrzynki, mailem.

## Rejestracja

Po wysłaniu poprawnie wypełnionego formularza strona **zawsze** pokazuje ten sam komunikat: „Sprawdź skrzynkę e-mail”. Co przychodzi na podany adres, zależy od tego, czy adres ma już konto:

| Adres | Co się dzieje | Mail na podany adres |
|---|---|---|
| Nowy (bez konta) | Powstaje nowe, nieaktywne konto | Link aktywacyjny („Potwierdź konto”) |
| Ma już konto | Nowe konto **nie** powstaje, istniejące się nie zmienia | Powiadomienie „Ten adres ma już konto” — ktoś próbował założyć konto na ten adres; jeśli to Ty, zaloguj się albo zresetuj hasło |
| Zwolniony przez zmianę adresu innego konta, dopóki działa link, który cofa tamto konto na ten adres (14 dni od zmiany) | Nowe konto **nie** powstaje | Żaden |

Inne odpowiedzi formularza (błąd na stronie, konto nie powstaje):

- **Zajęta nazwa użytkownika** — „Ta nazwa użytkownika jest już zajęta. Wybierz inną.” Nazwa użytkownika jest publiczna, więc ten komunikat jest w porządku. Nazwa jest sprawdzana przed adresem.
- **Hasło z wycieku danych** — „To hasło pojawiło się w wyciekach danych, wybierz inne.” — tak samo dla adresu z kontem i bez konta.
- **Za dużo prób na jedną skrzynkę** — „Na tę skrzynkę pocztową było ostatnio zbyt wiele prób rejestracji. Odczekaj kwadrans i spróbuj ponownie.” Limit to **3 próby na 15 minut na jedną skrzynkę**, liczone tak samo dla adresu nowego, zajętego i zwolnionego. Różne zapisy tej samej skrzynki Gmail (z kropkami, z `+dopiskiem`, `@googlemail.com`) liczą się jako jedna skrzynka.

Odpowiedź na rejestrację przychodzi **zawsze po około sekundzie**, także gdy adres ma już konto. To celowe: inaczej czas odpowiedzi zdradzałby, czy konto powstało.

## Zmiana adresu e-mail (Moje konto)

Zalogowany użytkownik podaje nowy adres i aktualne hasło. Gdy hasło się zgadza, a nowy adres różni się od obecnego, strona **zawsze** mówi, że link potwierdzający poszedł na nowy adres. Maile:

| Nowy adres | Mail na obecny adres | Mail na nowy adres |
|---|---|---|
| Wolny | Ostrzeżenie „Prośba o zmianę adresu e-mail” | Link potwierdzający (ważny 24 godziny) |
| Ma już konto | To samo ostrzeżenie | Powiadomienie „Ten adres ma już konto” — do właściciela tamtego konta, **bez linku** |
| Zwolniony przez zmianę adresu innego konta, dopóki działa link, który cofa tamto konto na ten adres | To samo ostrzeżenie | Żaden |

Zablokowany jest tylko adres, na który da się jeszcze cofnąć konto. Gdy konto zmieni adres dwa razy w ciągu 14 dni (z A na B, potem z B na C), link prowadzi na A, więc A jest zablokowany, a B jest wolny od razu (decyzja z 24.12.2026).

Ostrzeżenie na obecny adres przychodzi zawsze i zawsze pierwsze. Adres konta zmienia się dopiero po kliknięciu linku potwierdzającego.

Inne odpowiedzi formularza:

- **Złe hasło** — komunikat o nieprawidłowym haśle, nic nie jest wysyłane.
- **Nowy adres taki sam jak obecny** — komunikat o tym samym adresie (to Twój własny adres, więc nic tu nie jest ukrywane).
- **Za dużo próśb o zmianę na ten sam nowy adres** — limit **3 na 15 minut na skrzynkę nowego adresu**, niezależnie od tego, które konto prosi.

## Jak to testować

- Do sprawdzenia, co przychodzi przy adresie z kontem, potrzebujesz **dwóch skrzynek**, do których masz dostęp: jedną zakładasz konto, drugą próbujesz zarejestrować lub zmienić adres na tę pierwszą.
- Strona nigdy nie powie „konto już istnieje” — błędem jest dopiero sytuacja, w której powie.
- Dwa razy ten sam formularz z tym samym adresem w ciągu kwadransa to dwie z trzech prób limitu. Jeśli testujesz kilka scenariuszy na jednej skrzynce, licz się z komunikatem o limicie.
