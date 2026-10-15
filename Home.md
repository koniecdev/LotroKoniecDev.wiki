# LotroKoniecDev — wiki

Dokumentacja biznesowa projektu: jak działa produkt i jak testujemy. Pełna lista stron jest z prawej strony.

## Dla testerów

**[Workflow testera](Workflow-testera)** — jedyne źródło prawdy o tym, jak testujemy: statusy, checkboxy, raport z przebiegu w komentarzu, zgłaszanie błędów, kto co zamyka.

Zanim zapytasz o cokolwiek związanego z przebiegiem testów — sprawdź tam. Jeśli odpowiedzi nie ma, zadaj pytanie w komentarzu do ticketu, a odpowiedź trafi na tę stronę.

## Konto użytkownika

**[Rejestracja i zmiana adresu e-mail](Rejestracja-i-zmiana-adresu-e-mail)** — co odpowiadają oba formularze i jakie maile przychodzą. Żaden z nich nie mówi obcej osobie, czy adres ma już konto.

## Jak działa produkt — czytaj w tej kolejności

Pięć stron niżej to jedna historia pocięta na kawałki. Czytane od góry do dołu składają się na cały cykl życia tekstu w projekcie, a każda następna zakłada, że znasz poprzednią.

Cały cykl w skrócie:

```
SSG wypuszcza patch do gry
  → admin rejestruje nową wersję w TMS
  → admin robi eksport tekstów z gry (exported.txt) i wgrywa go do tej wersji
  → import porównuje plik z bazą i każdemu tekstowi przypisuje status
  → tłumacze tłumaczą, recenzenci zatwierdzają
  → zatwierdzone wiersze trafiają do pliku dla graczy, a Patcher wgrywa je do gry
```

1. **[Czym jest exported.txt](Import-eksportu-z-gry-(exported.txt))** — zacznij tutaj. Skąd biorą się teksty gry, czym różni się TMS od Patchera i co znaczy każda kolumna wiersza. Kolejne strony używają tych pojęć i nie tłumaczą ich drugi raz.
2. **[Wersja gry — GameVersion](Wersja-gry-‐-GameVersion)** — po co w ogóle unieważniamy tłumaczenia: SSG zmienia angielski, a stary polski zaczyna kłamać. Do tego numeracja wersji, trzy statusy i powód, dla którego wersję wpisuje człowiek, a nie automat.
3. **[Import exported.txt do TMS](Import-do-TMS)** — sam moment wgrania pliku: kto ma do tego prawo, co system sprawdza, kiedy odrzuca całość i co admin widzi po imporcie.
4. **[Mechanizm diff](Mechanizm-diff)** — co import zrobił z pojedynczym tekstem: cztery statusy tłumaczenia i los tekstu nowego, zmienionego, usuniętego i przywróconego.
5. **[Opóźniony import](Opóźniony-import)** — domknięcie: co się dzieje w oknie między patchem SSG a wgraniem pliku. Gracz nie traci nic, tłumacz traci część pracy do obejrzenia drugi raz — i dlaczego akurat tak.

Jeśli szukasz jednej konkretnej rzeczy, nie musisz czytać po kolei. Każda strona kończy się listą **Powiązane artykuły**, więc równie dobrze wchodzi się w to z dowolnego miejsca.
