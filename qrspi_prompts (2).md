# QRSPI / CRISPY — Question / Research / Design / Slices / Implement / Verify

Następca RPI. Zestaw promptów do pracy z agentem AI (Claude Code, Copilot, Cursor)
metodą wieloetapową z bramkami akceptacji i weryfikacją per krok.

Oparte na: QRSPI (Dex Horthy, HumanLayer, marzec 2026) + rewizje z lipca 2026
(krótkie artefakty zamiast długich planów, leverage-point factory, proof artifacts).

---

## Co się zmieniło względem RPI — i dlaczego

| Problem w RPI | Objaw | Naprawa w QRSPI |
|---|---|---|
| **Mega-prompt** (85+ instrukcji) | Model po cichu pomija kroki | Osobne fazy, **< 40 instrukcji na prompt** |
| **Research widzi ticket** | Agent szuka potwierdzenia swojej hipotezy zamiast faktów | **Context firewall** — Researcher nie zna zadania, dostaje tylko pytania |
| **Structure był opcjonalny** | Prawie zawsze pomijany | Bramka **obowiązkowa** |
| **Długi PLAN.md jako kontrakt** | Czytanie planu 20 stron + PR 20 stron = 2× czas review, **zero zysku** | Czytasz **DESIGN.md (~200 linii)**. Plan per slice, just-in-time, efemeryczny |
| **Plan jako żywy dokument** | Spec drift — kod się rozjeżdża, rekoncyliacja nie działa | Artefakty **taktyczne**: skompresuj → zweryfikuj → wyrzuć → następnym razem wygeneruj od nowa |
| **"Zaimplementowane"** | Agent kończy, gdy praca *wygląda* na zrobioną | **Proof artifacts** — komenda + jej output, nie deklaracja |
| **Zadanie = cała funkcjonalność** | Diff 500 linii, nie do zrecenzowania | **Vertical slices** 15–20 min, każdy z własnym DoD |

---

## Fizyka, na której to stoi (przeczytaj raz, potem zapomnij)

**Smart zone / Dumb zone.** Pierwsze ~100k tokenów = wiarygodny output. Powyżej — degradacja
nieliniowa: sykofancja („masz absolutną rację"), powtarzanie tego samego błędu, w skrajnych
przypadkach kasowanie plików. **Nie czekaj na auto-compact.** Zanim wyjdziesz ze smart zone:
wyekstrahuj stan do artefaktu `.md`, zweryfikuj go, `/clear`, nowa sesja.

**Budżet instrukcji.** Model realnie trzyma się ~150–200 instrukcji. System prompt Claude Code
zjada ~50. Twój CLAUDE.md zjada kolejne. Dlatego każdy prompt poniżej jest krótki — to nie
oszczędność, to warunek działania.

**Weryfikowalność jest granicą automatyzacji.** W pełni autonomiczna „dark factory" testowana
przez HumanLayer (lip.–lis. 2025) zdegradowała codebase w 3 miesiące tak, że jeden bug wymagał
tygodni debugowania. Powód: pętle są bezpieczne **tylko na tyle, na ile są weryfikowalne**.
Kompilator ma binarny sygnał. Architektura nie ma. Automatyzuj to, co ma twardy check —
resztę trzymaj pod bramką.

**Gdzie jest dźwignia.** 1h planowania architektonicznego → 20 min review zamiast godzin →
**2–3× szybciej przy jakości bliskiej ludzkiej**. Dla porównania: czytanie każdej linijki
każdego PR-a to tylko +30–50%. A zero czytania to dług, który wybucha po 3–6 miesiącach.

---

## Mapa workflow

| Faza | Komenda | Wejście | Wyjście | Bramka |
|---|---|---|---|---|
| 0. Pytania | `/q` | ticket/opis | `01_PYTANIA.md` | — |
| 1. Research | `/r` | `01_PYTANIA.md` **(bez ticketu!)** | `02_RESEARCH.md` | — |
| 2. Design | `/d` | `01`+`02`+ticket | `03_DESIGN.md` | **TAK** ✋ |
| 3. Slices | `/s` | `03_DESIGN.md` | `04_SLICES.md` | **TAK** ✋ |
| 4. Implement | `/i` | `03`+`04`, jeden slice | kod + odhaczony slice | per slice ✋ |
| 5. Verify | `/v` | diff + `03`+`04` | `05_REVIEW.md` | **TAK** ✋ |
| 6. Retro | `/retro` | cała sesja | wpisy do CLAUDE.md / rules | — |

**Świeże okno (`/clear`) przed każdą fazą.** Artefakty są nośnikiem stanu, nie historia czatu.

**Katalog roboczy:** `.workflow/<nazwa-zadania>/`. Dodaj `.workflow/` do `.gitignore` —
te pliki są **efemeryczne**. Po zmergowaniu PR-a możesz je skasować. Jedyne co warto zachować
to `03_DESIGN.md`, jeśli decyzja architektoniczna jest nieoczywista (wtedy → ADR w repo).

**Tryb planowania (Claude Code):** `Shift+Tab` w fazach 0–3 fizycznie blokuje edycję plików.

---

## PROMPT 0 — `/q` PYTANIA → `01_PYTANIA.md`

> **Cel tej fazy to NAWIGACJA, nie inwentaryzacja.** Nie chodzi o spis wszystkiego, co
> agent powinien wiedzieć — chodzi o skierowanie go tam, gdzie sam by nie zajrzał.

```
Przygotowujesz nawigację dla agenta badawczego. Nie badasz kodu, nie proponujesz rozwiązań, nie piszesz kodu.

ZADANIE:
[wklej ticket / opis feature'a / opis buga]

CZĘŚĆ A — PUNKTY ZACZEPIENIA
Zerknij na strukturę repo (drzewo katalogów, nazwy modułów) — bez czytania implementacji.

Wypisz pytania badawcze, ale WYŁĄCZNIE takie, które przechodzą ten test:
„Czy agent, który zacznie od głównego pliku tego zadania i pójdzie za importami, mógłby tego NIE sprawdzić?"

Pytaj o rzeczy oddalone od oczywistej ścieżki: sprzężenia dwa moduły dalej, zadania w tle, migracje, cache, feature flagi, stary równoległy kod, kontrakty konsumowane przez inne serwisy, nietypowe miejsca autoryzacji.

NIE pytaj o rzeczy leżące wprost na ścieżce zadania — agent i tak je otworzy w pierwszej minucie. „Jak działa ten endpoint" jest marnotrawstwem, jeśli zadanie dotyczy tego endpointu.

BRAK LIMITU W DÓŁ. Często wystarczą 2-3 pytania. Jeśli zadanie jest lokalne i oczywiste, napisz „brak — research niepotrzebny, przejdź do /d" i to jest POPRAWNA odpowiedź. Nie dobieraj pytań do żadnej liczby.

CZĘŚĆ B — PYTANIA DO MNIE
Test: „Czy zła odpowiedź spowoduje, że będziemy przepisywać kod?"
- Nie → zdecyduj sam, zapisz jako założenie, nie pytaj.
- Tak → zapytaj mnie, pojedynczo, czekając na odpowiedź.
Zero pytań to normalny i częsty wynik.

ZAPIS — .workflow/<nazwa>/01_PYTANIA.md:

# PYTANIA: [nazwa zadania]
## Pytania badawcze
## Moje decyzje (odpowiedzi na Część B)
## Założenia przyjęte bez pytania

Plik musi być zrozumiały BEZ treści ticketu — kolejna faza celowo go nie zobaczy.
```

---

## PROMPT 1 — `/r` RESEARCH → `02_RESEARCH.md`

> **Context firewall.** Ta faza celowo **nie dostaje treści zadania**. Dołączasz tylko
> `01_PYTANIA.md`. Powód: agent, który zna cel, szuka potwierdzenia swojego pomysłu.
> Agent, który zna tylko pytania, zbiera fakty.

```
Jesteś w trybie WYŁĄCZNIE badawczym. Nie zmieniasz żadnego pliku poza 02_RESEARCH.md.

Przeczytaj .workflow/<nazwa>/01_PYTANIA.md. To Twoja jedyna lista zadań. Odpowiedz na każde pytanie badawcze faktami z kodu.

Celowo NIE znasz oryginalnego zadania. Nie zgaduj, po co te pytania. Nie proponuj rozwiązań. Nie sugeruj zmian.

METODA:
Użyj równoległych subagentów do przeszukania różnych obszarów kodu — to trzyma główne okno czyste. Każdy subagent dostaje wąski zakres i zwraca zwięzłe podsumowanie z odnośnikami.

ZASADY PRZECIW HALUCYNACJOM (krytyczne):
- Opieraj się WYŁĄCZNIE na plikach, które faktycznie otworzyłeś. Cytuj ścieżkę + numery linii.
- Nie zakładaj istnienia funkcji, klas, kolumn, endpointów, których nie widziałeś. Podejrzewasz, że istnieją? Odszukaj i potwierdź.
- Rozróżniaj [FAKT: ścieżka:linia] vs [ZAŁOŻENIE] vs [NIE ZWERYFIKOWANE].
- Na pytanie, na które nie znalazłeś odpowiedzi, napisz "NIE ZNALEZIONO" i wyjaśnij, gdzie szukałeś. Nie improwizuj.

ZAPIS — .workflow/<nazwa>/02_RESEARCH.md:

# RESEARCH: [nazwa zadania]
## Odpowiedzi na pytania badawcze
   Dla każdego pytania: odpowiedź + [FAKT: ścieżka:linia]
## Kluczowe pliki (ścieżka → rola)
## Istniejące wzorce do naśladowania (konkretny plik jako wzorzec)
## Punkty styku (moduły / tabele / zewnętrzne API / zadania w tle)
## Istniejące testy dla tego obszaru
## Nierozstrzygnięte / NIE ZNALEZIONO
## Zaobserwowane ryzyka

BUDŻET: Ten plik ma mieć maks. ~300 linii. Jesteś destylatorem, nie kopiarką — kompresuj ~100k tokenów kodu do ~10k tokenów faktów. Nie wklejaj długich fragmentów kodu, podawaj ścieżki i linie.

Po zapisaniu napisz jedno zdanie: plik gotowy do recenzji.
```

---

## PROMPT 2 — `/d` DESIGN → `03_DESIGN.md` ✋ BRAMKA

> **To jest artefakt, który faktycznie czytasz.** Nie plan. Ma ~150–250 linii i zawiera
> decyzje, nie kroki. Tu inwestujesz swoją godzinę, która oszczędzi cztery.

```
Tryb projektowania. Nie piszesz kodu. Tworzysz dokument decyzji, który zrecenzuję.

WCZYTAJ: 01_PYTANIA.md, 02_RESEARCH.md.

ZADANIE (dopiero teraz je poznajesz):
[wklej ticket / opis]

Twoim celem NIE jest rozpisanie kroków implementacji. Twoim celem jest przedstawienie mi DECYZJI PROJEKTOWYCH do rozstrzygnięcia — z prawdziwymi alternatywami i uczciwymi kompromisami.

STRUKTURA — .workflow/<nazwa>/03_DESIGN.md:

# DESIGN: [nazwa zadania]

## Problem w jednym akapicie
   Co dokładnie ma być prawdą po zakończeniu, czego teraz nie jest.

## Decyzje do rozstrzygnięcia
   Dla KAŻDEJ istotnej decyzji (celuj w 2-5, nie więcej):
   ### D1: [nazwa decyzji]
   - Opcja A: opis · konsekwencje · koszt
   - Opcja B: opis · konsekwencje · koszt
   - **Rekomendacja + dlaczego** (odwołaj się do faktów z RESEARCH)
   - **Wybór: [czeka na moją decyzję]**

## Granice zmiany
   Co dotykamy, czego NIE dotykamy. Nazwij pliki/moduły, których agent nie ma ruszać.

## Bezpieczeństwo — przeanalizuj jawnie
   - autoryzacja: czy ktoś uzyska dostęp do nieswoich danych (IDOR)?
   - walidacja i sanityzacja wejścia
   - injection (SQL/komendy), wyciek danych wrażliwych w logach i odpowiedziach
   - sekrety: żadnych hardcoded credentials
   - dane osobowe/finansowe: minimalizacja + audyt dostępu

## Jak poznamy, że to działa
   Konkretny, uruchamialny sygnał. Nie "testy przechodzą" — który test, jaka komenda, jaki output.

## Ryzyka i kompatybilność wsteczna
   Migracje, zmiany kontraktu API, wpływ na istniejące funkcje.

## Czego świadomie NIE robimy

ZASADY:
- PROSTOTA jest decyzją projektową, nie stylistyczną. Najprostsze rozwiązanie, które działa. Bez abstrakcji "na zapas", bez wzorca tam, gdzie wystarczy funkcja, bez warstwy, której nikt teraz nie potrzebuje. Kod ma się czytać liniowo jak dobra książka, nie jak zagadka. Jeśli rozwiązanie wymaga komentarza "co tu się dzieje" — jest za skomplikowane.
- Nowa biblioteka = osobna decyzja w sekcji "Decyzje do rozstrzygnięcia", nigdy założenie.
- Trzymaj się wzorców z RESEARCH. Odstępstwo = decyzja do rozstrzygnięcia.
- Nie rozpisuj kroków implementacji. Od tego jest następna faza.

LIMIT: ~250 linii. Jeśli przekraczasz, zadanie jest za duże — powiedz mi to i zaproponuj podział.

ZATRZYMAJ SIĘ. Przedstaw mi decyzje D1..Dn i czekaj. Nie przechodź dalej bez mojej akceptacji.
```

---

## PROMPT 3 — `/s` SLICES → `04_SLICES.md` ✋ BRAMKA

> Zastępuje stary `PLAN.md`. **Vertical slices**, nie warstwy poziome. Każdy slice to
> działający kawałek funkcjonalności end-to-end, wykonalny w 15–20 minut, z własnym
> uruchamialnym checkiem.

```
Tryb strukturyzacji. Nie piszesz kodu produkcyjnego.

WCZYTAJ: 03_DESIGN.md (z moimi zatwierdzonymi decyzjami) + 02_RESEARCH.md.

Rozbij zadanie na VERTICAL SLICES. Slice to najmniejszy kawałek, który:
- daje działającą funkcjonalność end-to-end (nie "warstwa DB", tylko "endpoint zwraca pustą listę"),
- da się zaimplementować w 15-20 minut pracy agenta,
- da się zweryfikować NIEZALEŻNIE od pozostałych slice'ów,
- da się zrewertować bez rozwalania reszty.

Kolejność: najpierw najcieńszy działający szkielet (walking skeleton), potem obudowa.

STRUKTURA — .workflow/<nazwa>/04_SLICES.md:

# SLICES: [nazwa zadania]

## Slice 1: [nazwa — co będzie działać po tym slice]
- **Pliki:** ścieżki, które dotykamy
- **Zmiana:** 2-3 zdania, co się dzieje
- **DoD (uruchamialny check):** dokładna komenda + oczekiwany output
  np. `pytest tests/api/test_export.py::test_returns_empty -q` → 1 passed
- **Testy do dopisania:** happy path + przypadek negatywny + brzegowy
- **Ryzyko:** jeśli jakieś

## Slice 2: ...

## Kolejność i zależności
   Który slice blokuje który. Które da się robić równolegle (osobne worktree).

## Warunki STOP (przerwij i zapytaj mnie)
   - potrzebna zmiana w pliku spoza listy w "Granice zmiany"
   - potrzebna nowa zależność
   - DoD slice'a nie przechodzi po 2 próbach naprawy
   - odkrycie sprzeczne z RESEARCH

ZASADY:
- Każdy slice MUSI mieć DoD w formie komendy, którą da się uruchomić. Slice bez uruchamialnego checka jest nieakceptowalny — przeprojektuj go albo powiedz mi, że tego obszaru nie da się zweryfikować automatycznie.
- Nie wymyślaj slice'ów na zapas. 3-7 slice'ów to zdrowy zakres. Więcej niż 10 = zadanie za duże, powiedz mi.
- Krok oparty na niezweryfikowanym założeniu → oznacz [WYMAGA POTWIERDZENIA].

ZATRZYMAJ SIĘ i czekaj na moją akceptację listy slice'ów.
```

---

## PROMPT 4 — `/i` IMPLEMENT (jeden slice = jedna sesja)

> **Jeden slice na sesję.** `/clear` między slice'ami. Plan implementacyjny powstaje
> just-in-time w głowie agenta, nie jako plik do czytania.

**Czyścić po każdym slice, czy można lecieć dalej?** Kryterium to zajętość kontekstu,
nie licznik slice'ów. W Claude Code sprawdzisz ją komendą `/context`.

| Sytuacja | Decyzja |
|---|---|
| Kontekst < 50%, slice poszedł gładko | Możesz kontynuować w tej samej sesji |
| Kontekst > 50% | `/clear` przed następnym slice'em |
| Były nieudane próby, ślepe uliczki, długie stack trace'y | `/clear` niezależnie od procentu — kontekst jest zanieczyszczony |
| Następny slice dotyka innego obszaru kodu | `/clear` — poprzednia wiedza tylko przeszkadza |

Jeśli kontynuujesz w tej samej sesji, podaj po prostu numer i nazwę kolejnego slice'a.
Jeśli czyścisz — wklej prompt `/i` ponownie z nazwą kolejnego slice'a.

```
Tryb implementacji. Realizujesz DOKŁADNIE JEDEN slice.

WCZYTAJ: 04_SLICES.md oraz 03_DESIGN.md (sekcje "Granice zmiany" i "Bezpieczeństwo").

SLICE DO ZROBIENIA: [numer i nazwa — np. "Slice 2: walidacja zakresu dat"]

Jeśli slice odwołuje się do pliku/metody, której sygnatury nie jesteś pewien — sprawdź ją w kodzie ZANIM jej użyjesz.

WYKONANIE:
1. Zaimplementuj ten jeden slice. Nic ponad to.
2. Dopisz testy wymienione w slice (happy path + negatywny + brzegowy).
3. Uruchom DoD z 04_SLICES.md.
4. Test nie przechodzi → napraw KOD, nie test. Chyba że test był błędny — wtedy wyjaśnij dlaczego.
5. Po 2 nieudanych próbach naprawy: ZATRZYMAJ SIĘ, opisz problem, zapytaj mnie. Nie próbuj po raz trzeci.

DOWÓD ZAMIAST DEKLARACJI (krytyczne):
Nie pisz "testy przechodzą" ani "zaimplementowano". Pokaż:
- dokładną komendę, którą uruchomiłeś,
- jej rzeczywisty output (wklej),
- listę zmienionych plików.
Bez tego slice jest nieskończony.

GRANICE — ZATRZYMAJ SIĘ i zapytaj, jeśli:
- musisz dotknąć pliku spoza "Granic zmiany" w 03_DESIGN.md,
- musisz dodać nową zależność,
- odkrywasz coś sprzecznego z 02_RESEARCH.md,
- rozwiązanie wymaga zmiany w innym slice.
Nie rozszerzaj zakresu na własną rękę.

JAKOŚĆ:
- PROSTOTA: najprostszy kod, który spełnia wymaganie. Bez przedwczesnej optymalizacji, bez nadmiarowych abstrakcji. Funkcja robi się zawiła → rozbij ją. Lepsza jedna oczywista linijka niż sprytna, której nikt nie zrozumie za pół roku.
- Trzymaj się konwencji z 02_RESEARCH.md (styl, nazewnictwo, struktura warstw).
- Waliduj wejście. Obsłuż błędy jawnie — żadnego cichego łykania wyjątków.
- Żadnych hardcoded sekretów. Nie loguj danych wrażliwych.
- Używaj wyłącznie API/metod/pól, które istnieją w projekcie lub zadeklarowanych zależnościach. Import czegoś nowego → najpierw potwierdź, że jest w zależnościach.

NA KONIEC:
- Odhacz slice w 04_SLICES.md (dopisz `[x]` i datę).
- Pokaż diff.
- Jedno zdanie: co teraz działa, czego jeszcze nie ma.
- Jeśli odstąpiłeś od slice'a w jakimkolwiek punkcie — wypisz to jawnie.
- Zaproponuj treść commita (nie commituj bez mojej zgody).

ZAKOŃCZ TURĘ dokładnie tym pytaniem:
„Slice N gotowy. Akceptujesz czy poprawiam? Następny w kolejce: Slice N+1 — [nazwa]."

Potem czekaj na moją odpowiedź. Nie zaczynaj kolejnego slice'a, nawet jeśli wydaje się oczywisty i nawet jeśli poprzednie akceptowałem od ręki.

JEŚLI POPROSZĘ O POPRAWKI:
Dopytaj o szczegóły, jeśli uwaga jest niejednoznaczna. Powiedz, czy się z nią zgadzasz — a jeśli nie, uzasadnij i zaproponuj alternatywę. Nie przyjmuj automatycznie mojej wersji tylko dlatego, że to ja ją zgłosiłem. Zmieniaj kod dopiero, gdy dojdziemy do porozumienia.
```

---

## PROMPT 5 — `/v` VERIFY → `05_REVIEW.md` ✋ BRAMKA

> **Świeży kontekst, rola adwersarza.** Agent, który pisał kod, nie jest tym, który go
> ocenia. Reviewer widzi tylko diff i kryteria — nie rozumowanie, które doprowadziło do zmiany.

```
Jesteś recenzentem. NIE pisałeś tego kodu i masz założyć, że autor się mylił. Nie naprawiaj — raportuj.

WCZYTAJ: diff bieżącej gałęzi + 03_DESIGN.md + 04_SLICES.md.

Twoim zadaniem jest OBALIĆ tezę, że to jest gotowe. Szukaj powodów, dla których to NIE jest skończone.

SPRAWDŹ PO KOLEI:

1. ZGODNOŚĆ Z DESIGNEM
   Czy każda zatwierdzona decyzja D1..Dn jest faktycznie zrealizowana? Wskaż linię kodu dla każdej.
   Czy coś poza "Granicami zmiany" zostało dotknięte?

2. KOMPLETNOŚĆ SLICE'ÓW
   Czy każdy odhaczony slice ma faktycznie działający DoD? Uruchom je ponownie i pokaż output.

3. BŁĘDY
   - przypadki brzegowe bez obsługi (puste dane, null, przekroczenie limitu, współbieżność)
   - ciche łykanie wyjątków
   - warunki wyścigu, wycieki zasobów
   - błędy off-by-one, złe granice zakresów

4. BEZPIECZEŃSTWO
   - IDOR / brak sprawdzenia uprawnień
   - niewalidowane wejście, injection
   - dane wrażliwe w logach lub odpowiedziach
   - hardcoded sekrety

5. TESTY
   Czy testy naprawdę testują zachowanie, czy tylko implementację? Czy przechodziłyby, gdyby wsadzić bug? Wskaż brakujące przypadki negatywne.

6. PROSTOTA
   Gdzie kod jest bardziej skomplikowany, niż musi? Wskaż konkretne miejsca i zaproponuj prostszą wersję.

RAPORT — .workflow/<nazwa>/05_REVIEW.md:

# REVIEW: [nazwa zadania]
## BLOKUJĄCE (nie merge'ujemy bez naprawy)
   - [plik:linia] problem → dlaczego to problem → sugerowana naprawa
## DO POPRAWY (warto, nie blokuje)
## DROBIAZGI
## Zweryfikowane pozytywnie
   Co sprawdziłem i jest OK — żebym wiedział, co zostało pokryte.

ZASADY:
- Cytuj ścieżkę i numer linii przy każdym znalezisku. Bez tego wpis jest bezwartościowy.
- Nie zgłaszaj rzeczy, których nie sprawdziłeś. Nie zgaduj.
- Nie modyfikuj kodu. Twoja rola to znaleźć, nie naprawić.
- Zero znalezisk blokujących to możliwy wynik — ale najpierw uczciwie poszukaj.
```

---

## PROMPT 6 — `/retro` RETRO → zasila konfigurację

> Pętla, która sprawia, że każde zadanie zostawia system mądrzejszym. To jest różnica
> między używaniem narzędzia a budowaniem harnessu.

```
Retrospektywa tego zadania. Nie zmieniasz kodu produkcyjnego.

PRZEANALIZUJ: przebieg tej sesji, 05_REVIEW.md, oraz momenty, w których Cię poprawiałem.

ODPOWIEDZ:
1. Co poszło dobrze — które elementy workflow faktycznie pomogły?
2. Gdzie się pomyliłeś i dlaczego — brak informacji? zła konwencja? złe założenie?
3. Co Cię zaskoczyło w tym codebase?
4. Które moje poprawki powtórzyły się więcej niż raz?

KLASYFIKACJA — dla każdej lekcji przypisz miejsce docelowe:
- **CLAUDE.md** — tylko jeśli prawdziwe dla KAŻDEJ sesji w tym repo i niewykrywalne z kodu.
  Bądź restrykcyjny. Każda linijka kosztuje budżet instrukcji w każdej przyszłej sesji.
- **.claude/rules/*.md z paths:** — jeśli dotyczy konkretnego typu plików (frontend, testy, migracje).
- **Skill** — jeśli to powtarzalna procedura ("dodaj nowy endpoint zgodnie z naszą konwencją").
- **Hook** — jeśli to coś, co MUSI się dziać zawsze (format, lint, blokada niebezpiecznej komendy).
  CLAUDE.md jest doradcze (~80% skuteczności). Hook jest deterministyczny (100%).
- **ADR w repo** — jeśli to decyzja architektoniczna, którą ktoś za pół roku zakwestionuje.
- **Nigdzie** — jeśli to jednorazowe. Większość lekcji trafia tutaj. Nie zaśmiecaj konfiguracji.

WYNIK:
Dla każdej lekcji zaproponuj KONKRETNY tekst do wklejenia i dokładny plik docelowy.
Reguła ma być testowalna, nie aspiracyjna, i mieć uzasadnienie.

ZŁE: "Pisz czysty kod" · "Bądź konsekwentny"
DOBRE: "Zapytania do tabeli transactions zawsze przez TransactionRepository — bezpośredni dostęp przez ORM pomija filtr soft-delete (incydent 2026-03)"

Nie proponuj więcej niż 3 wpisy. Jeśli masz 10 kandydatów, wybierz 3 najbardziej wartościowe.
```

---

## Opcjonalnie — `/w` WORKTREE (równoległość)

Gdy slice'y są od siebie niezależne, możesz je robić równolegle w osobnych drzewach roboczych git.
Każdy worktree = osobna sesja agenta = osobne okno kontekstowe.

```bash
git worktree add ../projekt-slice2 -b feat/slice2
git worktree add ../projekt-slice3 -b feat/slice3
```

Uruchom agenta osobno w każdym katalogu. Merge po kolei, uruchamiając pełny zestaw testów
po każdym. **Nie równolegluj slice'ów, które dotykają tych samych plików** — konflikty
zjedzą cały zysk.

---

## Warstwa druga: harness (to daje bezobsługowość)

Prompty to połowa. Druga połowa to środowisko, które wymusza zachowania **deterministycznie**,
zamiast o nie prosić. Prompt to prośba (~80% skuteczności). Hook to gwarancja (100%).

### Drabina weryfikacji — od najsłabszej do najmocniejszej

| Poziom | Mechanizm | Kiedy |
|---|---|---|
| 1 | Check w prompcie („uruchom testy") | zawsze, minimum |
| 2 | Warunek celu — osobny ewaluator po każdej turze | zadania wieloetapowe |
| 3 | **Stop hook** — skrypt blokuje zakończenie tury, dopóki check nie przejdzie | praca bez nadzoru |
| 4 | **Subagent drugiej opinii** — świeży model próbuje obalić wynik | przed merge |

Im wyżej wejdziesz, tym mniej musisz pilnować. To jest właśnie mechanizm „bezobsługowości" —
nie usuwanie bramek, tylko przenoszenie ich z Twojej głowy do skryptów.

### Minimalny zestaw hooków

`.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "npx prettier --write $CLAUDE_FILE_PATHS" }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": ".claude/scripts/block-dangerous.sh" }
        ]
      }
    ]
  }
}
```

Kandydaci na hooki, w kolejności zwrotu z inwestycji:

1. **Auto-format po każdej edycji** — usuwa całą klasę uwag ze stylu. Nigdy nie pisz reguł
   formatowania w CLAUDE.md; linter robi to natychmiast i za darmo, model wolno i drogo.
2. **Blokada niebezpiecznych komend** — `rm -rf`, `git push --force`, `git reset --hard`,
   modyfikacja `.env`, `DROP TABLE`.
3. **Typecheck / lint po edycji** — łapie halucynowane API zanim agent pójdzie dalej.
4. **Stop hook z testami** — blokuje zakończenie tury, dopóki DoD nie przechodzi.
   Wbuduj bezpiecznik (maks. N prób), żeby nie zapętlił się w nieskończoność.

### Struktura konfiguracji

```
.claude/
├── commands/qrspi/     # 0_q.md 1_r.md 2_d.md 3_s.md 4_i.md 5_v.md 6_retro.md
├── agents/             # subagenci: researcher, reviewer, pattern-finder
├── rules/              # reguły z paths: globs — ładowane tylko gdy pasuje typ pliku
├── skills/             # powtarzalne procedury, ładowane just-in-time
└── settings.json       # hooki
CLAUDE.md               # < 80 linii, tylko globalne i niewykrywalne z kodu
.workflow/              # artefakty zadań (w .gitignore) — efemeryczne
```

**Reguła podziału:** globalne i niewykrywalne z kodu → `CLAUDE.md`. Zależne od typu pliku →
`rules/` z `paths:`. Powtarzalna procedura → `skills/`. Musi się zdarzyć zawsze → hook.

### Slow loop zamiast dark factory

Jeśli chcesz automatyzacji w tle, buduj **jedną wąską pętlę naraz**. Cron nocny w GitHub
Actions, który naprawia **dokładnie jeden anty-wzorzec** (jedna reguła lintera, jeden typ
refaktoru), commituje i otwiera **jeden mały PR**. Rano masz codebase odrobinę lepszy,
a PR jest na tyle mały, że da się go naprawdę przeczytać.

To działa, bo ma twardy sygnał weryfikacji. Pętla „napraw zgłoszenia z supportu" go nie ma —
i to jest dokładnie ta pętla, która zdegradowała codebase HumanLayera w trzy miesiące.

---

## Higiena sesji — pięć nawyków

**Pilnuj smart zone.** Powyżej ~60% wypełnienia kontekstu zacznij myśleć o wyjściu. Zamiast
czekać na auto-compact: wyekstrahuj stan do artefaktu, zweryfikuj, `/clear`, wznów.
Auto-compact gubi rzeczy, których wagę poznajesz dopiero później.

**Dwa nieudane podejścia = restart, nie trzecia próba.** Kontekst jest już zanieczyszczony
błędnymi ścieżkami. `/rewind` (ESC ESC) albo `/clear` i nowy prompt uwzględniający to,
czego się nauczyłeś. Świeża sesja z lepszym promptem prawie zawsze wygrywa z długą sesją
pełną nieudanych prób.

**„Masz absolutną rację" to alarm.** Gdy model zaczyna odruchowo potwierdzać Twoje korekty
zamiast się z nimi mierzyć — jesteś w dumb zone. Nie kontynuuj, wyjdź.

**Czytaj kod, nie plany.** To jedyna praktyka, z której nie ma sensu rezygnować. Diff jednego
slice'a to 15 minut czytania. Dwadzieścia stron planu to godzina bez zysku.

**Artefakty są jednorazowe.** Nie utrzymuj ich w parytecie z kodem. Kod jest źródłem prawdy;
`.md` to rusztowanie. Następnym razem wygeneruj od nowa — tokeny są tańsze niż Twój czas
na godzenie nieaktualnej specyfikacji z rzeczywistością.

---

## Kiedy NIE używać pełnego QRSPI

Pełen cykl kosztuje ~30–45 minut narzutu. Nie opłaca się przy:

- literówkach, zmianach copy, poprawkach jednolinijkowych,
- dobrze zrozumianych zadaniach w kodzie, który znasz na wylot,
- prototypach na wyrzucenie i spike'ach eksploracyjnych.

**Skrócona ścieżka dla średnich zadań:** `/d` → `/i` → `/v`. Pomijasz formalny research
i slice'y, zachowujesz bramkę projektową i adwersarialny review — czyli dwa miejsca,
gdzie leży większość wartości.

**Kiedy pominąć samą fazę `/q`:** gdy znasz ten codebase i wiesz, że agent trafi tam, gdzie
trzeba. Wartość context firewalla rośnie wraz z wielkością i nieznajomością repo, a jego koszt
jest stały. Przy zadaniu lokalnym w kodzie, który masz w głowie, idź prosto do `/r` z jednym
zdaniem zakresu albo od razu do `/d`. Jeśli faza `/q` generuje pytania, na które sam znasz
odpowiedź w dwie sekundy — to sygnał, że to zadanie jej nie potrzebowało.

Sygnał, że potrzebujesz pełnego cyklu: zadanie dotyka więcej niż 3 plików, więcej niż jednej
warstwy, albo masz choćby cień wątpliwości, jak powinno wyglądać rozwiązanie.
