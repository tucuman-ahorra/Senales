# Informe automático del escáner

Datos desde **2026-11-03 04:15** hasta **2026-12-03 01:15** (UTC) · 23 días con datos · 20.190 velas registradas · 762 señales.

Equilibrio con pago 90%: **52.6%**. Un resultado por debajo no gana plata; hace falta superarlo con margen.

Cómo leerlo: *Rango* es el margen razonable del acierto real dado el tamaño de la muestra. Como se miran muchos pares y niveles a la vez, algunos van a parecer buenos solo por azar; la marca **no es azar** aparece únicamente si sobrevive a la corrección de Holm.

## Normal o mejor (nivel ≥ 1)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| GBP/USD | 83 | 47.0% | 36.6% a 57.6% | -10.7% | no se puede afirmar nada todavía |
| AUD/USD | 82 | 36.6% | 27.0% a 47.4% | -30.5% | por debajo del equilibrio |
| USD/JPY | 81 | 55.6% | 44.7% a 65.9% | +5.6% | no se puede afirmar nada todavía |
| GBP/JPY | 81 | 55.6% | 44.7% a 65.9% | +5.6% | no se puede afirmar nada todavía |
| USD/CHF | 80 | 52.5% | 41.7% a 63.1% | -0.2% | no se puede afirmar nada todavía |
| EUR/USD | 77 | 37.7% | 27.7% a 48.8% | -28.4% | por debajo del equilibrio |
| EUR/GBP | 76 | 56.6% | 45.4% a 67.1% | +7.5% | no se puede afirmar nada todavía |
| EUR/JPY | 74 | 50.0% | 38.9% a 61.1% | -5.0% | no se puede afirmar nada todavía |
| NZD/USD | 71 | 45.1% | 34.0% a 56.6% | -14.4% | no se puede afirmar nada todavía |
| USD/CAD | 57 | 57.9% | 45.0% a 69.8% | +10.0% | no se puede afirmar nada todavía |
| TODOS LOS PARES | 762 | 49.2% | 45.7% a 52.8% | -6.5% | no se puede afirmar nada todavía |

## Fuerte o mejor (nivel ≥ 2)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 40 | 35.0% | 22.1% a 50.5% | -33.5% | por debajo del equilibrio |
| AUD/USD | 36 | 38.9% | 24.8% a 55.1% | -26.1% | no se puede afirmar nada todavía |
| NZD/USD | 33 | 36.4% | 22.2% a 53.4% | -30.9% | no se puede afirmar nada todavía |
| USD/CHF | 32 | 43.8% | 28.2% a 60.7% | -16.9% | no se puede afirmar nada todavía |
| GBP/USD | 30 | 40.0% | 24.6% a 57.7% | -24.0% | no se puede afirmar nada todavía |
| USD/JPY | 28 | 53.6% | 35.8% a 70.5% | +1.8% | muy pocos datos |
| EUR/JPY | 27 | 55.6% | 37.3% a 72.4% | +5.6% | muy pocos datos |
| GBP/JPY | 24 | 58.3% | 38.8% a 75.5% | +10.8% | muy pocos datos |
| EUR/GBP | 16 | 56.2% | 33.2% a 76.9% | +6.9% | muy pocos datos |
| USD/CAD | 16 | 37.5% | 18.5% a 61.4% | -28.7% | muy pocos datos |
| TODOS LOS PARES | 282 | 44.3% | 38.6% a 50.2% | -15.8% | por debajo del equilibrio |

## Muy fuerte (nivel 3)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 36 | 33.3% | 20.2% a 49.7% | -36.7% | por debajo del equilibrio |
| USD/CHF | 28 | 39.3% | 23.6% a 57.6% | -25.4% | muy pocos datos |
| AUD/USD | 27 | 48.1% | 30.7% a 66.0% | -8.5% | muy pocos datos |
| NZD/USD | 26 | 38.5% | 22.4% a 57.5% | -26.9% | muy pocos datos |
| GBP/USD | 26 | 34.6% | 19.4% a 53.8% | -34.2% | muy pocos datos |
| USD/JPY | 25 | 56.0% | 37.1% a 73.3% | +6.4% | muy pocos datos |
| EUR/JPY | 23 | 47.8% | 29.2% a 67.0% | -9.1% | muy pocos datos |
| GBP/JPY | 18 | 55.6% | 33.7% a 75.4% | +5.6% | muy pocos datos |
| EUR/GBP | 15 | 53.3% | 30.1% a 75.2% | +1.3% | muy pocos datos |
| USD/CAD | 14 | 42.9% | 21.4% a 67.4% | -18.6% | muy pocos datos |
| TODOS LOS PARES | 238 | 43.7% | 37.5% a 50.0% | -17.0% | por debajo del equilibrio |

## Chequeo por franja horaria (todas las señales, todos los pares)

Si el acierto se concentra en una sola franja, sobre todo la de cierre diario (21 a 24 UTC = 18 a 21 hs en Tucumán), desconfiá: suele ser un artefacto de precios poco confiables.

| Franja (UTC) | Equivale en Tucumán | Señales | Acierto |
|---|---|---|---|
| 00:00 a 06:00 | 21:00 a 03:00 | 227 | 47.6% |
| 06:00 a 13:00 | 03:00 a 10:00 | 205 | 57.6% |
| 13:00 a 21:00 | 10:00 a 18:00 | 263 | 40.3% |
| 21:00 a 24:00 | 18:00 a 21:00 | 67 | 64.2% |

## Cuántas señales entran por día

Promedio de señales por día (todos los niveles): AUD/USD 3.6, EUR/GBP 3.3, EUR/JPY 3.2, EUR/USD 3.3, GBP/JPY 3.5, GBP/USD 3.6, NZD/USD 3.1, USD/CAD 2.5, USD/CHF 3.5, USD/JPY 3.5. **Total: 33.1 por día.**

> Los números de esta página son resultados *teóricos* (entrada al abrir la vela siguiente, vencimiento al cerrarla, empate = pérdida). No incluyen spread, retrasos ni diferencias de precio de tu plataforma. Ningún resultado de acá es garantía de ganancia.
## Modelo de 30 minutos (en vivo)

Cada señal que el modelo marcó en datos recientes (todos posteriores a 2025, que el modelo nunca vio al entrenar), con su resultado teórico. **Esta es la prueba real.**

**Total:** 191 señales · acierto **49.7%** (rango 42.7% a 56.8%) · ganancia esperada -5.5% por operación · equilibrio 52.6% → no se puede afirmar nada todavía.

| Par | Señales | Acierto |
|---|---|---|
| AUD/USD | 35 | 60.0% |
| EUR/GBP | 23 | 56.5% |
| EUR/JPY | 18 | 61.1% |
| EUR/USD | 40 | 30.0% |
| GBP/JPY | 6 | 33.3% |
| GBP/USD | 30 | 66.7% |
| NZD/USD | 23 | 30.4% |
| USD/CAD | 5 | 40.0% |
| USD/CHF | 6 | 66.7% |
| USD/JPY | 5 | 60.0% |

