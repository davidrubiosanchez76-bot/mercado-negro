# EL MERCADO NEGRO | Literatura de contrabando

Fuente de datos de BALAS Y ESTRELLAS. Diseño aprobado: versión 10, con la entradilla definitiva.

## Puesta en marcha

1. Subir a la raíz de la rama main los archivos build.cjs, estilos.css, novelas.json, plantillas.json, mercado.js y la carpeta assets/ (sin carpeta contenedora). El workflow .github/workflows/pages.yml ya está instalado.
2. En Settings > Pages, seleccionar GitHub Actions como Source.
3. En Actions > Publicar El Mercado Negro, ejecutar Run workflow (main) si no se ha desplegado automáticamente tras la subida.
4. Verificar https://davidrubiosanchez76-bot.github.io/mercado-negro/ y las fichas individuales antes de publicar Blogger.
5. Pegar el HTML de conexión en la vista HTML de Blogger.

## Mantenimiento

novelas.json es la única fuente editorial. Mantener el esquema existente. El campo estado: publicado indica qué se muestra; orden creciente (más reciente primero). Asignar un id permanente sin acentos ni espacios. Conservar cinco respuestas completas, el fragmento autorizado, los enlaces y los permisos de difusión. Las imágenes usan rutas assets/.... Los campos opcionales siguen el esquema de los registros existentes. Actualizar datos e imágenes juntos. No editar los archivos generados.

El comando node build.cjs valida y genera dist/. GitHub Actions publica las páginas y sus metadatos estáticos Open Graph y Twitter Cards. Blogger obtiene los contenidos de GitHub, con jsDelivr como respaldo.

## Enlaces previstos tras el despliegue

- Catálogo: https://davidrubiosanchez76-bot.github.io/mercado-negro/
- Los Invisibles: https://davidrubiosanchez76-bot.github.io/mercado-negro/novelas/los-invisibles/
- Piedra Antillus: https://davidrubiosanchez76-bot.github.io/mercado-negro/novelas/piedra-antillus/

La integración con la Home queda fuera de esta fase.
