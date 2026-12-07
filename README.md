# Alternativy — Portfolio

Portfolio personal de Iván González (Alternativy), orientado a desarrollo frontend, creative technology, herramientas interactivas y producción audiovisual.

## Contenido

- `index.html`: sitio completo, listo para publicar como sitio estático.
- `README.md`: documentación de criterios visuales, recursos matemáticos y decisiones de implementación. Esta información no forma parte del contenido visible del portfolio.

## Criterios visuales

La dirección visual combina una base editorial con elementos orgánicos y referencias retro-digitales:

- **Paleta:** papel claro `#f4f4f1`, tinta `#141413`, azul `#d8e6f3` / azul profundo `#1b499e`, verde `#d9ead3` y crema `#f2ebd9`.
- **Tipografía:** Helvetica/Arial para lectura e interfaz; Playfair Display para titulares; Press Start 2P para acentos de estética pixel.
- **Formas:** contenedores redondeados, cápsulas, tarjetas tipo pebble, líneas onduladas y separadores SVG.
- **Texturas y profundidad:** grano sutil, fondos radiales suaves, transparencias y deformaciones SVG para evitar una interfaz rígida.
- **Composición:** hero editorial de dos columnas, grilla de proyectos, tarjetas de contenido y cierre con enlaces de contacto y proyectos.

Las referencias a Bootstrap, Open Props, Bulma, Pico.css y NES.css describen inspiraciones visuales; el sitio no depende de esos frameworks.

## Recursos matemáticos y gráficos

Los efectos visuales se generan en el navegador:

1. **Grilla deformada:** una retícula SVG se desplaza mediante campos de influencia alrededor de dos centros y pequeñas perturbaciones sinusoidales.
2. **Filotaxis:** la ilustración botánica distribuye 46 pétalos con el ángulo áureo aproximado de `137.508°`; el radio crece en proporción a la raíz cuadrada del índice.
3. **Ondas de Fourier:** los separadores animados combinan armónicos sinusoidales con amplitudes, frecuencias, fases y velocidades independientes.
4. **Puente cuantizado:** uno de los separadores toma muestras de la onda y redondea sus coordenadas verticales a escalones, generando un efecto sample-and-hold / pixelado.
5. **Deformación tipográfica:** un filtro SVG `feTurbulence` modula `feDisplacementMap` al interactuar con los titulares.
6. **Movimiento:** los separadores responden al foco/clic y desplazan su fase; las animaciones continuas se limitan a elementos visibles cuando es posible.

## Implementación

- HTML semántico, CSS y JavaScript nativos, sin framework de aplicación ni proceso de compilación.
- El sitio está contenido en un único `index.html`: estructura, estilos y scripts están integrados en el documento.
- SVG inline para ilustraciones, filtros, fondos y separadores animados.
- JavaScript crea los elementos gráficos y actualiza las animaciones con `requestAnimationFrame`.
- `IntersectionObserver` reduce el trabajo de animación de separadores fuera del área visible.
- Se consulta `prefers-reduced-motion` para evitar animaciones no esenciales cuando el sistema solicita movimiento reducido.
- Google Fonts carga Playfair Display y Press Start 2P; las fuentes de sistema sirven como alternativas.
- El formulario de contacto utiliza Netlify Forms para recibir los envíos; JavaScript gestiona el estado de envío, la confirmación y los errores en la interfaz.

## Publicación

El proyecto es estático. Se puede publicar desde la raíz del repositorio en GitHub Pages, Netlify o cualquier hosting estático. El archivo de entrada es `index.html`.

## Mantenimiento

El contenido público debe permanecer centrado en los proyectos, las capacidades y las vías de contacto. Los detalles de diseño, fórmulas, parámetros, referencias visuales y decisiones de implementación se documentan aquí, no como etiquetas o explicaciones dentro de la interfaz.