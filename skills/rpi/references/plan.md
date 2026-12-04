# Faza PLAN

Cel: krótki plan, który człowiek zrecenzuje w 5–10 minut i który skupi jego uwagę na
decyzjach naprawdę niepewnych. Plan schodzi do poziomu **sygnatur i typów, nie ciał metod**.
Dobry plan sprawia, że późniejsze review kodu jest krótkie. Za długi plan tylko podwaja
czas review.

## Kroki

1. Przeczytaj `RESEARCH.md`. Jeśli czegoś w nim brakuje, doczytaj kod. Nie planuj na
   podstawie zgadywania.
2. Wybierz podejście i krótko odnotuj odrzucone alternatywy.
3. Wypisz **decyzje najmniej pewne**, czyli miejsca, w których mogłeś się pomylić albo
   człowiek mógłby wybrać inaczej. To najważniejsza sekcja planu. Jeśli wszystko wynika
   wprost z kodu i wymagań, wpisz „brak”.
4. Podziel pracę na **pionowe slice'y**. Każdy slice dostarcza działający, testowalny
   przyrost przechodzący przez potrzebne warstwy. Nie dziel pracy warstwami (najpierw
   wszystkie repozytoria, potem wszystkie serwisy). Kolejność: najpierw to, na czym
   opierają się kolejne slice'y.
5. Dla każdego slice'a określ Definition of Done, które da się sprawdzić maszynowo:
   nazwane testy jednostkowe slice'a i komenda, która uruchamia tylko je.
   **Domyślnie każdy slice zostawia kod zielony** (kompiluje się, testy przechodzą). Tnij
   pracę tak, żeby to było możliwe, np. najpierw dodawaj nowe, potem usuwaj stare. Gdy
   się nie da (np. zmiana kontraktu lub DTO używanego w wielu miejscach), oznacz slice jako
   **przejściowy** z jednozdaniowym uzasadnieniem. Najbliższy kolejny slice musi przywrócić
   stan zielony. Dwa przejściowe slice'y z rzędu są niedozwolone.
6. Zapisz `PLAN.md` (status `DRAFT`) i `TASKS.md`.
7. Jeśli w `task_desc.md` nie ma klucza Jiry, przygotuj `JIRA.md` według
   `references/git-jira.md` (sekcja 2). Niczego jeszcze nie zakładasz.
8. Ustaw fazę `BRAMKA_P` i wyślij wiadomość bramki.

## Zasady

- Prostota według zasad stałych ze `SKILL.md`. Każda nowa klasa lub warstwa musi mieć
  uzasadnienie w wymaganiu, a nie w „przyszłej elastyczności”.
- Konwencje i wzorce bierzesz z sekcji „Wzorce do naśladowania” w `RESEARCH.md`.
- Nowa zależność albo zmiana konfiguracji infrastruktury trafia do „Decyzji najmniej
  pewnych” i wymaga wyraźnej akceptacji.
- Plan jest samowystarczalny: przenieś do niego wszystkie ustalenia z researchu potrzebne
  do implementacji.
- Krok oparty na niezweryfikowanym założeniu oznacz `[ZAŁOŻENIE]`.

## Szablon PLAN.md

```markdown
# PLAN: <tytuł zadania>
Status: DRAFT

## Kryteria akceptacji
- [ ] <jedno sprawdzalne zachowanie, najwyżej ~2 zdania> <[ZAŁOŻENIE], jeśli wyprowadzone, a nie podane w task_desc.md>

## Podejście
<2–5 zdań>

## Odrzucone alternatywy
- <alternatywa> — <dlaczego nie, jedno zdanie>

## ⚠ Decyzje najmniej pewne
- <decyzja> — <dlaczego niepewna, co by się zmieniło przy innym wyborze>

## Slice'y
### Slice 1: <nazwa>
- Cel: <jaki przyrost zachowania dostarcza>
- Pliki: <nowe / zmieniane, ścieżki>
- Sygnatury i typy: <bez ciał metod>
- Testy: <jakie przypadki, w tym brzegowe i negatywne>
- Przejściowy: nie | tak — <uzasadnienie>
- DoD: <komenda lub test + oczekiwany wynik>

## Bezpieczeństwo
<autoryzacja i dostęp do cudzych danych (IDOR), walidacja wejścia, injection (w tym zapytania Mongo),
sekrety, dane wrażliwe w logach i odpowiedziach; „nie dotyczy” tylko z uzasadnieniem>

## Kompatybilność i ryzyka
<kontrakty REST, schematy wiadomości Kafka, dokumenty i indeksy MongoDB, konfiguracja, wdrożenie na OpenShift>

## Poza zakresem
## Komendy weryfikacji
- testy slice'a (wzór): `…`
- pełny build i wszystkie testy (tylko weryfikacja końcowa): `…`
- lint/format: `…`
```

## Szablon TASKS.md

```markdown
# TASKS: <tytuł zadania>

- [ ] Slice 1: <nazwa>
  - [ ] <krok>
  - [ ] testy + DoD
  - [ ] weryfikacja slice'a
- [ ] Slice 2: …
- [ ] Weryfikacja końcowa

## Dowody
<per slice: komenda, wynik (liczba testów, PASS/FAIL), commit>
```

## Wiadomość BRAMKA P

```
⏸ BRAMKA P — plan do akceptacji (TASK_DIR/PLAN.md)
Podejście: <2–3 zdania>
Kryteria akceptacji wyprowadzone przeze mnie: <lista albo „brak, wszystkie z opisu”>
⚠ Decyzje najmniej pewne:
- …
Slice'y: <N> (przejściowe: <lista z uzasadnieniem albo brak>) | Pliki do zmiany: <liczba> | Nowe zależności: <brak / jakie>
[tylko gdy Jira jest do założenia]
Jira do założenia (TASK_DIR/JIRA.md):
  Tytuł: …
  Acceptance criteria: …
  Branch: feature/<KLUCZ>-<short-description>
Po akceptacji [zakładam Jirę,] tworzę branch, implementuję i weryfikuję wszystko bez zatrzymywania się, poza warunkami stopu.
Odpowiedz: „ok”, żeby zatwierdzić, albo podaj uwagi (do planu lub do treści Jiry).
```

- **„ok”:** ustaw `Status: ZATWIERDZONY <data>`. Od tej chwili `PLAN.md` jest tylko do
  odczytu. Zmienić go może wyłącznie warunek stopu i decyzja człowieka. Następnie, według
  `references/git-jira.md`: załóż Jirę, jeśli trzeba (sekcja 2), i utwórz branch zadania
  (sekcja 3). Potem przejdź do fazy Implement.
- **Uwagi:** popraw plan lub `JIRA.md`, pokaż tylko to, co się zmieniło, i ponownie wyślij
  BRAMKĘ P.
