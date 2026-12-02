# Informe automático del escáner

Datos desde **2026-11-03 04:15** hasta **2026-12-02 14:15** (UTC) · 22 días con datos · 19.786 velas registradas · 748 señales.

Equilibrio con pago 90%: **52.6%**. Un resultado por debajo no gana plata; hace falta superarlo con margen.

Cómo leerlo: *Rango* es el margen razonable del acierto real dado el tamaño de la muestra. Como se miran muchos pares y niveles a la vez, algunos van a parecer buenos solo por azar; la marca **no es azar** aparece únicamente si sobrevive a la corrección de Holm.

## Normal o mejor (nivel ≥ 1)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| GBP/USD | 82 | 47.6% | 37.1% a 58.2% | -9.6% | no se puede afirmar nada todavía |
| AUD/USD | 80 | 35.0% | 25.5% a 45.9% | -33.5% | por debajo del equilibrio |
| USD/JPY | 80 | 55.0% | 44.1% a 65.4% | +4.5% | no se puede afirmar nada todavía |
| GBP/JPY | 78 | 55.1% | 44.1% a 65.7% | +4.7% | no se puede afirmar nada todavía |
| USD/CHF | 77 | 51.9% | 41.0% a 62.7% | -1.3% | no se puede afirmar nada todavía |
| EUR/USD | 77 | 37.7% | 27.7% a 48.8% | -28.4% | por debajo del equilibrio |
| EUR/GBP | 75 | 57.3% | 46.1% a 67.9% | +8.9% | no se puede afirmar nada todavía |
| EUR/JPY | 74 | 50.0% | 38.9% a 61.1% | -5.0% | no se puede afirmar nada todavía |
| NZD/USD | 70 | 45.7% | 34.6% a 57.3% | -13.1% | no se puede afirmar nada todavía |
| USD/CAD | 55 | 58.2% | 45.0% a 70.3% | +10.5% | no se puede afirmar nada todavía |
| TODOS LOS PARES | 748 | 49.1% | 45.5% a 52.6% | -6.8% | no se puede afirmar nada todavía |

## Fuerte o mejor (nivel ≥ 2)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 40 | 35.0% | 22.1% a 50.5% | -33.5% | por debajo del equilibrio |
| AUD/USD | 35 | 37.1% | 23.2% a 53.7% | -29.4% | no se puede afirmar nada todavía |
| NZD/USD | 33 | 36.4% | 22.2% a 53.4% | -30.9% | no se puede afirmar nada todavía |
| USD/CHF | 32 | 43.8% | 28.2% a 60.7% | -16.9% | no se puede afirmar nada todavía |
| GBP/USD | 30 | 40.0% | 24.6% a 57.7% | -24.0% | no se puede afirmar nada todavía |
| USD/JPY | 28 | 53.6% | 35.8% a 70.5% | +1.8% | muy pocos datos |
| EUR/JPY | 27 | 55.6% | 37.3% a 72.4% | +5.6% | muy pocos datos |
| GBP/JPY | 24 | 58.3% | 38.8% a 75.5% | +10.8% | muy pocos datos |
| EUR/GBP | 16 | 56.2% | 33.2% a 76.9% | +6.9% | muy pocos datos |
| USD/CAD | 14 | 35.7% | 16.3% a 61.2% | -32.1% | muy pocos datos |
| TODOS LOS PARES | 279 | 44.1% | 38.4% a 50.0% | -16.2% | por debajo del equilibrio |

## Muy fuerte (nivel 3)

| Par | Señales | Acierto | Rango | Ganancia esperada | Lectura |
|---|---|---|---|---|---|
| EUR/USD | 36 | 33.3% | 20.2% a 49.7% | -36.7% | por debajo del equilibrio |
| USD/CHF | 28 | 39.3% | 23.6% a 57.6% | -25.4% | muy pocos datos |
| NZD/USD | 26 | 38.5% | 22.4% a 57.5% | -26.9% | muy pocos datos |
| AUD/USD | 26 | 46.2% | 28.8% a 64.5% | -12.3% | muy pocos datos |
| GBP/USD | 26 | 34.6% | 19.4% a 53.8% | -34.2% | muy pocos datos |
| USD/JPY | 25 | 56.0% | 37.1% a 73.3% | +6.4% | muy pocos datos |
| EUR/JPY | 23 | 47.8% | 29.2% a 67.0% | -9.1% | muy pocos datos |
| GBP/JPY | 18 | 55.6% | 33.7% a 75.4% | +5.6% | muy pocos datos |
| EUR/GBP | 15 | 53.3% | 30.1% a 75.2% | +1.3% | muy pocos datos |
| USD/CAD | 12 | 41.7% | 19.3% a 68.0% | -20.8% | muy pocos datos |
| TODOS LOS PARES | 235 | 43.4% | 37.2% a 49.8% | -17.5% | por debajo del equilibrio |

## Chequeo por franja horaria (todas las señales, todos los pares)

Si el acierto se concentra en una sola franja, sobre todo la de cierre diario (21 a 24 UTC = 18 a 21 hs en Tucumán), desconfiá: suele ser un artefacto de precios poco confiables.

| Franja (UTC) | Equivale en Tucumán | Señales | Acierto |
|---|---|---|---|
| 00:00 a 06:00 | 21:00 a 03:00 | 221 | 47.1% |
| 06:00 a 13:00 | 03:00 a 10:00 | 205 | 57.6% |
| 13:00 a 21:00 | 10:00 a 18:00 | 259 | 39.8% |
| 21:00 a 24:00 | 18:00 a 21:00 | 63 | 66.7% |

## Cuántas señales entran por día

Promedio de señales por día (todos los niveles): AUD/USD 3.6, EUR/GBP 3.4, EUR/JPY 3.4, EUR/USD 3.5, GBP/JPY 3.5, GBP/USD 3.7, NZD/USD 3.2, USD/CAD 2.5, USD/CHF 3.5, USD/JPY 3.6. **Total: 34.0 por día.**

> Los números de esta página son resultados *teóricos* (entrada al abrir la vela siguiente, vencimiento al cerrarla, empate = pérdida). No incluyen spread, retrasos ni diferencias de precio de tu plataforma. Ningún resultado de acá es garantía de ganancia.
## Modelo de 30 minutos (en vivo)

Cada señal que el modelo marcó en datos recientes (todos posteriores a 2025, que el modelo nunca vio al entrenar), con su resultado teórico. **Esta es la prueba real.**

**Total:** 190 señales · acierto **49.5%** (rango 42.4% a 56.5%) · ganancia esperada -6.0% por operación · equilibrio 52.6% → no se puede afirmar nada todavía.

| Par | Señales | Acierto |
|---|---|---|
| AUD/USD | 35 | 60.0% |
| EUR/GBP | 23 | 56.5% |
| EUR/JPY | 17 | 58.8% |
| EUR/USD | 40 | 30.0% |
| GBP/JPY | 6 | 33.3% |
| GBP/USD | 30 | 66.7% |
| NZD/USD | 23 | 30.4% |
| USD/CAD | 5 | 40.0% |
| USD/CHF | 6 | 66.7% |
| USD/JPY | 5 | 60.0% |

