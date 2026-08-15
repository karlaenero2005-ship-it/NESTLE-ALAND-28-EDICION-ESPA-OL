# NA28 · Edición especial en español

Aparato crítico del Nuevo Testamento griego (Nestlé-Aland 28) con lectura en
**modo académico** y **modo simplificado** en español, versículo a versículo:
texto griego, aparato crítico, tabla de manuscritos y referencias cruzadas.

Este es un sitio **estático y autónomo** (HTML + CSS + JS, sin dependencias ni
build). Es una copia independiente lista para publicarse como repositorio propio.

## Estructura

```
index.html          Aplicación (SPA): navegación, búsqueda y modos
nt-map.json         Índice de libros/capítulos/versículos
static/estilo.css   Estilos
<libro>/<cap>/<versículo>.html   Páginas de cada versículo (p. ej. 470/5/36.html)
```

Los números de libro siguen la numeración estándar (Mateo = 470 … Apocalipsis = 730).

## Cómo verlo

Al abrir `index.html` directamente con `file://` algunos navegadores bloquean
`fetch()` de archivos locales. Para verlo en local, sirve la carpeta con un
servidor estático, por ejemplo:

```bash
# Python
python -m http.server 8080
# luego abre http://localhost:8080
```

## Publicar en GitHub Pages

1. Crea un repositorio nuevo y sube el contenido de esta carpeta a la raíz.
2. En **Settings → Pages**, elige la rama (`main`) y la carpeta raíz (`/`).
3. El archivo `.nojekyll` ya está incluido para que Pages sirva todo tal cual.

## Nota sobre el modo simplificado

El texto en español del modo simplificado **no es una traducción fiel**: es una
adaptación (mezcla de versiones) para entender qué palabras se agregan, cambian,
omiten o reordenan según el aparato crítico. Para estudio serio, usa el modo
académico. La NA28 tampoco es una edición definitiva del Nuevo Testamento.
