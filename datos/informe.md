# Informe automático del escáner

Datos desde **2026-11-03 04:15** hasta **2026-11-30 01:15** (UTC) · 20 días con datos · 17.399 velas registradas · 671 señales.

Equilibrio con pago 90%: **52.6%**. Un resultado por debajo no gana plata; hace falta superarlo con margen.

Cómo leerlo: *Rango* es el margen razonable del acierto real dado el tamaño de la muestra. Como se miran muchos pares y niveles a la vez, algunos van a parecer buenos solo por azar; la marca **no es azar** aparece únicamente si sobrevive a la corrección de Holm.

## Normal o mejor (nivel ≥ 1)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| AUD/USD | 72 | 34.7% | 24.8% a 46.2% | -34.0% | por debajo del equilibrio |
| GBP/USD | 72 | 47.2% | 36.1% a 58.6% | -10.3% | no se puede afirmar nada todavía |
| USD/JPY | 72 | 55.6% | 44.1% a 66.5% | +5.6% | no se puede afirmar nada todavía |
| EUR/JPY | 71 | 49.3% | 38.0% a 60.7% | -6.3% | no se puede afirmar nada todavía |
| GBP/JPY | 70 | 55.7% | 44.1% a 66.8% | +5.9% | no se puede afirmar nada todavía |
| EUR/GBP | 69 | 56.5% | 44.8% a 67.6% | +7.4% | no se puede afirmar nada todavía |
| EUR/USD | 66 | 37.9% | 27.1% a 49.9% | -28.0% | por debajo del equilibrio |
| NZD/USD | 64 | 43.8% | 32.3% a 55.9% | -16.9% | no se puede afirmar nada todavía |
| USD/CHF | 63 | 54.0% | 41.8% a 65.7% | +2.5% | no se puede afirmar nada todavía |
| USD/CAD | 52 | 57.7% | 44.2% a 70.1% | +9.6% | no se puede afirmar nada todavía |
| TODOS LOS PARES | 671 | 49.0% | 45.3% a 52.8% | -6.8% | no se puede afirmar nada todavía |

## Fuerte o mejor (nivel ≥ 2)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 33 | 39.4% | 24.7% a 56.3% | -25.2% | no se puede afirmar nada todavía |
| AUD/USD | 32 | 37.5% | 22.9% a 54.7% | -28.7% | no se puede afirmar nada todavía |
| NZD/USD | 30 | 36.7% | 21.9% a 54.5% | -30.3% | no se puede afirmar nada todavía |
| USD/JPY | 25 | 60.0% | 40.7% a 76.6% | +14.0% | muy pocos datos |
| USD/CHF | 25 | 48.0% | 30.0% a 66.5% | -8.8% | muy pocos datos |
| EUR/JPY | 25 | 56.0% | 37.1% a 73.3% | +6.4% | muy pocos datos |
| GBP/USD | 24 | 37.5% | 21.2% a 57.3% | -28.7% | muy pocos datos |
| GBP/JPY | 22 | 59.1% | 38.7% a 76.7% | +12.3% | muy pocos datos |
| EUR/GBP | 15 | 53.3% | 30.1% a 75.2% | +1.3% | muy pocos datos |
| USD/CAD | 14 | 35.7% | 16.3% a 61.2% | -32.1% | muy pocos datos |
| TODOS LOS PARES | 245 | 45.7% | 39.6% a 52.0% | -13.1% | por debajo del equilibrio |

## Muy fuerte (nivel 3)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 30 | 36.7% | 21.9% a 54.5% | -30.3% | no se puede afirmar nada todavía |
| AUD/USD | 24 | 45.8% | 27.9% a 64.9% | -12.9% | muy pocos datos |
| NZD/USD | 24 | 37.5% | 21.2% a 57.3% | -28.7% | muy pocos datos |
| USD/CHF | 23 | 43.5% | 25.6% a 63.2% | -17.4% | muy pocos datos |
| USD/JPY | 22 | 63.6% | 43.0% a 80.3% | +20.9% | muy pocos datos |
| EUR/JPY | 22 | 50.0% | 30.7% a 69.3% | -5.0% | muy pocos datos |
| GBP/USD | 21 | 33.3% | 17.2% a 54.6% | -36.7% | muy pocos datos |
| GBP/JPY | 17 | 52.9% | 31.0% a 73.8% | +0.6% | muy pocos datos |
| EUR/GBP | 14 | 50.0% | 26.8% a 73.2% | -5.0% | muy pocos datos |
| USD/CAD | 12 | 41.7% | 19.3% a 68.0% | -20.8% | muy pocos datos |
| TODOS LOS PARES | 209 | 45.0% | 38.4% a 51.8% | -14.5% | por debajo del equilibrio |

## Chequeo por franja horaria (todas las señales, todos los pares)

Si el acierto se concentra en una sola franja, sobre todo la de cierre diario (21 a 24 UTC = 18 a 21 hs en Tucumán), desconfiá: suele ser un artefacto de precios poco confiables.

| Franja (UTC) | Equivale en Tucumán | Señales | Acierto |
|---|---|---|---|
| 00:00 a 06:00 | 21:00 a 03:00 | 194 | 47.9% |
| 06:00 a 13:00 | 03:00 a 10:00 | 178 | 59.0% |
| 13:00 a 21:00 | 10:00 a 18:00 | 240 | 37.9% |
| 21:00 a 24:00 | 18:00 a 21:00 | 59 | 67.8% |

## Cuántas señales entran por día

Promedio de señales por día (todos los niveles): AUD/USD 3.6, EUR/GBP 3.5, EUR/JPY 3.5, EUR/USD 3.3, GBP/JPY 3.5, GBP/USD 3.6, NZD/USD 3.2, USD/CAD 2.6, USD/CHF 3.1, USD/JPY 3.6. **Total: 33.5 por día.**

> Los números de esta página son resultados *teóricos* (entrada al abrir la vela siguiente, vencimiento al cerrarla, empate = pérdida). No incluyen spread, retrasos ni diferencias de precio de tu plataforma. Ningún resultado de acá es garantía de ganancia.
## Modelo de 30 minutos (en vivo)

Cada señal que el modelo marcó en datos recientes (todos posteriores a 2025, que el modelo nunca vio al entrenar), con su resultado teórico. **Esta es la prueba real.**

**Total:** 167 señales · acierto **49.1%** (rango 41.6% a 56.6%) · ganancia esperada -6.7% por operación · equilibrio 52.6% → no se puede afirmar nada todavía.

| Par | Señales | Acierto |
|---|---|---|
| AUD/USD | 28 | 60.7% |
| EUR/GBP | 19 | 57.9% |
| EUR/JPY | 14 | 57.1% |
| EUR/USD | 35 | 34.3% |
| GBP/JPY | 6 | 33.3% |
| GBP/USD | 27 | 63.0% |
| NZD/USD | 22 | 27.3% |
| USD/CAD | 5 | 40.0% |
| USD/CHF | 6 | 66.7% |
| USD/JPY | 5 | 60.0% |

