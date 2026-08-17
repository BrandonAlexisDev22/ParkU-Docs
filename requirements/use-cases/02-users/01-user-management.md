# Gestión de Usuarios

## 1. Información general

| Campo | Información |
|---|---|
| Proceso | 02. Usuarios |
| Subproceso | 02.1 Gestión de Usuarios |
| Actor principal | Administrador |

## 2. Descripción

El subproceso de Gestión de Usuarios permite administrar la
información de los usuarios del sistema y realizar diferentes
acciones sobre ellos, de acuerdo con los permisos asignados.

Las funcionalidades contempladas incluyen la creación, listado,
búsqueda, edición, consulta de detalles y cambio de estado de los
usuarios.

---

# 3. Historias de Usuario

## HU-02.1.1 — Crear usuarios

**Código:** 02.1.1

**Como:** Administrador

**Necesito:** Crear usuarios

**Para poder:** Dar acceso al sistema.

### Criterios de Aceptación

#### CA-02.1.1.1

Sólo los usuarios con permisos de administrador deben poder acceder
a la funcionalidad de creación de usuarios.

#### CA-02.1.1.2

Debe existir un formulario que solicite la información para crear
un usuario, como:

- Nombre completo del usuario.
- Correo electrónico.
- Contraseña.
- Rol a asignar.

#### CA-02.1.1.3

El sistema debe validar que todos los campos obligatorios estén
completos antes de permitir la creación del usuario.

**Puntos:** 8

---

## HU-02.1.2 — Mostrar la lista de los usuarios

**Código:** 02.1.2

**Como:** Administrador

**Necesito:** Mostrar la lista de los usuarios

**Para poder:** Administrar sus detalles y realizar acciones en ellos.

### Criterios de Aceptación

#### CA-02.1.2.1

Sólo los usuarios con permisos de administrador deben poder acceder
a la funcionalidad de mostrar la lista de usuarios.

#### CA-02.1.2.2

La lista de usuarios debe mostrarse en una lista que incluya, al
menos, la siguiente información:

- Nombre completo del usuario.
- Correo electrónico.
- Rol o roles asignados al usuario.
- Estado del usuario (activo, inactivo, bloqueado, etc.).
- Fecha de creación del usuario.

#### CA-02.1.2.3

Debe haber una opción para filtrar la lista de usuarios por:

- Nombre.
- Correo electrónico.
- Estado.

**Puntos:** 1

---

## HU-02.1.3 — Asignar los módulos asociados al rol

**Código:** 02.1.3

**Como:** Administrador

**Necesito:** Asignar los módulos asociados al rol

**Para poder:** Observar los accesos que tiene el rol a los módulos.

### Criterios de Aceptación

#### CA-02.1.3.1

Se toma el ID del rol.

#### CA-02.1.3.2

Se ingresa el `estado_permiso (Activo)`.

#### CA-02.1.3.3

Se crea el permiso asociado al módulo.

**Puntos:** 5

---

## HU-02.1.4 — Buscar información sobre los usuarios

**Código:** 02.1.4

**Como:** Administrador

**Necesito:** Buscar información sobre los usuarios

**Para poder:** Consultar información sobre los usuarios de acuerdo
a las necesidades.

### Criterios de Aceptación

#### CA-02.1.4.1

Se ingresa el dato de búsqueda:

`id usuario`

#### CA-02.1.4.2

Se muestran los campos:

- Nombre de usuario.
- Correo.
- Estado.

#### CA-02.1.4.3

Si no se encuentran resultados para una búsqueda específica, debe
mostrarse un mensaje indicando:

> "No se encontraron resultados"

o un mensaje similar.

**Puntos:** 5

---

## HU-02.1.5 — Editar un usuario

**Código:** 02.1.5

**Como:** Administrador

**Necesito:** Editar un usuario

**Para poder:** Actualizar información.

### Criterios de Aceptación

#### CA-02.1.5.1

El sistema toma el ID del usuario.

#### CA-02.1.5.2

Se modifican los campos:

- Rol del usuario.
- Nombre de usuario.

#### CA-02.1.5.3

El sistema no debe permitir editar el correo del usuario.

**Puntos:** 3

---

## HU-02.1.6 — Ver el detalle de un usuario

**Código:** 02.1.6

**Como:** Administrador

**Necesito:** Ver el detalle de un usuario

**Para poder:** Visualizar los datos específicos de un usuario.

### Criterios de Aceptación

#### CA-02.1.6.1

La funcionalidad de ver detalles de usuario debe estar accesible
solo para usuarios con permisos de administrador.

#### CA-02.1.6.2

La vista de detalles de usuario debe ser accesible solo a los
usuarios autenticados con permisos adecuados para ver esta
información.

#### CA-02.1.6.3

Si ocurre un problema al intentar cargar los detalles del usuario,
el sistema debe mostrar un mensaje de error claro explicando el
problema.

**Puntos:** 3

---

## HU-02.1.7 — Cambiar estado a un usuario

**Código:** 02.1.7

**Como:** Administrador

**Necesito:** Cambiar estado a un usuario

**Para poder:** Activar o inactivar el usuario.

### Criterios de Aceptación

#### CA-02.1.7.1

Se muestran los campos:

- IdUsuario int.
- Nombre de usuario.
- Correo.
- Rol del usuario.
- Observación.
- Estado.

#### CA-02.1.7.2

El administrador debe poder cambiar el estado del usuario entre al
menos dos opciones, como:

- Activo.
- Inactivo.

#### CA-02.1.7.3

Después de cambiar exitosamente el estado del usuario, el sistema
debe mostrar un mensaje de éxito indicando que el cambio se realizó
correctamente.

**Puntos:** 3

---

# 4. Resumen de Historias de Usuario

| Código | Historia | Puntos |
|---|---|---:|
| 02.1.1 | Crear usuarios | 8 |
| 02.1.2 | Mostrar la lista de los usuarios | 1 |
| 02.1.3 | Asignar los módulos asociados al rol | 5 |
| 02.1.4 | Buscar información sobre los usuarios | 5 |
| 02.1.5 | Editar un usuario | 3 |
| 02.1.6 | Ver el detalle de un usuario | 3 |
| 02.1.7 | Cambiar estado a un usuario | 3 |

## 5. Observaciones

Las Historias de Usuario y los criterios de aceptación se conservan
de acuerdo con la matriz de Historias de Usuario del proyecto.

La HU 02.1.3 corresponde nuevamente a la asignación de módulos
asociados a un rol. Esta funcionalidad también aparece dentro de
Gestión de Roles y deberá ser revisada posteriormente durante el
análisis de requisitos para determinar si existe duplicidad o si
representa una funcionalidad compartida entre ambos subprocesos.

La observación anterior no modifica la Historia de Usuario original;
se registra únicamente para su posterior análisis de trazabilidad.