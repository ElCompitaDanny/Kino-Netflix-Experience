# Kino Netflix Experience

Tema oscuro premium inspirado en Netflix para teléfono y Android TV.

## Qué incluye
- Negro profundo, rojo cinematográfico y texto blanco.
- Botones principales degradados y brillo moderado.
- Tarjetas con resplandor discreto al enfocarlas.
- En TV: héroe enmarcado y riel lateral flotante.
- En teléfono: botones, tarjetas y progreso adaptados al espacio móvil.
- Ajustes personalizables de acento, redondeo y escala tipográfica.

## Qué edición usar
- `API26-premium/`: recomendada para Kino 0.9.93. Usa apiVersion 26, disponible desde Kino 0.9.87.
- `API18-compatible/`: alternativa sin superficies pintadas ni capas avanzadas.

Instala solo una variante.

## Instalación recomendada
En Kino: Plugins → Agregar → escribe `usuario/repositorio` cuando publiques la carpeta elegida en un repositorio GitHub propio. Después, activa el tema desde Ajustes → App → Apariencia.

También puedes probar el método de importación que ofrezca tu versión de Kino. Para los archivos de tema apiVersion 26, la documentación oficial indica que los assets se descargan desde el repositorio; este paquete no incluye imagen externa de fondo, por lo que no depende de assets.

## Validación
Desde la carpeta de una variante, con Node 18 o posterior y el SDK oficial:
`node sdk/validate.mjs .`

El JSON se comprobó sintácticamente al generar este paquete, pero todavía no se ha ejecutado el validador oficial ni se ha instalado en un dispositivo.

## Límite del tema
Un tema cambia los tokens y capas que Kino expone; no reconstruye el catálogo ni altera el orden o contenido de las filas. La organización real de la pantalla sigue dependiendo de Kino.
