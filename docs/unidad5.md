# Sprint 5. Aplicación de estructuras de almacenamiento

## Semana 13. Arranque en equipo y arrays unidimensionales en memoria

A partir de este sprint, el desarrollo deja de ser individual: cada aula opera organizada en **equipos de consultoría** con roles definidos, tablero Kanban, estimación en *Story Points* y ramas compartidas en GitHub. Ya no existen katas ni tareas opcionales «extra»; todo el trabajo se reparte de forma equitativa dentro del *Sprint Backlog* del equipo.

---

### Día 48 - 2 sesiones

---

#### 1. Caso guía en AzaharTech

Son las 15:00 h del **jueves 7 de enero de 2027**. Tras el parón navideño, el equipo de **AzaharTech** en Castellón de la Plana inaugura el **Sprint 5 («Fuerza de equipo»)** constituyéndose formalmente como escuadra de desarrollo colaborativo. Sobre la mesa tienen la versión **`v0.4.0`** del sistema de control de accesos del **IES El Caminàs**, cerrada y etiquetada al final del Sprint 4.

**Laia Claramunt** abre el código de `ControlAccesoQR` (`v0.4.0`) y plantea el problema que les ha trasladado el equipo directivo del instituto para este primer día de regreso a las aulas:

> *«En la versión `v0.4.0` logramos encapsular `Fichaje` con sus constructores, visibilidad `private`, getters y métodos propios. Pero mirad lo que sigue ocurriendo en el orquestador: para recordar qué ha pasado en la jornada, solo tenemos dos referencias sueltas (`ultimoFichaje` y `penultimoFichaje`).*
>
> *Si en conserjería necesitan consultar **los últimos 20 accesos de la mañana**, buscar **si un DNI concreto ha fichado hoy** o contar **cuántos accesos se han denegado en la sesión**, dos variables aisladas no sirven. Y declarar `fichaje1`, `fichaje2`, ..., `fichaje50` es inviable.*
>
> *Hoy damos el paso al almacenamiento estructurado con **arrays unidimensionales (`[]`)**: crearemos un contenedor de tamaño fijo en el Heap (`Fichaje[]`), controlaremos su ocupación mediante un contador lógico y aplicaremos búsquedas y recorridos seguros respetando el principio SESE y las guardias contra `null`».*

**Alba Torres** y **Pau Ferrer** anotan además la nueva regla de trabajo en el tablero Kanban del equipo:

> *«A partir de hoy trabajamos en paralelo mediante ramas `feature/...`. Cada integrante asume exactamente **3 Story Points (SP)** de carga técnica equivalente para evitar cuellos de botella en la integración».*

---

#### 2. Fundamento teórico: arrays unidimensionales en Java y memoria RAM

Un **array** (arreglo o vector) es una estructura de datos **homogénea** (todos sus elementos comparten el mismo tipo), **indexada** (posiciones numeradas desde `0` hasta `length - 1`) y de **tamaño fijo** una vez instanciada en memoria.

##### A. Arrays de primitivos frente a arrays de referencias (`Stack` vs `Heap`)

En Java, **todo array es un objeto** alojado en el *Heap*, incluso si almacena tipos primitivos:

* **Array de primitivos (`double[] temperaturas = new double[5];`):** El bloque contiguo en el *Heap* guarda directamente los 5 valores numéricos (inicializados a `0.0` por defecto).
* **Array de referencias (`Fichaje[] historial = new Fichaje[50];`):** El bloque en el *Heap* **no contiene objetos `Fichaje` completos**, sino **50 huecos para referencias**, todos inicializados a **`null`** hasta que asignemos instancias creadas con `new Fichaje(...)`.

```mermaid
flowchart LR
    subgraph Stack["PILA (Stack)"]
        direction TB
        Ref["Fichaje[] historial"]
        Count["int totalRegistrados = 2"]
    end

    subgraph HeapArray["HEAP · Objeto Array (Fichaje[50])"]
        direction TB
        Idx0["[0]"]
        Idx1["[1]"]
        Idx2["[2] → null"]
        IdxN["[3..49] → null"]
    end

    subgraph HeapObj["HEAP · Instancias Fichaje (v0.4.0)"]
        direction TB
        F1["<b>Fichaje @1a4f</b><br/>id = 1043<br/>dni = 12345678Z"]
        F2["<b>Fichaje @3b9c</b><br/>id = 1044<br/>dni = 87654321X"]
    end

    Ref --> HeapArray
    Idx0 --> F1
    Idx1 --> F2
```

##### B. Creación, inicialización y atributo `.length`

Existen dos formas habituales de crear un array unidimensional:

1. **Reserva vacía con tamaño fijo (cuando los datos llegan en ejecución):**
   ```java
   final int CAPACIDAD_HISTORIAL = 50;
   Fichaje[] historial = new Fichaje[CAPACIDAD_HISTORIAL];
   ```
2. **Inicialización literal directa (cuando conocemos los valores de antemano):**
   ```java
   String[] nombresTornos = {"Vestíbulo Central", "Puerta Norte Ciclos", "Puerta Sur Talleres"};
   ```

Para consultar su capacidad física total se lee el **atributo** `.length` (**sin paréntesis**, a diferencia del método `.length()` de `String`). Los índices válidos van siempre de `0` a `array.length - 1`; intentar acceder fuera de ese rango lanza **`ArrayIndexOutOfBoundsException`**.

##### C. Tamaño físico frente a tamaño lógico y recorridos seguros (`for` y `for-each`)

Cuando reservamos `new Fichaje[50]` y solo han entrado 2 personas, el array está **parcialmente lleno**: su tamaño físico (`historial.length`) es `50`, pero su tamaño lógico (`totalRegistrados`) es `2`.

```mermaid
flowchart TD
    Insertar{"¿totalRegistrados < historial.length?"}
    Insertar -- true --> Guardar["historial[totalRegistrados] = nuevoFichaje;<br/>totalRegistrados++;"]
    Insertar -- false --> Lleno["Capacidad agotada: rechazar inserción<br/>(evita ArrayIndexOutOfBoundsException)"]
```

Esto obliga a aplicar dos reglas de oro al recorrer el array:

1. **Bucle `for` clásico (acotado al tamaño lógico):**
   ```java
   for (int i = 0; i < totalRegistrados; i++) {
       System.out.println((i + 1) + ". " + historial[i].describir());
   }
   ```
2. **Bucle `for-each` (recorre todas las celdas físicas, requiere guardia contra `null`):**
   ```java
   for (Fichaje f : historial) {
       if (f != null) {
           System.out.println(f.describir());
       }
   }
   ```
3. **Búsquedas bajo el principio SESE:** Al buscar un elemento en el array no usamos `break` ni `return` en mitad del bucle; controlamos la parada en la propia cabecera con una condición compuesta:
   ```java
   Fichaje encontrado = null;
   for (int i = 0; i < totalRegistrados && encontrado == null; i++) {
       if (historial[i].getDni().equalsIgnoreCase(dniBuscado)) {
           encontrado = historial[i];
       }
   }
   ```

---

#### 3. Evolución del caso guía de `v0.4.0` a `v0.4.1`

Partiendo de la base **`v0.4.0`** (donde `Fichaje` ya está encapsulado con sus atributos `private`, constructores sobrecargados, getters y `describir()`), evolucionamos `ControlAccesoQR` a **`v0.4.1`** sustituyendo las dos referencias aisladas por un historial en array de objetos y reemplazando el antiguo `switch` de nombres de tornos por un array constante de cadenas.

##### A. Comparativa de cambios respecto a `v0.4.0` (`diff`)

```diff
  // =========================================================================
  // ARCHIVO: ControlAccesoQR.java (v0.4.0 -> v0.4.1)
  // =========================================================================
+ final static int CAPACIDAD_HISTORIAL = 50;
+ final static String[] NOMBRES_TORNOS = {
+     "Vestíbulo Central", "Puerta Norte Ciclos", "Puerta Sur Talleres"
+ };

+ // Nuevos métodos modulares SESE para operar sobre Fichaje[]
+ public static int registrarEnHistorial(Fichaje[] historial, int totalActual, Fichaje nuevo) { ... }
+ public static void mostrarHistorial(Fichaje[] historial, int totalActual) { ... }
+ public static Fichaje buscarPorDni(Fichaje[] historial, int totalActual, String dniBuscado) { ... }
+ public static int contarDenegados(Fichaje[] historial) { ... }

  // En main():
- Fichaje ultimoFichaje = null;
- Fichaje penultimoFichaje = null;
+ Fichaje[] historialFichajes = new Fichaje[CAPACIDAD_HISTORIAL];
+ int totalEnHistorial = 0;

  case 1:
- penultimoFichaje = ultimoFichaje;
- ultimoFichaje = nuevoFichaje;
+ totalEnHistorial = registrarEnHistorial(historialFichajes, totalEnHistorial, nuevoFichaje);

  case 3:
- // Solo imprimía ultimoFichaje y penultimoFichaje
+ mostrarHistorial(historialFichajes, totalEnHistorial);
+ // Nuevo submenú / consulta rápida por DNI sobre el array historialFichajes
```

##### B. Foco en la novedad: operaciones SESE sobre `Fichaje[]` y `String[]`

Observa cómo cada operación sobre el array respeta los límites de capacidad, protege frente a `null` y mantiene una única entrada y una única salida (SESE):

```java
// 1. Inserción segura en array parcialmente lleno
public static int registrarEnHistorial(Fichaje[] historial, int totalActual, Fichaje nuevo) {
    int nuevoTotal = totalActual;
    if (nuevo != null && totalActual < historial.length) {
        historial[totalActual] = nuevo;
        nuevoTotal++;
    } else if (totalActual >= historial.length) {
        System.err.println(">> [AVISO]: Historial completo (" + historial.length + " plazas). Registro no almacenado.");
    }
    return nuevoTotal;
}

// 2. Recorrido indexado limitado al tamaño lógico (sin nulos)
public static void mostrarHistorial(Fichaje[] historial, int totalActual) {
    if (totalActual == 0) {
        System.out.println("HISTORIAL DE SESIÓN: (sin registros almacenados)");
    } else {
        System.out.println("--- HISTORIAL DE FICHAJES (" + totalActual + "/" + historial.length + ") ---");
        for (int i = 0; i < totalActual; i++) {
            System.out.printf(" [%02d] %s%n", (i + 1), historial[i].describir());
        }
    }
}

// 3. Recorrido completo con for-each y guardia obligatoria != null
public static int contarDenegadosEnHistorial(Fichaje[] historial) {
    int denegados = 0;
    for (Fichaje f : historial) {
        if (f != null && !f.isAutorizado()) {
            denegados++;
        }
    }
    return denegados;
}

// 4. Búsqueda lineal SESE por DNI sin break ni return prematuro
public static Fichaje buscarUltimoPorDni(Fichaje[] historial, int totalActual, String dniBuscado) {
    Fichaje resultado = null;
    if (dniBuscado != null) {
        // Recorremos desde el más reciente al más antiguo para hallar el último tránsito
        for (int i = totalActual - 1; i >= 0 && resultado == null; i--) {
            if (historial[i] != null && historial[i].getDni().equalsIgnoreCase(dniBuscado.trim())) {
                resultado = historial[i];
            }
        }
    }
    return resultado;
}
```

Y en el diagnóstico perimetral (Opción 4), el array inicializado `NOMBRES_TORNOS` sustituye al bloque `switch`:

```java
for (int i = 0; i < NOMBRES_TORNOS.length && !alarmaSabotajeDetectada; i++) {
    int torno = i + 1;
    System.out.printf("%-21s | ", NOMBRES_TORNOS[i]);
    // ... bucle interno de canales ...
}
```

##### C. Código fuente integrado de los bloques actualizados (`ControlAccesoQR v0.4.1`)

> **Nota de integración sobre `v0.4.0`:** Se mantiene intacta la clase encapsulada `Fichaje` de la versión `v0.4.0` (con sus constructores, getters `getDni()`, `isAutorizado()` y método `describir()`). En `ControlAccesoQR.java` se actualiza la gestión de memoria y el panel de operaciones añadiendo la consulta del historial y búsqueda por DNI.

```java
/**
 * SISTEMA DE CONTROL DE ASISTENCIA POR CÓDIGO QR
 * Cliente: IES El Caminàs (Castellón de la Plana)
 * Consultora: AzaharTech Software Consulting
 *
 * Versión 0.4.1 (Sprint 5 · Semana 13 · Día 48):
 * Evoluciona desde v0.4.0 incorporando arrays unidimensionales:
 * - Sustituye las 2 referencias aisladas por Fichaje[] con contador lógico.
 * - Añade inserción acotada, listado completo, conteo con for-each y búsqueda SESE por DNI.
 * - Reemplaza el mapeo estático de tornos mediante String[] NOMBRES_TORNOS.
 *
 * @author Equipo AzaharTech (Laia Claramunt, Alba Torres, Pau Ferrer)
 * @version 0.4.1 (Enero 2027)
 * @since JDK 21 LTS
 */
import java.util.Scanner;
import java.util.Random;
import java.time.LocalDate;

public class ControlAccesoQR {

    final static String NOMBRE_CENTRO = "IES El Caminàs (Castellón)";
    final static String PREFIJO_CENTRO = "CAMINAS";
    final static int BASE_TOKEN_SEGURIDAD = 1000;
    final static int RANGO_TOKEN_SEGURIDAD = 9000;
    final static double TEMP_CORPORAL_MAX_FIEBRE = 37.5;
    final static double TEMP_CORPORAL_MIN_FALLO = 35.0;
    final static int LONGITUD_DNI_ESTANDAR = 9;

    // [NUEVO v0.4.1] Configuración de arrays unidimensionales
    final static int CAPACIDAD_HISTORIAL = 50;
    final static int CANALES_POR_TORNO = 4;
    final static String[] NOMBRES_TORNOS = {
        "Vestíbulo Central", "Puerta Norte Ciclos", "Puerta Sur Talleres"
    };

    // -------------------------------------------------------------------------
    // MÉTODOS DE GESTIÓN SOBRE EL ARRAY Fichaje[] (SESE + GUARDIA null)
    // -------------------------------------------------------------------------

    public static int registrarEnHistorial(Fichaje[] historial, int totalActual, Fichaje nuevo) {
        int nuevoTotal = totalActual;
        if (nuevo != null && totalActual < historial.length) {
            historial[totalActual] = nuevo;
            nuevoTotal++;
        } else if (totalActual >= historial.length) {
            System.err.println(">> [AVISO]: Historial completo (" + historial.length + " plazas).");
        }
        return nuevoTotal;
    }

    public static void mostrarHistorial(Fichaje[] historial, int totalActual) {
        if (totalActual == 0) {
            System.out.println("HISTORIAL DE SESIÓN: (sin registros almacenados)");
        } else {
            System.out.println("--- HISTORIAL DE FICHAJES (" + totalActual + "/" + historial.length + ") ---");
            for (int i = 0; i < totalActual; i++) {
                System.out.printf(" [%02d] %s%n", (i + 1), historial[i].describir());
            }
        }
    }

    public static int contarDenegadosEnHistorial(Fichaje[] historial) {
        int denegados = 0;
        for (Fichaje f : historial) {
            if (f != null && !f.isAutorizado()) {
                denegados++;
            }
        }
        return denegados;
    }

    public static Fichaje buscarUltimoPorDni(Fichaje[] historial, int totalActual, String dniBuscado) {
        Fichaje resultado = null;
        if (dniBuscado != null) {
            for (int i = totalActual - 1; i >= 0 && resultado == null; i--) {
                if (historial[i] != null && historial[i].getDni().equalsIgnoreCase(dniBuscado.trim())) {
                    resultado = historial[i];
                }
            }
        }
        return resultado;
    }

    public static boolean esTemperaturaCorporalSegura(double temperatura) {
        return (temperatura >= TEMP_CORPORAL_MIN_FALLO && temperatura <= TEMP_CORPORAL_MAX_FIEBRE);
    }

    public static boolean esDocumentoValido(String dni) {
        return (dni != null && dni.length() == LONGITUD_DNI_ESTANDAR);
    }

    public static boolean esPerfilAutorizado(char perfil) {
        return (perfil == 'E' || perfil == 'D' || perfil == 'V' || perfil == 'A');
    }

    public static String construirTokenQR(String prefijo, String dni, int terminalId, int codigoSec, int idFichaje) {
        return prefijo + "-" + dni + "-T" + terminalId + "-SEC#" + codigoSec + "-REG" + idFichaje;
    }

    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);
        Random generadorVestibulo = new Random();
        LocalDate fechaActual = LocalDate.now();

        int personasEnCentro = 1190;
        int aforoDisponible = 10;
        int idUltimoFichaje = 1042;

        // [NUEVO v0.4.1] Sustitución de ultimoFichaje/penultimoFichaje por array + contador lógico
        Fichaje[] historialFichajes = new Fichaje[CAPACIDAD_HISTORIAL];
        int totalEnHistorial = 0;

        boolean sesionActiva = true;

        System.out.println("======================================================================");
        System.out.println(" AZAHARTECH · CONTROL INTEGRAL DE ACCESOS - IES EL CAMINÀS");
        System.out.println(" Versión 0.4.1 (Sprint 5: Historial en array Fichaje[])");
        System.out.println(" Fecha de sesión: " + fechaActual);
        System.out.println("======================================================================");

        do {
            System.out.println("\n----------------------------------------------------------------------");
            System.out.println(" PANEL DE OPERACIONES DEL TORNO");
            System.out.println("----------------------------------------------------------------------");
            System.out.println(" [1] Registrar tránsito individual (almacena en historial)");
            System.out.println(" [2] Consultar historial completo y resumen de denegados");
            System.out.println(" [3] Buscar último fichaje por DNI en el historial");
            System.out.println(" [4] Diagnóstico perimetral estructurado SESE (array de tornos)");
            System.out.println(" [5] Cerrar jornada y apagar terminal");
            System.out.print("Seleccione una operación (1-5): ");

            int opcionMenu;
            try {
                opcionMenu = Integer.parseInt(teclado.nextLine().trim());
            } catch (NumberFormatException e) {
                opcionMenu = -1;
            }

            switch (opcionMenu) {
                case 1:
                    System.out.print("Sentido del tránsito (E = Entrada, S = Salida): ");
                    String lineaSentido = teclado.nextLine().trim().toUpperCase();
                    char sentidoTransito = lineaSentido.isEmpty() ? 'E' : lineaSentido.charAt(0);

                    System.out.print("Nombre completo: ");
                    String nombreLimpio = teclado.nextLine().trim().toUpperCase();
                    if (nombreLimpio.isEmpty()) {
                        nombreLimpio = "N/D";
                    }

                    Fichaje nuevoFichaje;
                    if (sentidoTransito == 'S') {
                        if (personasEnCentro > 0) {
                            personasEnCentro--;
                            aforoDisponible++;
                            idUltimoFichaje++;
                            nuevoFichaje = new Fichaje(idUltimoFichaje, nombreLimpio, 'S', true, "Salida registrada");
                        } else {
                            nuevoFichaje = new Fichaje(idUltimoFichaje, nombreLimpio, 'S', false, "Recinto vacío");
                        }
                    } else {
                        int terminalId = 0;
                        double temp = 0.0;
                        String dni = "N/D";
                        char perfil = '?';
                        boolean formatoOk = true;
                        String motivo = "";

                        try {
                            System.out.print("ID Terminal: ");
                            terminalId = Integer.parseInt(teclado.nextLine().trim());
                            System.out.print("Temperatura (ºC): ");
                            temp = Double.parseDouble(teclado.nextLine().trim());
                            System.out.print("DNI: ");
                            dni = teclado.nextLine().trim().toUpperCase();
                            System.out.print("Perfil (E/D/V/A): ");
                            String lp = teclado.nextLine().trim();
                            perfil = lp.isEmpty() ? '?' : Character.toUpperCase(lp.charAt(0));
                        } catch (NumberFormatException e) {
                            formatoOk = false;
                            motivo = "Error de formato numérico.";
                        }

                        boolean autorizado;
                        if (!formatoOk) {
                            autorizado = false;
                        } else if (!esTemperaturaCorporalSegura(temp)) {
                            autorizado = false;
                            motivo = "Temperatura anómala.";
                        } else if (aforoDisponible <= 0) {
                            autorizado = false;
                            motivo = "Aforo completo.";
                        } else if (!esDocumentoValido(dni)) {
                            autorizado = false;
                            motivo = "DNI no reglamentario.";
                        } else if (!esPerfilAutorizado(perfil)) {
                            autorizado = false;
                            motivo = "Perfil no catalogado.";
                        } else {
                            autorizado = true;
                            personasEnCentro++;
                            aforoDisponible--;
                            idUltimoFichaje++;
                            motivo = "Acceso concedido";
                        }

                        int cod = BASE_TOKEN_SEGURIDAD + generadorVestibulo.nextInt(RANGO_TOKEN_SEGURIDAD);
                        String token = construirTokenQR(PREFIJO_CENTRO, dni, terminalId, cod, idUltimoFichaje);
                        nuevoFichaje = new Fichaje(idUltimoFichaje, dni, nombreLimpio, perfil, 'E', temp, autorizado, motivo, token);
                    }

                    totalEnHistorial = registrarEnHistorial(historialFichajes, totalEnHistorial, nuevoFichaje);
                    System.out.println(">> Registrado: " + nuevoFichaje.describir());
                    break;

                case 2:
                    mostrarHistorial(historialFichajes, totalEnHistorial);
                    System.out.println("Denegados almacenados en historial: " + contarDenegadosEnHistorial(historialFichajes));
                    break;

                case 3:
                    System.out.print("Introduzca DNI a localizar: ");
                    String dniBuscado = teclado.nextLine().trim();
                    Fichaje hallado = buscarUltimoPorDni(historialFichajes, totalEnHistorial, dniBuscado);
                    if (hallado != null) {
                        System.out.println(">> Último registro encontrado: " + hallado.describir());
                    } else {
                        System.out.println(">> Sin coincidencias en el historial para el DNI indicado.");
                    }
                    break;

                case 4:
                    boolean alarma = false;
                    for (int i = 0; i < NOMBRES_TORNOS.length && !alarma; i++) {
                        System.out.printf("%-21s | ", NOMBRES_TORNOS[i]);
                        for (int canal = 1; canal <= CANALES_POR_TORNO && !alarma; canal++) {
                            if (i == 1 && canal == 2) {
                                System.out.print("[REVISIÓN] ");
                            } else {
                                System.out.printf("[C%d: OK] ", canal);
                            }
                        }
                        System.out.println();
                    }
                    break;

                case 5:
                    sesionActiva = false;
                    break;

                default:
                    System.err.println(">> Opción no válida.");
                    break;
            }
        } while (sesionActiva);

        teclado.close();
    }
}
```

---

#### 4. Segunda sesión: trabajo en equipo y reparto equitativo del Sprint Backlog

En esta segunda sesión comienza la ejecución grupal de **RA6** sobre la base **`v0.4.0`** de cada proyecto. El trabajo se organiza bajo las siguientes reglas obligatorias:

1. **Sin tareas individuales ni opcionales:** desaparecen las katas y no hay tareas «extra». Todo el código forma parte de la entrega del equipo.
2. **Carga equitativa por integrante (`3 Story Points` / miembro):** cada miembro asume una tarea de **3 SP** con alcance, dificultad y volumen equivalente, implementada en su propia rama `feature/<rol>-arrays` y fusionada tras revisión.
3. **Criterios de aceptación comunes (Definition of Done):**
    * Uso de arrays unidimensionales con control de capacidad (`< array.length`) y guardia `!= null`.
    * Bucles conformes al principio SESE (sin `break` ni `return` prematuro).
    * Autoformateo (`Ctrl + Alt + L`), Javadoc en los nuevos métodos y *commit* convencional.

##### Cuadro de asignación de aulas, equipos y Story Points (Día 48)

| División | Equipo | Proyecto asignado | Miembros | Carga por miembro | Total equipo |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **Aula Y** | Equipo 01 | Aventura conversacional | 4 | 3 SP | 12 SP |
| **Aula Y** | Equipo 02 | Motor de recomendación | 3 | 3 SP | 9 SP |
| **Aula Y** | Equipo 03 | Cotizador cloud | 3 | 3 SP | 9 SP |
| **Aula Y** | Equipo 04 | Bóveda de contraseñas | 3 | 3 SP | 9 SP |
| **Aula L** | Equipo 01 | Cotizador cloud | 3 | 3 SP | 9 SP |
| **Aula L** | Equipo 02 | Aventura conversacional | 4 | 3 SP | 12 SP |
| **Aula L** | Equipo 03 | Motor de recomendación | 4 | 3 SP | 12 SP |
| **Aula L** | Equipo 04 | Simulador de físicas 2D | 3 | 3 SP | 9 SP |

---

##### Desglose equitativo de tareas por proyecto (3 SP por integrante)

###### 1. Aventura conversacional *(Aula Y · Equipo 01 [4 miembros] / Aula L · Equipo 02 [4 miembros] — 12 SP)*
* **Coordinador/a (3 SP):** Implementa en `Personaje` (o gestor del jugador) el array de inventario `Objeto[] inventario = new Objeto[CAPACIDAD_MOCHILA]` junto con su contador lógico y el método `recogerObjeto(Objeto obj)` con control de espacio libre; revisa los *Pull Requests* del equipo.
* **Portavoz (3 SP):** Implementa en la clase principal el array del mapa `Escena[] escenas = new Escena[MAX_ESCENAS]` con su contador lógico y los métodos `registrarEscena(Escena e)` y `obtenerEscena(int indice)` validando límites de índice.
* **Secretario/a (3 SP):** Implementa los recorridos con `for-each` y guardia `!= null` para mostrar el inventario (`mostrarInventario()`) y contar los objetos de un tipo concreto (`contarObjetosPorTipo(...)`), además de actualizar el Kanban y los mensajes de *commit*.
* **Responsable de material (3 SP):** Implementa la búsqueda lineal SESE de un objeto en el inventario por nombre (`buscarObjetoPorNombre(String nombre)`) y verifica la compilación conjunta, pruebas de consola y formato (`Ctrl + Alt + L`) de la rama integrada.

###### 2. Motor de recomendación *(Aula Y · Equipo 02 [3 miembros — 9 SP] / Aula L · Equipo 03 [4 miembros — 12 SP])*
* **Coordinador/a (3 SP):** Implementa el array del catálogo `Item[] catalogo = new Item[MAX_ITEMS]` con su contador lógico y el método `agregarItem(Item nuevo)` protegiendo frente a desbordamiento; coordina las fusiones en GitHub.
* **Portavoz (3 SP):** Implementa el filtrado por categoría sobre `catalogo` mediante `for-each` y guardia `!= null` (`mostrarPorCategoria(...)`), integrando la opción de consulta en el menú de consola.
* **Secretario/a (3 SP):** Implementa el array de preferencias del usuario (`String[] gustosUsuario` o `Etiqueta[] preferencias`) y el método SESE de cálculo de coincidencias básicas entre los gustos del perfil y un `Item`, documentando los acuerdos en el repositorio.
* **Responsable de material (3 SP · *solo Aula L · Equipo 03, 4.º miembro*):** Implementa los métodos de agregación estadística sobre el catálogo (`calcularValoracionMedia()` y `obtenerItemMejorValorado()`) con protección para catálogo vacío y audita las pruebas finales de integración.

###### 3. Cotizador cloud *(Aula Y · Equipo 03 [3 miembros] / Aula L · Equipo 01 [3 miembros] — 9 SP)*
* **Coordinador/a (3 SP):** Evoluciona `Presupuesto` incorporando el array `Recurso[] recursos = new Recurso[MAX_RECURSOS]` con su contador lógico y el método `agregarRecurso(Recurso r)` con comprobación de capacidad; gestiona la integración en `main`.
* **Portavoz (3 SP):** Implementa en `Presupuesto` el recorrido con `for-each` y guardia `!= null` para sumar el importe total (`calcularCosteTotal()`) y generar el desglose formateado de líneas (`listarRecursos()`).
* **Secretario/a (3 SP):** Implementa en el orquestador el array de ofertas `Presupuesto[] presupuestos = new Presupuesto[MAX_PRESUPUESTOS]`, el registro de nuevos presupuestos y la búsqueda SESE por identificador o cliente (`buscarPresupuesto(...)`), redactando el registro de cambios del día.

###### 4. Bóveda de contraseñas *(Aula Y · Equipo 04 [3 miembros] — 9 SP)*
* **Coordinador/a (3 SP):** Implementa el array almacén `Credencial[] boveda = new Credencial[MAX_CREDENCIALES]` con su contador lógico y el método `guardarCredencial(Credencial c)` con control de capacidad; coordina el Kanban y la fusión de ramas.
* **Portavoz (3 SP):** Implementa con `for-each` y guardia `!= null` el listado seguro con claves enmascaradas (`listarCredenciales()`) y el filtrado de credenciales próximas a caducar (`filtrarProximasACaducar(int diasLimite)`).
* **Secretario/a (3 SP):** Implementa la búsqueda lineal SESE por servicio (`buscarPorServicio(String servicio)`) y el conteo de credenciales que superan la política estricta, además de documentar las pruebas y los *commits* del equipo.

###### 5. Simulador de físicas 2D *(Aula L · Equipo 04 [3 miembros] — 9 SP)*
* **Coordinador/a (3 SP):** Evoluciona `Escenario` incorporando el array `Bola[] bolas = new Bola[MAX_BOLAS]` con su contador lógico y el método `agregarBola(Bola b)` validando el límite del escenario; revisa e integra los *Pull Requests*.
* **Portavoz (3 SP):** Implementa el bucle indexado sobre `0 .. numBolas - 1` para avanzar la simulación simultánea de todos los cuerpos (`simularPaso(double dt)`) mostrando sus nuevas coordenadas en consola.
* **Secretario/a (3 SP):** Implementa mediante `for-each` y guardia `!= null` los métodos de telemetría del escenario (`calcularRapidezMedia()` y `contarBolasActivas()`), además de documentar la ejecución y la nomenclatura de *commits* en el repositorio.

### Día 49 - 2 sesiones

---

#### 1. Caso guía en AzaharTech

Son las 15:00 h del **viernes 8 de enero de 2027**. El equipo de **AzaharTech** cierra la Semana 13 en el centro de Castellón revisando los resultados de la primera jornada con **`ControlAccesoQR v0.4.1`**. Aunque el historial en array (`Fichaje[]`) ya permite registrar múltiples tránsitos y localizar el último fichaje de un DNI, las pruebas reales en conserjería han destapado tres limitaciones críticas que requieren pasar de la versión **`v0.4.1`** a la **`v0.4.2`**:

1. **Huecos `null` al anular registros:** Al intentar borrar un fichaje de prueba situado en mitad del array asignando simplemente `historial[pos] = null`, quedan «agujeros» en medio de la secuencia lógica y los bucles `for (int i = 0; i < totalEnHistorial; i++)` lanzan **`NullPointerException`**.
2. **Saturación del límite fijo (`CAPACIDAD_HISTORIAL = 50`):** Durante una jornada de puertas abiertas el array se llena y los nuevos accesos se pierden. Necesitan una estrategia controlada para ampliar capacidad en caliente con `Arrays.copyOf`.
3. **Diagnóstico perimetral simulado:** En la Opción 4 del menú (`v0.4.1`), la incidencia del torno 2, canal 2 seguía «cableada» con un `if (i == 1 && canal == 2)` dentro del bucle, sin persistir en memoria. Se requiere una **matriz bidimensional (`boolean[][]`)** real donde el personal técnico pueda registrar averías y consultar el estado exacto de cada canal de cada torno.

**Pau Ferrer** toma el rotulador en la pizarra mientras **Laia Claramunt** y **Alba Torres** preparan sus ramas `feature/...`:

> *«Hoy completamos el bloque de arrays antes de dar el salto a las colecciones dinámicas la semana que viene. Por un lado, aprenderemos a **eliminar desplazando elementos a la izquierda (compactación)** y a **redimensionar copiando con `Arrays.copyOf`** —lo que además os hará entender por qué existen estructuras como `ArrayList`—. Por otro lado, modelaremos cuadrículas reales en memoria mediante **arrays bidimensionales (`[][]`)».*

---

#### 2. Fundamento teórico: compactación, redimensionado y arrays bidimensionales (`[][]`)

##### A. Eliminación con compactación (desplazamiento a la izquierda)

En un array unidimensional parcialmente lleno de tamaño lógico `total`, los datos válidos deben permanecer **contiguos** entre los índices `0` y `total - 1`. Si queremos eliminar el elemento en la posición `indiceEliminar` (`0 <= indiceEliminar < total`):

1. **Desplazamos hacia la izquierda** todos los elementos posteriores (`j = indiceEliminar` hasta `total - 2`): `array[j] = array[j + 1]`.
2. **Anulamos la última posición ocupada** (`array[total - 1] = null`) para no dejar una referencia duplicada («fantasma») en memoria que impida al recolector de basura (*Garbage Collector*) liberar el objeto.
3. **Decrementamos** el contador lógico (`total--`).

```mermaid
flowchart LR
    subgraph Antes["Antes de anular índice 1 (total = 4)"]
        direction LR
        A0["[0] F1"] --- A1["[1] F2 (X)"] --- A2["[2] F3"] --- A3["[3] F4"] --- A4["[4] null"]
    end

    subgraph Despues["Tras compactar izquierda y limpiar (total = 3)"]
        direction LR
        B0["[0] F1"] --- B1["[1] F3 ⬅"] --- B2["[2] F4 ⬅"] --- B3["[3] null"] --- B4["[4] null"]
    end

    Antes -->|"bucle j = 1..2 + null en [3]"| Despues
```

```java
// Eliminación SESE con compactación y limpieza de referencia sobrante
if (indiceEliminar >= 0 && indiceEliminar < totalActual) {
    for (int j = indiceEliminar; j < totalActual - 1; j++) {
        historial[j] = historial[j + 1];
    }
    historial[totalActual - 1] = null;
    totalActual--;
}
```

##### B. Ampliación de capacidad con `java.util.Arrays.copyOf`

Un array creado con `new Fichaje[50]` **no puede crecer ni encoger**. Para ampliarlo cuando `totalActual == array.length`, Java obliga a:
1. Reservar un nuevo bloque más grande en el *Heap*.
2. Copiar las referencias existentes.
3. Reasignar la variable del *Stack* al nuevo bloque.

La clase estándar **`java.util.Arrays`** encapsula este proceso con **`Arrays.copyOf(original, nuevoTamano)`**:

```java
import java.util.Arrays;

if (totalEnHistorial == historialFichajes.length) {
    historialFichajes = Arrays.copyOf(historialFichajes, historialFichajes.length * 2);
}
```

> **Conexión con la semana 14:** Redimensionar copiando todo el array y desplazar elementos manualmente en cada borrado tiene coste proporcional al número de elementos. Ese esfuerzo manual es precisamente el problema que resolverá `ArrayList` en las próximas sesiones.

##### C. Arrays bidimensionales (matrices `tipo[][]`)

En Java, un array bidimensional no es un bloque plano único, sino **un array de referencias a otros arrays unidimensionales** en el *Heap*.

```java
final int NUM_TORNOS = 3;
final int CANALES_POR_TORNO = 4;
boolean[][] estadoCanales = new boolean[NUM_TORNOS][CANALES_POR_TORNO];
```

```mermaid
flowchart LR
    subgraph Stack["PILA (Stack)"]
        Ref["boolean[][] estadoCanales"]
    end

    subgraph HeapFilas["HEAP · Array externo (filas: length = 3)"]
        direction TB
        F0["[0]"]
        F1["[1]"]
        F2["[2]"]
    end

    subgraph HeapCols["HEAP · Arrays internos (columnas: length = 4)"]
        direction TB
        C0["[true, true, true, true]"]
        C1["[true, false, true, true]"]
        C2["[true, true, true, true]"]
    end

    Ref --> HeapFilas
    F0 --> C0
    F1 --> C1
    F2 --> C2
```

* **Número de filas:** `estadoCanales.length` (en el ejemplo, `3`).
* **Número de columnas de la fila `i`:** `estadoCanales[i].length` (en el ejemplo, `4`).
* **Acceso a una celda:** `estadoCanales[fila][columna]`.
* **Recorrido anidado SESE:**
  ```java
  for (int fila = 0; fila < estadoCanales.length; fila++) {
      for (int col = 0; col < estadoCanales[fila].length; col++) {
          // Acceso seguro a estadoCanales[fila][col]
      }
  }
  ```

---

#### 3. Evolución del caso guía de `v0.4.1` a `v0.4.2`

Partiendo de **`v0.4.1`**, actualizamos `ControlAccesoQR` a **`v0.4.2`** incorporando compactación en el borrado, ampliación automática mediante `Arrays.copyOf` y una matriz real `boolean[][]` para los sensores perimetrales.

##### A. Comparativa de cambios respecto a `v0.4.1` (`diff`)

```diff
  // =========================================================================
  // ARCHIVO: ControlAccesoQR.java (v0.4.1 -> v0.4.2)
  // =========================================================================
+ import java.util.Arrays;

- // En v0.4.1: capacidad fija sin expansión ni borrado
+ // [NUEVO v0.4.2] Expansión automática con Arrays.copyOf y borrado con compactación
+ public static Fichaje[] ampliarSiLleno(Fichaje[] historial, int totalActual) { ... }
+ public static int anularFichajeEnPosicion(Fichaje[] historial, int totalActual, int indice) { ... }

+ // [NUEVO v0.4.2] Gestión de matriz bidimensional real boolean[][] estadoCanales
+ public static boolean[][] inicializarMatrizTornos(int filas, int columnas) { ... }
+ public static boolean actualizarCanalTorno(boolean[][] matriz, int tornoIdx, int canalIdx, boolean operativo) { ... }
+ public static void mostrarDiagnosticoMatriz(String[] nombresTornos, boolean[][] estadoCanales) { ... }

  // En main():
+ boolean[][] estadoCanales = inicializarMatrizTornos(NOMBRES_TORNOS.length, CANALES_POR_TORNO);
+ estadoCanales[1][1] = false; // Incidencia inicial registrada en matriz real (Torno 2, Canal 2)
```

##### B. Foco en la novedad: compactación, `Arrays.copyOf` y matriz `boolean[][]`

```java
// 1. Expansión controlada cuando el array alcanza su capacidad física
public static Fichaje[] ampliarSiLleno(Fichaje[] historial, int totalActual) {
    Fichaje[] resultado = historial;
    if (totalActual >= historial.length) {
        int nuevaCapacidad = historial.length * 2;
        resultado = Arrays.copyOf(historial, nuevaCapacidad);
        System.out.println(">> [SISTEMA]: Historial ampliado dinámicamente a " + nuevaCapacidad + " plazas.");
    }
    return resultado;
}

// 2. Anulación en posición exacta mediante compactación a la izquierda + limpieza null
public static int anularFichajeEnPosicion(Fichaje[] historial, int totalActual, int indiceEliminar) {
    int nuevoTotal = totalActual;
    if (indiceEliminar >= 0 && indiceEliminar < totalActual) {
        for (int j = indiceEliminar; j < totalActual - 1; j++) {
            historial[j] = historial[j + 1];
        }
        historial[totalActual - 1] = null;
        nuevoTotal--;
    } else {
        System.err.println(">> [ERROR]: Índice fuera de rango válido (1-" + totalActual + ").");
    }
    return nuevoTotal;
}

// 3. Inicialización y recorrido de matriz bidimensional boolean[][]
public static boolean[][] inicializarMatrizTornos(int numTornos, int canalesPorTorno) {
    boolean[][] matriz = new boolean[numTornos][canalesPorTorno];
    for (int i = 0; i < matriz.length; i++) {
        for (int j = 0; j < matriz[i].length; j++) {
            matriz[i][j] = true; // Todos los canales operativos al arranque
        }
    }
    return matriz;
}
```

##### C. Código fuente integrado (`ControlAccesoQR.java · v0.4.2`)

> **Nota de integración:** Mantiene sin cambios la clase encapsulada `Fichaje` de `v0.4.0`. El código siguiente integra todas las operaciones de `v0.4.1` más las novedades de `v0.4.2`.

```java
/**
 * SISTEMA DE CONTROL DE ASISTENCIA POR CÓDIGO QR
 * Cliente: IES El Caminàs (Castellón de la Plana)
 * Consultora: AzaharTech Software Consulting
 *
 * Versión 0.4.2 (Sprint 5 · Semana 13 · Día 49):
 * Evoluciona desde v0.4.1 incorporando:
 * - Ampliación de capacidad con java.util.Arrays.copyOf.
 * - Anulación de registros con compactación (desplazamiento a la izquierda) y limpieza null.
 * - Matriz bidimensional real boolean[][] para monitorizar y modificar canales de los tornos.
 *
 * @author Equipo AzaharTech (Laia Claramunt, Alba Torres, Pau Ferrer)
 * @version 0.4.2 (Enero 2027)
 * @since JDK 21 LTS
 */
import java.util.Arrays;
import java.util.Scanner;
import java.util.Random;
import java.time.LocalDate;

public class ControlAccesoQR {

    final static String NOMBRE_CENTRO = "IES El Caminàs (Castellón)";
    final static String PREFIJO_CENTRO = "CAMINAS";
    final static int BASE_TOKEN_SEGURIDAD = 1000;
    final static int RANGO_TOKEN_SEGURIDAD = 9000;
    final static double TEMP_CORPORAL_MAX_FIEBRE = 37.5;
    final static double TEMP_CORPORAL_MIN_FALLO = 35.0;
    final static int LONGITUD_DNI_ESTANDAR = 9;

    final static int CAPACIDAD_INICIAL_HISTORIAL = 50;
    final static int CANALES_POR_TORNO = 4;
    final static String[] NOMBRES_TORNOS = {
        "Vestíbulo Central", "Puerta Norte Ciclos", "Puerta Sur Talleres"
    };

    // -------------------------------------------------------------------------
    // GESTIÓN DE ARRAY 1D (INSERCIÓN, EXPANSIÓN, COMPACTACIÓN Y CONSULTA SESE)
    // -------------------------------------------------------------------------

    public static Fichaje[] ampliarSiLleno(Fichaje[] historial, int totalActual) {
        Fichaje[] resultado = historial;
        if (totalActual >= historial.length) {
            int nuevaCapacidad = historial.length * 2;
            resultado = Arrays.copyOf(historial, nuevaCapacidad);
            System.out.println(">> [SISTEMA]: Historial ampliado de " + historial.length + " a " + nuevaCapacidad + " plazas.");
        }
        return resultado;
    }

    public static int registrarEnHistorial(Fichaje[] historial, int totalActual, Fichaje nuevo) {
        int nuevoTotal = totalActual;
        if (nuevo != null && totalActual < historial.length) {
            historial[totalActual] = nuevo;
            nuevoTotal++;
        }
        return nuevoTotal;
    }

    public static int anularFichajeEnPosicion(Fichaje[] historial, int totalActual, int indiceEliminar) {
        int nuevoTotal = totalActual;
        if (indiceEliminar >= 0 && indiceEliminar < totalActual) {
            for (int j = indiceEliminar; j < totalActual - 1; j++) {
                historial[j] = historial[j + 1];
            }
            historial[totalActual - 1] = null;
            nuevoTotal--;
        } else {
            System.err.println(">> [ERROR]: Posición fuera de rango válido.");
        }
        return nuevoTotal;
    }

    public static void mostrarHistorial(Fichaje[] historial, int totalActual) {
        if (totalActual == 0) {
            System.out.println("HISTORIAL DE SESIÓN: (sin registros almacenados)");
        } else {
            System.out.println("--- HISTORIAL DE FICHAJES (" + totalActual + "/" + historial.length + ") ---");
            for (int i = 0; i < totalActual; i++) {
                System.out.printf(" [%02d] %s%n", (i + 1), historial[i].describir());
            }
        }
    }

    public static int contarDenegadosEnHistorial(Fichaje[] historial) {
        int denegados = 0;
        for (Fichaje f : historial) {
            if (f != null && !f.isAutorizado()) {
                denegados++;
            }
        }
        return denegados;
    }

    public static Fichaje buscarUltimoPorDni(Fichaje[] historial, int totalActual, String dniBuscado) {
        Fichaje resultado = null;
        if (dniBuscado != null) {
            for (int i = totalActual - 1; i >= 0 && resultado == null; i--) {
                if (historial[i] != null && historial[i].getDni().equalsIgnoreCase(dniBuscado.trim())) {
                    resultado = historial[i];
                }
            }
        }
        return resultado;
    }

    // -------------------------------------------------------------------------
    // GESTIÓN DE MATRIZ 2D (boolean[][] estadoCanales)
    // -------------------------------------------------------------------------

    public static boolean[][] inicializarMatrizTornos(int numTornos, int canalesPorTorno) {
        boolean[][] matriz = new boolean[numTornos][canalesPorTorno];
        for (int i = 0; i < matriz.length; i++) {
            for (int j = 0; j < matriz[i].length; j++) {
                matriz[i][j] = true;
            }
        }
        return matriz;
    }

    public static boolean actualizarCanalTorno(boolean[][] matriz, int tornoIdx, int canalIdx, boolean operativo) {
        boolean actualizado = false;
        if (tornoIdx >= 0 && tornoIdx < matriz.length) {
            if (canalIdx >= 0 && canalIdx < matriz[tornoIdx].length) {
                matriz[tornoIdx][canalIdx] = operativo;
                actualizado = true;
            }
        }
        return actualizado;
    }

    public static void mostrarDiagnosticoMatriz(String[] nombresTornos, boolean[][] estadoCanales) {
        int incidencias = 0;
        System.out.println("\n--- MATRIZ DE ESTADO PERIMETRAL (TORNOS x CANALES) ---");
        for (int i = 0; i < estadoCanales.length; i++) {
            System.out.printf(" [%d] %-21s | ", (i + 1), nombresTornos[i]);
            for (int j = 0; j < estadoCanales[i].length; j++) {
                if (estadoCanales[i][j]) {
                    System.out.printf("[C%d: OK]       ", (j + 1));
                } else {
                    System.out.printf("[C%d: REVISIÓN] ", (j + 1));
                    incidencias++;
                }
            }
            System.out.println();
        }
        System.out.println("Total de canales en revisión: " + incidencias);
    }

    // -------------------------------------------------------------------------
    // REGLAS DE VALIDACIÓN (v0.4.0)
    // -------------------------------------------------------------------------

    public static boolean esTemperaturaCorporalSegura(double temperatura) {
        return (temperatura >= TEMP_CORPORAL_MIN_FALLO && temperatura <= TEMP_CORPORAL_MAX_FIEBRE);
    }

    public static boolean esDocumentoValido(String dni) {
        return (dni != null && dni.length() == LONGITUD_DNI_ESTANDAR);
    }

    public static boolean esPerfilAutorizado(char perfil) {
        return (perfil == 'E' || perfil == 'D' || perfil == 'V' || perfil == 'A');
    }

    public static String construirTokenQR(String prefijo, String dni, int terminalId, int codigoSec, int idFichaje) {
        return prefijo + "-" + dni + "-T" + terminalId + "-SEC#" + codigoSec + "-REG" + idFichaje;
    }

    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);
        Random generadorVestibulo = new Random();
        LocalDate fechaActual = LocalDate.now();

        int personasEnCentro = 1190;
        int aforoDisponible = 10;
        int idUltimoFichaje = 1042;

        Fichaje[] historialFichajes = new Fichaje[CAPACIDAD_INICIAL_HISTORIAL];
        int totalEnHistorial = 0;

        boolean[][] estadoCanales = inicializarMatrizTornos(NOMBRES_TORNOS.length, CANALES_POR_TORNO);
        actualizarCanalTorno(estadoCanales, 1, 1, false); // Incidencia inicial: Torno 2, Canal 2

        boolean sesionActiva = true;

        System.out.println("======================================================================");
        System.out.println(" AZAHARTECH · CONTROL INTEGRAL DE ACCESOS - IES EL CAMINÀS");
        System.out.println(" Versión 0.4.2 (Sprint 5: Compactación, copyOf y Matriz 2D)");
        System.out.println(" Fecha de sesión: " + fechaActual);
        System.out.println("======================================================================");

        do {
            System.out.println("\n----------------------------------------------------------------------");
            System.out.println(" PANEL DE OPERACIONES DEL TORNO");
            System.out.println("----------------------------------------------------------------------");
            System.out.println(" [1] Registrar tránsito individual (con auto-ampliación de array)");
            System.out.println(" [2] Consultar historial completo y resumen de denegados");
            System.out.println(" [3] Buscar último fichaje por DNI");
            System.out.println(" [4] Anular registro del historial por posición (compactación)");
            System.out.println(" [5] Diagnóstico perimetral (matriz 2D de tornos y canales)");
            System.out.println(" [6] Cambiar estado de un canal en la matriz 2D");
            System.out.println(" [7] Cerrar jornada y apagar terminal");
            System.out.print("Seleccione una operación (1-7): ");

            int opcionMenu;
            try {
                opcionMenu = Integer.parseInt(teclado.nextLine().trim());
            } catch (NumberFormatException e) {
                opcionMenu = -1;
            }

            switch (opcionMenu) {
                case 1:
                    System.out.print("Sentido del tránsito (E = Entrada, S = Salida): ");
                    String lineaSentido = teclado.nextLine().trim().toUpperCase();
                    char sentidoTransito = lineaSentido.isEmpty() ? 'E' : lineaSentido.charAt(0);

                    System.out.print("Nombre completo: ");
                    String nombreLimpio = teclado.nextLine().trim().toUpperCase();
                    if (nombreLimpio.isEmpty()) {
                        nombreLimpio = "N/D";
                    }

                    Fichaje nuevoFichaje;
                    if (sentidoTransito == 'S') {
                        if (personasEnCentro > 0) {
                            personasEnCentro--;
                            aforoDisponible++;
                            idUltimoFichaje++;
                            nuevoFichaje = new Fichaje(idUltimoFichaje, nombreLimpio, 'S', true, "Salida registrada");
                        } else {
                            nuevoFichaje = new Fichaje(idUltimoFichaje, nombreLimpio, 'S', false, "Recinto vacío");
                        }
                    } else {
                        int terminalId = 0;
                        double temp = 0.0;
                        String dni = "N/D";
                        char perfil = '?';
                        boolean formatoOk = true;
                        String motivo = "";

                        try {
                            System.out.print("ID Terminal: ");
                            terminalId = Integer.parseInt(teclado.nextLine().trim());
                            System.out.print("Temperatura (ºC): ");
                            temp = Double.parseDouble(teclado.nextLine().trim());
                            System.out.print("DNI: ");
                            dni = teclado.nextLine().trim().toUpperCase();
                            System.out.print("Perfil (E/D/V/A): ");
                            String lp = teclado.nextLine().trim();
                            perfil = lp.isEmpty() ? '?' : Character.toUpperCase(lp.charAt(0));
                        } catch (NumberFormatException e) {
                            formatoOk = false;
                            motivo = "Error de formato numérico.";
                        }

                        boolean autorizado;
                        if (!formatoOk) {
                            autorizado = false;
                        } else if (!esTemperaturaCorporalSegura(temp)) {
                            autorizado = false;
                            motivo = "Temperatura anómala.";
                        } else if (aforoDisponible <= 0) {
                            autorizado = false;
                            motivo = "Aforo completo.";
                        } else if (!esDocumentoValido(dni)) {
                            autorizado = false;
                            motivo = "DNI no reglamentario.";
                        } else if (!esPerfilAutorizado(perfil)) {
                            autorizado = false;
                            motivo = "Perfil no catalogado.";
                        } else {
                            autorizado = true;
                            personasEnCentro++;
                            aforoDisponible--;
                            idUltimoFichaje++;
                            motivo = "Acceso concedido";
                        }

                        int cod = BASE_TOKEN_SEGURIDAD + generadorVestibulo.nextInt(RANGO_TOKEN_SEGURIDAD);
                        String token = construirTokenQR(PREFIJO_CENTRO, dni, terminalId, cod, idUltimoFichaje);
                        nuevoFichaje = new Fichaje(idUltimoFichaje, dni, nombreLimpio, perfil, 'E', temp, autorizado, motivo, token);
                    }

                    historialFichajes = ampliarSiLleno(historialFichajes, totalEnHistorial);
                    totalEnHistorial = registrarEnHistorial(historialFichajes, totalEnHistorial, nuevoFichaje);
                    System.out.println(">> Registrado: " + nuevoFichaje.describir());
                    break;

                case 2:
                    mostrarHistorial(historialFichajes, totalEnHistorial);
                    System.out.println("Denegados almacenados en historial: " + contarDenegadosEnHistorial(historialFichajes));
                    break;

                case 3:
                    System.out.print("Introduzca DNI a localizar: ");
                    String dniBuscado = teclado.nextLine().trim();
                    Fichaje hallado = buscarUltimoPorDni(historialFichajes, totalEnHistorial, dniBuscado);
                    if (hallado != null) {
                        System.out.println(">> Último registro encontrado: " + hallado.describir());
                    } else {
                        System.out.println(">> Sin coincidencias en el historial para el DNI indicado.");
                    }
                    break;

                case 4:
                    if (totalEnHistorial == 0) {
                        System.out.println(">> No hay registros que anular.");
                    } else {
                        mostrarHistorial(historialFichajes, totalEnHistorial);
                        System.out.print("Número de registro a anular (1-" + totalEnHistorial + "): ");
                        try {
                            int numReg = Integer.parseInt(teclado.nextLine().trim());
                            int totalAntes = totalEnHistorial;
                            totalEnHistorial = anularFichajeEnPosicion(historialFichajes, totalEnHistorial, numReg - 1);
                            if (totalEnHistorial < totalAntes) {
                                System.out.println(">> Registro anulado y array compactado sin huecos nulos.");
                            }
                        } catch (NumberFormatException e) {
                            System.err.println(">> Debe introducir un número entero válido.");
                        }
                    }
                    break;

                case 5:
                    mostrarDiagnosticoMatriz(NOMBRES_TORNOS, estadoCanales);
                    break;

                case 6:
                    try {
                        System.out.print("Torno (1-" + NOMBRES_TORNOS.length + "): ");
                        int t = Integer.parseInt(teclado.nextLine().trim());
                        System.out.print("Canal (1-" + CANALES_POR_TORNO + "): ");
                        int c = Integer.parseInt(teclado.nextLine().trim());
                        System.out.print("Nuevo estado (1 = Operativo, 0 = En revisión): ");
                        int est = Integer.parseInt(teclado.nextLine().trim());

                        boolean ok = actualizarCanalTorno(estadoCanales, t - 1, c - 1, (est == 1));
                        if (ok) {
                            System.out.println(">> Matriz actualizada correctamente.");
                        } else {
                            System.err.println(">> Coordenadas de torno o canal fuera de rango.");
                        }
                    } catch (NumberFormatException e) {
                        System.err.println(">> Entrada numérica no válida.");
                    }
                    break;

                case 7:
                    sesionActiva = false;
                    break;

                default:
                    System.err.println(">> Opción no válida.");
                    break;
            }
        } while (sesionActiva);

        teclado.close();
    }
}
```

---

#### 4. Segunda sesión: trabajo en equipo y reparto equitativo del Sprint Backlog

En esta segunda sesión los equipos evolucionan sus proyectos desde la versión integrada en el Día 48 hasta su incremento de cierre de la Semana 13 (`v0.4.2`), combinando **mantenimiento de arrays 1D** (borrado con compactación / `Arrays.copyOf`) y **matrices bidimensionales (`[][]`)**.

* **Sin katas ni tareas «extra»:** todo el trabajo pertenece al *Sprint Backlog* compartido.
* **Reparto equitativo exacto (`3 Story Points` / miembro):** cada integrante trabaja en su propia rama `feature/<rol>-matriz-compactacion` y fusiona en `main` tras validación cruzada.
* **Criterios de aceptación comunes:** validación de índices (`0 <= idx < length`), limpieza de referencias sobrantes a `null` tras compactar, bucles anidados SESE en matrices, autoformateo (`Ctrl + Alt + L`), Javadoc y *commit* convencional.

##### Cuadro de asignación de aulas, equipos y Story Points (Día 49)

| División | Equipo | Proyecto asignado | Miembros | Carga por miembro | Total equipo |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **Aula Y** | Equipo 01 | Aventura conversacional | 4 | 3 SP | 12 SP |
| **Aula Y** | Equipo 02 | Motor de recomendación | 3 | 3 SP | 9 SP |
| **Aula Y** | Equipo 03 | Cotizador cloud | 3 | 3 SP | 9 SP |
| **Aula Y** | Equipo 04 | Bóveda de contraseñas | 3 | 3 SP | 9 SP |
| **Aula L** | Equipo 01 | Cotizador cloud | 3 | 3 SP | 9 SP |
| **Aula L** | Equipo 02 | Aventura conversacional | 4 | 3 SP | 12 SP |
| **Aula L** | Equipo 03 | Motor de recomendación | 4 | 3 SP | 12 SP |
| **Aula L** | Equipo 04 | Simulador de físicas 2D | 3 | 3 SP | 9 SP |

---

##### Desglose equitativo de tareas por proyecto (3 SP por integrante)

###### 1. Aventura conversacional *(Aula Y · Equipo 01 [4 miembros] / Aula L · Equipo 02 [4 miembros] — 12 SP)*
* **Coordinador/a (3 SP):** Implementa `soltarObjeto(int indice)` en `Objeto[] inventario` aplicando **compactación con desplazamiento a la izquierda** y limpieza a `null` de la última posición ocupada; revisa e integra los *Pull Requests*.
* **Portavoz (3 SP):** Crea la **matriz bidimensional del mapa** `Escena[][] mapaMundo = new Escena[FILAS][COLS]` e implementa `colocarEscena(int fila, int col, Escena e)` con validación estricta de rangos en filas y columnas.
* **Responsable de material (3 SP):** Implementa la ampliación automática de la mochila cuando alcanza el tope con `Arrays.copyOf(inventario, inventario.length + 5)` y verifica compilación conjunta, pruebas de consola y formato (`Ctrl + Alt + L`).
* **Secretario/a (3 SP):** Implementa el recorrido anidado SESE sobre `mapaMundo` para renderizar la cuadrícula del mapa en consola (`mostrarMapa2D()`, imprimiendo `[X]` si hay `Escena` y `[ ]` si es `null`), además de actualizar el Kanban y los *commits*.

###### 2. Motor de recomendación *(Aula Y · Equipo 02 [3 miembros — 9 SP] / Aula L · Equipo 03 [4 miembros — 12 SP])*
* **Coordinador/a (3 SP):** Implementa `eliminarItem(int indice)` sobre `Item[] catalogo` aplicando **compactación con desplazamiento a la izquierda** y limpieza de la celda sobrante a `null`, más gestión de ramas y revisión en GitHub.
* **Portavoz (3 SP):** Crea la **matriz de valoraciones** `double[][] valoraciones = new double[MAX_USUARIOS][MAX_ITEMS]` e implementa `registrarValoracion(int idxUsuario, int idxItem, double nota)` validando filas, columnas y rango numérico.
* **Secretario/a (3 SP):** Implementa el recorrido anidado SESE sobre `valoraciones` para imprimir la tabla usuario×ítem (`mostrarMatrizValoraciones()`) y calcular la puntuación media de una columna (ítem), documentando el avance en el repositorio.
* **Responsable de material (3 SP · *solo Aula L · Equipo 03, 4.º miembro*):** Implementa la ampliación controlada del catálogo mediante `Arrays.copyOf` cuando `numItems == catalogo.length` y audita las pruebas integradas, guardias de `null` y formato (`Ctrl + Alt + L`).

###### 3. Cotizador cloud *(Aula Y · Equipo 03 [3 miembros] / Aula L · Equipo 01 [3 miembros] — 9 SP)*
* **Coordinador/a (3 SP):** Implementa en `Presupuesto` el método `eliminarRecurso(int indice)` sobre `Recurso[] recursos` con **compactación con desplazamiento a la izquierda** y limpieza a `null`, más coordinación del Kanban e integración en `main`.
* **Portavoz (3 SP):** Crea la **matriz de factores de tarifa** `double[][] TARIFAS_REGION` (filas = región [EU, US, Asia], columnas = nivel [Estándar, Alta Disponibilidad]) e implementa `obtenerFactorTarifa(int region, int nivel)` con validación de límites.
* **Secretario/a (3 SP):** Implementa la ampliación automática de `Presupuesto[] presupuestos` mediante `Arrays.copyOf` y el recorrido anidado SESE para imprimir el cuadro comparativo de tarifas en consola (`mostrarTablaTarifas()`), redactando los *commits*.

###### 4. Bóveda de contraseñas *(Aula Y · Equipo 04 [3 miembros] — 9 SP)*
* **Coordinador/a (3 SP):** Implementa `revocarCredencial(int indice)` sobre `Credencial[] boveda` mediante **compactación con desplazamiento a la izquierda** y borrado estricto a `null` de la referencia sobrante en el extremo final, más revisión de *Pull Requests*.
* **Portavoz (3 SP):** Crea la **matriz bidimensional de auditoría** `int[][] matrizRiesgo` (filas = niveles de criticidad, columnas = estados [Segura, Próxima a caducar, Débil]) e implementa `actualizarMatrizRiesgo(...)` recorriendo las credenciales activas.
* **Secretario/a (3 SP):** Implementa la ampliación segura del almacén con `Arrays.copyOf` si se supera la capacidad inicial y el recorrido anidado SESE para mostrar el informe tabular de seguridad (`mostrarInformeAuditoria()`), actualizando el tablero Kanban y los *commits*.

###### 5. Simulador de físicas 2D *(Aula L · Equipo 04 [3 miembros] — 9 SP)*
* **Coordinador/a (3 SP):** Implementa en `Escenario` el método `retirarBola(int indice)` sobre `Bola[] bolas` aplicando **compactación con desplazamiento a la izquierda** y limpieza a `null`, más integración de ramas y revisión de código.
* **Portavoz (3 SP):** Crea la **matriz bidimensional de proyección** `char[][] lienzo = new char[ALTO][ANCHO]` e implementa `limpiarLienzo()` y `proyectarBolas()` situando cada instancia no nula dentro de las coordenadas válidas de la matriz.
* **Secretario/a (3 SP):** Implementa la ampliación controlada de `Bola[]` con `Arrays.copyOf` al alcanzar el límite y el renderizado en consola de `lienzo` mediante bucles anidados SESE (`renderizarLienzo()`), documentando los acuerdos y *commits* de cierre semanal.