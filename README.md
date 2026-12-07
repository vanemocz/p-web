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

```bash
npm install
npm run build        # compila el CSS de todas las plantillas y del catálogo
npm run dev:kora     # recompila Kora Estudio al guardar cambios
npm run dev:cafe     # recompila Café La Esquina al guardar cambios
```

Luego abre `index.html` (catálogo) o `kora-estudio/index.html` en el navegador. El CSS compilado
se incluye en el repositorio, así que las páginas también funcionan sin compilar.

## Estructura

```
p-web/
├── index.html            # catálogo de plantillas
├── src/catalogo.css      # estilos del catálogo (fuente)
├── css/catalogo.css      # estilos del catálogo (compilado)
├── kora-estudio/
│   ├── index.html        # la plantilla
│   ├── src/input.css     # tema de Tailwind (colores, fuentes)
│   ├── css/styles.css    # CSS compilado
│   ├── preview.jpg       # miniatura para el catálogo
│   └── referencia.png    # mockup original de referencia
├── cafe-la-esquina/      # misma estructura (sin referencia.png)
├── plantilla-readme/
│   └── README.md         # plantilla de README completa (no es una página web)
└── plantilla-readme-basico/
    └── README.md         # plantilla de README básica
```

## Agregar una plantilla nueva

1. Crea una carpeta `nombre-plantilla/` con `index.html` y `src/input.css`
   (empieza el CSS con `@import "tailwindcss" source(none);` y `@source "../index.html";`).
2. Agrega en `package.json` los scripts `build:nombre` y `dev:nombre`, y suma `build:nombre` a `build`.
3. Agrega la tarjeta en el `index.html` del catálogo y una fila en la tabla de este README.
4. Corre `npm run build` antes de hacer push: GitHub Pages publica el CSS compilado de la rama `main`.

Las fotos de las plantillas vienen de [Unsplash](https://unsplash.com).
