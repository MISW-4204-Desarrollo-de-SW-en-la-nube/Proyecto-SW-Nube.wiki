## Diseño e Implementación de una Aplicación web Escalable en nube Publica

La siguiente página tiene como objetivo explicar la implementación de una aplicación web Escalable en la capa backend, que involucra mejoras sobre las anteriores entregas, y estas consisten en: se añade ahora una política de escalamiento de instancias para la capa **batch**, y su vez, junto con el grupo de instancias de la capa web se añade múltiple disponibilidad al colocarlos en distintas zonas de disponibilidad dentro de una misma region, se añade el servicio de PUB/SUB para el servicio de mensajería para el procesamiento asincrónico de la conversión de videos. Así mismo, se sigue haciendo uso de la Nube de AWS para la ejecución de pruebas de carga por medio de JMeter, con los escenarios planteados en las entregas pasadas. Así mismo se vuelve a realizar la verificación funcional para el despliegue de la solución en la nube y sus distintas características.


## 1. Video Explicativo del despliegue en GCP
  
 
[Explicación de la implementación en GCP Y Pruebas de Estrés - Entrega 4](https://youtu.be/3ygRM1VZUO8)
   
[![](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/569c6026-f6be-4b74-9a64-944d03ffbfde)](https://youtu.be/3ygRM1VZUO8)


## Instalar la infra

Siga el documento del Readme ubicado en el directorio de `gcp` de este repositorio y de la rama `main`, o en el siguiente [link](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/gcp): 


Una vez esté en su cuenta de GCP y con el SHELL abierto, descargue sobre este último los scripts de despliegue, los cuales corresponden a create.sh `creación de infra` y delete.sh  `eliminación de la infra`, hágalo con los siguientes comandos

 > Tenga en cuenta el `id` del proyecto de GCP sobre el que va a trabajar su infra, en nuestro caso es el `misw-4204-cloud`; En elcaso que el identificador sea distinto, debe cambiarlo en la variable *PROJECT_ID* de los dos scripts.

```sh
sudo curl -L -o create.sh https://raw.githubusercontent.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/main/gcp/create.sh
sudo curl -L -o delete.sh https://raw.githubusercontent.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/main/gcp/delete.sh
```

Ejecute El archivo `create.sh` para desplegar la aplicación en GCP, y pase como parámetro la contraseña de la base de datos, esto puede tardar unos minutos.


 > Es importante que habilite las apis de pub/sub de gclopud para poder crear temas y suscripciones  

```sh 
sh create.sh <PASSWORD_DB>
```


Para eliminar la infraestructura creada, ejecutar el script delete.sh. este no requiere argumentos.

```sh 
sh delete.sh 
```

 > Recuerde todo es sobre la consola de GCP


## Configuración

En el video se indica el proceso de despliegue realizado para la entrega 4 y sus mejoras de acuerdo a las mejoras de la capa web por medio de un balanceador de carga y un proceso de escalamiento horizontal, así mismo se implementó el registro de logs de cada uno de los servers desplegados para hacer el monitoreo de los mismos, además de construir un Dashboard para la supervisión de utilización de los recursos implementados.


 - Grupos de Instancias:

Se declara el grupo de instancias que se asocia la política de escalamiento de 1 a 3, y de acuerdo a la utilización de la cpu, de un máximo 80% para la capa web y batch

![instance-group](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/c7f690e4-e299-4ed1-9b49-f3f52349b4bf)


Grupo de Instancias - capa Web
![instance-groups](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/813fa151-3456-4dd7-901e-333f98b931cc)


Grupo de Instancias - capa Worker
![instance-group-batch](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/75cf6296-bf5e-4f97-8599-22f5366b872e)


Balanceador de Carga asociado a la capa web

![load-balancer](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/a571b054-1c95-412d-8ed3-fa79c2b20492)


Plantillas de instancias que se asocian al grupo de instancias para la capa web y batch
![templates](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/cdd79391-c815-4b41-ba55-f191698bd198)

Registros de Consola filtrado por instancias, en este caso vemos los logs devueltos por la ejecución de procesos en las dos instancias, y se mancan de acuerdo al origen del log
![logging](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/28bfba4f-6481-40fb-8d82-bce01d30218d)


Métricas Asociadas a la utilización de recursos, en la esquina superior izquierda corresponde a la utilización de cpu en el grupo de instancias de la capa batch, en la esquina superior derecha corresponde a la utilización de cpu en el grupo de instancias de la capa web, en la esquina inferior izquierda corresponde a la utilización de recursos en el balanceador, y en la esquina inferior derecha son los registros de logs.
![METRICS](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/7caeecfd-0944-4c2d-a1ef-b047b75634ce)


---
## 2. Arquitectura de la aplicación

Se hace la actualización de la infra de acuerdo a las nuevas funcionalidad de comunicación pub/sub, además de agregar una política de escalamiento en la capa worker igual a la de la capa web, y las instancias de esta última se encuentran en múltiples zonas de disponibilidad


[E4-Arquitectura.de.la.aplicacion.pdf](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/files/15286888/E4-Arquitectura.de.la.aplicacion.pdf)


