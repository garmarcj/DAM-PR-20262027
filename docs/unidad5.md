# Sprint 5. Escalando datos: colecciones, genéricos y flujos en Java

---

## Semana 13. Matrices y estructuras dinámicas

### Día 48 - 2 sesiones

#### Teoría. Matrices para contar y localizar accesos

#### 1. Caso guía en AzaharTech

Jueves 7 de enero de 2027, sede de **AzaharTech** en Castellón de la Plana. La app de control de acceso mediante QR del **IES El Caminàs** ya sabe validar un tránsito, pero conserjería ha enviado una petición nueva: quiere saber cuántas entradas se producen cada día de la semana y a qué hora se forma la cola en la puerta.

**Pau Ferrer** enseña su primer intento: variables llamadas `lunes8`, `lunes9`, `lunes10`... y abandona al llegar al martes. **Alba Torres** cuenta las casillas necesarias: cinco días por catorce franjas horarias son 70 contadores.

**Laia Claramunt** dibuja una cuadrícula en la pizarra:

> «Setenta variables no son un diseño, son setenta sitios donde equivocarse. Si los datos tienen forma de tabla, guardadlos como una tabla: una fila por día, una columna por hora.
>
> Antes de escribir nada, decidid qué significa cada índice y qué ocurre si llega una lectura de un sábado o de las tres de la madrugada. La puerta no puede caerse porque alguien pase fuera de horario. Y nada de nombres ni documentos en este recuento: para medir una cola basta con contar».

#### 2. Fundamentos de matrices en Java 21

##### A. Matriz unidimensional

Una matriz (*array*) es una secuencia de **tamaño fijo** de elementos del mismo tipo. Los índices van de `0` a `length - 1` y, al crearla con `new`, cada posición recibe un valor por defecto (`0`, `false` o `null`). Consulta la [especificación de arrays de Java 21](https://docs.oracle.com/javase/specs/jls/se21/html/jls-10.html).

```java
String[] puertas = {"Principal", "Norte", "Talleres"};
int[] entradasPorPuerta = new int[puertas.length];
entradasPorPuerta[0]++;
```

##### B. Matriz multidimensional

En Java, una matriz bidimensional es una matriz cuyos elementos son otras matrices. `entradas[dia][franja]` se lee «primero la fila, después la columna».

```mermaid
flowchart LR
    M["entradas"] --> L["fila 0: lunes"]
    M --> X["fila 1: martes"]
    M --> V["fila 4: viernes"]
    L --> C["columna 0: 08:00<br/>columna 1: 09:00<br/>columna 13: 21:00"]
```

Las filas pueden tener longitudes distintas (matriz irregular). Por eso el recorrido seguro pregunta a cada fila por su propia longitud: `entradas[dia].length`.

##### C. Traducir el dominio a índices

| Dato del mundo real | Conversión | Índice válido |
| :--- | :--- | :---: |
| Lunes a viernes | `dia.getValue() - 1` | `0` a `4` |
| Horas 08:00 a 21:00 | `hora - 8` | `0` a `13` |

Un índice fuera de rango lanza `ArrayIndexOutOfBoundsException`. Se valida **antes** de acceder, no capturando la excepción después. Además, devolver la matriz interna permitiría que otro código alterase los contadores: entregad una copia con `Arrays.copyOf`.

##### D. Recorrer por filas o por columnas

El orden de los dos bucles determina qué se agrupa. Con el índice de día fuera y el de franja dentro se obtiene un total por fila, es decir, por día. Si se invierten, se acumula cada columna y se compara la misma hora en toda la semana. El `for-each` sirve cuando solo interesan los valores; el `for` con índice es necesario cuando hay que saber a qué hora corresponde cada uno o modificar una posición. Asignar a la variable de un `for-each` de `int` no cambia la matriz, porque es una copia del valor.

#### Laboratorio. Mapa semanal de accesos

Cada integrante trabaja hoy en **su repositorio personal**, en la carpeta `pr/src/`. El equipo compara decisiones en la mesa, pero todavía no comparte código ni ramas.

##### Paso 1. Preparar el paquete y repartir las consultas

En **IntelliJ IDEA**, crea el paquete `es.azahartech.caminas.negocio`. Todos implementáis la clase base completa y cada integrante **añade una consulta propia**:

| Integrante de ejemplo | Consulta propia | Resultado esperado | La revisa |
| :--- | :--- | :--- | :--- |
| Nerea, coordinación | `diaConMasEntradas()` | Día con mayor total | Marc |
| Marc, portavocía | `franjasVacias(DayOfWeek)` | Número de horas sin accesos | Hugo o Aitana |
| Hugo, material | `entradasDeManana()` | Total de 08:00 a 14:59 | Aitana |
| Aitana, secretaría | `mediaPorDia()` | Total semanal dividido entre 5 | Nerea |

En equipos de tres se omite la fila de material: Aitana revisa a Marc.

##### Paso 2. Programar la matriz

```java title="pr/src/es/azahartech/caminas/negocio/MapaSemanal.java"
package es.azahartech.caminas.negocio;

import java.time.DayOfWeek;
import java.time.LocalDateTime;
import java.util.Arrays;

/** Recuento de entradas por día lectivo y franja horaria. */
public class MapaSemanal {

    public static final int DIAS = 5;
    public static final int HORA_APERTURA = 8;
    public static final int HORA_CIERRE = 22;
    private static final int FRANJAS = HORA_CIERRE - HORA_APERTURA;

    private final int[][] entradas = new int[DIAS][FRANJAS];

    public boolean registrar(LocalDateTime instante) {
        if (instante == null) {
            return false;
        }
        int fila = instante.getDayOfWeek().getValue() - 1;
        int columna = instante.getHour() - HORA_APERTURA;
        if (fila >= DIAS || columna < 0 || columna >= FRANJAS) {
            return false;
        }
        entradas[fila][columna]++;
        return true;
    }

    public int totalDia(DayOfWeek dia) {
        int total = 0;
        for (int cantidad : copiaDia(dia)) {
            total += cantidad;
        }
        return total;
    }

    public int totalSemana() {
        int total = 0;
        for (int[] fila : entradas) {
            for (int cantidad : fila) {
                total += cantidad;
            }
        }
        return total;
    }

    /** Devuelve la hora de inicio de la franja más concurrida, o -1 sin datos. */
    public int horaPunta() {
        int mejorHora = -1;
        int maximo = 0;
        for (int columna = 0; columna < FRANJAS; columna++) {
            int suma = 0;
            for (int fila = 0; fila < DIAS; fila++) {
                suma += entradas[fila][columna];
            }
            if (suma > maximo) {
                maximo = suma;
                mejorHora = HORA_APERTURA + columna;
            }
        }
        return mejorHora;
    }

    public int[] copiaDia(DayOfWeek dia) {
        if (dia == null || dia.getValue() > DIAS) {
            throw new IllegalArgumentException("Solo hay datos de lunes a viernes: " + dia);
        }
        int[] fila = entradas[dia.getValue() - 1];
        return Arrays.copyOf(fila, fila.length);
    }
}
```

En `registrar`, una lectura de fin de semana o fuera de horario es una situación prevista: devuelve `false`. En cambio, pedir el total de un domingo es un error de quien programa y lanza una excepción con un mensaje útil.

##### Paso 3. Probar recorridos y fronteras

```java title="pr/src/es/azahartech/caminas/negocio/DemoMapaSemanal.java"
package es.azahartech.caminas.negocio;

import java.time.DayOfWeek;
import java.time.LocalDateTime;
import java.util.Arrays;

public class DemoMapaSemanal {

    public static void main(String[] args) {
        MapaSemanal mapa = new MapaSemanal();
        String[] lecturas = {
            "2027-01-11T07:59", "2027-01-11T08:00", "2027-01-11T08:40",
            "2027-01-12T21:59", "2027-01-12T22:00", "2027-01-16T09:00"
        };

        for (String lectura : lecturas) {
            boolean contada = mapa.registrar(LocalDateTime.parse(lectura));
            System.out.println(lectura + (contada ? " contada" : " fuera de horario"));
        }

        System.out.println("Lunes: " + Arrays.toString(mapa.copiaDia(DayOfWeek.MONDAY)));
        System.out.println("Total lunes: " + mapa.totalDia(DayOfWeek.MONDAY));
        System.out.println("Total semana: " + mapa.totalSemana());
        System.out.println("Hora punta: " + mapa.horaPunta());

        try {
            mapa.totalDia(DayOfWeek.SUNDAY);
        } catch (IllegalArgumentException e) {
            System.out.println("Consulta rechazada: " + e.getMessage());
        }
    }
}
```

Antes de ejecutar, predice en papel los tres resultados: total del lunes `2`, total semanal `3` y hora punta `8`. Las lecturas de las 07:59, las 22:00 y el sábado no cuentan.

Después, pon un punto de interrupción en la línea `entradas[fila][columna]++` y ejecuta con **Debug**. En la vista de variables de IntelliJ despliega `entradas` y sigue estas tres comprobaciones:

1. Para las 08:00 del lunes, `fila` y `columna` valen `0`.
2. Para las 21:59 del martes, `fila` vale `1` y `columna` vale `13`, la última posición.
3. La lectura de las 22:00 no llega a detenerse, porque el `if` la descarta antes.

Si algo no coincide, localiza el síntoma antes de cambiar código:

| Síntoma | Causa probable | Cómo corregirlo |
| :--- | :--- | :--- |
| `ArrayIndexOutOfBoundsException` con índice `14` | Se admite la hora de cierre | Usar `columna >= FRANJAS` en el rechazo |
| La hora punta sale `0` o `1` | Se devuelve el índice y no la hora | Sumar `HORA_APERTURA` |
| Todos los días tienen el mismo total | Se reutiliza una fila | Revisar qué índice cambia en cada bucle |
| El total crece al consultar | La consulta modifica la matriz | Las consultas solo leen |

Fíjate en que `DIAS`, `HORA_APERTURA` y `HORA_CIERRE` son constantes: si el centro amplía el horario, se modifica un solo valor y `FRANJAS` se recalcula. Escribir `14` directamente en los bucles obligaría a buscar cada aparición.

!!! warning "`length` no lleva paréntesis"
    En matrices se escribe `fila.length`; en cadenas, `texto.length()`. La condición de un bucle es `i < fila.length`, nunca `<=`.

##### Paso 4. Añadir tu consulta y una matriz irregular

Implementa la consulta que te corresponde y compruébala en la demo con un resultado previsto. Después añade en tu `main` una matriz irregular que represente los tornos de cada puerta:

```java title="Fragmento para DemoMapaSemanal.main"
String[][] tornos = {
    {"P1", "P2", "P3"},
    {"N1"},
    {"T1", "T2"}
};
for (String[] puerta : tornos) {
    System.out.println(Arrays.toString(puerta) + " -> " + puerta.length);
}
```

##### Paso 5. Revisar, transferir y confirmar

Tu revisor o revisora propone en tu pantalla una lectura límite. Si falla, corriges tú y vuelves a ejecutar. La revisión sigue estas preguntas, con respuesta demostrada en ejecución:

* ¿Qué devuelve tu consulta con el mapa vacío?
* ¿Qué ocurre si dos días o dos franjas empatan?
* ¿Algún número aparece repetido donde debería haber una constante?
* ¿Puedes explicar cada índice sin leer el código?

El caso del empate no tiene una única respuesta correcta. `horaPunta` conserva la primera franja porque compara con `>`; documenta la decisión que tome tu consulta y prueba con dos lecturas que la demuestren. Ten presente que `mediaPorDia` debe devolver un `double` y dividir por `5.0`, ya que la división entre enteros descarta los decimales.

**Transferencia a la bolsa:** crea una matriz con sentido en tu proyecto asignado: fila, columna y contenido deben poder explicarse en una frase. Por ejemplo, nivel por resultado, recurso por mes o sensor por franja.

Cada portavocía explica al grupo-aula qué representan sus dos índices y otro equipo propone un valor fuera de rango.

Confirma solo tus archivos con `Ctrl+K`, mensaje `feat(pr): contar accesos por dia y franja`, y usa **Commit and Push**.

#### Cierre y entregables del día

=== "Equipo de 3 miembros"

    | Autor/a | Tarea y archivo | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Día máximo en `MapaSemanal.java` | Portavoz | Probado y confirmado |
    | Portavoz | Franjas vacías en `MapaSemanal.java` | Secretario | Probado y confirmado |
    | Secretario | Media diaria en `MapaSemanal.java` | Coordinador | Probado y confirmado |

=== "Equipo de 4 miembros"

    | Autor/a | Tarea y archivo | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Día máximo en `MapaSemanal.java` | Portavoz | Probado y confirmado |
    | Portavoz | Franjas vacías en `MapaSemanal.java` | Resp. material | Probado y confirmado |
    | Resp. material | Total de mañana en `MapaSemanal.java` | Secretario | Probado y confirmado |
    | Secretario | Media diaria en `MapaSemanal.java` | Coordinador | Probado y confirmado |

- [ ] La demo muestra `2`, `3` y `8` para los tres cálculos previstos.
- [ ] Ningún acceso fuera de rango provoca una caída.
- [ ] La matriz interna no se devuelve directamente.
- [ ] He escrito la transferencia a mi proyecto.

!!! info "Única entrega en el aula virtual"
    El equipo entrega **una sola vez para todo el sprint** la URL de su repositorio compartido; puede hacerlo desde la apertura, en cuanto el repositorio exista. No se entregan archivos sueltos ni enlaces a confirmaciones. El trabajo de hoy queda confirmado en tu repositorio personal y se incorpora al compartido cuando esté creado.

### Día 49 - 2 sesiones

#### Teoría. Listas dinámicas para el catálogo de carnés

#### 1. Caso guía en AzaharTech

Lunes 11 de enero de 2027, sede de **AzaharTech** en Castellón de la Plana. La secretaría del **IES El Caminàs** prepara los carnés con QR de la aplicación de control de acceso. Hoy hay 40, mañana llegan matrículas nuevas y cada semana se pierde alguno.

**Alba Torres** ha reservado una matriz de 500 posiciones. **Pau Ferrer** pregunta qué pasará con el carné 501 y por qué, al borrar uno, aparece un hueco `null` que rompe el listado.

**Laia Claramunt** responde sin apartar la vista del tablero:

> «El cliente no sabe cuántos carnés tendrá en junio, así que nosotros tampoco. Necesitamos una estructura que crezca, encoja y no deje huecos.
>
> Quiero cuatro operaciones fiables: emitir, buscar, revocar y depurar. Un carné revocado no desaparece al instante, porque conserjería debe poder explicar por qué se rechazó en la puerta. Y el QR no lleva DNI ni nombre: un identificador opaco y una referencia interna son suficientes».

#### 2. Fundamentos de `List` y `ArrayList`

##### A. Contrato e implementación

[`List`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html) describe **qué** puede hacer una secuencia ordenada; [`ArrayList`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html) decide **cómo**, usando internamente una matriz que se amplía cuando hace falta.

```java
List<String> referencias = new ArrayList<>();
```

Declarar el tipo como `List` permite cambiar la implementación sin reescribir el resto del código. El texto entre `< >` indica qué puede guardar la lista.

##### B. Operaciones principales

| Necesidad del catálogo | Operación | Devuelve |
| :--- | :--- | :--- |
| Añadir al final | `add(carne)` | `true` |
| Leer una posición | `get(indice)` | El elemento |
| Sustituir | `set(indice, carne)` | El elemento anterior |
| Contar | `size()` | Cantidad actual |
| Borrar | `remove(indice)` | El elemento borrado |

##### C. Tres formas de recorrer

```mermaid
flowchart TB
    P{"¿Qué necesito?"}
    P -- "Solo leer" --> E["for-each"]
    P -- "Borrar mientras recorro" --> I["Iterator y su remove"]
    P -- "Sustituir por posición" --> F["for con índice"]
```

Borrar con `lista.remove(...)` dentro de un `for-each` suele provocar `ConcurrentModificationException`. El [`Iterator`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Iterator.html) ofrece `hasNext()`, `next()` y un `remove()` seguro.

##### D. Registros inmutables

Un `record` de Java 21 es una clase compacta para transportar datos: genera constructor, métodos de lectura como `idQr()`, `equals` y `toString`. No tiene *setters*; para revocar se crea otro registro y se sustituye en la lista. Consulta la [especificación de registros](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.10).

##### E. Referencias dentro de la lista

La lista guarda referencias a objetos, no copias. `List.copyOf` crea una lista nueva que no admite cambios: intentar `add` sobre ella lanza `UnsupportedOperationException`. Sus elementos son los mismos objetos, pero como `Carne` es inmutable, quien reciba el listado no puede alterar el catálogo. Con una entidad que tenga *setters*, esa protección no bastaría.

Buscar recorriendo la lista tiene un coste que crece con su tamaño. Para los carnés de un equipo de prueba es suficiente; con miles de lecturas por minuto habría que elegir otra estructura.

#### Laboratorio. Catálogo de carnés

##### Paso 1. Modelar el carné

Trabaja en tu repositorio personal y crea estos dos archivos.

```java title="pr/src/es/azahartech/caminas/modelo/Perfil.java"
package es.azahartech.caminas.modelo;

public enum Perfil {
    ALUMNADO, PROFESORADO, PERSONAL, VISITA
}
```

```java title="pr/src/es/azahartech/caminas/modelo/Carne.java"
package es.azahartech.caminas.modelo;

/** Carné con identificador opaco, sin nombre ni DNI. */
public record Carne(String idQr, String referencia, Perfil perfil, boolean activo) {

    public Carne {
        if (idQr == null || idQr.isBlank()) {
            throw new IllegalArgumentException("El identificador QR es obligatorio");
        }
        if (referencia == null || referencia.isBlank()) {
            throw new IllegalArgumentException("La referencia es obligatoria");
        }
        if (perfil == null) {
            throw new IllegalArgumentException("El perfil es obligatorio");
        }
        idQr = idQr.trim().toUpperCase();
        referencia = referencia.trim().toUpperCase();
    }

    public Carne revocado() {
        return new Carne(idQr, referencia, perfil, false);
    }
}
```

El bloque `public Carne { ... }` es un constructor compacto: valida y normaliza antes de guardar.

##### Paso 2. Programar el catálogo

```java title="pr/src/es/azahartech/caminas/negocio/CatalogoCarnes.java"
package es.azahartech.caminas.negocio;

import es.azahartech.caminas.modelo.Carne;
import es.azahartech.caminas.modelo.Perfil;
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class CatalogoCarnes {

    private final List<Carne> carnes = new ArrayList<>();

    /** Rechaza identificadores repetidos y un segundo carné activo por persona. */
    public boolean emitir(Carne nuevo) {
        if (nuevo == null) {
            return false;
        }
        for (Carne carne : carnes) {
            boolean mismoId = carne.idQr().equals(nuevo.idQr());
            boolean yaTieneActivo = carne.activo() && nuevo.activo()
                    && carne.referencia().equals(nuevo.referencia());
            if (mismoId || yaTieneActivo) {
                return false;
            }
        }
        carnes.add(nuevo);
        return true;
    }

    public Carne buscar(String idQr) {
        int posicion = posicionDe(idQr);
        return posicion >= 0 ? carnes.get(posicion) : null;
    }

    public boolean revocar(String idQr) {
        int posicion = posicionDe(idQr);
        if (posicion < 0 || !carnes.get(posicion).activo()) {
            return false;
        }
        carnes.set(posicion, carnes.get(posicion).revocado());
        return true;
    }

    public int depurarRevocados() {
        int eliminados = 0;
        Iterator<Carne> iterador = carnes.iterator();
        while (iterador.hasNext()) {
            if (!iterador.next().activo()) {
                iterador.remove();
                eliminados++;
            }
        }
        return eliminados;
    }

    public List<Carne> activosDe(Perfil perfil) {
        List<Carne> resultado = new ArrayList<>();
        for (Carne carne : carnes) {
            if (carne.activo() && carne.perfil() == perfil) {
                resultado.add(carne);
            }
        }
        return List.copyOf(resultado);
    }

    public int total() {
        return carnes.size();
    }

    private int posicionDe(String idQr) {
        if (idQr == null) {
            return -1;
        }
        String buscado = idQr.trim().toUpperCase();
        for (int i = 0; i < carnes.size(); i++) {
            if (carnes.get(i).idQr().equals(buscado)) {
                return i;
            }
        }
        return -1;
    }
}
```

`buscar` devuelve `null` cuando no encuentra nada: quien llama debe comprobarlo.

Lee el código con tu revisor o revisora antes de ejecutarlo y responded:

1. **¿Por qué `emitir` recorre toda la lista antes de añadir?** Necesita descartar dos conflictos: el mismo identificador, aunque esté revocado, y un segundo carné activo para la misma referencia.
2. **¿Por qué existe `posicionDe`?** `buscar` y `revocar` necesitan localizar el mismo elemento. Al concentrar la búsqueda en un método privado, la normalización del texto se corrige en un solo sitio.
3. **¿Por qué `revocar` usa `set`?** El registro no cambia; se sustituye por otro en la misma posición y el orden de emisión se mantiene.
4. **¿Por qué `activosDe` crea otra lista?** Filtra sin tocar el catálogo y entrega un resultado que el resto del programa no puede modificar.

##### Paso 3. Ejecutar el ciclo completo

```java title="pr/src/es/azahartech/caminas/presentacion/DemoCatalogo.java"
package es.azahartech.caminas.presentacion;

import es.azahartech.caminas.modelo.Carne;
import es.azahartech.caminas.modelo.Perfil;
import es.azahartech.caminas.negocio.CatalogoCarnes;

public class DemoCatalogo {

    public static void main(String[] args) {
        CatalogoCarnes catalogo = new CatalogoCarnes();
        catalogo.emitir(new Carne("qr-7f3a", "alu-001", Perfil.ALUMNADO, true));
        catalogo.emitir(new Carne("QR-9C1D", "DOC-004", Perfil.PROFESORADO, true));

        boolean repetido = catalogo.emitir(
                new Carne("QR-7F3A", "ALU-002", Perfil.ALUMNADO, true));
        System.out.println("Acepta un ID repetido: " + repetido);

        System.out.println("Revocado: " + catalogo.revocar(" qr-7f3a "));
        System.out.println("Consulta: " + catalogo.buscar("QR-7F3A"));
        System.out.println("Depurados: " + catalogo.depurarRevocados());
        System.out.println("Quedan: " + catalogo.total());

        try {
            new Carne(" ", "VIS-001", Perfil.VISITA, true);
        } catch (IllegalArgumentException e) {
            System.out.println("Alta rechazada: " + e.getMessage());
        }
    }
}
```

El resultado debe ser: repetido `false`, revocado `true`, un depurado y un carné restante.

!!! warning "No borres dentro de un `for-each`"
    Que un ejemplo pequeño no falle no lo hace correcto. Para eliminar durante el recorrido usa `Iterator.remove()`.

Haz el experimento en una copia temporal de la demo. Borrar por índice con un `for` ascendente no lanza ninguna excepción, pero se salta elementos:

```java title="Experimento: no lo confirmes"
List<String> ids = new ArrayList<>(List.of("A", "B", "C", "D"));
for (int i = 0; i < ids.size(); i++) {
    ids.remove(i);
}
System.out.println(ids); // [B, D]
```

Al borrar la posición `0`, `"B"` ocupa su lugar y el índice ya avanza a `1`. Explica esta traza a tu pareja de revisión dibujando la lista tras cada vuelta.

| Síntoma en el catálogo | Causa probable | Cómo corregirlo |
| :--- | :--- | :--- |
| `NullPointerException` tras buscar | No se comprobó el `null` | Preguntar antes de usar el resultado |
| No encuentra `qr-7f3a` | Se compara sin normalizar | Buscar a través de `posicionDe` |
| La revocación no se refleja | Se creó el registro y no se guardó | Sustituir con `set` |
| `UnsupportedOperationException` | Se modifica una copia de `List.copyOf` | Pedir el cambio al catálogo |

##### Paso 4. Ampliar con una operación propia

Cada integrante añade una operación a su `CatalogoCarnes` y la demuestra con un caso válido y otro sin resultados:

| Integrante de ejemplo | Operación propia | La revisa |
| :--- | :--- | :--- |
| Nerea, coordinación | `int contarActivos()` | Marc |
| Marc, portavocía | `boolean reactivar(String idQr)` respetando un único activo | Hugo o Aitana |
| Hugo, material | `int revocarPerfil(Perfil perfil)` | Aitana |
| Aitana, secretaría | `List<String> referenciasRevocadas()` | Nerea |

En equipos de tres, Aitana revisa a Marc. La revisión consiste en ejecutar el caso y preguntar qué ocurre con la lista vacía.

Antes de programar tu operación, escribe su contrato en un comentario Javadoc: qué recibe, qué devuelve y qué deja sin cambios. Para `reactivar`, por ejemplo, un identificador inexistente devuelve `false`; para `revocarPerfil`, un perfil sin carnés devuelve `0`; y para `referenciasRevocadas`, la ausencia de revocados produce una lista vacía, nunca `null`.

Si tu operación modifica registros, usa un `for` con índice y `set`. Si solo consulta, usa `for-each`. Cuando la revisión detecte un fallo, la persona autora lo corrige y repite los dos casos; quien revisa anota qué entrada lo provocó.

##### Paso 5. Transferir y confirmar

**Transferencia a la bolsa:** elige la entidad que más crece en tu proyecto y escribe su alta, búsqueda, cambio de estado y borrado sobre una `List`.

Cada portavocía cuenta al grupo-aula por qué su equipo revoca, desactiva o elimina ese elemento.

Confirma con `Ctrl+K`, mensaje `feat(pr): gestionar catalogo dinamico de carnes`, y usa **Commit and Push**.

#### Cierre y entregables del día

=== "Equipo de 3 miembros"

    | Autor/a | Tarea y archivo | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Contar activos en `CatalogoCarnes.java` | Portavoz | Dos casos probados |
    | Portavoz | Reactivar en `CatalogoCarnes.java` | Secretario | Dos casos probados |
    | Secretario | Referencias revocadas en `CatalogoCarnes.java` | Coordinador | Dos casos probados |

=== "Equipo de 4 miembros"

    | Autor/a | Tarea y archivo | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Contar activos en `CatalogoCarnes.java` | Portavoz | Dos casos probados |
    | Portavoz | Reactivar en `CatalogoCarnes.java` | Resp. material | Dos casos probados |
    | Resp. material | Revocar perfil en `CatalogoCarnes.java` | Secretario | Dos casos probados |
    | Secretario | Referencias revocadas en `CatalogoCarnes.java` | Coordinador | Dos casos probados |

- [ ] No se admiten identificadores repetidos.
- [ ] La revocación y la depuración son operaciones separadas.
- [ ] Mi operación funciona también con el catálogo vacío.
- [ ] No hay nombres, DNI ni carnés reales.

!!! info "Única entrega en el aula virtual"
    El equipo entrega **una sola vez para todo el sprint** la URL de su repositorio compartido. No se entregan archivos sueltos ni enlaces a confirmaciones. La operación, sus pruebas y el nombre de quien la revisó deben quedar versionados y llegar a ese repositorio.

### Día 50 - 2 sesiones

#### Teoría. Genéricos para reutilizar sin perder el tipo

#### 1. Caso guía en AzaharTech

Martes 12 de enero de 2027, sede de **AzaharTech** en Castellón de la Plana. El **IES El Caminàs** pide que la app de control de acceso mediante QR gestione también los puntos de lectura y las incidencias de la puerta.

**Pau Ferrer** copia el catálogo de carnés, cambia `Carne` por `PuntoAcceso` y, después, vuelve a copiarlo para las incidencias. A media mañana **Alba Torres** corrige un error en la búsqueda y descubre que debe repetir el arreglo en tres archivos. Ha olvidado uno.

**Laia Claramunt** abre los tres en paralelo:

> «Comparad línea a línea: guardar, buscar, eliminar y listar son idénticos. Solo cambian el tipo y la forma de obtener la clave.
>
> Escribid esa lógica una vez y dejad que el compilador vigile los tipos. No quiero un almacén de objetos sin identificar donde una incidencia pueda acabar entre los carnés y nos enteremos cuando la puerta ya esté en marcha. Un error al compilar nos cuesta segundos; el mismo error en conserjería nos cuesta la confianza del cliente».

#### 2. Fundamentos de genéricos

##### A. El parámetro de tipo

En `Repositorio<T>`, `T` es un **parámetro de tipo**: un hueco que se concreta al usar la clase. `Repositorio<Carne>` solo admite carnés. Consulta el [tutorial oficial de genéricos](https://docs.oracle.com/javase/tutorial/java/generics/index.html).

##### B. Seguridad de tipos

| Diseño | Error de tipo | Conversión al leer |
| :--- | :--- | :---: |
| Lista de `Object` | Al ejecutar | Manual |
| Una clase copiada por entidad | Al compilar | No |
| `Repositorio<T>` | Al compilar | No |

Los genéricos solo trabajan con tipos de referencia. Para números se usa `Integer` o `Double`, no `int` ni `double`.

##### C. Métodos genéricos

Un método puede declarar su propio parámetro, antes del tipo devuelto:

```java
public static <T> T primero(List<T> elementos) {
    return elementos.isEmpty() ? null : elementos.get(0);
}
```

El compilador deduce `T` a partir del argumento.

##### D. Indicar cómo se obtiene la clave

El repositorio no sabe si la clave de un objeto es `idQr()` o `codigo()`. Recibe esa instrucción como una [`Function<T, String>`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/Function.html): una función que toma un `T` y devuelve un texto. La referencia `Carne::idQr` significa «para obtener la clave, llama a `idQr()`».

```mermaid
classDiagram
    class Repositorio~T~ {
        +guardar(elemento) boolean
        +buscar(clave) Optional
        +eliminar(clave) boolean
        +listar() List
    }
    Repositorio~T~ ..> Carne : Repositorio de carnés
    Repositorio~T~ ..> PuntoAcceso : Repositorio de puntos
    Repositorio~T~ ..> Incidencia : Repositorio de incidencias
```

[`Optional<T>`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Optional.html) expresa que puede haber un resultado o ninguno, y obliga a decidir qué hacer:

| Operación | Cuándo usarla |
| :--- | :--- |
| `isPresent()` / `isEmpty()` | Solo necesitas saber si existe |
| `map(...)` | Quieres transformar el valor si existe |
| `orElse(...)` | Hay una alternativa razonable |
| `get()` | Únicamente tras comprobar que existe |

##### E. Qué conviene generalizar

Generalizar tiene sentido cuando la lógica es la misma para varios tipos. Las reglas propias de una entidad, como impedir dos carnés activos para una persona, no pertenecen a `Repositorio<T>`: permanecen en el catálogo, que puede apoyarse en él. Usar `T` para una clase que solo manejará un tipo añade complejidad sin beneficio.

Antes de generalizar, comparad dos clases concretas: si solo cambian los tipos, `T` encaja; si cambian las reglas, no. El compilador debe aceptar el resultado sin avisos, y eso se comprueba con la opción `-Xlint:all` o con las inspecciones de IntelliJ IDEA.

#### Laboratorio. Un repositorio para varias entidades

##### Paso 1. Escribir el repositorio genérico

Trabaja en tu repositorio personal, junto a las clases `Carne` y `Perfil`.

```java title="pr/src/es/azahartech/caminas/negocio/Repositorio.java"
package es.azahartech.caminas.negocio;

import java.util.ArrayList;
import java.util.List;
import java.util.Objects;
import java.util.Optional;
import java.util.function.Function;

/** Colección en memoria de elementos identificados por una clave única. */
public class Repositorio<T> {

    private final List<T> elementos = new ArrayList<>();
    private final Function<T, String> claveDe;

    public Repositorio(Function<T, String> claveDe) {
        this.claveDe = Objects.requireNonNull(claveDe, "Falta la función de clave");
    }

    public boolean guardar(T elemento) {
        if (elemento == null) {
            return false;
        }
        String clave = claveDe.apply(elemento);
        if (clave == null || clave.isBlank() || buscar(clave).isPresent()) {
            return false;
        }
        return elementos.add(elemento);
    }

    public Optional<T> buscar(String clave) {
        for (T elemento : elementos) {
            if (claveDe.apply(elemento).equalsIgnoreCase(clave)) {
                return Optional.of(elemento);
            }
        }
        return Optional.empty();
    }

    public boolean eliminar(String clave) {
        Optional<T> encontrado = buscar(clave);
        if (encontrado.isEmpty()) {
            return false;
        }
        return elementos.remove(encontrado.get());
    }

    public List<T> listar() {
        return List.copyOf(elementos);
    }
}
```

Antes de seguir, comprended las cuatro decisiones del diseño:

* `claveDe` es `final`: la forma de identificar los elementos no cambia mientras existe el repositorio.
* `Objects.requireNonNull` falla en el constructor, donde está el error, y no más tarde en una búsqueda.
* `guardar` reutiliza `buscar`, así que la regla de duplicados y la de búsqueda nunca se contradicen.
* `listar` devuelve una copia no modificable: nadie puede saltarse `guardar` añadiendo directamente.

La comparación usa `equalsIgnoreCase`, adecuada para nuestros códigos. Si en otro dominio las mayúsculas distinguieran elementos, habría que cambiar esa regla.

##### Paso 2. Añadir un método genérico

```java title="pr/src/es/azahartech/caminas/negocio/Listas.java"
package es.azahartech.caminas.negocio;

import java.util.List;

public final class Listas {

    private Listas() {
    }

    /** Devuelve una copia de los últimos elementos, como máximo la cantidad pedida. */
    public static <T> List<T> ultimos(List<T> elementos, int cantidad) {
        if (elementos == null || cantidad < 0) {
            throw new IllegalArgumentException("Lista nula o cantidad negativa");
        }
        int desde = Math.max(0, elementos.size() - cantidad);
        return List.copyOf(elementos.subList(desde, elementos.size()));
    }
}
```

##### Paso 3. Reutilizar con dos tipos distintos

```java title="pr/src/es/azahartech/caminas/modelo/PuntoAcceso.java"
package es.azahartech.caminas.modelo;

public record PuntoAcceso(String codigo, String ubicacion) {

    public PuntoAcceso {
        if (codigo == null || codigo.isBlank()
                || ubicacion == null || ubicacion.isBlank()) {
            throw new IllegalArgumentException("Código y ubicación son obligatorios");
        }
    }
}
```

```java title="pr/src/es/azahartech/caminas/presentacion/DemoRepositorio.java"
package es.azahartech.caminas.presentacion;

import es.azahartech.caminas.modelo.Carne;
import es.azahartech.caminas.modelo.Perfil;
import es.azahartech.caminas.modelo.PuntoAcceso;
import es.azahartech.caminas.negocio.Listas;
import es.azahartech.caminas.negocio.Repositorio;

public class DemoRepositorio {

    public static void main(String[] args) {
        Repositorio<Carne> carnes = new Repositorio<>(Carne::idQr);
        Repositorio<PuntoAcceso> puntos = new Repositorio<>(PuntoAcceso::codigo);

        carnes.guardar(new Carne("QR-7F3A", "ALU-001", Perfil.ALUMNADO, true));
        puntos.guardar(new PuntoAcceso("P1", "Puerta principal"));
        puntos.guardar(new PuntoAcceso("N1", "Puerta norte"));

        System.out.println("Duplicado: "
                + puntos.guardar(new PuntoAcceso("p1", "Otra puerta")));
        System.out.println(puntos.buscar("N1")
                .map(PuntoAcceso::ubicacion)
                .orElse("Punto desconocido"));
        System.out.println("Último: " + Listas.ultimos(puntos.listar(), 1));
        System.out.println("Carnés: " + carnes.listar().size());

        try {
            Listas.ultimos(puntos.listar(), -1);
        } catch (IllegalArgumentException e) {
            System.out.println("Petición rechazada: " + e.getMessage());
        }
    }
}
```

Antes de continuar, intenta escribir `carnes.guardar(new PuntoAcceso("X", "Patio"));`. Lee el error del compilador, explícalo a tu revisor o revisora y elimina la línea.

!!! warning "No uses el tipo sin parámetro"
    `Repositorio carnes = new Repositorio(...)` es un tipo crudo (*raw type*): pierde la comprobación y genera avisos. Escribe siempre el tipo entre `< >`.

Comprueba también el método genérico con tres entradas: cantidad `0`, cantidad mayor que la lista y lista vacía. Las tres deben devolver una lista, sin excepción. Pasa el cursor sobre `Listas.ultimos(...)` y usa `Ctrl+Shift+P` para ver qué tipo ha deducido IntelliJ.

| Mensaje o síntoma | Qué significa | Cómo corregirlo |
| :--- | :--- | :--- |
| `incompatible types` al guardar | La entidad no es del tipo `T` | Usar el repositorio de esa entidad |
| `invalid method reference` | La clave no existe o no devuelve texto | Referenciar un método que devuelva `String` |
| Aviso `unchecked` | Hay un tipo crudo | Indicar el parámetro de tipo |
| Se admiten dos claves iguales | Se añadió a la lista sin buscar | Pasar siempre por `guardar` |

##### Paso 4. Aplicarlo a tu entidad

Cada integrante crea un `record` propio, valida sus datos y lo usa en `Repositorio<T>` desde su demo, con un alta, un duplicado y una búsqueda sin resultado.

| Integrante de ejemplo | Entidad y clave | La revisa |
| :--- | :--- | :--- |
| Nerea, coordinación | `Incidencia`, `codigo` | Marc |
| Marc, portavocía | `HorarioAcceso`, `nombre` | Hugo o Aitana |
| Hugo, material | `Lector`, `numeroSerie` | Aitana |
| Aitana, secretaría | `AutorizacionVisita`, `referencia` | Nerea |

En equipos de tres, Aitana revisa a Marc. No copies `Repositorio`: si necesitas cambiarlo para una sola entidad, esa lógica pertenece a otra clase.

Limita cada `record` a los datos necesarios. Una incidencia necesita un código, un punto de acceso y una descripción breve, sin nombres de personas; una autorización de visita usa una referencia interna y una fecha de validez.

Tu demo debe imprimir tres resultados anunciados de antemano: `true` al guardar, `false` al repetir la clave y un mensaje propio al buscar algo inexistente mediante `orElse`. Quien revisa cambia las mayúsculas de la clave e intenta guardar un duplicado. Si se acepta, investigad juntos si la demo está usando el repositorio correctamente.

Cierra el taller con una prueba de reutilización: cambia en tu demo `Carne::idQr` por `Carne::referencia` y predice qué altas se rechazarán ahora. El código compila igual, porque ambos métodos devuelven texto, pero cambia la regla de negocio: el compilador protege los tipos, no la elección de la clave. Intenta guardar dos carnés distintos de una misma referencia, observa el resultado y explica a tu revisor o revisora por qué. Después restaura `Carne::idQr`, vuelve a ejecutar la demo y comprueba que recuperas los resultados anteriores antes de confirmar.

##### Paso 5. Transferir y confirmar

**Transferencia a la bolsa:** identifica dos entidades de tu proyecto que se guarden, busquen y borren igual, y demuestra ambas con el mismo repositorio.

Cada portavocía presenta al grupo-aula las dos entidades elegidas y una operación que no deba ser genérica.

Confirma con `Ctrl+K`, mensaje `refactor(pr): reutilizar repositorio generico`, y usa **Commit and Push**.

#### Cierre y entregables del día

=== "Equipo de 3 miembros"

    | Autor/a | Tarea y archivo | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | `Incidencia.java` y su demo | Portavoz | Sin avisos de tipos |
    | Portavoz | `HorarioAcceso.java` y su demo | Secretario | Sin avisos de tipos |
    | Secretario | `AutorizacionVisita.java` y su demo | Coordinador | Sin avisos de tipos |

=== "Equipo de 4 miembros"

    | Autor/a | Tarea y archivo | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | `Incidencia.java` y su demo | Portavoz | Sin avisos de tipos |
    | Portavoz | `HorarioAcceso.java` y su demo | Resp. material | Sin avisos de tipos |
    | Resp. material | `Lector.java` y su demo | Secretario | Sin avisos de tipos |
    | Secretario | `AutorizacionVisita.java` y su demo | Coordinador | Sin avisos de tipos |

- [ ] El mismo repositorio gestiona al menos tres tipos.
- [ ] Las claves repetidas se rechazan.
- [ ] No hay conversiones manuales ni tipos crudos.
- [ ] Sé explicar qué representa `T` y para qué sirve `Carne::idQr`.

!!! info "Única entrega en el aula virtual"
    El equipo entrega **una sola vez para todo el sprint** la URL de su repositorio compartido. No se entregan archivos sueltos ni enlaces a confirmaciones. Cada entidad y su demo deben quedar versionadas y llegar a ese repositorio.

### Día 51 - 2 sesiones

#### Teoría. Elegir matriz o colección e integrar datos

#### 1. Caso guía en AzaharTech

Miércoles 13 de enero de 2027, sede de **AzaharTech** en Castellón de la Plana. La dirección del **IES El Caminàs** enviará lotes de lecturas de prueba para comprobar la app de control de acceso mediante QR antes de acercarla a la puerta.

**Alba Torres** tiene un catálogo que funciona y **Pau Ferrer**, un recuento semanal que cuadra. Al juntarlos, un carné revocado aumenta el contador y una línea mal escrita detiene toda la carga.

**Laia Claramunt** escribe tres cifras en la pizarra: leídas, aceptadas y rechazadas.

> «Estas cifras tienen que cuadrar siempre. Si entran veinte líneas, quiero saber qué ha pasado con las veinte, aunque alguna venga rota.
>
> Cada persona preparará un lote con su nombre y anunciará el resultado antes de ejecutarlo. Predecir primero y comprobar después: así sabremos si el programa hace lo correcto o simplemente hace algo. Y la tabla semanal solo cuenta a quien de verdad ha entrado».

#### 2. Fundamentos para elegir estructura

##### A. Comparación

| Criterio | Matriz | Colección `List` |
| :--- | :--- | :--- |
| Tamaño | Fijo al crearla | Crece y encoge |
| Acceso | Por índice | Por índice o recorrido |
| Primitivos | Los almacena directamente | Usa tipos envoltorio |
| Longitud | `length` | `size()` |
| Uso en la app QR | Rejilla de días y horas | Carnés e historial |

##### B. La forma del dato decide

```mermaid
flowchart TB
    D{"¿Conozco el tamaño<br/>de antemano?"}
    D -- "Sí, es una rejilla" --> M["int[][]<br/>mapa semanal"]
    D -- "No, varía" --> K{"¿Busco por clave?"}
    K -- "Sí, con reglas comunes" --> R["Repositorio de T"]
    K -- "No, importa el orden" --> L["List<br/>historial"]
```

Más adelante compararemos [`Set` y `Map`](https://docs.oracle.com/javase/tutorial/collections/interfaces/index.html) para evitar repetidos y localizar por clave sin recorrer toda la lista.

##### C. Datos derivados e invariantes

El mapa semanal se **deriva** del historial. Ambos deben actualizarse en la misma operación. Un **invariante** es una condición que siempre debe cumplirse:

* leídas = aceptadas + rechazadas;
* lecturas en el historial = total del mapa semanal.

##### D. Rechazo previsto o excepción

Un QR desconocido o revocado forma parte del funcionamiento normal de una puerta: se representa con un valor de retorno. Un `enum` de resultados es más informativo que un `boolean`, porque conserva el motivo y el compilador impide escribirlo mal. Las excepciones quedan para lo que rompe una operación, como un texto que no puede convertirse en fecha. Capturad el tipo concreto; un `catch (Exception e)` ocultaría también vuestros errores de programación.

##### E. Entradas defectuosas

Cada línea llega como `QR;fecha_y_hora`. `LocalDateTime.parse` lanza [`DateTimeParseException`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/format/DateTimeParseException.html) si el formato es erróneo; se captura **por línea** para que las demás continúen. El resultado esperado de cada línea lo calcula quien firma el lote, antes de ejecutar.

#### Laboratorio. Carga nominal de accesos

##### Paso 1. Reunir las piezas propias

Cada integrante parte de su versión de `MapaSemanal`, `Carne`, `Perfil` y `Repositorio` y añade el servicio siguiente en su repositorio personal.

##### Paso 2. Integrar catálogo, historial y mapa

```java title="pr/src/es/azahartech/caminas/negocio/CargaAccesos.java"
package es.azahartech.caminas.negocio;

import es.azahartech.caminas.modelo.Carne;
import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

public class CargaAccesos {

    public enum Resultado {
        ACEPTADA, FORMATO_ERRONEO, QR_DESCONOCIDO, QR_REVOCADO, FUERA_DE_HORARIO
    }

    private final Repositorio<Carne> carnes;
    private final MapaSemanal mapa = new MapaSemanal();
    private final List<String> historial = new ArrayList<>();

    public CargaAccesos(Repositorio<Carne> carnes) {
        this.carnes = carnes;
    }

    public Resultado procesar(String linea) {
        if (linea == null) {
            return Resultado.FORMATO_ERRONEO;
        }
        String[] campos = linea.split(";", -1);
        if (campos.length != 2) {
            return Resultado.FORMATO_ERRONEO;
        }

        LocalDateTime instante;
        try {
            instante = LocalDateTime.parse(campos[1].trim());
        } catch (DateTimeParseException e) {
            return Resultado.FORMATO_ERRONEO;
        }

        Optional<Carne> carne = carnes.buscar(campos[0].trim());
        if (carne.isEmpty()) {
            return Resultado.QR_DESCONOCIDO;
        }
        if (!carne.get().activo()) {
            return Resultado.QR_REVOCADO;
        }
        if (!mapa.registrar(instante)) {
            return Resultado.FUERA_DE_HORARIO;
        }
        historial.add(carne.get().idQr() + ";" + instante);
        return Resultado.ACEPTADA;
    }

    public int aceptadas() {
        return historial.size();
    }

    public boolean cuadraElMapa() {
        return historial.size() == mapa.totalSemana();
    }
}
```

El orden de las comprobaciones importa: el mapa solo se modifica cuando todas las anteriores han pasado.

Seguid el recorrido de una línea de principio a fin:

1. `split(";", -1)` conserva los campos vacíos del final, de modo que `QR-7F3A;` produce dos campos y falla al interpretar la fecha.
2. La fecha se valida antes de consultar el catálogo: una línea ilegible se clasifica siempre como formato erróneo.
3. El repositorio devuelve un `Optional`; el caso vacío se atiende antes de usar `get()`.
4. `mapa.registrar` valida el día y la hora. Si devuelve `false`, tampoco se escribe en el historial.

Una línea puede tener varios defectos, pero recibe un solo resultado: el de la primera comprobación que falla. Predecid qué devuelve un carné revocado que además llega en sábado y comprobadlo.

##### Paso 3. Declarar el lote y predecirlo

```java title="pr/src/es/azahartech/caminas/presentacion/LoteNerea.java"
package es.azahartech.caminas.presentacion;

import java.util.List;

public final class LoteNerea {

    private LoteNerea() {
    }

    public static List<String> lineas() {
        return List.of(
                "QR-7F3A;2027-01-11T08:05",
                "QR-9C1D;2027-01-11T08:07",
                "QR-0B00;2027-01-11T08:09",
                "QR-XXXX;2027-01-11T08:10",
                "QR-7F3A;2027-01-11T23:00",
                "QR-7F3A;ayer por la mañana");
    }
}
```

```java title="pr/src/es/azahartech/caminas/presentacion/DemoCarga.java"
package es.azahartech.caminas.presentacion;

import es.azahartech.caminas.modelo.Carne;
import es.azahartech.caminas.modelo.Perfil;
import es.azahartech.caminas.negocio.CargaAccesos;
import es.azahartech.caminas.negocio.Repositorio;

public class DemoCarga {

    public static void main(String[] args) {
        Repositorio<Carne> carnes = new Repositorio<>(Carne::idQr);
        carnes.guardar(new Carne("QR-7F3A", "ALU-001", Perfil.ALUMNADO, true));
        carnes.guardar(new Carne("QR-9C1D", "DOC-004", Perfil.PROFESORADO, true));
        carnes.guardar(new Carne("QR-0B00", "VIS-002", Perfil.VISITA, false));

        CargaAccesos carga = new CargaAccesos(carnes);
        int leidas = 0;
        int rechazadas = 0;
        for (String linea : LoteNerea.lineas()) {
            leidas++;
            CargaAccesos.Resultado resultado = carga.procesar(linea);
            if (resultado != CargaAccesos.Resultado.ACEPTADA) {
                rechazadas++;
            }
            System.out.println(linea + " -> " + resultado);
        }

        System.out.printf("Leídas: %d | Aceptadas: %d | Rechazadas: %d%n",
                leidas, carga.aceptadas(), rechazadas);
        System.out.println("Mapa coherente: " + carga.cuadraElMapa());
    }
}
```

La predicción de Nerea es 6 leídas, 2 aceptadas y 4 rechazadas: una revocada, una desconocida, una fuera de horario y una con formato erróneo.

##### Paso 4. Preparar tu lote y revisar el de otra persona

Crea `LoteTuNombre.java` con al menos seis líneas, incluidos un caso de cada uno de los cinco resultados. Escribe la predicción y sustituye `LoteNerea` en tu demo. Cada integrante diseña además un caso límite:

| Integrante de ejemplo | Caso límite propio | La revisa |
| :--- | :--- | :--- |
| Nerea, coordinación | Entradas a las 08:00 y 21:59 | Marc |
| Marc, portavocía | QR en minúsculas y con espacios | Hugo o Aitana |
| Hugo, material | Lectura de sábado | Aitana |
| Aitana, secretaría | Línea vacía y línea con tres campos | Nerea |

En equipos de tres, Aitana revisa a Marc. Sentaos ante un mismo ordenador y ejecutad cada lote sobre la demo de quien lo revisa. Si el resultado cambia, buscad la diferencia entre ambas versiones y anotadla para la base común del equipo.

!!! warning "Una línea rota no detiene la carga"
    No envuelvas todo el bucle en un `try-catch`: las líneas posteriores quedarían sin procesar.

Ten en cuenta que esta versión acepta dos lecturas seguidas del mismo QR. Qué margen convierte una segunda lectura en repetida es una decisión que debe validarse con el cliente; anotadla como pendiente y no fijéis un valor por vuestra cuenta.

| Síntoma al cargar | Causa probable | Cómo corregirlo |
| :--- | :--- | :--- |
| Aceptadas mayor que el total del mapa | Se escribe el historial antes de validar | Registrar primero en el mapa |
| Todos los QR son desconocidos | El catálogo de la demo está vacío | Cargar los carnés antes del bucle |
| Las rechazadas no cuadran | Solo se cuentan algunos resultados | Contar todo lo que no sea `ACEPTADA` |
| La carga se interrumpe | Falta capturar el formato de fecha | Capturar la excepción dentro de `procesar` |

##### Paso 5. Contrastar en grupo-aula

Cada portavocía presenta las tres cifras de un lote y **no desvela los motivos**. Otro equipo propone qué línea podría producir cada rechazo; después se ejecuta y se compara.

Cerrad la puesta en común con una pregunta para todos los equipos: si mañana hubiera que guardar también las lecturas rechazadas, ¿qué estructura añadiríais y qué invariante cambiaría? La portavocía recoge una propuesta y justifica el tamaño, la forma de acceso y los datos mínimos.

**Transferencia a la bolsa:** combina en tu proyecto una matriz de recuento, un repositorio y una carga de líneas inventadas con sus invariantes.

Antes de confirmar, haz una última comprobación de regresión: ejecuta de nuevo las demos del mapa, del catálogo y del repositorio. La integración no debe haber cambiado sus resultados. Si has tocado alguna clase para que encajen las piezas, explica el cambio a tu revisor o revisora y repite los casos límite de esa clase. Revisa en la ventana de confirmación que no aparecen archivos compilados ni carpetas del IDE y que todos los lotes contienen únicamente datos inventados.

##### Paso 6. Documentar y confirmar

Completa tu fila en la evidencia y confirma con `Ctrl+K`, mensaje `feat(pr): cargar lote nominal de accesos`; después usa **Commit and Push**.

```markdown title="pr/docs/sprint5-carga.md"
# Carga nominal: app de control de acceso mediante QR

| Autor/a | Archivo | Leídas / aceptadas / rechazadas previstas | Obtenidas | Revisor/a | Estado |
| :--- | :--- | :---: | :---: | :--- | :--- |
| Nerea | LoteNerea.java | 6 / 2 / 4 | 6 / 2 / 4 | Marc | Cuadra |

## Decisión sobre estructuras

Usamos `int[][]` para la rejilla fija de días y horas, `Repositorio<Carne>`
para los carnés y `List<String>` para el historial, que crece con cada entrada.
```

#### Cierre y entregables del día

=== "Equipo de 3 miembros"

    | Autor/a | Tarea y archivo | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Lote propio y límites horarios | Portavoz | Cifras cuadradas |
    | Portavoz | Lote propio y normalización | Secretario | Cifras cuadradas |
    | Secretario | Lote propio y líneas defectuosas | Coordinador | Cifras cuadradas |

=== "Equipo de 4 miembros"

    | Autor/a | Tarea y archivo | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Lote propio y límites horarios | Portavoz | Cifras cuadradas |
    | Portavoz | Lote propio y normalización | Resp. material | Cifras cuadradas |
    | Resp. material | Lote propio y fin de semana | Secretario | Cifras cuadradas |
    | Secretario | Lote propio y líneas defectuosas | Coordinador | Cifras cuadradas |

- [ ] Leídas es igual a aceptadas más rechazadas.
- [ ] El historial coincide con el total del mapa.
- [ ] Ninguna línea defectuosa interrumpe la carga.
- [ ] Puedo justificar cuándo uso matriz, lista o repositorio.

!!! info "Única entrega en el aula virtual"
    El equipo entrega **una sola vez para todo el sprint** la URL de su repositorio compartido. No se entregan archivos sueltos ni enlaces a confirmaciones. Los lotes y `pr/docs/sprint5-carga.md` deben residir en ese repositorio.

---

## Semana 14. Conjuntos, mapas y expresiones regulares

### Día 52 - 2 sesiones

#### Teoría. Conjuntos para no repetir identificadores

#### 1. Caso guía en AzaharTech

Lunes 18 de enero de 2027, sede de **AzaharTech** en Castellón de la Plana. La puerta de pruebas del **IES El Caminàs** ha enviado el registro de la mañana a la app de control de acceso mediante QR: hay identificadores repetidos porque algunas personas acercaron el móvil dos veces.

**Pau Ferrer** filtra los repetidos con una lista y dos bucles anidados. **Alba Torres** prueba con `qr-7f3a` y `QR-7F3A ` y el filtro los cuenta como dos carnés distintos.

**Laia Claramunt** escribe en la pizarra «¿qué significa ser el mismo?»:

> «Antes de quitar repetidos hay que decidir cuándo dos cosas son iguales. Para nosotros, mayúsculas y espacios no convierten un carné en otro.
>
> Quiero saber cuántos carnés distintos han pasado, cuáles se han repetido, qué emitidos no se han usado y en qué franjas hubo actividad. Y no borréis el registro original: si el cliente pregunta por una lectura, tenemos que poder enseñarla».

#### 2. Fundamentos de conjuntos

##### A. El contrato `Set`

[`Set`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Set.html) es una colección **sin elementos repetidos**. `add` devuelve `false` si ya había uno igual, y `contains` responde si existe sin que tengamos que escribir el recorrido.

##### B. Tres implementaciones

| Implementación | Orden al recorrer | Cuándo usarla en la app QR |
| :--- | :--- | :--- |
| `HashSet` | No garantizado | Comprobar pertenencia |
| `LinkedHashSet` | Orden de inserción | Carnés según fueron llegando |
| `TreeSet` | Ordenado | Franjas de menor a mayor |

##### C. Contrato `equals` y `hashCode`

`HashSet` usa primero `hashCode` para elegir un compartimento y después `equals` para confirmar la igualdad. La regla obligatoria, descrita en la [API de `Object`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html), es: **si dos objetos son iguales según `equals`, tienen el mismo `hashCode`**. Lo contrario no se exige.

```mermaid
flowchart LR
    A["add(codigo)"] --> H["hashCode:<br/>elegir compartimento"]
    H --> E{"¿Hay un elemento<br/>equals?"}
    E -- "Sí" --> F["Devuelve false"]
    E -- "No" --> T["Guarda y devuelve true"]
```

Un `record` genera ambos métodos a partir de sus componentes. En una clase propia se escriben juntos y usando los mismos atributos.

##### D. Igualdad estable

Un elemento guardado en un `HashSet` no debe cambiar los atributos que intervienen en `hashCode`: quedaría en un compartimento equivocado y `contains` no lo encontraría. Por eso nuestras claves son inmutables.

Dos objetos distintos pueden compartir `hashCode`, lo que se llama colisión. El conjunto sigue siendo correcto porque `equals` decide, pero muchas colisiones lo hacen lento. Por eso `Objects.hash` utiliza los mismos atributos que definen la igualdad y no un número fijo.

##### E. Operaciones entre conjuntos

| Pregunta | Operación | Resultado sobre una copia |
| :--- | :--- | :--- |
| ¿Quién está en alguno de los dos? | `addAll` | Unión |
| ¿Quién está en ambos? | `retainAll` | Intersección |
| ¿Quién está en el primero y no en el segundo? | `removeAll` | Diferencia |

Las tres modifican el conjunto que recibe la llamada. El orden importa en la diferencia: emitidos menos presentados no responde lo mismo que presentados menos emitidos.

#### Laboratorio. Lecturas únicas y franjas ocupadas

##### Paso 1. Llevar la base al repositorio compartido

El repositorio de equipo ya existe, con estructura Maven. Cada integrante crea en **GitHub Projects** una tarjeta convertida en *issue*, actualiza su copia con `Ctrl+T`, crea una rama `feature/nombre-conjuntos` desde **IntelliJ IDEA** e incorpora su parte de la semana anterior en `src/main/java/es/azahartech/caminas/`:

| Integrante de ejemplo | Archivos que incorpora |
| :--- | :--- |
| Nerea, coordinación | `modelo/Perfil.java` y `modelo/Carne.java` |
| Marc, portavocía | `negocio/Repositorio.java` y `negocio/Listas.java` |
| Hugo, material | `negocio/MapaSemanal.java` |
| Aitana, secretaría | `negocio/CatalogoCarnes.java` |

En equipos de tres, Aitana incorpora también `MapaSemanal.java`, que no requiere cambios. Además, cada integrante añade en su rama su lote, su demo y su fila de `pr/docs/sprint5-carga.md`; `CargaAccesos.java` lo aporta quien incorpora `MapaSemanal.java`. Las ramas se integran cuando su revisión esté aprobada.

##### Paso 2. Definir cuándo dos códigos son iguales

```java title="src/main/java/es/azahartech/caminas/modelo/CodigoQr.java"
package es.azahartech.caminas.modelo;

import java.util.Objects;

/** Identificador opaco normalizado. */
public final class CodigoQr {

    private final String valor;

    public CodigoQr(String texto) {
        if (texto == null || texto.isBlank()) {
            throw new IllegalArgumentException("El código QR está vacío");
        }
        this.valor = texto.trim().toUpperCase();
    }

    @Override
    public boolean equals(Object otro) {
        if (this == otro) {
            return true;
        }
        return otro instanceof CodigoQr codigo && valor.equals(codigo.valor);
    }

    @Override
    public int hashCode() {
        return Objects.hash(valor);
    }

    @Override
    public String toString() {
        return valor;
    }
}
```

Al normalizar en el constructor, `equals` y `hashCode` trabajan siempre sobre el mismo texto.

##### Paso 3. Registrar sin duplicar

```java title="src/main/java/es/azahartech/caminas/modelo/Franja.java"
package es.azahartech.caminas.modelo;

import java.time.DayOfWeek;

public record Franja(DayOfWeek dia, int hora) {

    public Franja {
        if (dia == null || hora < 0 || hora > 23) {
            throw new IllegalArgumentException("Franja no válida");
        }
    }
}
```

```java title="src/main/java/es/azahartech/caminas/negocio/ControlDuplicados.java"
package es.azahartech.caminas.negocio;

import es.azahartech.caminas.modelo.CodigoQr;
import es.azahartech.caminas.modelo.Franja;
import java.time.LocalDateTime;
import java.util.Comparator;
import java.util.HashSet;
import java.util.LinkedHashSet;
import java.util.Set;
import java.util.TreeSet;

public class ControlDuplicados {

    private final Set<CodigoQr> presentados = new LinkedHashSet<>();
    private final Set<CodigoQr> repetidos = new LinkedHashSet<>();
    private final Set<Franja> franjas = new HashSet<>();

    /** Devuelve true solo la primera vez que aparece el código. */
    public boolean registrar(String texto, LocalDateTime instante) {
        if (instante == null) {
            throw new IllegalArgumentException("Falta el instante de lectura");
        }
        CodigoQr codigo = new CodigoQr(texto);
        franjas.add(new Franja(instante.getDayOfWeek(), instante.getHour()));
        boolean nuevo = presentados.add(codigo);
        if (!nuevo) {
            repetidos.add(codigo);
        }
        return nuevo;
    }

    public Set<CodigoQr> presentados() {
        return new LinkedHashSet<>(presentados);
    }

    public Set<CodigoQr> repetidos() {
        return new LinkedHashSet<>(repetidos);
    }

    public Set<CodigoQr> sinUsar(Set<CodigoQr> emitidos) {
        Set<CodigoQr> diferencia = new LinkedHashSet<>(emitidos);
        diferencia.removeAll(presentados);
        return diferencia;
    }

    public Set<Franja> franjasOrdenadas() {
        Set<Franja> ordenadas = new TreeSet<>(
                Comparator.comparing(Franja::dia).thenComparingInt(Franja::hora));
        ordenadas.addAll(franjas);
        return ordenadas;
    }
}
```

`sinUsar` trabaja sobre una copia: `removeAll` modifica el conjunto que lo recibe y no debe vaciar los emitidos de quien llama. El `Comparator` indica a `TreeSet` que ordene por día y después por hora.

Leed el resto del código con vuestra pareja de revisión:

1. `presentados` usa `LinkedHashSet` para mostrar los carnés en el orden en que llegaron por primera vez.
2. `add` hace dos trabajos: guarda y avisa de si era nuevo. No hace falta llamar antes a `contains`.
3. La franja se anota aunque el código sea repetido; al ser otro `Set`, no se duplica.
4. Los métodos devuelven copias, de modo que vaciar el resultado no altera el control.

Ojo con `TreeSet`: considera repetidos dos elementos cuando su comparador devuelve `0`, sin consultar `equals`. Si el comparador solo mirase el día, quedaría una única franja por jornada.

##### Paso 4. Predecir y ejecutar

```java title="src/main/java/es/azahartech/caminas/presentacion/DemoConjuntos.java"
package es.azahartech.caminas.presentacion;

import es.azahartech.caminas.modelo.CodigoQr;
import es.azahartech.caminas.negocio.ControlDuplicados;
import java.time.LocalDateTime;
import java.util.Set;

public class DemoConjuntos {

    public static void main(String[] args) {
        ControlDuplicados control = new ControlDuplicados();
        control.registrar("QR-9C1D", LocalDateTime.parse("2027-01-18T09:02"));
        control.registrar("qr-7f3a", LocalDateTime.parse("2027-01-18T08:01"));
        control.registrar(" QR-7F3A ", LocalDateTime.parse("2027-01-18T08:02"));

        Set<CodigoQr> emitidos = Set.of(
                new CodigoQr("QR-7F3A"), new CodigoQr("QR-9C1D"),
                new CodigoQr("QR-0B00"));

        System.out.println("Distintos: " + control.presentados());
        System.out.println("Repetidos: " + control.repetidos());
        System.out.println("Sin usar: " + control.sinUsar(emitidos));
        System.out.println("Franjas: " + control.franjasOrdenadas());

        try {
            control.registrar("  ", LocalDateTime.parse("2027-01-18T10:00"));
        } catch (IllegalArgumentException e) {
            System.out.println("Lectura rechazada: " + e.getMessage());
        }
    }
}
```

Antes de ejecutar, anota la predicción: dos códigos distintos, `QR-7F3A` repetido, `QR-0B00` sin usar y dos franjas, con las 08:00 delante de las 09:00.

Después, comenta temporalmente `hashCode` en `CodigoQr` y ejecuta varias veces. Observa que los duplicados dejan de detectarse aunque `equals` siga intacto, explica el motivo y recupera el método.

!!! warning "Repetido no siempre es indebido"
    Este conjunto cuenta carnés distintos. Decidir si una segunda lectura es una nueva entrada depende del tiempo transcurrido y ese margen debe validarse con el cliente. No elimines registros del historial por estar repetidos.

##### Paso 5. Añadir una operación propia

| Integrante de ejemplo | Operación en `ControlDuplicados` | La revisa |
| :--- | :--- | :--- |
| Nerea, coordinación | `desconocidos(emitidos)`: presentados no emitidos | Marc |
| Marc, portavocía | `comunesCon(otroControl)`: intersección con `retainAll` | Hugo o Aitana |
| Hugo, material | `horasDe(DayOfWeek dia)` en un `TreeSet<Integer>` | Aitana |
| Aitana, secretaría | `soloUnaVez()`: presentados menos repetidos | Nerea |

En equipos de tres, Aitana revisa a Marc. Cada operación devuelve un conjunto nuevo y se demuestra con un resultado vacío y otro con datos.

Antes de programar, resolved la operación a mano con dos círculos en **Draw.io Desktop** o en papel, colocando códigos inventados en cada zona. Esa predicción es la que se comprueba en la demo.

| Síntoma | Causa probable | Cómo corregirlo |
| :--- | :--- | :--- |
| Entran dos códigos iguales | Falta `hashCode` | Sobrescribir ambos métodos |
| El original queda vacío | Se operó sin copiar | Crear un `LinkedHashSet` nuevo |
| `UnsupportedOperationException` | Se modifica un `Set.of` | Copiarlo antes de operar |
| Faltan franjas al ordenar | El comparador empata | Comparar también la hora |

Quien revisa intenta modificar desde la demo el conjunto devuelto y vuelve a consultar: el control no debe haber cambiado.

##### Paso 6. Revisar y confirmar

Comprobad en grupo-aula: cada portavocía plantea qué significa «el mismo» para un dato de su proyecto y otro equipo busca un caso que rompa la definición.

**Transferencia a la bolsa:** elige un identificador de tu proyecto, define su igualdad y usa operaciones de conjuntos para responder a dos preguntas reales.

Confirma en tu rama con `Ctrl+K`, mensaje `feat(pr): detectar lecturas repetidas con conjuntos` y `Refs #n` en el cuerpo, y usa **Commit and Push**. La integración en `main` pasa por la *pull request* revisada según el flujo del equipo.

#### Cierre y entregables del día

=== "Equipo de 3 miembros"

    | Autor/a | *Issue* y tarea | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Códigos desconocidos | Portavoz | Rama publicada |
    | Portavoz | Códigos comunes | Secretario | Rama publicada |
    | Secretario | Lecturas únicas | Coordinador | Rama publicada |

=== "Equipo de 4 miembros"

    | Autor/a | *Issue* y tarea | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Códigos desconocidos | Portavoz | Rama publicada |
    | Portavoz | Códigos comunes | Resp. material | Rama publicada |
    | Resp. material | Horas de un día | Secretario | Rama publicada |
    | Secretario | Lecturas únicas | Coordinador | Rama publicada |

- [ ] `equals` y `hashCode` usan el mismo atributo normalizado.
- [ ] Mayúsculas y espacios no generan carnés nuevos.
- [ ] Ninguna operación modifica los conjuntos recibidos.
- [ ] Mi *issue*, mi rama y mi revisora o revisor están identificados.

!!! info "Única entrega en el aula virtual"
    La URL del repositorio compartido del equipo, una sola vez para todo el sprint. Ramas, *issues* y evidencias se consultan dentro de él.

### Día 53 - 2 sesiones

#### Teoría. Mapas para buscar y contar por clave

#### 1. Caso guía en AzaharTech

Martes 19 de enero de 2027, sede de **AzaharTech** en Castellón de la Plana. Conserjería del **IES El Caminàs** pregunta a través de la app de control de acceso mediante QR cuántas veces se ha leído cada código y qué puerta soporta más tráfico.

**Alba Torres** recorre todo el historial cada vez que le piden un recuento. **Pau Ferrer** propone dos listas paralelas, una con códigos y otra con totales, y en la primera prueba las posiciones se desajustan: un carné aparece con las entradas de otro.

**Laia Claramunt** tacha las dos listas:

> «Si la pregunta es "dame lo de este código", la estructura debe responder a partir del código. Dos listas que hay que mantener alineadas a mano acabarán desalineadas.
>
> Necesito recuentos por carné, lecturas agrupadas por puerta y la ficha de un carné al instante. Cuando un código no exista, decid cero o desconocido; nunca os inventéis un dato ni dejéis que la pantalla se quede en blanco».

#### 2. Fundamentos de mapas

##### A. Clave y valor

Un [`Map`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html) asocia cada **clave única** con un valor. No hereda de `Collection`. [`HashMap`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html) no garantiza el orden y, como `HashSet`, depende de `equals` y `hashCode` en las claves.

##### B. Operaciones de consulta y escritura

| Operación | Efecto | Uso en la app QR |
| :--- | :--- | :--- |
| `put(k, v)` | Guarda o sustituye | Actualizar una ficha |
| `putIfAbsent(k, v)` | Guarda solo si falta | Alta sin pisar |
| `get(k)` | Valor o `null` | Localizar un carné |
| `getOrDefault(k, d)` | Valor o alternativa | Recuento de un código sin lecturas |
| `merge(k, v, f)` | Inserta o combina | Sumar una lectura |
| `computeIfAbsent(k, f)` | Crea el valor si falta | Lista de una puerta |

##### C. Tres vistas para recorrer

```mermaid
flowchart TB
    M["Map de accesos por QR"] --> K["keySet:<br/>códigos"]
    M --> V["values:<br/>recuentos"]
    M --> E["entrySet:<br/>código y recuento"]
```

Si necesitas clave y valor, recorre `entrySet`; hacer `get` dentro de un bucle sobre `keySet` repite la búsqueda. Las tres son **vistas** del mapa: borrar en ellas borra en el original.

##### D. Funciones como argumento

`merge(codigo, 1, Integer::sum)` significa: si no existe, guarda `1`; si existe, suma el valor anterior y `1`. `computeIfAbsent(punto, clave -> new ArrayList<>())` usa una expresión lambda que solo se ejecuta cuando falta la clave y devuelve la lista, nueva o existente.

##### E. Elegir la clave

Una buena clave es única, estable y conocida por quien pregunta. El identificador QR cumple las tres condiciones para localizar un carné; el perfil no sirve como clave de fichas porque lo comparten muchas personas, aunque sí como clave de un recuento. La clave tampoco debe cambiar mientras está en el mapa.

`get` devuelve `null` tanto si falta la clave como si tiene asociado `null`. Cuando esa diferencia importe, usad `containsKey`; en este diseño no guardamos valores nulos.

##### F. Elegir la implementación

| Implementación | Orden de las claves | Cuándo usarla en la app QR |
| :--- | :--- | :--- |
| `HashMap` | Sin garantía | Buscar la ficha de un código |
| `LinkedHashMap` | Orden de inserción | Listar puertas tal como se dieron de alta |
| `TreeMap` | Orden de las claves | Informe ordenado por código |

Las tres cumplen el contrato `Map`, así que el resto del programa puede declarar la interfaz y decidir la clase solo al construirla. No elijáis una ordenada «por si acaso»: justificad qué salida necesita ese orden.

#### Laboratorio. Índices y recuentos de accesos

##### Paso 1. Abrir tu tarea

Crea tu *issue* en **GitHub Projects** y la rama `feature/nombre-mapas`. Si ayer quedó pendiente tu *pull request*, ábrela ahora y pide revisión antes de empezar; necesitas `Carne` y `Perfil` integrados en `main`.

##### Paso 2. Modelar la lectura

```java title="src/main/java/es/azahartech/caminas/modelo/Lectura.java"
package es.azahartech.caminas.modelo;

import java.time.LocalDateTime;

public record Lectura(String idQr, String punto, LocalDateTime instante) {

    public Lectura {
        if (idQr == null || idQr.isBlank() || punto == null || punto.isBlank()
                || instante == null) {
            throw new IllegalArgumentException("Lectura incompleta");
        }
        idQr = idQr.trim().toUpperCase();
        punto = punto.trim().toUpperCase();
    }
}
```

##### Paso 3. Construir el índice

```java title="src/main/java/es/azahartech/caminas/negocio/IndiceAccesos.java"
package es.azahartech.caminas.negocio;

import es.azahartech.caminas.modelo.Carne;
import es.azahartech.caminas.modelo.Lectura;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class IndiceAccesos {

    private final Map<String, Carne> carnes = new HashMap<>();
    private final Map<String, Integer> lecturasPorQr = new HashMap<>();
    private final Map<String, List<Lectura>> lecturasPorPunto = new HashMap<>();

    public boolean alta(Carne carne) {
        return carne != null && carnes.putIfAbsent(carne.idQr(), carne) == null;
    }

    /** Solo anota lecturas de carnés dados de alta. */
    public boolean anotar(Lectura lectura) {
        if (lectura == null || !carnes.containsKey(lectura.idQr())) {
            return false;
        }
        lecturasPorQr.merge(lectura.idQr(), 1, Integer::sum);
        lecturasPorPunto
                .computeIfAbsent(lectura.punto(), clave -> new ArrayList<>())
                .add(lectura);
        return true;
    }

    public int totalDe(String idQr) {
        return lecturasPorQr.getOrDefault(idQr, 0);
    }

    public List<Lectura> enPunto(String punto) {
        return List.copyOf(lecturasPorPunto.getOrDefault(punto, List.of()));
    }

    /** Devuelve el código con más lecturas, o una cadena vacía sin datos. */
    public String qrMasLeido() {
        String mejor = "";
        int maximo = 0;
        for (Map.Entry<String, Integer> entrada : lecturasPorQr.entrySet()) {
            if (entrada.getValue() > maximo) {
                mejor = entrada.getKey();
                maximo = entrada.getValue();
            }
        }
        return mejor;
    }
}
```

`putIfAbsent` devuelve el valor anterior: si es `null`, la clave no existía y el alta se ha realizado. `getOrDefault` evita que un código sin lecturas provoque un error al convertir `null` en `int`.

Seguid en una tabla cómo evolucionan los mapas con tres lecturas:

| Lectura anotada | `lecturasPorQr` | Tamaño de la lista de `P1` |
| :--- | :--- | :---: |
| `QR-7F3A` en `P1` | `QR-7F3A=1` | 1 |
| `QR-7F3A` en `N1` | `QR-7F3A=2` | 1 |
| `QR-9C1D` en `P1` | `QR-7F3A=2`, `QR-9C1D=1` | 2 |

Los dos mapas de lecturas solo se escriben en `anotar`, después de comprobar el carné: así nunca cuentan cosas distintas. Las claves llegan normalizadas porque `Carne` y `Lectura` las convierten a mayúsculas al construirse; las consultas, en cambio, esperan el texto ya normalizado. Probad `totalDe("qr-7f3a")`, observad el `0` y decidid con quien revisa si la consulta debe normalizar también.

##### Paso 4. Comprobar resultados

```java title="src/main/java/es/azahartech/caminas/presentacion/DemoMapas.java"
package es.azahartech.caminas.presentacion;

import es.azahartech.caminas.modelo.Carne;
import es.azahartech.caminas.modelo.Lectura;
import es.azahartech.caminas.modelo.Perfil;
import es.azahartech.caminas.negocio.IndiceAccesos;
import java.time.LocalDateTime;

public class DemoMapas {

    public static void main(String[] args) {
        IndiceAccesos indice = new IndiceAccesos();
        indice.alta(new Carne("QR-7F3A", "ALU-001", Perfil.ALUMNADO, true));
        indice.alta(new Carne("QR-9C1D", "DOC-004", Perfil.PROFESORADO, true));

        LocalDateTime ocho = LocalDateTime.parse("2027-01-19T08:00");
        indice.anotar(new Lectura("QR-7F3A", "P1", ocho));
        indice.anotar(new Lectura("qr-7f3a", "N1", ocho.plusHours(3)));
        indice.anotar(new Lectura("QR-9C1D", "P1", ocho.plusMinutes(4)));

        System.out.println("QR-7F3A: " + indice.totalDe("QR-7F3A"));
        System.out.println("QR-0B00: " + indice.totalDe("QR-0B00"));
        System.out.println("En P1: " + indice.enPunto("P1").size());
        System.out.println("En T1: " + indice.enPunto("T1").size());
        System.out.println("Más leído: " + indice.qrMasLeido());
        System.out.println("Desconocido: "
                + indice.anotar(new Lectura("QR-FFFF", "P1", ocho)));
    }
}
```

Predice la salida: `2`, `0`, `2`, `0`, `QR-7F3A` y `false`. Ejecuta después con **Debug**, detente en `merge` y observa cómo cambia cada mapa.

!!! danger "Cuidado con `get` y los tipos primitivos"
    `int total = lecturasPorQr.get("QR-0B00");` lanza `NullPointerException`. Usa `getOrDefault` o comprueba el `null`.

##### Paso 5. Ampliar con tu consulta

| Integrante de ejemplo | Consulta en `IndiceAccesos` | La revisa |
| :--- | :--- | :--- |
| Nerea, coordinación | `puntoMasUsado()` con `entrySet` | Marc |
| Marc, portavocía | `lecturasPorPerfil()` con `merge` | Hugo o Aitana |
| Hugo, material | `qrSinLecturas()` a partir de `keySet` | Aitana |
| Aitana, secretaría | `ultimaLecturaDe(String idQr)` | Nerea |

En equipos de tres, Aitana revisa a Marc. Para `qrSinLecturas`, copia `carnes.keySet()` en un `HashSet` antes de usar `removeAll`: hacerlo sobre la vista borraría carnés. Decide y documenta qué devuelve tu consulta sin datos y en caso de empate.

Escribe la firma y un Javadoc breve antes del cuerpo. Quien revisa comprueba tres situaciones: índice vacío, una sola lectura y dos resultados empatados. Como `HashMap` no garantiza orden, un empate resuelto «por el primero que salga» no es una regla: desempata, por ejemplo, con `compareTo` entre las claves.

| Síntoma | Causa probable | Cómo corregirlo |
| :--- | :--- | :--- |
| El recuento se queda en `1` | Se usa `put` con un valor fijo | Usar `merge` |
| Desaparecen lecturas de una puerta | Se crea la lista cada vez | Usar `computeIfAbsent` |
| `ConcurrentModificationException` | Se borra del mapa al recorrerlo | Usar `removeIf` sobre la vista |

##### Paso 6. Contrastar, transferir y confirmar

Antes de la puesta en común, ejecutad la demo con **Debug** en **IntelliJ IDEA** y detened la ejecución dentro de `anotar`. En la vista de variables, desplegad `lecturasPorQr` y `lecturasPorPunto` tras cada lectura y comparad su contenido con la tabla que habéis predicho. Probad además tres situaciones límite:

1. Dar de alta dos veces el mismo identificador y comprobar que se conserva la primera ficha.
2. Anotar un código que no existe y verificar que ningún recuento cambia.
3. Preguntar por una puerta sin lecturas y comprobar que la respuesta es `0`, no una excepción.

Quien revisa anota en la *pull request* cuál de estas situaciones ha probado con la consulta nueva y qué resultado obtuvo.

Cada portavocía enseña al grupo-aula su clave elegida. Otro equipo intenta encontrar dos elementos reales que la compartirían.

**Transferencia a la bolsa:** crea un índice por identificador y un recuento por categoría en tu proyecto, y justifica qué es clave y qué es valor.

Confirma en tu rama con `Ctrl+K`, mensaje `feat(pr): indexar y contar lecturas con mapas` y `Refs #n`, usa **Commit and Push** y abre tu *pull request* para quien revisa.

#### Cierre y entregables del día

=== "Equipo de 3 miembros"

    | Autor/a | *Issue* y tarea | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Punto más usado | Portavoz | *Pull request* abierta |
    | Portavoz | Recuento por perfil | Secretario | *Pull request* abierta |
    | Secretario | Última lectura | Coordinador | *Pull request* abierta |

=== "Equipo de 4 miembros"

    | Autor/a | *Issue* y tarea | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Punto más usado | Portavoz | *Pull request* abierta |
    | Portavoz | Recuento por perfil | Resp. material | *Pull request* abierta |
    | Resp. material | Códigos sin lecturas | Secretario | *Pull request* abierta |
    | Secretario | Última lectura | Coordinador | *Pull request* abierta |

- [ ] No mantengo listas paralelas.
- [ ] Una clave ausente produce un resultado previsto.
- [ ] Ninguna consulta modifica el índice.
- [ ] Puedo explicar `merge` y `computeIfAbsent` con un ejemplo.

!!! info "Única entrega en el aula virtual"
    La URL del repositorio compartido del equipo, una sola vez para todo el sprint. No se entregan archivos ni enlaces sueltos.

### Día 54 - 2 sesiones

#### Teoría. Expresiones regulares para validar entradas

#### 1. Caso guía en AzaharTech

Miércoles 20 de enero de 2027, sede de **AzaharTech** en Castellón de la Plana. El lector de la puerta del **IES El Caminàs** entrega texto a la app de control de acceso mediante QR, y en las pruebas han llegado líneas como `QR-7F3A;P1;2027-01-20T08:00`, `QR-7F;P1;mañana` y hasta la dirección de una página web.

**Pau Ferrer** encadena `length`, `startsWith` y `charAt` hasta que nadie puede leer la condición. **Alba Torres** demuestra que `QR-ZZZZ` supera todas las comprobaciones.

**Laia Claramunt** pide borrar la pantalla:

> «Todo lo que viene de fuera es sospechoso hasta que demuestre lo contrario. Describid la forma exacta que aceptamos y rechazad el resto antes de que llegue al catálogo.
>
> Quiero un único sitio donde estén definidos los formatos. Y recordad que tener buena forma no significa existir: un código impecable puede no haber sido emitido nunca, y una fecha con todos sus dígitos puede caer en un 30 de febrero».

#### 2. Fundamentos de expresiones regulares

##### A. Un patrón describe una forma

Una expresión regular indica qué secuencias de caracteres son válidas. La referencia es la [API de `Pattern`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/regex/Pattern.html).

| Elemento | Significado | Ejemplo |
| :--- | :--- | :--- |
| `[0-9A-F]` | Un carácter del conjunto | Dígito hexadecimal |
| `\d` | Un dígito | `7` |
| `{4}` | Exactamente cuatro | `\d{4}` |
| `ALU\|DOC` | Una alternativa | `DOC` |
| `(?<qr>...)` | Grupo con nombre | Extraer el código |

Dentro de una cadena Java la barra se duplica: `"\\d{4}"`.

##### B. `Pattern` y `Matcher`

[`Matcher`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/regex/Matcher.html) aplica un patrón compilado a un texto concreto.

```mermaid
flowchart LR
    P["Pattern<br/>se compila una vez"] --> M["Matcher<br/>con cada texto"]
    M --> Q{"matches"}
    Q -- "true" --> G["group por nombre"]
    Q -- "false" --> R["Rechazar la línea"]
```

##### C. `matches` frente a `find`

`matches` exige que **todo** el texto cumpla el patrón. `find` busca un fragmento, así que `XXQR-7F3AXX` pasaría. Para validar entradas usamos `matches`. `String.matches` es cómodo para un uso aislado, pero compila el patrón cada vez.

##### D. Forma y significado

La expresión regular comprueba la sintaxis. Que la fecha exista lo decide `LocalDateTime.parse`, y que el carné esté emitido lo decide el catálogo. Los grupos solo pueden leerse después de una coincidencia correcta; en otro caso, `group` lanza `IllegalStateException`.

##### E. Cuantificadores y caracteres especiales

`?` indica cero o una vez, `+` una o más y `*` cero o más. En una entrada con formato cerrado, preferid cantidades exactas como `{3}`: un `+` aceptaría referencias de cualquier longitud. El punto significa «cualquier carácter»; para exigir un punto real se escribe `\\.`. Los paréntesis agrupan alternativas y también capturan el texto coincidente.

##### F. El ciclo de `Pattern` y `Matcher`

| Elemento | Responsabilidad | Cuántos se crean |
| :--- | :--- | :--- |
| `Pattern` | Guarda la expresión compilada | Uno, como constante |
| `Matcher` | Compara un texto concreto | Uno por entrada |
| `group("qr")` | Recupera un fragmento con nombre | Solo tras coincidir |

Los nombres de grupo evitan depender de posiciones: si mañana añadís un campo al principio de la línea, `group("punto")` seguirá devolviendo la puerta, mientras que `group(2)` pasaría a señalar otra cosa.

##### G. Entradas que no son de fiar

Una línea puede llegar vacía, incompleta, con espacios o con caracteres inesperados, ya sea por un lector defectuoso o por un intento de engaño. El validador debe rechazarla sin lanzar excepciones inesperadas y sin corregir por su cuenta lo que no entiende. Los datos de ejemplo del repositorio son siempre inventados.

#### Laboratorio. Validador de formatos

##### Paso 1. Acordar ejemplos antes del patrón

Abre tu *issue* y la rama `feature/nombre-formatos`. En la mesa, escribid para cada formato tres textos válidos y tres inválidos:

| Dato | Forma acordada | Válido | Inválido |
| :--- | :--- | :--- | :--- |
| Código QR | `QR-` y cuatro hexadecimales | `QR-7F3A` | `QR-ZZZZ` |
| Referencia interna | Prefijo de colectivo y tres dígitos | `ALU-001` | `ALU-1` |
| Línea de lectura | `QR;punto;fecha_hora` | `QR-7F3A;P1;2027-01-20T08:00` | `QR-7F3A;P1` |

##### Paso 2. Centralizar los patrones

```java title="src/main/java/es/azahartech/caminas/negocio/Formatos.java"
package es.azahartech.caminas.negocio;

import es.azahartech.caminas.modelo.Lectura;
import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.Optional;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public final class Formatos {

    private static final String QR_REGEX = "QR-[0-9A-F]{4}";
    private static final Pattern QR = Pattern.compile(QR_REGEX);
    private static final Pattern REFERENCIA =
            Pattern.compile("(ALU|DOC|PAS|VIS)-\\d{3}");
    private static final Pattern LINEA = Pattern.compile(
            "(?<qr>" + QR_REGEX + ");(?<punto>[PNT]\\d);"
            + "(?<instante>\\d{4}-\\d{2}-\\d{2}T\\d{2}:\\d{2})");

    private Formatos() {
    }

    public static boolean esQr(String texto) {
        return texto != null && QR.matcher(texto).matches();
    }

    public static boolean esReferencia(String texto) {
        return texto != null && REFERENCIA.matcher(texto).matches();
    }

    public static Optional<Lectura> interpretar(String linea) {
        if (linea == null) {
            return Optional.empty();
        }
        Matcher matcher = LINEA.matcher(linea.trim().toUpperCase());
        if (!matcher.matches()) {
            return Optional.empty();
        }
        try {
            return Optional.of(new Lectura(
                    matcher.group("qr"),
                    matcher.group("punto"),
                    LocalDateTime.parse(matcher.group("instante"))));
        } catch (DateTimeParseException e) {
            return Optional.empty();
        }
    }
}
```

`esQr` y `esReferencia` validan el texto tal cual; `interpretar` normaliza primero la línea completa porque el lector puede enviar minúsculas. Documentad esa diferencia en el Javadoc del equipo.

Leed el patrón de la línea por partes, de izquierda a derecha:

1. `(?<qr>...)` reutiliza `QR_REGEX`, por lo que el formato del código se define una sola vez.
2. `;` es un separador literal y obligatorio.
3. `(?<punto>[PNT]\\d)` acepta una puerta principal, norte o de talleres seguida de un dígito.
4. `(?<instante>...)` exige año, mes, día, `T`, hora y minutos, sin segundos.

Los `Pattern` son `static final`: se compilan una vez y se reutilizan. Cada llamada crea su propio `Matcher`, que guarda el estado de esa comparación. `interpretar` devuelve `Optional` y nunca `null`, así que quien llama está obligado a tratar el rechazo.

##### Paso 3. Recorrer casos límite

```java title="src/main/java/es/azahartech/caminas/presentacion/DemoFormatos.java"
package es.azahartech.caminas.presentacion;

import es.azahartech.caminas.negocio.Formatos;

public class DemoFormatos {

    public static void main(String[] args) {
        String[] codigos = {"QR-7F3A", "QR-ZZZZ", "QR-7F3A0", "qr-7f3a", ""};
        for (String codigo : codigos) {
            System.out.println("[" + codigo + "] " + Formatos.esQr(codigo));
        }
        System.out.println("Referencia: " + Formatos.esReferencia("ALU-001"));

        String[] lineas = {
            "qr-7f3a;p1;2027-01-20T08:00",
            "QR-7F3A;P1;2027-02-30T08:00",
            "QR-7F3A;P1",
            "XXQR-7F3A;P1;2027-01-20T08:00"
        };
        for (String linea : lineas) {
            System.out.println(linea + " -> "
                    + Formatos.interpretar(linea)
                            .map(lectura -> "válida en " + lectura.punto())
                            .orElse("rechazada"));
        }
    }
}
```

Solo el primer código y la primera línea deben aceptarse, además de la referencia. La segunda línea cumple el patrón, pero `parse` rechaza el 30 de febrero.

En IntelliJ IDEA, sitúa el cursor sobre un patrón, pulsa `Alt+Enter` y elige **Check RegExp** para probar textos sin ejecutar el programa.

##### Paso 4. Leer los grupos y diagnosticar

Poned un punto de interrupción en `interpretar`, dentro de **IntelliJ IDEA**, y seguid las cuatro líneas del lote. En **Evaluate expression** consultad `matcher.group("qr")`, `matcher.group("punto")` y `matcher.group("instante")` en la línea válida. En la línea con fecha imposible comprobaréis que el patrón coincide y que es `LocalDateTime.parse` quien la rechaza: anotad qué filtro descarta cada una.

| Línea | ¿Cumple el patrón? | Filtro que decide |
| :--- | :---: | :--- |
| Fecha y puerta correctas | Sí | Se acepta |
| 30 de febrero | Sí | Conversión de fecha |
| Falta el instante | No | `matches` |
| Texto delante del código | No | `matches` |

| Síntoma | Causa probable | Cómo corregirlo |
| :--- | :--- | :--- |
| `illegal escape character` | Barra sin duplicar | Escribir `\\d` |
| Se aceptan textos con basura | Se usa `find` | Usar `matches` |
| `No group with name` | El nombre no coincide | Revisar `(?<nombre>...)` |
| Ninguna minúscula se acepta | El conjunto es `A-F` | Normalizar antes de comparar |

!!! warning "No persigas todas las reglas con un patrón"
    Meses de 30 días o carnés revocados no se comprueban con expresiones regulares. Un patrón que nadie puede leer es un foco de errores.

##### Paso 5. Crear tu formato

Cada integrante añade un patrón y su método, con tres casos válidos y tres inválidos:

| Integrante de ejemplo | Formato propio | La revisa |
| :--- | :--- | :--- |
| Nerea, coordinación | Incidencia: `INC-0042` | Marc |
| Marc, portavocía | Horario: `08:00-14:30`, con dos grupos | Hugo o Aitana |
| Hugo, material | Lector: `LEC-AB0042` | Aitana |
| Aitana, secretaría | Visita: `VIS-002;2027-01-20`, con dos grupos | Nerea |

En equipos de tres, Aitana revisa a Marc. Quien revisa intenta colar un texto con caracteres delante, detrás y en el centro. Si un formato tiene buena forma pero significado imposible, como `29:99`, añadid la segunda comprobación en Java.

Construye tu patrón por etapas y prueba después de cada una: primero el prefijo literal, después los dígitos o letras y, al final, los grupos. Coloca el método en `Formatos` devolviendo `boolean` u `Optional`, sin imprimir mensajes: mostrar el resultado es tarea de la demo. Añade tus seis casos a una matriz de textos y recórrela con `for-each`, indicando junto a cada uno el resultado esperado. Como todos modificáis `Formatos`, actualizad la rama antes de pedir la integración y comprobad que los formatos ajenos siguen funcionando.

##### Paso 6. Compartir, transferir y confirmar

En grupo-aula, cada portavocía muestra un texto que su patrón rechaza y los demás adivinan la regla incumplida.

**Transferencia a la bolsa:** define dos formatos de entrada de tu proyecto, extrae datos mediante grupos y separa la validación de forma de la de significado.

Confirma con `Ctrl+K`, mensaje `feat(pr): validar formatos con expresiones regulares` y `Refs #n`, usa **Commit and Push** y abre tu *pull request*.

#### Cierre y entregables del día

=== "Equipo de 3 miembros"

    | Autor/a | *Issue* y tarea | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Formato de incidencia | Portavoz | Seis casos probados |
    | Portavoz | Formato de horario | Secretario | Seis casos probados |
    | Secretario | Formato de visita | Coordinador | Seis casos probados |

=== "Equipo de 4 miembros"

    | Autor/a | *Issue* y tarea | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Formato de incidencia | Portavoz | Seis casos probados |
    | Portavoz | Formato de horario | Resp. material | Seis casos probados |
    | Resp. material | Formato de lector | Secretario | Seis casos probados |
    | Secretario | Formato de visita | Coordinador | Seis casos probados |

- [ ] Valido el texto completo con `matches`.
- [ ] Los grupos se leen solo tras coincidir.
- [ ] La forma y el significado se comprueban por separado.
- [ ] Mis ejemplos son inventados.

!!! info "Única entrega en el aula virtual"
    La URL del repositorio compartido del equipo, una sola vez para todo el sprint. Los casos probados quedan versionados en él.

### Día 55 - 2 sesiones

#### Teoría. Combinar colecciones y formatos

#### 1. Caso guía en AzaharTech

Jueves 21 de enero de 2027, sede de **AzaharTech** en Castellón de la Plana. El **IES El Caminàs** entrega un fichero de ejemplo con la actividad de una mañana y pide que la app de control de acceso mediante QR explique qué ha ocurrido con cada línea.

**Alba Torres** ya valida los formatos y **Pau Ferrer** ya cuenta por puerta. Al unirlo todo, una línea repetida suma dos veces y el total por puertas no coincide con el historial.

**Laia Claramunt** dibuja una cadena de cuatro filtros:

> «Cada línea entra por un extremo y sale con una sola respuesta: aceptada o rechazada por un motivo concreto. Nada desaparece en silencio.
>
> Elegid cada estructura por la pregunta que responde y comprobad al final que las cifras cuadran. Si una línea llega dos veces idéntica, se cuenta una. Lo que no sepamos todavía sobre lecturas muy seguidas lo preguntamos al cliente; no lo decidimos nosotros a escondidas».

#### 2. Fundamentos de integración

##### A. Una estructura para cada pregunta

| Pregunta | Estructura | Clave o contenido |
| :--- | :--- | :--- |
| ¿Existe este carné? | `Map<String, Carne>` | Código QR |
| ¿He procesado ya esta lectura? | `Set<Lectura>` | Código, punto e instante |
| ¿Qué entró y en qué orden? | `List<Lectura>` | Historial |
| ¿Cuántas hubo por puerta? | `Map<String, Integer>` | Punto |
| ¿Tiene buena forma la línea? | Regex | Texto de entrada |

##### B. Orden de los filtros

```mermaid
flowchart TD
    L["Línea"] --> F{"¿Formato correcto?"}
    F -- "No" --> R1["FORMATO_ERRONEO"]
    F -- "Sí" --> C{"¿Carné conocido?"}
    C -- "No" --> R2["QR_DESCONOCIDO"]
    C -- "Sí" --> A{"¿Activo?"}
    A -- "No" --> R3["QR_REVOCADO"]
    A -- "Sí" --> D{"¿Ya procesada?"}
    D -- "Sí" --> R4["DUPLICADA"]
    D -- "No" --> OK["ACEPTADA"]
```

Primero se valida lo más básico. Solo una línea aceptada modifica historial y recuentos.

##### C. Igualdad que define el duplicado

`Lectura` es un `record`: dos objetos son iguales si coinciden código, punto e instante. `Set.add` detecta así la repetición exacta. Una lectura un minuto después es distinta.

##### D. Invariantes

* La suma de resultados es el número de líneas leídas.
* La suma de recuentos por puerta es el tamaño del historial.

Estas comprobaciones detectan estados incoherentes, aunque no garantizan que cada línea haya recibido el motivo correcto: eso se verifica con la predicción línea a línea. La [guía de colecciones](https://docs.oracle.com/javase/tutorial/collections/) resume cuándo elegir cada interfaz.

##### E. Encapsular el estado

Las cinco colecciones son privadas y cambian por un único camino, `procesar`. Las consultas devuelven copias con `List.copyOf` y `Map.copyOf`. Si otro código pudiera añadir una lectura directamente al historial, el recuento por puerta dejaría de coincidir y nadie sabría dónde se produjo el error.

##### F. El orden de los filtros

| Orden | Comprobación | Motivo de rechazo | Por qué va ahí |
| :---: | :--- | :--- | :--- |
| 1 | Formato de la línea | `FORMATO_ERRONEO` | Sin datos no se puede seguir |
| 2 | Carné en el catálogo | `QR_DESCONOCIDO` | No hay ficha que consultar |
| 3 | Estado del carné | `QR_REVOCADO` | Requiere haber localizado la ficha |
| 4 | Lectura repetida | `DUPLICADA` | Solo se recuerdan lecturas admisibles |

Cada línea recibe un único resultado: el primer filtro que falla detiene el proceso. Cambiar el orden cambia las cifras, así que forma parte del diseño y debe poder explicarse. Las estructuras conservan los datos solo mientras el programa está en ejecución; al cerrarlo se pierden y la demo vuelve a empezar desde cero.

#### Laboratorio. Procesar la actividad de una mañana

##### Paso 1. Preparar la base común

Actualiza `main` con `Ctrl+T` y comprueba que contiene `Carne`, `Lectura` y `Formatos` y que **Maven → compile** termina con `BUILD SUCCESS`. Después abre tu *issue* y la rama `feature/nombre-actividad`. Las *pull requests* pendientes se revisan antes de continuar.

##### Paso 2. Programar el procesador

El equipo lo escribe en una sola pantalla, en la rama `feature/procesador`, cambiando de teclado por bloques: atributos y constructor, `procesar` con `clasificar`, consultas y, por último, `cuadra`. En equipos de tres, quien empieza escribe también el último bloque. Se integra tras la revisión y las consultas individuales se añaden después.

```java title="src/main/java/es/azahartech/caminas/negocio/ProcesadorActividad.java"
package es.azahartech.caminas.negocio;

import es.azahartech.caminas.modelo.Carne;
import es.azahartech.caminas.modelo.Lectura;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.Set;

public class ProcesadorActividad {

    public enum Resultado {
        ACEPTADA, FORMATO_ERRONEO, QR_DESCONOCIDO, QR_REVOCADO, DUPLICADA
    }

    private final Map<String, Carne> catalogo = new HashMap<>();
    private final Set<Lectura> procesadas = new HashSet<>();
    private final List<Lectura> historial = new ArrayList<>();
    private final Map<String, Integer> porPunto = new HashMap<>();
    private final Map<Resultado, Integer> resultados = new HashMap<>();

    public ProcesadorActividad(List<Carne> carnes) {
        for (Carne carne : carnes) {
            if (catalogo.putIfAbsent(carne.idQr(), carne) != null) {
                throw new IllegalArgumentException("QR repetido: " + carne.idQr());
            }
        }
    }

    public Resultado procesar(String linea) {
        Resultado resultado = clasificar(linea);
        resultados.merge(resultado, 1, Integer::sum);
        return resultado;
    }

    private Resultado clasificar(String linea) {
        Optional<Lectura> posible = Formatos.interpretar(linea);
        if (posible.isEmpty()) {
            return Resultado.FORMATO_ERRONEO;
        }
        Lectura lectura = posible.get();
        Carne carne = catalogo.get(lectura.idQr());
        if (carne == null) {
            return Resultado.QR_DESCONOCIDO;
        }
        if (!carne.activo()) {
            return Resultado.QR_REVOCADO;
        }
        if (!procesadas.add(lectura)) {
            return Resultado.DUPLICADA;
        }
        historial.add(lectura);
        porPunto.merge(lectura.punto(), 1, Integer::sum);
        return Resultado.ACEPTADA;
    }

    public int total(Resultado resultado) {
        return resultados.getOrDefault(resultado, 0);
    }

    public List<Lectura> historial() {
        return List.copyOf(historial);
    }

    public Map<String, Integer> porPunto() {
        return Map.copyOf(porPunto);
    }

    public boolean cuadra(int leidas) {
        int clasificadas = 0;
        for (int cantidad : resultados.values()) {
            clasificadas += cantidad;
        }
        int enPuntos = 0;
        for (int cantidad : porPunto.values()) {
            enPuntos += cantidad;
        }
        return clasificadas == leidas && enPuntos == historial.size();
    }
}
```

##### Paso 3. Predecir el lote y ejecutarlo

```java title="src/main/java/es/azahartech/caminas/presentacion/DemoActividad.java"
package es.azahartech.caminas.presentacion;

import es.azahartech.caminas.modelo.Carne;
import es.azahartech.caminas.modelo.Perfil;
import es.azahartech.caminas.negocio.ProcesadorActividad;
import java.util.List;

public class DemoActividad {

    public static void main(String[] args) {
        ProcesadorActividad procesador = new ProcesadorActividad(List.of(
                new Carne("QR-7F3A", "ALU-001", Perfil.ALUMNADO, true),
                new Carne("QR-0B00", "VIS-002", Perfil.VISITA, false)));

        List<String> lineas = List.of(
                "QR-7F3A;P1;2027-01-21T08:00",
                "qr-7f3a;p1;2027-01-21T08:00",
                "QR-7F3A;N1;2027-01-21T11:00",
                "QR-0B00;P1;2027-01-21T08:05",
                "QR-FFFF;P1;2027-01-21T08:06",
                "QR-XXXX;P1;2027-01-21T08:07");

        for (String linea : lineas) {
            System.out.println(linea + " -> " + procesador.procesar(linea));
        }
        System.out.println("Por punto: " + procesador.porPunto());
        System.out.println("Cuadra: " + procesador.cuadra(lineas.size()));
    }
}
```

La predicción es dos aceptadas y una de cada tipo de rechazo. `QR-XXXX` es formato erróneo, no desconocido, porque `X` no es hexadecimal. El orden al imprimir el mapa puede variar.

Ejecutad con **Debug** y un punto de interrupción en `clasificar`. Seguid la segunda línea: tras normalizarse es igual a la primera, `procesadas.add` devuelve `false` y el método termina antes de tocar historial y puertas. La tercera usa el mismo carné en otra puerta y a otra hora, por lo que se acepta.

| Síntoma | Causa probable | Cómo corregirlo |
| :--- | :--- | :--- |
| Un revocado aparece como duplicado | Se añade al conjunto antes de validar | Respetar el orden de filtros |
| La repetida se acepta | `Lectura` se comparó con datos sin normalizar | Construirla mediante `interpretar` |
| No cuadran las líneas | Un retorno salta el recuento | Contar solo en `procesar` |

`clasificar` decide y `procesar` cuenta. Gracias a esa separación, añadir un motivo de rechazo no obliga a repetir el recuento en cada salida.

##### Paso 4. Consultas individuales y revisión

| Integrante de ejemplo | Consulta en `ProcesadorActividad` | La revisa |
| :--- | :--- | :--- |
| Nerea, coordinación | Aceptadas por `Perfil` en un `Map` | Marc |
| Marc, portavocía | `Set` de códigos con algún rechazo por revocación | Hugo o Aitana |
| Hugo, material | Punto con más accesos | Aitana |
| Aitana, secretaría | Historial de un código en una `List` | Nerea |

En equipos de tres, Aitana revisa a Marc. Cada consulta se prueba con resultado vacío y con datos, y no expone las colecciones internas.

Antes de escribir, decide de qué colección parte tu consulta. Las aceptadas por perfil recorren el historial y buscan cada carné en el catálogo. Los códigos revocados leídos no están en el historial, así que hay que guardarlos en un conjunto nuevo en el momento del rechazo. El punto con más accesos recorre `porPunto.entrySet()` y el historial de un código filtra la lista conservando su orden. Quien revisa pide que justifiques esa elección y ejecuta después los invariantes.

Cada consulta entrega estas comprobaciones en la descripción de su *pull request*:

| Caso | Qué se prueba | Resultado que debe explicarse |
| :--- | :--- | :--- |
| Procesador recién creado | La consulta sin datos | Colección vacía o `Optional` vacío |
| Lote de la demo | Las seis líneas | Cifras calculadas antes de ejecutar |
| Línea repetida | El mismo texto dos veces | El resultado de la consulta no crece |
| Modificación externa | Vaciar lo devuelto | El procesador conserva sus datos |

Quien revisa reproduce al menos dos casos en su equipo, escribe qué ha observado y aprueba solo si coinciden. Si falla alguno, deja el comentario en la línea afectada y la autoría corrige en la misma rama.

!!! warning "Integra de una en una"
    Todos tocáis la misma clase. Antes de fusionar, actualiza tu rama con los cambios de `main`, compila y ejecuta de nuevo la demo.

##### Paso 5. Reto de grupo-aula

Cada equipo prepara seis líneas inventadas con sus cifras esperadas. La portavocía las intercambia con otro equipo, que las ejecuta en su procesador. Después, cada portavocía explica una discrepancia o el caso que más dudas generó.

**Transferencia a la bolsa:** diseña en tu proyecto una operación que valide una entrada, evite repetidos, localice por clave y conserve un historial.

##### Paso 6. Dejar la evidencia y confirmar

Cada integrante completa su fila, confirma con `Ctrl+K`, mensaje `feat(pr): procesar actividad con colecciones y regex` y `Refs #n`, usa **Commit and Push** y abre la *pull request*. Esta es la única plantilla del día:

```markdown title="pr/docs/sprint5-semana14.md"
# Actividad de acceso: trazabilidad de la app QR

| Autor/a | Issue | Rama | Consulta | Revisor/a | Estado |
| :--- | :---: | :--- | :--- | :--- | :--- |
| Nerea | #12 | feature/nerea-actividad | Aceptadas por perfil | Marc | Integrada |

## Pendiente de validar con el cliente

Margen para considerar repetidas dos lecturas muy seguidas del mismo QR.
```

#### Cierre y entregables del día

=== "Equipo de 3 miembros"

    | Autor/a | *Issue* y tarea | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Aceptadas por perfil | Portavoz | Integrada |
    | Portavoz | Códigos revocados leídos | Secretario | Integrada |
    | Secretario | Historial de un código | Coordinador | Integrada |

=== "Equipo de 4 miembros"

    | Autor/a | *Issue* y tarea | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Aceptadas por perfil | Portavoz | Integrada |
    | Portavoz | Códigos revocados leídos | Resp. material | Integrada |
    | Resp. material | Punto con más accesos | Secretario | Integrada |
    | Secretario | Historial de un código | Coordinador | Integrada |

- [ ] Cada línea recibe exactamente un resultado.
- [ ] Los dos invariantes se cumplen.
- [ ] Puedo justificar `List`, `Set`, `Map` y regex.
- [ ] `main` compila después de integrar.

!!! info "Única entrega en el aula virtual"
    La URL del repositorio compartido del equipo, una sola vez para todo el sprint. No se entregan archivos sueltos ni enlaces a confirmaciones o *pull requests*.

---

## Semana 15. Streams, XML y JSON e integración final

### Día 56 - 2 sesiones

#### Teoría. Consultar el historial con *streams*

#### 1. Caso guía en AzaharTech

Lunes 25 de enero de 2027, sede de **AzaharTech** en Castellón de la Plana. Conserjería del **IES El Caminàs** ya usa la demostración de la app de control de acceso mediante QR y cada mañana llega con preguntas nuevas: cuántos accesos hubo por la puerta principal, qué carnés han entrado, a qué hora se concentra la gente.

**Alba Torres** responde escribiendo un bucle distinto para cada pregunta. **Pau Ferrer** ha ordenado el historial para sacar un informe y, sin querer, ha cambiado el orden en que se registraron las entradas. Ahora la demostración de ayer muestra otra cosa.

**Laia Claramunt** revisa el cambio con los dos:

> «El historial es lo que pasó, y lo que pasó no se reordena ni se recorta para responder una pregunta. Cada informe se calcula a partir de él y devuelve algo nuevo.
>
> Quiero que una consulta se lea casi como la pregunta del cliente: de estas lecturas, quédate con las de esta puerta y cuéntalas. Si para entenderla hay que ejecutar mentalmente veinte líneas, todavía no está terminada».

#### 2. Fundamentos de *streams*

##### A. Una cadena de operaciones

Un [*stream*](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/package-summary.html) es un recorrido de elementos sobre el que se encadenan operaciones. No almacena datos ni sustituye a una colección: los toma de ella y produce un resultado.

```mermaid
flowchart LR
    H["Historial<br/>List de Lectura"] --> S["stream()"]
    S --> F["filter<br/>puerta P1"]
    F --> M["map<br/>código QR"]
    M --> O["sorted"]
    O --> R["toList()<br/>lista nueva"]
```

##### B. Intermedias y terminales

| Operación | Tipo | Para qué sirve en la app QR |
| :--- | :--- | :--- |
| `filter` | Intermedia | Quedarse con las lecturas de una puerta |
| `map` | Intermedia | Transformar cada lectura en su código |
| `distinct` | Intermedia | Quitar códigos repetidos |
| `sorted` | Intermedia | Ordenar la salida |
| `count` | Terminal | Contar |
| `toList` | Terminal | Recoger en una lista no modificable |
| `collect` | Terminal | Recoger en otra estructura, como un `Map` |

Las operaciones intermedias son perezosas: no hacen nada hasta que llega una terminal. Además, cada *stream* se consume una sola vez; para otra consulta se pide uno nuevo.

##### C. Funciones como criterio

`lectura -> lectura.punto().equals("P1")` es una lambda: recibe una lectura y devuelve si interesa. `Lectura::instante` es una referencia a método, útil cuando la lambda solo llamaría a ese método.

##### D. Agrupar y contar

`Collectors.groupingBy` crea un grupo por cada clave y `Collectors.counting` cuenta sus elementos. Con `TreeMap::new` el resultado queda ordenado por clave. El recuento es un `Long`, no un `Integer`.

##### E. No tocar el origen

Un *stream* bien escrito no modifica la colección de partida: `sorted` ordena lo que pasa por la cadena, no el historial. En cambio, `historial.sort(...)` sí lo reordena. Dentro de `filter` o `map` tampoco añadimos ni borramos elementos de otras colecciones.

Un bucle sigue siendo válido. Elegid el *stream* cuando la consulta consista en filtrar, transformar, ordenar o agrupar, y el bucle cuando haya varias decisiones con efectos distintos, como en `clasificar`.

#### Laboratorio. Informes sin alterar el historial

##### Paso 1. Partir de un `main` actualizado

Actualiza `main` con `Ctrl+T`, ejecuta **Maven → compile** y comprueba que `DemoActividad` sigue dando los mismos resultados. Crea tu *issue* en **GitHub Projects** y la rama `feature/nombre-informes` en **IntelliJ IDEA**. Antes de programar, anota junto a la tarjeta la pregunta de conserjería que vas a responder.

##### Paso 2. Escribir las consultas comunes

El equipo crea esta clase en una pantalla compartida, en la rama `feature/informes`, turnándose método a método. Se integra tras la revisión, antes de las ampliaciones.

```java title="src/main/java/es/azahartech/caminas/negocio/InformeActividad.java"
package es.azahartech.caminas.negocio;

import es.azahartech.caminas.modelo.Lectura;
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

/** Consultas de solo lectura sobre una copia del historial. */
public class InformeActividad {

    private final List<Lectura> lecturas;

    public InformeActividad(List<Lectura> historial) {
        if (historial == null) {
            throw new IllegalArgumentException("Falta el historial");
        }
        this.lecturas = List.copyOf(historial);
    }

    public long totalEn(String punto) {
        if (punto == null || punto.isBlank()) {
            throw new IllegalArgumentException("Falta el punto de acceso");
        }
        String buscado = punto.trim().toUpperCase();
        return lecturas.stream()
                .filter(lectura -> lectura.punto().equals(buscado))
                .count();
    }

    public List<String> codigosDistintos() {
        return lecturas.stream()
                .map(Lectura::idQr)
                .distinct()
                .sorted()
                .toList();
    }

    public List<Lectura> cronologico() {
        return lecturas.stream()
                .sorted(Comparator.comparing(Lectura::instante)
                        .thenComparing(Lectura::idQr))
                .toList();
    }

    public Map<String, Long> porPunto() {
        return lecturas.stream()
                .collect(Collectors.groupingBy(
                        Lectura::punto, TreeMap::new, Collectors.counting()));
    }

    public Map<Integer, Long> porHora() {
        return lecturas.stream()
                .collect(Collectors.groupingBy(
                        lectura -> lectura.instante().getHour(),
                        TreeMap::new,
                        Collectors.counting()));
    }
}
```

##### Paso 3. Predecir antes de ejecutar

El lote contiene una repetición y un carné revocado. Antes de pulsar **Run**, escribid en la mesa cuántas lecturas llegarán al historial y qué devolverá cada consulta.

```java title="src/main/java/es/azahartech/caminas/presentacion/DemoInforme.java"
package es.azahartech.caminas.presentacion;

import es.azahartech.caminas.modelo.Carne;
import es.azahartech.caminas.modelo.Perfil;
import es.azahartech.caminas.negocio.InformeActividad;
import es.azahartech.caminas.negocio.ProcesadorActividad;
import java.util.List;

public class DemoInforme {

    public static void main(String[] args) {
        ProcesadorActividad procesador = new ProcesadorActividad(List.of(
                new Carne("QR-7F3A", "ALU-001", Perfil.ALUMNADO, true),
                new Carne("QR-9C1D", "PRO-002", Perfil.PROFESORADO, true),
                new Carne("QR-2A4E", "PER-003", Perfil.PERSONAL, true),
                new Carne("QR-0B00", "VIS-004", Perfil.VISITA, false)));

        List.of(
                "QR-7F3A;P1;2027-01-25T08:00",
                "QR-9C1D;P1;2027-01-25T08:02",
                "QR-2A4E;N1;2027-01-25T07:55",
                "QR-7F3A;N1;2027-01-25T11:05",
                "QR-9C1D;P1;2027-01-25T08:02",
                "QR-0B00;P1;2027-01-25T08:10")
                .forEach(procesador::procesar);

        InformeActividad informe = new InformeActividad(procesador.historial());

        System.out.println("En P1: " + informe.totalEn("p1"));
        System.out.println("Códigos: " + informe.codigosDistintos());
        System.out.println("Por punto: " + informe.porPunto());
        System.out.println("Por hora: " + informe.porHora());
        System.out.println("Primera cronológica: " + informe.cronologico().get(0).idQr());
        System.out.println("Primera registrada: " + procesador.historial().get(0).idQr());
    }
}
```

La salida esperada es `2`, tres códigos, `{N1=2, P1=2}`, `{7=1, 8=2, 11=1}`, `QR-2A4E` y `QR-7F3A`. Las dos últimas líneas demuestran que ordenar el informe no ha cambiado el historial.

##### Paso 4. Depurar una cadena

Pon un punto de interrupción en `codigosDistintos` y usa la vista **Trace Current Stream Chain** del depurador de **IntelliJ IDEA**. Observa cuántos elementos entran y salen de `map`, `distinct` y `sorted`.

| Síntoma | Causa probable | Cómo corregirlo |
| :--- | :--- | :--- |
| `IllegalStateException` por *stream* ya usado | Se guardó en una variable y se reutilizó | Llamar otra vez a `stream()` |
| `UnsupportedOperationException` | Se modifica la lista de `toList()` | Copiarla a un `ArrayList` |
| Cuenta `0` en una puerta con accesos | Se comparó con `==` o sin normalizar | Usar `equals` sobre texto normalizado |
| La cadena no hace nada | Falta la operación terminal | Añadir `count`, `toList` o `collect` |

##### Paso 5. Reescribir tu consulta

Cada integrante recupera **su** consulta del procesador, la escribe con *streams* en `InformeActividad` y compara ambas respuestas con el mismo lote.

| Integrante de ejemplo | Consulta con *streams* | La revisa |
| :--- | :--- | :--- |
| Nerea, coordinación | Aceptadas por `Perfil`, recibiendo el catálogo en un `Map` | Marc |
| Marc, portavocía | `Map` de cada puerta a sus códigos distintos | Hugo o Aitana |
| Hugo, material | Punto con más accesos, como `Optional<String>` | Aitana |
| Aitana, secretaría | Historial de un código en orden de registro | Nerea |

En equipos de tres, Aitana revisa a Marc. Para la consulta de Marc, `Collectors.mapping(Lectura::idQr, Collectors.toSet())` recoge los códigos de cada grupo, sin revocados porque nunca entran en el historial. Para el punto con más accesos, decidid qué ocurre en caso de empate y dejadlo escrito en el Javadoc.

Quien revisa prueba cada consulta con un historial vacío, con el lote común y pidiendo un dato inexistente. Si la versión con bucle y la versión con *stream* no coinciden, ninguna de las dos se da por buena hasta saber por qué.

Antes de escribir la cadena, redactad la consulta como tres frases: de dónde salen los datos, qué se descarta o transforma y qué forma tiene la respuesta. Cada frase suele convertirse en una operación:

| Consulta de ejemplo | De dónde salen | Qué se hace | Qué se devuelve |
| :--- | :--- | :--- | :--- |
| Accesos de la puerta norte | Historial | Filtrar `N1` | Número |
| Carnés que han entrado | Historial | Transformar en código y quitar repetidos | Lista ordenada |
| Actividad de primera hora | Historial | Filtrar antes de las 09:00 y ordenar | Lista de lecturas |
| Accesos por puerta | Historial | Agrupar y contar | Mapa |

Para la primera hora, comparad `lectura.instante().toLocalTime()` con `LocalTime.of(9, 0)` usando `isBefore`. Decidid si las 09:00 en punto entran o no, y probad justo ese límite. Los errores de informes suelen aparecer en los bordes: la primera y la última lectura, el grupo vacío y el empate.

Recordad además que `porPunto` y `porHora` solo incluyen claves con al menos una lectura. Si el cliente quiere ver la puerta de talleres con un `0`, usad `getOrDefault` al presentar el informe en lugar de inventar lecturas.

Al terminar, cada integrante anota en la descripción de su *pull request* la pregunta de conserjería, la cadena de operaciones utilizada y el resultado previsto para el lote común. Quien revisa puede así comprobar la intención sin adivinarla y detectar si el código responde a una pregunta distinta de la planteada.

!!! warning "Legible antes que corto"
    Encadenar ocho operaciones en una línea no mejora el programa. Una operación por línea y nombres que expliquen el criterio.

##### Paso 6. Contrastar, transferir y confirmar

Cada portavocía muestra al grupo-aula una consulta y los demás formulan en voz alta, a partir del código, la pregunta que responde.

**Transferencia a la bolsa:** implementa tres consultas de tu proyecto, una con filtro, otra ordenada y otra agrupada, y demuestra que la colección original no cambia.

Confirma con `Ctrl+K`, mensaje `feat(pr): consultar el historial con streams` y `Refs #n`, usa **Commit and Push** y abre la *pull request*.

#### Cierre y entregables del día

=== "Equipo de 3 miembros"

    | Autor/a | *Issue* y tarea | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Aceptadas por perfil | Portavoz | Integrada |
    | Portavoz | Códigos por puerta | Secretario | Integrada |
    | Secretario | Historial de un código | Coordinador | Integrada |

=== "Equipo de 4 miembros"

    | Autor/a | *Issue* y tarea | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Aceptadas por perfil | Portavoz | Integrada |
    | Portavoz | Códigos por puerta | Resp. material | Integrada |
    | Resp. material | Punto con más accesos | Secretario | Integrada |
    | Secretario | Historial de un código | Coordinador | Integrada |

- [ ] Sé distinguir operaciones intermedias y terminales.
- [ ] Mi consulta coincide con su versión anterior.
- [ ] El historial conserva su orden y tamaño.
- [ ] He probado el caso vacío.

!!! info "Única entrega en el aula virtual"
    La URL del repositorio compartido del equipo, una sola vez para todo el sprint. Las consultas quedan versionadas en él.

### Día 57 - 2 sesiones

#### Teoría. XML y JSON en memoria

#### 1. Caso guía en AzaharTech

Martes 26 de enero de 2027, sede de **AzaharTech** en Castellón de la Plana. El **IES El Caminàs** pregunta si otro programa del centro podrá leer los accesos que registra la app de control de acceso mediante QR.

**Alba Torres** enseña la salida de consola, con sus flechas y corchetes. **Pau Ferrer** propone separar los datos con comas, pero enseguida aparecen dudas: qué columna es la puerta, qué pasa si mañana se añade un campo y cómo sabe el otro programa dónde termina una lectura.

**Laia Claramunt** escribe dos palabras en la pizarra, XML y JSON:

> «Entre dos programas no se envían frases para personas, sino datos con nombre. Acordamos la forma, la generamos y comprobamos que al leerla obtenemos exactamente lo que teníamos.
>
> De momento todo ocurre con textos en memoria. Primero quiero un formato correcto y un lector desconfiado: lo que llega de fuera se valida igual que una línea del lector QR».

#### 2. Fundamentos de intercambio de datos

##### A. Dos formatos para los mismos datos

```xml
<lecturas>
    <lectura instante="2027-01-25T08:00" punto="P1" qr="QR-7F3A"/>
</lecturas>
```

```json
{"lecturas": [{"qr": "QR-7F3A", "punto": "P1", "instante": "2027-01-25T08:00"}]}
```

| Aspecto | XML | JSON |
| :--- | :--- | :--- |
| Estructura | Árbol de elementos y atributos | Objetos y arrays |
| API en Java 21 | `javax.xml.parsers` y `org.w3c.dom` | No hay API estándar en Java SE |
| Uso habitual | Configuración y documentos | Servicios web |

Las referencias son la [especificación XML del W3C](https://www.w3.org/TR/xml/) y la norma [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) para JSON.

##### B. El modelo DOM

DOM carga el documento completo en memoria como un árbol de nodos.

```mermaid
flowchart TD
    D["Document"] --> R["lecturas"]
    R --> A["lectura<br/>qr, punto, instante"]
    R --> B["lectura<br/>qr, punto, instante"]
```

Para generar, se crea el `Document`, se añaden elementos y un `Transformer` lo convierte en texto. Para leer, un `DocumentBuilder` analiza el texto y se recorren sus nodos.

##### C. Bloques de texto

Los bloques `"""..."""` permiten escribir texto de varias líneas sin concatenar ni escapar cada comilla. `formatted` sustituye los huecos `%s`. No escapan los valores: solo podemos insertar datos cuyo formato ya hemos validado.

##### D. Entrada no fiable

Un XML puede declarar un `DOCTYPE` con entidades que intentan leer archivos o agotar la memoria. Nuestro formato no lo necesita, así que lo prohibimos, como recomienda [OWASP para XML](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html).

Nuestro lector JSON usa expresiones regulares y **solo** entiende la forma acordada, con los campos en ese orden. No es un analizador JSON general. En un producto que reciba JSON de terceros se usa una biblioteca mantenida.

##### E. Ida y vuelta

La prueba básica de un formato es `leer(escribir(datos))` igual a `datos`. Como `Lectura` es un `record`, `equals` compara su contenido y las listas comparan además el orden.

#### Laboratorio. Exportar e importar lecturas

##### Paso 1. Acordar el contrato

Actualiza `main`, crea tu *issue* y la rama `feature/nombre-intercambio`. Antes de escribir código, el equipo fija nombres de elementos, campos obligatorios y formato de fecha. Comprobad un ejemplo de cada formato con el validador integrado en el editor de **IntelliJ IDEA**, creando un **Scratch File** de tipo XML y otro JSON.

##### Paso 2. Generar y leer XML

Creadlo en la rama `feature/intercambio`, turnándoos entre `escribir`, `leer` y los métodos de apoyo.

```java title="src/main/java/es/azahartech/caminas/negocio/LecturasXml.java"
package es.azahartech.caminas.negocio;

import es.azahartech.caminas.modelo.Lectura;

import java.io.IOException;
import java.io.StringReader;
import java.io.StringWriter;
import java.util.ArrayList;
import java.util.List;
import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import javax.xml.transform.OutputKeys;
import javax.xml.transform.Transformer;
import javax.xml.transform.TransformerException;
import javax.xml.transform.TransformerFactory;
import javax.xml.transform.dom.DOMSource;
import javax.xml.transform.stream.StreamResult;
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.Node;
import org.xml.sax.InputSource;
import org.xml.sax.SAXException;
import org.xml.sax.helpers.DefaultHandler;

public class LecturasXml {

    public String escribir(List<Lectura> lecturas) {
        Document documento = constructor().newDocument();
        Element raiz = documento.createElement("lecturas");
        documento.appendChild(raiz);
        for (Lectura lectura : lecturas) {
            Element elemento = documento.createElement("lectura");
            elemento.setAttribute("qr", lectura.idQr());
            elemento.setAttribute("punto", lectura.punto());
            elemento.setAttribute("instante", lectura.instante().toString());
            raiz.appendChild(elemento);
        }
        try {
            Transformer transformador = TransformerFactory.newInstance().newTransformer();
            transformador.setOutputProperty(OutputKeys.OMIT_XML_DECLARATION, "yes");
            transformador.setOutputProperty(OutputKeys.INDENT, "yes");
            StringWriter salida = new StringWriter();
            transformador.transform(new DOMSource(documento), new StreamResult(salida));
            return salida.toString();
        } catch (TransformerException e) {
            throw new IllegalStateException("No se pudo generar el XML", e);
        }
    }

    public List<Lectura> leer(String xml) {
        if (xml == null || xml.isBlank()) {
            throw new IllegalArgumentException("XML vacío");
        }
        try {
            Document documento = constructor().parse(new InputSource(new StringReader(xml)));
            Element raiz = documento.getDocumentElement();
            if (!raiz.getTagName().equals("lecturas")) {
                throw new IllegalArgumentException("La raíz debe ser <lecturas>");
            }
            List<Lectura> resultado = new ArrayList<>();
            for (Node nodo = raiz.getFirstChild(); nodo != null; nodo = nodo.getNextSibling()) {
                if (nodo instanceof Element elemento) {
                    resultado.add(convertir(elemento));
                }
            }
            return List.copyOf(resultado);
        } catch (SAXException | IOException e) {
            throw new IllegalArgumentException("XML mal formado o no permitido", e);
        }
    }

    private Lectura convertir(Element elemento) {
        if (!elemento.getTagName().equals("lectura")) {
            throw new IllegalArgumentException("Elemento inesperado: " + elemento.getTagName());
        }
        String linea = String.join(";",
                elemento.getAttribute("qr"),
                elemento.getAttribute("punto"),
                elemento.getAttribute("instante"));
        return Formatos.interpretar(linea)
                .orElseThrow(() -> new IllegalArgumentException("Lectura no válida: " + linea));
    }

    private DocumentBuilder constructor() {
        try {
            DocumentBuilderFactory fabrica = DocumentBuilderFactory.newInstance();
            fabrica.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
            DocumentBuilder constructor = fabrica.newDocumentBuilder();
            constructor.setErrorHandler(new DefaultHandler());
            return constructor;
        } catch (ParserConfigurationException e) {
            throw new IllegalStateException("No se pudo preparar el analizador XML", e);
        }
    }
}
```

El lector reutiliza `Formatos.interpretar`: una fecha imposible se rechaza aunque el XML esté bien formado.

##### Paso 3. Generar y leer JSON

```java title="src/main/java/es/azahartech/caminas/negocio/LecturasJson.java"
package es.azahartech.caminas.negocio;

import es.azahartech.caminas.modelo.Lectura;
import java.util.ArrayList;
import java.util.List;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import java.util.stream.Collectors;

/** Lee y escribe únicamente el formato cerrado de lecturas. */
public class LecturasJson {

    private static final Pattern SOBRE = Pattern.compile(
            "\\s*\\{\\s*\"lecturas\"\\s*:\\s*\\[(.*)]\\s*}\\s*", Pattern.DOTALL);
    private static final Pattern OBJETO = Pattern.compile("""
            \\{\\s*"qr"\\s*:\\s*"([^"]*)"\\s*,\
            \\s*"punto"\\s*:\\s*"([^"]*)"\\s*,\
            \\s*"instante"\\s*:\\s*"([^"]*)"\\s*}""");
    private static final Pattern SEPARADOR = Pattern.compile("\\s*,\\s*");

    public String escribir(List<Lectura> lecturas) {
        String objetos = lecturas.stream()
                .map(this::objeto)
                .collect(Collectors.joining(",\n    "));
        return """
                {"lecturas": [
                    %s
                ]}
                """.formatted(objetos);
    }

    public List<Lectura> leer(String json) {
        if (json == null) {
            throw new IllegalArgumentException("Falta el JSON");
        }
        Matcher sobre = SOBRE.matcher(json);
        if (!sobre.matches()) {
            throw new IllegalArgumentException("Se esperaba el objeto \"lecturas\"");
        }
        String contenido = sobre.group(1).strip();
        Matcher objeto = OBJETO.matcher(contenido);
        List<Lectura> resultado = new ArrayList<>();
        int posicion = 0;
        while (posicion < contenido.length()) {
            objeto.region(posicion, contenido.length());
            if (!objeto.lookingAt()) {
                throw new IllegalArgumentException("Objeto no reconocido");
            }
            resultado.add(validar(objeto.group(1), objeto.group(2), objeto.group(3)));
            posicion = objeto.end();
            if (posicion < contenido.length()) {
                Matcher coma = SEPARADOR.matcher(contenido)
                        .region(posicion, contenido.length());
                if (!coma.lookingAt() || coma.end() == contenido.length()) {
                    throw new IllegalArgumentException("Separador incorrecto");
                }
                posicion = coma.end();
            }
        }
        return List.copyOf(resultado);
    }

    private String objeto(Lectura lectura) {
        Lectura valida = validar(
                lectura.idQr(), lectura.punto(), lectura.instante().toString());
        return """
                {"qr": "%s", "punto": "%s", "instante": "%s"}"""
                .formatted(valida.idQr(), valida.punto(), valida.instante());
    }

    private Lectura validar(String qr, String punto, String instante) {
        String linea = String.join(";", qr, punto, instante);
        return Formatos.interpretar(linea)
                .orElseThrow(() -> new IllegalArgumentException("Lectura no válida: " + linea));
    }
}
```

##### Paso 4. Comprobar ida, vuelta y rechazos

```java title="src/main/java/es/azahartech/caminas/presentacion/DemoIntercambio.java"
package es.azahartech.caminas.presentacion;

import es.azahartech.caminas.negocio.LecturasJson;
import es.azahartech.caminas.negocio.LecturasXml;
import es.azahartech.caminas.modelo.Lectura;
import java.time.LocalDateTime;
import java.util.List;

public class DemoIntercambio {

    public static void main(String[] args) {
        List<Lectura> originales = List.of(
                new Lectura("QR-7F3A", "P1", LocalDateTime.of(2027, 1, 26, 8, 0)),
                new Lectura("QR-9C1D", "N1", LocalDateTime.of(2027, 1, 26, 8, 5)));
        LecturasXml xml = new LecturasXml();
        LecturasJson json = new LecturasJson();

        String textoXml = xml.escribir(originales);
        String textoJson = json.escribir(originales);
        System.out.println(textoXml);
        System.out.println(textoJson);
        System.out.println("XML ida y vuelta: " + xml.leer(textoXml).equals(originales));
        System.out.println("JSON ida y vuelta: " + json.leer(textoJson).equals(originales));

        try {
            xml.leer("<lecturas><lectura qr=\"QR-7F3A\"></lecturas>");
        } catch (IllegalArgumentException e) {
            System.out.println("Rechazado: " + e.getMessage());
        }
        try {
            json.leer("{\"lecturas\": [ , ]}");
        } catch (IllegalArgumentException e) {
            System.out.println("Rechazado: " + e.getMessage());
        }
    }
}
```

!!! danger "Datos inventados y mínimos"
    Los ejemplos no llevan nombres, DNI ni correos. Un formato de intercambio incluye solo los campos que el otro programa necesita.

##### Paso 5. Ampliar el contrato por persona

| Integrante de ejemplo | Ampliación y prueba | La revisa |
| :--- | :--- | :--- |
| Nerea, coordinación | XML del resumen por puerta de `InformeActividad` | Marc |
| Marc, portavocía | JSON del mismo resumen, con las mismas cifras | Hugo o Aitana |
| Hugo, material | Tres XML erróneos que deben rechazarse | Aitana |
| Aitana, secretaría | Tres JSON erróneos que deben rechazarse | Nerea |

En equipos de tres, Aitana revisa a Marc. Quien amplía escribe primero el texto esperado y después el método. Quien revisa introduce un error distinto de los previstos y anota si el mensaje permite localizarlo.

Usad esta lista para elegir los casos erróneos, sin repetir el mismo tipo de fallo:

| Caso | XML | JSON | Quién lo detecta |
| :--- | :--- | :--- | :--- |
| Texto cortado | Falta la etiqueta de cierre | Falta la llave final | Analizador o patrón `SOBRE` |
| Campo ausente | Sin atributo `punto` | Sin la clave `punto` | Validación de la línea o patrón `OBJETO` |
| Valor imposible | Mes `13` | Mes `13` | `Formatos.interpretar` |
| Elemento ajeno | `<nota>` dentro de la raíz | Un número dentro del array | Comprobación de nombre o de forma |

Un atributo que no existe se lee en DOM como cadena vacía, no como `null`; por eso la validación de la línea completa lo detecta. Probad también las colecciones vacías: `escribir(List.of())` debe producir un documento válido que, al leerse, devuelva una lista sin elementos. Es el caso de una mañana sin accesos y no debe tratarse como un error.

Por último, comparad los dos formatos con los mismos datos: contad caracteres, señalad dónde aparecen los nombres de los campos y anotad en el *issue* cuál os resulta más fácil de revisar y por qué.

##### Paso 6. Transferir y confirmar

Cada portavocía intercambia un texto con otro equipo, que intenta romperlo con un solo cambio de carácter.

**Transferencia a la bolsa:** define el contrato XML o JSON de una entidad de tu proyecto, demuestra la ida y vuelta y rechaza dos entradas erróneas.

Confirma con `Ctrl+K`, mensaje `feat(pr): intercambiar lecturas en XML y JSON` y `Refs #n`, usa **Commit and Push** y abre la *pull request*.

#### Cierre y entregables del día

=== "Equipo de 3 miembros"

    | Autor/a | *Issue* y tarea | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Resumen en XML | Portavoz | Integrada |
    | Portavoz | Resumen en JSON | Secretario | Integrada |
    | Secretario | Rechazos de JSON | Coordinador | Integrada |

=== "Equipo de 4 miembros"

    | Autor/a | *Issue* y tarea | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Resumen en XML | Portavoz | Integrada |
    | Portavoz | Resumen en JSON | Resp. material | Integrada |
    | Resp. material | Rechazos de XML | Secretario | Integrada |
    | Secretario | Rechazos de JSON | Coordinador | Integrada |

- [ ] La ida y vuelta devuelve `true` en ambos formatos.
- [ ] El XML con `DOCTYPE` se rechaza.
- [ ] Sé explicar el límite de nuestro lector JSON.
- [ ] Ningún ejemplo contiene datos personales.

!!! info "Única entrega en el aula virtual"
    La URL del repositorio compartido del equipo, una sola vez para todo el sprint. Los contratos y sus pruebas quedan en él.

### Día 58 - 2 sesiones

#### Teoría. Integrar y comprobar que nada se rompe

#### 1. Caso guía en AzaharTech

Miércoles 27 de enero de 2027, sede de **AzaharTech** en Castellón de la Plana. La dirección del **IES El Caminàs** quiere ver la app de control de acceso mediante QR funcionando de principio a fin: entran las líneas de una mañana y salen las cifras y los datos para otro programa.

**Alba Torres** ejecuta cada demostración por separado y todas parecen correctas. **Pau Ferrer** las encadena y descubre que el informe dice una cosa y el texto exportado otra, porque cada uno partía de un lote distinto.

**Laia Claramunt** pide un único recorrido:

> «Una entrada, un proceso y varias salidas que cuentan lo mismo. Si el informe y la exportación discrepan, el cliente dejará de fiarse de ambos.
>
> Y antes de enseñar lo nuevo, comprobad lo que ya funcionaba. Añadir una pieza no da permiso para estropear otra. Quiero que el programa nos avise, sin tener que leer la consola línea a línea».

#### 2. Fundamentos de integración y regresión

##### A. El recorrido completo

```mermaid
flowchart LR
    L["Lote de líneas"] --> V["Formatos<br/>regex"]
    V --> P["ProcesadorActividad<br/>Set, Map, List"]
    P --> I["InformeActividad<br/>streams"]
    P --> X["LecturasXml"]
    P --> J["LecturasJson"]
    I --> C["Comprobación<br/>de invariantes"]
    X --> C
    J --> C
```

##### B. Componer en lugar de copiar

Una clase coordinadora crea los objetos y los conecta. No vuelve a validar, contar ni formatear: delega en quien ya sabe hacerlo. Así cada regla vive en un solo sitio.

##### C. Invariantes de extremo a extremo

| Invariante | Qué detecta |
| :--- | :--- |
| Resultados clasificados igual a líneas leídas | Una línea perdida |
| Recuento del procesador igual al del informe | Dos formas distintas de contar |
| XML leído igual al historial | Pérdida o alteración al exportar |
| JSON leído igual al historial | Pérdida o alteración al exportar |

##### D. Regresión

Una prueba de regresión repite un caso cuyo resultado ya conocemos para detectar que un cambio posterior lo ha alterado. Hoy la automatizamos de forma sencilla: cada caso es una condición con nombre y el programa termina con error si alguna falla. Más adelante existirán herramientas específicas; la idea de fondo es la misma.

Un buen caso declara entrada y resultado esperado, no depende del orden de un `HashMap` ni del reloj del equipo y puede repetirse las veces que haga falta.

##### E. Fallar de forma visible

Lanzar `IllegalStateException` detiene la ejecución con un mensaje. Es preferible a imprimir `false` entre decenas de líneas. No capturéis la excepción solo para que la demostración parezca correcta.

##### F. Sobre una salida correcta

Que los invariantes se cumplan no demuestra que las reglas sean las que quiere el cliente. Si todas las salidas usan la misma regla equivocada, coincidirán entre sí. Por eso se mantiene la predicción manual: antes de ejecutar, alguien calcula las cifras sin mirar el código.

##### G. Qué probar primero

| Tipo de caso | Ejemplo en la app QR | Riesgo que cubre |
| :--- | :--- | :--- |
| Normal | Entrada de un carné activo | La función principal deja de responder |
| Límite | Lote vacío | Un recorrido sin elementos falla |
| Erróneo | Fecha imposible | Se acepta un dato falso |
| Repetido | Dos líneas idénticas | Se cuenta de más |

Con poco tiempo, proteged primero las reglas que el cliente notaría antes: quién entra, quién no y cuántos han entrado. Un caso pequeño, con un solo motivo para fallar, se diagnostica antes que un lote enorme.

#### Laboratorio. De la línea leída al dato exportado

##### Paso 1. Fotografiar el estado actual

Actualiza `main`, compila y ejecuta las demostraciones de conjuntos, mapas, formatos, actividad, informe e intercambio. Anota en tu *issue* las que no den el resultado previsto. Un fallo anterior se corrige antes de integrar. Después crea la rama `feature/nombre-jornada`.

##### Paso 2. Coordinar las piezas

El equipo escribe esta clase en la rama `feature/jornada`.

```java title="src/main/java/es/azahartech/caminas/negocio/JornadaAccesos.java"
package es.azahartech.caminas.negocio;

import es.azahartech.caminas.modelo.Carne;
import es.azahartech.caminas.modelo.Lectura;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

public class JornadaAccesos {

    public record Cierre(
            Map<ProcesadorActividad.Resultado, Integer> resultados,
            Map<String, Long> porPunto,
            String xml,
            String json,
            List<String> fallos) {
    }

    private final List<Carne> carnes;

    public JornadaAccesos(List<Carne> carnes) {
        this.carnes = List.copyOf(carnes);
    }

    public Cierre procesar(List<String> lineas) {
        ProcesadorActividad procesador = new ProcesadorActividad(carnes);
        lineas.forEach(procesador::procesar);

        List<Lectura> historial = procesador.historial();
        InformeActividad informe = new InformeActividad(historial);
        LecturasXml lectorXml = new LecturasXml();
        LecturasJson lectorJson = new LecturasJson();
        String xml = lectorXml.escribir(historial);
        String json = lectorJson.escribir(historial);

        List<String> fallos = new ArrayList<>();
        if (!procesador.cuadra(lineas.size())) {
            fallos.add("Las líneas no cuadran");
        }
        Map<String, Long> contados = procesador.porPunto().entrySet().stream()
                .collect(Collectors.toMap(
                        Map.Entry::getKey, entrada -> (long) entrada.getValue()));
        if (!contados.equals(informe.porPunto())) {
            fallos.add("Recuentos por punto distintos");
        }
        if (!lectorXml.leer(xml).equals(historial)) {
            fallos.add("El XML no conserva el historial");
        }
        if (!lectorJson.leer(json).equals(historial)) {
            fallos.add("El JSON no conserva el historial");
        }

        Map<ProcesadorActividad.Resultado, Integer> resultados =
                Arrays.stream(ProcesadorActividad.Resultado.values())
                        .collect(Collectors.toMap(r -> r, procesador::total));

        return new Cierre(
                Map.copyOf(resultados),
                informe.porPunto(),
                xml,
                json,
                List.copyOf(fallos));
    }
}
```

Cada llamada crea un procesador nuevo: ejecutar dos veces el mismo lote produce las mismas cifras.

##### Paso 3. Automatizar la regresión

```java title="src/main/java/es/azahartech/caminas/presentacion/DemoRegresion.java"
package es.azahartech.caminas.presentacion;

import es.azahartech.caminas.modelo.Carne;
import es.azahartech.caminas.modelo.Perfil;
import es.azahartech.caminas.negocio.ControlDuplicados;
import es.azahartech.caminas.negocio.Formatos;
import es.azahartech.caminas.negocio.JornadaAccesos;
import es.azahartech.caminas.negocio.ProcesadorActividad.Resultado;
import java.time.LocalDateTime;
import java.util.List;
import java.util.Map;

public class DemoRegresion {

    private static void comprobar(String caso, boolean correcto) {
        if (!correcto) {
            throw new IllegalStateException("Falla la regresión: " + caso);
        }
        System.out.println("Correcto: " + caso);
    }

    public static void main(String[] args) {
        ControlDuplicados control = new ControlDuplicados();
        LocalDateTime ocho = LocalDateTime.of(2027, 1, 27, 8, 0);
        comprobar("primera lectura", control.registrar("QR-7F3A", ocho));
        comprobar("lectura repetida", !control.registrar("QR-7F3A", ocho));
        comprobar("formato erróneo", !Formatos.esQr("QR-ZZZZ"));
        comprobar("fecha imposible",
                Formatos.interpretar("QR-7F3A;P1;2027-02-30T08:00").isEmpty());

        JornadaAccesos jornada = new JornadaAccesos(List.of(
                new Carne("QR-7F3A", "ALU-001", Perfil.ALUMNADO, true),
                new Carne("QR-0B00", "VIS-002", Perfil.VISITA, false)));
        List<String> lineas = List.of(
                "QR-7F3A;P1;2027-01-27T08:00",
                "qr-7f3a;p1;2027-01-27T08:00",
                "QR-7F3A;N1;2027-01-27T11:00",
                "QR-0B00;P1;2027-01-27T08:05",
                "QR-FFFF;P1;2027-01-27T08:06",
                "QR-XXXX;P1;2027-01-27T08:07");

        JornadaAccesos.Cierre cierre = jornada.procesar(lineas);
        comprobar("aceptadas", cierre.resultados().get(Resultado.ACEPTADA) == 2);
        comprobar("duplicadas", cierre.resultados().get(Resultado.DUPLICADA) == 1);
        comprobar("puertas", cierre.porPunto().equals(Map.of("P1", 1L, "N1", 1L)));
        comprobar("invariantes", cierre.fallos().isEmpty());
        comprobar("repetible", jornada.procesar(lineas).equals(cierre));

        System.out.println(cierre.json());
    }
}
```

Para comprobar que la red de seguridad funciona, cambiad temporalmente el `2` de aceptadas por `3`, ejecutad, observad el mensaje y deshaced el cambio con `Ctrl+Z`.

##### Paso 4. Un caso por persona

| Integrante de ejemplo | Caso de regresión propio | Lo revisa |
| :--- | :--- | :--- |
| Nerea, coordinación | Lote vacío: cero resultados y ningún fallo | Marc |
| Marc, portavocía | Todo rechazado: exportaciones sin lecturas | Hugo o Aitana |
| Hugo, material | Mismo QR en dos instantes: dos aceptadas | Aitana |
| Aitana, secretaría | Catálogo con código repetido: se rechaza | Nerea |

En equipos de tres, Aitana revisa a Marc. Cada caso se añade a `DemoRegresion`. Quien revisa provoca el fallo cambiando el dato esperado y confirma que el mensaje identifica el caso.

Escribid cada caso como un método `private static` propio y llamadlo desde `main`: así cada autoría queda separada y los conflictos al integrar son más fáciles de resolver. Dentro del método seguid tres bloques:

1. **Preparar:** catálogo y líneas mínimas que necesita el caso.
2. **Ejecutar:** una sola llamada a `procesar`.
3. **Comprobar:** llamadas a `comprobar` con nombres que describan la regla, no el método.

| Caso | Entrada mínima | Comprobación principal |
| :--- | :--- | :--- |
| Lote vacío | `List.of()` | Los cinco resultados valen `0` |
| Todo rechazado | Un revocado y un texto erróneo | `porPunto` está vacío |
| Dos instantes | El mismo QR a las 08:00 y a las 08:01 | Dos aceptadas y ninguna duplicada |
| Catálogo repetido | Dos carnés con `QR-7F3A` | Se lanza `IllegalArgumentException` |

El catálogo repetido falla al llamar a `procesar`, porque es entonces cuando se crea el procesador. Rodead la llamada con `try` y `catch`, guardad en un `boolean` si se ha lanzado la excepción y comprobadlo después; si llamáis a `comprobar` dentro del `try`, es fácil confundir el fallo de la prueba con el error esperado.

El caso de los dos instantes documenta el comportamiento actual, no una decisión definitiva: si el cliente fija un margen para considerar repetidas dos lecturas próximas, habrá que cambiar la regla y este caso a la vez. Anotadlo en un comentario junto al método.

Antes de abrir la *pull request*, ejecutad la regresión dos veces seguidas. Deben aparecer los mismos casos en el mismo orden. Después, integrad `main` en vuestra rama y ejecutadla una tercera vez: un caso correcto de forma aislada puede fallar al convivir con los cambios del resto del equipo, y es preferible descubrirlo antes de fusionar. Copiad en la descripción la última línea correcta de vuestro caso como referencia para quien revisa.

##### Paso 5. Resolver discrepancias y conflictos

| Síntoma | Primera comprobación |
| :--- | :--- |
| No compila tras integrar | ¿Cambió la firma de un método compartido? |
| Fallan los puntos | ¿Informe y procesador usan el mismo historial? |
| El JSON no vuelve igual | ¿Se cambió el orden de los campos? |
| Conflicto en `DemoRegresion` | Conservar los casos de ambas ramas |

Al resolver un conflicto, ejecutad de nuevo la clase completa. Que desaparezcan las marcas no demuestra que el resultado sea correcto.

##### Paso 6. Transferir y confirmar

Cada portavocía enseña un caso que protege una regla de su equipo y explica qué avería detectaría.

**Transferencia a la bolsa:** crea un recorrido de principio a fin en tu proyecto, con dos invariantes y un caso de regresión por integrante.

Confirma con `Ctrl+K`, mensaje `test(pr): comprobar la integración en memoria` y `Refs #n`, usa **Commit and Push** y abre la *pull request*.

#### Cierre y entregables del día

=== "Equipo de 3 miembros"

    | Autor/a | *Issue* y tarea | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Lote vacío | Portavoz | Integrada |
    | Portavoz | Todo rechazado | Secretario | Integrada |
    | Secretario | Catálogo repetido | Coordinador | Integrada |

=== "Equipo de 4 miembros"

    | Autor/a | *Issue* y tarea | Revisor/a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Lote vacío | Portavoz | Integrada |
    | Portavoz | Todo rechazado | Resp. material | Integrada |
    | Resp. material | Dos instantes | Secretario | Integrada |
    | Secretario | Catálogo repetido | Coordinador | Integrada |

- [ ] `DemoRegresion` termina sin excepciones.
- [ ] He visto fallar mi caso y lo he restaurado.
- [ ] Informe, XML y JSON parten del mismo historial.
- [ ] `main` compila después de integrar.

!!! info "Única entrega en el aula virtual"
    La URL del repositorio compartido del equipo, una sola vez para todo el sprint. La integración y sus casos quedan en él.

### Día 59 - 2 sesiones

#### Teoría. Cerrar y defender la gestión en memoria

#### 1. Caso guía en AzaharTech

Jueves 28 de enero de 2027, sede de **AzaharTech** en Castellón de la Plana. La app de control de acceso mediante QR del **IES El Caminàs** ya gestiona en memoria el catálogo de carnés, procesa una mañana completa, responde consultas y entrega datos en XML y JSON.

**Alba Torres** quiere dar el trabajo por cerrado porque en su portátil funciona. **Pau Ferrer** pregunta qué pasará cuando otra persona abra el repositorio desde cero y quién sabrá explicar por qué los duplicados usan un conjunto.

**Laia Claramunt** convoca la revisión final:

> «Terminado significa que otra persona lo descarga, lo ejecuta y obtiene lo mismo. Y que cada uno puede explicar su parte sin leerla.
>
> Decid también lo que no hace. Los datos desaparecen al cerrar el programa y todavía no sabemos cuándo dos lecturas muy seguidas son la misma. Un límite bien contado genera más confianza que una promesa».

#### 2. Fundamentos de revisión y defensa

##### A. Elegir estructuras y justificarlas

| Necesidad | Elección | Argumento | Alternativa descartada |
| :--- | :--- | :--- | :--- |
| Accesos por día y franja | Matriz | Tamaño fijo y posición con significado | `Map`, por ser innecesario |
| Historial | `List` | Conserva orden y admite repetidos | `Set`, que no permite posición |
| Lecturas procesadas | `Set` | Detecta la repetición | Recorrer toda la lista |
| Ficha por código | `Map` | Búsqueda directa por clave | Buscar en una lista |
| Almacén reutilizable | Genérico `<T>` | Seguridad de tipos | `Object` con conversiones |
| Informes | *Stream* | Expresa filtro y agrupación | Bucles repetidos |

##### B. Revisar con criterio

Una revisión útil observa en este orden:

```mermaid
flowchart TD
    A["¿Compila desde un clon limpio?"] --> B["¿Cumple el caso acordado?"]
    B --> C["¿Qué ocurre con datos erróneos?"]
    C --> D["¿Protege sus colecciones?"]
    D --> E["¿Se entiende y puede explicarse?"]
```

Los comentarios se refieren al código, señalan una línea, proponen una comprobación y no califican a la persona. La [guía de revisión de GitHub](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews) describe cómo comentar, pedir cambios y aprobar.

##### C. Demostrar autoría

La autoría se apoya en evidencias que coinciden entre sí: *issue*, rama, confirmaciones, *pull request* y una explicación propia. Explicar significa predecir qué hará el programa ante una entrada nueva y localizar dónde se decide.

##### D. Límites conocidos

* La información vive en memoria y no se conserva al terminar la ejecución.
* El lector JSON solo admite el formato cerrado del equipo.
* El margen para considerar repetidas dos lecturas próximas está pendiente de validar con el cliente.

Escribir estos límites no es reconocer un fracaso: delimita qué se entrega y qué queda como trabajo futuro.

##### E. Complejidad a la vista

Buscar en un `HashMap` o un `HashSet` no exige recorrer todos los elementos, mientras que `contains` en una lista sí. Con seis líneas no se nota; con miles de lecturas diarias, la elección importa.

#### Laboratorio. Revisión final y defensa

##### Paso 1. Congelar el alcance

Revisad en **GitHub Projects** las tarjetas abiertas. No se empiezan funciones nuevas: solo se corrigen defectos. Lo que no llegue vuelve a pendiente con una frase que explique qué falta.

Clasificad cada defecto antes de tocarlo, para gastar el tiempo en lo que importa:

| Prioridad | Criterio | Ejemplo en la app QR | Qué se hace |
| :---: | :--- | :--- | :--- |
| 1 | Da una respuesta incorrecta | Un carné revocado es aceptado | Se corrige antes de cerrar |
| 2 | Falla ante una entrada errónea | Una línea vacía detiene el programa | Se corrige si hay un caso que lo reproduzca |
| 3 | Dificulta la lectura | Un nombre de método confuso | Se corrige con **Refactor → Rename** |
| 4 | Es una mejora | Un informe nuevo | Queda como *issue* pendiente |

Cada corrección de prioridad 1 o 2 incorpora su caso a `DemoRegresion`.

##### Paso 2. Reproducir desde un clon limpio

Cada integrante clona el repositorio en una carpeta nueva desde **IntelliJ IDEA**, ejecuta **Maven → clean** y **compile** y lanza `DemoRegresion`. Esta comprobación descubre archivos sin confirmar, clases que solo existen en un equipo y dependencias de la configuración local.

| Síntoma | Causa probable | Cómo corregirlo |
| :--- | :--- | :--- |
| `cannot find symbol` | Archivo sin confirmar | Añadirlo desde la rama de su autoría |
| Paquete inexistente | Carpeta distinta de la declaración `package` | Mover la clase con **Refactor** |
| Versión de Java incorrecta | SDK local o `pom.xml` distinto | Usar Java 21 |
| Regresión fallida | Integración que altera una regla | Localizar la confirmación en **Git → Log** |

##### Paso 3. Completar la revisión en rueda

| Equipo | Rueda, donde la flecha significa «es revisado por» |
| :--- | :--- |
| 3 miembros | Coordinador → Portavoz → Secretario → Coordinador |
| 4 miembros | Coordinador → Portavoz → Resp. material → Secretario → Coordinador |

Quien revisa elige una funcionalidad de la persona asignada y hace tres comprobaciones: un caso normal, un caso erróneo y un intento de modificar desde fuera lo devuelto. Deja al menos un comentario concreto en la *pull request* de corrección o en el *issue*. Si no encuentra defectos, explica qué ha probado.

##### Paso 4. Escribir la ficha de cierre

Cada integrante completa su fila en una confirmación propia, por turnos y en la rama `docs/cierre-sprint5-pr`.

```markdown title="pr/docs/sprint5-memoria.md"
# Gestión en memoria: app de control de acceso QR

## Recorrido

Línea leída → regex → catálogo (Map) → repetidas (Set) → historial (List) → streams → XML y JSON

## Límites

- Los datos se pierden al cerrar el programa.
- El lector JSON solo admite nuestro formato.
- Pendiente del cliente: margen entre lecturas muy seguidas.

## Autoría

| Autor/a | Aportación | Issue y PR | Caso normal | Caso erróneo | Revisor/a |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Nerea | Aceptadas por perfil | #12, #18 | Lote con dos perfiles | Historial vacío | Marc |
```

Los números de *issue* son de ejemplo: cada fila enlaza con los del repositorio propio.

##### Paso 5. Dinámica de grupo-aula

Cada portavocía presenta en la pizarra el recorrido de su aplicación y una decisión de estructura. El resto del grupo-aula pregunta con una de estas fórmulas: «¿Qué pasa si…?», «¿Por qué no usasteis…?» o «¿Dónde se comprueba…?». La portavocía puede señalar el código, pero responde con sus palabras. Cada equipo anota una pregunta recibida que no supo contestar y la resuelve antes de cerrar.

##### Paso 6. Defender la aportación propia

Cada integrante muestra su funcionalidad y responde a quien le revisa:

1. ¿Qué pregunta del cliente responde?
2. ¿Qué colección utiliza y qué pasaría con otra?
3. ¿Qué entrada la haría fallar y cómo lo controla?
4. Ante una línea nueva propuesta en el momento, ¿qué salida esperas?

Predice antes de ejecutar. Si el resultado no coincide, depura con un punto de interrupción y explica la diferencia: saber localizarla forma parte de la defensa.

Quien revisa propone la entrada nueva en el momento, eligiendo una de estas situaciones:

| Entrada propuesta | Qué debe predecir quien defiende | Dónde se decide |
| :--- | :--- | :--- |
| Código en minúsculas y con espacios alrededor | Se normaliza y puede aceptarse | `Formatos.interpretar` |
| Carné revocado con fecha correcta | Rechazo sin entrar en el historial | `clasificar` |
| Misma lectura en otra puerta | Se considera distinta | `equals` de `Lectura` |
| Puerta `X1` | Formato erróneo | Expresión regular |
| Lote sin ninguna línea | Cifras a cero y exportaciones vacías | `JornadaAccesos` |

La defensa se considera superada cuando la persona localiza la línea que toma la decisión, explica el resultado con sus palabras y propone qué cambiaría si el cliente modificara la regla. Recitar el código de memoria no basta, y tampoco es necesario.

##### Paso 7. Cerrar el repositorio

Antes de confirmar la ficha, el equipo recorre esta lista delante de una sola pantalla:

1. No quedan *pull requests* abiertas sin explicación.
2. Cada *issue* terminado está cerrado y en la columna **Hecho**.
3. No se han confirmado carpetas de compilación como `target/`.
4. Ningún archivo contiene datos personales, contraseñas ni rutas propias de un equipo.
5. `main` compila y `DemoRegresion` termina correctamente desde el clon limpio.
6. El archivo `README.md` indica qué clase ejecutar y qué salida esperar.

Para el último punto bastan unas líneas: nombre de la aplicación, requisitos (Java 21 y Maven), clase principal de la regresión y enlace relativo a `pr/docs/sprint5-memoria.md`. Otra portavocía intenta seguirlas sin ayuda; donde se atasque, se corrige el texto, no se explica de viva voz.

!!! warning "Los roles coordinan, no eximen"
    La portavocía habla por el equipo en la puesta en común, pero cada integrante defiende su propio código.

**Transferencia a la bolsa:** completa la misma ficha para tu proyecto, con su recorrido, sus límites y una defensa individual por persona.

Confirma con `Ctrl+K`, mensaje `docs(pr): cerrar la gestión en memoria` y `Refs #n`, usa **Commit and Push** y abre la *pull request*.

#### Cierre y entregables del día

=== "Equipo de 3 miembros"

    | Autor/a | Defiende | Revisa a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Su funcionalidad | Secretario | Defendida |
    | Portavoz | Su funcionalidad | Coordinador | Defendida |
    | Secretario | Su funcionalidad | Portavoz | Defendida |

=== "Equipo de 4 miembros"

    | Autor/a | Defiende | Revisa a | Estado esperado |
    | :--- | :--- | :--- | :--- |
    | Coordinador | Su funcionalidad | Secretario | Defendida |
    | Portavoz | Su funcionalidad | Coordinador | Defendida |
    | Resp. material | Su funcionalidad | Portavoz | Defendida |
    | Secretario | Su funcionalidad | Resp. material | Defendida |

- [ ] El clon limpio compila y pasa la regresión.
- [ ] Mi fila enlaza con *issue* y *pull request* reales.
- [ ] Puedo justificar mi estructura de datos.
- [ ] Los límites están escritos.

!!! info "Única entrega en el aula virtual"
    La URL del repositorio compartido del equipo, una sola vez para todo el sprint. La ficha de cierre y la autoría quedan en él.

---

## Resumen del Sprint 5 completado

La app de control de acceso mediante QR gestiona en memoria su catálogo y la actividad registrada: matrices, listas, conjuntos, mapas, genéricos, expresiones regulares, *streams* e intercambio inicial en XML y JSON.

### Evidencias en el repositorio

| Bloque | Ruta | Qué demuestra |
| :--- | :--- | :--- |
| Entidades | `src/main/java/es/azahartech/caminas/modelo/` | Carnés, lecturas y claves estables |
| Matrices | `src/main/java/es/azahartech/caminas/negocio/` | Recuento por día y franja |
| Reglas y consultas | `src/main/java/es/azahartech/caminas/negocio/` | Colecciones, genéricos, regex y *streams* |
| Intercambio | `src/main/java/es/azahartech/caminas/negocio/` | XML y JSON en memoria |
| Demostraciones | `src/main/java/es/azahartech/caminas/presentacion/` | Resultados previstos y regresión |
| Carga nominal | `pr/docs/sprint5-carga.md` | Primer lote integrado |
| Actividad | `pr/docs/sprint5-semana14.md` | Consultas y decisiones pendientes |
| Cierre | `pr/docs/sprint5-memoria.md` | Recorrido, límites y autoría |

### Autoría por integrante

=== "Equipo de 3 miembros"

    | Autor/a | *Issues* y *pull requests* propios | Archivos que defiende | Revisor/a | Estado |
    | :--- | :--- | :--- | :--- | :--- |
    | Coordinador | Enlazados en la ficha | Su consulta y su caso | Portavoz | Revisado |
    | Portavoz | Enlazados en la ficha | Su consulta y su caso | Secretario | Revisado |
    | Secretario | Enlazados en la ficha | Su consulta y su caso | Coordinador | Revisado |

=== "Equipo de 4 miembros"

    | Autor/a | *Issues* y *pull requests* propios | Archivos que defiende | Revisor/a | Estado |
    | :--- | :--- | :--- | :--- | :--- |
    | Coordinador | Enlazados en la ficha | Su consulta y su caso | Portavoz | Revisado |
    | Portavoz | Enlazados en la ficha | Su consulta y su caso | Resp. material | Revisado |
    | Resp. material | Enlazados en la ficha | Su consulta y su caso | Secretario | Revisado |
    | Secretario | Enlazados en la ficha | Su consulta y su caso | Coordinador | Revisado |

### Criterios prácticos de autoría

- Cada integrante tiene confirmaciones propias con mensajes *Conventional Commits*.
- Cada aportación queda trazada: *issue* → rama `feature/...` → *pull request* → `main`.
- Cada integrante ha revisado una aportación ajena con una comprobación concreta.
- Cada integrante explica su código y predice el resultado de una entrada nueva.
- Los datos de prueba son inventados y no identifican a ninguna persona.

!!! info "Única entrega en el aula virtual"
    Entregad **solo la URL del repositorio compartido del equipo**, una única vez por equipo para todo el sprint. No se entregan archivos sueltos, ZIP ni enlaces a confirmaciones o *pull requests*. Comprobad que `main` contiene la versión final y que el profesorado tiene acceso.


