# Dziennikarstwo Immersyjne — Prezentacja Quarto Reveal.js

## Zawartość pakietu

```
├── dziennikarstwo-immersyjne.qmd   ← główny plik prezentacji
├── custom.css                      ← style Reveal.js (motyw "night")
├── references.bib                  ← bibliografia BibTeX
└── README.md                       ← ten plik
```

## Wymagania

- **Quarto** ≥ 1.4 (https://quarto.org/docs/download/)
- **R** + **RStudio** (zalecane) lub Quarto CLI
- Połączenie z internetem przy pierwszym renderowaniu (Reveal.js pobierany z CDN)

## Renderowanie w RStudio

1. Otwórz plik `dziennikarstwo-immersyjne.qmd` w RStudio
2. Kliknij przycisk **Render** (lub Ctrl+Shift+K)
3. Prezentacja otworzy się automatycznie w przeglądarce

## Renderowanie z linii poleceń (Quarto CLI)

```bash
quarto render dziennikarstwo-immersyjne.qmd
```

Lub w trybie podglądu na żywo:

```bash
quarto preview dziennikarstwo-immersyjne.qmd
```

## Eksport do PDF (opcjonalnie)

```bash
quarto render dziennikarstwo-immersyjne.qmd --to revealjs
# następnie w przeglądarce: dodaj ?print-pdf do URL, drukuj jako PDF
```

Lub z użyciem chromium:

```bash
quarto render dziennikarstwo-immersyjne.qmd --to pdf
```

## Nawigacja po prezentacji

| Klawisz | Akcja |
|---------|-------|
| → lub Space | Następny slajd |
| ← | Poprzedni slajd |
| F | Pełny ekran |
| S | Tryb prezentera (speaker notes) |
| O | Widok przeglądowy (overview) |
| B | Wygaszenie ekranu |
| Esc | Wyjście z pełnego ekranu |

## Tryb prezentera

Klawisz **S** otwiera okno prezentera z:
- Podglądem bieżącego slajdu
- Speaker notes do odczytania
- Zegarem i timerem
- Podglądem następnego slajdu

## Personalizacja

Aby zmienić motyw kolorystyczny, edytuj w nagłówku YAML:
```yaml
format:
  revealjs:
    theme: night   # możliwe: night, dark, moon, black, sky, beige, simple, serif, solarized, blood, white
```

Aby dostosować style, edytuj plik `custom.css`.

## Struktura prezentacji (17 slajdów)

1. Slajd tytułowy (YAML)
2. Spis treści (automatyczny)
3. **Wprowadzenie** — definicja, aktualność tematu 2026
4. **Kamień milowy I** — narodziny gatunku 2010–2012
5. Hunger in Los Angeles (2012) — szczegóły
6. Zasady gatunku de la Peñy
7. **Kamień milowy II** — dyplomacja humanitarna 2015
8. Clouds Over Sidra + The Displaced (NYT)
9. **Kamień milowy III** — dojrzałość narracyjna 2016–2018
10. 6×9 Guardian — model hybrydowy
11. Przegląd porównawczy 2012–2018 (tabela)
12. **Ewolucja form narracyjnych** — spektrum immersji
13. Modele narracyjne: świadek → liquid
14. **Bariery** — monetyzacja
15. Bariery — koszty i workflow
16. Bariery — etyka + skala odbioru
17. **Dziennikarstwo immersyjne w erze AI 2024–2026**
18. Perspektywy do 2030 — szanse i zagrożenia
19. **Wnioski** — 6 tez badawczych
20. Rekomendacje dla redakcji
21. Podsumowanie (oś czasu)
22. Slajd końcowy — źródła

## Źródła

Prezentacja oparta na:
- Reuters Institute, *Trends and Predictions 2026*
- Nonny de la Peña, *Immersive Journalism* (MIT Press, 2010)
- Associated Press, *Journalism and Virtual Reality* (2017)
- Projekt iStream, Erasmus+ KA220-HED
