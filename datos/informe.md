# Informe automático del escáner

Datos desde **2026-11-03 04:15** hasta **2026-12-14 01:45** (UTC) · 30 días con datos · 26.657 velas registradas · 989 señales.

Equilibrio con pago 90%: **52.6%**. Un resultado por debajo no gana plata; hace falta superarlo con margen.

Cómo leerlo: *Rango* es el margen razonable del acierto real dado el tamaño de la muestra. Como se miran muchos pares y niveles a la vez, algunos van a parecer buenos solo por azar; la marca **no es azar** aparece únicamente si sobrevive a la corrección de Holm.

## Normal o mejor (nivel ≥ 1)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| AUD/USD | 109 | 42.2% | 33.4% a 51.6% | -19.8% | por debajo del equilibrio |
| EUR/USD | 107 | 37.4% | 28.8% a 46.8% | -29.0% | por debajo del equilibrio |
| USD/CHF | 107 | 52.3% | 43.0% a 61.6% | -0.6% | no se puede afirmar nada todavía |
| GBP/USD | 106 | 49.1% | 39.7% a 58.4% | -6.8% | no se puede afirmar nada todavía |
| EUR/GBP | 100 | 52.0% | 42.3% a 61.5% | -1.2% | no se puede afirmar nada todavía |
| USD/JPY | 99 | 58.6% | 48.7% a 67.8% | +11.3% | no se puede afirmar nada todavía |
| NZD/USD | 98 | 48.0% | 38.3% a 57.7% | -8.9% | no se puede afirmar nada todavía |
| GBP/JPY | 93 | 55.9% | 45.8% a 65.6% | +6.2% | no se puede afirmar nada todavía |
| EUR/JPY | 87 | 52.9% | 42.5% a 63.0% | +0.5% | no se puede afirmar nada todavía |
| USD/CAD | 83 | 50.6% | 40.1% a 61.1% | -3.9% | no se puede afirmar nada todavía |
| TODOS LOS PARES | 989 | 49.6% | 46.5% a 52.8% | -5.7% | no se puede afirmar nada todavía |

## Fuerte o mejor (nivel ≥ 2)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 57 | 36.8% | 25.5% a 49.8% | -30.0% | por debajo del equilibrio |
| AUD/USD | 48 | 50.0% | 36.4% a 63.6% | -5.0% | no se puede afirmar nada todavía |
| USD/CHF | 46 | 50.0% | 36.1% a 63.9% | -5.0% | no se puede afirmar nada todavía |
| NZD/USD | 45 | 42.2% | 29.0% a 56.7% | -19.8% | no se puede afirmar nada todavía |
| GBP/USD | 43 | 41.9% | 28.4% a 56.7% | -20.5% | no se puede afirmar nada todavía |
| USD/JPY | 36 | 61.1% | 44.9% a 75.2% | +16.1% | no se puede afirmar nada todavía |
| GBP/JPY | 29 | 58.6% | 40.7% a 74.5% | +11.4% | muy pocos datos |
| EUR/JPY | 29 | 58.6% | 40.7% a 74.5% | +11.4% | muy pocos datos |
| EUR/GBP | 26 | 50.0% | 32.1% a 67.9% | -5.0% | muy pocos datos |
| USD/CAD | 24 | 45.8% | 27.9% a 64.9% | -12.9% | muy pocos datos |
| TODOS LOS PARES | 383 | 48.3% | 43.3% a 53.3% | -8.2% | no se puede afirmar nada todavía |

## Muy fuerte (nivel 3)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 48 | 39.6% | 27.0% a 53.7% | -24.8% | no se puede afirmar nada todavía |
| USD/CHF | 40 | 47.5% | 32.9% a 62.5% | -9.8% | no se puede afirmar nada todavía |
| AUD/USD | 38 | 57.9% | 42.2% a 72.1% | +10.0% | no se puede afirmar nada todavía |
| NZD/USD | 36 | 44.4% | 29.5% a 60.4% | -15.6% | no se puede afirmar nada todavía |
| GBP/USD | 36 | 41.7% | 27.1% a 57.8% | -20.8% | no se puede afirmar nada todavía |
| USD/JPY | 32 | 62.5% | 45.3% a 77.1% | +18.8% | no se puede afirmar nada todavía |
| EUR/GBP | 25 | 48.0% | 30.0% a 66.5% | -8.8% | muy pocos datos |
| EUR/JPY | 23 | 47.8% | 29.2% a 67.0% | -9.1% | muy pocos datos |
| GBP/JPY | 23 | 56.5% | 36.8% a 74.4% | +7.4% | muy pocos datos |
| USD/CAD | 18 | 55.6% | 33.7% a 75.4% | +5.6% | muy pocos datos |
| TODOS LOS PARES | 319 | 49.2% | 43.8% a 54.7% | -6.5% | no se puede afirmar nada todavía |

## Chequeo por franja horaria (todas las señales, todos los pares)

Si el acierto se concentra en una sola franja, sobre todo la de cierre diario (21 a 24 UTC = 18 a 21 hs en Tucumán), desconfiá: suele ser un artefacto de precios poco confiables.

| Franja (UTC) | Equivale en Tucumán | Señales | Acierto |
|---|---|---|---|
| 00:00 a 06:00 | 21:00 a 03:00 | 277 | 48.4% |
| 06:00 a 13:00 | 03:00 a 10:00 | 314 | 51.0% |
| 13:00 a 21:00 | 10:00 a 18:00 | 321 | 45.8% |
| 21:00 a 24:00 | 18:00 a 21:00 | 77 | 64.9% |

## Cuántas señales entran por día

Promedio de señales por día (todos los niveles): AUD/USD 3.6, EUR/GBP 3.3, EUR/JPY 2.9, EUR/USD 3.6, GBP/JPY 3.1, GBP/USD 3.5, NZD/USD 3.3, USD/CAD 2.8, USD/CHF 3.6, USD/JPY 3.3. **Total: 33.0 por día.**

> Los números de esta página son resultados *teóricos* (entrada al abrir la vela siguiente, vencimiento al cerrarla, empate = pérdida). No incluyen spread, retrasos ni diferencias de precio de tu plataforma. Ningún resultado de acá es garantía de ganancia.
## Modelo de 30 minutos (en vivo)

Cada señal que el modelo marcó en datos recientes (todos posteriores a 2025, que el modelo nunca vio al entrenar), con su resultado teórico. **Esta es la prueba real.**

**Total:** 266 señales · acierto **50.4%** (rango 44.4% a 56.3%) · ganancia esperada -4.3% por operación · equilibrio 52.6% → no se puede afirmar nada todavía.

| Par | Señales | Acierto |
|---|---|---|
| AUD/USD | 51 | 58.8% |
| EUR/GBP | 32 | 59.4% |
| EUR/JPY | 23 | 56.5% |
| EUR/USD | 53 | 26.4% |
| GBP/JPY | 11 | 36.4% |
| GBP/USD | 37 | 64.9% |
| NZD/USD | 34 | 41.2% |
| USD/CAD | 7 | 57.1% |
| USD/CHF | 11 | 72.7% |
| USD/JPY | 7 | 57.1% |

