# 8. Historias de usuario

## HU-01 — Registro de usuario

- **Identificador:** HU-01
- **Título:** Registro de usuario
- **Descripción:** Permite a un visitante sin cuenta registrarse en la plataforma proporcionando sus datos básicos para acceder a las funciones de cliente.
- **Actor:** Visitante (`ACT-01`)
- **Prioridad:** Alta
- **Requisitos relacionados:** `RF-01`
- **Reglas de negocio relacionadas:** `RN-01`, `RN-02`, `RN-03`

### Historia de usuario

**Como** visitante, **quiero** crear una cuenta, **para** acceder a los servicios personalizados de la consultora.

### Criterios de aceptación

- El formulario solicita los datos obligatorios.
- El sistema valida el formato del correo electrónico.
- No se permite registrar un correo electrónico existente.
- El sistema confirma la creación de la cuenta.

---

## HU-02 — Inicio de sesión

- **Identificador:** HU-02
- **Título:** Inicio de sesión
- **Descripción:** Permite a cualquier usuario con cuenta activa autenticarse con su correo electrónico y contraseña, operar según su rol y cerrar su sesión.
- **Actor:** Cliente (`ACT-02`), Consultor (`ACT-03`) y Administrador (`ACT-04`)
- **Prioridad:** Alta
- **Requisitos relacionados:** `RF-02`, `RF-03`, `RF-05`
- **Reglas de negocio relacionadas:** `RN-03`, `RN-05`

### Historia de usuario

**Como** usuario registrado, **quiero** iniciar sesión, **para** acceder a las funcionalidades correspondientes a mi perfil.

### Criterios de aceptación

- El sistema permite introducir el correo electrónico y la contraseña.
- Las credenciales correctas permiten acceder a la plataforma según el rol asignado.
- Las credenciales incorrectas generan un mensaje de error.
- El usuario puede cerrar sesión.

---

## HU-03 — Consulta del catálogo

- **Identificador:** HU-03
- **Título:** Consulta del catálogo
- **Descripción:** Muestra el listado público de vehículos disponibles en la consultora y permite abrir la ficha individual con el detalle de cada vehículo.
- **Actor:** Visitante (`ACT-01`) y Cliente (`ACT-02`)
- **Prioridad:** Alta
- **Requisitos relacionados:** `RF-06`, `RF-09`
- **Reglas de negocio relacionadas:** `RN-06`, `RN-07`, `RN-10`, `RN-26`

### Historia de usuario

**Como** visitante, **quiero** visualizar los vehículos disponibles, **para** conocer las diferentes opciones del mercado.

### Criterios de aceptación

- El catálogo muestra la marca, el modelo, la imagen y el precio de cada vehículo.
- Cada vehículo dispone de una ficha detallada.
- Los vehículos retirados no aparecen en el catálogo público.

---

## HU-04 — Búsqueda y filtrado

- **Identificador:** HU-04
- **Título:** Búsqueda y filtrado
- **Descripción:** Permite buscar vehículos por marca o modelo, acotar los resultados mediante filtros combinables (precio, combustible, kilometraje y año) y ordenarlos.
- **Actor:** Visitante (`ACT-01`) y Cliente (`ACT-02`)
- **Prioridad:** Alta
- **Requisitos relacionados:** `RF-07`, `RF-08`, `RF-10`
- **Reglas de negocio relacionadas:** `RN-07`, `RN-08`, `RN-09`, `RN-10`

### Historia de usuario

**Como** visitante, **quiero** buscar y filtrar vehículos, **para** encontrar aquellos que se adapten a mis preferencias.

### Criterios de aceptación

- Se permite buscar por marca y modelo.
- Se permite aplicar diferentes filtros simultáneamente (precio, combustible, kilometraje y año).
- Se permite ordenar los resultados por precio, año y kilometraje.
- Los resultados cumplen las condiciones seleccionadas.
- El usuario puede restablecer los filtros.
- El sistema informa cuando no existen resultados.

---

## HU-05 — Comparación de vehículos

- **Identificador:** HU-05
- **Título:** Comparación de vehículos
- **Descripción:** Permite seleccionar entre dos y tres vehículos del catálogo para visualizar sus características técnicas e informativas enfrentadas en una misma vista.
- **Actor:** Visitante (`ACT-01`) y Cliente (`ACT-02`)
- **Prioridad:** Media
- **Requisitos relacionados:** `RF-11`
- **Reglas de negocio relacionadas:** `RN-22`, `RN-23`

### Historia de usuario

**Como** visitante, **quiero** comparar diferentes vehículos, **para** identificar cuál se adapta mejor a mis necesidades.

### Criterios de aceptación

- Se permite seleccionar entre dos y tres vehículos diferentes.
- Se muestran sus características de forma comparativa.
- El usuario puede retirar vehículos de la comparación.
- No se permite seleccionar el mismo vehículo varias veces.

---

## HU-06 — Gestión de favoritos

- **Identificador:** HU-06
- **Título:** Gestión de favoritos
- **Descripción:** Permite al cliente autenticado guardar vehículos de su interés en un listado personal para revisarlos más adelante o eliminarlos cuando ya no los necesite.
- **Actor:** Cliente (`ACT-02`)
- **Prioridad:** Media
- **Requisitos relacionados:** `RF-12`, `RF-13`, `RF-14`
- **Reglas de negocio relacionadas:** `RN-21`

### Historia de usuario

**Como** cliente, **quiero** guardar vehículos favoritos, **para** consultarlos posteriormente.

### Criterios de aceptación

- El cliente debe haber iniciado sesión.
- Se permite añadir y eliminar vehículos favoritos.
- No se permiten favoritos duplicados.
- Los favoritos se conservan entre sesiones.

---

## HU-07 — Solicitud de asesoramiento

- **Identificador:** HU-07
- **Título:** Solicitud de asesoramiento
- **Descripción:** Permite al cliente registrado enviar una consulta detallando su presupuesto máximo, necesidades de uso y preferencias para recibir orientación profesional.
- **Actor:** Cliente (`ACT-02`)
- **Prioridad:** Alta
- **Requisitos relacionados:** `RF-15`, `RF-16`
- **Reglas de negocio relacionadas:** `RN-04`, `RN-12`, `RN-13`, `RN-15`, `RN-16`, `RN-19`

### Historia de usuario

**Como** cliente, **quiero** solicitar asesoramiento personalizado, **para** recibir recomendaciones profesionales.

### Criterios de aceptación

- El formulario solicita el presupuesto y las preferencias del cliente.
- Se validan los campos obligatorios y que el presupuesto máximo sea superior a cero.
- La solicitud queda asociada al cliente autenticado.
- La solicitud se registra inicialmente como pendiente.
- El sistema confirma el envío.

---

## HU-08 — Seguimiento de solicitudes

- **Identificador:** HU-08
- **Título:** Seguimiento de solicitudes
- **Descripción:** Permite al cliente revisar el estado actual y el historial de sus solicitudes de asesoramiento, así como las recomendaciones enviadas por el consultor.
- **Actor:** Cliente (`ACT-02`)
- **Prioridad:** Alta
- **Requisitos relacionados:** `RF-17`, `RF-21`
- **Reglas de negocio relacionadas:** `RN-12`, `RN-19`, `RN-20`, `RN-24`, `RN-25`

### Historia de usuario

**Como** cliente, **quiero** consultar el estado de mis solicitudes, **para** conocer el progreso del asesoramiento.

### Criterios de aceptación

- El cliente puede visualizar sus solicitudes activas y finalizadas.
- Se muestra la fecha y el estado de cada solicitud.
- El cliente puede consultar las recomendaciones recibidas.
- No se permite acceder a solicitudes de otros clientes.

---

## HU-09 — Gestión de consultas

- **Identificador:** HU-09
- **Título:** Gestión de consultas
- **Descripción:** Permite al consultor revisar las solicitudes que tiene asignadas, estudiar las preferencias del cliente, recomendar vehículos adecuados y actualizar el estado del caso.
- **Actor:** Consultor (`ACT-03`)
- **Prioridad:** Alta
- **Requisitos relacionados:** `RF-18`, `RF-19`, `RF-20`
- **Reglas de negocio relacionadas:** `RN-14`, `RN-17`, `RN-18`, `RN-19`

### Historia de usuario

**Como** consultor, **quiero** gestionar las solicitudes asignadas, **para** proporcionar asesoramiento a los clientes.

### Criterios de aceptación

- El consultor puede visualizar las solicitudes asignadas.
- Puede consultar las preferencias del cliente.
- Puede añadir una o varias recomendaciones de vehículos y responder a la consulta.
- Puede actualizar el estado de las solicitudes.
- No puede modificar solicitudes asignadas a otros consultores.

---

## HU-10 — Gestión del catálogo

- **Identificador:** HU-10
- **Título:** Gestión del catálogo
- **Descripción:** Permite al administrador añadir nuevos vehículos, editar la ficha de los existentes y retirar del catálogo público aquellos que dejen de estar disponibles.
- **Actor:** Administrador (`ACT-04`)
- **Prioridad:** Alta
- **Requisitos relacionados:** `RF-22`, `RF-23`, `RF-24`
- **Reglas de negocio relacionadas:** `RN-06`, `RN-07`, `RN-08`, `RN-09`, `RN-10`, `RN-11`

### Historia de usuario

**Como** administrador, **quiero** gestionar los vehículos, **para** mantener actualizada la información de la plataforma.

### Criterios de aceptación

- Se permite añadir nuevos vehículos.
- Se permite modificar vehículos existentes.
- Se permite retirar vehículos del catálogo.
- Los datos introducidos son validados (precio mayor que cero y kilometraje no negativo).
- Las operaciones están restringidas a los administradores.

---

## HU-11 — Asignación de solicitudes

- **Identificador:** HU-11
- **Título:** Asignación de solicitudes
- **Descripción:** Permite al administrador consultar las solicitudes pendientes y asignar un consultor responsable a cada una para organizar la carga de trabajo.
- **Actor:** Administrador (`ACT-04`)
- **Prioridad:** Alta
- **Requisitos relacionados:** `RF-26`
- **Reglas de negocio relacionadas:** `RN-13`, `RN-14`, `RN-19`

### Historia de usuario

**Como** administrador, **quiero** asignar solicitudes a los consultores, **para** distribuir el trabajo de asesoramiento.

### Criterios de aceptación

- El administrador puede consultar las solicitudes pendientes.
- Puede seleccionar un consultor disponible en el sistema.
- La solicitud queda asociada al consultor seleccionado.
- El estado de la solicitud cambia a asignada.

---

## HU-12 — Gestión de usuarios

- **Identificador:** HU-12
- **Título:** Gestión de usuarios
- **Descripción:** Permite al administrador revisar las cuentas registradas en el sistema, asignar o modificar roles y desactivar cuentas cuando corresponda.
- **Actor:** Administrador (`ACT-04`)
- **Prioridad:** Alta
- **Requisitos relacionados:** `RF-25`
- **Reglas de negocio relacionadas:** `RN-01`, `RN-03`, `RN-05`

### Historia de usuario

**Como** administrador, **quiero** gestionar las cuentas de usuario, **para** controlar el acceso a la plataforma.

### Criterios de aceptación

- El administrador puede consultar los usuarios registrados.
- Puede gestionar sus roles y permisos.
- Puede desactivar cuentas.
- Los usuarios desactivados no pueden iniciar sesión.

---

## HU-13 — Gestión del perfil

- **Identificador:** HU-13
- **Título:** Gestión del perfil
- **Descripción:** Permite al cliente autenticado consultar la información de su cuenta y actualizar sus datos personales manteniendo las validaciones del sistema.
- **Actor:** Cliente (`ACT-02`)
- **Prioridad:** Media
- **Requisitos relacionados:** `RF-04`
- **Reglas de negocio relacionadas:** `RN-02`

### Historia de usuario

**Como** cliente, **quiero** modificar mis datos personales, **para** mantener actualizada mi información.

### Criterios de aceptación

- El cliente puede consultar sus datos personales.
- Puede modificar los campos permitidos.
- El sistema valida los cambios.
- Los cambios se conservan correctamente.

---

## HU-14 — Consulta de estadísticas

- **Identificador:** HU-14
- **Título:** Consulta de estadísticas
- **Descripción:** Permite al administrador consultar un resumen básico con las métricas principales de actividad de la plataforma.
- **Actor:** Administrador (`ACT-04`)
- **Prioridad:** Baja
- **Requisitos relacionados:** `RF-27`
- **Reglas de negocio relacionadas:** `RN-05`, `RN-19`

### Historia de usuario

**Como** administrador, **quiero** consultar estadísticas básicas, **para** conocer la actividad de la plataforma.

### Criterios de aceptación

- Se muestra el número de usuarios registrados.
- Se muestra el número de vehículos activos.
- Se muestra el número de solicitudes agrupadas por estado.
- Únicamente los administradores pueden acceder a las estadísticas.
