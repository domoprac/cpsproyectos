# Design System: CPS Proyectos (Portada Master)
**Project ID:** `domoprac/cpsproyectos` · Escaparate principal (`https://cpsproyectos.com`)

> **Alcance:** Este documento rige exclusivamente la portada master y las páginas institucionales raíz de **CPS Proyectos**. Cada subproyecto alojado en subcarpeta o repositorio propio (como `simulador-rehabilitacion`, `vending-bar`, `mapa-calidad-vida` o `vivienda-pueblo-dinamica`) **debe definir su propio `DESIGN.md` e identidad visual diferenciada** cuando tenga producto o narrativa propia.

## 1. Visual Theme & Atmosphere

Editorial, arquitectónico y de ingeniería territorial («Mineral & Surveying Pine»). La estética transmite rigor técnico, precisión topográfica y sobriedad documental sin ornamentos gratuitos ni tarjetas recargadas. Alterna amplias superficies claras de piedra mineral con un bloque de contraste profundo en tinta verde abeto oscura para la metodología CPS, guiando la lectura mediante líneas capilares (*hairlines*) y proporciones asimétricas inspiradas en planos de ingeniería civil.

- **Personalidad:** Precisa, técnica, serena y orientada a ingeniería real en producción.
- **Densidad y elevación:** Totalmente plana (`flat`, sin sombras difusas ni relieves artificiales); la jerarquía se construye con espacio en blanco generoso, divisores finos de `1px` y contrastes de superficie.
- **Geometría dominante:** Aristas vivas y rectas (`sharp, squared-off edges`, `0px` de radio en botones, tarjetas, campos de formulario y contenedores multimedia) que refuerzan el carácter topográfico.

## 2. Color Palette & Roles

| Nombre descriptivo | Código Hex / RGBA | Rol funcional |
| :--- | :--- | :--- |
| **Mineral Paper** | `#f5f6f3` | Fondo principal de la página, barra de navegación al hacer scroll y pie de página. |
| **Warm Quarry Stone** | `#ebede7` | Superficie secundaria para contenedores multimedia en reposo y banda de contacto. |
| **Surveying Pine Ink** | `#0e1716` | Tinta tipográfica principal de máximo contraste y fondo de la sección oscura de metodología. |
| **Deep Pine Elevated** | `#162321` | Variación elevada de tinta oscura para contrastes internos sobre fondo oscuro. |
| **Muted Slate Moss** | `#465350` | Texto secundario, descripciones de proyecto, metadatos de stack y enlaces discretos. |
| **Pine Accent** | `#0f5c4a` | Color de acción primaria: botón CTA principal, subrayado de pestaña activa, enlaces destacados y trazos topográficos del hero. |
| **Deep Pine Hover** | `#0a4436` | Estado *hover* y *focus-visible* de botones primarios y enlaces destacados. |
| **Pine Mist** | `rgba(15, 92, 74, 0.08)` | Halo sutil de foco ambiental en el gradiente radial del hero. |
| **Off-White Chalk** | `#f5f6f3` | Texto principal sobre fondos oscuros (`Surveying Pine Ink`) y texto del botón primario. |
| **Muted Mist Ink** | `#b5c0bc` | Texto secundario de apoyo dentro de la sección oscura de metodología. |
| **Soft Hairline** | `rgba(14, 23, 22, 0.14)` | Líneas divisorias estructurales (`1px`) entre secciones, cabecera del hero y filas de tarjetas. |
| **Strong Hairline** | `rgba(14, 23, 22, 0.28)` | Bordes de campos de formulario (`input`, `textarea`) y botón de menú móvil. |
| **Dark-Stage Hairline** | `rgba(245, 246, 243, 0.16)` | Separadores horizontales entre pilares de metodología sobre fondo oscuro. |
| **Validation Crimson** | `#9b1c1c` | Mensajes de error de validación en el formulario de contacto. |

## 3. Typography Rules

- **Tipografía Display:** `Space Grotesk` (pesos `600` y `700`), con *tracking* negativo cerrado (`-0.03em` a `-0.04em` en titular hero, `-0.015em` en `h3`) y altura de línea compacta (`0.94` en hero, `1.1` en `h2`).
- **Tipografía de Cuerpo y UI:** `Inter` (pesos `400`, `500` y `600`), con `font-variant-numeric: tabular-nums` activo en todo el `body` para alinear cifras y fechas.
- **Escala tipográfica estricta por debajo del hero (solo 3 tamaños):**
  - `--text-heading`: `clamp(1.85rem, 3vw, 2.5rem)` (`h2` de secciones).
  - `--text-body`: `1rem` (`16px`) con `line-height: 1.6` para párrafos, títulos de tarjeta (`h3`) y botones primarios.
  - `--text-sm`: `0.875rem` (`14px`) para navegación, metadatos, etiquetas de formulario, enlaces secundarios y pie de página.
- **Titular Hero:** `clamp(3.15rem, 7.6vw, 7.25rem)` (baja a `clamp(2.5rem, 11.5vw, 3.6rem)` en móvil) limitado a `14ch` de anchura para crear presencia editorial inmediata.

## 4. Component Stylings

- **Navegación (`site-nav`):** Barra fija transparente sobre el hero que transiciona en `180ms` a fondo mineral translúcido (`rgba(245, 246, 243, 0.97)`) con desenfoque (`backdrop-filter: blur(12px)`) y línea inferior de `1px` al superar `24px` de scroll; menú colapsable vertical en pantallas `<= 720px`.
- **Botones y enlaces:**
  - **Botón primario (`.btn-primary`):** Rectangular de aristas vivas (`0px`), relleno `Pine Accent (#0f5c4a)`, texto claro (`16px`, peso `500`), relleno `13px 26px`; al pasar el ratón cambia a `#0a4436` con un desplazamiento sutil de `-1px` en vertical.
  - **Enlaces de texto (`.text-link` / `.text-link-strong`):** Sin caja ni fondo; subrayado nítido de `1px` con `text-underline-offset: 4px`.
- **Pestañas de filtro (`.filter-tabs`):** Tira horizontal conectada con borde inferior continuo; la pestaña activa revela un indicador inferior de `2px` en `Pine Accent (#0f5c4a)` mediante `scaleX(1)`.
- **Tarjetas de proyecto (`.project-entry`):** Sin bordes cerrados tipo caja flotante; se separan mediante línea inferior de `1px`. El bloque multimedia usa relación `16:9` enmarcada en `1px` (`Soft Hairline`) con zoom suave (`scale(1.02)`) al hacer *hover*.
  - Proyecto insignia (`.project-featured`): rejilla asimétrica `1.25fr / 1fr`.
  - Proyectos secundarios (`.projects-secondary-grid`): rejilla editorial de 2 columnas (`1` columna por debajo de `960px`).
- **Banda de Metodología (`.method-section`):** Contraste en tinta oscura `#0e1716` dividida en introducción a la izquierda y lista apilada de pilares a la derecha separados únicamente por líneas horizontales de `1px`.
- **Inputs / Formulario de contacto:** Campos rectangulares de aristas vivas con fondo blanco puro (`#ffffff`), borde `1px` `Strong Hairline` que pasa a `Pine Accent (#0f5c4a)` en `:focus`, dentro de un contenedor en `#f5f6f3` sobre banda `#ebede7`.

## 5. Layout Principles

- **Contenedor:** Ancho máximo de `1240px` centrado con margen lateral fluido `clamp(20px, 4vw, 48px)`.
- **Ritmo vertical:** Secciones amplias con padding vertical `clamp(72px, 9vw, 120px)`.
- **Hero de plano completo:** Ocupa `min(92dvh, 840px)` con topografía SVG de fondo (`opacity: 0.05–0.16`) y alineación inferior del titular sobre una línea divisoria que separa la promesa principal del botón de acción.
- **Puntos de ruptura (`breakpoints`):**
  - `<= 960px`: las rejillas de cabecera, proyecto destacado, metodología, contacto y grid secundario colapsan a `1` columna.
  - `<= 720px`: navegación en hamburguesa, formulario en una sola columna y reducción del hero a `78dvh`.
  - `@media (prefers-reduced-motion: reduce)`: desactiva scroll suave y transiciones.
