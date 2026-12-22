# Bienvenid@ al módulo de Programación (`0485`)

!!! info "Tu rol en AzaharTech"
    Acabas de incorporarte como desarrollador o desarrolladora júnior a **AzaharTech**, una factoría de software de Castellón de la Plana. Junto a **Laia Claramunt** (*tech lead*) y tus compañeros **Alba Torres** y **Pau Ferrer**, darás vida al código del producto que tu equipo construirá durante todo el curso.

    En **Programación** nos centramos en **qué hace el software**: pasar de la lógica algorítmica pura (**PSeInt**) a aplicaciones reales en **Java 21** con programación orientada a objetos, colecciones, interfaces gráficas, persistencia en ficheros y bases de datos.

---

## Cómo funciona el curso (2026–2027)

El módulo está coordinado sprint a sprint con **Entornos de Desarrollo (`0487`)** y **Proyecto Intermodular I (`0492p`)** para que construyas un único producto sin repetir trabajo entre asignaturas:

1. **Arranque y asignación (`09/09 – 11/09`):** tras las presentaciones, rellenarás un **formulario de preferencias**. Con tus respuestas, el profesor formará los **equipos de AzaharTech** y asignará a cada grupo su proyecto oficial de la **bolsa de proyectos**.
2. **Primer trimestre (`sprints 1–4`, `14/09 – 04/12`) — Trabajo individual:** trabajarás sobre el proyecto asignado a tu grupo, pero **todo el código será estrictamente individual** (`PSeInt → Java` hasta diseñar tus propias clases). Así garantizamos que dominas la base técnica antes de colaborar.
3. **Segundo trimestre (`sprints 5–8`, `07/01 – 16/04`) — Trabajo en equipo:** trabajarás en equipos de **3 o 4 miembros con roles definidos** (*Coordinador, Portavoz, Secretario* y *Responsable material* en equipos de 4). Todos los integrantes programan y entregan una parte técnica individual equitativa con revisión cruzada hasta alcanzar la versión `v1.0.0` y el **Demo Day**.
4. **Formación en empresa (`29/04 – 04/06`):** consolidarás la persistencia corporativa en bases de datos orientadas a objetos y relacionales directamente en entorno laboral.

```mermaid
flowchart LR
    F0["09–11/09<br/>Preferencias y<br/>asignación"] --> T1["Sprints 1–4 (Individual)<br/>PSeInt → API Java →<br/>Control → Clases"]
    T1 --> C1["07–18/12<br/>Consolidación y<br/>1.ª evaluación"]
    C1 --> T2["Sprints 5–8 (En equipo)<br/>Colecciones → Polimorfismo →<br/>Swing → Ficheros"]
    T2 --> C2["19–28/04<br/>Consolidación, Demo Day<br/>y 2.ª evaluación"]
    C2 --> FE["29/04–04/06<br/>Empresa (FE)<br/>OODB + BBDD relacionales"]
```

---

## Hoja de ruta de Programación

| Periodo | Fechas | Unidad y foco técnico | Modalidad | RA y peso |
| :--- | :--- | :--- | :--- | :--- |
| **Sprint 1** | `14/09 – 02/10` | **UD 1.** Algorítmica pura con **PSeInt** | Individual | **RA1** (`8 %`) |
| **Sprint 2** | `05/10 – 23/10` | **UD 2.** PSeInt y transición a la **API estándar de Java** | Individual | **RA2** (`8 %`) |
| **Sprint 3** | `26/10 – 13/11` | **UD 3.** Cierre de PSeInt y **control de flujo, excepciones y aserciones** en Java | Individual | **RA3** (`10 %`) |
| **Sprint 4** | `16/11 – 04/12` | **UD 4.** **100 % Java:** diseño de clases propias y encapsulación | Individual | **RA4** (`14 %`) |
| **Consolidación T1** | `07/12 – 18/12` | Repaso integrador y examen de la 1.ª evaluación (`14–18/12`) | Individual | *RA1–RA4 (`40 %`)* |
| **Sprint 5** | `07/01 – 29/01` | **UD 5.** Matrices, colecciones (`List`, `Set`, `Map`), genéricos, regex y *streams* | En equipo | **RA6** (`14 %`) |
| **Sprint 6** | `01/02 – 19/02` | **UD 6.** Herencia, clases abstractas, interfaces, polimorfismo, pruebas y documentación | En equipo | **RA7** (`14 %`) |
| **Sprint 7** | `22/02 – 19/03` | **UD 7.** Interfaces gráficas de usuario con **Swing** y eventos | En equipo | **RA5-I** (`6 %`) |
| **Sprint 8** | `22/03 – 16/04` | **UD 8.** Persistencia en ficheros, flujos, serialización y XML/JSON | En equipo | **RA5-II** (`6 %`) |
| **Consolidación T2** | `19/04 – 28/04` | Repaso y examen de la 2.ª evaluación (`26–28/04`) previo a empresa | En equipo / Ind. | *RA5–RA7 (`40 %`)* |
| **Formación en empresa** | `29/04 – 04/06` | Bases de datos orientadas a objetos (`28 h`) y relacionales (`27 h`) | Empresa (FE) | **RA8** (`8 %`) · **RA9** (`12 %`) |

---

## Criterios de calificación

!!! warning "Reglas de evaluación que debes tener claras desde el día 1"
    * **Instrumentos por unidad:** `80 %` prueba de evaluación al final de cada trimestre y `20 %` tareas y actividades entregadas en el aula virtual.
    * **Nota mínima para mediar:** es obligatorio obtener al menos un **5** en cada instrumento para calcular la media ponderada; si algún instrumento queda por debajo de 5, la calificación de la unidad será `mín(media ponderada, 4)`.
    * **Superación de RA:** cada RA se califica de 0 a 10 y se considera superado con una nota igual o superior a **5**.
    * **Oportunidades:** evaluación continua, **prueba final global** única e indivisible antes de la convocatoria ordinaria (exige ≥ 5 en todos los RA) y **convocatoria extraordinaria** (`30/06 – 02/07`) mediante plan de recuperación individualizado.

---

## Bolsa de proyectos

A continuación se muestran las seis áreas tecnológicas y los doce proyectos entre los que indicarás tus preferencias en el formulario inicial:

=== "Ciberseguridad"
    1. **Simulador de *phishing*:** juego interactivo de detección de mensajes fraudulentos; clasificación por tipología (*email*, SMS, red social) con pistas contextuales, gestión de usuarios y sesiones, estadísticas de aciertos e historial de partidas.
    2. **Bóveda de contraseñas:** gestor de credenciales con evaluación de fortaleza mediante políticas de seguridad (básica, estricta, corporativa); control de caducidad, filtrado de cuentas guardadas y persistencia del almacén seguro.

=== "Python y automatización"
    3. **Calculadora paso a paso:** evaluador de expresiones matemáticas con desglose paso a paso; tokenización, precedencia y cálculo con operadores polimórficos, visor del proceso de resolución e histórico de cálculos.
    4. **Generador de datos de prueba:** herramienta de síntesis de conjuntos de datos (*datasets*) a partir de plantillas; campos polimórficos (texto, número, fecha, correo), generación de lotes aleatorios y exportación a ficheros CSV.

=== "Videojuegos y realidad virtual"
    5. **Aventura conversacional:** motor de narrativa interactiva ramificada con toma de decisiones; gestión de escenas, inventario del jugador, interacción con personajes (aliado, enemigo, neutral) y guardado de partida.
    6. **Simulador de físicas 2D:** entorno de simulación cinemática con detección de colisiones y rebotes; escenario visual con múltiples bolas simultáneas de comportamiento polimórfico (normal, pesada, rebote especial) y exportación de estadísticas.

=== "Contenedores"
    7. **Reparto de contenedores en nodos:** planificador de asignación de carga en clúster según capacidad de CPU y memoria; gestión de nodos especializados (alta memoria, alta CPU), interfaz gráfica con barras de ocupación y persistencia de repartos.
    8. **Catálogo de servicios y generador de configuración:** asistente paso a paso (*wizard*) para parametrizar servicios (web, BD, *worker*); generación polimórfica de ficheros de configuración, catálogo de servicios e historial de despliegues.

=== "IA y big data"
    9. **Motor de recomendación:** sistema basado en afinidad entre gustos y catálogos de ítems (película, música, libro); cálculo de puntuaciones por etiquetas, gestión de perfiles y persistencia de valoraciones.
    10. **Analizador de reseñas:** analizador de sentimiento léxico sobre comentarios; procesamiento de palabras clave mediante diccionarios específicos por tipo de producto, estadísticas agregadas y persistencia del catálogo.

=== "Nube"
    11. **Cotizador *cloud*:** presupuestador interactivo de infraestructura en la nube; cálculo polimórfico de costes por tipo de recurso (cómputo, almacenamiento, red), visor para comparar presupuestos y persistencia de ofertas.
    12. **Panel de monitorización:** panel visual (*dashboard*) para métricas y telemetría de sistemas; simulación de sensores (CPU, memoria, red), series temporales, detección de umbrales con alertas e histórico persistido de incidencias.

---

## Evolución de los proyectos sprint a sprint

| Proyecto | S1 · RA1 (PSeInt) | S2 · RA2 (PSeInt + API Java) | S3 · RA3 (control, excepciones y `assert`) | S4 · RA4 (clases Java) | S5 · RA6 (colecciones) | S6 · RA7 (polimorfismo) | S7 · RA5-I (Swing) | S8 · RA5-II (ficheros) | Empresa (RA8–RA9) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Simulador de *phishing*** | Clasificar 1 mensaje fijo (sí/no) | `Random` para elegir mensaje; `String` (`contains`, `toLowerCase`) y `Scanner` para respuesta | Menú que recorre varios mensajes, cuenta aciertos, valida entradas con `try-catch` y comprueba estado con `assert` | Clases `Mensaje`, `Usuario`, `Sesion` | Lista de mensajes y estadísticas de aciertos | Tipos de mensaje (`Email`, `SMS`, `RedSocial`) con pistas distintas | GUI con mensaje y botones sí/no | Historial de partidas en fichero | BD de mensajes, usuarios y resultados |
| **2. Bóveda de contraseñas** | Evaluar longitud de 1 contraseña | `String` (`length`, `matches`) para validar formato; `LocalDate` para caducidad | Menú interactivo y bucles de comprobación de reglas (mayúsculas, dígitos, símbolos) y `assert` | Clases `Credencial`, `PoliticaSeguridad` | Lista de credenciales guardadas y filtrado | Políticas (`Basica`, `Estricta`, `Corporativa`) | GUI para añadir y consultar credenciales | Bóveda persistida en fichero | BD de credenciales y políticas |
| **3. Calculadora paso a paso** | Evaluar suma o resta simple | `StringBuilder`, `Integer`/`Double` (`parseInt`, `parseDouble`) y `Math` | Bucles para tokenizar, control de precedencia, división por cero y `assert` | Clases `Expresion`, `Token`, `Operador` | Lista de pasos de resolución (histórico) | Operadores con cálculo polimórfico | GUI tipo calculadora con visor de pasos | Histórico de cálculos en fichero | BD de histórico de expresiones |
| **4. Generador de datos de prueba** | Generar 1 dato aleatorio fijo | `Random` para valores, `LocalDate` para fechas y `String.format` | Bucle para generar N registros, control de parámetros inválidos y `assert` | Clases `Plantilla`, `Campo`, `Registro` | Colección de plantillas y lotes generados | Campos (`Texto`, `Numero`, `Fecha`, `Email`) polimórficos | GUI para diseñar la plantilla | Exportación de lotes a CSV | BD de plantillas y lotes |
| **5. Aventura conversacional** | Texto inicial y 1 decisión | `Scanner` para decisiones, `Random` para eventos y `String` para comparar | Ramificación de la historia con condicionales, bucles de partida, errores y `assert` | Clases `Personaje`, `Escena`, `Objeto` | Inventario del jugador y lista de escenas | Personajes (`Aliado`, `Enemigo`, `Neutral`) | GUI con relato y botones de decisión | Guardar y cargar partida en fichero | BD de partidas y escenas |
| **6. Simulador de físicas 2D** | Mover 1 bola con posición y velocidad | `Math` (`sqrt`, `pow`) para colisión y `Random` para velocidad inicial | Bucle de simulación con rebotes en bordes, validación de parámetros y `assert` | Clases `Bola`, `Escenario` | Colección de bolas simultáneas | Tipos de bola (`Normal`, `Pesada`, `ReboteEspecial`) | GUI que dibuja el movimiento | Exportar estadísticas a fichero | BD de simulaciones |
| **7. Reparto de contenedores** | Comprobar si 1 contenedor cabe en 1 nodo | `Math` para calcular capacidad restante y `Random` para generar carga | Bucle de reparto con reglas simples, control de desbordamiento y `assert` | Clases `Contenedor`, `Nodo`, `Cluster` | Listas de contenedores/nodos y reparto | Nodos (`AltaMemoria`, `AltaCPU`) | GUI con barras de ocupación | Configuraciones de reparto en fichero | BD de clústeres y nodos |
| **8. Catálogo de servicios** | Pedir datos de 1 servicio | `StringBuilder` para la config y `LocalDateTime` para marca temporal | Asistente paso a paso con bucles, validación de puertos/rutas y `assert` | Clases `Servicio`, `Configuracion` | Catálogo de servicios e historial | Servicios (`Web`, `BD`, `Worker`) polimórficos | GUI tipo asistente (*wizard*) | Exportar fichero de configuración | BD de catálogo y despliegues |
| **9. Motor de recomendación** | Mostrar 1 recomendación fija | `Random` para gustos iniciales y `Math` para puntuación de afinidad | Bucle comparando gustos frente al catálogo, control de vacíos y `assert` | Clases `Item`, `Usuario`, `Etiqueta` | Catálogo, gustos y cálculo de afinidad | Ítems (`Pelicula`, `Musica`, `Libro`) | GUI para marcar gustos y ver resultados | Catálogo y perfiles en fichero | BD de ítems y valoraciones |
| **10. Analizador de reseñas** | Contar palabras +/- en 1 texto | `String` (`split`, `contains`, `toLowerCase`) sobre una reseña | Bucle que analiza múltiples reseñas, controla textos vacíos y usa `assert` | Clases `Producto`, `Resena`, `Autor` | Reseñas por producto y estadísticas | Productos con diccionario específico | GUI para introducir reseñas | Catálogo y reseñas en fichero | BD de productos y reseñas |
| **11. Cotizador *cloud*** | Coste de 1 recurso fijo | `Math`, `Double` y `String.format` para calcular e imprimir importes | Menú de selección de recursos, bucles de presupuesto, validación y `assert` | Clases `Recurso`, `Presupuesto` | Recursos por presupuesto y lista de ofertas | Recursos (`Computo`, `Almacenamiento`, `Red`) | GUI para montar un presupuesto | Presupuestos persistidos y comparación | BD de presupuestos y clientes |
| **12. Panel de monitorización** | Mostrar 1 valor aleatorio de CPU | `Random` para simular sensores y `LocalDateTime` para marcas de tiempo | Serie temporal en bucle con detección de umbrales, alertas y `assert` | Clases `Sensor`, `Metrica`, `Alerta` | Histórico de métricas y lista de alertas | Sensores (`CPU`, `Memoria`, `Red`) | GUI tipo *dashboard* con gráficos | Histórico persistido en fichero | BD de métricas y alertas |