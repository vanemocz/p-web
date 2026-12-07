<!--
  PLANTILLA DE README BÁSICO (HTML + Tailwind CSS)
  1. Copia este archivo a la raíz de tu proyecto con el nombre README.md.
  2. Cambia todo lo que está en MAYÚSCULAS: TU-USUARIO, NOMBRE-PROYECTO, TU NOMBRE.
  3. Cambia los textos de ejemplo por los de tu proyecto.
  Estos comentarios no se ven en GitHub. Bórralos cuando termines.
-->

# NOMBRE-PROYECTO

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

Página web de una cafetería de barrio donde se puede ver el menú, el horario y la ubicación. La hice para practicar HTML semántico y diseño responsive con Tailwind CSS.

🔗 **Ver la página:** https://TU-USUARIO.github.io/NOMBRE-PROYECTO/

## Vista previa

<!-- Toma una captura de tu página, guárdala en la carpeta img/ y cambia el nombre aquí. -->
![Vista previa de la página](img/vista-previa.png)

## Tecnologías

- **HTML5:** estructura de la página con etiquetas semánticas (`header`, `nav`, `main`, `section`, `footer`).
- **Tailwind CSS:** estilos y diseño responsive con clases de utilidad.

## Funcionalidades

- Menú de navegación con enlaces a cada sección.
- Diseño responsive: se ve bien en celular, tableta y computador.
- Sección de productos con imágenes y precios.
- Formulario de contacto.

## Cómo ver el proyecto

<!-- Deja solo la opción que usa tu proyecto y borra la otra. -->

### Opción 1: Tailwind por CDN

Si tu proyecto carga Tailwind con un `<script>` en el `index.html`, no hay que instalar nada:

1. Descarga o clona el repositorio:

   ```bash
   git clone https://github.com/TU-USUARIO/NOMBRE-PROYECTO.git
   ```

2. Abre el archivo `index.html` en tu navegador.

> [!TIP]
> En VS Code puedes usar la extensión **Live Server** para que la página se recargue sola cada vez que guardas.

### Opción 2: Tailwind CLI con npm

Si tu proyecto compila Tailwind con npm, necesitas tener [Node.js](https://nodejs.org) instalado:

1. Clona el repositorio y entra a la carpeta:

   ```bash
   git clone https://github.com/TU-USUARIO/NOMBRE-PROYECTO.git
   cd NOMBRE-PROYECTO
   ```

2. Instala las dependencias:

   ```bash
   npm install
   ```

3. Compila los estilos (se queda revisando los cambios mientras trabajas):

   ```bash
   npm run dev
   ```

4. Abre el archivo `index.html` en tu navegador.

## Estructura del proyecto

```
NOMBRE-PROYECTO/
├── index.html        # Página principal
├── src/
│   └── input.css     # Archivo de entrada de Tailwind
├── css/
│   └── styles.css    # CSS generado por Tailwind
├── img/              # Imágenes del proyecto
└── README.md
```

## Lo que aprendí

<!-- Esta sección es muy buena para tu portafolio: muestra tu proceso. -->

- A organizar una página con etiquetas semánticas en vez de usar solo `div`.
- A usar Flexbox y Grid con las clases de Tailwind.
- A adaptar el diseño a distintos tamaños de pantalla con `sm:`, `md:` y `lg:`.
- A publicar una página gratis con GitHub Pages.

## Próximas mejoras

- [ ] Agregar un menú hamburguesa para celular.
- [ ] Agregar modo oscuro.
- [ ] Hacer que el formulario envíe los mensajes.

## Créditos

- Imágenes de [Unsplash](https://unsplash.com).
- Íconos de [Lucide](https://lucide.dev).

## Autor

**TU NOMBRE**

- GitHub: [@TU-USUARIO](https://github.com/TU-USUARIO)
- LinkedIn: [TU NOMBRE](https://www.linkedin.com/in/TU-USUARIO)
