# Paquetería TMS

Sistema de gestión de paquetería sencillo: registro de envíos con código de barras Code128, alta y edición de choferes (con avatar, pausa y reactivación), cambio de estados, exportación e importación de planillas de Excel e impresión de etiquetas.

Los datos son ficticios y se guardan en el navegador de cada usuario (localStorage). No hay servidor ni base de datos.

## Uso

1. Abrí `index.html` en el navegador, o visitá la página publicada con GitHub Pages.
2. Necesita conexión a internet para cargar SheetJS (Excel) y JsBarcode (códigos de barras) desde cdnjs.
3. Para cargar datos masivos, usá `plantilla-importacion-paqueteria.xlsx` como modelo: completá las hojas *Envíos* y *Choferes* (borrá la fila de ejemplo) e importalo desde la app.

## Publicar con GitHub Pages

1. Creá un repositorio nuevo en GitHub y subí `index.html`, `plantilla-importacion-paqueteria.xlsx` y este `README.md`.
2. En el repositorio, entrá a **Settings → Pages**.
3. En *Source* elegí **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`.
4. Guardá. Después de unos minutos, la app queda disponible en `https://<usuario>.github.io/<repositorio>/`.

## Tecnologías

- HTML, CSS y JavaScript en un solo archivo
- [SheetJS (xlsx) 0.18.5](https://cdnjs.com/libraries/xlsx)
- [JsBarcode 3.11.6](https://cdnjs.com/libraries/jsbarcode)
