# EL MERCADO NEGRO | Literatura de contrabando

Catálogo de BALAS Y ESTRELLAS. Blogger conserva el diseño aprobado (v10, entradilla definitiva), navegación y filtros. No se requiere GitHub Pages ni GitHub Actions.

## Fuente única de datos

- `novelas.json`: array de registros. Mantener los identificadores permanentes, los campos del esquema actual y los textos íntegros autorizados.
- La página consulta `https://raw.githubusercontent.com/davidrubiosanchez76-bot/mercado-negro/main/novelas.json`, con jsDelivr como respaldo.
- Se muestran los registros con `estado: publicado`, orden descendente por `orden`. Las fichas se enlazan mediante el fragmento `#novela-ID` de la página de Blogger.
- Las dos portadas iniciales y la foto de Brian se conservan en el HTML de Blogger con sus claves de imagen originales. Para nuevas novelas, usar una URL HTTPS de imagen autorizada en `portada` y, opcionalmente, `foto`; también se admiten imágenes almacenadas en el repositorio bajo `assets/` o datos base64 de imagen (JPEG/PNG/WebP/GIF). No es necesario modificar el HTML para las nuevas incorporaciones.
- No reutilizar fuera de su alcance las imágenes o textos autorizados. La difusión con metadatos sociales específicos por novela queda aplazada.

## Altas

Comprobar duplicados y autorización. Incorporar el registro completo, cinco respuestas, muestra de lectura, sinopsis, datos bibliográficos, enlaces y género/subgéneros. Mantener los registros previos. Revisar el catálogo y la ficha tras actualizar.

La integración con la Home se realizará aparte.
