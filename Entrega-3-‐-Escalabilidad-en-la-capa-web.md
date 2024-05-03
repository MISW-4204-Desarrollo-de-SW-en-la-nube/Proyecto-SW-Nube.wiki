## Diseño e Implementación de una Aplicación web Escalable en nube Publica

La siguiente página tiene como objetivo explicar la implementación de una aplicación web Escalable en la nube pública, que involucra la mejora de la anterior implementación sobre la misma nube de Google Cloud (GCP), se añade un sistema de escalamiento de instancias para la capa web  mediante la definición de políticas de uso, de acuerdo a la utilización de estos recursos (CPU), así mismo se añade un balanceador de carga global para solicitudes externas, de esta manera este último se encarga de la administración de los recursos a los cuales redirigir las solicitudes. se sigue haciendo uso de la Nube de AWS para la realización y ejecución de pruebas de carga por medio de JMeter, con los mismos escenarios planteados en la entregas pasadas. Así mismo se vuelve a realizar la verificación funcional para el despliegue de la solución en la nube y sus distintas características.


1. Video Explicativo del despliegue en GCP

[Explicación de la implementación en GCP - Entrega 3](https://www.youtube.com/watch?v=VKx0j6s6sR0&t=2s)
  
[![](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/a02d182c-057d-49ec-9ace-81316f85983a)](https://www.youtube.com/watch?v=VKx0j6s6sR0&t=2s)


2. Despliegue de Infra sobre GCP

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

---
## 2. Arquitectura de la aplicación

Se hace la actualización de la infra de acuerdo a las nuevas necesidades de escalamiento en la capa web, se describe en el siguiente pdf:


