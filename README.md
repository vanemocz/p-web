# p-web

Colección de plantillas de páginas web hechas con **HTML semántico** y **Tailwind CSS v4**.

**Ver en vivo:** https://vanemocz.github.io/p-web/

## Plantillas

| Plantilla | Descripción | Demo | Carpeta |
|-----------|-------------|------|---------|
| Kora Estudio | Landing para un estudio de arquitectura interior y reforma integral | [Ver](https://vanemocz.github.io/p-web/kora-estudio/) | [`kora-estudio/`](kora-estudio/) |
| Café La Esquina | Página sencilla para una cafetería de barrio con menú y horario | [Ver](https://vanemocz.github.io/p-web/cafe-la-esquina/) | [`cafe-la-esquina/`](cafe-la-esquina/) |

### Otras plantillas

| Plantilla | Descripción | Carpeta |
|-----------|-------------|---------|
| README | README completo para GitHub con todas las secciones comunes y una chuleta de Markdown. Copia lo que necesites. | [`plantilla-readme/`](plantilla-readme/) |
| README básico | README sencillo para un proyecto de principiante hecho solo con HTML y Tailwind. | [`plantilla-readme-basico/`](plantilla-readme-basico/) |

## Uso

No hay que instalar nada. Tailwind se carga desde su CDN con una etiqueta `<script>`, así que basta con
abrir `index.html` (el catálogo) o el `index.html` de cualquier plantilla en el navegador.

> [!TIP]
> En VS Code, la extensión **Live Server** recarga la página cada vez que guardas.

Cada página configura su tema (colores, fuentes) en un bloque dentro del `<head>`:

```html
<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
<style type="text/tailwindcss">
  @theme {
    --color-terracota-600: #b4532f;
    --font-serif: "Fraunces", ui-serif, Georgia, serif;
  }
</style>
```

Con eso ya puedes usar clases como `bg-terracota-600` o `font-serif`.

## Estructura

```
p-web/
├── index.html            # catálogo de plantillas
├── kora-estudio/
│   ├── index.html        # la plantilla (con su tema de Tailwind en el <head>)
│   ├── preview.jpg       # miniatura para el catálogo
│   └── referencia.png    # mockup original de referencia
├── cafe-la-esquina/
│   ├── index.html
│   └── preview.jpg
├── plantilla-readme/
│   └── README.md         # plantilla de README completa (no es una página web)
└── plantilla-readme-basico/
    └── README.md         # plantilla de README básica
```

## Agregar una plantilla nueva

1. Crea una carpeta `nombre-plantilla/` con su `index.html`.
2. En el `<head>`, agrega el `<script>` del CDN de Tailwind y, si quieres colores o fuentes propios,
   un bloque `<style type="text/tailwindcss">` con `@theme`.
3. Agrega una miniatura `preview.jpg`, la tarjeta en el `index.html` del catálogo y una fila en la tabla de este README.
4. Haz push a `main`: GitHub Pages publica los cambios en uno o dos minutos.

> [!NOTE]
> El CDN de Tailwind es ideal para aprender y hacer prototipos. Para un sitio en producción, Tailwind
> recomienda compilar el CSS con su CLI, porque así la página carga más rápido.

Las fotos de las plantillas vienen de [Unsplash](https://unsplash.com).
