# Cómo contribuir / How to contribute

¡Gracias por querer mejorar Sniper Liquidity Map! / Thanks for helping improve Sniper Liquidity Map!

## Reportar un error / Report a bug

Abre un *issue* con la plantilla **Bug report** e incluye:

- Símbolo y temporalidad (por ejemplo XAUUSD, 15m).
- Qué módulos tenías activos.
- Qué esperabas ver y qué viste (una captura ayuda mucho).
- El mensaje de error del Pine Editor, si hubo.

## Proponer una mejora / Suggest a feature

Abre un *issue* con la plantilla **Feature request** y explica el concepto SMC que quieres añadir y cómo se vería en el gráfico.

## Enviar cambios / Submit changes

1. Haz *fork* del repositorio y crea una rama: `git checkout -b mi-mejora`.
2. Edita `Sniper_Liquidity_Map.pine`.
3. Antes de enviar, comprueba en TradingView que:
   - El script compila sin errores en el Pine Editor.
   - Funciona al menos en una temporalidad baja (5m–15m) y una alta (4H–D).
   - No supera el límite de 500 cajas / líneas / etiquetas en un histórico largo.
4. Añade una línea a `CHANGELOG.md` describiendo el cambio.
5. Abre un *pull request* explicando qué cambia y por qué, con una captura antes/después si afecta a lo que se dibuja.

## Estilo de código / Code style

- Pine Script v5, indentación de 4 espacios.
- Cada módulo nuevo debe poder activarse o desactivarse desde la configuración (`input.bool`) y tener su propio grupo de entradas.
- Nombres de variables en inglés o español, pero consistentes dentro del módulo.
- Evita `lookahead_on` sin desplazamiento `[1]`: el indicador no debe repintar.

Al contribuir aceptas que tu código se publique bajo la licencia MIT del proyecto. / By contributing you agree your code is released under the project's MIT license.
