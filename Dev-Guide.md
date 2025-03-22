# Guia Sobre lo Necesario para Empezar a Desarrollar

## Iniciar Contenedores
_Los siguientes pasos requieren que este abierto Docker Desktop_

1. https://github.com/Manu07Alvarez/containerprojects Entran y van a release de ahi descargan el .zip que se llama ExpressJsPostgre.

2. Descomprimir el archivo .zip y entrar a la carpeta creada.

3. Abrir una terminal en la carpeta y ejecutar el comando 
```bash
docker compose -f compose.ExpressJsWithPostgreSQL.yml up
```
##  Programar sobre Contenedores
_Los siguientes pasos requieren que este abierto Docker Desktop Y Los contenedores iniciados_

1. Ir a Visual Studio Code y descargan la extension Dev Container

![image](https://github.com/user-attachments/assets/d16e3659-2425-4dc2-bb70-988679358b37)

2. Al terminar la descarga se les va a crear un icono en la parte inferior izquierda de vscode

como este: ![image](https://github.com/user-attachments/assets/10ce63fd-ca37-47af-9b60-089d3c526958)

3. Apretan ese iconito y se les va a abrir unos comandos, apretan en "Attach to Running Container"

![image](https://github.com/user-attachments/assets/a8da3273-4203-421a-a986-073c183f029e)

4. Siguiente eligen el contenedor expressjs y esperan a que se termine de descargar todo.

![image](https://github.com/user-attachments/assets/603767eb-aeac-46f1-b2ba-09739afe148a)

