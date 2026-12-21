# Movilidad Digital

Sistema para administrar el traslado de personas y carga, que gestiona el ciclo de vida completo de un viaje: desde la solicitud del cliente hasta la finalización del servicio.

> Trabajo práctico integrador de **ISFPP 2026** (Programación Orientada a Objetos). Desarrollo grupal de 2 o 3 integrantes, entrega individual.

---

## Tabla de contenidos

1. [Objetivos](#1-objetivos)
2. [Descripción del sistema](#2-descripción-del-sistema)
3. [Alcance](#3-alcance)
4. [Usuarios destinatarios](#4-usuarios-destinatarios)
5. [Reglas de negocio](#5-reglas-de-negocio)
6. [Requisitos](#6-requisitos)
7. [Definiciones técnicas y de diseño](#7-definiciones-técnicas-y-de-diseño)
8. [Modelo de clases inicial](#8-modelo-de-clases-inicial)
9. [Modalidad de trabajo](#9-modalidad-de-trabajo)
10. [Entregables](#10-entregables)
11. [Cronograma](#11-cronograma)
12. [Estructura sugerida del repositorio](#12-estructura-sugerida-del-repositorio)
13. [Instalación y ejecución](#13-instalación-y-ejecución)
14. [Integrantes](#14-integrantes)

---

## 1. Objetivos

**General:** resolver un problema del mundo real (real o hipotético) aplicando POO, desarrollando las competencias y habilidades prácticas que se requieren en el desempeño profesional. Se analiza, diseña y desarrolla una aplicación completa a partir de un caso con características de proyecto.

**Del sistema:** administrar el ciclo de vida de un viaje (traslado de personas o carga), desde que el cliente lo solicita hasta que el servicio se presta y se califica.

## 2. Descripción del sistema

Aplicación de **gestión de viajes** en la que todos los usuarios se registran y son, por defecto, **clientes** (pueden solicitar viajes). Opcionalmente, un usuario puede **también ser conductor**: debe registrar su licencia, uno o más vehículos y el tipo de servicio que brindará con cada uno (traslado de personas o de cargas).

### Flujo general de un viaje

1. El cliente indica **origen**, **destino**, **tipo de servicio** (personas o carga) y **categoría de vehículo** requerida.
2. La aplicación muestra alternativas con **precios, tiempos de recorrido**, etc.
3. El cliente **solicita** una de las alternativas.
4. La solicitud se muestra a todos los conductores **disponibles** que reúnen las condiciones.
5. El **primer conductor que acepta** comienza su viaje al origen.
6. Cuando el cliente sube al vehículo (o entrega la carga), el viaje queda **iniciado**.
7. Al llegar a destino, el viaje se da por **finalizado**.
8. Cliente y conductor se **califican mutuamente**. Ninguno conoce la calificación que obtuvo.

### Flujo del conductor

Antes de prestar servicios, el conductor debe:

- Indicar qué **vehículo** usará (si tiene más de uno registrado).
- Indicar la **categoría de vehículo** que acepta: desde la categoría mayor hasta la menor que está dispuesto a tomar.
- Cambiar su estado de **Fuera de Servicio** a **Disponible**.

Al recibir una solicitud, la aplicación avisa a todos los conductores *Disponibles* que cumplen con el servicio pedido. El primero que acepta inicia su **Viaje a Origen**; al llegar y subir al pasajero o la carga, comienza el **Viaje a Destino**. Al finalizar, queda nuevamente **Disponible**.

## 3. Alcance

### Incluye

- Registro de usuarios (todos son clientes).
- Alta de un usuario como conductor (licencia, vehículos, tipos de servicio por vehículo) y cambio de rol activo (cliente / conductor).
- Solicitud de viajes con selección de origen, destino, tipo de servicio y categoría de vehículo.
- Cotización de alternativas (precio y tiempo de recorrido).
- Ciclo de vida del viaje: solicitado, aceptado, iniciado, finalizado, cancelado y rechazado.
- Gestión del estado del conductor (Fuera de Servicio, Disponible, Viaje a Origen, Viaje a Destino).
- Calificación mutua cliente ↔ conductor al finalizar el viaje.
- Cancelación de viajes por parte del cliente o del conductor, con registro del motivo.
- Rechazo automático de viajes que ningún conductor acepta en un tiempo determinado, con aviso al cliente.
- Registro histórico de los cambios de estado de cada viaje.
- Interfaz gráfica, parametrización y persistencia de datos.
- Generación de informes.
- Manejo de hilos.

### Fuera de alcance

> *A definir y completar por el equipo, para evitar malentendidos (por ejemplo: pagos reales, integración con mapas o servicios externos, etc.).*

## 4. Usuarios destinatarios

| Rol | Descripción |
|-----|-------------|
| **Cliente** | Todo usuario registrado. Solicita viajes y califica al conductor. |
| **Conductor** | Usuario que además registró su licencia y vehículos. Acepta viajes y califica al cliente. |

## 5. Reglas de negocio

### Estados del viaje

`SOLICITADO` → `ACEPTADO` → `INICIADO` → `FINALIZADO`

Estados alternativos: `CANCELADO` y `RECHAZADO`.

### Estados del conductor

`FUERA_DE_SERVICIO` → `DISPONIBLE` → `VIAJE_A_ORIGEN` → `VIAJE_A_DESTINO` → (vuelve a `DISPONIBLE`)

### Calificaciones

| Valor | Calificación |
|:-----:|--------------|
| 0 | NO_CALIFICADO |
| 1 | MALO |
| 2 | REGULAR |
| 3 | BUENO |
| 4 | MUY_BUENO |
| 5 | EXCELENTE |

- Cliente y conductor califican el viaje al finalizar; **ninguno ve la calificación que recibió**.
- Si el viaje se cancela, **nadie califica**.

### Cancelaciones

- Un viaje puede cancelarse **en cualquier momento, excepto cuando está finalizado**.
- **Cliente cancela antes de que esté aceptado:** sin costo.
- **Cliente cancela después de aceptado:** costo proporcional al recorrido y tiempo empleado por el conductor hasta la cancelación.
- **Conductor cancela un viaje aceptado** (por ejemplo, rotura del vehículo): no hay calificaciones y **debe registrarse el motivo**.

### Rechazo automático

Si un cliente solicita un viaje y, en un tiempo determinado, ningún conductor lo acepta, la aplicación lo pasa a **rechazado** y se lo avisa al cliente.

### Categorías, tipos y servicios

| Categoría de vehículo | Valor |
|-----------------------|:-----:|
| ESTANDAR | 1 |
| CONFORT | 2 |
| PREMIUM | 3 |

- **Tipo de vehículo:** `AUTO`, `MOTO`.
- **Tipo de servicio:** `PASAJEROS`, `ENVIOS` (cada vehículo admite 1 o 2, sin repetir).
- **Costo del servicio:** se calcula a partir de `tarifaBase`, `precioKm` y `precioMinuto`.

## 6. Requisitos

### Funcionales

1. Registrar usuarios y permitir que cualquiera de ellos solicite viajes.
2. Dar de alta a un usuario como conductor (licencia, vehículos y tipos de servicio) y permitir cambiar el rol activo.
3. Permitir al conductor elegir vehículo, categorías que acepta y su estado (Fuera de Servicio / Disponible).
4. Cotizar y ofrecer alternativas de viaje (precio, tiempo de recorrido).
5. Solicitar, aceptar, iniciar y finalizar viajes.
6. Cancelar viajes (cliente o conductor) con cálculo de costo y registro del motivo.
7. Rechazar automáticamente los viajes no aceptados en el tiempo establecido.
8. Calificar mutuamente al finalizar el viaje, de forma oculta para el calificado.
9. Registrar el historial de estados de cada viaje.
10. Generar informes.

### No funcionales

1. Interfaz gráfica adecuada para la gestión de la aplicación.
2. **Parametrización** y **persistencia** de los datos.
3. Uso de **hilos** en la implementación.
4. La aplicación debe poder **instalarse y ejecutarse sin editar líneas de código**: toda configuración se realiza mediante **archivos de texto**.
5. Pruebas unitarias de la lógica de la aplicación (**JUnit**).
6. Documentación del código generada con **JavaDoc**.

### Restricciones y supuestos

- El desarrollo se realiza aplicando **Programación Orientada a Objetos**.
- Se recomienda utilizar **Git** para gestionar el desarrollo.
- En la entrega se eliminan clases sin uso y código comentado.

## 7. Definiciones técnicas y de diseño

> Esta sección sigue la estructura del *apunte de documento de alcance*. Las opciones marcadas como **propuesta** deben ser confirmadas o ajustadas por el equipo.

### 7.1 Arquitectura del sistema

Arquitectura en **tres capas** (propuesta):

| Capa | Responsabilidad |
|------|-----------------|
| **Presentación** | Interfaz gráfica: ingreso de consultas y visualización de resultados. |
| **Negocio / Lógica** | Reglas del dominio: usuarios, conductores, vehículos, viajes, servicios y cálculo de costos. |
| **Datos** | Acceso y persistencia de la información. |

### 7.2 Patrones de diseño (propuesta)

| Patrón | Uso previsto |
|--------|--------------|
| **MVC** | Organizar la interfaz gráfica y separar responsabilidades. |
| **DAO** | Separar el acceso a datos de la lógica de negocio. |
| **Singleton** | Controlar instancias únicas de la clase principal de gestión. |

### 7.3 Tecnologías y herramientas (propuesta)

| Aspecto | Elección |
|---------|----------|
| Lenguaje | Java SE |
| IDE | Eclipse (o equivalente) |
| Persistencia | Archivos / base de datos *(a definir)* |
| Testing | JUnit |
| Documentación | JavaDoc |
| Control de versiones | Git |
| Concurrencia | Hilos (threads) de Java |

## 8. Modelo de clases inicial

Diagrama de clases preliminar (no definitivo, guía el desarrollo):

![Diagrama de clases](docs/diagrama_clases.jpg)

### Clases principales y responsabilidades

| Clase | Atributos principales | Responsabilidad |
|-------|----------------------|-----------------|
| **Usuario** | `nombre`, `telefono`, `email`, `rolActivo` | Persona registrada. Puede darse de alta como conductor (`altaConductor`) y alternar su rol activo (`cambiarRolActivo`). |
| **Cliente** | `viajes` | Rol de cliente. Consulta si está en viaje (`enViaje`) y agrega viajes (`agregarViaje`). |
| **Conductor** | `licenciaConducir`, `estadoConductor`, `vehiculos`, `vehiculoActivo`, `categoriaVehiculoActivo`, `viajes` | Rol de conductor. Administra sus vehículos y viajes (`agregarVehiculo`, `agregarViaje`). |
| **Vehiculo** | `patente`, `modelo`, `capacidadPasajeros`, `categoriaVehiculo`, `tipoVehiculo`, `tipoServicios`, `ubicacion` | Vehículo del conductor. Admite 1 o 2 tipos de servicio (`agregarTipoServicio`). |
| **Viaje** | `id (UUID)`, `motivoCancelacion`, `cliente`, `conductor`, `vehiculo`, `origen`, `destino`, `servicio`, `calificacionConductor`, `calificacionCliente`, `rolCancela`, `registroViaje` | Núcleo del sistema. Gestiona el ciclo de vida: `solicitar`, `aceptar`, `iniciar`, `finalizar`, `cancelar`, `rechazar`, `estadoActual`. |
| **RegistroViaje** | `fechaHora`, `estadoViaje` | Historial de cambios de estado de un viaje. |
| **Servicio** | `nombre`, `tarifaBase`, `precioKm`, `precioMinuto`, `categoriaVehiculo`, `tipoVehiculo`, `tipoServicio` | Define la tarifa. Calcula el costo (`calcularCosto(km, minutos)`). |
| **Ubicacion** | `latitud`, `longitud` | Punto geográfico. Calcula distancias (`calcularDistancia`). |

### Enumeraciones

| Enumeración | Valores |
|-------------|---------|
| `EstadoConductor` | `FUERA_DE_SERVICIO`, `DISPONIBLE`, `VIAJE_A_ORIGEN`, `VIAJE_A_DESTINO` |
| `EstadoViaje` | `SOLICITADO`, `ACEPTADO`, `INICIADO`, `FINALIZADO`, `CANCELADO`, `RECHAZADO` |
| `RolUsuario` | `CLIENTE`, `CONDUCTOR` |
| `CalificacionViaje` | `NO_CALIFICADO (0)`, `MALO (1)`, `REGULAR (2)`, `BUENO (3)`, `MUY_BUENO (4)`, `EXCELENTE (5)` |
| `CategoriaVehiculo` | `ESTANDAR (1)`, `CONFORT (2)`, `PREMIUM (3)` |
| `TipoVehiculo` | `AUTO`, `MOTO` |
| `TipoServicio` | `PASAJEROS`, `ENVIOS` |

### Relaciones destacadas

- `Usuario` **compone** a `Cliente` (1) y a `Conductor` (0..1).
- `Conductor` agrega 1..* `Vehiculo` y mantiene un `vehiculoActivo`.
- `Vehiculo` se asocia a una `CategoriaVehiculo`, un `TipoVehiculo`, 1..2 `TipoServicio` (únicos) y una `Ubicacion`.
- `Viaje` compone 0..* `RegistroViaje` y referencia un `Servicio`, un cliente, un conductor, un vehículo, un origen y un destino.
- `Cliente` y `Conductor` mantienen una colección de `Viaje` (0..*).

## 9. Modalidad de trabajo

- Trabajo **en grupo de dos o tres integrantes**.
- Se aconseja usar **Git** para gestionar el desarrollo.
- La **entrega es individual**.
- Los trabajos son **tutelados** por los docentes de la cátedra.

## 10. Entregables

La aplicación debe contar con interfaz gráfica adecuada, permitir parametrización y persistencia de datos, generar informes y manejar hilos. La presentación incluye:

### a) Código del proyecto

- Todos los archivos fuente, archivos de datos, configuraciones y bibliotecas (`.jar`) utilizadas.
- Debe poder instalarse y ejecutarse **sin editar líneas de código**; toda configuración, en archivos de texto.
- Eliminar clases no utilizadas, código comentado, etc.
- Incluir los archivos de test (clases **JUnit**).

### b) Manual de usuario

Breve descripción de lo que realiza la aplicación, configuración e instrucciones de uso, con **ejemplos que muestren distintos resultados** según las opciones que elige el usuario.

### c) Manual de desarrollo

Documentación que explique cómo está construida y cómo funciona la aplicación:

- Gráficos y diagramas (UML de clases, diagramas de secuencia, diseño de capas, etc.).
- Estructuras de datos y su uso en la implementación.
- Persistencia de datos.
- Patrones de diseño utilizados.
- Documentación del código generada con **JavaDoc**.
- Errores detectados, posibles mejoras y extensiones.
- Conclusiones del proyecto (estructuras utilizadas, diseño por capas, patrones implementados, etc.).

### d) Presentación

PowerPoint o PDF para mostrar el proyecto.

> Las entregas se suben al sitio de la materia en un **archivo comprimido** con el proyecto y la documentación correspondiente, el día indicado para cada etapa.

## 11. Cronograma

| Etapa | Fecha |
|-------|:-----:|
| Alcance del proyecto. Diagramas UML. Capa lógica. Archivo de datos. Testing. | 07/10/2026 |
| Capa de presentación (ingresar consultas y mostrar resultados). | 21/10/2026 |
| Persistencia. Manejo de hilos. Documentación final. | 11/11/2026 |

## 12. Estructura sugerida del repositorio

```
movilidad-digital/
├── src/                # Código fuente (capas: presentación, negocio, datos)
├── test/               # Pruebas JUnit
├── lib/                # Bibliotecas (.jar)
├── config/             # Archivos de configuración (texto)
├── data/               # Archivos de datos
├── docs/
│   ├── diagrama_clases.jpg
│   ├── manual_usuario.pdf
│   ├── manual_desarrollo.pdf
│   ├── javadoc/
│   └── presentacion.pdf
└── README.md
```

## 13. Instalación y ejecución

> *A completar cuando el proyecto esté implementado.*

```bash
# 1. Clonar el repositorio
git clone <url-del-repositorio>
cd movilidad-digital

# 2. Revisar/ajustar la configuración (sólo archivos de texto)
#    config/...

# 3. Compilar y ejecutar
#    (instrucciones a definir)
```

## 14. Integrantes

| Nombre | Legajo | Usuario de GitHub |
|--------|--------|-------------------|
| *Completar* | | |
| *Completar* | | |
| *Completar* | | |

---

**Materia:** ISFPP — 2026
