# Design System & Styling Guidelines (DESIGN.md)

Este documento define el **sistema de diseño**, tokens CSS y convenciones de estilizado para el proyecto **RCTEAM**. Todos los agentes y desarrolladores deben seguir estas reglas para garantizar la coherencia visual.

---

## 1. Tipografía y Tipografía Fluida (Fluid Typography)

El proyecto utiliza un sistema de **tipografía fluida** basado en funciones `clamp()`, lo que garantiza que los textos se adapten suavemente entre distintas resoluciones de pantalla sin depender de break points rígidos.

### Fuentes disponibles:
- **`font-primary`** / **`font-lora`**: `"Lora", serif` (Cargada localmente desde `/fonts/Lora.ttf`). Ideal para títulos destacados, citas y encabezados editoriales.
- **`font-secondary`** / **`font-raleway`**: `"Raleway", sans-serif` (Cargada localmente desde `/fonts/Raleway.ttf`). Ideal para subtítulos, botones e interfaz principal.
- **`font-montserrat`**: `"Montserrat", sans-serif`. Disponible para elementos secundarios o datos numéricos.

### Clases de tamaño de texto fluido (`text-step-*`):
Utiliza las siguientes clases de Tailwind v4 para tamaños de fuente adaptativos:

| Clase Tailwind | Variable Base | Rango de Tamaño (min -> max) | Uso Recomendado |
| :--- | :--- | :--- | :--- |
| `text-step-0` | `--step--3` | `0.64rem` ~ `0.66rem` | Micro-textos, badges, captions pequeños |
| `text-step-1` | `--step--2` | `0.78rem` ~ `0.80rem` | Textos secundarios, labels, leyendas |
| `text-step-2` | `--step--1` | `0.94rem` ~ `1.00rem` | Texto de cuerpo secundario, UI compacta |
| `text-step-3` | `--step-0`  | `1.13rem` ~ `1.25rem` | **Texto de cuerpo principal (Base Body)** |
| `text-step-4` | `--step-1`  | `1.35rem` ~ `1.56rem` | Subtítulos pequeños, h4 |
| `text-step-5` | `--step-2`  | `1.62rem` ~ `1.95rem` | Encabezados h3, títulos de tarjetas |
| `text-step-6` | `--step-3`  | `1.94rem` ~ `2.44rem` | Encabezados h2, títulos de sección |
| `text-step-7` | `--step-4`  | `2.33rem` ~ `3.05rem` | Títulos h1 principales |
| `text-step-8` | `--step-5`  | `2.80rem` ~ `3.82rem` | Hero Headings y banners de alto impacto |

---

## 2. Paleta de Colores

Todos los colores están integrados en Tailwind CSS v4 a través del bloque `@theme inline` en `src/styles/global.css`. Cada gama cuenta con una escala de **50 a 950**.

### Gamas principales:
- **`primary`** (`bg-primary-*`, `text-primary-*`, `border-primary-*`)
  - Color de marca principal (Azul corporativo).
  - Tono base (500): `#0052cc`.
- **`secondary`** (`bg-secondary-*`, `text-secondary-*`, `border-secondary-*`)
  - Azul marino oscuro para fondos profundos, tarjetas oscuras y contrastes fuertes.
  - Tono base (500): `#172b4d`.
- **`tertiary`** (`bg-tertiary-*`, `text-tertiary-*`, `border-tertiary-*`)
  - Tonos grisáceos claros / off-white para fondos de secciones y contenedores neutros.
  - Tono claro (200): `#f4f5f7`, Tono medio (500): `#b8beca`.
- **`neutral`** (`bg-neutral-*`, `text-neutral-*`, `border-neutral-*`)
  - Gris pizarra para textos de cuerpo, bordes, iconos y estados deshabilitados.
  - Tono base (500): `#6b778c`.
- **`black`** (`bg-black-*`, `text-black-*`)
  - Escala de negros / grises oscuros desde `#fafafa` (50) hasta `#0a0a0a` (950).
- **`white`** (`bg-white-*`, `text-white-*`)
  - Escala de blancos desde `#ffffff` (50) hasta `#a0a0a0` (950).

---

## 3. Integración con Tailwind CSS v4

1. **Uso de clases de utilidad**:
   Usa siempre las clases de utilidad generadas por el tema en lugar de estilos arbitrarios o inline.
   - Ejemplo correcto: `<h1 class="font-primary text-step-7 text-primary-500">Título</h1>`
   - Ejemplo a evitar: `<h1 style="font-family: Lora; font-size: 32px; color: #0052cc;">`

2. **Inclusión de estilos globales en Astro**:
   - `src/styles/global.css` debe importarse únicamente en el frontmatter del layout principal (`src/pages/layout.astro` o `src/layouts/Layout.astro`):
     ```astro
     ---
     import '../styles/global.css';
     ---
     ```
   - No usar elementos HTML estáticos `<link rel="stylesheet">` para archivos CSS en `src/`, ya que omiten el procesamiento de Vite/Tailwind.

3. **Estructura de Páginas**:
   - Toda página Astro debe envolver su contenido en el componente `<Layout>` para garantizar la aplicación de variables CSS y fuentes globales:
     ```astro
     ---
     import Layout from './layout.astro';
     import Hero from '../sections/hero.astro';
     ---

     <Layout>
       <main>
         <Hero />
       </main>
     </Layout>
     ```

---

## 4. Resumen de Convenciones para Agentes AI

- **Colores**: Usar prefijos `primary-500`, `secondary-500`, `neutral-500` etc.
- **Tipografía**: Usar `font-primary` (Lora) para títulos destacados y `font-secondary` (Raleway) para textos UI.
- **Escala de Texto**: Utilizar `text-step-0` a `text-step-8` en lugar de clases estáticas como `text-xl` o `text-2xl` cuando se requiera diseño adaptativo fluido.
