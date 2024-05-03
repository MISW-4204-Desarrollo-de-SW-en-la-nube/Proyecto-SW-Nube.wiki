## Migración de una aplicación web a la nube Pública

La siguiente página tiene como objetivo explicar la migración de una aplicación web a la nube pública, que involucra el uso de la plataforma de la nube de Google Cloud (GCP) mediante el uso de servidores web (Instancias Virtuales y uso de bases de datos SQL, además de implementar la plataforma dela nube de AWS para la realización y ejecución de pruebas de carga a la aplicación web por medio de la herramienta de JMeter, de acuerdo a lo descrito en el documento de clase y en la estrategia de pruebas realizada en la semana anterior. Así mismo se realiza la verificación funcional para el despliegue de la solución en la nube.


## 1. Video Explicativo del despliegue en GCP

[Explicación de la implementación en GCP Entrega 2](https://www.youtube.com/watch?v=VKx0j6s6sR0&t=2s)
  

[![](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/a02d182c-057d-49ec-9ace-81316f85983a)](https://www.youtube.com/watch?v=VKx0j6s6sR0&t=2s)


## Instalar la infra

Siga el documento del Readme ubicado en el directorio de `gcp` de este repositorio, o en el siguiente [link](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/gcp): 


Descargue sobre el cli de GCP los scripts de despliegue create.sh y delete.sh, hágalo usando CURL

 > Tenga en cuenta el id del proyecto sobre el que va a trabajar su infra de GCP

```sh
sudo curl -L -o create.sh https://raw.githubusercontent.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/main/gcp/create.sh
sudo curl -L -o delete.sh https://raw.githubusercontent.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/main/gcp/delete.sh
```
Modifique el archivo `create.sh` y `delete.sh` y cambie el nombre del proyecto `PROJECT_ID` con su id.

Ejecute El archivo `create.sh` para desplegar la aplicación en GCP, y pase como parámetro la contraseña de la base de datos, esto puede tardar unos minutos.

```sh 
sh create.sh <PASSWORD_DB>
```

Para eliminar la infraestructura creada, ejecutar el script delete.sh. este no requiere argumentos.

```sh 
sh delete.sh 
```

 > Recuerde todo es sobre la consola de GCP

 
## Configuración

En este video se indica el proceso del despliegue en la nube pública del componente web, el worker y el sistema de almacenamiento de archivos (NFS), por lo que son 3 maquinas virtuales desplegadas y una base de datos SQL.

![image](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/c0dd7f8e-4887-4334-829e-25c4b224b8d2)
<br>

Este proyecto de Google Cloud se configura con el id de `misw-4204-cloud`. Esto de debe tener en cuenta en la forma que se configura la infra.

![image](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/f28803fb-ec8c-4993-9d42-79680b024c61)
<br>

Se configura el firewall para las maquinas virtuales de el componente web  para poder comunicarse por medio del sistema de Postman y agentes de escucha por medio de los puertos `8080` (nginx) - `3500` (fastapi) - `4444` (agente-utilización)

Todas las maquinas creadas cuentan con las siguientes condiciones

| Descripción                       | Valor                             |
|-----------------------------------|-----------------------------------|
| cpu                               | 2 vCPU                            |
| Memoria (ram)                     | 2 GB                              |
| Almacenamiento                    | 20 GB                             |

Se instala una base de datos SQL, de acuerdo a las buenas prácticas y se estable una cuenta de servicio para poder interactuar entre los servidores de componente web, el worker y la base de datos

Se establece un servidor `NFS` para compartir un directorio público en el que se almacenará el contenido de los videos subidos y procesados.

La siguiente imagen corresponde al sistema corriendo y en funcionamiento de acuerdo a los requerimientos funcionales:

![image](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/7eccdad5-04f7-4e23-a084-dc43cd6ce179)





## Funcionamiento - Solicitud de video

![image](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/577081e8-0441-4603-af0a-d1c62fe38a2d)


De acuerdo a lo anterior imagen, se está haciendo una solicitud al servidor del componente web, y se hace con la siguiente solicitud

```sh
curl --location 'http://34.145.117.48:8080/api/tasks/472' \
--header 'Authorization: Bearer <JWT>'
```

Se visualiza su registra en la base de datos con el id de 472:

![image](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/b257e259-3fe9-4afc-ac8e-2bf06065dff3)



---
## 2. Arquitectura de la aplicación

Se hace la actualización de la infra de acuerdo a las nuevas necesidades de migración en la Nube, se describe en el siguiente pdf:


[E2-Arquitectura de la aplicación.pdf](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/files/15053069/E2-Arquitectura.de.la.aplicacion.1.pdf)





