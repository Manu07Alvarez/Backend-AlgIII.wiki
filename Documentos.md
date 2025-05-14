# Proyecto de Foro Académico
plataforma de foro en línea pensada para estudiantes, docentes y graduados ISETA, inspirada en el sitio [utnianos.com.ar](https://www.utnianos.com.ar/foro/). El proyecto tiene como objetivo brindar un espacio organizado para compartir dudas, recursos, experiencias y debates académicos.
La estructura del foro permite crear y gestionar usuarios, carreras, materias, temas de discusión y mensajes, con un sistema de moderación y notificaciones para garantizar el orden y la calidad del contenido.
Este repositorio contiene la documentación detallada del diseño lógico de la base de datos y la definición de clases necesarias para el desarrollo del sistema.

## Modelo de datos:
### La base de datos tendrá la siguiente estructura:
## Usuarios

| Campo               | Tipo       | Descripción                                                  |
|---------------------|------------|--------------------------------------------------------------|
| ID                  | Numérico   | Identificador único del usuario                              |
| Nombre y Apellido   | Texto      | Nombre completo del usuario                                  |
| Mail                | Texto      | Correo electrónico                                           |
| Contraseña          | Texto      | Encriptada                                                   |
| Fecha de registro   | Fecha      | Fecha en que se creó la cuenta                               |
| Rol                 | Enum       | Administrador / Moderador / Usuario                          |
| Valoración moderador| Numérico   | Contador acumulado de valoraciones recibidas                |
| ID-Carrera          | Texto      | Carrera asociada                                             |
| Alias               | Texto      | Nombre visible                                               |
| Estado              | Booleano   | Activo / No Activo                                           |

---

## Carrera

| Campo   | Tipo     | Descripción                     |
|---------|----------|---------------------------------|
| ID      | Texto    | Letra y número (ej. `P1`)       |
| Nombre  | Texto    | Nombre de la carrera            |
| Descripción | Texto | Plan de estudio                 |

---

## Materia

| Campo       | Tipo     | Descripción                                  |
|-------------|----------|----------------------------------------------|
| ID          | Numérico | Identificador único                          |
| Nombre      | Texto    | Nombre de la materia                         |
| ID-Carrera  | Texto    | Carrera a la que pertenece                   |
| Descripción | Texto    | Breve descripción                            |
| Estado      | Booleano | Activo / No Activo                           |
| Fijado      | Booleano | Por defecto: false                           |
| Cerrado     | Booleano | Por defecto: false                           |

---

## Temas

| Campo            | Tipo     | Descripción                                |
|------------------|----------|--------------------------------------------|
| ID               | Texto    | Comienza con 0 (ej. `0P1`)                  |
| Título           | Texto    | Título del tema                            |
| Fecha de creación| Fecha    | Fecha en que fue creado                    |
| ID-Usuario       | Numérico | Usuario que lo creó                        |
| ID-Carrera       | Texto    | Carrera relacionada                        |
| Contenido        | Texto    | Contenido del tema                         |
| Fijado           | Booleano | Por defecto: false                         |
| Cerrado          | Booleano | Por defecto: false                         |

---

## Mensajes

| Campo           | Tipo     | Descripción                                 |
|-----------------|----------|---------------------------------------------|
| ID              | Texto    | Comienza con `M` (ej. `M1`)                  |
| Contenido       | Texto    | Texto del mensaje                           |
| Fecha creación  | Fecha    | Fecha del mensaje                           |
| ID-Usuario      | Numérico | Autor del mensaje                           |
| ID-Carrera      | Texto    | Carrera del mensaje                         |
| ID-Tema         | Texto    | Tema al que responde                        |
| Cerrado         | Booleano | Por defecto: false                          |
| Fijado          | Booleano | Por defecto: false                          |
| Contador MG     | Numérico | "Me gusta" recibidos                        |

---

## Moderadores

| Campo            | Tipo     | Descripción                                |
|------------------|----------|--------------------------------------------|
| ID Usuario       | Numérico | ID del usuario que modera                  |
| ID Mensaje       | Texto    | Mensaje moderado                           |
| Fecha publicación| Fecha    | Última fecha en que moderó                 |

---

## Relaciones entre entidades

- Un usuario puede crear múltiples temas y mensajes.
- Un tema pertenece a **una única carrera**.
- Un mensaje pertenece a **un único tema** y **tiene un único autor**.
- Un moderador está vinculado a un único usuario.
- Una notificación está relacionada con un tema **o** mensaje, pero no ambos.

---

## Notificaciones

| Campo       | Tipo     | Descripción                                  |
|-------------|----------|----------------------------------------------|
| ID          | Numérico | Identificador único                          |
| ID-Usuario  | Numérico | Usuario destinatario                         |
| Fecha       | Fecha    | Fecha de la notificación                     |
| ID-Mensaje  | Texto    | Mensaje asociado (si aplica)                 |
| ID-Tema     | Texto    | Tema asociado (si aplica)                    |
| Contenido   | Texto    | Cuerpo de la notificación                    |
| Estado      | Booleano | Leído / No leído                             |
| Tipo        | Enum     | `MG`, `Comentario`                           |

> Restricción: si está vinculado a un mensaje, **no puede estar vinculado a un tema**, y viceversa.

---

### Tipos de notificaciones (`Enum`)

- **MG**: Reacción de "Me gusta"
- **Comentario**: Nuevo comentario recibido

---
- **Usuarios**: Pueden registrarse, participar en temas, dejar mensajes, recibir notificaciones y aspirar al rol de moderador según su nivel de actividad y valoración.
- **Carreras**: Categorías que agrupan materias específicas según el plan de estudio.
- **Materias**: Representan asignaturas académicas dentro de una carrera.
- **Temas**: Hilos de discusión creados por los usuarios dentro de una materia.
- **Mensajes**: Comentarios o respuestas dentro de los temas.
- **Moderadores**: Usuarios con permisos especiales para revisar, editar o eliminar contenido que infrinja las reglas del foro.
- **Notificaciones**: Informan a los usuarios sobre eventos relevantes como comentarios, reacciones y acciones de moderación.

Además, se consideran aspectos como:
- Valoraciones y "me gusta"
- Estados de actividad y fijado/cierre de temas
- Historiales de participación
- Restricciones y relaciones entre entidades
- Posibles extensiones como logros y filtros avanzados

La base de datos es **relacional**, estructurada para facilitar consultas eficientes, escalabilidad y mantenimiento de la integridad de los datos.

---

## Logros (opcional)

Sistema de logros o medallas basado en:
- Participación
- Cantidad de publicaciones útiles
- Actividad como moderador

---

