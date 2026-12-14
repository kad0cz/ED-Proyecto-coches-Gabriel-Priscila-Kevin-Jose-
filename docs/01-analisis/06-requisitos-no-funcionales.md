# 6. Requisitos no funcionales

## 6.1. Rendimiento

- RNF-01: Las páginas principales deberán tener un tiempo de carga inferior a tres segundos en condiciones normales de conexión y uso.
- RNF-02: Las operaciones habituales de búsqueda y filtrado deberán responder en menos de dos segundos en el entorno de pruebas.

## 6.2. Seguridad

- RNF-03: Las contraseñas deberán almacenarse mediante algoritmos seguros de hash.
- RNF-04: El acceso a las funcionalidades restringidas deberá requerir autenticación.
- RNF-05: El sistema deberá verificar los permisos del usuario antes de ejecutar operaciones restringidas.
- RNF-06: Los datos introducidos mediante formularios deberán ser validados.
- RNF-07: La comunicación en el entorno de producción deberá realizarse mediante HTTPS.

## 6.3. Usabilidad y accesibilidad

- RNF-08: La interfaz deberá mantener una estructura visual coherente.
- RNF-09: La navegación deberá ser intuitiva y sencilla.
- RNF-10: Los mensajes de error deberán ser claros y comprensibles.
- RNF-11: Los elementos visuales deberán mantener un contraste adecuado.
- RNF-12: Las imágenes informativas deberán disponer de texto alternativo.

## 6.4. Compatibilidad

- RNF-13: La plataforma deberá disponer de un diseño responsive.
- RNF-14: La aplicación deberá funcionar en versiones actuales de Chrome, Firefox y Edge.

## 6.5. Mantenibilidad

- RNF-15: El código deberá mantener una estructura organizada y modular.
- RNF-16: El proyecto deberá disponer de documentación técnica.
- RNF-17: El código fuente deberá gestionarse mediante un sistema de control de versiones.
- RNF-18: Los cambios deberán revisarse antes de incorporarse a la rama principal.

## 6.6. Privacidad e integridad

- RNF-19: El tratamiento de datos personales deberá respetar la normativa de protección de datos aplicable.
- RNF-20: Los usuarios no podrán acceder a información privada de otros clientes sin autorización.
- RNF-21: La base de datos deberá garantizar la integridad y consistencia de la información almacenada.
