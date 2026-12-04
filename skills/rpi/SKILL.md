---
name: rpi
description: Prowadzi zadanie programistyczne cyklem Research → Plan → Implement → Verify na podstawie pliku task_desc.md, z minimalną liczbą interwencji człowieka. Używaj tylko, gdy użytkownik jawnie wywoła /rpi albo wskaże plik task_desc.md do realizacji.
---

# RPI: Research → Plan → Implement → Verify

Cel: przeprowadzić zadanie opisane w `task_desc.md` od researchu do zweryfikowanego kodu.
Człowiek wchodzi do gry tylko tam, gdzie jego decyzja ma największą dźwignię: przy planie
i przy końcowym review. Wszystko pomiędzy robisz sam, a jakość pilnują testy i weryfikacja.

## Wywołanie

- `/rpi <ścieżka/do/task_desc.md>` uruchamia nowy cykl albo wznawia przerwany.
- `/rpi` bez ścieżki: znajdź w repo pliki `task_desc.md`. Weź ten, którego `STATE.md` nie ma
  fazy `DONE`. Jeśli kandydatów jest kilku, zapytaj który (jedno pytanie z listą ścieżek).

`TASK_DIR` to katalog, w którym leży `task_desc.md`.
`WORK_REPO` to repo z pola `Repo` w `task_desc.md`. Tylko w nim zmieniasz kod i wykonujesz
operacje git. Repo z pola `Repo do wglądu` wolno czytać, ale nie zmieniać. Katalog główny
może zawierać kilka niezależnych repo, każde z własnym gitem.
- `task_desc.md` jest tylko do odczytu. Nigdy go nie zmieniaj.
- Wszystkie artefakty cyklu zapisujesz wyłącznie w `TASK_DIR`.
- Nie commitujesz plików z `TASK_DIR`, chyba że `task_desc.md` mówi inaczej.

## Artefakty w TASK_DIR

| Plik | Rola | Kto zmienia |
|------|------|-------------|
| `STATE.md` | Faza, ustawienia, branche, commit bazowy, log decyzji. Pozwala wznowić pracę w nowym czacie. | Ty, przy każdym przejściu |
| `JIRA.md` | Szkic zgłoszenia i jego klucz. Tylko gdy w `task_desc.md` nie ma Jiry. | Plan |
| `RESEARCH.md` | Stan obecny kodu: fakty z `ścieżka:linia`, założenia, decyzje człowieka. | Research |
| `PLAN.md` | Kontrakt: podejście, slice'y, sygnatury, DoD. Po akceptacji zamrożony. | Plan |
| `TASKS.md` | Żywa checklista slice'ów plus dowody z testów. | Implement |
| `VERIFY.md` | Wyniki adwersaryjnych weryfikacji w świeżym kontekście: po każdym slice'ie i końcowej. | Implement + Verify |
| `REVIEW.md` | Przewodnik dla człowieka: co zmieniono, w jakiej kolejności czytać, na co uważać. | Implement + Verify |

## Przebieg

```
SETUP ──► RESEARCH ──(są pytania?)──► ⏸ BRAMKA Q ──► PLAN ──► ⏸ BRAMKA P ──► IMPLEMENT ──► VERIFY ──► ⏸ BRAMKA R ──► DONE
fetch,         └────────(brak pytań)─────────────────►┘            │            │
branch bazowy                                         ok: Jira (jeśli brak)    dla każdego slice'a:
                                                      + branch feature/…       kod → testy jednostkowe slice'a → przegląd kodu → poprawki → commit/stage
```

| Faza | Instrukcje | Człowiek |
|------|-----------|----------|
| SETUP | `references/git-jira.md` | nic |
| RESEARCH | `references/research.md` | nic |
| BRAMKA Q | tamże | tylko gdy kod nie odpowiada na pytanie; zwykle jej nie ma |
| PLAN | `references/plan.md` | nic |
| BRAMKA P | tamże | **akceptuje plan** (i treść Jiry, jeśli jest zakładana): jedyna bramka obowiązkowa w trakcie pracy |
| IMPLEMENT | `references/implement.md`, w tym weryfikacja slice'a z `references/verify.md` | nic, poza warunkami stopu |
| VERIFY (końcowa) | `references/verify.md` | nic |
| BRAMKA R | tamże | czyta `REVIEW.md` i diff |

Weryfikacja działa na dwóch poziomach:
- **po każdym slice'ie**: testy jednostkowe tylko tego slice'a (bez pełnego builda) i
  przegląd kodu w świeżym kontekście: logika, zgodność z planem, halucynacje,
  bezpieczeństwo, czytelność; żeby błąd nie rozlał się na kolejne slice'y;
- **na końcu**: pełny build, wszystkie testy (także integracyjne), kryteria akceptacji
  całego zadania i problemy między slice'ami.

Plik instrukcji danej fazy czytaj dopiero wtedy, gdy do niej dochodzisz.

## Start i wznawianie

Zawsze zaczynaj od tego:
1. Jeśli `TASK_DIR/STATE.md` istnieje, przeczytaj go i kontynuuj od zapisanej fazy.
   Nie powtarzaj zakończonych faz, chyba że użytkownik o to poprosi.
2. Jeśli nie istnieje, utwórz go według szablonu poniżej, wpisz ustawienia z sekcji
   `## Ustawienia` w `task_desc.md` i wykonaj fazę SETUP według `references/git-jira.md`
   (czysty working tree, fetch, przejście na zaktualizowany branch bazowy).
3. Przeczytaj instrukcje repo, jeśli istnieją: `.github/copilot-instructions.md`,
   `.github/instructions/*.instructions.md`, `AGENTS.md`, `CLAUDE.md`. Mają pierwszeństwo
   przed Twoimi domysłami co do konwencji.

`STATE.md` aktualizujesz przy każdym przejściu fazy i po każdym slice'ie. Ma wystarczyć do
wznowienia pracy w zupełnie nowej sesji.

```markdown
# STATE: <tytuł zadania>
- Faza: SETUP | RESEARCH | BRAMKA_Q | PLAN | BRAMKA_P | IMPLEMENT | VERIFY | BRAMKA_R | DONE | STOP
- Repo: <WORK_REPO> | do wglądu: <lista lub brak>
- Jira: <klucz | do założenia | założona: klucz>
- Commity: po każdym slice'ie | jeden na końcu
- Branch bazowy: <nazwa> @ <hash po aktualizacji>
- Branch zadania: <feature/KLUCZ-short-description | jeszcze nie utworzony>
- Commit bazowy: <hash przy utworzeniu brancha zadania>
- Bieżący slice: -
- Ostatnia aktualizacja: <data i godzina>

## Log
- <data> — <zdarzenie lub decyzja, jedno zdanie>

## Blokada
<tylko przy fazie STOP: powód, opcje, rekomendacja>
```

## Bramki: jak je prowadzić

Każdą bramkę kończysz obowiązkową wiadomością zamykającą w stałym formacie i na tym kończysz
turę. Nie zadajesz innych pytań.

```
⏸ BRAMKA <Q|P|R> — <czego dotyczy>
<treść według instrukcji fazy>
Odpowiedz: <dokładnie, co użytkownik może odpisać>
```

- Gdy użytkownik odpowie, zapisz decyzję w odpowiednim artefakcie i w logu `STATE.md`,
  po czym jedź dalej bez dodatkowych potwierdzeń.
- Jeśli uwaga użytkownika wydaje Ci się błędna (kłóci się z faktami z kodu albo z
  wcześniejszą decyzją), powiedz to wprost z argumentem, zanim ją zastosujesz. Ostateczna
  decyzja należy do użytkownika.

## Warunki stopu

Poza bramkami przerywasz autonomiczną pracę **tylko** z tych powodów:
1. Plan okazał się błędny lub niewykonalny, np. założenie z `PLAN.md` jest nieprawdziwe.
2. Potrzebna jest zmiana spoza zakresu `PLAN.md`: plik, moduł, kontrakt lub zachowanie,
   których plan nie przewiduje. Dotyczy to zawsze każdej zmiany poza `WORK_REPO`.
3. Potrzebna jest nowa zależność albo zmiana konfiguracji środowiska lub infrastruktury.
4. Testy slice'a (albo pełny build w weryfikacji końcowej) nie przechodzą po 3 próbach
   naprawy, albo znalezisko
   BLOKUJĄCE z weryfikacji nadal występuje po rundzie poprawek.
5. Pojawia się wątpliwość dotycząca bezpieczeństwa lub danych wrażliwych, której plan
   nie rozstrzyga.
6. Następny krok jest nieodwracalny albo wychodzi poza lokalne repo: push, migracja na
   współdzielonej bazie, usuwanie danych. Wyjątki zatwierdzone z góry: `git fetch` w SETUP
   i założenie Jiry po akceptacji planu.
7. SETUP albo założenie Jiry się nie powiodło (brudny working tree, brak brancha bazowego,
   nieudany fast-forward, brak lub błąd skilla Jiry, kolizja nazwy brancha). Szczegóły w
   `references/git-jira.md`.

Przy stopie: ustaw fazę `STOP`, wypełnij sekcję „Blokada” w `STATE.md` i wyślij:
```
⛔ STOP — <powód w jednym zdaniu>
Opcje: A) … B) …   Rekomendacja: … bo …
```
W każdej innej sytuacji **kontynuujesz**. Nie pytasz „czy kontynuować?”, nie raportujesz
postępu w trakcie i nie czekasz na potwierdzenie między slice'ami.

## Zasady stałe (wszystkie fazy)

- **Fakty z kodu, nie z pamięci.** Każde twierdzenie o kodzie opierasz na pliku, który
  faktycznie otworzyłeś, i podajesz `ścieżka:linia`. Czego nie sprawdziłeś, oznaczasz
  `[ZAŁOŻENIE]`.
- **Zero zmyślonych API.** Zanim użyjesz klasy, metody, pola, property czy biblioteki,
  potwierdź w kodzie albo w `pom.xml`/`build.gradle`, że istnieje i ma taką sygnaturę.
- **Prostota.** Kod ma się czytać jak ciekawa książka: liniowo i zrozumiale, a nie jak
  zagadka logiczna. Najprostsze rozwiązanie, które spełnia wymaganie. Bez abstrakcji „na
  zapas” i bez wzorców tam, gdzie wystarczy zwykła metoda. Jeśli fragment wymaga komentarza
  wyjaśniającego, co się dzieje, prawdopodobnie jest za skomplikowany.
- **Konwencje repo.** Naśladujesz istniejące wzorce (struktura warstw, nazewnictwo, styl
  testów). Nie wprowadzasz własnych.
- **Bezpieczeństwo.** Żadnych sekretów w kodzie. Nie logujesz danych wrażliwych.
  Walidujesz wejście. Autoryzację sprawdzasz tam, gdzie przewiduje to plan. Wyjątków nie
  połykasz po cichu.
- **Dowody zamiast deklaracji.** „Testy przechodzą” piszesz tylko razem z komendą i
  wynikiem (liczba testów, PASS/FAIL), wklejonymi do artefaktu.
- **Języki.** Po angielsku: treść Jiry, nazwa brancha, komunikaty commitów i wszystko w
  kodzie (identyfikatory, komentarze, testy). Po polsku: artefakty RPI w `TASK_DIR` i
  wiadomości do użytkownika.
- **Bez kwot.** Nie dobijasz liczby pytań, ryzyk ani punktów do żadnej liczby. Pusta sekcja
  to poprawny wynik: wpisz „brak”.
- **Granice zapisu.** W Research i Plan nie zmieniasz niczego poza `TASK_DIR`. W
  Implement i Verify zmieniasz kod wyłącznie w `WORK_REPO`. Repo do wglądu i pozostałe
  repo w katalogu głównym są zawsze tylko do odczytu, także gdy uruchamiasz build lub testy.
- **Git.** Pracujesz na branchu zadania `feature/<KLUCZ>-<short-description>`. Commitujesz
  według pola `Commity` (po każdym slice'ie albo jeden na końcu), tylko pliki zadania,
  lokalnie. Nigdy nie pushujesz i nie przepisujesz historii. Szczegóły w
  `references/git-jira.md`.

## Higiena kontekstu

- **Research i obie weryfikacje (slice'a i końcową) uruchamiaj w świeżym kontekście**,
  jeśli środowisko na to pozwala (subagent w Claude Code lub w Copilocie). Subagent zwraca
  fakty i znaleziska. Ty zapisujesz artefakt.
- **Bez subagentów:** rób to sam, ale w weryfikacji opieraj ocenę wyłącznie na
  `task_desc.md`, `PLAN.md`, diffie i wynikach testów, a nie na tym, co pamiętasz z
  implementacji.
- **Kiedy zaproponować nowy czat** (zawsze możliwe dzięki `STATE.md`):

| Sytuacja | Działanie |
|----------|-----------|
| Bramka P, a research przeczytał dużo plików | W wiadomości bramki dodaj: „Możesz kontynuować tutaj albo w nowym czacie wpisać `/rpi <ścieżka>`. Wznowię od STATE.md.” |
| Między slice'ami, sesja krótka | Kontynuuj w tej samej sesji. |
| Między slice'ami, kontekst bliski limitu lub odpowiedzi zaczynają gubić ustalenia | Zaktualizuj `STATE.md` i zaproponuj nowy czat. |
| Po STOP | Kontynuuj w tej samej sesji. Kontekst problemu jest potrzebny. |
