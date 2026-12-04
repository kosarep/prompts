# Weryfikacja (po każdym slice'ie i końcowa) oraz BRAMKA R

Cel: znaleźć błędy, zanim zobaczy je człowiek, i złapać je jak najwcześniej, zanim kolejne
slice'y zaczną się na nich opierać. Weryfikator działa **adwersaryjnie**: zakłada, że
błędy są, i jego zadaniem jest je znaleźć, a nie potwierdzić, że jest dobrze.

Są dwa poziomy, które się nie dublują:

| | Weryfikacja slice'a | Weryfikacja końcowa |
|---|---|---|
| Kiedy | po back pressure każdego slice'a, przed commitem | po ostatnim slice'ie |
| Patrzy na | diff jednego slice'a i jego DoD | całość zadania |
| Szuka | błędów lokalnych: zakres, zmyślone API, bezpieczeństwo, czytelność, testy slice'a | kryteriów akceptacji i problemów między slice'ami |

## Zasady wspólne

- Uruchamiaj weryfikatora w świeżym kontekście (subagent), jeśli to możliwe. Bez
  subagenta stosujesz te same ograniczenia wobec siebie.
- Weryfikator **nie dostaje** rozumowania implementatora ani notatek z `REVIEW.md`.
- Każde znalezisko ma ważność, `ścieżka:linia` i proponowaną poprawkę.
- Ważność:
  - **BLOKUJĄCE**: błąd zachowania, niespełniony DoD, problem bezpieczeństwa, zmyślone API;
  - **WAŻNE**: wyjście poza zakres, brak testu przewidzianego w planie, fragment, który
    nie czyta się liniowo;
  - **DROBNE**: kosmetyka i kwestie gustu.
- **Naprawa:** jedna runda dla BLOKUJĄCYCH i WAŻNYCH, w zakresie planu. Potem ponownie
  testy (slice'a albo pełne, zależnie od poziomu), a weryfikator sprawdza tylko
  naprawione punkty.
  - BLOKUJĄCE nadal występuje: warunek stopu nr 4.
  - Poprawka wymaga wyjścia poza plan: warunek stopu nr 2.
  - **DROBNE** nie poprawiasz. Trafiają do `REVIEW.md` → „Do decyzji człowieka”, żeby nie
    mnożyć zmian.

## Weryfikacja slice'a

Weryfikator dostaje:
- sekcję tego slice'a z `PLAN.md` (cel, pliki, sygnatury, testy, DoD) oraz `task_desc.md`
  jako tło,
- diff zmian tego slice'a, jeszcze przed commitem lub stage'owaniem: `git diff HEAD` w
  trybie `po każdym slice'ie`, `git diff` w trybie `jeden na końcu`
  (`references/git-jira.md`, sekcja 4),
- wynik back pressure z `TASKS.md` i dostęp do repo, żeby czytać kod.

Weryfikator slice'a **niczego nie uruchamia**. To przegląd kodu: czyta diff, plan i wynik
testów slice'a.

Lista kontrolna:
1. **Logika i DoD slice'a.** Czy kod robi to, co zakłada slice? DoD spełnione, z dowodem
   (nazwa testu albo `ścieżka:linia`). Przy slice'ie przejściowym: czy plan na powrót do
   stanu zielonego w następnym slice'ie jest realny.
2. **Zakres.** Diff dotyka tylko tego, co przewiduje slice. Niczego z niego nie brakuje.
3. **Halucynacje.** Nieistniejące API, zmyślone pola lub property, złe sygnatury,
   biblioteki spoza zależności.
4. **Bezpieczeństwo** w zmienionym kodzie: autoryzacja, walidacja, injection, sekrety,
   dane wrażliwe w logach, połykane wyjątki.
5. **Prostota i czytelność.** Zbędne abstrakcje, martwy kod, zawiłe fragmenty.
6. **Testy slice'a.** Czy testują zachowanie, a nie tylko mocki? Czy są przypadki brzegowe
   i negatywne z planu?

Wynik dopisz do `VERIFY.md` jako sekcję „Slice <N>”. Brak znalezisk to poprawny wynik.

## Weryfikacja końcowa

Weryfikator dostaje:
- `task_desc.md` i cały `PLAN.md`,
- diff całości od commita bazowego z `STATE.md`: `git diff <commit bazowy>..HEAD` w
  trybie `po każdym slice'ie`, `git diff <commit bazowy>` w trybie `jeden na końcu`,
- sekcje slice'ów z `VERIFY.md`, żeby nie powtarzać tego, co już sprawdzono,
- dostęp do repo.

Lista kontrolna:
1. **Kryteria akceptacji** z `task_desc.md`: każde spełnione czy nie, z dowodem.
2. **Pełny build i wszystkie testy** uruchomione samodzielnie, z wynikiem. Wyłapuje
   regresje poza obszarem zadania.
3. **Kompletność planu.** Wszystkie slice'y zrobione, nic z planu nie zginęło.
4. **Spójność między slice'ami.** Zdublowana logika, niespójne nazewnictwo, porzucone
   tymczasowe rozwiązania z wcześniejszych slice'ów, sprzeczne założenia.
5. **Przepływ end-to-end.** Bezpieczeństwo i obsługa błędów na całej ścieżce, nie tylko w
   pojedynczych fragmentach (np. czy autoryzacja z jednego slice'a chroni endpoint z
   innego).

Wynik dopisz do `VERIFY.md` jako sekcję „Końcowa”. Poprawki i commit końcowy według
`references/git-jira.md`, sekcja 4:
- `po każdym slice'ie`: poprawki w osobnym commicie `<KLUCZ>: fixes after verification`;
- `jeden na końcu`: poprawki do stage, potem jeden commit `<KLUCZ>: <Jira title in English>`.

## Szablon VERIFY.md

```markdown
# VERIFY: <tytuł zadania>

## Slice <N>
- DoD: [x|✗] <dowód>
- [BLOKUJĄCE|WAŻNE|DROBNE] `ścieżka:linia` — <problem> → <poprawka> — <naprawione | pozostaje>

## Końcowa
Build/testy: `<komenda>` → <wynik>
### Kryteria akceptacji
- [x|✗] <kryterium> — <dowód>
### Znaleziska
- [BLOKUJĄCE|WAŻNE|DROBNE] `ścieżka:linia` — <problem> → <poprawka> — <naprawione | pozostaje>
```

## REVIEW.md: finalizacja

Uzupełnij plik, który budowałeś w trakcie implementacji. Ma pozwolić zrozumieć zmianę bez
czytania całego diffu od góry do dołu.

```markdown
# REVIEW: <tytuł zadania>

## W skrócie
<3–5 zdań: co zrobiono, czy kryteria spełnione, co zostało otwarte>

## Jak czytać zmiany
1. `<plik>` — <dlaczego od niego zacząć>
2. …
(kolejność od rdzenia logiki do peryferii: konfiguracja, mapowania, testy)

## Slice'y
### Slice <N> — <nazwa> (commit <hash> | w trybie „jeden na końcu”: lista plików)
- Co i dlaczego: <2–4 zdania>
- Pliki: …
- Na co patrzeć uważnie: <miejsca nieoczywiste lub ryzykowne, ścieżka:linia>
- Weryfikacja: <ile znalezisk, co naprawiono>

## Odstępstwa od planu
## Weryfikacja końcowa
- Naprawione: …
- Pozostałe: …
## Dowody
<komendy i wyniki testów>
## Do decyzji człowieka
<znaleziska DROBNE ze wszystkich weryfikacji, ryzyka, możliwe follow-upy>
## Uwagi do procesu RPI
<opcjonalnie: co w tym cyklu nie zadziałało albo spowalniało; materiał do ulepszenia skilla>
```

## Wiadomość BRAMKA R

Ustaw fazę `BRAMKA_R`, a po wysłaniu wiadomości `DONE`.

```
⏸ BRAMKA R — gotowe do review (TASK_DIR/REVIEW.md)
<sekcja „W skrócie”>
Jira: <KLUCZ> | Branch: feature/<KLUCZ>-<short-description>
Commity: <lista hashy z nazwami>
Diff: git diff <commit bazowy>..HEAD
Odpowiedz: uwagi do poprawy albo nic, jeśli akceptujesz. Niczego nie pushuję.
```

Jeśli użytkownik zgłosi uwagi, potraktuj je jak nowy, mały slice: implementacja, back
pressure, weryfikacja slice'a, commit, aktualizacja `REVIEW.md`. Uwagi wykraczające poza
zadanie zapisz w „Do decyzji człowieka” i zaproponuj osobne `task_desc.md`.
