# Data Mining w Pythonie

**Studia podyplomowe „Sztuczna inteligencja i analiza danych w Pythonie”** · Politechnika Gdańska

**Autor:** Patryk Jarmużewski

Zadania z przedmiotu na danych fikcyjnego sklepu internetowego **NovaShop**: sesje, transakcje, zdarzenia i dzienne wskaźniki operacyjne.

## Zawartość

| Folder | Temat | Co jest w środku |
|---|---|---|
| [`szeregi_czasowe_II/`](szeregi_czasowe_II) | Prognozowanie szeregów czasowych | Część z zajęć (liczba zamówień) i zadanie domowe: prognoza `conversion_rate` |
| [`reguly_asocjacyjne/`](reguly_asocjacyjne) | Reguły asocjacyjne (analiza koszykowa) | Support, confidence i lift, Apriori (`mlxtend`), filtrowanie i interpretacja biznesowa reguł |

## Szeregi czasowe II: prognoza `conversion_rate`

Porównanie modeli na uczciwym podziale czasowym: train od 01.01 do 19.10.2025, test od 20.10 do 31.12.2025.

| Model | MAE (p.p.) | Poprawa względem seasonal naive |
|---|---:|---:|
| **ETS: trend + sezonowość tygodniowa** | **0,306** | **29,3%** |
| SARIMA / auto-ARIMA (1,1,3)(2,0,2)[7] | 0,337 | 22,2% |
| Seasonal naive | 0,433 | — |
| Naive | 0,441 | −1,9% |

**Najważniejsze obserwacje:**
- Konwersja ma łagodny trend rosnący (z 4,2% w styczniu do 4,8–5,0% w listopadzie i grudniu).
- Konwersja ma wyraźny rytm tygodniowy: najniższa jest w poniedziałek, najwyższa w piątek i sobotę.
- W danych są trzy anomalie: dwa nagłe spadki (18.02 i 07.04) oraz Black Friday (28.11).
- Najwięcej daje uwzględnienie sezonowości tygodniowej. Modele wygładzające szum wyraźnie wygrywają z baseline'ami, które go kopiują.
- Ograniczenia: wynik pochodzi z jednego podziału 80/20, nie ma walidacji kroczącej, a modele nie korzystają ze zmiennych objaśniających (`campaign_active`, `site_latency_ms`).

## Reguły asocjacyjne

- Ręczne liczenie support, confidence i lift dla pary produktów.
- Macierz koszykowa i algorytm Apriori.
- Wpływ progu `min_support` na liczbę częstych zbiorów.
- Wybór i interpretacja reguł z rekomendacjami biznesowymi, np. cross-selling i zestawy produktów.

Plik `novashop_transactions.csv` pochodzi z materiałów kursu i nie ma go w repozytorium. Żeby uruchomić notatnik, połóż go obok pliku `.ipynb`.

## Uruchomienie

```bash
pip install pandas numpy matplotlib scikit-learn statsmodels pmdarima mlxtend
jupyter notebook
```

**Technologie:** Python, pandas, NumPy, matplotlib, scikit-learn, statsmodels (ETS, dekompozycja), pmdarima (auto-ARIMA), mlxtend (Apriori)
