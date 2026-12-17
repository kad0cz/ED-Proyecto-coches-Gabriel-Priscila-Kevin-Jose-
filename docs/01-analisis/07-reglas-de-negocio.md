# 7. Reglas de negocio

## 7.1. Usuarios

- RN-01: Cada usuario deberá disponer de un identificador único.
- RN-02: No podrán existir dos cuentas con el mismo correo electrónico.
- RN-03: Cada cuenta tendrá asignado un rol principal.
- RN-04: Únicamente los clientes registrados podrán solicitar asesoramiento personalizado.
- RN-05: Los clientes no podrán acceder a las funciones de administración.

## 7.2. Vehículos

- RN-06: Cada vehículo deberá disponer de un identificador único.
- RN-07: Cada vehículo deberá estar asociado a una marca y un modelo.
- RN-08: El precio de un vehículo deberá ser superior a cero.
- RN-09: El kilometraje de un vehículo no podrá ser negativo.
- RN-10: Los vehículos retirados del catálogo no podrán aparecer en las búsquedas públicas.
- RN-11: Únicamente los administradores podrán añadir, modificar o retirar vehículos del catálogo.

## 7.3. Asesoramiento

- RN-12: Cada solicitud de asesoramiento pertenecerá a un único cliente.
- RN-13: Una solicitud podrá estar inicialmente sin asignar y tendrá como máximo un consultor responsable.
- RN-14: Un consultor podrá gestionar múltiples solicitudes.
- RN-15: Cada solicitud deberá registrar su fecha de creación.
- RN-16: El presupuesto máximo indicado por el cliente deberá ser superior a cero.
- RN-17: Una solicitud podrá contener varias recomendaciones de vehículos.
- RN-18: Únicamente el consultor asignado podrá responder y modificar el estado de una solicitud.
- RN-19: Una solicitud podrá encontrarse en estado pendiente, asignada, en proceso, finalizada o cancelada.
- RN-20: Las solicitudes finalizadas deberán conservarse en el historial del cliente.

## 7.4. Favoritos y comparaciones

- RN-21: Un cliente no podrá guardar el mismo vehículo más de una vez en su lista de favoritos.
- RN-22: El comparador deberá contener un mínimo de dos vehículos y un máximo de tres.
- RN-23: No podrá añadirse el mismo vehículo dos veces a una comparación.

## 7.5. Actividad comercial

- RN-24: La consultora actuará como intermediaria de asesoramiento y no como vendedora directa.
- RN-25: Las recomendaciones no implicarán una obligación de compra por parte del cliente.
- RN-26: Los precios publicados tendrán carácter informativo y podrán variar según las condiciones del mercado.
