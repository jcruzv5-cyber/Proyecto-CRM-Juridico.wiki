espacio donde iran los requerimientos del proyecto

### LISTADO DE REQUERIMIENTOS 

***
|Ingeniero de RQ| Usuario Funcional | Revisado | Fecha |
|-|-|-|-|
|Juan Diego Cruz|Abogado|--|--/--/--|

| Nro. | Descripción |
|-|-|
|1.| El sistema debe permitir registrar clientes mediante un formulario que contenga los campos obligatorios: nombre completo (texto entre 5 y 100 caracteres), número de documento (numérico entre 6 y 15 dígitos), teléfono (numérico entre 7 y 15 dígitos) y correo electrónico (formato válido de correo). El registro solo debe completarse cuando todos los campos obligatorios estén diligenciados correctamente. |
|2.| El sistema debe validar que el número de documento ingresado para un cliente no exista previamente en la base de datos. Si se detecta un documento ya registrado, el sistema debe cancelar la operación y mostrar el mensaje: "El número de documento ya se encuentra registrado". |
|3.| El sistema debe almacenar la información del cliente en una base de datos relacional, guardando los campos nombre completo, número de documento, teléfono, correo electrónico y fecha de creación del registro. |
|4.| El sistema debe permitir al abogado consultar un listado general de clientes registrados, mostrando en una tabla al menos los siguientes campos: nombre completo, número de documento y teléfono. Cada registro debe corresponder a un cliente único dentro del sistema. |
|5.| El sistema debe permitir actualizar los datos de un cliente previamente registrado, permitiendo modificar los campos nombre completo, teléfono y correo electrónico. Si se modifica el número de documento, el sistema debe validar nuevamente que no exista otro cliente con ese mismo número. |
|6.| El sistema debe permitir eliminar un cliente únicamente cuando no tenga casos jurídicos asociados con estado "Activo" o "En espera". Si el cliente tiene casos en alguno de estos estados, el sistema debe bloquear la eliminación y mostrar el mensaje: "No es posible eliminar el cliente porque tiene casos activos asociados". |
|7.| El sistema debe permitir crear un caso jurídico asociado a un cliente previamente registrado. Para crear el caso, el sistema debe requerir obligatoriamente la selección de un cliente existente en la base de datos. |
|8.| El sistema debe registrar para cada caso jurídico una descripción del proceso (texto entre 10 y 1000 caracteres) y la fecha de creación del caso generada automáticamente por el sistema. |
|9.| Al momento de crear un nuevo caso jurídico, el sistema debe asignar automáticamente el estado inicial "Activo" sin permitir que el usuario modifique este valor durante el registro. |
|10.| El sistema debe permitir modificar el estado de un caso únicamente entre los valores definidos: "Activo", "En espera" y "Cerrado". Cada cambio de estado debe registrar automáticamente la fecha y hora en que se realiza la actualización. |
|11.| El sistema debe mostrar un mensaje de confirmación cuando una operación de registro, actualización o eliminación se complete correctamente. El mensaje debe indicar que la operación fue realizada con éxito. |
|12.| El sistema debe solicitar autenticación mediante usuario y contraseña antes de permitir el acceso a las funcionalidades internas. Solo los usuarios con credenciales válidas registradas en la base de datos podrán ingresar al sistema. |
|13.| El sistema debe permitir consultar el detalle completo de un caso jurídico mostrando: nombre del cliente asociado, número de documento del cliente, descripción del caso, estado actual del caso, fecha de creación y fechas de actualización registradas. |
|14.| El sistema debe permitir al usuario cerrar la sesión desde el menú principal. Al cerrar sesión, el sistema debe finalizar la sesión activa y redirigir al usuario a la pantalla de inicio de sesión. |
|15.| El sistema debe validar las credenciales de usuario y contraseña ingresadas durante el inicio de sesión comparándolas con los registros almacenados en la base de datos. Si las credenciales no coinciden, el sistema debe impedir el acceso y mostrar el mensaje: "Usuario o contraseña incorrectos". |