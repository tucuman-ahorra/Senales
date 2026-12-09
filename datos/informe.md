# Informe automático del escáner

Datos desde **2026-11-03 04:15** hasta **2026-12-09 22:15** (UTC) · 27 días con datos · 24.706 velas registradas · 897 señales.

Equilibrio con pago 90%: **52.6%**. Un resultado por debajo no gana plata; hace falta superarlo con margen.

Cómo leerlo: *Rango* es el margen razonable del acierto real dado el tamaño de la muestra. Como se miran muchos pares y niveles a la vez, algunos van a parecer buenos solo por azar; la marca **no es azar** aparece únicamente si sobrevive a la corrección de Holm.

## Normal o mejor (nivel ≥ 1)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| GBP/USD | 97 | 49.5% | 39.7% a 59.3% | -6.0% | no se puede afirmar nada todavía |
| AUD/USD | 96 | 41.7% | 32.3% a 51.7% | -20.8% | por debajo del equilibrio |
| USD/CHF | 94 | 53.2% | 43.2% a 63.0% | +1.1% | no se puede afirmar nada todavía |
| EUR/USD | 94 | 39.4% | 30.1% a 49.5% | -25.2% | por debajo del equilibrio |
| EUR/GBP | 91 | 53.8% | 43.7% a 63.7% | +2.3% | no se puede afirmar nada todavía |
| GBP/JPY | 91 | 56.0% | 45.8% a 65.8% | +6.5% | no se puede afirmar nada todavía |
| USD/JPY | 91 | 57.1% | 46.9% a 66.8% | +8.6% | no se puede afirmar nada todavía |
| NZD/USD | 87 | 47.1% | 37.0% a 57.5% | -10.5% | no se puede afirmar nada todavía |
| EUR/JPY | 84 | 52.4% | 41.8% a 62.7% | -0.5% | no se puede afirmar nada todavía |
| USD/CAD | 72 | 54.2% | 42.7% a 65.2% | +2.9% | no se puede afirmar nada todavía |
| TODOS LOS PARES | 897 | 50.3% | 47.0% a 53.5% | -4.5% | no se puede afirmar nada todavía |

## Fuerte o mejor (nivel ≥ 2)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 47 | 40.4% | 27.6% a 54.7% | -23.2% | no se puede afirmar nada todavía |
| AUD/USD | 43 | 46.5% | 32.5% a 61.1% | -11.6% | no se puede afirmar nada todavía |
| NZD/USD | 39 | 41.0% | 27.1% a 56.6% | -22.1% | no se puede afirmar nada todavía |
| GBP/USD | 39 | 43.6% | 29.3% a 59.0% | -17.2% | no se puede afirmar nada todavía |
| USD/CHF | 36 | 50.0% | 34.5% a 65.5% | -5.0% | no se puede afirmar nada todavía |
| USD/JPY | 32 | 59.4% | 42.3% a 74.5% | +12.8% | no se puede afirmar nada todavía |
| GBP/JPY | 29 | 58.6% | 40.7% a 74.5% | +11.4% | muy pocos datos |
| EUR/JPY | 28 | 57.1% | 39.1% a 73.5% | +8.6% | muy pocos datos |
| EUR/GBP | 23 | 47.8% | 29.2% a 67.0% | -9.1% | muy pocos datos |
| USD/CAD | 19 | 47.4% | 27.3% a 68.3% | -10.0% | muy pocos datos |
| TODOS LOS PARES | 335 | 48.4% | 43.1% a 53.7% | -8.1% | no se puede afirmar nada todavía |

## Muy fuerte (nivel 3)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 43 | 39.5% | 26.4% a 54.4% | -24.9% | no se puede afirmar nada todavía |
| AUD/USD | 34 | 55.9% | 39.5% a 71.1% | +6.2% | no se puede afirmar nada todavía |
| GBP/USD | 34 | 41.2% | 26.4% a 57.8% | -21.8% | no se puede afirmar nada todavía |
| USD/CHF | 32 | 46.9% | 30.9% a 63.6% | -10.9% | no se puede afirmar nada todavía |
| NZD/USD | 32 | 43.8% | 28.2% a 60.7% | -16.9% | no se puede afirmar nada todavía |
| USD/JPY | 29 | 62.1% | 44.0% a 77.3% | +17.9% | muy pocos datos |
| GBP/JPY | 23 | 56.5% | 36.8% a 74.4% | +7.4% | muy pocos datos |
| EUR/JPY | 23 | 47.8% | 29.2% a 67.0% | -9.1% | muy pocos datos |
| EUR/GBP | 22 | 45.5% | 26.9% a 65.3% | -13.6% | muy pocos datos |
| USD/CAD | 16 | 50.0% | 28.0% a 72.0% | -5.0% | muy pocos datos |
| TODOS LOS PARES | 288 | 48.3% | 42.6% a 54.0% | -8.3% | no se puede afirmar nada todavía |

## Chequeo por franja horaria (todas las señales, todos los pares)

Si el acierto se concentra en una sola franja, sobre todo la de cierre diario (21 a 24 UTC = 18 a 21 hs en Tucumán), desconfiá: suele ser un artefacto de precios poco confiables.

| Franja (UTC) | Equivale en Tucumán | Señales | Acierto |
|---|---|---|---|
| 00:00 a 06:00 | 21:00 a 03:00 | 267 | 48.3% |
| 06:00 a 13:00 | 03:00 a 10:00 | 260 | 54.6% |
| 13:00 a 21:00 | 10:00 a 18:00 | 294 | 44.2% |
| 21:00 a 24:00 | 18:00 a 21:00 | 76 | 65.8% |

## Cuántas señales entran por día

Promedio de señales por día (todos los niveles): AUD/USD 3.6, EUR/GBP 3.4, EUR/JPY 3.1, EUR/USD 3.5, GBP/JPY 3.4, GBP/USD 3.6, NZD/USD 3.2, USD/CAD 2.7, USD/CHF 3.5, USD/JPY 3.4. **Total: 33.2 por día.**

> Los números de esta página son resultados *teóricos* (entrada al abrir la vela siguiente, vencimiento al cerrarla, empate = pérdida). No incluyen spread, retrasos ni diferencias de precio de tu plataforma. Ningún resultado de acá es garantía de ganancia.
## Modelo de 30 minutos (en vivo)

Cada señal que el modelo marcó en datos recientes (todos posteriores a 2025, que el modelo nunca vio al entrenar), con su resultado teórico. **Esta es la prueba real.**

**Total:** 245 señales · acierto **50.2%** (rango 44.0% a 56.4%) · ganancia esperada -4.6% por operación · equilibrio 52.6% → no se puede afirmar nada todavía.

| Par | Señales | Acierto |
|---|---|---|
| AUD/USD | 47 | 59.6% |
| EUR/GBP | 31 | 58.1% |
| EUR/JPY | 21 | 57.1% |
| EUR/USD | 49 | 26.5% |
| GBP/JPY | 10 | 30.0% |
| GBP/USD | 35 | 65.7% |
| NZD/USD | 29 | 41.4% |
| USD/CAD | 6 | 50.0% |
| USD/CHF | 10 | 70.0% |
| USD/JPY | 7 | 57.1% |

