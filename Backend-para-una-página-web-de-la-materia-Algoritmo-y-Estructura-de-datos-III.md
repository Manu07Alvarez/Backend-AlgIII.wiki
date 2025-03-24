Se desarrollará en el entorno de Node.js y se comunicará a una base de datos (Con expectativa de crecer a dos) para gestionar el registro, autenticación y administración de usuario. 
La página web se desarrolla para mostrar contenido de la materia y/o artículos relevantes. (Posibilidad de trabajar con PPIII para crear una página web dentro del dominio de ISETA que hable sobre los contenido de cada carrera separado en materias y que además muestre los perfiles que tiene cada profesional una vez recibido y también los proyectos realizados por los alumnos durante el ciclo escolar) 

### Infraestructura:
* Se debe decidir si el backend estará alojado en el servidor de ISETA o en un servicio externo
* ¿Qué base de datos se usará?

### Objetivos:
Aprobar la materia y recibirse

## Roles: 
### Usuarios
* Permitir a los usuarios registrarse, iniciar sesión y cerrar sesión
* Acceso al contenido e interacción (Comentar, o enviar sugerencias de cambio)
### Administrador
* Gestión de usuarios (puede borrar, o editar información de los usuarios)
* Administrar contenido 

## Seguridad
* Para la autenticación de usuarios
* Cifrado de contraseñas
* ¿Hacemos recuperación de contraseña?

## Arquitectura y API
* Conexión con el Frontend: Se utilizará una API RESTful o SOAP
* Endpoint: 

## Otros:
* ¿Va o no a tener almacenamiento de archivos o documentación? 

## Requisitos funcionales:

## Modelo de datos:
### La base de datos tendrá la siguiente estructura:
| ID | Nombre  | Mail | Contraseña (Cifrada) | Rol |
|:---|:-------:|:-------------:|:-------------:|-------------:|
| 0  |Fulanito | fulanito@gmail.com |   s48gfr   |       Usuario |

## UML - Clases

![UML clases- BD usuario](https://i.imgur.com/SSuzt2s.png)

# Menú de opciones de inicio de sesión
### Registro de nuevo usuario:
1. El usuario debe completar un formulario que pida nombre, mail y contraseña
2. Debe verificar que el mail no este ya en la base de datos
   a. Si existe: mensaje “email existente”
3. La contraseña debe tener letras y números con un mínimo de 6 caracteres 
   a. Se debe cifrar 
4. Mensaje de “usuario creado con éxito”
4.1 ¿confirmación de email?

### Inicio de sesión:
1. Inicio de sesión con mail y contraseña 
2. Debe verificar que el mail exista en la base de datos.
   * Si no, debe enviar un mensaje “no está registrado” 
3. Luego debe pedir la contraseña. 
   * Si es correcta ingresa. (token)
   * Si no, debe dar un máximo de 3 intentos para poner la contraseña. 
   * Las 3 veces incorrectas se bloquea la cuenta 

### Cerrar sesión: 
1. Función de cierre de sesión (por tiempo(8hs) o por petición del usuario): 
   * invalidar token
   * Enviar al usuario al menú (¿No puede ver el contenido?) 

### Recuperar contraseña:
1. El usuario ingresa un mail y se le envía un enlace que le permite restablecer la contraseña 
2. Se cambia la contraseña en la base de datos

### Eliminar cuenta: 
#### Usuario: 
1. Solicita eliminar su cuenta:
2. Mensaje “esta seguro que desea eliminar su cuenta? Ya no tendrá acceso al nuevo contenido. Los comentarios realizados no se borraran” 
3. Acepta borrar o no su cuenta. 
   * si la borra: ¿Se debe borrar el acceso pero no la información a si no se pierden los comentarios) 
   * No la borra,  y vuelve al menú
#### Administrador:
1. Solicita eliminar su cuenta: 
   * Mensaje “está seguro que desea perder su cuenta de administrador? En caso de no existir otro administrador debe asignar uno antes de irse 🙁 ” 
   * Si desea borrar: Se muestra una lista de usuarios y la opción de cambiar el rol de usuario a administrador 
   * Si ya existe otro administrador se borra. Mensaje “adiós, lo vamos a extrañar.” 
   * Si no la borra, vuelve al menú.

2. Solicita eliminar una cuenta de usuario
   * ¿Qué usuario desea borrar? 
   * Se le muestra lista de usuarios
   * Se debe borrar con el ID
   * Mensaje “Seguro que desea borrar a este usuario?”
   * Si es sí, ¿por qué borra a este usuario? la respuesta se envía al usuario” (opcional)  
   * No lo borra: vuelve al menú

