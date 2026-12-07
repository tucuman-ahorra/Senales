# Informe automático del escáner

Datos desde **2026-11-03 04:15** hasta **2026-12-07 00:45** (UTC) · 25 días con datos · 21.987 velas registradas · 801 señales.

Equilibrio con pago 90%: **52.6%**. Un resultado por debajo no gana plata; hace falta superarlo con margen.

Cómo leerlo: *Rango* es el margen razonable del acierto real dado el tamaño de la muestra. Como se miran muchos pares y niveles a la vez, algunos van a parecer buenos solo por azar; la marca **no es azar** aparece únicamente si sobrevive a la corrección de Holm.

## Normal o mejor (nivel ≥ 1)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| AUD/USD | 86 | 39.5% | 29.9% a 50.1% | -24.9% | por debajo del equilibrio |
| GBP/USD | 86 | 47.7% | 37.4% a 58.1% | -9.4% | no se puede afirmar nada todavía |
| USD/CHF | 86 | 53.5% | 43.0% a 63.7% | +1.6% | no se puede afirmar nada todavía |
| USD/JPY | 85 | 55.3% | 44.7% a 65.4% | +5.1% | no se puede afirmar nada todavía |
| GBP/JPY | 84 | 54.8% | 44.1% a 65.0% | +4.0% | no se puede afirmar nada todavía |
| EUR/USD | 82 | 37.8% | 28.1% a 48.6% | -28.2% | por debajo del equilibrio |
| EUR/GBP | 77 | 57.1% | 46.0% a 67.6% | +8.6% | no se puede afirmar nada todavía |
| NZD/USD | 77 | 45.5% | 34.8% a 56.5% | -13.6% | no se puede afirmar nada todavía |
| EUR/JPY | 76 | 50.0% | 39.0% a 61.0% | -5.0% | no se puede afirmar nada todavía |
| USD/CAD | 62 | 58.1% | 45.7% a 69.5% | +10.3% | no se puede afirmar nada todavía |
| TODOS LOS PARES | 801 | 49.7% | 46.2% a 53.1% | -5.6% | no se puede afirmar nada todavía |

## Fuerte o mejor (nivel ≥ 2)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 42 | 35.7% | 23.0% a 50.8% | -32.1% | por debajo del equilibrio |
| AUD/USD | 38 | 42.1% | 27.9% a 57.8% | -20.0% | no se puede afirmar nada todavía |
| USD/CHF | 34 | 47.1% | 31.5% a 63.3% | -10.6% | no se puede afirmar nada todavía |
| NZD/USD | 34 | 38.2% | 23.9% a 55.0% | -27.4% | no se puede afirmar nada todavía |
| GBP/USD | 33 | 42.4% | 27.2% a 59.2% | -19.4% | no se puede afirmar nada todavía |
| USD/JPY | 30 | 56.7% | 39.2% a 72.6% | +7.7% | no se puede afirmar nada todavía |
| EUR/JPY | 27 | 55.6% | 37.3% a 72.4% | +5.6% | muy pocos datos |
| GBP/JPY | 26 | 57.7% | 38.9% a 74.5% | +9.6% | muy pocos datos |
| USD/CAD | 18 | 44.4% | 24.6% a 66.3% | -15.6% | muy pocos datos |
| EUR/GBP | 16 | 56.2% | 33.2% a 76.9% | +6.9% | muy pocos datos |
| TODOS LOS PARES | 298 | 46.3% | 40.7% a 52.0% | -12.0% | por debajo del equilibrio |

## Muy fuerte (nivel 3)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 38 | 34.2% | 21.2% a 50.1% | -35.0% | por debajo del equilibrio |
| USD/CHF | 30 | 43.3% | 27.4% a 60.8% | -17.7% | no se puede afirmar nada todavía |
| GBP/USD | 29 | 37.9% | 22.7% a 56.0% | -27.9% | muy pocos datos |
| AUD/USD | 29 | 51.7% | 34.4% a 68.6% | -1.7% | muy pocos datos |
| USD/JPY | 27 | 59.3% | 40.7% a 75.5% | +12.6% | muy pocos datos |
| NZD/USD | 27 | 40.7% | 24.5% a 59.3% | -22.6% | muy pocos datos |
| EUR/JPY | 23 | 47.8% | 29.2% a 67.0% | -9.1% | muy pocos datos |
| GBP/JPY | 20 | 55.0% | 34.2% a 74.2% | +4.5% | muy pocos datos |
| USD/CAD | 16 | 50.0% | 28.0% a 72.0% | -5.0% | muy pocos datos |
| EUR/GBP | 15 | 53.3% | 30.1% a 75.2% | +1.3% | muy pocos datos |
| TODOS LOS PARES | 254 | 46.1% | 40.0% a 52.2% | -12.5% | por debajo del equilibrio |

## Chequeo por franja horaria (todas las señales, todos los pares)

Si el acierto se concentra en una sola franja, sobre todo la de cierre diario (21 a 24 UTC = 18 a 21 hs en Tucumán), desconfiá: suele ser un artefacto de precios poco confiables.

| Franja (UTC) | Equivale en Tucumán | Señales | Acierto |
|---|---|---|---|
| 00:00 a 06:00 | 21:00 a 03:00 | 242 | 47.5% |
| 06:00 a 13:00 | 03:00 a 10:00 | 218 | 57.3% |
| 13:00 a 21:00 | 10:00 a 18:00 | 273 | 41.8% |
| 21:00 a 24:00 | 18:00 a 21:00 | 68 | 64.7% |

## Cuántas señales entran por día

Promedio de señales por día (todos los niveles): AUD/USD 3.4, EUR/GBP 3.1, EUR/JPY 3.0, EUR/USD 3.3, GBP/JPY 3.4, GBP/USD 3.4, NZD/USD 3.1, USD/CAD 2.5, USD/CHF 3.4, USD/JPY 3.4. **Total: 32.0 por día.**

> Los números de esta página son resultados *teóricos* (entrada al abrir la vela siguiente, vencimiento al cerrarla, empate = pérdida). No incluyen spread, retrasos ni diferencias de precio de tu plataforma. Ningún resultado de acá es garantía de ganancia.
## Modelo de 30 minutos (en vivo)

Cada señal que el modelo marcó en datos recientes (todos posteriores a 2025, que el modelo nunca vio al entrenar), con su resultado teórico. **Esta es la prueba real.**

**Total:** 220 señales · acierto **50.0%** (rango 43.4% a 56.6%) · ganancia esperada -5.0% por operación · equilibrio 52.6% → no se puede afirmar nada todavía.

| Par | Señales | Acierto |
|---|---|---|
| AUD/USD | 41 | 61.0% |
| EUR/GBP | 26 | 57.7% |
| EUR/JPY | 20 | 60.0% |
| EUR/USD | 45 | 26.7% |
| GBP/JPY | 9 | 33.3% |
| GBP/USD | 32 | 65.6% |
| NZD/USD | 24 | 33.3% |
| USD/CAD | 6 | 50.0% |
| USD/CHF | 10 | 70.0% |
| USD/JPY | 7 | 57.1% |

