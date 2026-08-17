# Gestión de Roles

## 1. Información general

| Campo | Información |
|---|---|
| Proceso | 01. Configuración |
| Subproceso | 01.1 Gestión de Roles |
| Actor principal | Administrador |

## 2. Descripción

El subproceso de Gestión de Roles permite administrar los roles
del sistema y los permisos asociados a estos, con el propósito
de controlar el acceso de los usuarios a los diferentes módulos
y funcionalidades de la aplicación.

Dentro de este subproceso se contemplan las operaciones de
creación, edición, consulta, listado, cambio de estado y gestión
de los módulos asociados a los roles.

---

# 3. Historias de Usuario

## HU-01.1.1 — Crear un rol

**Código:** 01.1.1

**Como:** Administrador

**Necesito:** Crear un rol

**Para poder:** Dar acceso a los clientes a los diferentes
módulos de la aplicación.

### Criterios de Aceptación

#### CA-01.1.1.1

Se ingresan los campos:

- `nombre_rol`
- `permisos`
- `estado_rol`

#### CA-01.1.1.2

El sistema no debe permitir crear un rol con un nombre ya existente.

#### CA-01.1.1.3

El sistema debe mostrar una alerta, solicitando confirmación al
usuario para la creación del rol.

**Puntos:** 8

---

## HU-01.1.2 — Editar un rol

**Código:** 01.1.2

**Como:** Administrador

**Necesito:** Editar un rol

**Para poder:** Cambiar el acceso que tiene a los distintos módulos.

### Criterios de Aceptación

#### CA-01.1.2.1

Se modifican los campos:

- `nombre_rol`
- `permiso`
- `estado`

#### CA-01.1.2.2

El sistema no debe permitir modificar el nombre del rol por uno
que ya se encuentre registrado.

#### CA-01.1.2.3

El sistema debe mostrar una alerta, solicitando confirmación al
usuario para editar el rol.

**Puntos:** 5

---

## HU-01.1.3 — Listar roles

**Código:** 01.1.3

**Como:** Administrador

**Necesito:** Listar roles

**Para poder:** Conocer los roles registrados en el sistema.

### Criterios de Aceptación

#### CA-01.1.3.1

Sólo los usuarios con permisos de administrador deben poder acceder
a esta funcionalidad.

#### CA-01.1.3.2

La lista de roles debe mostrarse en una tabla o lista que incluya,
al menos, las siguientes columnas:

- Nombre del Rol
- Descripción
- Número de Usuarios Asignados

#### CA-01.1.3.3

Debe haber una opción para filtrar la lista de roles por nombre.

**Puntos:** 1

---

## HU-01.1.4 — Cambiar el estado de un rol

**Código:** 01.1.4

**Como:** Administrador

**Necesito:** Cambiar el estado de un rol

**Para poder:** Activar o desactivar un rol en caso de no necesitarlo más.

### Criterios de Aceptación

#### CA-01.1.4.1

El sistema toma el Id del rol seleccionado.

#### CA-01.1.4.2

Se modifica el campo:

`estado (Activo/Inactivo)`

#### CA-01.1.4.3

El sistema no debe permitir cambiar el estado de un rol si el mismo
no ha sido confirmado por el usuario.

**Puntos:** 3

**Puntos adicionales:** 2

---

## HU-01.1.5 — Visualizar el detalle de un rol

**Código:** 01.1.5

**Como:** Administrador

**Necesito:** Visualizar el detalle de un rol

**Para poder:** Consultar información específica de cada rol.

### Criterios de Aceptación

#### CA-01.1.5.1

Sólo los usuarios con permisos de administrador deben poder acceder
a la funcionalidad de visualizar detalles de un rol.

#### CA-01.1.5.2

Si ocurre un problema al intentar cargar los detalles del rol,
debe mostrarse un mensaje de error claro.

#### CA-01.1.5.3

Al seleccionar un rol, se debe mostrar una vista detallada con la
siguiente información:

- Nombre del rol
- Descripción
- Fecha de creación
- Permisos asociados
- Usuarios asignados a ese rol

---

## HU-01.1.6 — Asignar los módulos asociados al rol

**Código:** 01.1.6

**Como:** Administrador

**Necesito:** Asignar los módulos asociados al rol

**Para poder:** Observar los accesos que tiene el rol a los módulos.

### Criterios de Aceptación

#### CA-01.1.6.1

Se toma el id del rol.

#### CA-01.1.6.2

Se ingresa el `estado_permiso (Activo/Inactivo)`.

#### CA-01.1.6.3

Se crea el permiso asociado al módulo.

**Puntos:** 5

---

## HU-01.1.8 — Eliminar módulo asociado al rol

**Código:** 01.1.8

**Como:** Administrador

**Necesito:** Eliminar módulo asociado al rol

**Para poder:** Retirar acceso a un módulo.

### Criterios de Aceptación

#### CA-01.1.8.1

Sólo los usuarios con permisos de administrador deben poder acceder
a la funcionalidad de eliminar un módulo asociado a un rol.

#### CA-01.1.8.2

Al seleccionar la opción para eliminar un módulo asociado, debe
aparecer un mensaje de confirmación que pregunte al administrador
si está seguro de que desea eliminar la asociación del módulo con
el rol.

#### CA-01.1.8.3

Debe haber una opción (botón) en la vista de detalles del rol o en
la lista de módulos asociados, que permita al administrador eliminar
un módulo asociado a un rol.

**Puntos:** 1

---

# 4. Resumen de Historias de Usuario

| Código | Historia | Puntos |
|---|---|---:|
| 01.1.1 | Crear un rol | 8 |
| 01.1.2 | Editar un rol | 5 |
| 01.1.3 | Listar roles | 1 |
| 01.1.4 | Cambiar el estado de un rol | 3 + 2 |
| 01.1.5 | Visualizar el detalle de un rol | — |
| 01.1.6 | Asignar los módulos asociados al rol | 5 |
| 01.1.8 | Eliminar módulo asociado al rol | 1 |

## 5. Observaciones

La numeración de las Historias de Usuario se conserva de acuerdo
con la matriz original.

Se observa que después de la HU `01.1.6` se encuentra la HU `01.1.8`,
por lo que no se crea ni se asume una HU `01.1.7`.

Las Historias de Usuario y sus criterios de aceptación deben
mantenerse alineados con la matriz oficial del proyecto.