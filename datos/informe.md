# Informe automático del escáner

Datos desde **2026-11-03 04:15** hasta **2026-12-01 15:15** (UTC) · 21 días con datos · 18.867 velas registradas · 731 señales.

Equilibrio con pago 90%: **52.6%**. Un resultado por debajo no gana plata; hace falta superarlo con margen.

Cómo leerlo: *Rango* es el margen razonable del acierto real dado el tamaño de la muestra. Como se miran muchos pares y niveles a la vez, algunos van a parecer buenos solo por azar; la marca **no es azar** aparece únicamente si sobrevive a la corrección de Holm.

## Normal o mejor (nivel ≥ 1)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| AUD/USD | 79 | 34.2% | 24.7% a 45.2% | -35.1% | por debajo del equilibrio |
| GBP/USD | 79 | 46.8% | 36.2% a 57.7% | -11.0% | no se puede afirmar nada todavía |
| USD/JPY | 77 | 55.8% | 44.7% a 66.4% | +6.1% | no se puede afirmar nada todavía |
| GBP/JPY | 77 | 54.5% | 43.5% a 65.2% | +3.6% | no se puede afirmar nada todavía |
| EUR/GBP | 75 | 57.3% | 46.1% a 67.9% | +8.9% | no se puede afirmar nada todavía |
| EUR/USD | 75 | 38.7% | 28.5% a 50.0% | -26.5% | por debajo del equilibrio |
| EUR/JPY | 74 | 50.0% | 38.9% a 61.1% | -5.0% | no se puede afirmar nada todavía |
| USD/CHF | 72 | 51.4% | 40.1% a 62.6% | -2.4% | no se puede afirmar nada todavía |
| NZD/USD | 69 | 44.9% | 33.8% a 56.6% | -14.6% | no se puede afirmar nada todavía |
| USD/CAD | 54 | 57.4% | 44.2% a 69.7% | +9.1% | no se puede afirmar nada todavía |
| TODOS LOS PARES | 731 | 48.8% | 45.2% a 52.5% | -7.2% | por debajo del equilibrio |

## Fuerte o mejor (nivel ≥ 2)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 39 | 35.9% | 22.7% a 51.6% | -31.8% | por debajo del equilibrio |
| AUD/USD | 35 | 37.1% | 23.2% a 53.7% | -29.4% | no se puede afirmar nada todavía |
| NZD/USD | 33 | 36.4% | 22.2% a 53.4% | -30.9% | no se puede afirmar nada todavía |
| USD/CHF | 30 | 43.3% | 27.4% a 60.8% | -17.7% | no se puede afirmar nada todavía |
| GBP/USD | 28 | 39.3% | 23.6% a 57.6% | -25.4% | muy pocos datos |
| EUR/JPY | 27 | 55.6% | 37.3% a 72.4% | +5.6% | muy pocos datos |
| USD/JPY | 26 | 57.7% | 38.9% a 74.5% | +9.6% | muy pocos datos |
| GBP/JPY | 24 | 58.3% | 38.8% a 75.5% | +10.8% | muy pocos datos |
| EUR/GBP | 16 | 56.2% | 33.2% a 76.9% | +6.9% | muy pocos datos |
| USD/CAD | 14 | 35.7% | 16.3% a 61.2% | -32.1% | muy pocos datos |
| TODOS LOS PARES | 272 | 44.5% | 38.7% a 50.4% | -15.5% | por debajo del equilibrio |

## Muy fuerte (nivel 3)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 36 | 33.3% | 20.2% a 49.7% | -36.7% | por debajo del equilibrio |
| USD/CHF | 28 | 39.3% | 23.6% a 57.6% | -25.4% | muy pocos datos |
| NZD/USD | 26 | 38.5% | 22.4% a 57.5% | -26.9% | muy pocos datos |
| AUD/USD | 26 | 46.2% | 28.8% a 64.5% | -12.3% | muy pocos datos |
| GBP/USD | 24 | 33.3% | 18.0% a 53.3% | -36.7% | muy pocos datos |
| USD/JPY | 23 | 60.9% | 40.8% a 77.8% | +15.7% | muy pocos datos |
| EUR/JPY | 23 | 47.8% | 29.2% a 67.0% | -9.1% | muy pocos datos |
| GBP/JPY | 18 | 55.6% | 33.7% a 75.4% | +5.6% | muy pocos datos |
| EUR/GBP | 15 | 53.3% | 30.1% a 75.2% | +1.3% | muy pocos datos |
| USD/CAD | 12 | 41.7% | 19.3% a 68.0% | -20.8% | muy pocos datos |
| TODOS LOS PARES | 231 | 43.7% | 37.5% a 50.2% | -16.9% | por debajo del equilibrio |

## Chequeo por franja horaria (todas las señales, todos los pares)

Si el acierto se concentra en una sola franja, sobre todo la de cierre diario (21 a 24 UTC = 18 a 21 hs en Tucumán), desconfiá: suele ser un artefacto de precios poco confiables.

| Franja (UTC) | Equivale en Tucumán | Señales | Acierto |
|---|---|---|---|
| 00:00 a 06:00 | 21:00 a 03:00 | 215 | 45.6% |
| 06:00 a 13:00 | 03:00 a 10:00 | 200 | 58.0% |
| 13:00 a 21:00 | 10:00 a 18:00 | 256 | 39.8% |
| 21:00 a 24:00 | 18:00 a 21:00 | 60 | 68.3% |

## Cuántas señales entran por día

Promedio de señales por día (todos los niveles): AUD/USD 3.8, EUR/GBP 3.6, EUR/JPY 3.5, EUR/USD 3.6, GBP/JPY 3.7, GBP/USD 3.8, NZD/USD 3.3, USD/CAD 2.6, USD/CHF 3.4, USD/JPY 3.7. **Total: 34.8 por día.**

> Los números de esta página son resultados *teóricos* (entrada al abrir la vela siguiente, vencimiento al cerrarla, empate = pérdida). No incluyen spread, retrasos ni diferencias de precio de tu plataforma. Ningún resultado de acá es garantía de ganancia.
## Modelo de 30 minutos (en vivo)

Cada señal que el modelo marcó en datos recientes (todos posteriores a 2025, que el modelo nunca vio al entrenar), con su resultado teórico. **Esta es la prueba real.**

**Total:** 187 señales · acierto **49.2%** (rango 42.1% a 56.3%) · ganancia esperada -6.5% por operación · equilibrio 52.6% → no se puede afirmar nada todavía.

| Par | Señales | Acierto |
|---|---|---|
| AUD/USD | 33 | 60.6% |
| EUR/GBP | 23 | 56.5% |
| EUR/JPY | 16 | 56.2% |
| EUR/USD | 40 | 30.0% |
| GBP/JPY | 6 | 33.3% |
| GBP/USD | 30 | 66.7% |
| NZD/USD | 23 | 30.4% |
| USD/CAD | 5 | 40.0% |
| USD/CHF | 6 | 66.7% |
| USD/JPY | 5 | 60.0% |

