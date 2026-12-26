# Backtest – v4.1-retroceso-4R

Período: 2017-07-13 → 2026-12-24 · Tickers con datos: 50 de 50 · Capital inicial: USD 10,000

## Configuración actual

| Métrica | Valor |
|---|---|
| operaciones | 637 |
| win_rate | 45.1% |
| r_promedio (expectancy) | 0.17 |
| ganancia_prom_R | 1.57 |
| perdida_prom_R | -0.98 |
| profit_factor | 1.31 |
| dias_prom_en_posicion | 14.19 |
| retorno_total | 145.6% |
| retorno_anual (CAGR) | 10.0% |
| max_drawdown | -23.1% |
| retorno/caida (MAR) | 0.43 |
| exposicion_prom | 69.6% |
| spy_retorno_anual | 14.2% |
| spy_max_drawdown | -33.7% |

## Retorno por año

| Año | Agente | SPY |
|---|---|---|
| 2017 | 13.7% | 10.3% |
| 2018 | -9.3% | -4.6% |
| 2019 | 15.5% | 31.2% |
| 2020 | 11.5% | 18.3% |
| 2021 | 0.1% | 28.7% |
| 2022 | 13.4% | -18.2% |
| 2023 | 7.6% | 26.2% |
| 2024 | 22.3% | 24.9% |
| 2025 | 16.8% | 17.7% |
| 2026 | 6.1% | 9.4% |

## Variantes de riesgo por operación

| Variante | operaciones | win_rate | r_promedio (expectancy) | retorno_anual (CAGR) | max_drawdown | exposicion_prom |
|---|---|---|---|---|---|---|
| efectivo en SPY: sí | 637 | 45.1% | 0.17 | 7.8% | -40.8% | 69.6% |
| riesgo 0.5% | 639 | 45.1% | 0.17 | 5.6% | -12.5% | 40.1% |
| riesgo 1.0% | 637 | 45.1% | 0.17 | 10.0% | -23.1% | 69.6% |
| riesgo 2.0% | 620 | 43.7% | 0.17 | 10.6% | -30.1% | 78.5% |

## Resultado por motivo de salida

| Motivo | Operaciones | R promedio |
|---|---|---|
| FIN PERÍODO | 3 | 0.91 |
| OBJETIVO | 15 | 3.93 |
| OBJETIVO (gap) | 7 | 4.68 |
| STOP | 213 | -1.07 |
| STOP (gap) | 71 | -1.34 |
| TIEMPO | 328 | 1.02 |

## Resultado por sector

| Sector | Operaciones | Win rate | R promedio | PnL USD |
|---|---|---|---|---|
| China | 12 | 42% | 0.38 | 955 |
| Consumo | 131 | 38% | 0.04 | -1,007 |
| Energía / Industria | 63 | 41% | 0.11 | 1,497 |
| Financieras | 86 | 48% | 0.16 | 2,089 |
| Latam / Brasil | 86 | 43% | 0.17 | 1,363 |
| Salud | 71 | 55% | 0.29 | 2,727 |
| Tecnología | 188 | 47% | 0.23 | 6,916 |

## Últimas 10 operaciones

| ticker   | sector              | fecha_entrada   |   precio_entrada |   stop_inicial |   objetivo |   cantidad | fecha_salida   |   precio_salida | motivo_salida   |   dias |   pnl_usd |   r_multiple |
|:---------|:--------------------|:----------------|-----------------:|---------------:|-----------:|-----------:|:---------------|----------------:|:----------------|-------:|----------:|-------------:|
| AMD      | Tecnología          | 2026-11-05      |          452.5   |       390.1    |   702.098  |     3.8793 | 2026-11-25     |         382.89  | STOP (gap)      |     14 |   -274.9  |        -1.14 |
| AMZN     | Tecnología          | 2026-11-03      |          248.59  |       233.192  |   310.181  |    16.0088 | 2026-12-02     |         262.47  | TIEMPO          |     20 |    209.93 |         0.85 |
| XOM      | Energía / Industria | 2026-11-09      |          162.792 |       153.313  |   200.712  |    26.089  | 2026-12-08     |         162.74  | TIEMPO          |     20 |    -14.11 |        -0.06 |
| CVX      | Energía / Industria | 2026-11-11      |          212.32  |       201.613  |   255.147  |    23.2799 | 2026-12-10     |         210.08  | TIEMPO          |     20 |    -66.9  |        -0.27 |
| MSFT     | Tecnología          | 2026-12-08      |          461.89  |       431.363  |   584      |     8.0326 | 2026-12-14     |         431.363 | STOP            |      4 |   -255.98 |        -1.04 |
| MRK      | Salud               | 2026-11-23      |          134.63  |       125.613  |   170.7    |    26.663  | 2026-12-22     |         136.19  | TIEMPO          |     20 |     30.76 |         0.13 |
| PYPL     | Tecnología          | 2026-11-25      |           55.44  |        52.1366 |    68.6534 |    72.2876 | 2026-12-24     |          57.17  | TIEMPO          |     20 |    112.85 |         0.47 |
| JNJ      | Salud               | 2026-12-14      |          256.06  |       243.481  |   306.376  |    18.9629 | 2026-12-24     |         257.76  | FIN PERÍODO     |      8 |     17.62 |         0.07 |
| BRK-B    | Financieras         | 2026-12-17      |          556.23  |       539.121  |   624.667  |    10.6834 | 2026-12-24     |         587.84  | FIN PERÍODO     |      5 |    319.37 |         1.75 |
| AAPL     | Tecnología          | 2026-12-18      |          331.72  |       317.627  |   388.091  |    16.3292 | 2026-12-24     |         345.67  | FIN PERÍODO     |      4 |    211.2  |         0.92 |