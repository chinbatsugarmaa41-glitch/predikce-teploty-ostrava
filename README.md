# Predikce hodinové teploty v Ostravě

## Popis projektu
Cílem projektu je predikovat hodinovou teplotu vzduchu v Ostravě pomocí metod hlubokého učení a porovnat jejich přesnost s jednoduchými predikčními modely.

## Použitá data
- Zdroj: Open-Meteo Historical Weather API
- Lokalita: Ostrava, Česká republika
- Období: 2015–2025
- Počet záznamů: 96 432 hodinových záznamů
- Cílová proměnná: `temperature_2m`

## Použité modely
- Persistence
- Seasonal Naive
- LSTM
- Chronos-Bolt Small

## Výsledky
| Model | Test MAE | Test RMSE |
|---|---:|---:|
| Persistence | 3.3908 | 4.6253 |
| Seasonal Naive | 2.4427 | 3.2110 |
| LSTM | 1.6014 | 2.1770 |
| Chronos-Bolt Small | 1.7918 | 2.5027 |

## Použité technologie
- Python
- PyTorch
- Pandas
- NumPy
- Matplotlib
- Chronos-Bolt

### Použitý hardware

Projekt byl vytvořen a spuštěn v prostředí Google Colab s využitím GPU akcelerátoru NVIDIA T4.

## Autor
Semestrální projekt

## Model Comparison

![Comparison of models](comparison_models%20(1).png)
