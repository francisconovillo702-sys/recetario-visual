# Recetario Visual - Deploy en Render

Esta carpeta esta lista para publicarse como Static Site en Render.

## Opcion con Blueprint

1. Sube todos los archivos de esta carpeta a un repositorio de GitHub.
2. En Render, elige **New +** y luego **Blueprint**.
3. Selecciona el repositorio.
4. Render detectara `render.yaml` y creara un Static Site.
5. Al terminar el deploy, Render te dara una URL publica con formato:

```text
https://recetario-visual.onrender.com
```

## Opcion manual

Si lo haces como Static Site manual:

- Build Command: `true`
- Publish Directory: `.`
- Root Directory: la carpeta donde estan `index.html`, `styles.css` y `script.js`

Render publica los sitios con HTTPS automaticamente.
