# Repositorio Técnico y Descarga de Guías · ADSO Virtual
### Tecnólogo en Análisis y Desarrollo de Software (ADSO) - SENA
**Regional Huila · Centro Agroempresarial y Desarrollo Pecuario del Huila (CADPH Garzón)**  
**Desarrollado por:** Ingeniero Hector David Toledo García — *Instructor del Área de Desarrollo de Software*

---

> [!IMPORTANT]
> **PLATAFORMA OFICIAL OBLIGATORIA: ZAJUNA LMS**  
> La plataforma oficial y principal del SENA para el seguimiento formativo, publicación de cronogramas, foros institucionales y **entrega calificada de todas las evidencias** es siempre **[Zajuna LMS](https://zajuna.sena.edu.co)**.  
> Este repositorio constituye un **recurso pedagógico y técnico complementario** creado para apoyar las **sesiones sincrónicas virtuales**, descargar las guías de aprendizaje oficiales y consultar la explicación técnica paso a paso de las evidencias mediante interfaces visuales interactivas.

> [!NOTE]
> **ALCANCE EXCLUSIVO: COMPETENCIAS TÉCNICAS DE SOFTWARE**  
> Este repositorio está enfocado exclusivamente en las **competencias técnicas específicas de desarrollo de software** (ej. Modelado de Bases de Datos Relacionales SQL y NoSQL MongoDB, Prototipado UI/UX en Figma, Maquetación Frontend Web HTML5/CSS3/JS, Arquitectura UML y Servicios Backend REST). **No abarca las competencias transversales** (Cultura Física, Inglés, Ética, Comunicación, etc.), las cuales son orientadas por sus respectivos instructores en Zajuna.

---

## 🎯 Guía Activa: Guía de Aprendizaje 07 (En Ejecución)
* **Código de Programa:** 228118
* **Proyecto:** Construcción de software integrador de tecnologías orientadas a servicios · **AP7:** Codificar los módulos del software.
* **Competencia Técnica:** `220501096` - Desarrollar la solución de software de acuerdo con el diseño y metodologías de desarrollo.
* **Resultados de aprendizaje:**
  * `220501096-01`: planear actividades de construcción del software.
  * `220501096-04`: codificar el software de acuerdo con el diseño.
* **Carga Horaria Técnica:** 498 horas en 5 actividades:
  * AA1 Versionamiento: 40 h.
  * AA2 Estándares de codificación: 96 h.
  * AA3 Módulos stand-alone, web y móvil: 122 h.
  * AA4 Front-end con React: 96 h.
  * AA5 Servicios web: 144 h.
* **Evidencias:** 16 entregables oficiales. El detalle está en [GUIA_07_EVIDENCIAS_PASO_A_PASO.md](GUIA_07_EVIDENCIAS_PASO_A_PASO.md).
* **Guía anterior:** la Guía 06 está completa (13 de 13 sesiones publicadas) y sigue disponible en el portal y en [GUIA_06_EVIDENCIAS_PASO_A_PASO.md](GUIA_06_EVIDENCIAS_PASO_A_PASO.md).

---

## 📂 Estructura del Repositorio

```text
repoVirtual/
├── .nojekyll                         # GitHub Pages sin procesamiento Jekyll
├── 404.html                          # Página de error autocontenida (rutas resueltas en tiempo de ejecución)
├── index.html                        # Portal: descarga de guías, ruta de aprendizaje y explorador de evidencias
├── README.md
├── GUIA_06_EVIDENCIAS_PASO_A_PASO.md # Referencia documental de evidencias y criterios (Guía 06)
├── GUIA_07_EVIDENCIAS_PASO_A_PASO.md # Referencia documental de evidencias y criterios (Guía 07)
├── assets/
│   ├── logo_green.png · logo_sena.png · logo_hd.png
│   ├── css/
│   │   ├── base.css                  # Tokens SENA, tipografía, foco accesible, anti-CLS, reduced-motion
│   │   └── presenter.css             # Diapositivas, índice off-canvas e impresión a PDF
│   └── js/
│       ├── tailwind.config.js        # Configuración ÚNICA de Tailwind (colores sena / cadph, fuentes)
│       ├── catalogo.js               # FUENTE ÚNICA DE DATOS: guías, actividades, evidencias y sesiones
│       ├── portal.js                 # Lógica del portal (ruta, filtros, paginación, modales, checklist)
│       └── presenter.js              # Motor ÚNICO de presentaciones (genera toda la interfaz común)
└── guias/
    ├── Guia_aprendizaje_6.pdf · Guia_aprendizaje_7.pdf  # PDF oficiales SENA
    ├── guia-07/
    │   ├── proyeccion.html           # Sesión general de la Guía 07 (11 diapositivas, generada desde el catálogo)
    │   ├── proyeccion-evidencia-01.html  # AA1-EV01: plan de trabajo y versionamiento (21 diapositivas)
    │   ├── proyeccion-evidencia-02.html  # AA1-EV02: estándares de codificación en JavaScript (21 diapositivas)
    │   ├── proyeccion-evidencia-03.html  # AA1-EV03: Git local vs. Git remoto y comandos básicos (18 diapositivas)
    │   ├── proyeccion-evidencia-04.html  # AA1-EV04: instalación y configuración de Git y GitHub (20 diapositivas)
    │   ├── proyeccion-evidencia-05.html  # AA1-EV05: Git en acción y guía de video MP4 Programa-Git (17 diapositivas)
    │   └── demos/
    │       └── aa1-ev02-estandares/  # Demo Node.js ejecutable (AromaSur) y .editorconfig que explica la EV02
    ├── _plantilla/
    │   └── proyeccion-plantilla.html # Punto de partida para nuevas sesiones
    └── guia-06/
        ├── proyeccion.html           # Sesión general de la Guía 06 (16 diapositivas)
        ├── proyeccion-evidencia-01…09.html  # Una sesión por evidencia (solo contenido)
        ├── proyeccion-evidencia-09-10.html  # Sesión compartida AA3-EV02 + EV03 (Figma)
        ├── proyeccion-evidencia-11.html     # AA4-EV01: fundamentos HTML, CSS y JS (26 diapositivas)
        ├── proyeccion-evidencia-12-13.html  # Sesión compartida AA4-EV02 + EV03 (26 diapositivas)
        └── demos/
            ├── aa4-ev01-cafe/        # Página demo en HTML/CSS/JS puro que explica la EV11
            │   ├── index.html · css/styles.css · js/main.js
            │   └── img/              # Ilustraciones SVG propias
            └── aa4-ev02-ev03-aromasur/  # App demo por componentes que explica las EV12–13
                ├── index.html · registro.html · catalogo.html · componentes.html
                ├── css/              # tokens → base → componentes → layouts
                ├── js/               # ui, validacion + un archivo por pantalla
                └── img/
```

---

## 🏗️ Arquitectura

Sitio 100 % estático (GitHub Pages), sin paso de compilación. Tres principios:

1. **Una sola fuente de datos.** `assets/js/catalogo.js` define guías, actividades (AA), evidencias y sus sesiones. El portal (ruta, explorador, selector de proyección, pie de página) y la cabecera de cada presentación se generan desde ahí: ya no hay listas duplicadas a mano.
2. **Un solo motor de presentaciones.** Cada `proyeccion-*.html` contiene **solo sus diapositivas**. `presenter.js` genera cintillo, barra de progreso, migas de pan (Guía › AA › categoría), índice lateral agrupado por bloques, cronómetro / cuenta regresiva, ayuda de atajos y la navegación a la sesión anterior / siguiente según el orden del catálogo.
3. **Una sola identidad visual.** `tailwind.config.js` + `base.css` concentran la paleta SENA (`#39A900`, `#00324D`), tipografías y utilidades. Tailwind (Play CDN 3.4.17) y Lucide (1.60.0) usan versiones fijadas para que una actualización externa no rompa las clases.

### Publicar una nueva sesión (3 pasos)

1. Copiar `guias/_plantilla/proyeccion-plantilla.html` a `guias/guia-XX/proyeccion-evidencia-NN.html` y escribir las diapositivas (`<section class="slide-content" data-title="…" data-section="…">`).
2. En `catalogo.js`, agregar a la evidencia: `session: { file, slides, title, blurb }`.
3. Ajustar `data-evidencia="ev-NN"` en el `<body>` de la presentación. Si una sesión cubre varias evidencias, se listan separadas por espacio (`data-evidencia="ev-09 ev-10"`) y ambas evidencias apuntan al mismo `session.file`; el portal y la navegación la muestran una sola vez.

La tarjeta, la ruta de aprendizaje, el selector de proyección, el pie de página y el enlace "Siguiente sesión" de la presentación anterior se actualizan solos.

**Caché:** GitHub Pages guarda los `.js` y `.css` durante 10 minutos. Por eso `index.html` y las sesiones de la Guía 07 cargan los archivos compartidos con `?v=AAAA.MM.DD`. Cuando cambien `catalogo.js`, `portal.js` o `presenter.js`, actualiza esa fecha. Si no, un navegador puede combinar el HTML nuevo con un JS viejo y mostrar la página incompleta.

### Enlaces útiles

* `index.html#ev-05` abre directamente el paso a paso de una evidencia.
* `proyeccion-evidencia-01.html#slide-12` abre una diapositiva concreta.
* Desde el índice de cualquier presentación, **Guardar PDF** imprime todas las diapositivas (una por página) para consulta offline.

---

## 💻 Características del Portal Web Principal (`index.html`)

### 1. Centro de Descarga de Guías de Aprendizaje
* Tarjetas **generadas desde `catalogo.js`** para cada guía con PDF: estado (en curso o completada), horas, evidencias y sesiones publicadas.
* Cada tarjeta tiene la descarga del PDF oficial, el acceso a su ruta y la sesión de visión general.
* Para agregar una guía nueva basta con su objeto en `guias` (con `pdf`, `summary`, `tagline` y `activities`) y sus evidencias.

### 2. Ruta de Aprendizaje por Guía
* Botones para cambiar de guía; se abre por defecto la guía con `status: "activa"`.
* Muestra las evidencias técnicas agrupadas por **actividad de aprendizaje**, en el orden en que se trabajan, con tipo, formato de entrega y estado de la sesión.
* Barra de progreso de sesiones publicadas y acceso directo al **paso a paso** o a la **proyección** de cada evidencia.

### 3. Explorador General Multi-Guía con Filtros y Paginación Dinámica
* **Filtros por guía y por área técnica**, generados desde el catálogo: solo aparecen las guías y categorías que tienen evidencias.
* **Guía 07 (activa):** versionamiento con Git, estándares de codificación en JavaScript, módulos con bases de datos relacionales + Node.js + Express, front-end en React y servicios web REST (16 evidencias).
* **Guía 06:** bases de datos SQL y NoSQL, prototipado en Figma y front-end web (13 evidencias).
* **Guía 05:** análisis de requisitos y arquitectura UML.
* **Buscador en Tiempo Real:** Filtrado reactivo instantáneo por código de evidencia (ej. `AA1-EV01`, `AA1-EV02`, `AA1-EV03`, `AA1-EV04`), título, resumen o tecnologías.
* **Paginación Dinámica:** Paginación calibrada a **6 evidencias por página** con navegación previa/siguiente, botones numerados y contador contextual (`Mostrando X a Y de Z evidencias`).
* **Estado de Disponibilidad de Diapositivas:**
  * **🟢 Diapositivas Disponibles:** Insignia verde con el número de diapositivas para cada evidencia que tiene sesión publicada en `catalogo.js`, permitiendo proyección directa inmediata.
  * **🟡 En Preparación:** Insignia ámbar para evidencias en desarrollo curricular. Si el aprendiz o docente intenta proyectarlas, el sistema despliega una ventana modal explicativa indicando que el material será orientado en la sesión sincrónica virtual correspondiente por el **Ing. Hector David Toledo García**, guiando al aprendiz hacia el PDF de la guía y los requerimientos preliminares.
* **Modales Detallados:** Cada evidencia despliega un modal con paso a paso detallado, criterios oficiales de evaluación y checklist interactivo con persistencia local en navegador (`localStorage`).
* **Estabilidad Visual y Cero Saltos de Diseño (Anti-CLS):** Estandarización de cabeceras fijas (`h-16`), paddings simétricos (`px-4 sm:px-6`), canal de scroll reservado (`scrollbar-gutter: stable`) y dimensiones predefinidas para iconos SVG, garantizando transiciones suaves y fluidas entre páginas sin saltos de elementos.

---

## 📽️ Presentaciones Interactivas en Diapositivas (Modo Videobeam)

### 🟢 Evidencia 1: Normalización de Bases de Datos & MySQL Workbench (`proyeccion-evidencia-01.html`)
* **Código Oficial:** `GA6-220501096-AA1-EV01` (16 Horas de Formación Técnica).
* **20 Diapositivas:** Fundamentos de Edgar F. Codd, análisis forense de anomalías en 0FN, paso a 1FN, 2FN y 3FN, descarga oficial e instalación en Windows de MySQL Server 8.0 y Workbench, modelado EER, integridad referencial (`ON DELETE CASCADE / RESTRICT`), Forward Engineering y consultas SQL `INNER JOIN`.

### 🟢 Evidencia 2: Modelo Entidad-Relación de Caso & Diccionario de Datos (`proyeccion-evidencia-02.html`)
* **Código Oficial:** `GA6-220501096-AA1-EV02` (16 Horas de Formación Técnica).
* **10 Diapositivas Directas al Grano (100% en Español):**
  * **Slide 01 - 02:** Portada institucional y entregables exactos requeridos por la lista de chequeo oficial en Zajuna LMS.
  * **Slide 03 - 04:** Paso 1 y 2: Identificación de entidades, atributos, Llaves Primarias y trazado del Diagrama Conceptual (MER) con notación Chen y cardinalidades.
  * **Slide 05 - 06:** Paso 3 y 4: Las 3 reglas de oro para convertir el MER en tablas (1:1, 1:N y N:M con tabla intermedia) y ficha oficial del **Diccionario de Datos SENA** (8 columnas en español).
  * **Slide 07:** Paso 5: Cómo diagramar en MySQL Workbench con notación Pata de Gallo y generar el script SQL mediante ingeniería hacia adelante (<kbd>Ctrl + G</kbd>).
  * **Slide 08:** Ejemplo real resuelto de inicio a fin: Las 5 tablas completas (`CLIENTES`, `PRODUCTOS`, `CATEGORIAS`, `VENTAS`, `DETALLE_VENTAS`) con sus llaves y adaptación a otros sectores (Salud, Taller, Restaurante).
  * **Slide 09 - 10:** Estructura oficial del documento PDF entregable, nomenclatura de archivo y lista de chequeo de 5 puntos para asegurar calificación Aprobada ('A') en **Zajuna LMS**.

### 🟢 Evidencia 3: Creación de Objetos en Base de Datos NoSQL MongoDB (`proyeccion-evidencia-03.html`)
* **Código Oficial:** `GA6-220501096-AA1-EV03` (16 Horas de Formación Técnica).
* **14 Diapositivas Directas al Grano (100% en Español):**
  * **Slide 01 - 02:** Portada institucional y qué son las Bases de Datos No Relacionales (NoSQL) con las 4 familias tecnológicas (Documentales, Clave-Valor, Columnas Anchas y Grafos).
  * **Slide 03 - 04:** Tabla de equivalencias conceptuales directa (Tabla $\rightarrow$ Colección, Fila $\rightarrow$ Documento, Columna $\rightarrow$ Campo, PK $\rightarrow$ `_id`) y anatomía de un documento JSON vs BSON.
  * **Slide 05 - 06:** La decisión arquitectónica crítica: **Incrustar (Subdocumentos)** vs **Referenciar (Por ID)**, y el paso a paso metodológico para estructurar las colecciones del proyecto individual.
  * **Slide 07:** Validación formal de esquemas en MongoDB mediante reglas `$jsonSchema` (campos requeridos, tipos de datos y rangos).
  * **Slide 08:** Ejemplo completo resuelto para un sistema de ventas (colección `pedidos` con cliente referenciado e ítems de compra incrustados) y notas de adaptación para Salud/Veterinaria, Talleres y Restaurantes.
  * **Slide 09 - 10:** Herramientas oficiales (*MongoDB Compass*, *MongoDB Atlas* clúster gratuito y *mongosh*), estructura obligatoria del informe PDF y lista de chequeo de 5 puntos para calificación Aprobada ('A') en **Zajuna LMS**.

### 🟢 Evidencia 4: Elaboración de las Bases de Datos en MongoDB (`proyeccion-evidencia-04.html`)
* **Código Oficial:** `GA6-220501096-AA1-EV04` (16 Horas de Formación Técnica).
* **Único Producto a Entregar según la Guía:** **Video la creación y manipulación de bases de datos NoSQL** (Extensión: **MP4**). *No se piden más archivos ni informes escritos.*
* **12 Diapositivas Directas al Grano (100% en Español):**
  * **Slide 01 - 02:** Portada institucional y **Requerimientos Oficiales de la Guía** (lectura textual de los 8 pasos exactos sobre la colección `"parque"` y lineamiento del video MP4 como único entregable).
  * **Slide 03:** Entorno de trabajo (*MongoDB Compass* interfaz gráfica y terminal integrada `_MONGOSH` o consola del sistema).
  * **Slide 04:** **Pasos 1 y 2 de la Guía:** Creación de la base de datos NoSQL (`use parqueadero_db;`) y de la colección de datos llamada exactamente `"parque"` (`db.createCollection("parque")`).
  * **Slide 05:** **Paso 3 de la Guía:** Inserción de cinco (5) documentos con la estructura JSON creada en la EV03 (`db.parque.insertMany([...])` con placas, modelos, colores y propietarios).
  * **Slide 06:** **Paso 4 de la Guía:** Actualización de los datos del primer y último registro con `updateOne()` y el operador atómico `$set`.
  * **Slide 07:** **Paso 5 de la Guía:** Listar la colección completa (`db.parque.find()`), verificando en pantalla la existencia de los 5 documentos iniciales y sus modificaciones.
  * **Slide 08:** **Paso 6 de la Guía:** Borrado puntual del tercer documento de la colección parque (`db.parque.deleteOne({ placa: "..." })`).
  * **Slide 09:** **Paso 7 de la Guía:** Listar nuevamente la colección completa (`db.parque.find()`), demostrando en vivo que ahora restan cuatro (4) registros tras el borrado.
  * **Slide 10:** **Paso 8 de la Guía:** Sentencia que permite obtener un documento según su número de placa (`db.parque.findOne({ placa: "..." })`).
  * **Slide 11:** **Lineamientos Oficiales del Video:** Grabación de pantalla con audio nítido del aprendiz (OBS, Clipchamp, Loom), duración sugerida (4 a 8 min), opciones de envío en Zajuna (subida directa de archivo MP4 o enlace público en YouTube/Drive).
  * **Slide 12:** **Lista de Chequeo Final:** Verificación interactiva de los 8 requerimientos oficiales antes de enviar para obtener calificación Aprobada ('A') en **Zajuna LMS**.

### 🟢 Evidencia 5: Destrezas y conocimientos en el manejo de sentencias DDL y DML de SQL (`proyeccion-evidencia-05.html`)
* **Código Oficial:** `GA6-220501096-AA2-EV01` (32 Horas de Formación Técnica).
* **Taller Oficial de la Guía:** Problema - Trabaje con la tabla `"Libreta"`.
* **Producto a Entregar según la Guía:** **Documento técnico en formato PDF (Extensión Libre)** con portada, introducción, objetivo y desarrollo punto a punto.
* **14 Diapositivas Directas al Grano (100% en Español):**
  * **Slide 01 - 02:** Portada institucional y **Fundamentos Teóricos DDL vs DML** en SQL (definición de estructuras con auto-commit vs manipulación de registros y transacciones).
  * **Slide 03:** **Requerimientos Oficiales de la Guía:** Lectura textual de los 8 puntos del taller sobre la tabla `"libreta"` y lineamientos formales del documento PDF.
  * **Slide 04:** **Entorno de Trabajo:** Preparación de esquema en *MySQL Workbench* / consola CLI (`CREATE DATABASE agenda_adso; USE agenda_adso;`) y consejos para capturas nítidas con panel Output visible.
  * **Slide 05:** **Punto 1 del Taller (DDL):** Creación de la tabla `libreta` con campos `nombre varchar(20)`, `domicilio varchar(30)` y `telefono varchar(11)` explicando el ahorro de espacio en disco con `VARCHAR`.
  * **Slide 06:** **Puntos 2 y 3 del Taller (Metadatos):** Verificación de existencia con `SHOW TABLES;` e inspección detallada de columnas y tipos con `DESCRIBE libreta;`.
  * **Slide 07:** **Punto 4 del Taller (DML):** Inserción de los registros iniciales solicitados (Alberto Mores y Juan Torres) explicando comillas simples y correspondencia de columnas.
  * **Slide 08:** **Punto 5 del Taller (DML):** Consulta general con `SELECT * FROM libreta;` y visualización de la cuadrícula de resultados con las dos filas activas.
  * **Slide 09:** **Punto 6 del Taller (DML):** Actualización de datos insertados mediante `UPDATE` y **advertencia crítica sobre el uso indispensable de la cláusula WHERE** y el modo *Safe Updates* en MySQL.
  * **Slide 10:** **Punto 7 del Taller (DML):** Inserción en bloque de 5 contactos nuevos acumulando un histórico de 7 registros en la libreta.
  * **Slide 11:** **Punto 8 del Taller (Agregación):** Conteo de registros con `SELECT COUNT(*) AS total_contactos FROM libreta;` certificando exactamente 7 filas.
  * **Slide 12 - 13:** **Estructura Formal del Documento PDF:** Plantilla institucional (Portada, Introducción, Objetivo, Sentencias punto a punto con capturas de pantalla, Conclusiones) y buenas prácticas de recorte y formato.
  * **Slide 14:** **Lista de Chequeo Final:** Autoevaluación interactiva de los 8 puntos del taller antes de subir el PDF a **Zajuna LMS**.

### 🟢 Evidencia 6: Creación de la estructura de la BD y aplicación de restricciones (`proyeccion-evidencia-06.html`)
* **Código Oficial:** `GA6-220501096-AA2-EV02` (16 Horas de Formación Técnica).
* **Enfoque Obligatorio:** Software a desarrollar en el **Proyecto Formativo** del equipo de aprendices (Caso de negocio o empresa real).
* **Productos a Entregar según la Guía:** Archivo comprimido en formato **ZIP** que contiene:
  1. Archivo en **Word (.docx)** con el documento escrito formal (portada, introducción, objetivo, descripción estructural y restricciones).
  2. Archivos realizados en el programa **MySQL Workbench** con los diseños entidad-relación (modelo nativo `.mwb` y script DDL `.sql`).
* **14 Diapositivas Prácticas con Caso Real ("AgroTech Colombia S.A.S.")**:
  * **Slide 01 - 02:** Portada institucional y **Ficha Técnica Oficial** (instrumento `IE-GA6-220501096-AA2-EV02`, 16 horas, paquete ZIP requerido).
  * **Slide 03:** **El Reto:** Cómo conectar la base de datos con el software de negocio real de su proyecto (selección de 5 a 8 tablas, atributos atómicos y restricciones).
  * **Slide 04:** **Caso Práctico Modelo:** *AgroTech Colombia S.A.S.* (6 tablas de negocio: `roles`, `usuarios`, `categorias`, `productos`, `pedidos`, `detalle_pedidos`).
  * **Slide 05:** **El Software Oficial:** *MySQL Workbench 8.0 CE* (explicación de la herramienta visual EER Data Modeling frente al editor SQL y creación del modelo `.mwb`).
  * **Slide 06:** **Paso 1 en Workbench:** Creación de tablas en el lienzo EER y selección rigurosa de tipos de datos (`DECIMAL(12,2)`, `INT AUTO_INCREMENT`, `DATETIME`, `VARCHAR`).
  * **Slide 07:** **Paso 2 en Workbench:** Llaves primarias (`PK`) y banderas de columna (`NN`, `UQ`, `AI`, valores `DEFAULT`).
  * **Slide 08:** **Paso 3 en Workbench:** Trazado de relaciones y llaves foráneas (`FK`) con la herramienta *1:n Non-Identifying Relationship* y configuración de constraints.
  * **Slide 09:** **Paso 4 en Workbench:** Políticas de integridad referencial (`ON DELETE RESTRICT` para clientes/categorías vs `ON DELETE CASCADE` para detalles de pedidos).
  * **Slide 10:** **Paso 5 en Workbench:** Restricciones de dominio `CHECK` en MySQL 8+ (validación de reglas de negocio: `precio > 0`, `stock >= 0`, `cantidad > 0`).
  * **Slide 11:** **Paso 6 en Workbench:** *Forward Engineering* (`Ctrl + G`), compilación visual a DDL SQL y ejecución física exitosa en MySQL Server.
  * **Slide 12:** **Paso 7 en Workbench:** Pruebas de violación forzada de restricciones (demostración de códigos de error MySQL 1452 y 3819 para evidenciar integridad activa).
  * **Slide 13:** **Estructura Formal del Documento Word:** Portada, introducción, objetivos, contexto de negocio, diccionario de datos y matriz justificada de restricciones.
  * **Slide 14:** **Empaquetado en Formato ZIP y Checklist:** Verificación de los 3 archivos obligatorios dentro del `.zip`, nomenclatura oficial y espacio de envío en **Zajuna LMS**.

### 🟢 Evidencia 7: Script bases de datos del proyecto (`proyeccion-evidencia-07.html`)
* **Código Oficial:** `GA6-220501096-AA2-EV03` (16 Horas de Formación Técnica).
* **Enfoque Obligatorio:** Implementación del script físico completo del software del **Proyecto Formativo** con base en los diseños realizados en MySQL Workbench.
* **Productos a Entregar según la Guía:** Archivo comprimido en formato **ZIP** que contiene:
  1. Script maestro en **formato SQL (`.sql`)** ejecutable y autónomo (DDL estructural + seeders DML + consultas DQL).
  2. Archivo del modelo en **MySQL Workbench (`.mwb`)** como evidencia del diseño físico nativo.
  3. Archivo explicativo breve de instrucciones de instalación (**`LEAME.txt`**).
* **14 Diapositivas Prácticas con Script Maestro Idempotente ("AgroTech Colombia S.A.S.")**:
  * **Slide 01 - 02:** Portada institucional y **Ficha Técnica Oficial** (instrumento `IE-GA6-220501096-AA2-EV03`, 16 horas, paquete ZIP con archivos SQL).
  * **Slide 03:** **Anatomía del Script Profesional:** Concepto de idempotencia, directivas de sesión, borrado limpio, orden jerárquico y datos semilla.
  * **Slide 04:** **Caso Real:** *AgroTech Colombia S.A.S.* (Esquema físico `agrotech_db` con 6 tablas ordenadas: `roles`, `categorias`, `usuarios`, `productos`, `pedidos`, `detalle_pedidos`).
  * **Slide 05:** **¿En qué Programa lo Hacen?:** *MySQL Workbench* (Exportación DDL Forward Engineering + Consolidación en el Query Editor).
  * **Slide 06:** **Paso 1 del Script:** Encabezado con metadatos, `SET NAMES 'utf8mb4'`, `SET FOREIGN_KEY_CHECKS = 0`, `DROP DATABASE IF EXISTS` y `CREATE DATABASE`.
  * **Slide 07:** **Paso 2 del Script:** Bloque DDL de tablas maestras independientes (`roles` y `categorias`) con `ENGINE = InnoDB`.
  * **Slide 08:** **Paso 3 del Script:** Bloque DDL de tablas dependientes (`usuarios` y `productos`) con llaves foráneas `RESTRICT/CASCADE` y restricciones `CHECK (precio > 0, stock >= 0)`.
  * **Slide 09:** **Paso 4 del Script:** Bloque DDL de tablas transaccionales (`pedidos` y `detalle_pedidos`) con borrado en cascada (`ON DELETE CASCADE`) y cierre seguro con `SET FOREIGN_KEY_CHECKS = 1`.
  * **Slide 10:** **Paso 5 del Script:** Bloque DML Seeders (poblado de roles base, usuarios administradores y clientes de prueba).
  * **Slide 11:** **Paso 6 del Script:** Bloque DML de productos y compras facturadas reales con montos cuadrados matemáticamente.
  * **Slide 12:** **Paso 7 del Script:** Bloque DQL con consultas de prueba multitable (`INNER JOIN`) para certificar que el modelo cruza datos sin inconsistencias.
  * **Slide 13:** **Exportación y Prueba Cero Errores:** Métodos de exportación desde Workbench y verificación del log *Action Output* en verde.
  * **Slide 14:** **Empaquetado en Formato ZIP y Checklist:** Estructura de los 3 archivos dentro del `.zip`, nomenclatura oficial y espacio de entrega en **Zajuna LMS**.

### 🟢 Evidencia 8: Selección herramientas para prototipado (`proyeccion-evidencia-08.html`)
* **Código Oficial:** `GA6-220501096-AA3-EV01` (12 Horas de Formación Técnica • Actividad AA3 de 48 Horas).
* **Componentes Formativos Integrados:**
  1. *Arquitectura aplicaciones móviles nativas* (Android Kotlin / iOS Swift, rendimiento 60/120 FPS, acceso a hardware y patrón MVVM).
  2. *Herramientas para diseño y desarrollo móvil híbrido* (Single Codebase con Flutter, React Native e Ionic/Capacitor).
  3. *Desarrollo web con HTML, CSS y JavaScript* (Estructura semántica HTML5, estilos responsivos CSS3 Flexbox/Grid e interactividad DOM con JS).
* **4 Herramientas Vigentes de Prototipado Estudiadas con Enlaces:**
  1. **Figma** ([figma.com](https://www.figma.com)): Estándar de la industria para diseño UI/UX colaborativo, Auto Layout, sistemas de diseño y Dev Mode.
  2. **Canva** ([canva.com](https://www.canva.com)): Prototipado visual rápido, constructor de sitios web navegables, pizarras colaborativas y smartmockups 3D.
  3. **Penpot** ([penpot.app](https://penpot.app)): La alternativa Open Source líder basada en estándares web (SVG nativo, CSS Flexbox y CSS Grid nativo), autoalojable en servidores propios.
  4. **Framer** ([framer.com](https://www.framer.com)): Prototipado interactivo avanzado de diseño a producción impulsado por React y Framer Motion con microinteracciones de alta gama.
  * *Referencia complementaria:* **Balsamiq** ([balsamiq.com](https://balsamiq.com)) para wireframing rápido de baja fidelidad.
* **Producto a Entregar:** Archivo en **Word (.docx)** o comprimido en **ZIP** con documento formal estructurado con 4 apartados (1. Portada, 2. Introducción y Objetivos, 3. Cuadro Comparativo y Justificación, 4. Pantallazos de Exploración de las herramientas). *(Nota: El diseño de prototipos completos del proyecto formativo y los enlaces interactivos se evaluarán en la siguiente evidencia).*
* **13 Diapositivas Pedagógicas**:
  * **Slide 01 - 02:** Portada institucional y **Ficha Técnica Oficial** (instrumento `IE-GA6-220501096-AA3-EV01`, 48h de la AA3, entrega de documento).
  * **Slide 03:** **Componente Formativo 1:** Arquitectura de aplicaciones móviles nativas (Android Kotlin vs iOS Swift, SDKs, ciclo de vida y rendimiento sin puentes).
  * **Slide 04:** **Componente Formativo 2:** Herramientas para desarrollo móvil híbrido y multiplataforma (Flutter con Skia/Impeller, React Native con JSI e Ionic con WebViews).
  * **Slide 05:** **Componente Formativo 3:** Desarrollo web con HTML, CSS y JavaScript (tríada estructural, estilos responsivos con Flexbox/Grid e interactividad con el DOM).
  * **Slide 06:** **Panorama del Ecosistema de Prototipado:** Niveles de fidelidad (Baja, Media, Alta) y presentación de las 4 soluciones líderes del mercado 2026.
  * **Slide 07:** **Herramienta 1: Figma:** Explicación técnica a fondo, arquitectura WebAssembly/WebGL, Auto Layout, variantes, Dev Mode y enlace directo a [figma.com](https://www.figma.com).
  * **Slide 08:** **Herramienta 2: Canva:** Módulo de sitios web navegables, Smartmockups 3D de dispositivos, pizarras visuales de ideación y enlace directo a [canva.com](https://www.canva.com).
  * **Slide 09:** **Herramienta 3: Penpot:** La alternativa 100% Open Source, lienzo en SVG puro, CSS Flexbox y CSS Grid nativos, soberanía de datos y enlace a [penpot.app](https://penpot.app).
  * **Slide 10:** **Herramienta 4: Framer:** De diseño a código de producción, motor React y Framer Motion, microinteracciones avanzadas y enlace a [framer.com](https://www.framer.com).
  * **Slide 11:** **Matriz Comparativa y Selección Técnica:** Evaluación multicriterio y justificación de selección para el proyecto.
  * **Slide 12:** **Estructura del Documento Escrito en Word (.docx):** Los 4 puntos requeridos (Portada, Introducción/Objetivos, Cuadro Comparativo, Pantallazos de Herramientas) con nota aclaratoria de que prototipos y enlaces se desarrollan en la próxima evidencia.
  * **Slide 13:** **Lineamientos de Entrega y Checklist:** Estructura del documento, nomenclatura oficial y criterios de aprobación en **Zajuna LMS**.

### 🟢 Evidencias 9 y 10 · Sesión única AA3-EV02 + AA3-EV03: Login y Registro en Figma (`proyeccion-evidencia-09-10.html`)
* **Códigos oficiales:** `GA6-220501096-AA3-EV02` (desempeño: mockups de navegación) y `GA6-220501096-AA3-EV03` (producto: interfaz gráfica con colores, usabilidad, estilos y menús). Criterio común: *“Crea interfaces de usuario aplicando buenas prácticas de usabilidad y accesibilidad.”*
* **Caso de estudio ficticio:** *AromaSur Café S.A.S.* (Garzón, Huila), tostadora de café especial que vende al por mayor. Requerimientos RF01–RF04 y RNF01–RNF02 para Login y Registro.
* **24 diapositivas en 5 bloques:**
  * **Bloque 1 · Contexto (01–04):** qué pide cada evidencia según la guía, caso AromaSur y mapa de navegación móvil/web.
  * **Bloque 2 · Guía de estilos EV03 (05–07):** paleta con roles y contraste WCAG verificado, escala tipográfica (Poppins + Inter), espaciado de 8 px y 6 decisiones de usabilidad con ejemplos de qué hacer y qué evitar.
  * **Bloque 3 · Figma paso a paso (08–17):** simulación de la interfaz de Figma con marcadores numerados que coinciden con cada instrucción: archivo y páginas, zonas de la interfaz, estilos de color y texto, frames iPhone 16 / Desktop 1440 con *Layout guide*, componentes con *Auto layout* y variantes (botón y campo), Login y Registro móvil y vistas web con menú superior.
  * **Bloque 4 · Prototipo EV02 (18–21):** conexión con el *noodle* en la pestaña Prototype, *Interaction details* (On click → Navigate to → Smart animate, 300 ms), regreso, *Flow starting point*, Present y Share, y **demo interactiva** de Login ↔ Registro en móvil y web con zonas clicables.
  * **Bloque 5 · Entrega (22–24):** cómo adaptarlo al proyecto propio, equivalencias de menús de Figma en español, exportación (PNG 2x, .fig, enlaces), estructura de los dos ZIP y checklist final.
* **Material complementario:** la sesión anterior de la EV02 (caso *AgroTech Colombia S.A.S.*, 6 mockups) sigue disponible en `proyeccion-evidencia-09.html`.

### 🟢 Evidencia 11 · AA4-EV01: Fundamentos front-end con HTML, CSS y JS (`proyeccion-evidencia-11.html`)
* **Código oficial:** `GA6-220501096-AA4-EV01`. *“Elabore una página que enseñe un pequeño tutorial seleccionando un tema de su gusto. Establezca un título y emplee una lista ordenada para indicar los distintos conceptos que contiene el tutorial con enlaces a los temas propiamente dichos. Cada tema debe tener su título, imagen y la descripción del tema.”* Entrega: archivos HTML en carpeta comprimida (ZIP).
* **Página demo:** [`guias/guia-06/demos/aa4-ev01-cafe/`](guias/guia-06/demos/aa4-ev01-cafe/index.html). Es un tutorial de métodos de preparación de café de *AromaSur Café S.A.S.*, la misma empresa ficticia de las EV09–10. Está escrita en HTML, CSS y JS puro, **sin Tailwind**, porque la evidencia evalúa fundamentos. Incluye:
  * HTML semántico, un temario `<ol>` con anclas y 5 `<article>`, cada uno con título, imagen (`alt`, `width`/`height`, `lazy`) y descripción.
  * Acordeón `<details>`, tabla y formulario accesibles.
  * CSS mobile-first con variables, Flexbox, Grid y media queries.
  * Modo oscuro con contraste AA verificado.
  * JavaScript para el menú móvil, el tema con `localStorage` y la validación con `aria-live`.
* **26 diapositivas en 7 bloques.** Los fragmentos de código se extraen de los archivos reales de la demo, así que siempre coinciden con ellos.
  * **Bloque 1 · Contexto y arquitectura (01–04):** del requisito oficial a la etiqueta que lo cumple, las tres capas de la web y la estructura de carpetas con sus convenciones y herramientas.
  * **Bloque 2 · HTML semántico (05–10):** el `<head>` línea por línea, las regiones semánticas, la jerarquía de títulos y el enlace de salto, el temario con anclas, la anatomía de un tema, la tabla y el formulario.
  * **Bloque 3 · CSS (11–12):** la anatomía de una regla, la especificidad y el orden del archivo; las variables, el reset y el modelo de caja.
  * **Bloque 4 · Flexbox y Grid (13–19):** conceptos, **laboratorios interactivos** de Flexbox y Grid, uso de cada técnica en la demo y un **mapa clicable** que explica, sección por sección, si se usa Flex o Grid, para qué y por qué.
  * **Bloque 5 · Responsive (20–21):** mobile-first, breakpoints y unidades fluidas, más un **visor en vivo** de la demo en móvil, tablet y escritorio.
  * **Bloque 6 · JavaScript (22–24):** el patrón seleccionar → escuchar → reaccionar sobre el DOM, el menú móvil con `aria-expanded`, el modo oscuro y la validación accesible.
  * **Bloque 7 · Calidad y entrega (25–26):** WCAG (POUR), pruebas con teclado, Lighthouse y el validador W3C, la lista de chequeo y el comprimido en PowerShell.

### 🟢 Evidencias 12 y 13 · Sesión única AA4-EV02 + AA4-EV03: componentes y diseño front-end (`proyeccion-evidencia-12-13.html`)
* **Códigos oficiales:**
  * `GA6-220501096-AA4-EV02` (desempeño): documento de componentes con portada, introducción, objetivo y definición de los elementos HTML.
  * `GA6-220501096-AA4-EV03` (producto): diseño front-end en HTML, CSS y JS que aplica la usabilidad y el diseño de las evidencias anteriores.
  * Las dos se entregan en ZIP.
* **App demo:** [`guias/guia-06/demos/aa4-ev02-ev03-aromasur/`](guias/guia-06/demos/aa4-ev02-ev03-aromasur/index.html). Continúa el prototipo de Figma de *AromaSur Café S.A.S.* de las EV09–10.
  * **Pantallas:** Login (RF01), Registro (RF02, RF04), y Catálogo con búsqueda, filtros, pedido en `<dialog>` y tabla de pedidos (RF05–RF07).
  * **Guía de componentes:** una página viva que sirve de insumo para el documento de la EV02.
  * **CSS en capas:** `tokens.css` → `base.css` → `componentes.css` → `layouts.css`.
  * **JS compartido:** `AromaUI` para toasts, estado de carga y mostrar contraseña, y `Validacion` para la validación por atributos `data-msg-*`.
  * Funciona abriendo los archivos con doble clic, sin servidor.
* **26 diapositivas en 5 bloques.** Los fragmentos de código se extraen de la demo, así que siempre coinciden con ella.
  * **Bloque 1 · Contexto (01–04):** requisitos oficiales de las dos evidencias, ruta EV09 → EV13, requerimientos RF01–RF07 / RNF01–RNF03 y mapa de pantallas.
  * **Bloque 2 · EV02 Documento de componentes (05–12):**
    * Atomic Design.
    * Matriz componente × pantalla.
    * Ficha técnica de 8 campos (botón), anatomía y estados del campo de texto, y fichas resumidas.
    * Tabla de definición de elementos HTML.
    * Tokens y BEM.
    * Estructura del documento y entrega.
  * **Bloque 3 · EV03 Arquitectura y estilos (13–16):** estructura por capas, `tokens.css`, componente botón (equivalencias de Auto layout a CSS) y campo con validación reutilizable.
  * **Bloque 4 · EV03 Pantallas (17–22):**
    * Plantilla de autenticación (orden accesible con `order`).
    * Login con estado de carga.
    * Registro con `pattern`, `select` y Ley 1581.
    * Navegación adaptable (barra inferior y superior).
    * Catálogo con `<template>` y `textContent` (prevención de XSS).
    * Pedido con `<dialog>`, toast e `Intl.NumberFormat`.
  * **Bloque 5 · Calidad y entrega (23–26):** **visor en vivo** (4 pantallas × móvil/escritorio), trazabilidad de las decisiones de usabilidad, cómo adaptarlo al proyecto propio y entrega de los dos ZIP.

### 🟢 Guía 07 · Sesión general (`guias/guia-07/proyeccion.html`)
* 11 diapositivas generadas desde `catalogo.js`:
  * portada con los resultados de aprendizaje;
  * mapa de las 5 actividades con sus horas;
  * una diapositiva por actividad con sus evidencias y el material de formación;
  * stack tecnológico;
  * hilo conductor del proyecto versionado;
  * tabla de entregas y nomenclatura;
  * criterios de evaluación.

### 🟢 Guía 07 · AA1-EV01: Informe técnico de plan de trabajo (`guias/guia-07/proyeccion-evidencia-01.html`)
* **Código oficial:** `GA7-220501096-AA1-EV01` (conocimiento).
  * Pide un informe técnico con las herramientas y tecnologías de versionamiento, con portada, introducción, objetivo y selección de herramientas.
  * Entrega en PDF.
  * Criterio: *"Interpreta el informe de diseño para definir el plan de trabajo en la construcción del software."*
* **Caso:** AromaSur Café S.A.S. pasa del diseño (Guías 05–06) a la construcción.
* **21 diapositivas en 5 bloques:**
  * **Contexto:** requisitos oficiales, la cadena EV01 → EV05 de la AA1 y los módulos que se construirán.
  * **Control de versiones:** por qué versionar; sistemas local, centralizado y distribuido; las cuatro zonas de Git y el vocabulario básico.
  * **Selección:** GitHub, GitLab y Bitbucket; **matriz ponderada interactiva**; herramientas cliente; tabla de decisión justificada y aviso de secretos.
  * **Plan de trabajo:** GitHub Flow frente a Git Flow (diagramas), Conventional Commits y SemVer, monorepo con `.gitignore` y `.env.example`, stack por capa, etapas alineadas a AA1–AA5 y flujo diario en PowerShell.
  * **Informe y entrega:** estructura del informe, ejemplo de redacción, checklist, errores frecuentes y reto opcional.

### 🟢 Guía 07 · AA1-EV02: Estándares de codificación en JavaScript (`guias/guia-07/proyeccion-evidencia-02.html`)
* **Código oficial:** `GA7-220501096-AA1-EV02` (desempeño).
  * Pide un informe técnico con el estándar de codificación del software según la plataforma elegida (portada, introducción, objetivo, nombramiento de variables, declaración de clases, declaración de métodos, etc.).
  * Entrega en PDF. Instrumento: `IE-GA7-220501096-AA1-EV02`.
  * Criterio: *"Define estándares de codificación de acuerdo con las reglas de la plataforma de desarrollo seleccionada."*
* **Stack de AromaSur:** Bases de datos relacionales (MySQL / PostgreSQL), Node.js, Express y React (JavaScript ES Modules).
* **Demo de referencia:** [`guias/guia-07/demos/aa1-ev02-estandares/`](guias/guia-07/demos/aa1-ev02-estandares/README.md) con los módulos JavaScript ejecutables de AromaSur (modelo `estado-pedido.js`, `producto.js`, `pedido.js` y `app.js` ejecutables; capa HTTP de referencia `productos.routes.js` → `productos.controller.js` → `productos.repo.js`), `package.json` y `.editorconfig`.
* **21 diapositivas en 5 bloques:**
  * **Contexto y fundamentos:** requisitos oficiales, hilo conductor EV02 → AA5 y comparación visual sin estándar vs con estándar en JavaScript.
  * **Plataforma y convenciones:** guías oficiales del stack (Airbnb JavaScript, React Docs, Express Best Practices y SQL Style) y las 5 notaciones de nombres (`PascalCase`, `camelCase`, `UPPER_SNAKE_CASE`, `snake_case`, `kebab-case`).
  * **Nombramiento y declaración:** estructura de carpetas y archivos (`kebab-case.js` / `PascalCase.jsx`), variables `const`/`let` y constantes, **validador interactivo de identificadores JS/React/Express/SQL**, clases JS con campos privados (`#`), funciones y guard clauses, formato (2 espacios, `===`), JSDoc y manejo de errores.
  * **Ecosistema, auditoría y automatización:** convenciones de React, Express y BD relacional SQL; **auditoría interactiva antes y después (7 infracciones JS)**; `.editorconfig`, ESLint/Prettier y ejecución en PowerShell (`node src/app.js`); reglas de codificación segura.
  * **Informe y entrega:** estructura sección por sección, ejemplo de redacción, hoja resumen del estándar AromaSur, checklist, errores frecuentes y reto opcional.

### 🟢 Guía 07 · AA1-EV03: Identifica herramientas de versionamiento (`guias/guia-07/proyeccion-evidencia-03.html`)
* **Código oficial:** `GA7-220501096-AA1-EV03` (conocimiento).
  * Pide un informe técnico basado en el componente formativo *Integración continua* con tabla de diferencias y características entre Git local y Git remoto, y tabla descriptiva de comandos básicos de ambos ámbitos (portada, introducción y objetivo).
  * Entrega en PDF. Instrumento: `IE-GA7-220501096-AA1-EV03`.
  * Criterio: *"Selecciona y configura herramientas de versionamiento para el control de cambios en el código."*
* **18 diapositivas en 5 bloques:**
  * **Contexto y fundamentos:** requisitos oficiales, cadena EV01–EV05 de la AA1 e Integración Continua con versionamiento distribuido.
  * **Git local vs. Git remoto:** zonas locales (`.git/`), rol del repositorio remoto y `origin`, y tabla comparativa de diferencias y características (arquitectura, operación, colaboración y flujo).
  * **Comandos básicos paso a paso:** mapa visual de 4 zonas, comandos locales (ciclo diario y ramas), comandos remotos (`clone`, `remote`, `fetch`, `pull`, `push`), **simulador interactivo de 9 comandos sobre las 4 zonas** y **tabla maestra filtrable de 14 comandos**.
  * **Errores comunes y práctica:** 5 confusiones frecuentes entre local y remoto y **6 situaciones prácticas de AromaSur con solución desplegable**.
  * **Informe y entrega:** estructura del PDF, checklist, envío en Zajuna y reto opcional.

### 🟢 Guía 07 · AA1-EV04: Instalación y configuración de Git local y remoto (`guias/guia-07/proyeccion-evidencia-04.html`)
* **Código oficial:** `GA7-220501096-AA1-EV04` (desempeño).
  * Pide un documento de instalación paso a paso con pantallazos de las herramientas de versionamiento local y remota, basado en *Integración continua* (portada, introducción y objetivo).
  * Entrega en PDF. Instrumento: `IE-GA7-220501096-AA1-EV04`.
  * Criterio: *"Selecciona y configura herramientas de versionamiento para el control de cambios en el código."*
* **20 diapositivas en 5 bloques:**
  * **Contexto y requisitos previos:** requisitos oficiales, prerrequisitos en Windows 10/11 + PowerShell y mapa de 4 fases.
  * **Instalación de Git local:** descarga oficial (`git-scm.com` / `winget`), **asistente interactivo de las 6 pantallas clave de Git for Windows** y verificación (`git --version`, `where.exe git`).
  * **Configuración de Git local:** identidad global, rama `main`, editor VS Code y saltos de línea, **generador interactivo de comandos PowerShell (configuración global, remoto HTTPS y SSH Ed25519)** y primer commit local de prueba (`prueba-aromasur`).
  * **Configuración remota (GitHub):** cuenta verificada + 2FA, repositorio remoto vacío, autenticación segura (HTTPS + GCM vs. llave SSH Ed25519), prueba real de `git push -u origin main` e integración con VS Code y `.gitignore`.
  * **Errores, capturas y entrega:** diagnóstico de 6 errores frecuentes en Windows, **mapa de 10 pantallazos clave** (6 locales + 4 remotos sin exponer secretos), estructura del documento PDF, checklist y puente a la EV05 (`Programa-Git`).

---

## ⌨️ Atajos de Navegación en el Modo Proyección
| Atajo | Función |
|---|---|
| <kbd>Espacio</kbd> · <kbd>→</kbd> · <kbd>AvPág</kbd> | Siguiente diapositiva |
| <kbd>←</kbd> · <kbd>RePág</kbd> | Diapositiva anterior |
| <kbd>Inicio</kbd> · <kbd>Fin</kbd> | Primera / última diapositiva |
| <kbd>M</kbd> | Índice lateral (agrupado por bloques, con sesión anterior / siguiente) |
| <kbd>F</kbd> | Pantalla completa |
| <kbd>T</kbd> | Iniciar / pausar cronómetro (el menú ⌄ ofrece cuenta regresiva de 5–30 min) |
| <kbd>?</kbd> · <kbd>H</kbd> | Ayuda de atajos |
| <kbd>Esc</kbd> | Cerrar paneles |
| Deslizar ← → | Navegación en pantallas táctiles |

---

## 👨‍🏫 Información Institucional y Autoría
* **Entidad:** Servicio Nacional de Aprendizaje (SENA)
* **Regional:** Huila
* **Centro de Formación:** Centro Agroempresarial y Desarrollo Pecuario del Huila (CADPH)
* **Sede:** Garzón
* **Programa:** Tecnología en Análisis y Desarrollo de Software (ADSO Virtual - Ficha 228118)
* **Instructor del Área de Desarrollo de Software:** Ing. Hector David Toledo García
* **Plataforma Oficial de Calificación y Entrega:** [Zajuna LMS](https://zajuna.sena.edu.co)
