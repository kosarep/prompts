# Faza RESEARCH

Cel: opisać **stan obecny** kodu na tyle, żeby dało się trafnie zaplanować zadanie.
Research opisuje to, co jest. Nie proponuje rozwiązań. Rozwiązanie powstaje dopiero w fazie
Plan.

## Kroki

1. **Przeczytaj `task_desc.md`.** Poza sekcją `## Ustawienia` opis może mieć dowolną
   formę, od jednego zdania po rozbudowany dokument. Wyciągnij z niego cel, kryteria
   akceptacji i ograniczenia. Brakujące kryteria akceptacji wyprowadź z opisu i researchu
   i oznacz `[ZAŁOŻENIE]`. Trafią do `PLAN.md` i na BRAMKĘ P, gdzie użytkownik je zobaczy.

2. **Sformułuj pytania badawcze o kod.** Na przykład: gdzie dzieje się X, jak płyną dane
   przez Y, jakie wzorce istnieją dla Z, co pokrywają testy. Tyle, ile potrzeba, bez limitu
   w górę i w dół. Zapisz je w `RESEARCH.md`.

3. **Zbadaj kod.** Przede wszystkim w `WORK_REPO`. Do repo do wglądu zaglądasz tylko
   wtedy, gdy pytanie badawcze tego wymaga (np. kontrakt, wspólna biblioteka, konsument
   lub producent wiadomości). Pozostałych repo w katalogu głównym nie przeszukujesz.
   Ścieżki spoza `WORK_REPO` zapisuj z nazwą repo, np. `ipv-common:src/…/PriceDto.java:42`.
   Jeśli możesz, uruchom subagenta tylko do odczytu w świeżym kontekście.
   Przekaż mu pytania badawcze i obszary repo, ale nie swoje pomysły na rozwiązanie.
   Polecenie dla subagenta: „Udokumentuj, jak jest. Każdy fakt z `ścieżka:linia`. Bez
   rekomendacji”. Bez subagenta zrób to sam według tych samych zasad.
   Pokryj:
   - kluczowe pliki i ich rolę,
   - przepływ wywołań i danych w obszarze zadania,
   - analogiczne, już zaimplementowane funkcjonalności, które będą wzorcem,
   - punkty styku: moduły, kolekcje i indeksy MongoDB, topiki i schematy wiadomości Kafka,
     zewnętrzne API, konfigurację (`application*.yml`, profile, zmienne środowiskowe),
   - istniejące testy oraz **komendy** build, test i lint wykryte z repo
     (`mvnw`/`gradlew`, pluginy formatowania, checkstyle),
   - ryzyka: bezpieczeństwo, wydajność, kompatybilność wsteczna kontraktów i danych.

4. **Odpowiedz sobie sam, zanim zapytasz człowieka.** Pytanie trafia do człowieka tylko
   wtedy, gdy spełnia **wszystkie** trzy warunki:
   - kod, konfiguracja ani dokumentacja w repo na nie nie odpowiadają,
   - odpowiedź zmienia plan,
   - nie da się bezpiecznie przyjąć rozsądnego założenia.

   Wszystko inne zapisz jako `[ZAŁOŻENIE]` z uzasadnieniem. Zero pytań to dobry wynik.

5. **Zapisz `RESEARCH.md`** według szablonu i zaktualizuj `STATE.md`.

6. **Są pytania?** Ustaw fazę `BRAMKA_Q` i wyślij wiadomość bramki.
   **Brak pytań?** Przejdź od razu do fazy Plan, bez zatrzymywania się.

## Szablon RESEARCH.md

```markdown
# RESEARCH: <tytuł zadania>

## Cel i kryteria akceptacji
## Pytania badawcze
## Kluczowe pliki
- `ścieżka:linie` — rola
## Jak to działa dziś (przepływ)
## Wzorce do naśladowania
## Punkty styku i zależności
## Testy i komendy
- build: `…`  test: `…`  lint/format: `…`
## Fakty zweryfikowane
## Założenia [ZAŁOŻENIE]
## Ryzyka
## Pytania do człowieka
## Decyzje
- <pytanie> → <odpowiedź> (człowiek | domyślna, niepotwierdzona)
```

Plik ma być zwięzłym destylatem, a nie zapisem eksploracji. Musi wystarczyć osobie albo
sesji, która nie widziała tej rozmowy.

## Wiadomość BRAMKA Q

```
⏸ BRAMKA Q — pytania do rozstrzygnięcia (<N>)
1. <pytanie>
   Kontekst: <jedno zdanie, z ścieżka:linia jeśli dotyczy>
   Opcje: A) …  B) …
   Rekomendacja: A, bo …
2. …
Odpowiedz: np. „1B, 2: <własna odpowiedź>” albo „ok”, co oznacza przyjęcie wszystkich rekomendacji.
```

Po odpowiedzi zapisz decyzje w sekcji „Decyzje”. Pytania bez odpowiedzi przyjmij zgodnie
z rekomendacją i oznacz „domyślna, niepotwierdzona”. Potem przejdź do fazy Plan bez
dalszych pytań.
