# Momentum (m4-ampliado-top5-mensual-tope25) – booms del momento

Período: 2017-10-06 → 2026-12-10 · 183 acciones · Parámetros: puntaje=mix, top_n=5, rebalanceo_dias=21, buffer=5, max_por_sector=3, filtro_mercado=False

## Resultado

| Métrica | Valor |
|---|---|
| retorno_anual (CAGR) | 40.4% |
| max_drawdown | -51.7% |
| retorno/caida (MAR) | 0.78 |
| retorno_total | 2144.0% |
| compras_por_anio | 20.92 |
| aciertos | 57.3% |
| retorno_prom_por_posicion | 30.8% |
| dias_prom_en_posicion | 62.85 |
| rotacion_anual | 7.52 |
| pct_en_acciones | 99.4% |
| pct_en_spy | 0.6% |
| spy_retorno_anual | 13.4% |
| spy_max_drawdown | -33.7% |

**Referencia:** las mismas 183 acciones en partes iguales rindieron 18.7% anual (caída máx. -35.3%). La diferencia contra SPY es en gran parte por haber elegido la lista hoy; la ventaja real de la estrategia se mide contra esta referencia.

## Retorno por año

| Año | Momentum | 50 en partes iguales | SPY |
|---|---|---|---|
| 2017 | 6.6% | 6.5% | 5.4% |
| 2018 | -14.3% | -4.0% | -4.6% |
| 2019 | 60.0% | 37.4% | 31.2% |
| 2020 | 248.2% | 39.0% | 18.3% |
| 2021 | -24.9% | 23.4% | 28.7% |
| 2022 | -5.6% | -15.1% | -18.2% |
| 2023 | 20.9% | 37.0% | 26.2% |
| 2024 | 71.3% | 20.5% | 24.9% |
| 2025 | 66.6% | 27.5% | 17.7% |
| 2026 | 80.2% | 11.8% | 4.0% |

## Qué acciones aportaron (posiciones cerradas)

| Ticker | Veces | Retorno promedio |
|---|---|---|
| TSLA | 3.0 | 259.7% |
| NIO | 3.0 | 226.1% |
| PLTR | 8.0 | 204.0% |
| ZM | 1.0 | 141.4% |
| MU | 7.0 | 133.4% |
| INTC | 1.0 | 81.6% |
| COIN | 1.0 | 80.9% |
| SE | 8.0 | 79.2% |
| MSTR | 5.0 | 64.4% |
| LRCX | 2.0 | 59.0% |

## Universo: 50 elegidas hoy vs. todas las que tienen CEDEAR

Misma configuración. 'Ampliado' = 183 acciones con CEDEAR en BYMA y liquidez suficiente. La columna 'partes iguales' muestra cuánto rinde cada lista sin estrategia.

| Universo | Acciones | Retorno anual | Caída máx. | Antes de 2023 | Desde 2023 | Partes iguales |
|---|---|---|---|---|---|---|
| base | 50 | 24.0% | -39.9% | 24.5% | 21.6% | 19.9% |
| ampliado | 183 | 40.4% | -51.7% | 27.8% | 32.4% | 18.7% |

## Qué pesa más en el resultado

Retorno anual promedio de todas las combinaciones que usan cada valor. 'Dentro' = hasta 2023-01-01 · 'Fuera' = desde 2023-01-01. Un parámetro es confiable si el mejor valor coincide dentro y fuera.

**puntaje** — impacto fuera de muestra: 12.1% (mejor dentro: r126, mejor fuera: r126)

| Valor | CAGR dentro | CAGR fuera | Caída fuera |
|---|---|---|---|
| mix | 30.2% | 34.3% | -38.7% |
| r126 | 53.1% | 46.4% | -39.8% |
| r252 | 36.7% | 45.5% | -42.6% |

**max_por_sector** — impacto fuera de muestra: 11.0% (mejor dentro: no, mejor fuera: 3)

| Valor | CAGR dentro | CAGR fuera | Caída fuera |
|---|---|---|---|
| 3 | 38.7% | 47.6% | -36.5% |
| no | 41.3% | 36.6% | -44.2% |

**top_n** — impacto fuera de muestra: 8.3% (mejor dentro: 5, mejor fuera: 5)

| Valor | CAGR dentro | CAGR fuera | Caída fuera |
|---|---|---|---|
| 10 | 34.2% | 38.3% | -38.2% |
| 5 | 46.2% | 46.6% | -42.7% |
| 8 | 39.5% | 41.3% | -40.3% |

**rebalanceo_dias** — impacto fuera de muestra: 4.5% (mejor dentro: 21, mejor fuera: 5)

| Valor | CAGR dentro | CAGR fuera | Caída fuera |
|---|---|---|---|
| 21 | 41.1% | 39.8% | -41.1% |
| 5 | 38.9% | 44.3% | -39.7% |

**buffer** — impacto fuera de muestra: 1.2% (mejor dentro: 10, mejor fuera: 5)

| Valor | CAGR dentro | CAGR fuera | Caída fuera |
|---|---|---|---|
| 10 | 41.1% | 41.5% | -40.1% |
| 5 | 38.8% | 42.7% | -40.6% |

## Top 10 combinaciones (elegidas con datos dentro de muestra)

| puntaje   |   top_n |   rebalanceo_dias |   buffer | max_por_sector   | in_retorno_anual (CAGR)   | in_max_drawdown   | out_retorno_anual (CAGR)   | out_max_drawdown   | out_spy_retorno_anual   |   out_compras_por_anio |
|:----------|--------:|------------------:|---------:|:-----------------|:--------------------------|:------------------|:---------------------------|:-------------------|:------------------------|-----------------------:|
| r126      |       5 |                21 |       10 | no               | 73.4%                     | -38.4%            | 53.9%                      | -46.5%             | 18.3%                   |                  19.06 |
| r126      |       5 |                21 |       10 | 3                | 71.9%                     | -41.3%            | 64.7%                      | -37.2%             | 18.3%                   |                  20.84 |
| r126      |       8 |                21 |       10 | no               | 65.2%                     | -37.5%            | 35.1%                      | -45.9%             | 18.3%                   |                  29.74 |
| r126      |       5 |                 5 |       10 | no               | 67.0%                     | -40.0%            | 39.5%                      | -46.8%             | 18.3%                   |                  23.64 |
| r126      |       8 |                21 |       10 | 3                | 60.2%                     | -38.3%            | 41.0%                      | -33.1%             | 18.3%                   |                  32.28 |
| r126      |       5 |                21 |        5 | no               | 63.9%                     | -41.8%            | 53.6%                      | -46.4%             | 18.3%                   |                  21.6  |
| r126      |       5 |                 5 |       10 | 3                | 61.6%                     | -40.4%            | 55.6%                      | -38.5%             | 18.3%                   |                  25.42 |
| r126      |       5 |                 5 |        5 | no               | 59.1%                     | -40.7%            | 48.8%                      | -44.1%             | 18.3%                   |                  29.48 |
| r126      |       5 |                21 |        5 | 3                | 66.2%                     | -45.9%            | 66.2%                      | -39.3%             | 18.3%                   |                  23.64 |
| r126      |       5 |                 5 |        5 | 3                | 56.8%                     | -39.9%            | 62.2%                      | -38.3%             | 18.3%                   |                  33.3  |

Correlación de ranking dentro vs fuera: **0.32**