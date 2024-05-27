## Migración de una aplicación Web a un Plataforma como Servicio en la Nube Pública


## 1. Video Explicativo del despliegue en GCP

[Explicación de la implementación en GCP Y Pruebas de Estrés - Entrega 5](https://youtu.be/Nob--QEhgno)
   
[![](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/145a86f1-40fd-4001-a62a-9d56b73fa3a8)](https://youtu.be/Nob--QEhgno) 

## Instalar la infra

Siga el documento del Readme ubicado en el directorio de `gcp` de este repositorio y de la rama `main`, o en el siguiente [link](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/gcp): 


Una vez esté en su cuenta de GCP y con el SHELL abierto, descargue sobre este último los scripts de despliegue, los cuales corresponden a create.sh `creación de infra` y delete.sh  `eliminación de la infra`, hágalo con los siguientes comandos

 > Tenga en cuenta el `id` del proyecto de GCP sobre el que va a trabajar su infra, en nuestro caso es el `misw-4204-cloud`; En elcaso que el identificador sea distinto, debe cambiarlo en la variable *PROJECT_ID* de los dos scripts.

```sh
sudo curl -L -o create.sh https://raw.githubusercontent.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/main/gcp/create.sh
sudo curl -L -o delete.sh https://raw.githubusercontent.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/main/gcp/delete.sh
```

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

A continuación se explican los recursos desplegados para la entrega 5 y sus mejoras de acuerdo a la migración de un servicio IaaS a un Servicio PaaS, además se sigue utilizando una Dashboard para la supervisión de utilización de los recursos implementados en cloud Run.

Servicios creados de Cloud Run
![cloud run](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/114493c6-a45f-4416-9d42-3f90a57fa9f4)

Consola de Cloud Run para la aplicación de la capa Web
![web-run](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/ae00a2d4-c0b3-4bb5-b8d3-345e704f90aa)

Consola de Cloud Run para la aplicación de la capa Batch
![batch-run](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/62c4c9c1-5eb4-4a08-98ed-dc9cf2403f66)

Para validar el comportamiento del aplicativo se ejecuta una api para la subida del video y se presenta en las siguientes imágenes: 

Se evidencia que el ultimo registro subirdo es el 1189
![procesos](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/e4442893-f002-4c26-95da-de7a367b6091)

Se procede a subir un nuevo video `Este es el registro 1190`
![subir video](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/2d73fd87-22d1-4efc-8bbc-192d5fc20c37)
 
Logs Registrados de la capa Web dentro del servicio de Cloud Run
![logs-web](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/f13af068-9122-4369-a61a-7fe88d05aeeb)

Logs Registrados de la capa Batch dentro del servicio de Cloud Run
![logs-batch](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/93f28180-2aab-4b1e-a56b-56d402a7a135)

Repositorios creados para crear las imágenes basadas en contenedores de docker
![artifact](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/f3f59f10-9fce-4799-8b07-46ad842f7d46)

Imagen Docker de la capa web subida al repositorio
![web docker](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/6e283519-c593-40cb-adb0-fee22c527f14)

Imagen Docker de la capa batch subida al repositorio
![batch docker](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/4fee5fdc-9d49-4860-86dc-3d9637dbedf1)

Suscripción de tema de Pub/Sub para el envió de mensajes para procesar un video
![pubsub](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/58f3834e-337a-4219-9c39-ed828f7f29e5)

Limites de los recursos utilizados para subir información en cada request `Debido a esto se utiliza el protocolo http/2 para evitar esta limitante`
![limits](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/82261aae-a8c6-4b8f-b259-3eb90071fcd4)

Costos Asociados al uso de recursos de esta entrega
![costos](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/77c6b765-5955-47dc-9e41-fc1621921b1c)

---
## 2. Arquitectura de la aplicación

Se hace la actualización de la infra de acuerdo a las migración de la aplicación web a una plataforma como servicio en Cloud Run.

[E5-Arquitectura de la aplicacion.pdf](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/files/15450550/E5-Arquitectura.de.la.aplicacion.pdf)

