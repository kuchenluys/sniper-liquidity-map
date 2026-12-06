# Sniper Liquidity Map [SLM]

Indicador gratuito y de código abierto para **TradingView (Pine Script v5)** basado en **Smart Money Concepts (SMC)**. Marca en el gráfico dónde está la liquidez, la estructura del mercado y las zonas de interés, con cada módulo activable desde la configuración.

*[English version below](#english)*

---

## Qué hace

| Módulo | Qué marca |
|---|---|
| 1 · Albercas de liquidez | Máximos/mínimos del día, semana y mes anterior (PDH/PDL, PWH/PWL, PMH/PML) y Equal Highs/Lows. La liquidez pendiente se resalta y la ya barrida se atenúa. |
| 2 · Estructura | BOS y CHoCH, Strong/Weak points (HL / LH) y sesgo de tendencia. |
| 3 · Order Blocks / Breakers | Order Blocks con su nivel 50 %, mitigación, expiración y conversión a Breaker cuando el precio los atraviesa con fuerza. |
| 4 · Fair Value Gaps | FVG con filtro de calidad (cuerpo de impulso vs ATR, tamaño mínimo) e Inverse FVG. |
| 5 · Sesiones / Killzones | Asia, apertura de Frankfurt, killzones de Londres y Nueva York como cajas acotadas al rango de precio, más el rango de Asia (high / low / midline). Cada sesión se activa por separado. |
| 6 · Fibonacci | Fibonacci automático sobre el último saque de liquidez, con zona preferida 61.8 %–79 %. |
| 7 · Señal Sniper Entry | Señal de confluencia (tendencia + Order Block + killzone, FVG opcional) con SL y TP sugeridos y alertas. |
| 8 · Contexto macro | Panel con DXY, rendimiento nominal a 10 años (US10Y) y rendimiento real (DFII10), y un sesgo macro para el oro. Puede usarse como filtro de la señal. |

## Instalación

1. Abre TradingView y ve a **Pine Editor** (parte inferior del gráfico).
2. Copia todo el contenido de [`Sniper_Liquidity_Map.pine`](Sniper_Liquidity_Map.pine) y pégalo en un script nuevo.
3. Pulsa **Guardar** y luego **Añadir al gráfico**.
4. Ajusta los módulos desde el engrane de configuración del indicador.

Pensado y probado sobre todo en **XAUUSD**, pero funciona en cualquier símbolo y temporalidad.

## Cómo contribuir

¡Las contribuciones son bienvenidas! Lee [CONTRIBUTING.md](CONTRIBUTING.md). Ideas abiertas:

- Traducción de las entradas del menú al inglés (o selector de idioma).
- Liquidez multi-temporalidad (H4 / H1 / M15) además de diario, semanal y mensual.
- Límite configurable de objetos dibujados para no agotar el presupuesto de 500 de Pine.
- Detección de breakaway gaps y zonas de consolidación.
- Capturas de pantalla y ejemplos de uso para este README.

## Aviso

Este indicador es una herramienta de análisis educativa. **No es asesoría financiera** ni garantiza resultados. Operar en los mercados implica riesgo de pérdida; usa siempre tu propia gestión de riesgo.

## Licencia

[MIT](LICENSE) © 2026 SNIPERTRADE (Luis Miguel)

---

<a name="english"></a>
## English

**Sniper Liquidity Map [SLM]** is a free, open-source **TradingView Pine Script v5** indicator built on **Smart Money Concepts (SMC)**. It maps liquidity pools (PDH/PDL, PWH/PWL, PMH/PML, equal highs/lows), market structure (BOS / CHoCH, strong/weak points), order blocks and breakers, fair value gaps and inverse FVGs, session boxes and killzones with the Asian range, automatic Fibonacci on the latest liquidity sweep, a confluence "Sniper Entry" signal with alerts, and a macro context panel (DXY, US10Y, DFII10). Every module can be toggled on or off.

**Install:** open the Pine Editor in TradingView, paste the contents of `Sniper_Liquidity_Map.pine` into a new script, save, and add it to your chart.

**Contributing:** issues and pull requests are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). The menu is currently in Spanish; an English translation is one of the first open tasks.

**Disclaimer:** educational tool only, not financial advice.

**License:** [MIT](LICENSE)
