# Informe automático del escáner

Datos desde **2026-11-03 04:15** hasta **2026-12-14 06:45** (UTC) · 30 días con datos · 26.857 velas registradas · 997 señales.

Equilibrio con pago 90%: **52.6%**. Un resultado por debajo no gana plata; hace falta superarlo con margen.

Cómo leerlo: *Rango* es el margen razonable del acierto real dado el tamaño de la muestra. Como se miran muchos pares y niveles a la vez, algunos van a parecer buenos solo por azar; la marca **no es azar** aparece únicamente si sobrevive a la corrección de Holm.

## Normal o mejor (nivel ≥ 1)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| AUD/USD | 112 | 42.9% | 34.1% a 52.1% | -18.6% | por debajo del equilibrio |
| EUR/USD | 107 | 37.4% | 28.8% a 46.8% | -29.0% | por debajo del equilibrio |
| USD/CHF | 107 | 52.3% | 43.0% a 61.6% | -0.6% | no se puede afirmar nada todavía |
| GBP/USD | 107 | 49.5% | 40.2% a 58.9% | -5.9% | no se puede afirmar nada todavía |
| EUR/GBP | 100 | 52.0% | 42.3% a 61.5% | -1.2% | no se puede afirmar nada todavía |
| USD/JPY | 100 | 58.0% | 48.2% a 67.2% | +10.2% | no se puede afirmar nada todavía |
| NZD/USD | 99 | 48.5% | 38.9% a 58.2% | -7.9% | no se puede afirmar nada todavía |
| GBP/JPY | 94 | 56.4% | 46.3% a 66.0% | +7.1% | no se puede afirmar nada todavía |
| EUR/JPY | 88 | 53.4% | 43.1% a 63.5% | +1.5% | no se puede afirmar nada todavía |
| USD/CAD | 83 | 50.6% | 40.1% a 61.1% | -3.9% | no se puede afirmar nada todavía |
| TODOS LOS PARES | 997 | 49.8% | 46.8% a 52.9% | -5.3% | no se puede afirmar nada todavía |

## Fuerte o mejor (nivel ≥ 2)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 57 | 36.8% | 25.5% a 49.8% | -30.0% | por debajo del equilibrio |
| AUD/USD | 50 | 52.0% | 38.5% a 65.2% | -1.2% | no se puede afirmar nada todavía |
| USD/CHF | 46 | 50.0% | 36.1% a 63.9% | -5.0% | no se puede afirmar nada todavía |
| NZD/USD | 45 | 42.2% | 29.0% a 56.7% | -19.8% | no se puede afirmar nada todavía |
| GBP/USD | 43 | 41.9% | 28.4% a 56.7% | -20.5% | no se puede afirmar nada todavía |
| USD/JPY | 36 | 61.1% | 44.9% a 75.2% | +16.1% | no se puede afirmar nada todavía |
| GBP/JPY | 29 | 58.6% | 40.7% a 74.5% | +11.4% | muy pocos datos |
| EUR/JPY | 29 | 58.6% | 40.7% a 74.5% | +11.4% | muy pocos datos |
| EUR/GBP | 26 | 50.0% | 32.1% a 67.9% | -5.0% | muy pocos datos |
| USD/CAD | 24 | 45.8% | 27.9% a 64.9% | -12.9% | muy pocos datos |
| TODOS LOS PARES | 385 | 48.6% | 43.6% a 53.6% | -7.7% | no se puede afirmar nada todavía |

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
| 00:00 a 06:00 | 21:00 a 03:00 | 284 | 49.3% |
| 06:00 a 13:00 | 03:00 a 10:00 | 315 | 50.8% |
| 13:00 a 21:00 | 10:00 a 18:00 | 321 | 45.8% |
| 21:00 a 24:00 | 18:00 a 21:00 | 77 | 64.9% |

## Cuántas señales entran por día

Promedio de señales por día (todos los niveles): AUD/USD 3.7, EUR/GBP 3.3, EUR/JPY 2.9, EUR/USD 3.6, GBP/JPY 3.1, GBP/USD 3.6, NZD/USD 3.3, USD/CAD 2.8, USD/CHF 3.6, USD/JPY 3.3. **Total: 33.2 por día.**

> Los números de esta página son resultados *teóricos* (entrada al abrir la vela siguiente, vencimiento al cerrarla, empate = pérdida). No incluyen spread, retrasos ni diferencias de precio de tu plataforma. Ningún resultado de acá es garantía de ganancia.
## Modelo de 30 minutos (en vivo)

Cada señal que el modelo marcó en datos recientes (todos posteriores a 2025, que el modelo nunca vio al entrenar), con su resultado teórico. **Esta es la prueba real.**

**Total:** 270 señales · acierto **50.7%** (rango 44.8% a 56.7%) · ganancia esperada -3.6% por operación · equilibrio 52.6% → no se puede afirmar nada todavía.

| Par | Señales | Acierto |
|---|---|---|
| AUD/USD | 53 | 58.5% |
| EUR/GBP | 32 | 59.4% |
| EUR/JPY | 23 | 56.5% |
| EUR/USD | 54 | 27.8% |
| GBP/JPY | 11 | 36.4% |
| GBP/USD | 37 | 64.9% |
| NZD/USD | 35 | 42.9% |
| USD/CAD | 7 | 57.1% |
| USD/CHF | 11 | 72.7% |
| USD/JPY | 7 | 57.1% |

