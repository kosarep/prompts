# Git, Jira i commity

Ustawienia odczytujesz z sekcji `## Ustawienia` w `task_desc.md`:

| Pole | Znaczenie | Gdy puste |
|------|-----------|-----------|
| `Repo` | Katalog repo, w którym zmieniasz kod (`WORK_REPO`) | Warunek stopu: zapytaj, nie zgaduj |
| `Repo do wglądu` | Inne repo, które wolno czytać, ale nie zmieniać | Czytasz tylko `WORK_REPO` |
| `Jira` | Klucz zgłoszenia, np. `IPV-123` | RPI przygotowuje treść zgłoszenia i zakłada je po akceptacji planu |
| `Branch bazowy` | Branch, od którego startuje zadanie, np. `develop` | Warunek stopu: zapytaj o branch, nie zgaduj |
| `Commity` | `po każdym slice'ie` albo `jeden na końcu` | `po każdym slice'ie` |

Wszystkie wartości zapisz w `STATE.md` na starcie.

**Każdą komendę git wykonujesz w `WORK_REPO`**: `git -C <WORK_REPO> …`. Katalog główny
może zawierać kilka repo albo sam nie być repozytorium, więc nigdy nie polegasz na
bieżącym katalogu. W repo do wglądu nie wykonujesz żadnych komend git poza odczytem
(`log`, `show`, `blame`).

## 1. SETUP: przed researchem

0. Sprawdź, że `WORK_REPO` to repozytorium git (`git -C <WORK_REPO> rev-parse
   --show-toplevel` wskazuje ten katalog). Jeśli nie: warunek stopu. Sprawdź też, że
   każde repo do wglądu istnieje. Brakujące odnotuj w `STATE.md` i kontynuuj bez niego.
1. **Working tree `WORK_REPO` musi być czysty** (`git status --porcelain` zwraca pusty
   wynik, nie licząc plików w `TASK_DIR`, jeśli leży w środku repo). Jeśli nie jest: warunek stopu. Pokaż listę zmienionych
   plików i zaproponuj `git stash` albo commit. Sam niczego nie stashujesz.
2. `git fetch origin`
3. Przejdź na branch bazowy i zaktualizuj go do stanu z remote:
   - `git switch <branch bazowy>` (jeśli istnieje tylko na remote, `git switch` utworzy
     lokalny branch śledzący `origin/<branch bazowy>`),
   - `git merge --ff-only origin/<branch bazowy>`.
   - Branch nie istnieje albo fast-forward się nie udaje (lokalne commity rozjechane z
     remote): warunek stopu. Nie rebase'ujesz i nie resetujesz.
4. W `STATE.md` zapisz branch bazowy i jego hash po aktualizacji.
5. Przejdź do fazy Research.

Wznowienie z `STATE.md` w fazie późniejszej niż SETUP: nie rób ponownie fetcha ani
przełączania. Sprawdź tylko, czy jesteś na branchu zapisanym w `STATE.md`, a jeśli nie,
przełącz się na niego.

## 2. Jira: gdy pole `Jira` jest puste

**W fazie Plan** (razem z `PLAN.md`) przygotuj `TASK_DIR/JIRA.md`:

**Cała treść zgłoszenia jest po angielsku**, nawet jeśli `task_desc.md` jest po polsku.

```markdown
# JIRA (szkic do założenia)
- Title: <concise, up to ~80 chars>
- Branch short name: <English kebab-case, 2–5 words, lowercase, up to ~40 chars>

## Description
<usually up to ~5 sentences, logically ordered: what and why; no story, no implementation details>

## Acceptance criteria
- [ ] <testable criterion, max ~2 sentences>
```

**Zwięzłość, twarde zasady:**
- Opis: zwykle do ~5 zdań, ułożonych logicznie: najpierw co ma działać, potem po co,
  a na końcu istotne ograniczenia, jeśli są. Dłuższy tylko wtedy, gdy zadanie naprawdę
  tego wymaga. Każde zdanie ma nieść informację. Bez historii, rozwlekłego tła i opisu
  rozwiązania. Rzeczowo, nie opowieść.
- Każde acceptance criterion: jedno sprawdzalne zachowanie, najwyżej ~2 zdania. Dłuższe
  rozbij na kilka kryteriów albo skróć.
- Tytuł: jedna linia, do ~80 znaków, bez numerów i prefiksów.

- Acceptance criteria bierzesz z `task_desc.md` i tłumaczysz na angielski. Jeśli ich brakuje albo są niepełne,
  uzupełniasz je na podstawie researchu.
- Treść Jiry pokazujesz w wiadomości BRAMKI P. **Akceptując plan, użytkownik akceptuje też
  treść zgłoszenia.** Dzięki temu nie ma osobnej bramki, a zewnętrzna akcja zostaje
  zatwierdzona przez człowieka.

**Po „ok” na BRAMCE P:**
1. Znajdź w repo skill do zakładania zgłoszeń w Jirze (`.github/skills`, `.claude/skills`,
   `.agents/skills`; po nazwie albo opisie). Przeczytaj jego `SKILL.md` i przekaż mu dane z
   `JIRA.md` w formacie, którego oczekuje. Pól, których `JIRA.md` nie zawiera, nie
   zmyślaj. Jeśli skill ich wymaga, uzupełnij je według jego domyślnych wartości albo
   potraktuj jako warunek stopu.
2. Zapisz zwrócony klucz w `JIRA.md` (pole `Klucz`) i w `STATE.md`.
3. Brak skilla, kilka pasujących albo błąd zakładania: warunek stopu. W wiadomości podaj,
   że `JIRA.md` jest gotowy do ręcznego założenia, i poproś o klucz. Po otrzymaniu klucza
   kontynuujesz.
4. Zgłoszenie zakładasz **dokładnie raz**. Przed ponowną próbą (np. po wznowieniu)
   sprawdź `STATE.md` i `JIRA.md`: jeśli klucz już jest, nie zakładaj nowego.

Gdy pole `Jira` jest wypełnione, `JIRA.md` nie powstaje, a krótką nazwę do brancha
tworzysz po angielsku z tytułu zadania, według tych samych reguł.

## 3. Branch zadania: po akceptacji planu, przed pierwszą zmianą kodu

- Nazwa: `feature/<KLUCZ>-<short-description>`, np. `feature/IPV-123-export-prices-csv`.
  Klucz zapisujesz dokładnie tak jak w Jirze, opis po angielsku.
- `git switch -c <nazwa>` od aktualnego HEAD brancha bazowego.
- Branch o tej nazwie już istnieje lokalnie albo na remote: jeśli `STATE.md` wskazuje, że
  to branch tego zadania (wznowienie), przełącz się na niego. W przeciwnym razie warunek
  stopu.
- **Commit bazowy** = HEAD w chwili utworzenia brancha. Zapisz go w `STATE.md`. Wszystkie
  diffy liczysz od niego.

## 4. Commity

Wspólne zasady:
- Do commitów trafiają tylko pliki zadania, nigdy pliki z `TASK_DIR` (chyba że
  `task_desc.md` mówi inaczej).
- Komunikaty commitów **po angielsku**, w konwencji repo. Jeśli jej nie ma, zaczynasz od
  klucza Jiry, np. `IPV-123: slice 1 – add price export endpoint`.
- Nigdy nie pushujesz, nie rebase'ujesz, nie amendujesz i nie resetujesz.

| | `po każdym slice'ie` | `jeden na końcu` |
|---|---|---|
| Po weryfikacji slice'a | `git add <pliki slice'a>` + commit `<KLUCZ>: slice <N> – <name in English>` | tylko `git add <pliki slice'a>` (stage bez commita) |
| Diff do weryfikacji slice'a | `git diff HEAD` | `git diff` (różnica względem stage, czyli tylko bieżący slice) |
| Diff do weryfikacji końcowej | `git diff <commit bazowy>..HEAD` | `git diff <commit bazowy>` |
| Poprawki po weryfikacji końcowej | osobny commit `<KLUCZ>: fixes after verification` | `git add`, bez commita |
| Po weryfikacji końcowej | nic | jeden commit `<KLUCZ>: <Jira title in English>` |
| Uwagi z BRAMKI R | nowy commit per uwaga lub grupa uwag | nowy commit z poprawkami |

W trybie `jeden na końcu` stage pełni rolę „zamkniętych slice'ów”: dzięki niemu
weryfikacja slice'a widzi tylko jego zmiany.
