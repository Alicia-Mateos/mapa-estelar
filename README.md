# Mapa estelar

Proyecto estático (un solo HTML) para generar un “mapa estelar” ilustrado a partir de **fecha** y **ciudad**, con descarga en formato **Instagram Story 9:16**.

## Estructura

- `birthday-star-map.html`: app principal (canvas + UI).
- `vercel.json`: reescribe `/` → `birthday-star-map.html` para desplegar en Vercel sin renombrar archivos.

## Ejecutar en local

Como es estático, basta con servir la carpeta con cualquier servidor HTTP.

Ejemplos:

```bash
# opción 1
python -m http.server 5173

# opción 2
npx serve .
```

Luego abre `http://localhost:5173`.

## Despliegue en Vercel

1. Sube este repo a GitHub.
2. En Vercel: **New Project** → importa el repo.
3. Framework: **Other** (o “No framework”).
4. Build Command: *(vacío)*
5. Output Directory: *(vacío)*

Vercel servirá `/` usando la regla de `vercel.json`.

## Audio (opcional)

La web incluye un botón Play/Pause que intenta reproducir un MP3 local.

Coloca el archivo MP3 en la raíz del proyecto con el mismo nombre que aparece en el `<source>` del `<audio>` dentro de `birthday-star-map.html`.

Nota: la reproducción automática puede estar bloqueada por el navegador si el usuario no ha interactuado antes.

## Accesibilidad

- El panel de controles es un `<form>` real.
- Estados de error con `role="alert"` y foco al primer campo faltante.
- Indicadores de foco visibles.

