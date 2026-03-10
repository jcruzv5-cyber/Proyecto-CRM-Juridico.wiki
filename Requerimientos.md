espacio donde iran los requerimientos del proyecto

### LISTADO DE REQUERIMIENTOS 

***
|Ingeniero de RQ| Usuario Funcional | Revisado | Fecha |
|-|-|-|-|
|Juan Diego Cruz|Abogado|--|--/--/--|

| Nro. | Descripción |
|-|-|
|1.| El sistema debe permitir registrar clientes a través de un formulario que incluya los campos obligatorios: nombre completo, número de documento, teléfono y correo electrónico. |
|2.| El sistema debe verificar que el número de documento ingresado no exista previamente en la base de datos y mostrar un mensaje de error cuando se detecte un registro duplicado. |
|3.| El sistema debe guardar la información de los clientes en una base de datos relacional para asegurar la persistencia de los datos registrados. |
|4.| El sistema debe permitir al abogado consultar un listado general de clientes donde se visualicen al menos los campos nombre completo, número de documento y teléfono. |
|5.| El sistema debe permitir actualizar los datos de un cliente previamente registrado, manteniendo la validación de que el número de documento no se repita en otro registro. |
|6.| El sistema debe permitir eliminar un cliente únicamente cuando no tenga casos asociados con estado activo, mostrando un aviso cuando no sea posible realizar la eliminación. |
|7.| El sistema debe permitir crear un caso jurídico que esté obligatoriamente asociado a un cliente existente dentro del sistema. |
|8.| El sistema debe registrar para cada caso jurídico una descripción del proceso y la fecha en que el caso fue creado. |
|9.| El sistema debe asignar automáticamente el estado inicial “Activo” al momento de registrar un nuevo caso jurídico. |
|10.| El sistema debe permitir cambiar el estado de un caso entre las opciones “Activo”, “En espera” y “Cerrado”, registrando la fecha en que se realiza la actualización. |
|11.| El sistema debe mostrar mensajes de confirmación cuando se completen correctamente acciones como registro, actualización o eliminación de información. |
|12.| El sistema debe solicitar autenticación mediante usuario y contraseña antes de permitir el acceso a las funcionalidades internas de la aplicación. |
|13.| El sistema debe permitir consultar el detalle completo de un caso jurídico, incluyendo la información del cliente asociado, la descripción del proceso, el estado actual y las fechas registradas. |
|14.| El sistema debe permitir al usuario cerrar la sesión de manera segura desde el menú principal de la aplicación. |
|15.| El sistema debe validar las credenciales de usuario y contraseña para permitir el acceso al sistema y restringir el acceso cuando los datos ingresados no sean correctos. |