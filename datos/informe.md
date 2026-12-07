# Informe automático del escáner

Datos desde **2026-11-03 04:15** hasta **2026-12-07 15:15** (UTC) · 25 días con datos · 22.567 velas registradas · 830 señales.

Equilibrio con pago 90%: **52.6%**. Un resultado por debajo no gana plata; hace falta superarlo con margen.

Cómo leerlo: *Rango* es el margen razonable del acierto real dado el tamaño de la muestra. Como se miran muchos pares y niveles a la vez, algunos van a parecer buenos solo por azar; la marca **no es azar** aparece únicamente si sobrevive a la corrección de Holm.

## Normal o mejor (nivel ≥ 1)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| USD/CHF | 89 | 52.8% | 42.5% a 62.8% | +0.3% | no se puede afirmar nada todavía |
| GBP/USD | 89 | 47.2% | 37.2% a 57.5% | -10.3% | no se puede afirmar nada todavía |
| AUD/USD | 88 | 39.8% | 30.2% a 50.2% | -24.4% | por debajo del equilibrio |
| USD/JPY | 87 | 56.3% | 45.9% a 66.3% | +7.0% | no se puede afirmar nada todavía |
| EUR/USD | 87 | 37.9% | 28.5% a 48.4% | -27.9% | por debajo del equilibrio |
| GBP/JPY | 85 | 55.3% | 44.7% a 65.4% | +5.1% | no se puede afirmar nada todavía |
| EUR/GBP | 83 | 53.0% | 42.4% a 63.4% | +0.7% | no se puede afirmar nada todavía |
| NZD/USD | 79 | 45.6% | 35.0% a 56.5% | -13.4% | no se puede afirmar nada todavía |
| EUR/JPY | 78 | 51.3% | 40.4% a 62.1% | -2.6% | no se puede afirmar nada todavía |
| USD/CAD | 65 | 56.9% | 44.8% a 68.2% | +8.2% | no se puede afirmar nada todavía |
| TODOS LOS PARES | 830 | 49.4% | 46.0% a 52.8% | -6.1% | no se puede afirmar nada todavía |

## Fuerte o mejor (nivel ≥ 2)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 44 | 36.4% | 23.8% a 51.1% | -30.9% | por debajo del equilibrio |
| AUD/USD | 38 | 42.1% | 27.9% a 57.8% | -20.0% | no se puede afirmar nada todavía |
| GBP/USD | 36 | 41.7% | 27.1% a 57.8% | -20.8% | no se puede afirmar nada todavía |
| USD/CHF | 35 | 48.6% | 33.0% a 64.4% | -7.7% | no se puede afirmar nada todavía |
| NZD/USD | 35 | 37.1% | 23.2% a 53.7% | -29.4% | no se puede afirmar nada todavía |
| USD/JPY | 31 | 58.1% | 40.8% a 73.6% | +10.3% | no se puede afirmar nada todavía |
| EUR/JPY | 27 | 55.6% | 37.3% a 72.4% | +5.6% | muy pocos datos |
| GBP/JPY | 26 | 57.7% | 38.9% a 74.5% | +9.6% | muy pocos datos |
| EUR/GBP | 19 | 47.4% | 27.3% a 68.3% | -10.0% | muy pocos datos |
| USD/CAD | 19 | 47.4% | 27.3% a 68.3% | -10.0% | muy pocos datos |
| TODOS LOS PARES | 310 | 46.1% | 40.7% a 51.7% | -12.4% | por debajo del equilibrio |

## Muy fuerte (nivel 3)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 40 | 35.0% | 22.1% a 50.5% | -33.5% | por debajo del equilibrio |
| GBP/USD | 31 | 38.7% | 23.7% a 56.2% | -26.5% | no se puede afirmar nada todavía |
| USD/CHF | 31 | 45.2% | 29.2% a 62.2% | -14.2% | no se puede afirmar nada todavía |
| AUD/USD | 29 | 51.7% | 34.4% a 68.6% | -1.7% | muy pocos datos |
| USD/JPY | 28 | 60.7% | 42.4% a 76.4% | +15.4% | muy pocos datos |
| NZD/USD | 28 | 39.3% | 23.6% a 57.6% | -25.4% | muy pocos datos |
| EUR/JPY | 23 | 47.8% | 29.2% a 67.0% | -9.1% | muy pocos datos |
| GBP/JPY | 20 | 55.0% | 34.2% a 74.2% | +4.5% | muy pocos datos |
| EUR/GBP | 18 | 44.4% | 24.6% a 66.3% | -15.6% | muy pocos datos |
| USD/CAD | 16 | 50.0% | 28.0% a 72.0% | -5.0% | muy pocos datos |
| TODOS LOS PARES | 264 | 45.8% | 39.9% a 51.9% | -12.9% | por debajo del equilibrio |

## Chequeo por franja horaria (todas las señales, todos los pares)

Si el acierto se concentra en una sola franja, sobre todo la de cierre diario (21 a 24 UTC = 18 a 21 hs en Tucumán), desconfiá: suele ser un artefacto de precios poco confiables.

| Franja (UTC) | Equivale en Tucumán | Señales | Acierto |
|---|---|---|---|
| 00:00 a 06:00 | 21:00 a 03:00 | 248 | 48.4% |
| 06:00 a 13:00 | 03:00 a 10:00 | 241 | 54.8% |
| 13:00 a 21:00 | 10:00 a 18:00 | 273 | 41.8% |
| 21:00 a 24:00 | 18:00 a 21:00 | 68 | 64.7% |

## Cuántas señales entran por día

Promedio de señales por día (todos los niveles): AUD/USD 3.5, EUR/GBP 3.3, EUR/JPY 3.1, EUR/USD 3.5, GBP/JPY 3.4, GBP/USD 3.6, NZD/USD 3.2, USD/CAD 2.6, USD/CHF 3.6, USD/JPY 3.5. **Total: 33.2 por día.**

> Los números de esta página son resultados *teóricos* (entrada al abrir la vela siguiente, vencimiento al cerrarla, empate = pérdida). No incluyen spread, retrasos ni diferencias de precio de tu plataforma. Ningún resultado de acá es garantía de ganancia.
## Modelo de 30 minutos (en vivo)

Cada señal que el modelo marcó en datos recientes (todos posteriores a 2025, que el modelo nunca vio al entrenar), con su resultado teórico. **Esta es la prueba real.**

**Total:** 231 señales · acierto **49.4%** (rango 43.0% a 55.8%) · ganancia esperada -6.2% por operación · equilibrio 52.6% → no se puede afirmar nada todavía.

| Par | Señales | Acierto |
|---|---|---|
| AUD/USD | 44 | 59.1% |
| EUR/GBP | 29 | 55.2% |
| EUR/JPY | 20 | 60.0% |
| EUR/USD | 48 | 27.1% |
| GBP/JPY | 10 | 30.0% |
| GBP/USD | 33 | 66.7% |
| NZD/USD | 24 | 33.3% |
| USD/CAD | 6 | 50.0% |
| USD/CHF | 10 | 70.0% |
| USD/JPY | 7 | 57.1% |

