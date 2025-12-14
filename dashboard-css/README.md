# Dashboard Administrativo de Ventas

## Descripción del proyecto

Este proyecto consiste en el desarrollo de un **dashboard administrativo de ventas**, diseñado como parte de la *Actividad 3: Taller práctico implementando CSS3, Flexbox y Grid*.  
El objetivo principal es aplicar técnicas avanzadas de maquetación, diseño responsivo e interactividad visual utilizando **HTML5 y CSS3**, siguiendo buenas prácticas de accesibilidad y organización del código.

El dashboard permite visualizar información clave del sistema de ventas mediante tarjetas de resumen y una tabla de datos, simulando un entorno administrativo real.

--

## Tecnologías utilizadas

- **HTML5**: estructura semántica del contenido.
- **CSS3**: estilos visuales, animaciones y variables CSS.
- **CSS Grid**: distribución principal del layout (sidebar, header, main y footer).
- **Flexbox**: alineación y organización de componentes internos.
- **Media Queries**: adaptación a diferentes tamaños de pantalla.
- **ARIA Roles**: mejora de la accesibilidad.

--

## Estructura del dashboard

El layout del dashboard está organizado en las siguientes secciones:

- **Sidebar**: menú de navegación lateral con enlaces principales del sistema.
- **Header**: encabezado superior con el título del panel y la información del usuario.
- **Main**:
  - Tarjetas de resumen con métricas principales (ventas, usuarios, productos, pedidos).
  - Tabla de datos con las últimas ventas registradas.
- **Footer**: información de derechos de autor.

La estructura principal se implementa mediante **CSS Grid**, mientras que los elementos internos utilizan **Flexbox** para una correcta alineación y distribución.

--

## Diseño e interactividad

- Uso de **variables CSS** para colores y estilos reutilizables.
- Efectos visuales con `:hover` y `transition` en:
  - Enlaces del menú lateral.
  - Tarjetas de resumen.
  - Filas de la tabla.
- Diseño limpio y moderno inspirado en dashboards administrativos actuales.

--

## Responsividad

El dashboard es completamente responsivo y se adapta a diferentes dispositivos:

- **Escritorio**: layout completo con sidebar visible.
- **Tablet**: sidebar reducido y tarjetas reorganizadas.
- **Móvil**:
  - El sidebar se oculta para priorizar el contenido.
  - Las tarjetas se muestran en una sola columna.
  - El layout se reorganiza para una mejor experiencia de usuario.

Las adaptaciones se logran mediante **media queries**.

--

##  Accesibilidad

Se aplicaron buenas prácticas de accesibilidad, incluyendo:

- Uso de **etiquetas semánticas** (`header`, `main`, `aside`, `footer`).
- Implementación de **roles ARIA** (`navigation`, `main`, `contentinfo`, `banner`).
- Texto alternativo en imágenes (`alt`).
- Contraste adecuado entre texto y fondo.
- Navegación clara y estructurada.

--

## Evidencias

En la carpeta `/evidencias` se incluyen capturas de pantalla del dashboard en:

- Vista de escritorio
- Vista en tablet
- Vista en dispositivo móvil

Estas capturas evidencian la correcta adaptación responsiva del diseño.

--

## Estructura del proyecto

/dashboard-ventas
── index.html
── styles.css
── README.md
── /img
── /evidencias

## Decisiones de diseño

- Se optó por un diseño sencillo y funcional para priorizar la legibilidad de la información.
- Se utilizaron tarjetas de resumen para destacar métricas importantes.
- La tabla de ventas permite visualizar información detallada de forma clara.
- El uso combinado de **Grid y Flexbox** permite una estructura flexible y escalable.

--

## Autor

**Jhonnatan Arley Duarte Porras**  