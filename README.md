# Monitoreo de los Consejos Municipales para las Personas Mayores – Guanajuato 2026

Mapa web estático preparado para publicarse con GitHub Pages.

## Publicación

1. Crea un repositorio llamado `consejos-municipales-guanajuato`.
2. Sube los archivos `index.html` y `.nojekyll` a la raíz del repositorio en la rama `main`.
3. En **Settings > Pages**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda los cambios.
4. La URL esperada será `https://<tu-usuario>.github.io/consejos-municipales-guanajuato/`.

## Fuentes y actualización

- Geometría: el navegador intenta leer vía WFS la capa `geonode:mgm_gto2025` de IPLANEG. Si el servicio WFS no responde o limita el acceso entre sitios, el mapa usa la copia geográfica integrada en `index.html`.
- Datos del levantamiento 2026: 5 municipios **con consejo**, 23 **sin consejo**, 18 **sin información**. Están incluidos dentro de `index.html` y **no** se actualizan por WFS.
- Para actualizar resultados de sondeos futuros, modificar los valores de `const info` y los indicadores del HTML, o integrar posteriormente una fuente de datos en línea.
- La categoría **sin información** significa que no fue posible confirmar la existencia del consejo.

Esta publicación es independiente del repositorio `mapa-e009-guanajuato`.
