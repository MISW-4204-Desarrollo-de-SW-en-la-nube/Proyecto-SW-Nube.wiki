# BACKEND REST + PROCESAMIENTO ASÍNCRONO
## APLICACIONES WEB ESCALABLES EN UN ENTORNO TRADICIONAL

La siguiente página tiene como objetivo explicar el desarrollo de una aplicativo web que involucra el uso de servidores web y procesos Batch de acuerdo a lo descrito en el documento de clase. Así mismo se realiza la verificación funcional de los requerimientos solicitados para la aplicación y sus insumos.


## 1. Verificación Funcional

En el siguiente video se encuentra documentada y verificada los requisitos funcionales solicitados para este proyecto



---
## 2. Documentación en Postman 

La documentación del api se encuentra publicada en Postam, en el siguiente [Link](https://documenter.getpostman.com/view/10832015/2sA3Bj7DMh)

<br>
<div align="center">
<a href="https://documenter.getpostman.com/view/10832015/2sA3Bj7DMh" target="_blank">
  <img src="https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/f345f76e-cca0-452e-8597-10cbb3a88443" alt="diagrama" width="80%"/>
</a>
</div>
<br>



---
## 3. Arquitectura de la aplicación


**Diagrama de contexto**

El modelo a continuación muestra la vista de contexto de la aplicación. Se define que el sistema contará con dos usuarios como lo pueden ser el piloto que carga los videos o el visitante que tiene la capacidad para verlos. De igual manera vemos el componente de base de datos que interactúa con el sistema para la carga de los videos.

![Nube-ArqDiagrams-Contexto drawio](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142272766/3bde5f84-5c8a-40a6-8f5d-6dbd429ccb23)


**Diagrama de componentes**

El modelo enseña los componentes principales en la aplicación. Se cuenta con dos servicios principales, el primero es el Servicio de gestión de videos que encapsula los componentes que permiten la autenticación de los usuarios en el sistema y también los servicios que estos usuarios pueden consumir. En el diagrama se muestra además que la aplicación cuenta con un componente de autorización, que validará el token obtenido para el usuario al momento de hacer el login y con base en eso permitirá el acceso a los servicios o no. Por otra parte contamos con un servicio encargado para el procesamiento del video, que cuenta con un componente para gestionar las tareas que hayan sido enviadas por el proceso asíncrono, para posteriormente ejecutar el programa que realiza el procesamiento de cada video.

![Nube-ArqDiagrams-Componentes drawio](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142272766/256d61f7-3cc6-48b9-9e10-03790d555e6b)

**Diagrama de información**

La arquitectura de la aplicación cuenta con dos entidades principales - los usuarios y las tareas. Los usuarios almacenan la información necesaria para el inicio de sesión mientras que las tareas contienen todo lo referente al video antes y después de procesarse. Las tareas contienen además un estado para indicar si el video ya fue procesado o no. 
![Nube-ArqDiagrams-Información drawio](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142272766/4e8fbf30-1aba-4e43-aaff-6fc717ee7ad9)

---
## 4. Consideraciones de escalamiento

Para mejorar la disponibilidad de la aplicación en la nube y facilitar su escalabilidad, se tienen en cuenta una serie de consideraciones y/o mejoras. A continuación, se listan estas consideraciones para implementar:

### 1. **Arquitectura basada en microservicios**:
Reestructurar la aplicación en una arquitectura de microservicios para dividir las funcionalidad en componentes independientes y autónomos, entre la gestión de usuarios y tareas (videos),icroservicio puede ser escalado de manera individual según la demanda.

### 2. **Balanceo de carga**:
Implementar un balanceador de carga permite distribuir el tráfico de manera equitativa entre múltiples instancias de la aplicación, mejorando así la disponibilidad y la capacidad de respuesta. 

### 3. **Auto-escalado automático**:
Configurar políticas de auto-escalado automático permite que la infraestructura de la aplicación se ajuste dinámicamente según la carga de trabajo.

### 4. **Uso de servicios de almacenamiento:**
Incorporar servicios de almacenamiento como Amazon S3 para almacenar los datos multimedia (videos), lo que permite gestionar volúmenes de datos de manera eficiente y escalable, además de tener la información centralizada y poderla distribuir mas fácilmente.

### 5. **Implementación de funciones sin servidor (serverless)**:
Utilizar servicios basados en funciones sin servidor, como AWS Lambda, para ejecutar la tareas asíncronas de procesamiento de datos (conversión de video). Esto reduce la carga en los micro-servicios principales de la aplicación

### 6. **Distribución de contenido (CDN)**:
Disponibilizar el contenido estático (videos), a través de una red de distribución de contenido (CDN) para mejorar la velocidad de entrega de los recursos a los usuarios correspondientes

### 7. **Implementación de bases de datos multi-zona**:
Configurar bases de datos multi-zona para la consulta y escritura de datos, lo que proporciona redundancia y alta disponibilidad al replicar los datos en múltiples zonas de disponibilidad dentro de una región de nube.

### 8. **Control de acceso y límites de solicitudes**:
Implementar políticas de control de acceso y límites de solicitudes por minuto para gestionar el tráfico de usuarios concurrentes y evitar la sobrecarga del sistema.

### 9. **Implementación de mecanismos de caché**: 
Utilizar sistemas de caché, como Amazon Elasti-Cache, para almacenar en caché datos frecuentemente solicitados y reducir la carga en la capa de base de datos que solo corresponda a respuestas de tipo JSON. Esto mejora la velocidad de respuesta y reduce la latencia para los usuarios finales.

### 10. **Migración de Celery a una solución de cola SaaS**: 
Planificar y ejecutar la migración de Celery a una solución de cola de mensajes más robusta y altamente disponible  diseñados específicamente para manejar grandes volúmenes de trabajo, para minimizar el impacto en la aplicación frente a la latencia, disponibilidad del servicio y manejo a errores para los usuarios finales en alta concurrencia. 
