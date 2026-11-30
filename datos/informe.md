# Informe automático del escáner

Datos desde **2026-11-03 04:15** hasta **2026-11-30 00:15** (UTC) · 20 días con datos · 17.359 velas registradas · 650 señales.

Equilibrio con pago 90%: **52.6%**. Un resultado por debajo no gana plata; hace falta superarlo con margen.

Cómo leerlo: *Rango* es el margen razonable del acierto real dado el tamaño de la muestra. Como se miran muchos pares y niveles a la vez, algunos van a parecer buenos solo por azar; la marca **no es azar** aparece únicamente si sobrevive a la corrección de Holm.

## Normal o mejor (nivel ≥ 1)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| USD/JPY | 71 | 56.3% | 44.8% a 67.3% | +7.0% | no se puede afirmar nada todavía |
| AUD/USD | 69 | 34.8% | 24.6% a 46.6% | -33.9% | por debajo del equilibrio |
| EUR/GBP | 69 | 56.5% | 44.8% a 67.6% | +7.4% | no se puede afirmar nada todavía |
| GBP/USD | 69 | 47.8% | 36.5% a 59.4% | -9.1% | no se puede afirmar nada todavía |
| GBP/JPY | 68 | 57.4% | 45.5% a 68.4% | +9.0% | no se puede afirmar nada todavía |
| EUR/JPY | 68 | 51.5% | 39.8% a 62.9% | -2.2% | no se puede afirmar nada todavía |
| EUR/USD | 62 | 40.3% | 29.0% a 52.7% | -23.4% | no se puede afirmar nada todavía |
| NZD/USD | 62 | 43.5% | 31.9% a 55.9% | -17.3% | no se puede afirmar nada todavía |
| USD/CHF | 62 | 53.2% | 41.0% a 65.1% | +1.1% | no se puede afirmar nada todavía |
| USD/CAD | 50 | 56.0% | 42.3% a 68.8% | +6.4% | no se puede afirmar nada todavía |
| TODOS LOS PARES | 650 | 49.7% | 45.9% a 53.5% | -5.6% | no se puede afirmar nada todavía |

## Fuerte o mejor (nivel ≥ 2)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 30 | 43.3% | 27.4% a 60.8% | -17.7% | no se puede afirmar nada todavía |
| AUD/USD | 29 | 37.9% | 22.7% a 56.0% | -27.9% | muy pocos datos |
| NZD/USD | 29 | 37.9% | 22.7% a 56.0% | -27.9% | muy pocos datos |
| USD/CHF | 25 | 48.0% | 30.0% a 66.5% | -8.8% | muy pocos datos |
| USD/JPY | 25 | 60.0% | 40.7% a 76.6% | +14.0% | muy pocos datos |
| EUR/JPY | 24 | 58.3% | 38.8% a 75.5% | +10.8% | muy pocos datos |
| GBP/USD | 23 | 39.1% | 22.2% a 59.2% | -25.7% | muy pocos datos |
| GBP/JPY | 21 | 61.9% | 40.9% a 79.2% | +17.6% | muy pocos datos |
| EUR/GBP | 15 | 53.3% | 30.1% a 75.2% | +1.3% | muy pocos datos |
| USD/CAD | 14 | 35.7% | 16.3% a 61.2% | -32.1% | muy pocos datos |
| TODOS LOS PARES | 235 | 47.2% | 40.9% a 53.6% | -10.3% | no se puede afirmar nada todavía |

## Muy fuerte (nivel 3)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 27 | 40.7% | 24.5% a 59.3% | -22.6% | muy pocos datos |
| NZD/USD | 23 | 39.1% | 22.2% a 59.2% | -25.7% | muy pocos datos |
| USD/CHF | 23 | 43.5% | 25.6% a 63.2% | -17.4% | muy pocos datos |
| USD/JPY | 22 | 63.6% | 43.0% a 80.3% | +20.9% | muy pocos datos |
| EUR/JPY | 21 | 52.4% | 32.4% a 71.7% | -0.5% | muy pocos datos |
| AUD/USD | 21 | 47.6% | 28.3% a 67.6% | -9.5% | muy pocos datos |
| GBP/USD | 20 | 35.0% | 18.1% a 56.7% | -33.5% | muy pocos datos |
| GBP/JPY | 16 | 56.2% | 33.2% a 76.9% | +6.9% | muy pocos datos |
| EUR/GBP | 14 | 50.0% | 26.8% a 73.2% | -5.0% | muy pocos datos |
| USD/CAD | 12 | 41.7% | 19.3% a 68.0% | -20.8% | muy pocos datos |
| TODOS LOS PARES | 199 | 46.7% | 39.9% a 53.7% | -11.2% | no se puede afirmar nada todavía |

## Chequeo por franja horaria (todas las señales, todos los pares)

Si el acierto se concentra en una sola franja, sobre todo la de cierre diario (21 a 24 UTC = 18 a 21 hs en Tucumán), desconfiá: suele ser un artefacto de precios poco confiables.

| Franja (UTC) | Equivale en Tucumán | Señales | Acierto |
|---|---|---|---|
| 00:00 a 06:00 | 21:00 a 03:00 | 173 | 50.3% |
| 06:00 a 13:00 | 03:00 a 10:00 | 178 | 59.0% |
| 13:00 a 21:00 | 10:00 a 18:00 | 240 | 37.9% |
| 21:00 a 24:00 | 18:00 a 21:00 | 59 | 67.8% |

## Cuántas señales entran por día

Promedio de señales por día (todos los niveles): AUD/USD 3.5, EUR/GBP 3.5, EUR/JPY 3.4, EUR/USD 3.1, GBP/JPY 3.4, GBP/USD 3.5, NZD/USD 3.1, USD/CAD 2.5, USD/CHF 3.1, USD/JPY 3.5. **Total: 32.5 por día.**

> Los números de esta página son resultados *teóricos* (entrada al abrir la vela siguiente, vencimiento al cerrarla, empate = pérdida). No incluyen spread, retrasos ni diferencias de precio de tu plataforma. Ningún resultado de acá es garantía de ganancia.
## Modelo de 30 minutos (en vivo)

Cada señal que el modelo marcó en datos recientes (todos posteriores a 2025, que el modelo nunca vio al entrenar), con su resultado teórico. **Esta es la prueba real.**

**Total:** 163 señales · acierto **49.7%** (rango 42.1% a 57.3%) · ganancia esperada -5.6% por operación · equilibrio 52.6% → no se puede afirmar nada todavía.

| Par | Señales | Acierto |
|---|---|---|
| AUD/USD | 27 | 59.3% |
| EUR/GBP | 19 | 57.9% |
| EUR/JPY | 14 | 57.1% |
| EUR/USD | 33 | 36.4% |
| GBP/JPY | 6 | 33.3% |
| GBP/USD | 26 | 65.4% |
| NZD/USD | 22 | 27.3% |
| USD/CAD | 5 | 40.0% |
| USD/CHF | 6 | 66.7% |
| USD/JPY | 5 | 60.0% |

