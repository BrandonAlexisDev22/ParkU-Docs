# Historias de Usuario

## 1. Introducción

Esta sección contiene las Historias de Usuario (HU) definidas para el proyecto **ParkU**.

Las Historias de Usuario representan las necesidades funcionales identificadas para los diferentes actores del sistema y describen las funcionalidades que ParkU debe proporcionar para apoyar los procesos de gestión del parqueadero.

Cada Historia de Usuario se complementa con sus respectivos criterios de aceptación, los cuales permiten establecer las condiciones que deben cumplirse para considerar implementada y validada una funcionalidad.

## 2. Estructura de una Historia de Usuario

Las Historias de Usuario se documentan utilizando la siguiente estructura:

```text
HU-[código] — [Nombre de la Historia]

Como [actor]
Quiero [funcionalidad]
Para [beneficio o propósito]

Criterios de Aceptación

- CA-01: ...
- CA-02: ...
- CA-03: ...
```

Cuando la información esté disponible en la matriz original, también se conservarán los datos asociados a la historia, como:

* Código de la Historia de Usuario.
* Épica o proceso.
* Actor.
* Descripción.
* Criterios de aceptación.
* Prioridad.
* Estimación.
* Observaciones u otros campos definidos en la matriz.

## 3. Organización

Las Historias de Usuario se organizan por los procesos funcionales de ParkU.

### 01 — Configuración

Incluye las historias relacionadas con la configuración de roles, permisos y demás elementos de configuración del sistema.

**Ubicación:** `./01-configuration/`

### 02 — Usuarios

Incluye las historias relacionadas con la gestión de usuarios y el acceso al sistema.

**Ubicación:** `./02-users/`

### 03 — Parqueaderos y Celdas

Incluye las historias relacionadas con la gestión de parqueaderos, celdas, ocupación y disponibilidad de espacios.

**Ubicación:** `./03-parking-and-spaces/`

### 04 — Control de Ingreso y Salida

Incluye las historias relacionadas con conductores, vehículos, asignación de celdas y control de entrada y salida.

**Ubicación:** `./04-vehicle-entry-and-exit/`

### 05 — Reservas

Incluye las historias relacionadas con las reservas de vehículos SENA, personas con movilidad reducida, visitantes y disponibilidad de celdas.

**Ubicación:** `./05-reservations/`

### 06 — Seguridad e Incidentes

Incluye las historias relacionadas con la gestión de incidentes y novedades del parqueadero.

**Ubicación:** `./06-security-and-incidents/`

### 07 — Reconocimiento de Placas

Incluye las historias relacionadas con la gestión y trazabilidad de la información asociada a las placas de los vehículos.

**Ubicación:** `./07-license-plate-recognition/`

### 08 — Medición y Desempeño

Incluye las historias relacionadas con indicadores, reportes, estadísticas y seguimiento del comportamiento del parqueadero.

**Ubicación:** `./08-measurement-and-performance/`

## 4. Relación con otros documentos

Las Historias de Usuario constituyen una parte fundamental de la trazabilidad del proyecto.

La relación esperada entre los diferentes artefactos es:

```text
Historia de Usuario
        │
        ├── Criterios de Aceptación
        │
        ├── Caso de Uso
        │
        ├── Diseño / Interfaz
        │
        ├── Implementación
        │
        └── Pruebas
```

Esta relación permitirá verificar posteriormente qué funcionalidades han sido analizadas, diseñadas, implementadas y probadas.

## 5. Fuente de las Historias de Usuario

Las Historias de Usuario documentadas en esta sección se basan en la **Matriz de Historias de Usuario del proyecto ParkU**.

La matriz constituye la fuente principal para los códigos, descripciones y criterios de aceptación de las Historias de Usuario.

La **Ficha Técnica del Proyecto Formativo** se utiliza como fuente complementaria para contextualizar los procesos, alcance y objetivos del sistema.

## 6. Criterio de conservación

Las Historias de Usuario serán trasladadas a este repositorio manteniendo su contenido original.

No se realizarán modificaciones sobre el significado, alcance o criterios de aceptación sin dejar constancia del cambio correspondiente.

Cuando se identifiquen inconsistencias, duplicidades o aspectos que requieran aclaración, estos serán documentados como observaciones para su posterior validación.

## 7. Estado

Esta documentación se encuentra en proceso de construcción y organización a partir de la matriz oficial de Historias de Usuario del proyecto.
