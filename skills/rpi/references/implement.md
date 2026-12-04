# Faza IMPLEMENT

Cel: zrealizować zatwierdzony `PLAN.md` slice po slice'ie, autonomicznie. Akceptację
człowieka zastępują testy i przegląd kodu. Pełny build i wszystkie testy lecą raz, w
weryfikacji końcowej, bo są drogie. Nic ponad plan.

## Przed pierwszym slice'em

Upewnij się, że jesteś na branchu zadania z `STATE.md` i że commit bazowy jest zapisany
(`references/git-jira.md`, sekcja 3). Jeśli brancha nie ma, utwórz go teraz.

## Pętla dla każdego slice'a

1. **Start.** W `TASKS.md` oznacz slice jako bieżący. W `STATE.md` ustaw `Bieżący slice`.
2. **Sprawdź, zanim użyjesz.** Każdą klasę, metodę i pole, z którego korzystasz, najpierw
   otwórz i potwierdź jego sygnaturę.
3. **Implementuj** minimalny kod spełniający cel slice'a i testy przewidziane w planie.
4. **Back pressure: tylko testy slice'a.** Uruchom wyłącznie testy jednostkowe dodane
   lub zmienione w tym slice'ie, w obrębie jego modułu (komenda z `PLAN.md`, np.
   `mvn -pl <moduł> test -Dtest=<KlasaTest>`). **Nie** uruchamiasz pełnego builda, całego
   zestawu testów ani testów integracyjnych (Testcontainers). To dzieje się raz, w
   weryfikacji końcowej.
   - Slice przejściowy (oznaczony w planie): uruchom tylko te testy slice'a, które da się
     skompilować, albo pomiń ten krok i odnotuj to w „Dowodach”. Następny slice musi
     przywrócić stan zielony.
   - Wynik (komenda, liczba testów, PASS/FAIL) zapisz w sekcji „Dowody” w `TASKS.md`.
   - Porażka: popraw **kod**, nie test. Test zmieniasz tylko wtedy, gdy był błędny, i
     wyjaśniasz to w `REVIEW.md`.
   - Po 3 nieudanych próbach w tym slice'ie: warunek stopu nr 4.
5. **Self-check przed zamknięciem slice'a:**
   - diff dotyka tylko plików z planu (wyjątek: trywialne skutki uboczne, np. import),
   - brak kodu debugowego, zakomentowanego kodu i TODO bez uzasadnienia,
   - brak sekretów i danych wrażliwych w logach,
   - przeczytaj swój diff tak, jakbyś widział go pierwszy raz. Jeśli coś się nie czyta
     liniowo, uprość to teraz.
6. **Weryfikacja slice'a** według sekcji „Weryfikacja slice'a” w `references/verify.md`
   (świeży kontekst, tylko diff tego slice'a). Napraw znaleziska BLOKUJĄCE i WAŻNE,
   ponownie uruchom testy slice'a. Wszystko to dzieje się przed commitem lub stage'owaniem,
   więc poprawki są częścią tego samego slice'a.
7. **Notatka do `REVIEW.md`.** Dopisz sekcję slice'a według szablonu z
   `references/verify.md`: co i dlaczego, pliki, na co patrzeć uważnie, odstępstwa, wynik
   weryfikacji.
8. **Commit albo stage** według pola `Commity` (`references/git-jira.md`, sekcja 4):
   - `po każdym slice'ie`: `git add <pliki slice'a>` i commit `<KLUCZ>: slice <N> –
     <name in English>`. Hash zapisz w „Dowodach”.
   - `jeden na końcu`: tylko `git add <pliki slice'a>`. Commit powstanie po weryfikacji
     końcowej.
   Nie pushujesz.
9. **Zamknięcie.** Odhacz slice w `TASKS.md`, zaktualizuj `STATE.md` i **od razu** przejdź
   do następnego slice'a.

## Odstępstwa od planu

| Rodzaj | Działanie |
|--------|-----------|
| Bez wpływu na zachowanie i kontrakty (nazwa prywatnej metody, dodatkowy helper, kolejność kroków) | Rób i odnotuj w `REVIEW.md` → „Odstępstwa od planu”. |
| Zmienia zachowanie, kontrakt, zakres lub zależności | Warunek stopu nr 1, 2 albo 3. `PLAN.md` nie zmieniasz sam. |

## Po ostatnim slice'ie

Ustaw fazę `VERIFY` i przejdź do sekcji „Weryfikacja końcowa” w `references/verify.md`.
Nie pytasz o zgodę.
