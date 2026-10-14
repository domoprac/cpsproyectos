# Landing del Vending Bar Club en WordPress (Webempresa)

## Qué hay en esta carpeta

| Fichero / carpeta | Para qué |
|-------------------|----------|
| `vending-bar-bloque-html.html` | Contenido completo de la landing para pegar en un bloque **HTML personalizado** de WordPress |
| `subir-al-hosting/wp-content/uploads/vending-bar/` | Las 3 imágenes que usa la landing (`pabellon.jpg`, `pista-led.jpg`, `zona-mesas.jpg`) |

## Paso 1 · Subir las imágenes al hosting

1. Entra en el panel de Webempresa (cPanel) → **Administrador de archivos**.
2. Ve a `public_html/wp-content/uploads/`.
3. Crea la carpeta `vending-bar` y sube dentro las 3 imágenes de `subir-al-hosting/wp-content/uploads/vending-bar/`.
4. Comprueba que se ven en el navegador:
   - `https://cpsproyectos.com/wp-content/uploads/vending-bar/pabellon.jpg`
   - `https://cpsproyectos.com/wp-content/uploads/vending-bar/pista-led.jpg`
   - `https://cpsproyectos.com/wp-content/uploads/vending-bar/zona-mesas.jpg`

> Si WordPress está instalado en una subcarpeta (no en `public_html`), sube las imágenes a la carpeta `wp-content/uploads/vending-bar/` de esa instalación y avísame para ajustar las rutas del HTML.

## Paso 2 · Crear o editar la página

1. En WordPress: **Páginas → la página `vending-bar`** (o crea una nueva con el enlace permanente `vending-bar`).
2. Elige una **plantilla de ancho completo**, sin barra lateral (en el panel lateral de la página, «Plantilla»: *Ancho completo*, *Full width* o *Lienzo*, según el tema). Si el tema solo tiene la plantilla estándar, la landing se expande igualmente al ancho de la ventana.
3. Borra el contenido anterior y añade un bloque **HTML personalizado** (Custom HTML).
4. Abre `vending-bar-bloque-html.html` con el Bloc de notas, copia **todo** el contenido y pégalo en el bloque.
5. **Vista previa** y, si se ve bien, **Actualizar / Publicar**.

## Notas

- **Permisos:** el bloque incluye estilos (`<style>`) y enlaces a Google Fonts y Font Awesome. WordPress los respeta si publicas con un usuario **Administrador**. Con otros roles puede eliminarlos.
- **Estilos aislados:** todos los estilos van dentro del contenedor `.vbc-landing`, así que no afectan al resto de la web.
- **Caché:** si tienes un plugin de caché (WP Rocket, LiteSpeed Cache…), vacíala tras publicar.
- **Configurador:** los botones enlazan a `https://configurador-production-a75b.up.railway.app`.
- **Regenerar el bloque:** si se modifica la landing (`../index.html`), el bloque se puede regenerar; pídelo a Claude Code o rehaz los pasos anteriores.
