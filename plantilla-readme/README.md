<!--
  ===========================================================================
  PLANTILLA DE README
  ---------------------------------------------------------------------------
  Cómo usarla:
  1. Copia este archivo a la raíz de tu proyecto con el nombre README.md.
  2. Reemplaza todo lo que está en MAYÚSCULAS o entre <ángulos>:
     TU-USUARIO, NOMBRE-PROYECTO, <descripción>, etc.
  3. Borra las secciones que no necesites. Ninguna es obligatoria salvo
     el título, la descripción y cómo instalar/usar el proyecto.

  Los comentarios HTML como este bloque NO se ven en GitHub, solo aquí.
  Puedes dejarlos mientras trabajas y borrarlos al final.
  ===========================================================================
-->

<!-- ============ ENCABEZADO CENTRADO (opcional) ============
     GitHub permite algo de HTML. Úsalo para centrar el logo y el título.
     Si no tienes logo, borra la etiqueta <img>. -->
<div align="center">

  <img src="https://placehold.co/120x120/1f2937/ffffff?text=LOGO" alt="Logo de NOMBRE-PROYECTO" width="120" height="120">

  # NOMBRE-PROYECTO

  <p><strong>Una frase corta que diga qué hace el proyecto y para quién es.</strong></p>

  <!-- ============ INSIGNIAS (badges) ============
       Se crean en https://shields.io. Formato de una insignia fija:
       https://img.shields.io/badge/TEXTO-VALOR-COLOR?style=for-the-badge&logo=NOMBRE-LOGO
       Los nombres de logos están en https://simpleicons.org -->
  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
    <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
    <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  </p>

  <!-- Insignias dinámicas: se actualizan solas leyendo tu repositorio. -->
  <p>
    <img src="https://img.shields.io/github/license/TU-USUARIO/NOMBRE-PROYECTO" alt="Licencia">
    <img src="https://img.shields.io/github/last-commit/TU-USUARIO/NOMBRE-PROYECTO" alt="Último commit">
    <img src="https://img.shields.io/github/stars/TU-USUARIO/NOMBRE-PROYECTO?style=social" alt="Estrellas">
    <img src="https://img.shields.io/badge/estado-en%20desarrollo-yellow" alt="Estado: en desarrollo">
  </p>

  <p>
    <a href="https://TU-USUARIO.github.io/NOMBRE-PROYECTO/"><strong>Ver demo »</strong></a>
    ·
    <a href="https://github.com/TU-USUARIO/NOMBRE-PROYECTO/issues">Reportar un error</a>
    ·
    <a href="https://github.com/TU-USUARIO/NOMBRE-PROYECTO/issues">Pedir una función</a>
  </p>

</div>

---

<!-- ============ ÍNDICE ============
     Útil cuando el README es largo. Los enlaces apuntan a los títulos:
     el texto del título en minúsculas, con guiones en vez de espacios y
     sin signos. Ej: "## Variables de entorno" → #variables-de-entorno
     Truco: GitHub ya trae un índice automático (botón ☰ arriba a la derecha
     del README), así que este es opcional. -->
<details>
<summary><strong>📑 Tabla de contenido</strong></summary>

- [Acerca del proyecto](#acerca-del-proyecto)
- [Capturas de pantalla](#capturas-de-pantalla)
- [Características](#características)
- [Tecnologías](#tecnologías)
- [Requisitos previos](#requisitos-previos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Variables de entorno](#variables-de-entorno)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Scripts disponibles](#scripts-disponibles)
- [API](#api)
- [Pruebas](#pruebas)
- [Despliegue](#despliegue)
- [Hoja de ruta](#hoja-de-ruta)
- [Contribuir](#contribuir)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Equipo](#equipo)
- [Licencia](#licencia)
- [Agradecimientos](#agradecimientos)
- [Contacto](#contacto)

</details>

## Acerca del proyecto

<!-- Responde en 2 o 3 párrafos cortos:
     - ¿Qué problema resuelve?
     - ¿Para quién es?
     - ¿Qué lo hace diferente o por qué lo hiciste? (ej: proyecto de un curso) -->

<Descripción del proyecto. Qué es, qué problema resuelve y para quién está pensado.>

<Contexto opcional: por ejemplo, "Proyecto desarrollado como parte del módulo X del bootcamp Y".>

## Capturas de pantalla

<!-- Una imagen vale más que mil palabras. Guarda las imágenes en una
     carpeta del repo (ej: docs/img/) y enlázalas con ruta relativa.
     Para controlar el tamaño, usa la etiqueta <img> con width. -->

![Vista principal del proyecto](https://placehold.co/900x450/e5e7eb/374151?text=Captura+principal)

<!-- Varias capturas lado a lado con una tabla: -->
| Escritorio | Móvil |
|:----------:|:-----:|
| <img src="https://placehold.co/600x380/e5e7eb/374151?text=Escritorio" alt="Vista en escritorio" width="420"> | <img src="https://placehold.co/200x380/e5e7eb/374151?text=Móvil" alt="Vista en móvil" width="140"> |

<!-- Un GIF es ideal para mostrar cómo se usa algo. Herramientas gratis:
     ScreenToGif (Windows), Kap (Mac), Peek (Linux). -->

## Características

<!-- Lista corta de lo que el proyecto puede hacer. Empieza cada punto con
     un verbo o un sustantivo, y sé concreta. -->

- ✅ **Característica uno:** explicación breve.
- ✅ **Característica dos:** explicación breve.
- ✅ **Diseño responsive:** se adapta a móvil, tableta y escritorio.
- 🚧 **Característica en progreso:** todavía en desarrollo.

## Tecnologías

<!-- Dos formas de mostrarlas: lista simple o tabla con la versión. -->

| Tecnología | Versión | Para qué se usa |
|------------|:-------:|-----------------|
| [HTML5](https://developer.mozilla.org/es/docs/Web/HTML) | — | Estructura de las páginas |
| [Tailwind CSS](https://tailwindcss.com) | 4.x | Estilos |
| [JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript) | ES2022 | Interactividad |
| [Node.js](https://nodejs.org) | 20+ | Herramientas de desarrollo |

## Requisitos previos

<!-- Lo que hay que tener instalado ANTES de empezar. -->

- [Node.js](https://nodejs.org) 20 o superior
- [Git](https://git-scm.com)
- Un editor de código, por ejemplo [VS Code](https://code.visualstudio.com)

Para comprobar las versiones instaladas:

```bash
node -v
git --version
```

## Instalación

<!-- Pasos numerados, uno por acción, con el comando exacto.
     Alguien que nunca vio el proyecto debería poder seguirlos sin ayuda. -->

1. Clona el repositorio:

   ```bash
   git clone https://github.com/TU-USUARIO/NOMBRE-PROYECTO.git
   ```

2. Entra a la carpeta del proyecto:

   ```bash
   cd NOMBRE-PROYECTO
   ```

3. Instala las dependencias:

   ```bash
   npm install
   ```

4. Inicia el proyecto en modo desarrollo:

   ```bash
   npm run dev
   ```

5. Abre <http://localhost:3000> en tu navegador.

<!-- ============ AVISOS (alerts) ============
     GitHub muestra estos bloques con color e icono. Hay cinco tipos:
     NOTE, TIP, IMPORTANT, WARNING y CAUTION. -->

> [!NOTE]
> Información útil que conviene saber aunque se lea por encima.

> [!TIP]
> Un consejo para hacer algo mejor o más fácil.

> [!IMPORTANT]
> Algo que hay que saber sí o sí para que el proyecto funcione.

> [!WARNING]
> Algo que requiere atención para evitar problemas.

> [!CAUTION]
> Las consecuencias negativas de hacer cierta acción.

## Uso

<!-- Muestra cómo se usa con ejemplos reales: comandos, código o pasos
     en la interfaz. -->

Ejemplo de uso en código:

```js
import { saludar } from './src/saludo.js';

console.log(saludar('Ana')); // → "¡Hola, Ana!"
```

Atajos de teclado (usa la etiqueta `<kbd>`):

| Acción | Atajo |
|--------|-------|
| Guardar | <kbd>Ctrl</kbd> + <kbd>S</kbd> |
| Buscar | <kbd>Ctrl</kbd> + <kbd>K</kbd> |
| Cerrar ventana | <kbd>Esc</kbd> |

## Variables de entorno

<!-- Si el proyecto usa un archivo .env, explica cada variable.
     NUNCA pongas valores reales de contraseñas o claves aquí. -->

Crea un archivo `.env` en la raíz del proyecto copiando el de ejemplo:

```bash
cp .env.example .env
```

| Variable | Descripción | Ejemplo | Obligatoria |
|----------|-------------|---------|:-----------:|
| `PORT` | Puerto del servidor | `3000` | No |
| `DATABASE_URL` | Conexión a la base de datos | `postgres://usuario:clave@localhost:5432/db` | Sí |
| `API_KEY` | Clave del servicio externo | `tu-clave-aquí` | Sí |

> [!CAUTION]
> No subas el archivo `.env` al repositorio. Agrégalo al `.gitignore`.

## Estructura del proyecto

<!-- Un árbol de carpetas ayuda a entender el proyecto rápido.
     Explica solo lo importante, no cada archivo. -->

```
NOMBRE-PROYECTO/
├── public/              # Archivos estáticos (imágenes, íconos)
├── src/
│   ├── components/      # Componentes reutilizables
│   ├── pages/           # Páginas de la aplicación
│   ├── styles/          # Estilos globales
│   └── main.js          # Punto de entrada
├── .env.example         # Ejemplo de variables de entorno
├── .gitignore
├── package.json
└── README.md
```

## Scripts disponibles

| Comando | Qué hace |
|---------|----------|
| `npm run dev` | Inicia el servidor de desarrollo |
| `npm run build` | Genera la versión de producción |
| `npm run preview` | Previsualiza la versión de producción |
| `npm test` | Ejecuta las pruebas |
| `npm run lint` | Revisa el estilo del código |

## API

<!-- Solo si el proyecto expone una API. Documenta cada endpoint con
     método, ruta, qué recibe y qué devuelve. -->

| Método | Ruta | Descripción |
|:------:|------|-------------|
| `GET` | `/api/usuarios` | Lista todos los usuarios |
| `GET` | `/api/usuarios/:id` | Obtiene un usuario por su id |
| `POST` | `/api/usuarios` | Crea un usuario |
| `PUT` | `/api/usuarios/:id` | Actualiza un usuario |
| `DELETE` | `/api/usuarios/:id` | Elimina un usuario |

<details>
<summary><strong>Ejemplo: crear un usuario</strong></summary>

**Petición**

```http
POST /api/usuarios
Content-Type: application/json

{
  "nombre": "Ana Pérez",
  "correo": "ana@ejemplo.com"
}
```

**Respuesta** `201 Created`

```json
{
  "id": 1,
  "nombre": "Ana Pérez",
  "correo": "ana@ejemplo.com",
  "creadoEn": "2026-01-15T10:30:00Z"
}
```

</details>

<!-- ============ DIAGRAMAS ============
     GitHub dibuja diagramas escritos en Mermaid (https://mermaid.js.org).
     Sirven para flujos, arquitectura o modelos de base de datos. -->

### Flujo de la aplicación

```mermaid
flowchart LR
    A[Usuario] -->|Petición| B(Frontend)
    B -->|fetch| C{API}
    C -->|Consulta| D[(Base de datos)]
    D -->|Datos| C
    C -->|JSON| B
    B -->|Muestra| A
```

## Pruebas

```bash
# Ejecutar todas las pruebas
npm test

# Ejecutar las pruebas y ver la cobertura
npm run test:coverage
```

## Despliegue

<!-- Explica cómo publicar el proyecto. Ejemplos comunes:
     GitHub Pages, Vercel, Netlify, Render. -->

Este proyecto está publicado en **GitHub Pages**:

1. Ve a **Settings → Pages** en el repositorio.
2. En **Source**, elige la rama `main` y la carpeta `/ (root)`.
3. Guarda. En uno o dos minutos estará en `https://TU-USUARIO.github.io/NOMBRE-PROYECTO/`.

## Hoja de ruta

<!-- Listas de tareas: GitHub las muestra con casillas.
     [x] = hecho, [ ] = pendiente. -->

- [x] Estructura inicial del proyecto
- [x] Diseño responsive
- [ ] Modo oscuro
- [ ] Traducción al inglés
- [ ] Pruebas automáticas

Mira los [issues abiertos](https://github.com/TU-USUARIO/NOMBRE-PROYECTO/issues) para ver todas las propuestas.

## Contribuir

<!-- Explica cómo pueden ayudar otras personas. Si el proyecto crece,
     mueve esto a un archivo CONTRIBUTING.md y enlázalo aquí. -->

¡Las contribuciones son bienvenidas! Para aportar:

1. Haz un *fork* del proyecto.
2. Crea una rama para tu cambio: `git checkout -b feature/mi-mejora`
3. Haz commit de tus cambios: `git commit -m "Agrega mi mejora"`
4. Sube la rama: `git push origin feature/mi-mejora`
5. Abre un *Pull Request*.

<!-- Convención de commits opcional (https://www.conventionalcommits.org/es): -->
<details>
<summary>Convención de mensajes de commit</summary>

| Prefijo | Uso | Ejemplo |
|---------|-----|---------|
| `feat:` | Nueva funcionalidad | `feat: agrega formulario de contacto` |
| `fix:` | Corrección de un error | `fix: corrige el menú en móvil` |
| `docs:` | Cambios en la documentación | `docs: actualiza el README` |
| `style:` | Formato, sin cambiar la lógica | `style: ordena las clases` |
| `refactor:` | Mejora del código sin cambiar lo que hace | `refactor: separa el header en un componente` |

</details>

## Preguntas frecuentes

<!-- Las secciones desplegables (<details>) mantienen el README corto. -->

<details>
<summary><strong>¿Puedo usar este proyecto en mi trabajo?</strong></summary>

Sí. Revisa la sección [Licencia](#licencia) para conocer las condiciones.

</details>

<details>
<summary><strong>Me sale un error al ejecutar <code>npm install</code>, ¿qué hago?</strong></summary>

Comprueba que tienes la versión de Node.js indicada en [Requisitos previos](#requisitos-previos). Si el error sigue, borra la carpeta `node_modules` y el archivo `package-lock.json`, y vuelve a ejecutar `npm install`.

</details>

## Equipo

<!-- Tabla con foto. La foto de cualquier cuenta de GitHub está en
     https://github.com/USUARIO.png -->

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/TU-USUARIO">
        <img src="https://github.com/TU-USUARIO.png" width="100" alt="Foto de TU NOMBRE"><br>
        <sub><b>TU NOMBRE</b></sub>
      </a><br>
      <sub>Desarrollo y diseño</sub>
    </td>
    <td align="center">
      <a href="https://github.com/OTRO-USUARIO">
        <img src="https://github.com/OTRO-USUARIO.png" width="100" alt="Foto de OTRA PERSONA"><br>
        <sub><b>OTRA PERSONA</b></sub>
      </a><br>
      <sub>Documentación</sub>
    </td>
  </tr>
</table>

## Licencia

<!-- Si no pones licencia, legalmente nadie puede reutilizar tu código.
     Para elegir una: https://choosealicense.com/
     MIT es la más común y permisiva. Crea también el archivo LICENSE. -->

Distribuido bajo la licencia **MIT**. Consulta el archivo [`LICENSE`](LICENSE) para más información.

## Agradecimientos

<!-- Recursos, personas o proyectos que te ayudaron. -->

- [Shields.io](https://shields.io) por las insignias
- [Unsplash](https://unsplash.com) por las fotos
- [Choose a License](https://choosealicense.com) por la guía de licencias
- A mis compañeros y mentores por su apoyo

## Contacto

**TU NOMBRE**: [@tu_usuario](https://www.linkedin.com/in/TU-USUARIO) · tu-correo@ejemplo.com

Enlace del proyecto: <https://github.com/TU-USUARIO/NOMBRE-PROYECTO>

---

<!-- ============ EXTRAS DE MARKDOWN ============
     Más recursos que puedes usar en cualquier parte del README. -->

<details>
<summary><strong>🧰 Chuleta de Markdown (bórrala en tu proyecto)</strong></summary>

### Texto

**negrita** · *cursiva* · ***negrita y cursiva*** · ~~tachado~~ · `código en línea` · <mark>resaltado</mark> · H<sub>2</sub>O · x<sup>2</sup>

### Enlaces e imágenes

[Texto del enlace](https://github.com) · [Enlace a una sección](#licencia) · [Enlace a un archivo del repo](LICENSE)

`![Texto alternativo](ruta/a/imagen.png)`

### Citas

> Esto es una cita.
>
> — Autor

### Listas

1. Primer paso
2. Segundo paso
   - Subpunto
   - Otro subpunto

### Notas al pie

Esta frase tiene una nota al pie.[^1]

[^1]: Y aquí está el texto de la nota.

### Bloques de código con colores

```diff
- línea eliminada
+ línea agregada
```

```css
.boton {
  background: #c8873a;
}
```

### Tabla con alineación

| Izquierda | Centro | Derecha |
|:----------|:------:|--------:|
| a | b | c |

### Fórmulas matemáticas

$$
E = mc^2
$$

### Emojis útiles

🚀 lanzamiento · ✨ nueva función · 🐛 error · 📝 documentación · 🔧 configuración · ⚠️ advertencia · ✅ hecho · 🚧 en progreso

</details>

<div align="center">

Hecho con ❤️ por [TU NOMBRE](https://github.com/TU-USUARIO)

⬆️ [Volver arriba](#nombre-proyecto)

</div>
