# Informe automático del escáner

Datos desde **2026-11-03 04:15** hasta **2026-12-01 08:15** (UTC) · 21 días con datos · 18.587 velas registradas · 716 señales.

Equilibrio con pago 90%: **52.6%**. Un resultado por debajo no gana plata; hace falta superarlo con margen.

Cómo leerlo: *Rango* es el margen razonable del acierto real dado el tamaño de la muestra. Como se miran muchos pares y niveles a la vez, algunos van a parecer buenos solo por azar; la marca **no es azar** aparece únicamente si sobrevive a la corrección de Holm.

## Normal o mejor (nivel ≥ 1)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| GBP/USD | 78 | 46.2% | 35.5% a 57.1% | -12.3% | no se puede afirmar nada todavía |
| AUD/USD | 77 | 33.8% | 24.2% a 44.9% | -35.8% | por debajo del equilibrio |
| USD/JPY | 76 | 56.6% | 45.4% a 67.1% | +7.5% | no se puede afirmar nada todavía |
| GBP/JPY | 75 | 54.7% | 43.4% a 65.4% | +3.9% | no se puede afirmar nada todavía |
| EUR/GBP | 74 | 56.8% | 45.4% a 67.4% | +7.8% | no se puede afirmar nada todavía |
| EUR/USD | 73 | 37.0% | 26.8% a 48.5% | -29.7% | por debajo del equilibrio |
| EUR/JPY | 72 | 48.6% | 37.4% a 59.9% | -7.6% | no se puede afirmar nada todavía |
| USD/CHF | 70 | 52.9% | 41.3% a 64.1% | +0.4% | no se puede afirmar nada todavía |
| NZD/USD | 68 | 44.1% | 32.9% a 55.9% | -16.2% | no se puede afirmar nada todavía |
| USD/CAD | 53 | 56.6% | 43.3% a 69.0% | +7.5% | no se puede afirmar nada todavía |
| TODOS LOS PARES | 716 | 48.5% | 44.8% a 52.1% | -7.9% | por debajo del equilibrio |

## Fuerte o mejor (nivel ≥ 2)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 38 | 34.2% | 21.2% a 50.1% | -35.0% | por debajo del equilibrio |
| AUD/USD | 34 | 38.2% | 23.9% a 55.0% | -27.4% | no se puede afirmar nada todavía |
| NZD/USD | 32 | 34.4% | 20.4% a 51.7% | -34.7% | por debajo del equilibrio |
| USD/CHF | 28 | 46.4% | 29.5% a 64.2% | -11.8% | muy pocos datos |
| GBP/USD | 27 | 37.0% | 21.5% a 55.8% | -29.6% | muy pocos datos |
| USD/JPY | 26 | 57.7% | 38.9% a 74.5% | +9.6% | muy pocos datos |
| EUR/JPY | 26 | 53.8% | 35.5% a 71.2% | +2.3% | muy pocos datos |
| GBP/JPY | 24 | 58.3% | 38.8% a 75.5% | +10.8% | muy pocos datos |
| EUR/GBP | 16 | 56.2% | 33.2% a 76.9% | +6.9% | muy pocos datos |
| USD/CAD | 14 | 35.7% | 16.3% a 61.2% | -32.1% | muy pocos datos |
| TODOS LOS PARES | 265 | 44.2% | 38.3% a 50.2% | -16.1% | por debajo del equilibrio |

## Muy fuerte (nivel 3)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 35 | 31.4% | 18.6% a 48.0% | -40.3% | por debajo del equilibrio |
| USD/CHF | 26 | 42.3% | 25.5% a 61.1% | -19.6% | muy pocos datos |
| NZD/USD | 25 | 36.0% | 20.2% a 55.5% | -31.6% | muy pocos datos |
| AUD/USD | 25 | 48.0% | 30.0% a 66.5% | -8.8% | muy pocos datos |
| GBP/USD | 24 | 33.3% | 18.0% a 53.3% | -36.7% | muy pocos datos |
| USD/JPY | 23 | 60.9% | 40.8% a 77.8% | +15.7% | muy pocos datos |
| EUR/JPY | 23 | 47.8% | 29.2% a 67.0% | -9.1% | muy pocos datos |
| GBP/JPY | 18 | 55.6% | 33.7% a 75.4% | +5.6% | muy pocos datos |
| EUR/GBP | 15 | 53.3% | 30.1% a 75.2% | +1.3% | muy pocos datos |
| USD/CAD | 12 | 41.7% | 19.3% a 68.0% | -20.8% | muy pocos datos |
| TODOS LOS PARES | 226 | 43.8% | 37.5% a 50.3% | -16.8% | por debajo del equilibrio |

## Chequeo por franja horaria (todas las señales, todos los pares)

Si el acierto se concentra en una sola franja, sobre todo la de cierre diario (21 a 24 UTC = 18 a 21 hs en Tucumán), desconfiá: suele ser un artefacto de precios poco confiables.

| Franja (UTC) | Equivale en Tucumán | Señales | Acierto |
|---|---|---|---|
| 00:00 a 06:00 | 21:00 a 03:00 | 215 | 45.6% |
| 06:00 a 13:00 | 03:00 a 10:00 | 198 | 58.1% |
| 13:00 a 21:00 | 10:00 a 18:00 | 243 | 38.3% |
| 21:00 a 24:00 | 18:00 a 21:00 | 60 | 68.3% |

## Cuántas señales entran por día

Promedio de señales por día (todos los niveles): AUD/USD 3.7, EUR/GBP 3.5, EUR/JPY 3.4, EUR/USD 3.5, GBP/JPY 3.6, GBP/USD 3.7, NZD/USD 3.2, USD/CAD 2.5, USD/CHF 3.3, USD/JPY 3.6. **Total: 34.1 por día.**

> Los números de esta página son resultados *teóricos* (entrada al abrir la vela siguiente, vencimiento al cerrarla, empate = pérdida). No incluyen spread, retrasos ni diferencias de precio de tu plataforma. Ningún resultado de acá es garantía de ganancia.
## Modelo de 30 minutos (en vivo)

Cada señal que el modelo marcó en datos recientes (todos posteriores a 2025, que el modelo nunca vio al entrenar), con su resultado teórico. **Esta es la prueba real.**

**Total:** 184 señales · acierto **49.5%** (rango 42.3% a 56.6%) · ganancia esperada -6.0% por operación · equilibrio 52.6% → no se puede afirmar nada todavía.

| Par | Señales | Acierto |
|---|---|---|
| AUD/USD | 33 | 60.6% |
| EUR/GBP | 22 | 54.5% |
| EUR/JPY | 15 | 60.0% |
| EUR/USD | 39 | 30.8% |
| GBP/JPY | 6 | 33.3% |
| GBP/USD | 30 | 66.7% |
| NZD/USD | 23 | 30.4% |
| USD/CAD | 5 | 40.0% |
| USD/CHF | 6 | 66.7% |
| USD/JPY | 5 | 60.0% |

