# Simulación de Líneas de Colectivos Urbanos

Simulador de una red de transporte urbano de colectivos. Muestra cómo circulan las líneas por sus recorridos, cómo suben y bajan los pasajeros en cada parada y qué tan llenos viajan, y evalúa la calidad del servicio con dos indicadores: **índice de satisfacción** y **ocupación promedio**.

> Laboratorio de **Programación 2** — Licenciatura en Informática, Facultad de Ingeniería, Universidad Nacional de la Patagonia San Juan Bosco (UNPSJB).
> Trabajo individual.

---

## Tabla de contenidos

1. [Descripción](#1-descripción)
2. [Consigna del laboratorio](#2-consigna-del-laboratorio)
3. [Estructura del proyecto](#3-estructura-del-proyecto)
4. [Archivos de datos y configuración](#4-archivos-de-datos-y-configuración)
5. [Requisitos](#5-requisitos)
6. [Ejecución](#6-ejecución)
7. [Interpretación de resultados](#7-interpretación-de-resultados)
8. [Indicadores](#8-indicadores)
9. [Ejemplo de uso](#9-ejemplo-de-uso)
10. [Condiciones y entrega](#10-condiciones-y-entrega)
11. [Documentación a presentar](#11-documentación-a-presentar)
12. [Autor](#12-autor)

---

## 1. Descripción

El programa sirve para:

- **Simular el recorrido** de las líneas, parada por parada, con sus viajes de ida y de vuelta.
- **Recrear la demanda** de pasajeros, que se genera de forma aleatoria en cada parada.
- **Evaluar la calidad del servicio** mediante la satisfacción de los pasajeros y la ocupación promedio de cada colectivo.
- **Probar escenarios** cambiando la capacidad de los colectivos, la cantidad de pasajeros o la cantidad de vueltas, y comparar resultados.

Los datos de entrada (paradas, líneas y parámetros) se definen en **archivos de texto editables**. Al finalizar, el programa guarda el detalle de lo ocurrido y las estadísticas finales en un archivo de salida.

## 2. Consigna del laboratorio

Desarrollar un sistema utilizando las **estructuras de datos y TADs** que correspondan y una adecuada interfaz con el usuario. La complejidad del proyecto y las entregas incrementales deben ser adecuadas al problema y consensuadas con la cátedra.

### Incremento 1

- Cargar desde archivos de texto la información de **líneas y paradas** que modelan la red de colectivos.
- Generar los **pasajeros** distribuidos en las distintas paradas y **un colectivo por línea**, que realiza un solo recorrido.
- Para cada colectivo, mostrar las paradas por las que pasa y los pasajeros que suben y bajan en cada una.

### Incremento 2

- Cada colectivo puede hacer **más de un recorrido** dentro de su línea.
- Cada colectivo tiene una **capacidad máxima** de pasajeros. Si el colectivo que llega se completa, los pasajeros restantes esperan al siguiente.
- Cálculo del **índice de satisfacción del cliente** y de la **ocupación promedio** de los colectivos (ver [Indicadores](#8-indicadores)).
- Entrega de toda la documentación solicitada.

## 3. Estructura del proyecto

Proyecto **Maven** (carpeta `TP_FINAL`), organizado en paquetes:

| Paquete | Clases principales | Responsabilidad |
|---------|--------------------|-----------------|
| `main` | `SimulacionColectivos` | Punto de entrada. Carga paradas y líneas, genera pasajeros y colectivos, ejecuta la simulación y guarda los resultados. Es la única clase que el usuario necesita ejecutar. |
| `config` | `Configuracion` | Lee los parámetros desde `config.properties`: capacidad de los colectivos, cantidad de asientos, pasajeros por parada, número de vueltas y rutas de archivos. No requiere modificar código. |
| `modelo` | `Parada`, `Linea`, `Colectivo`, `Pasajero` | Elementos del sistema de transporte. Una línea es un recorrido ordenado de paradas; los colectivos la recorren y transportan pasajeros que esperan en una parada y van a un destino dentro del recorrido. Definen quién sube, cuándo se baja y cómo se califica el viaje. |
| `io` | `Datos` | Lee `parada.txt` y `linea.txt` y arma la red de transporte. |
| `logica` | `Simulador` | Motor de la simulación: avanza los colectivos parada por parada y calcula las estadísticas finales. |
| `util` | `AdministracionPasajeros`, `AdministracionColectivos` | Generación de pasajeros aleatorios y de colectivos. |
| `presentacion` | `SimulacionOutput` | Informa cada evento por consola y en el archivo de salida. Si el archivo no puede crearse, muestra solo por consola. |

### Funcionamiento del simulador

- Los colectivos se procesan **de a uno, en el orden de la lista**: cada uno completa todo su recorrido antes de que arranque el siguiente.
- En cada parada **bajan** los pasajeros que llegaron a su destino y **suben** los que esperan, hasta completar la capacidad del colectivo.
- Al terminar un recorrido, si quedan vueltas por dar, se generan **nuevos pasajeros aleatorios** para su línea (respetando el máximo por parada) y el colectivo vuelve a comenzar, hasta cumplir la cantidad de vueltas configurada.
- Al finalizar todos los colectivos se calculan las **estadísticas finales**.

## 4. Archivos de datos y configuración

Todos se encuentran en la carpeta `data/`:

| Archivo | Contenido |
|---------|-----------|
| `parada.txt` | Paradas de la red. **Debe estar guardado en UTF-8.** |
| `linea.txt` | Líneas y sus recorridos. |
| `config.properties` | Parámetros de la simulación (`cantidadAsientos`, `maxPasajerosColectivo`, `maxPasajerosPorParada`, `maxVueltas`, rutas de archivos). |
| `salida_simulacion.txt` | Archivo de salida generado por la simulación. |

**Formato de los archivos de datos:**

- El separador es el punto y coma (`;`).
- Las líneas que comienzan con `#` y las líneas vacías se ignoran.
- Los registros con formato incorrecto se omiten.
- Si algún archivo no se encuentra, el programa informa el error y se detiene.

## 5. Requisitos

- **Java JDK 21** o superior (`java -version`)
- **Maven** (`mvn -version`)
- Conexión a internet la **primera vez** que se ejecuta (Maven descarga las dependencias)

## 6. Ejecución

> Ejecutar siempre **desde la carpeta `TP_FINAL`** (la que contiene `pom.xml`): las rutas de los archivos son relativas y, si se ejecuta desde otra carpeta, el programa no encontrará los datos.

### Opción A: desde el editor (VSCode o Eclipse)

1. Abrir `TP_FINAL` como proyecto Maven (VSCode con la extensión *Maven for Java*; Eclipse con *Import → Existing Maven Projects*).
2. Abrir `src/main/java/main/SimulacionColectivos.java`.
3. Presionar **Run** (▶) sobre el método `main`.
4. La simulación se muestra en la consola y se guarda en `data/salida_simulacion.txt`.

### Opción B: desde la terminal

```bash
cd TP_FINAL
mvn compile
mvn exec:java -Dexec.mainClass=main.SimulacionColectivos
```

### Opción C: con interfaz gráfica

```bash
cd TP_FINAL
mvn javafx:run
```

Se abre una ventana con un botón **Iniciar**; al presionarlo, la simulación se muestra en pantalla.

## 7. Interpretación de resultados

| Salida | Significado |
|--------|-------------|
| `=== LÍNEA X ===` | Inicio del recorrido de un colectivo. Se procesan de a uno: primero se muestra completo el recorrido de la línea IDA, luego VUELTA, y así con las demás líneas. |
| `[LLEGADA]` | Un colectivo llegó a una parada. Indica la línea y la dirección. |
| `[+]` | Un pasajero subió al colectivo. |
| `[-]` | Un pasajero bajó del colectivo. |
| `Bajaron: X \| Subieron: Y \| A bordo: Z` | Resumen de la parada: pasajeros que bajaron, que subieron y que quedan a bordo. |
| `[!]` | **Advertencia:** el colectivo se llenó y quedan pasajeros esperando en la parada. |
| `[FIN]` | Un colectivo terminó su recorrido. Si `maxVueltas` es mayor que 1, aparece una vez por vuelta y el colectivo vuelve a empezar con pasajeros nuevos. |
| `=== SIMULACIÓN FINALIZADA ===` | Termina la simulación; a continuación aparecen las estadísticas finales. |

## 8. Indicadores

### Índice de satisfacción del cliente

Valor entre 0 y 1 que resume qué tan conformes quedaron los pasajeros. Cada pasajero evalúa el servicio:

| Situación del pasajero | Calificación |
|------------------------|:------------:|
| Viajó sentado y subió al primer colectivo | 5 |
| Viajó parado y subió al primer colectivo | 4 |
| Perdió un colectivo (esperó al segundo) | 3 |
| Perdió dos o más colectivos | 2 |
| No pudo subir a ningún colectivo *(según la consigna)* | 1 |

**Fórmula:**

```
índice = suma de calificaciones / (cantidad de pasajeros × 5)
```

Ejemplo de la consigna: 20 pasajeros con 5, 40 con 4, 15 con 3, 10 con 2 y 15 con 1:

```
(20·5 + 40·4 + 15·3 + 10·2 + 15·1) / (100·5) = 0,68
```

Un valor cercano a **1** indica un servicio muy bueno; cercano a **0,4**, que casi todos viajaron en malas condiciones.

### Ocupación promedio

Valor entre 0 y 1 **por colectivo**: qué porción de su capacidad se usó en promedio a lo largo del recorrido, calculada como promedio de la ocupación de cada tramo entre paradas.

Ejemplo de la consigna: colectivo con capacidad 30 que recorre P1→P2 con 20 pasajeros, P2→P3 con 30 y P3→P4 con 10:

```
(20/30 + 30/30 + 10/30) / 3 ≈ 0,66
```

- Valores **altos** (cerca de 1): la línea trabaja casi al límite y es probable que haya advertencias `[!]`.
- Valores **bajos** (cerca de 0): la línea tiene capacidad de sobra.

> **Nota:** como los colectivos se simulan uno tras otro y varias líneas comparten paradas, los primeros en circular levantan a los pasajeros de las paradas compartidas. Un valor bajo puede indicar que la línea se ejecuta después de otras y no solo que tenga poca demanda.

## 9. Ejemplo de uso

Configuración: `cantidadAsientos=5`, `maxPasajerosColectivo=10`, `maxPasajerosPorParada=3`, `maxVueltas=1`.

Fragmento de la salida, con una advertencia de colectivo lleno:

```
[LLEGADA] Línea 1-IDA llegó a Dorrego, 416
 Bajaron: 0 | Subieron: 0 | A bordo: 10
 [!] Colectivo lleno en Dorrego, 416. Quedan esperando: 2
```

**Lectura de las estadísticas finales** (con esta configuración):

- **Satisfacción 0,83:** en promedio los pasajeros lograron cerca del 83 % de la calificación máxima. No llega a 1,00 porque con solo 5 asientos varios viajaron parados y otros esperaron un colectivo más porque el primero estaba lleno.
- **Líneas 1-IDA (0,85), 1-VUELTA (0,84) y 5-VUELTA (0,75):** las más utilizadas; son las que más veces se llenaron y muestran varias advertencias `[!]`.
- **Línea 6-IDA (0,15):** ocupación muy baja. Comparte sus primeras paradas (por ejemplo *1 De Marzo, 405* y *Marcos A. Zar*) con otras líneas que ya pasaron y se llevaron a los pasajeros, por eso empieza vacía y nunca supera los 3 a bordo.
- **Demás líneas (0,37 a 0,63):** capacidad de sobra, pero no desaprovechadas.

## 10. Condiciones y entrega

- Trabajo **individual**.
- Envío al sitio de la materia.
- Consultas en las clases prácticas; desarrollo en horario extra clase.

| Presentación | Fecha |
|--------------|:-----:|
| Primera presentación (Incremento 1) | 11/06/25 |
| Presentación final (Incremento 2) | 24/06/25 |

## 11. Documentación a presentar

1. Introducción
2. Planteo del problema
3. Análisis de las estructuras seleccionadas
4. Diagrama de clases
5. Implementación de la solución
6. Manual de funcionamiento (ingreso de datos, pruebas, resultados de salida)
7. Errores detectados (si existe alguno y bajo qué condiciones se produce)
8. Lotes de prueba
9. Posibles mejoras y extensiones
10. Conclusiones

## 12. Autor

| Nombre | Legajo | Usuario de GitHub |
|--------|--------|-------------------|
| *Completar* | | |

---

**Materia:** Programación 2 — Licenciatura en Informática, UNPSJB
