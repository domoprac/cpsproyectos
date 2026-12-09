# Design System: Qué sembrar
**Project ID:** `domoprac/que-sembrar` · App en producción (`https://que-sembrar-production.up.railway.app`) y landing de proyecto (`que-sembrar/index.html`)

> **Diferenciación visual:** Identidad propia («Tierra de Secano, Trigo y Pizarra Agronómica»), deliberadamente distinta de la portada master de CPS Proyectos (`#0f5c4a`) y del Simulador de Rehabilitación (`#b84a27`). Tanto la aplicación FastAPI como su landing en `cpsproyectos.com/que-sembrar/` comparten exactamente esta paleta, tipografía y lenguaje visual.

## 1. Visual Theme & Atmosphere
Editorial agronómico de campo y precisión documental: suelo cálido claro (`#f7f5ee`), piedra arenisca (`#eeeae0`), verde cultivo de hoja sana (`#3d6328`) y dorado trigo de cosecha (`#a66b14`), equilibrados por tinta pizarra profunda (`#1b251c`) y tipografía tabular auditable.

- **Personalidad:** Cercana al terreno, legible bajo luz solar o en despacho, verificable hasta el SHA-256 del manifiesto MCP.
- **Elevación:** Bordes finos de `1px` y sombra mínima (`0 2px 8px rgba(28, 36, 29, 0.04)`).
- **Geometría:** `4px` en inputs, botones e insignias; `6px` en tarjetas, paneles y bloques de landing.

## 2. Color Palette & Roles

| Token | Valor | Uso |
| :--- | :--- | :--- |
| `--bg-page` | `#f7f5ee` | Fondo general de aplicación y landing |
| `--bg-surface` | `#eeeae0` | Superficie secundaria (cabeceras de tabla, bandas alternas, barra de estado) |
| `--bg-card` | `#ffffff` | Tarjetas KPI, paneles y bloques informativos |
| `--bg-ink` | `#1b251c` | Bandas de contraste, serie base sin PAC y botones secundarios oscuros |
| `--text-primary` | `#1c241d` | Tinta tipográfica principal |
| `--text-muted` | `#525e54` | Textos secundarios, notas técnicas y etiquetas |
| `--accent-primary` | `#3d6328` | Acción primaria, cultivo óptimo con PAC, franja superior de navegación |
| `--accent-primary-hover` | `#2c491c` | Estado hover de botones primarios |
| `--accent-wheat` | `#a66b14` | Acento dorado trigo, cambio de cultivo ganador por PAC |
| `--accent-wheat-soft` | `rgba(166, 107, 20, 0.11)` | Fondo suave para avisos de cambio de ganador por PAC y avisos BCAM |
| `--accent-green-soft` | `rgba(61, 99, 40, 0.10)` | Fondo suave de insignias viables y ecorregímenes activos |
| `--risk-high` | `#b02a2a` | Indicadores de riesgo climático alto |
| `--risk-bg` | `#fef2f2` | Fondo de alertas de riesgo severo |
| `--hairline` | `rgba(28, 36, 29, 0.13)` | Separadores finos y bordes de tarjeta |
| `--hairline-strong` | `rgba(28, 36, 29, 0.25)` | Bordes de inputs, botones secundarios y tabla comparativa |

## 3. Typography Rules
- **Display (`h1`, `h2`):** `Fraunces` (600, 700), tracking `-0.025em`.
- **UI y Cuerpo:** `DM Sans` (400, 500, 600, 700) con `font-variant-numeric: tabular-nums` en `body`.
- **Código y referencias técnicas:** `JetBrains Mono` (500, 600) para SIGPAC, códigos comarca/FEGA, importes unitarios clave y trazas `SHA-256`.

## 4. Layout Principles
- **App (`que-sembrar-production.up.railway.app`):** Barra lateral `340px` + área de resultados `minmax(0, 1fr)`, 4 KPIs y 4 pestañas interactivas con descarga PDF binaria.
- **Landing (`cpsproyectos.com/que-sembrar/`):** Contenedor máximo `1200px`, hero asimétrico con fotografía 16:9 de parcelas en Navarra Media, tabla de caso real verificado (`3105 · 35 ha · secano`), bloques funcionales para agricultores/PAC y aseguradoras, banda oscura `#1b251c` con arquitectura `cps-agro-mcp` v2 y caja CTA final.
