# SPORTBIKE — GitHub Pages

## Publicar
1. Descomprime este paquete.
2. Sube `index.html` y la carpeta `assets/` a la raíz del repositorio de GitHub (misma ubicación).
3. En GitHub abre **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona la rama `main` (o la rama que uses) y la carpeta `/(root)`.
6. Guarda y espera a que GitHub Pages publique el sitio.

No subas solamente `index.html`: la carpeta `assets/` contiene las imágenes y fuentes que utiliza la página.

## Configuración
El HTML conserva las URLs configuradas para la API y Google Sheets. Antes de publicar, verifica que esos servicios estén activos y que la URL de Google Apps Script sea la correcta.

## Nota
La navegación interna usa JavaScript y se mantiene dentro de la página. GitHub Pages sirve el archivo `index.html` como entrada del sitio.
