# Informe automático del escáner

Datos desde **2026-11-03 04:15** hasta **2026-12-14 22:15** (UTC) · 30 días con datos · 27.477 velas registradas · 1014 señales.

Equilibrio con pago 90%: **52.6%**. Un resultado por debajo no gana plata; hace falta superarlo con margen.

Cómo leerlo: *Rango* es el margen razonable del acierto real dado el tamaño de la muestra. Como se miran muchos pares y niveles a la vez, algunos van a parecer buenos solo por azar; la marca **no es azar** aparece únicamente si sobrevive a la corrección de Holm.

## Normal o mejor (nivel ≥ 1)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| AUD/USD | 115 | 42.6% | 34.0% a 51.7% | -19.0% | por debajo del equilibrio |
| EUR/USD | 109 | 38.5% | 29.9% a 47.9% | -26.8% | por debajo del equilibrio |
| USD/CHF | 109 | 52.3% | 43.0% a 61.4% | -0.6% | no se puede afirmar nada todavía |
| GBP/USD | 108 | 50.0% | 40.7% a 59.3% | -5.0% | no se puede afirmar nada todavía |
| EUR/GBP | 102 | 52.0% | 42.4% a 61.4% | -1.3% | no se puede afirmar nada todavía |
| NZD/USD | 102 | 47.1% | 37.7% a 56.7% | -10.6% | no se puede afirmar nada todavía |
| USD/JPY | 100 | 58.0% | 48.2% a 67.2% | +10.2% | no se puede afirmar nada todavía |
| GBP/JPY | 96 | 57.3% | 47.3% a 66.7% | +8.9% | no se puede afirmar nada todavía |
| EUR/JPY | 89 | 53.9% | 43.6% a 63.9% | +2.5% | no se puede afirmar nada todavía |
| USD/CAD | 84 | 50.0% | 39.5% a 60.5% | -5.0% | no se puede afirmar nada todavía |
| TODOS LOS PARES | 1014 | 49.9% | 46.8% a 53.0% | -5.2% | no se puede afirmar nada todavía |

## Fuerte o mejor (nivel ≥ 2)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 59 | 39.0% | 27.6% a 51.7% | -25.9% | por debajo del equilibrio |
| AUD/USD | 53 | 50.9% | 37.9% a 63.9% | -3.2% | no se puede afirmar nada todavía |
| NZD/USD | 47 | 40.4% | 27.6% a 54.7% | -23.2% | no se puede afirmar nada todavía |
| USD/CHF | 46 | 50.0% | 36.1% a 63.9% | -5.0% | no se puede afirmar nada todavía |
| GBP/USD | 44 | 43.2% | 29.7% a 57.8% | -18.0% | no se puede afirmar nada todavía |
| USD/JPY | 36 | 61.1% | 44.9% a 75.2% | +16.1% | no se puede afirmar nada todavía |
| GBP/JPY | 30 | 60.0% | 42.3% a 75.4% | +14.0% | no se puede afirmar nada todavía |
| EUR/JPY | 29 | 58.6% | 40.7% a 74.5% | +11.4% | muy pocos datos |
| EUR/GBP | 26 | 50.0% | 32.1% a 67.9% | -5.0% | muy pocos datos |
| USD/CAD | 25 | 44.0% | 26.7% a 62.9% | -16.4% | muy pocos datos |
| TODOS LOS PARES | 395 | 48.6% | 43.7% a 53.5% | -7.6% | no se puede afirmar nada todavía |

## Muy fuerte (nivel 3)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 50 | 42.0% | 29.4% a 55.8% | -20.2% | no se puede afirmar nada todavía |
| AUD/USD | 41 | 56.1% | 41.0% a 70.1% | +6.6% | no se puede afirmar nada todavía |
| USD/CHF | 40 | 47.5% | 32.9% a 62.5% | -9.8% | no se puede afirmar nada todavía |
| NZD/USD | 38 | 42.1% | 27.9% a 57.8% | -20.0% | no se puede afirmar nada todavía |
| GBP/USD | 37 | 43.2% | 28.7% a 59.1% | -17.8% | no se puede afirmar nada todavía |
| USD/JPY | 32 | 62.5% | 45.3% a 77.1% | +18.8% | no se puede afirmar nada todavía |
| EUR/GBP | 25 | 48.0% | 30.0% a 66.5% | -8.8% | muy pocos datos |
| GBP/JPY | 24 | 58.3% | 38.8% a 75.5% | +10.8% | muy pocos datos |
| EUR/JPY | 23 | 47.8% | 29.2% a 67.0% | -9.1% | muy pocos datos |
| USD/CAD | 19 | 52.6% | 31.7% a 72.7% | -0.0% | muy pocos datos |
| TODOS LOS PARES | 329 | 49.2% | 43.9% a 54.6% | -6.4% | no se puede afirmar nada todavía |

## Chequeo por franja horaria (todas las señales, todos los pares)

Si el acierto se concentra en una sola franja, sobre todo la de cierre diario (21 a 24 UTC = 18 a 21 hs en Tucumán), desconfiá: suele ser un artefacto de precios poco confiables.

| Franja (UTC) | Equivale en Tucumán | Señales | Acierto |
|---|---|---|---|
| 00:00 a 06:00 | 21:00 a 03:00 | 284 | 49.3% |
| 06:00 a 13:00 | 03:00 a 10:00 | 319 | 51.4% |
| 13:00 a 21:00 | 10:00 a 18:00 | 330 | 45.5% |
| 21:00 a 24:00 | 18:00 a 21:00 | 81 | 64.2% |

## Cuántas señales entran por día

Promedio de señales por día (todos los niveles): AUD/USD 3.8, EUR/GBP 3.4, EUR/JPY 3.0, EUR/USD 3.6, GBP/JPY 3.2, GBP/USD 3.6, NZD/USD 3.4, USD/CAD 2.8, USD/CHF 3.6, USD/JPY 3.3. **Total: 33.8 por día.**

> Los números de esta página son resultados *teóricos* (entrada al abrir la vela siguiente, vencimiento al cerrarla, empate = pérdida). No incluyen spread, retrasos ni diferencias de precio de tu plataforma. Ningún resultado de acá es garantía de ganancia.
## Modelo de 30 minutos (en vivo)

Cada señal que el modelo marcó en datos recientes (todos posteriores a 2025, que el modelo nunca vio al entrenar), con su resultado teórico. **Esta es la prueba real.**

**Total:** 277 señales · acierto **51.6%** (rango 45.8% a 57.4%) · ganancia esperada -1.9% por operación · equilibrio 52.6% → no se puede afirmar nada todavía.

| Par | Señales | Acierto |
|---|---|---|
| AUD/USD | 55 | 58.2% |
| EUR/GBP | 35 | 62.9% |
| EUR/JPY | 23 | 56.5% |
| EUR/USD | 55 | 29.1% |
| GBP/JPY | 11 | 36.4% |
| GBP/USD | 37 | 64.9% |
| NZD/USD | 35 | 42.9% |
| USD/CAD | 8 | 62.5% |
| USD/CHF | 11 | 72.7% |
| USD/JPY | 7 | 57.1% |

