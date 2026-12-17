# 8. Historias de usuario

## HU-01 — Registro de usuario

**Como** visitante, **quiero** crear una cuenta, **para** acceder a los servicios personalizados de la consultora.

Prioridad: Alta  
Requisitos relacionados: RF-01.

### Criterios de aceptación

- El formulario solicita los datos obligatorios.
- El sistema valida el formato del correo electrónico.
- No se permite registrar un correo electrónico existente.
- El sistema confirma la creación de la cuenta.

## HU-02 — Inicio de sesión

**Como** usuario registrado, **quiero** iniciar sesión, **para** acceder a las funcionalidades correspondientes a mi perfil.

Prioridad: Alta  
Requisitos relacionados: RF-02, RF-03, RF-05.

### Criterios de aceptación

- El sistema permite introducir el correo electrónico y la contraseña.
- Las credenciales correctas permiten acceder a la plataforma.
- Las credenciales incorrectas generan un mensaje de error.
- El usuario puede cerrar sesión.

## HU-03 — Consulta del catálogo

**Como** visitante, **quiero** visualizar los vehículos disponibles, **para** conocer las diferentes opciones del mercado.

Prioridad: Alta  
Requisitos relacionados: RF-06, RF-09.

### Criterios de aceptación

- El catálogo muestra la marca, el modelo, la imagen y el precio de cada vehículo.
- Cada vehículo dispone de una ficha detallada.
- Los vehículos retirados no aparecen en el catálogo público.

## HU-04 — Búsqueda y filtrado

**Como** visitante, **quiero** buscar y filtrar vehículos, **para** encontrar aquellos que se adapten a mis preferencias.

Prioridad: Alta  
Requisitos relacionados: RF-07, RF-08, RF-10.

### Criterios de aceptación

- Se permite buscar por marca y modelo.
- Se permite aplicar diferentes filtros simultáneamente.
- Los resultados cumplen las condiciones seleccionadas.
- El usuario puede restablecer los filtros.
- El sistema informa cuando no existen resultados.

## HU-05 — Comparación de vehículos

**Como** visitante, **quiero** comparar diferentes vehículos, **para** identificar cuál se adapta mejor a mis necesidades.

Prioridad: Media  
Requisitos relacionados: RF-11.

### Criterios de aceptación

- Se permite seleccionar entre dos y tres vehículos diferentes.
- Se muestran sus características de forma comparativa.
- El usuario puede retirar vehículos de la comparación.
- No se permite seleccionar el mismo vehículo varias veces.

## HU-06 — Gestión de favoritos

**Como** cliente, **quiero** guardar vehículos favoritos, **para** consultarlos posteriormente.

Prioridad: Media  
Requisitos relacionados: RF-12, RF-13, RF-14.

### Criterios de aceptación

- El cliente debe haber iniciado sesión.
- Se permite añadir y eliminar vehículos favoritos.
- No se permiten favoritos duplicados.
- Los favoritos se conservan entre sesiones.

## HU-07 — Solicitud de asesoramiento

**Como** cliente, **quiero** solicitar asesoramiento personalizado, **para** recibir recomendaciones profesionales.

Prioridad: Alta  
Requisitos relacionados: RF-15, RF-16.

### Criterios de aceptación

- El formulario solicita el presupuesto y las preferencias del cliente.
- Se validan los campos obligatorios.
- La solicitud queda asociada al cliente autenticado.
- La solicitud se registra inicialmente como pendiente.
- El sistema confirma el envío.

## HU-08 — Seguimiento de solicitudes

**Como** cliente, **quiero** consultar el estado de mis solicitudes, **para** conocer el progreso del asesoramiento.

Prioridad: Alta  
Requisitos relacionados: RF-17, RF-21.

### Criterios de aceptación

- El cliente puede visualizar sus solicitudes.
- Se muestra la fecha y el estado de cada solicitud.
- El cliente puede consultar las recomendaciones recibidas.
- No se permite acceder a solicitudes de otros clientes.

## HU-09 — Gestión de consultas

**Como** consultor, **quiero** gestionar las solicitudes asignadas, **para** proporcionar asesoramiento a los clientes.

Prioridad: Alta  
Requisitos relacionados: RF-18, RF-19, RF-20.

### Criterios de aceptación

- El consultor puede visualizar las solicitudes asignadas.
- Puede consultar las preferencias del cliente.
- Puede añadir recomendaciones de vehículos.
- Puede actualizar el estado de las solicitudes.
- No puede modificar solicitudes asignadas a otros consultores.

## HU-10 — Gestión del catálogo

**Como** administrador, **quiero** gestionar los vehículos, **para** mantener actualizada la información de la plataforma.

Prioridad: Alta  
Requisitos relacionados: RF-22, RF-23, RF-24.

### Criterios de aceptación

- Se permite añadir nuevos vehículos.
- Se permite modificar vehículos existentes.
- Se permite retirar vehículos del catálogo.
- Los datos introducidos son validados.
- Las operaciones están restringidas a los administradores.

## HU-11 — Asignación de solicitudes

**Como** administrador, **quiero** asignar solicitudes a los consultores, **para** distribuir el trabajo de asesoramiento.

Prioridad: Alta  
Requisitos relacionados: RF-26.

### Criterios de aceptación

- El administrador puede consultar las solicitudes pendientes.
- Puede seleccionar un consultor disponible en el sistema.
- La solicitud queda asociada al consultor seleccionado.
- El estado de la solicitud cambia a asignada.

## HU-12 — Gestión de usuarios

**Como** administrador, **quiero** gestionar las cuentas de usuario, **para** controlar el acceso a la plataforma.

Prioridad: Alta  
Requisitos relacionados: RF-25.

### Criterios de aceptación

- El administrador puede consultar los usuarios registrados.
- Puede gestionar sus roles y permisos.
- Puede desactivar cuentas.
- Los usuarios desactivados no pueden iniciar sesión.

## HU-13 — Gestión del perfil

**Como** cliente, **quiero** modificar mis datos personales, **para** mantener actualizada mi información.

Prioridad: Media  
Requisitos relacionados: RF-04.

### Criterios de aceptación

- El cliente puede consultar sus datos personales.
- Puede modificar los campos permitidos.
- El sistema valida los cambios.
- Los cambios se conservan correctamente.

## HU-14 — Consulta de estadísticas

**Como** administrador, **quiero** consultar estadísticas básicas, **para** conocer la actividad de la plataforma.

Prioridad: Baja  
Requisitos relacionados: RF-27.

### Criterios de aceptación

- Se muestra el número de usuarios registrados.
- Se muestra el número de vehículos activos.
- Se muestra el número de solicitudes agrupadas por estado.
- Únicamente los administradores pueden acceder a las estadísticas.
