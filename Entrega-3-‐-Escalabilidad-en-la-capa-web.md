## Diseño e Implementación de una Aplicación web Escalable en nube Publica

La siguiente página tiene como objetivo explicar la implementación de una aplicación web Escalable en la nube pública, que involucra la mejora de la anterior implementación sobre la misma nube de Google Cloud (GCP), se añade un sistema de escalamiento de instancias para la capa web  mediante la definición de políticas de uso, de acuerdo a la utilización de estos recursos (CPU), así mismo se añade un balanceador de carga global para solicitudes externas, de esta manera este último se encarga de la administración de los recursos a los cuales redirigir las solicitudes. se sigue haciendo uso de la Nube de AWS para la realización y ejecución de pruebas de carga por medio de JMeter, con los mismos escenarios planteados en la entregas pasadas. Así mismo se vuelve a realizar la verificación funcional para el despliegue de la solución en la nube y sus distintas características.


## 1. Video Explicativo del despliegue en GCP
 
[Explicación de la implementación en GCP Y Pruebas de Estrés - Entrega 3](https://youtu.be/kiyxgV0O35A)
   
[![](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/c1416d34-d931-4aaf-ae4e-b70ab6a18be6)](https://youtu.be/kiyxgV0O35A)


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

En el video se indica el proceso de despliegue realizado para la entrega 3 y sus mejoras de acuerdo a las mejoras de la capa web por medio de un balanceador de carga y un proceso de escalamiento horizontal, así mismo se implementó el registro de logs de cada uno de los servers desplegados para hacer el monitoreo de los mismos, además de construir un Dashboard para la supervisión de utilización de los recursos implementados.

Se hace el cambio de un servidor `NFS` a el uso del servicio de `cloud Storage` para el almacenamiento de los videos procesados y sin procesar.

![bucket](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/f5fcbe77-d89a-4c04-aeb4-00feed2eb132)



A continuación se evidencia la implementación de instancias, tanto del proceso Batch, como las instancias de grupo desplegadas por medio de la política de auto-escalamiento (min 1, max 3)

![instancias](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/61dd41ea-9af9-498e-afb2-e50603fe7475)

 > En la anterior imagen, se videncia el momento en el que la utilización de recursos supera el umbral de 75% de uso de CPU, por lo que el sistema despliega el máximo  permitido, de acuerdo a que el uso de estos servidores esta bajo carga de estrés 

La siguiente imagen corresponde a la definición del balanceador de carga global, en el que expone la ip por la que nos conectamos a los servicios para consumir el api Rest.

![balanceador](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/d891c55a-3e05-4cd1-9492-ac117439c153)

Y las reglas definidas para el mismo desde el servicio back, con un validador de estado de salud asociado a las instancias de grupo y la definición del puerto expuesto para cada instancia. 

 > Importante: Definir el puerto de escucha del Back y el Front del balanceador de carga, dado que en esta es que se hacen las reglas de enrutamiento para distribuir las solicitudes. Además es necesario que las aplicaciones ejecutadas dentro de las instancias de grupo, corran sobre el mismo puerto expuesto por el back.


![reglas balanceador](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/9e208974-639d-4fa6-8c69-34289f630391)

> Recuerde que es necesario agregar una regla de firewall para permitir las comprobaciones de estado de salud de las distintas instancias, si esto no es así, el balanceador no podrá conectarse con alguna de las instancias desplegadas aunque la aplicación se encuentre corriendo.

Así mismo podemos ver el estado en el que se encuentra las instancias administradas por el balanceador y sus estados de salud de acuerdo a la política definida. 

![escalamiento](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/1dd93019-7936-46c0-8f44-7fa915a70446)

Se visualiza el monitoreo de cada uno de los recursos desplegados por medio de la construcción de un Dashboard. 

![metrics](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/1ef8637e-f8ad-4371-b5fc-6b66f6f3372b)

Y de los logs registrados de cada una de las instancias

![loggin](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/2bb5a34c-7032-462e-8387-31bfc061bb76)


---
## 2. Arquitectura de la aplicación

Se hace la actualización de la infra de acuerdo a las nuevas necesidades de escalamiento en la capa web, se describe en el siguiente pdf:


[E3-Arquitectura de la aplicación.pdf](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/files/15215989/E3-Arquitectura.de.la.aplicacion.pdf)



