# Arquitectura del proyecto · CPS Proyectos (Portal Escaparate & Landings)

![Arquitectura del proyecto · CPS Proyectos (Portal Escaparate & Landings)](./ARQUITECTURA_VISUAL.png)

## Flujo de arquitectura (7 pasos)

| Paso | Capa | Objetivo | Componentes principales |
| :---: | :--- | :--- | :--- |
| **1** | **Identidad & Design** | Guía visual y marca compartida | DESIGN.md editorial CPS unificado · Identidad @domoprac y LSSI-CE · Guía contribución comunitaria |
| **2** | **Home Escaparate** | Catálogo central interactivo | index.html grid tarjetas responsivo · Tipografía Playfair + Outfit · Acceso directo a todas las demos |
| **3** | **Landings Modulares** | Subcarpetas autónomas por app | /agro/ · Agricultura Resiliente IA · /que-sembrar/ · Decisión PAC/Seg. · /simulador-rehabilitacion/ · Obra |
| **4** | **Activos & Legal** | SEO, RGPD y rendimiento estático | Imágenes optimizadas por módulo · Política privacidad y cookies HTML · Rutas relativas sin dependencias |
| **5** | **GitHub Público** | Colaboración abierta comunidad CPS | Repositorio domoprac/cpsproyectos · Flujo Fork + Pull Request hacia main · Revisión limpia sin back-end |
| **6** | **Actions CI/CD** | Publicación automática al instante | Workflow GitHub deploy.yml · Sin compilación pesada ni servidor · Sincronización docs en Google Drive |
| **7** | **GitHub Pages** | Alojamiento global a coste cero | Dominio público cpsproyectos.com · HTTPS y CDN estático 100% gratis · Enrutado a apps live en Railway |

## Arquitectura resultante

- **Capa cliente:** `HTML5 + CSS3 + Landings` — cpsproyectos.com (GitHub Pages CDN)
- **Protocolo / Integración:** Enlace directo HTTPS
- **Capa servidor y datos:** `Railway Apps + APIs CPS` — ResilientAgro · QuéSembrar · Rehab.
- **Resumen:** Lanzadera modular y gratuita de proyectos CPS: escaparate estático ultra rápido conectado a todas las aplicaciones web
