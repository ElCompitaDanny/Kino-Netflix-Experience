# Cinema

**ES** — Tema rojo y negro para Kino, en teléfono y Android TV, inspirado en Netflix: negro profundo, rojo cinematográfico `#E50914`, botones con degradado, brillo rojo suave al enfocar, héroe enmarcado, riel flotante y un logo propio (aro con punto de acento). Proyecto independiente y no oficial, sin relación con Netflix.

**EN** — A red-and-black Kino theme for phone and Android TV, Netflix-inspired: deep black, cinematic red `#E50914`, gradient buttons, a soft red glow on focus, a framed hero, a floating rail and its own logo (ring with an accent dot). Independent, unofficial project, not affiliated with Netflix.

## Instalar / Install

En Kino: **Plugins ▸ Agregar**, escribe / type: `ElCompitaDanny/kino-plugin-theme-cinema`.
Luego activa el tema en **Ajustes ▸ App ▸ Apariencia**.

Requiere Kino 0.9.87 o posterior (`apiVersion` 26); recomendado 0.9.93.
Requires Kino 0.9.87 or later (`apiVersion` 26); 0.9.93 recommended.

## Personalizable / Adjustable

Acento (4 tonos de rojo), redondeo de tarjetas, escala tipográfica y fondo.

> **Nota sobre el color de acento.** Kino descarta el tema si el acento no tiene contraste suficiente con el texto blanco y vuelve al tema por defecto. Usa rojos con contraste de 4.5:1 o más sobre blanco.
> *Kino falls back to its default theme when the accent has too little contrast with white text. Keep any accent at 4.5:1 or higher.*

## Archivos / Files

- `kino-plugin.json`: el tema, como datos (no ejecuta código) / the theme, as data.
- `plugin.js`: entrada mínima que no hace nada / minimal no-op entry.
- `icon.png`: icono del plugin / plugin icon.

## Validación / Validation

Con Node 18+ y el [SDK oficial](https://github.com/kinotvapp/kino-plugin-sdk): `node sdk/validate.mjs .`
Aún pendiente: ejecutar el validador oficial y probar este tema en dispositivo.

## Límite del tema / Scope

Un tema cambia los tokens y capas que Kino expone; no altera el catálogo ni el orden o contenido de las filas.

## Créditos / Credits

Estructura basada en el tema de ejemplo [Crimson](https://github.com/kinotvapp/kino-plugin-theme-crimson), de kinotvapp. El logo vectorial es propio.
