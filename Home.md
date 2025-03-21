Welcome to the Backend-AlgIII wiki!
```mermaid
classDiagram
    Usuario : -id_usuario int
    Usuario : +nombre varchar
    Usuario : +mail varchar
    Usuario : -contraseña char
    Usuario : +rol enum
    Usuario : +registrarUsuario(nombre,contraseña,mail)
    Usuario : +autenticarse(mail,contraseña) token/boolean
    Usuario : -modificarUsuario(mail)
    Usuario : -bajaUsuario(mail)

```