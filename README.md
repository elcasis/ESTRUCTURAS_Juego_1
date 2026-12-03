# Java Puzzle · Estructuras de Datos

Aplicación web educativa autocontenida en un único archivo (`index.html`), lista para abrir en cualquier navegador o desplegar directamente en **GitHub Pages** sin pasos de compilación ni dependencias externas.

## ¿Qué puede hacer este programa?

### 1. Entrenamiento interactivo sin escribir código
- Presenta ejercicios tipo **puzle de sintaxis** (estilo Duolingo de código) donde se pulsan bloques desordenados de Java para construir instrucciones válidas en el área de respuesta superior.
- Permite devolver cualquier ficha ya colocada al banco con un solo toque (o limpiar toda la respuesta de golpe) para corregir rápidamente.
- Conserva **huecos fantasma** en el banco al seleccionar fichas, evitando que el resto de botones cambien de posición bajo el dedo.

### 2. Banco de 25 ejercicios de Estructuras de Datos en Java
Cubre tres bloques temáticos de dificultad progresiva:
- **Nivel Básico (9 ejercicios):** Declaración e inicialización de variables (`int`, `double suma = 0;`, `double max = notas[0][0];`), atributos privados de nodos (`private Node first;`, `private Node last;`) y firmas de métodos (`add`, `size`, `get`, `indexOf`, `delete`).
- **Nivel Intermedio (8 ejercicios):** Matrices bidimensionales (`notas[][]`), recorridos `for` por filas (`notas.length`) y por columnas (`notas[0].length`), bucles `for` anidados, acumulación (`suma += notas[i][j];`), búsqueda de máximo y cálculo de medias por fila o columna.
- **Nivel Avanzado (8 ejercicios):** Listas enlazadas (`StringList`) y nodos (`Node`): constructor vacío (`first = null; last = null;`), instanciación (`Node node = new Node(str);`), comprobación de lista vacía (`if (first == null)`), inserción en lista vacía, inserción al final respetando el orden crítico (`last.next = node;` antes de `last = node;`) y recorrido con puntero auxiliar (`Node aux = first;`, `while (aux != null)`, `aux = aux.next;`).

### 3. Aleatoriedad sin repetición y sistema de puntuación
- **Algoritmo Fisher-Yates:** Baraja los 25 ejercicios en cada partida para que aparezcan en orden totalmente aleatorio y **sin repetirse** dentro de la misma ronda. También baraja las fichas de cada ejercicio garantizando que no salgan ordenadas por casualidad.
- **Puntuación y racha:** Otorga `+100` puntos al acertar a la primera, aplica una penalización leve (`-20` puntos por intento fallido, mínimo `+40`) si se corrige después de un fallo, y registra la racha actual y la mejor racha.
- **Feedback pedagógico inmediato:**
  - Al acertar, marca las fichas en verde y explica técnicamente **por qué** ese orden es el correcto.
  - Al fallar, marca en rojo solo los bloques mal colocados sin borrar la respuesta y muestra avisos específicos para errores clásicos (como mover `last = node;` antes de enlazar `last.next = node;` o invertir `[i][j]` en matrices).
- **Resumen final:** Muestra puntuación total, porcentaje de acierto a la primera, mejor racha, desglose por nivel y botón para iniciar una nueva partida re-barajada.

### 4. Diseño Mobile-First OLED y accesibilidad "Sin gafas"
- **Modo oscuro negro puro (`#000000`):** Diseñado para estudiar con poca luz sin deslumbrar, con superficies `#121212`, bordes `#2A2A2A` y resaltado de sintaxis tipo IDE de alto contraste.
- **Ergonomía con una sola mano:** Fichas de código con altura mínima de `48px` (escalable hasta `64px`), barra fija inferior con botones grandes (`Limpiar` y `Comprobar / Siguiente`) y cero desplazamiento horizontal.
- **Selector de 4 tamaños de texto (`A-` / `A+`):** Permite alternar entre **Normal, Grande, Muy Grande y Extra Grande** mediante variables CSS dinámicas (`--font-size-ui` y `--font-size-code`), guardando la preferencia en `localStorage` y ajustando automáticamente las líneas (`flex-wrap: wrap`).

## Despliegue en GitHub Pages

1. Sube `index.html` a la raíz de tu repositorio en GitHub.
2. Ve a **Settings → Pages** y selecciona la rama principal (`main`) y la carpeta `/ (root)`.
3. Abre la URL generada desde tu móvil o navegador.
