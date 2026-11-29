# Sistema visual de Data Centers

## Guía de concepto, decisiones de diseño y uso

Este documento explica qué representa cada elemento del sistema visual, qué función cumple y por qué fue diseñado de esa manera. Sirve como guía para presentar el proyecto, mantener su coherencia y crear futuras piezas sin perder sus reglas principales.

---

## 1. Idea central

El proyecto representa el crecimiento de los centros de datos desde 2010 hasta 2026 y relaciona ese crecimiento con su costo ambiental.

La visualización evita las gráficas estadísticas tradicionales. En lugar de barras, líneas o áreas abstractas, utiliza edificios y transformaciones del paisaje:

- **Cada edificio representa un centro de datos hiperescala.**
- **Cada edificio debe aparecer acompañado por su huella ambiental.**
- **Los edificios son la causa y la huella ambiental es la consecuencia.**
- **La cantidad se comunica mediante repetición, no mediante el tamaño de una barra.**
- **Los cambios ambientales se muestran como alteraciones visibles del entorno.**

La intención es convertir una infraestructura que suele percibirse como invisible —“la nube”— en algo físico, acumulativo y territorial.

---

## 2. Regla fundamental de representación

### 1 edificio = 1 centro de datos hiperescala

Esta equivalencia es la unidad mínima del sistema y no debe cambiar entre piezas.

El edificio no funciona como una decoración ni como una representación genérica de tecnología. Es una unidad de conteo. Si una visualización muestra 390 edificios, está representando 390 centros de datos hiperescala.

Esta decisión permite:

- Entender la escala mediante acumulación visual.
- Comparar años sin recurrir a barras.
- Dar una forma física a una infraestructura normalmente abstracta.
- Mantener una relación directa entre símbolo y dato.

Cuando la cantidad es muy grande, se utiliza una versión miniatura del mismo edificio. Aunque se simplifica su forma, conserva la misma equivalencia: una miniatura sigue representando un centro de datos hiperescala.

---

## 3. Estructura general del canvas

El canvas mide **3600 × 2200 px** y se divide en dos mitades de igual peso:

### A. EDIFICIOS

Es la mitad de la **causa**. Contiene:

- La unidad de conteo.
- La familia de edificios.
- Los estados de los datos.
- La paleta.
- Los campos de acumulación.

### B. HUELLA

Es la mitad de la **consecuencia**. Contiene:

- Los cambios del entorno.
- Los recursos ambientales afectados.
- Los niveles de intensidad.
- La relación entre cada edificio y su impacto.
- La comparación antes/después.

Una línea vertical discontinua separa ambas mitades. La línea organiza el contenido, pero no rompe la relación conceptual: lo que aparece en A debe tener una consecuencia visible en B.

### Fondo de trabajo

El fondo gris con cuadrícula de puntos presenta el canvas como un sistema en construcción, una mesa de trabajo o un archivo de especificaciones. Los once frames aparecen como módulos independientes sobre esta superficie.

### Frames

Cada frame tiene:

- Número.
- Nombre.
- Fondo claro.
- Borde fino.
- Contenido vectorial.

La numeración permite leer el canvas como una guía progresiva: primero se define el símbolo, después sus variantes y, finalmente, su aplicación narrativa.

---

## 4. Lenguaje formal

### Vista frontal

Todos los edificios se muestran de frente. No se usa perspectiva ni volumen tridimensional.

La vista frontal:

- Facilita el conteo.
- Evita que la perspectiva haga parecer más importantes a unos edificios que a otros.
- Permite repetir el símbolo en campos densos.
- Mantiene el lenguaje cercano a un pictograma o a una señal.

### Ilustración plana 2D

Las formas están construidas con rectángulos, elipses, líneas y polígonos simples. No se utilizan degradados, sombras realistas ni texturas fotográficas.

Esta elección ayuda a que el sistema sea:

- Reproducible.
- Escalable.
- Editable.
- Legible en tamaños grandes y pequeños.
- Compatible entre la versión web y Figma Design.

### Contornos

La tinta oscura unifica los edificios y mantiene clara su estructura. Los contornos marcados separan cada unidad incluso cuando se acumulan cientos de edificios.

### Geometría modular

El edificio base se construye mediante módulos rectangulares:

- Volumen principal.
- Techo técnico.
- Pieza de ventilación.
- Ventanas o módulos de actividad.
- Huella elíptica en el suelo.

La geometría modular permite producir variantes sin perder el parentesco visual.

---

## 5. El edificio base

El edificio base representa un centro de datos de nube.

### Volumen principal

Es un rectángulo ancho y estable. Su forma sugiere una instalación industrial de gran escala en lugar de una torre de oficinas.

### Techo técnico

La pieza superior indica que el edificio contiene infraestructura especializada. Ayuda a diferenciarlo de una vivienda o de un bloque urbano genérico.

### Ventilación

El pequeño volumen situado sobre el techo remite a sistemas de refrigeración, circulación de aire y operación técnica.

### Ventanas o módulos interiores

Los rectángulos internos comunican repetición, actividad y capacidad computacional. No representan ventanas arquitectónicas de forma literal; funcionan como una trama técnica.

### Huella inferior

La elipse colocada bajo cada edificio representa su ocupación material y ambiental. Es la primera señal de que el edificio no puede separarse de su impacto.

En los edificios de nube, la huella usa el color de tierra. En los edificios de IA, se vuelve más amplia y cálida para subrayar una mayor intensidad energética y térmica.

### Tres versiones del símbolo

1. **Sólido:** representa infraestructura existente o reportada.
2. **Contorno:** representa infraestructura proyectada o en obra.
3. **Miniatura:** permite mostrar cantidades grandes sin cambiar la unidad de conteo.

---

## 6. Familia de edificios

Las variantes comparten una misma estructura para que se entiendan como parte de una sola familia.

### Mainframe

- Forma baja y horizontal.
- Color azul desaturado.
- Representa una etapa tecnológica anterior.
- Su proporción más baja lo diferencia de la nube contemporánea.

### Nube

- Forma ancha.
- Color azul intenso.
- Representa el centro de datos hiperescala asociado a servicios de nube.
- Es la variante de referencia y la unidad principal del sistema.

### IA

- Forma más alta y estrecha.
- Color coral intenso.
- Mayor número de módulos interiores.
- Huella cálida y más amplia.

La verticalidad y la densidad interna sugieren una carga computacional más concentrada. El coral separa claramente la expansión de la IA de la infraestructura de nube anterior.

### En obra

- Contorno violeta discontinuo.
- Interior sin relleno.
- Andamios laterales.

El contorno indica que la infraestructura todavía no está consolidada. El violeta se reserva para el futuro cercano, la proyección o la construcción.

### No hiperescala

- Forma más pequeña y baja.
- Color gris.
- Menor opacidad.

Esta variante permite dar contexto sin confundirla con la unidad principal. Su tratamiento visual reduce su jerarquía porque no entra en la equivalencia “1 edificio = 1 hiperescala”.

### Portada

- Usa el edificio de IA a mayor escala.
- Incorpora anillos de pulso.

El pulso transforma el símbolo en una pieza de apertura o llamada principal. No añade un dato nuevo: aumenta su presencia narrativa.

---

## 7. Estados del dato

El sistema diferencia visualmente el estado y el nivel de certeza de la información.

### Reportado

- Edificio sólido.
- Indica un dato publicado o confirmado.

### Proyección

- Edificio de contorno discontinuo.
- Indica una cantidad futura, estimada o todavía en desarrollo.

### Aproximado

- Edificio sólido con una marca `~`.
- Indica que existe una cifra utilizable, pero no exacta.

### Sin dato

- Edificio de contorno gris.
- Signo de interrogación.
- En la serie actual se utiliza para 2022.

El espacio no se oculta ni se completa de forma artificial. La ausencia queda visible como parte de la historia de los datos.

### Pendiente

- Contorno ocre.
- Marca de puntos.
- Trama diagonal.

Se utiliza cuando se sabe qué indicador debe aparecer, pero su cifra todavía no ha sido incorporada.

### Texto canónico para cifras ambientales pendientes

Mientras no estén disponibles los datos ambientales de la IEA, el marcador que debe ocupar el lugar de cualquier cifra es:

> **dato pendiente (IEA)**

Este texto debe mantenerse visible. No debe sustituirse por cero, por una estimación sin fuente ni por un espacio vacío. “Sin dato” y “dato pendiente (IEA)” no significan lo mismo:

- **Sin dato:** existe un hueco en una serie histórica.
- **Dato pendiente (IEA):** el indicador está previsto y espera la incorporación de la fuente de la IEA.

---

## 8. El entorno vivo

El paisaje muestra el costo ambiental como una transformación gradual. Tiene cuatro estados:

### Sano

- Cielo claro.
- Tierra verde.
- Agua visible.
- Vegetación abundante.
- Ausencia de centros de datos.

Funciona como condición inicial y referencia.

### Presión

- Aparecen edificios.
- Disminuye la vegetación.
- La tierra comienza a perder saturación.

Representa el inicio de la ocupación y el consumo de recursos.

### Saturado

- Aumenta la cantidad de edificios.
- Aparece neblina.
- El agua pierde protagonismo.
- La vegetación se reduce.

Representa un territorio que todavía funciona, pero ya muestra señales acumuladas de presión.

### Degradado

- Mayor densidad de edificios.
- Presencia de infraestructura de IA.
- Cielo y suelo más grises.
- Neblina más visible.
- Cauce reducido.
- Vegetación mínima.

El cambio no se explica únicamente con una cifra: se vuelve visible en el estado general del territorio.

---

## 9. Huellas e indicadores ambientales

El sistema utiliza cuatro categorías de impacto.

### Energía

- Color amarillo.
- Símbolo de rayo.
- Manifestación visual: calor y halos concéntricos.

El halo hace visible una forma de consumo que normalmente no puede observarse directamente. Su expansión sugiere intensidad térmica y energética.

### Agua

- Color turquesa.
- Símbolo de gota.
- Manifestación visual: gotas y alteración o reducción del cauce.

El agua se representa como un recurso territorial, no solo como un valor numérico.

### Tierra

- Color verde oliva.
- Símbolo de relieve o suelo.
- Manifestación visual: superficie cubierta y trama diagonal.

La trama comunica ocupación, impermeabilización y transformación del terreno.

### Emisiones

- Color gris carbón.
- Símbolo de nube densa.
- Manifestación visual: humo o neblina.

La baja opacidad permite acumular varias formas para hacer visible el aumento de concentración.

---

## 10. Intensidad del impacto

Cada categoría ambiental tiene tres niveles:

1. **Leve**
2. **Medio**
3. **Alto**

La intensidad se expresa mediante una combinación de:

- Grosor del contorno.
- Tamaño del icono.
- Opacidad del fondo.
- Cantidad y tamaño de puntos internos.

No se depende solamente del color. Así, las diferencias continúan siendo visibles aunque todos los iconos pertenezcan a una misma categoría.

Los niveles permiten comparar el impacto relativo entre periodos o tipos de infraestructura. No deben presentarse como mediciones exactas mientras las cifras ambientales estén pendientes.

---

## 11. Relación edificio + huella

Este frame presenta la regla narrativa principal de forma directa.

### Nube

- Campo claro.
- Borde azul.
- Edificio azul.
- Iconos ambientales en nivel leve.

### IA

- Campo oscuro.
- Borde coral.
- Edificio coral.
- Halo térmico.
- Iconos ambientales en nivel alto.

La oposición entre ambos campos muestra un cambio de régimen tecnológico. No significa que la nube carezca de impacto; muestra que la IA se comunica como una etapa de mayor intensidad.

### Regla de uso

Ningún edificio debe aparecer sin alguna señal de su huella. Dependiendo de la escala de la pieza, esa señal puede ser:

- La elipse bajo el edificio.
- Un conjunto de iconos ambientales.
- Una transformación del paisaje.
- Una banda de “dato pendiente (IEA)”.
- Una combinación de los elementos anteriores.

---

## 12. Antes / después

La comparación utiliza dos paisajes equivalentes:

- **Antes:** entorno sano.
- **Después:** entorno degradado.

La flecha coral marca dirección y transformación. La comparación no pretende establecer por sí sola causalidad estadística; funciona como una síntesis visual de la relación planteada por todo el sistema.

La banda de dato pendiente evita que la ilustración se interprete como una cuantificación cerrada antes de incorporar las cifras de la IEA.

---

## 13. Paleta de color

| Uso | Hexadecimal | Función |
|---|---:|---|
| Fondo | `#F2EFE7` | Superficie cálida y neutra de los frames |
| Tinta | `#152A2E` | Texto, contornos y estructura |
| Nube | `#2F6BFF` | Infraestructura de nube |
| IA | `#FF5B35` | Infraestructura de inteligencia artificial |
| Obra | `#8A62D3` | Proyección, construcción y futuro |
| No hiper | `#A7ADA9` | Infraestructura secundaria o contextual |
| Energía | `#F0B429` | Consumo energético y calor |
| Agua | `#18A7B5` | Consumo y alteración del agua |
| Tierra | `#6D8C54` | Ocupación y transformación del suelo |
| Emisiones | `#3F4548` | Humo, neblina y emisiones |
| Pendiente | `#C79238` | Información prevista que espera fuente |
| Sin dato | `#7D898A` | Ausencia dentro de una serie |

### Lógica cromática

Los tonos fríos representan la infraestructura de nube y los recursos naturales. Los tonos cálidos e intensos señalan el giro hacia la IA, la energía y el aumento de presión.

El color no es decorativo: cada tono tiene un significado estable. No debe reasignarse a otra categoría.

---

## 14. Tipografía

La única familia tipográfica es **Inter**.

Se utiliza porque:

- Tiene alta legibilidad en tamaños pequeños.
- Funciona bien en interfaces, etiquetas y cifras.
- Ofrece varios pesos sin cambiar de personalidad.
- Mantiene continuidad entre la versión web y Figma Design.

### Jerarquías

- **Peso 800 / Bold:** títulos, cifras principales y reglas.
- **Peso 700 / Bold:** etiquetas y nombres de categorías.
- **Peso 600 / Medium:** nombres de frames y metadatos.
- **Peso 500 / Medium:** texto secundario y códigos hexadecimales.

Los títulos se mantienen compactos y directos. Las cifras principales usan mayor tamaño para que puedan leerse antes que sus etiquetas.

---

## 15. Escala del campo

El campo de edificios reemplaza una gráfica de barras.

### 2017

- **390 edificios.**
- Se presenta como un bloque de miniaturas azules.

### 2022

- Se muestra como un hueco con `?`.
- La ausencia ocupa espacio para que el año no desaparezca de la secuencia.

### 2025

- **1,297 edificios.**
- La mayor extensión del campo hace visible el crecimiento.
- Los últimos edificios cambian a coral para introducir el giro hacia la IA.

### Huella creciente

Las elipses situadas bajo los campos aumentan en ancho, altura y opacidad. Su función es recordar que una mayor cantidad de edificios implica una mayor ocupación e impacto potencial.

Estas elipses son una codificación cualitativa mientras los valores ambientales estén pendientes. No deben leerse como áreas proporcionales a una cifra de energía, agua o tierra.

---

## 16. Giro hacia la IA

El frame final aplica todas las reglas en una pieza narrativa.

### 2022

- Permanece visible como año sin dato.
- El edificio con interrogación evita inventar continuidad.

### 2023, 2024 y 2025

- Cada año tiene su cifra.
- Cada edificio equivale a un centro hiperescala.
- La presencia coral aumenta hacia 2025.
- Los iconos ambientales pasan de intensidad leve a media y alta.

### Cifras de contexto

- **770 en obra**
- **~12,000 total**
- **≈11% hiperescala**

Las marcas `~` y `≈` forman parte del dato y deben conservarse porque indican aproximación.

### Lectura

La pieza debe leerse de izquierda a derecha:

1. Hueco de información.
2. Crecimiento del número de centros.
3. Aparición y aumento de la IA.
4. Intensificación de la huella ambiental.
5. Contexto global.

---

## 17. Descripción de los 11 frames

### 01 · Símbolo base

Define la unidad principal y sus tres escalas de representación: sólido, contorno y miniatura.

### 02 · Familia

Muestra las variantes históricas, tecnológicas y narrativas del edificio.

### 03 · Tipos de dato

Establece cómo distinguir información reportada, proyectada, aproximada, ausente o pendiente.

### 04 · Entorno vivo

Explica la degradación ambiental como una secuencia de estados del paisaje.

### 05 · Íconos de daño

Asocia cada recurso con un color, un icono y una manifestación física.

### 06 · Intensidad

Define los niveles leve, medio y alto para cada categoría ambiental.

### 07 · Edificio + huella

Demuestra que la infraestructura y su consecuencia deben mostrarse juntas.

### 08 · Antes / después

Resume visualmente la transformación del territorio.

### 09 · Paleta

Documenta los colores oficiales y su función semántica.

### 10 · Escala del campo

Prueba que el sistema puede representar cientos o miles de centros sin una gráfica tradicional.

### 11 · Giro hacia la IA

Integra símbolos, datos, ausencias, intensidad y narrativa en una aplicación final.

---

## 18. Versión web

La versión web vive principalmente en:

- `src/App.tsx`
- `src/index.css`

### `src/App.tsx`

Contiene:

- La paleta central.
- Los componentes de edificio.
- Los campos de miniaturas.
- Los iconos de impacto.
- Los paisajes.
- Las manifestaciones ambientales.
- Los once frames.
- La lógica de ajuste del canvas a la ventana.

Los SVG están escritos en línea para conservar nitidez y permitir nombres semánticos en grupos y elementos.

### `src/index.css`

Contiene:

- La carga de Inter.
- Las variables de color.
- El tamaño y la posición del canvas.
- La cuadrícula general.
- La distribución exacta de los frames.
- Las jerarquías y escalas tipográficas.
- Los estilos de cada módulo.

El canvas conserva su tamaño interno de 3600 × 2200 px y se escala de forma uniforme para ajustarse al área visible. Esto evita que cambien las relaciones entre elementos.

---

## 19. Plugin de Figma

El plugin está formado por:

- `figma-plugin/manifest.json`
- `figma-plugin/code.js`
- `figma-plugin/README.md`

### `manifest.json`

Registra el plugin en Figma Design, define su archivo principal y habilita el acceso al documento.

### `code.js`

Reconstruye el canvas con capas nativas:

- Frames.
- Rectángulos.
- Elipses.
- Líneas.
- Texto real.
- Grupos.
- Componentes.
- Instancias.

No importa una captura plana. Cada pieza puede seleccionarse y editarse.

### Componentes reutilizables

Los campos densos utilizan dos componentes:

- `mini edificio nube`
- `mini edificio IA`

Cada edificio del campo es una instancia. Esto permite cambiar la apariencia del componente y actualizar todas sus repeticiones.

### Nombres de capa

Los grupos y elementos tienen nombres descriptivos, como:

- `volumen`
- `techo técnico`
- `ventilación`
- `huella tierra`
- `halo calor`
- `cauce de agua`
- `campo 1297 edificios`

Los nombres facilitan la navegación, edición y entrega del archivo.

---

## 20. Reglas para futuras piezas

### Se debe mantener

- Un edificio por cada centro hiperescala.
- La relación visible entre edificio y huella.
- La vista frontal.
- El estilo plano y vectorial.
- Inter como única tipografía.
- El significado fijo de cada color.
- La distinción entre reportado, proyectado, aproximado, sin dato y pendiente.
- El texto `dato pendiente (IEA)` donde falte una cifra ambiental.
- La visibilidad de los huecos de información.

### Se debe evitar

- Sustituir edificios por barras, líneas o gráficos circulares.
- Usar un edificio como representación de varios centros sin declararlo.
- Mostrar infraestructura sin consecuencia ambiental.
- Inventar cifras para completar la narrativa.
- Interpretar las intensidades cualitativas como mediciones exactas.
- Usar perspectiva, 3D, sombras realistas o fotografías dentro del sistema de símbolos.
- Cambiar los colores de categoría por razones puramente estéticas.
- Mezclar Inter con otras familias tipográficas.
- Ocultar los años sin información.

---

## 21. Nota sobre datos y fuentes

Los valores de energía, agua y tierra procedentes de la IEA todavía están pendientes de incorporación. Hasta que se validen e integren:

- Las manifestaciones ambientales son cualitativas.
- Los niveles de intensidad describen una dirección narrativa, no una medición final.
- Las huellas elípticas no representan áreas matemáticamente proporcionales.
- Toda ubicación destinada a una cifra ambiental debe mostrar `dato pendiente (IEA)`.

Cuando lleguen los datos, deberán añadirse sin romper la regla visual: la cifra complementa la imagen del impacto, pero no reemplaza la relación entre edificio y huella.

---

## 22. Resumen en una frase

**El sistema convierte cada centro de datos hiperescala en un edificio visible y obliga a mostrar, junto a él, la huella material y ambiental que la idea abstracta de “la nube” suele ocultar.**
