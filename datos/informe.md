# Informe automático del escáner

Datos desde **2026-11-03 04:15** hasta **2026-12-11 03:15** (UTC) · 29 días con datos · 25.835 velas registradas · 942 señales.

Equilibrio con pago 90%: **52.6%**. Un resultado por debajo no gana plata; hace falta superarlo con margen.

Cómo leerlo: *Rango* es el margen razonable del acierto real dado el tamaño de la muestra. Como se miran muchos pares y niveles a la vez, algunos van a parecer buenos solo por azar; la marca **no es azar** aparece únicamente si sobrevive a la corrección de Holm.

## Normal o mejor (nivel ≥ 1)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| AUD/USD | 102 | 43.1% | 33.9% a 52.8% | -18.0% | no se puede afirmar nada todavía |
| EUR/USD | 101 | 39.6% | 30.6% a 49.4% | -24.8% | por debajo del equilibrio |
| GBP/USD | 101 | 50.5% | 40.9% a 60.0% | -4.1% | no se puede afirmar nada todavía |
| USD/CHF | 100 | 54.0% | 44.3% a 63.4% | +2.6% | no se puede afirmar nada todavía |
| EUR/GBP | 97 | 52.6% | 42.7% a 62.2% | -0.1% | no se puede afirmar nada todavía |
| USD/JPY | 95 | 57.9% | 47.8% a 67.3% | +10.0% | no se puede afirmar nada todavía |
| NZD/USD | 94 | 47.9% | 38.1% a 57.9% | -9.0% | no se puede afirmar nada todavía |
| GBP/JPY | 92 | 55.4% | 45.3% a 65.2% | +5.3% | no se puede afirmar nada todavía |
| EUR/JPY | 85 | 52.9% | 42.4% a 63.2% | +0.6% | no se puede afirmar nada todavía |
| USD/CAD | 75 | 54.7% | 43.4% a 65.4% | +3.9% | no se puede afirmar nada todavía |
| TODOS LOS PARES | 942 | 50.6% | 47.4% a 53.8% | -3.8% | no se puede afirmar nada todavía |

## Fuerte o mejor (nivel ≥ 2)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 51 | 41.2% | 28.8% a 54.8% | -21.8% | no se puede afirmar nada todavía |
| AUD/USD | 47 | 48.9% | 35.3% a 62.8% | -7.0% | no se puede afirmar nada todavía |
| NZD/USD | 43 | 41.9% | 28.4% a 56.7% | -20.5% | no se puede afirmar nada todavía |
| USD/CHF | 41 | 53.7% | 38.7% a 67.9% | +2.0% | no se puede afirmar nada todavía |
| GBP/USD | 41 | 43.9% | 29.9% a 59.0% | -16.6% | no se puede afirmar nada todavía |
| USD/JPY | 34 | 58.8% | 42.2% a 73.6% | +11.8% | no se puede afirmar nada todavía |
| GBP/JPY | 29 | 58.6% | 40.7% a 74.5% | +11.4% | muy pocos datos |
| EUR/JPY | 28 | 57.1% | 39.1% a 73.5% | +8.6% | muy pocos datos |
| EUR/GBP | 25 | 48.0% | 30.0% a 66.5% | -8.8% | muy pocos datos |
| USD/CAD | 21 | 52.4% | 32.4% a 71.7% | -0.5% | muy pocos datos |
| TODOS LOS PARES | 360 | 49.4% | 44.3% a 54.6% | -6.1% | no se puede afirmar nada todavía |

## Muy fuerte (nivel 3)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 47 | 40.4% | 27.6% a 54.7% | -23.2% | no se puede afirmar nada todavía |
| AUD/USD | 38 | 57.9% | 42.2% a 72.1% | +10.0% | no se puede afirmar nada todavía |
| USD/CHF | 37 | 51.4% | 35.9% a 66.6% | -2.4% | no se puede afirmar nada todavía |
| NZD/USD | 36 | 44.4% | 29.5% a 60.4% | -15.6% | no se puede afirmar nada todavía |
| GBP/USD | 36 | 41.7% | 27.1% a 57.8% | -20.8% | no se puede afirmar nada todavía |
| USD/JPY | 31 | 61.3% | 43.8% a 76.3% | +16.5% | no se puede afirmar nada todavía |
| EUR/GBP | 24 | 45.8% | 27.9% a 64.9% | -12.9% | muy pocos datos |
| EUR/JPY | 23 | 47.8% | 29.2% a 67.0% | -9.1% | muy pocos datos |
| GBP/JPY | 23 | 56.5% | 36.8% a 74.4% | +7.4% | muy pocos datos |
| USD/CAD | 18 | 55.6% | 33.7% a 75.4% | +5.6% | muy pocos datos |
| TODOS LOS PARES | 313 | 49.5% | 44.0% a 55.0% | -5.9% | no se puede afirmar nada todavía |

## Chequeo por franja horaria (todas las señales, todos los pares)

Si el acierto se concentra en una sola franja, sobre todo la de cierre diario (21 a 24 UTC = 18 a 21 hs en Tucumán), desconfiá: suele ser un artefacto de precios poco confiables.

| Franja (UTC) | Equivale en Tucumán | Señales | Acierto |
|---|---|---|---|
| 00:00 a 06:00 | 21:00 a 03:00 | 270 | 48.9% |
| 06:00 a 13:00 | 03:00 a 10:00 | 281 | 54.4% |
| 13:00 a 21:00 | 10:00 a 18:00 | 315 | 45.1% |
| 21:00 a 24:00 | 18:00 a 21:00 | 76 | 65.8% |

## Cuántas señales entran por día

Promedio de señales por día (todos los niveles): AUD/USD 3.5, EUR/GBP 3.3, EUR/JPY 2.9, EUR/USD 3.5, GBP/JPY 3.2, GBP/USD 3.5, NZD/USD 3.2, USD/CAD 2.6, USD/CHF 3.4, USD/JPY 3.3. **Total: 32.5 por día.**

> Los números de esta página son resultados *teóricos* (entrada al abrir la vela siguiente, vencimiento al cerrarla, empate = pérdida). No incluyen spread, retrasos ni diferencias de precio de tu plataforma. Ningún resultado de acá es garantía de ganancia.
## Modelo de 30 minutos (en vivo)

Cada señal que el modelo marcó en datos recientes (todos posteriores a 2025, que el modelo nunca vio al entrenar), con su resultado teórico. **Esta es la prueba real.**

**Total:** 248 señales · acierto **50.0%** (rango 43.8% a 56.2%) · ganancia esperada -5.0% por operación · equilibrio 52.6% → no se puede afirmar nada todavía.

| Par | Señales | Acierto |
|---|---|---|
| AUD/USD | 49 | 59.2% |
| EUR/GBP | 31 | 58.1% |
| EUR/JPY | 22 | 54.5% |
| EUR/USD | 49 | 26.5% |
| GBP/JPY | 10 | 30.0% |
| GBP/USD | 35 | 65.7% |
| NZD/USD | 29 | 41.4% |
| USD/CAD | 6 | 50.0% |
| USD/CHF | 10 | 70.0% |
| USD/JPY | 7 | 57.1% |

