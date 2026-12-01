# Maqueta Cisco Networking Academy con Bootstrap 5

Proyecto académico: reproducción aproximada y responsive de la página de Cisco Networking Academy usando Bootstrap 5.1.3, su grid de 12 columnas y componentes JavaScript.

## Archivos

```text
maqueta-cisco-bootstrap/
├── index.html          # Estructura y componentes Bootstrap
├── css/
│   └── styles.css      # Estilos visuales y media queries
├── js/
│   └── main.js         # Efecto reveal al hacer scroll y cierre del menú móvil
└── README.md           # Documentación
```

## Cómo ejecutar

1. Descarga o clona el repositorio.
2. Abre `index.html` en un navegador moderno. No necesita instalación ni compilación.
3. Es necesaria conexión a Internet para cargar Bootstrap, Bootstrap Icons, Google Fonts y las fotografías remotas de Cisco utilizadas como referencia.

## Componentes y requisitos implementados

- **Navbar:** menú responsive con botón toggler, marca central y acciones a la derecha.
- **Grid:** diseño mobile-first con `container`, `row`, `g-0` / `g-4` y columnas como `col-12 col-md-6 col-lg-4` y `col-12 col-md-6 col-lg-3`.
- **Cards:** tarjetas de cursos con imagen, nivel, duración, descripción y enlace.
- **Collapse:** las cuatro imágenes de la fila de recursos despliegan información adicional al pulsarlas.
- **Accordion:** redes sociales agrupadas en un acordeón visible solo en móvil. En escritorio aparecen como iconos en línea.
- **Imágenes diferidas:** las imágenes de contenido usan `loading="lazy"`; la imagen principal del hero se carga de forma prioritaria porque aparece al inicio.
- **Efecto extra:** `IntersectionObserver` añade la clase `is-visible` a los elementos `.reveal` al entrar en pantalla. Respeta `prefers-reduced-motion`.
- **Accesibilidad:** textos alternativos, enlaces accesibles, botón con `aria-label`, foco visible y enlace para saltar al contenido.

## Cómo funciona el Grid de Bootstrap

El sistema se organiza en tres niveles:

1. `.container` o `.container-xl` centra el contenido y controla el ancho máximo.
2. `.row` crea una fila flexible y compensa los gutters de las columnas.
3. Las clases `.col-*` reparten las 12 columnas disponibles. Por ejemplo, `col-12 col-md-6` ocupa todo el ancho en móvil y la mitad desde el breakpoint `md` (768 px). `col-12 col-md-6 col-lg-3` ocupa todo en móvil, la mitad en tablet y una cuarta parte en escritorio grande.

## Interacciones Bootstrap

- **Navbar:** `data-bs-toggle="collapse"` y `data-bs-target="#mainNav"` controlan el menú.
- **Collapse:** cada tarjeta tiene un botón con `data-bs-toggle="collapse"` que abre su bloque de información.
- **Accordion:** el componente utiliza `data-bs-parent` para mantener el comportamiento de acordeón.
- Todas estas interacciones se activan con `bootstrap.bundle.min.js`, que incluye Popper.

## Publicar en GitHub Pages

1. Crea un repositorio público en GitHub, por ejemplo `maqueta-cisco-bootstrap`.
2. Sube `index.html`, `css/`, `js/` y `README.md` a la raíz del repositorio.
3. En GitHub entra en **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
6. Espera a que GitHub Pages publique el sitio y utiliza la URL que aparece en esa misma sección.

## Guion breve para la defensa

- Explica que Bootstrap usa un grid flexible basado en 12 columnas y breakpoints mobile-first.
- Enseña una sección `col-12 col-md-6`: en móvil las columnas se apilan y desde `md` se colocan lado a lado.
- Enseña el navbar y explica que el botón toggler controla un bloque `collapse`.
- Pulsa una de las cuatro imágenes de recursos para enseñar `collapse`.
- Reduce el ancho de la ventana para mostrar el accordion social en móvil y los iconos en escritorio.
- Explica que `loading="lazy"` retrasa la descarga de imágenes fuera de pantalla hasta que se aproximan al viewport, reduciendo la carga inicial. El hero no es lazy porque está visible al abrir la página.
- Para el efecto extra, explica que `IntersectionObserver` detecta la entrada de elementos en pantalla y activa una transición CSS.

## Fuentes y atribuciones

- Página de referencia: https://www.cisco.com/c/m/en_sg/partners/cisco-networking-academy/index.html
- Bootstrap 5.1 Grid: https://getbootstrap.com/docs/5.1/layout/grid/
- Bootstrap Navbar: https://getbootstrap.com/docs/5.1/components/navbar/
- Bootstrap Collapse: https://getbootstrap.com/docs/5.1/components/collapse/
- Bootstrap Accordion: https://getbootstrap.com/docs/5.1/components/accordion/

Las fotografías remotas enlazan con recursos publicados en el dominio de Cisco. Este trabajo es una maqueta educativa no oficial y no está afiliada a Cisco.
