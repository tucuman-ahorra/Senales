# Informe automático del escáner

Datos desde **2026-11-03 04:15** hasta **2026-12-01 03:15** (UTC) · 21 días con datos · 18.387 velas registradas · 703 señales.

Equilibrio con pago 90%: **52.6%**. Un resultado por debajo no gana plata; hace falta superarlo con margen.

Cómo leerlo: *Rango* es el margen razonable del acierto real dado el tamaño de la muestra. Como se miran muchos pares y niveles a la vez, algunos van a parecer buenos solo por azar; la marca **no es azar** aparece únicamente si sobrevive a la corrección de Holm.

## Normal o mejor (nivel ≥ 1)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| AUD/USD | 76 | 32.9% | 23.4% a 44.1% | -37.5% | por debajo del equilibrio |
| GBP/USD | 75 | 46.7% | 35.8% a 57.8% | -11.3% | no se puede afirmar nada todavía |
| USD/JPY | 75 | 57.3% | 46.1% a 67.9% | +8.9% | no se puede afirmar nada todavía |
| GBP/JPY | 75 | 54.7% | 43.4% a 65.4% | +3.9% | no se puede afirmar nada todavía |
| EUR/GBP | 72 | 56.9% | 45.4% a 67.7% | +8.2% | no se puede afirmar nada todavía |
| EUR/JPY | 72 | 48.6% | 37.4% a 59.9% | -7.6% | no se puede afirmar nada todavía |
| EUR/USD | 70 | 38.6% | 28.0% a 50.3% | -26.7% | por debajo del equilibrio |
| NZD/USD | 68 | 44.1% | 32.9% a 55.9% | -16.2% | no se puede afirmar nada todavía |
| USD/CHF | 67 | 53.7% | 41.9% a 65.1% | +2.1% | no se puede afirmar nada todavía |
| USD/CAD | 53 | 56.6% | 43.3% a 69.0% | +7.5% | no se puede afirmar nada todavía |
| TODOS LOS PARES | 703 | 48.8% | 45.1% a 52.5% | -7.3% | por debajo del equilibrio |

## Fuerte o mejor (nivel ≥ 2)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 35 | 37.1% | 23.2% a 53.7% | -29.4% | no se puede afirmar nada todavía |
| AUD/USD | 33 | 36.4% | 22.2% a 53.4% | -30.9% | no se puede afirmar nada todavía |
| NZD/USD | 32 | 34.4% | 20.4% a 51.7% | -34.7% | por debajo del equilibrio |
| USD/CHF | 27 | 48.1% | 30.7% a 66.0% | -8.5% | muy pocos datos |
| EUR/JPY | 26 | 53.8% | 35.5% a 71.2% | +2.3% | muy pocos datos |
| USD/JPY | 25 | 60.0% | 40.7% a 76.6% | +14.0% | muy pocos datos |
| GBP/USD | 25 | 36.0% | 20.2% a 55.5% | -31.6% | muy pocos datos |
| GBP/JPY | 24 | 58.3% | 38.8% a 75.5% | +10.8% | muy pocos datos |
| EUR/GBP | 16 | 56.2% | 33.2% a 76.9% | +6.9% | muy pocos datos |
| USD/CAD | 14 | 35.7% | 16.3% a 61.2% | -32.1% | muy pocos datos |
| TODOS LOS PARES | 257 | 44.7% | 38.8% a 50.9% | -15.0% | por debajo del equilibrio |

## Muy fuerte (nivel 3)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 32 | 34.4% | 20.4% a 51.7% | -34.7% | por debajo del equilibrio |
| NZD/USD | 25 | 36.0% | 20.2% a 55.5% | -31.6% | muy pocos datos |
| USD/CHF | 25 | 44.0% | 26.7% a 62.9% | -16.4% | muy pocos datos |
| AUD/USD | 24 | 45.8% | 27.9% a 64.9% | -12.9% | muy pocos datos |
| EUR/JPY | 23 | 47.8% | 29.2% a 67.0% | -9.1% | muy pocos datos |
| USD/JPY | 22 | 63.6% | 43.0% a 80.3% | +20.9% | muy pocos datos |
| GBP/USD | 22 | 31.8% | 16.4% a 52.7% | -39.5% | muy pocos datos |
| GBP/JPY | 18 | 55.6% | 33.7% a 75.4% | +5.6% | muy pocos datos |
| EUR/GBP | 15 | 53.3% | 30.1% a 75.2% | +1.3% | muy pocos datos |
| USD/CAD | 12 | 41.7% | 19.3% a 68.0% | -20.8% | muy pocos datos |
| TODOS LOS PARES | 218 | 44.5% | 38.1% a 51.1% | -15.5% | por debajo del equilibrio |

## Chequeo por franja horaria (todas las señales, todos los pares)

Si el acierto se concentra en una sola franja, sobre todo la de cierre diario (21 a 24 UTC = 18 a 21 hs en Tucumán), desconfiá: suele ser un artefacto de precios poco confiables.

| Franja (UTC) | Equivale en Tucumán | Señales | Acierto |
|---|---|---|---|
| 00:00 a 06:00 | 21:00 a 03:00 | 214 | 45.8% |
| 06:00 a 13:00 | 03:00 a 10:00 | 186 | 59.7% |
| 13:00 a 21:00 | 10:00 a 18:00 | 243 | 38.3% |
| 21:00 a 24:00 | 18:00 a 21:00 | 60 | 68.3% |

## Cuántas señales entran por día

Promedio de señales por día (todos los niveles): AUD/USD 3.6, EUR/GBP 3.4, EUR/JPY 3.4, EUR/USD 3.3, GBP/JPY 3.6, GBP/USD 3.6, NZD/USD 3.2, USD/CAD 2.5, USD/CHF 3.2, USD/JPY 3.6. **Total: 33.5 por día.**

> Los números de esta página son resultados *teóricos* (entrada al abrir la vela siguiente, vencimiento al cerrarla, empate = pérdida). No incluyen spread, retrasos ni diferencias de precio de tu plataforma. Ningún resultado de acá es garantía de ganancia.
## Modelo de 30 minutos (en vivo)

Cada señal que el modelo marcó en datos recientes (todos posteriores a 2025, que el modelo nunca vio al entrenar), con su resultado teórico. **Esta es la prueba real.**

**Total:** 181 señales · acierto **49.2%** (rango 42.0% a 56.4%) · ganancia esperada -6.6% por operación · equilibrio 52.6% → no se puede afirmar nada todavía.

| Par | Señales | Acierto |
|---|---|---|
| AUD/USD | 32 | 59.4% |
| EUR/GBP | 22 | 54.5% |
| EUR/JPY | 15 | 60.0% |
| EUR/USD | 38 | 31.6% |
| GBP/JPY | 6 | 33.3% |
| GBP/USD | 29 | 65.5% |
| NZD/USD | 23 | 30.4% |
| USD/CAD | 5 | 40.0% |
| USD/CHF | 6 | 66.7% |
| USD/JPY | 5 | 60.0% |

