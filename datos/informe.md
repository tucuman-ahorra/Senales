# Informe automático del escáner

Datos desde **2026-11-03 04:15** hasta **2026-12-03 21:30** (UTC) · 23 días con datos · 21.004 velas registradas · 781 señales.

Equilibrio con pago 90%: **52.6%**. Un resultado por debajo no gana plata; hace falta superarlo con margen.

Cómo leerlo: *Rango* es el margen razonable del acierto real dado el tamaño de la muestra. Como se miran muchos pares y niveles a la vez, algunos van a parecer buenos solo por azar; la marca **no es azar** aparece únicamente si sobrevive a la corrección de Holm.

## Normal o mejor (nivel ≥ 1)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| USD/CHF | 84 | 52.4% | 41.8% a 62.7% | -0.5% | no se puede afirmar nada todavía |
| GBP/USD | 84 | 46.4% | 36.2% a 57.0% | -11.8% | no se puede afirmar nada todavía |
| USD/JPY | 83 | 55.4% | 44.7% a 65.6% | +5.3% | no se puede afirmar nada todavía |
| AUD/USD | 83 | 37.3% | 27.7% a 48.1% | -29.0% | por debajo del equilibrio |
| GBP/JPY | 83 | 54.2% | 43.5% a 64.5% | +3.0% | no se puede afirmar nada todavía |
| EUR/USD | 80 | 36.2% | 26.6% a 47.2% | -31.1% | por debajo del equilibrio |
| EUR/GBP | 76 | 56.6% | 45.4% a 67.1% | +7.5% | no se puede afirmar nada todavía |
| NZD/USD | 75 | 45.3% | 34.6% a 56.6% | -13.9% | no se puede afirmar nada todavía |
| EUR/JPY | 74 | 50.0% | 38.9% a 61.1% | -5.0% | no se puede afirmar nada todavía |
| USD/CAD | 59 | 59.3% | 46.6% a 70.9% | +12.7% | no se puede afirmar nada todavía |
| TODOS LOS PARES | 781 | 49.0% | 45.5% a 52.5% | -6.8% | por debajo del equilibrio |

## Fuerte o mejor (nivel ≥ 2)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 41 | 34.1% | 21.6% a 49.5% | -35.1% | por debajo del equilibrio |
| AUD/USD | 37 | 40.5% | 26.3% a 56.5% | -23.0% | no se puede afirmar nada todavía |
| NZD/USD | 34 | 38.2% | 23.9% a 55.0% | -27.4% | no se puede afirmar nada todavía |
| USD/CHF | 33 | 45.5% | 29.8% a 62.0% | -13.6% | no se puede afirmar nada todavía |
| GBP/USD | 31 | 38.7% | 23.7% a 56.2% | -26.5% | no se puede afirmar nada todavía |
| USD/JPY | 29 | 55.2% | 37.5% a 71.6% | +4.8% | muy pocos datos |
| EUR/JPY | 27 | 55.6% | 37.3% a 72.4% | +5.6% | muy pocos datos |
| GBP/JPY | 25 | 56.0% | 37.1% a 73.3% | +6.4% | muy pocos datos |
| USD/CAD | 17 | 41.2% | 21.6% a 64.0% | -21.8% | muy pocos datos |
| EUR/GBP | 16 | 56.2% | 33.2% a 76.9% | +6.9% | muy pocos datos |
| TODOS LOS PARES | 290 | 44.8% | 39.2% a 50.6% | -14.8% | por debajo del equilibrio |

## Muy fuerte (nivel 3)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 37 | 32.4% | 19.6% a 48.5% | -38.4% | por debajo del equilibrio |
| USD/CHF | 29 | 41.4% | 25.5% a 59.3% | -21.4% | muy pocos datos |
| AUD/USD | 28 | 50.0% | 32.6% a 67.4% | -5.0% | muy pocos datos |
| NZD/USD | 27 | 40.7% | 24.5% a 59.3% | -22.6% | muy pocos datos |
| GBP/USD | 27 | 33.3% | 18.6% a 52.2% | -36.7% | muy pocos datos |
| USD/JPY | 26 | 57.7% | 38.9% a 74.5% | +9.6% | muy pocos datos |
| EUR/JPY | 23 | 47.8% | 29.2% a 67.0% | -9.1% | muy pocos datos |
| GBP/JPY | 19 | 52.6% | 31.7% a 72.7% | -0.0% | muy pocos datos |
| EUR/GBP | 15 | 53.3% | 30.1% a 75.2% | +1.3% | muy pocos datos |
| USD/CAD | 15 | 46.7% | 24.8% a 69.9% | -11.3% | muy pocos datos |
| TODOS LOS PARES | 246 | 44.3% | 38.2% a 50.6% | -15.8% | por debajo del equilibrio |

## Chequeo por franja horaria (todas las señales, todos los pares)

Si el acierto se concentra en una sola franja, sobre todo la de cierre diario (21 a 24 UTC = 18 a 21 hs en Tucumán), desconfiá: suele ser un artefacto de precios poco confiables.

| Franja (UTC) | Equivale en Tucumán | Señales | Acierto |
|---|---|---|---|
| 00:00 a 06:00 | 21:00 a 03:00 | 235 | 46.8% |
| 06:00 a 13:00 | 03:00 a 10:00 | 216 | 57.4% |
| 13:00 a 21:00 | 10:00 a 18:00 | 263 | 40.3% |
| 21:00 a 24:00 | 18:00 a 21:00 | 67 | 64.2% |

## Cuántas señales entran por día

Promedio de señales por día (todos los niveles): AUD/USD 3.6, EUR/GBP 3.3, EUR/JPY 3.2, EUR/USD 3.5, GBP/JPY 3.6, GBP/USD 3.7, NZD/USD 3.3, USD/CAD 2.6, USD/CHF 3.7, USD/JPY 3.6. **Total: 34.0 por día.**

> Los números de esta página son resultados *teóricos* (entrada al abrir la vela siguiente, vencimiento al cerrarla, empate = pérdida). No incluyen spread, retrasos ni diferencias de precio de tu plataforma. Ningún resultado de acá es garantía de ganancia.
## Modelo de 30 minutos (en vivo)

Cada señal que el modelo marcó en datos recientes (todos posteriores a 2025, que el modelo nunca vio al entrenar), con su resultado teórico. **Esta es la prueba real.**

**Total:** 209 señales · acierto **49.3%** (rango 42.6% a 56.0%) · ganancia esperada -6.4% por operación · equilibrio 52.6% → no se puede afirmar nada todavía.

| Par | Señales | Acierto |
|---|---|---|
| AUD/USD | 37 | 59.5% |
| EUR/GBP | 26 | 57.7% |
| EUR/JPY | 19 | 57.9% |
| EUR/USD | 44 | 27.3% |
| GBP/JPY | 8 | 37.5% |
| GBP/USD | 32 | 65.6% |
| NZD/USD | 23 | 30.4% |
| USD/CAD | 5 | 40.0% |
| USD/CHF | 10 | 70.0% |
| USD/JPY | 5 | 60.0% |

