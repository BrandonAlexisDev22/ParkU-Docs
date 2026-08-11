# Requisitos

## 1. Introducción

Este apartado contiene la documentación relacionada con los requisitos del proyecto **ParkU**, sistema orientado a la gestión de los procesos de parqueadero del Complejo Central del SENA Regional Antioquia.

La documentación de requisitos establece las necesidades que debe atender el sistema y sirve como base para el análisis, diseño, desarrollo, pruebas y validación del proyecto.

ParkU surge como respuesta a las dificultades presentadas por el manejo manual de la información del parqueadero. Actualmente, el registro de entradas y salidas se realiza mediante planillas físicas y observación directa, lo que puede generar errores humanos, inconsistencias, pérdida de información y dificultades para consultar históricos y controlar la ocupación.

## 2. Objetivo

Definir, organizar y documentar los requisitos funcionales y no funcionales de ParkU, estableciendo una base común para el desarrollo del sistema y permitiendo mantener la trazabilidad entre las necesidades del proyecto, las historias de usuario, los casos de uso, el diseño, la implementación y las pruebas.

## 3. Alcance de los requisitos

De acuerdo con la ficha técnica del proyecto, ParkU contempla una aplicación web responsive dirigida principalmente a administradores y personal de vigilancia, así como un módulo móvil para administradores y usuarios.

Dentro del alcance definido se encuentran los siguientes procesos y funcionalidades:

* Gestión de perfiles.
* Gestión de usuarios.
* Gestión de acceso.
* Gestión de parqueaderos.
* Gestión de celdas.
* Gestión del control de ocupación de celdas.
* Gestión de conductores.
* Gestión de vehículos.
* Gestión de asignación de celdas.
* Gestión del control de salida.
* Gestión de reservas de vehículos SENA.
* Gestión de reservas para personas con movilidad reducida.
* Gestión de reservas de visitantes.
* Gestión de disponibilidad de celdas.
* Gestión del reconocimiento de placas.
* Gestión de medición y desempeño.
* Gestión de incidentes y novedades.

## 4. Procesos del sistema

Los requisitos se organizan de acuerdo con los principales procesos identificados para ParkU:

### 4.1 Configuración

Comprende la gestión de roles y permisos asociados al acceso a los procesos y funcionalidades del aplicativo.

### 4.2 Usuarios

Comprende la gestión de la información de los usuarios, incluyendo su registro, consulta, actualización, cambio de estado y generación de reportes.

También contempla la gestión del acceso mediante inicio de sesión, recuperación de contraseña y cierre de sesión.

### 4.3 Gestión de parqueaderos y celdas

Comprende la administración de los parqueaderos, sus celdas y el control de ocupación.

Los parqueaderos se gestionan de acuerdo con su ubicación y las celdas cuentan con estados de habilitación e inhabilitación. También se contempla la representación de la ocupación y disponibilidad de los espacios.

### 4.4 Control de ingreso y salida

Comprende la gestión de conductores, vehículos, asignación de celdas y control de ingreso y salida de los vehículos.

El control permite mantener información sobre el flujo de vehículos que ingresan y salen de los parqueaderos del SENA.

### 4.5 Reservas

Comprende las reservas destinadas a:

* Vehículos SENA.
* Personas con movilidad reducida.
* Visitantes.
* Consulta de disponibilidad de celdas.

### 4.6 Seguridad e incidentes

Comprende el registro, consulta, actualización y cambio de estado de incidentes y novedades ocurridos en el parqueadero.

También contempla la gestión de la información asociada a las placas de los vehículos para facilitar su identificación y trazabilidad.

### 4.7 Medición y desempeño

Comprende la generación de reportes e indicadores relacionados con la operación del parqueadero.

El proyecto contempla información como:

* Celdas disponibles y ocupadas.
* Vehículos ingresados y salidos.
* Historial de movimientos.
* Nivel de ocupación.
* Franjas horarias.
* Zonas específicas.
* Tiempo de permanencia.
* Estadísticas de uso.
* Incidentes y novedades.

Esta información busca proporcionar al administrador una visión centralizada para apoyar la toma de decisiones.

## 5. Objetivo general relacionado con los requisitos

El proyecto establece como objetivo general desarrollar una aplicación web/móvil que permita gestionar los procesos de parqueaderos, celdas, control de ingresos, control de salida, reservas, seguridad y novedades de acuerdo con las necesidades del Complejo Central del SENA Regional Antioquia.

## 6. Organización de la documentación

La documentación de requisitos se encuentra organizada de la siguiente manera:

### Historias de Usuario

Contiene las historias de usuario, sus criterios de aceptación y la información asociada a cada proceso.

**Ubicación:** `./user-stories/`

### Casos de Uso

Contiene la documentación de los casos de uso derivados de los requisitos y procesos identificados.

**Ubicación:** `./use-cases/`

### Requisitos Funcionales

Contiene los requisitos que describen las funcionalidades y comportamientos que debe proporcionar el sistema.

**Archivo:** `./functional-requirements.md`

### Requisitos No Funcionales

Contiene los requisitos relacionados con características de calidad, restricciones y condiciones que debe cumplir el sistema.

**Archivo:** `./non-functional-requirements.md`

### Matriz de Trazabilidad

Relaciona los requisitos con las historias de usuario, casos de uso, diseño, implementación y pruebas, permitiendo realizar seguimiento sobre la cobertura de los requisitos.

**Archivo:** `./traceability-matrix.md`

## 7. Fuente principal

La definición inicial del proyecto y su alcance se encuentran establecidos en la **Ficha Técnica de Proyecto Formativo — ParkU**, correspondiente al programa Tecnología en Análisis y Desarrollo de Software del SENA Regional Antioquia.
