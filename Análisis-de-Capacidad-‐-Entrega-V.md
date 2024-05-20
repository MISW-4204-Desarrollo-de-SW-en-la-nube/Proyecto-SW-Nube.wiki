## Resultados detallados de las pruebas

En la siguiente link, encontrará la carpeta y subcarpetas correspondientes a los resultados obtenidos de cada iteración de pruebas realizadas de acuerdo a los escenarios planteados (5 iteraciones por escenario) de la entrega 5.


[Link a los resultados ](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts)

Los escenarios planteados son dos, los cuales corresponden al componente Web y procesamiento Batch


| Escenario                         |  Descripción                       | Api               |
|-----------------------------------|------------------------------------|-------------------|
| Prueba Componente Web             | Api de listar tareas de un usuario | [Listar tareas del usuario](https://documenter.getpostman.com/view/10832015/2sA3Bj7DMh#544a3423-14a1-4233-927b-4a727620f30a)
| Prueba Componente batch           | Api procesar y convertir un video  | [Cargar Video](https://documenter.getpostman.com/view/10832015/2sA3Bj7DMh#0a6a36bf-3e92-4ea8-8094-6954079c810d)


Los resultados de las pruebas ejecutadas se encuentran en la carpeta [`jmeter/jmeter_scripts`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts)

El escenario de pruebas declarado por la herramienta de JMeter corresponden a:

- [`cloud_E1.jmx`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/blob/main/jmeter/jmeter_scripts/cloud_E1.jmx) - Caso de prueba del componente Web
 - [`cloud_E2.jmx`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/blob/main/jmeter/jmeter_scripts/cloud_E2.jmx) - Caso de prueba del componente batch


La ejecución de las pruebas en rampa se realizaron teniendo en cuenta los siguientes escenarios

 - Componente Web
    - 5 Repeticiones por escenario: (25 ejecuciones)
    - Escenario 1: 25 ramp up - 2000 Threads / 80  solicitudes por segundo aprox.
    - Escenario 2: 20 ramp up - 2000 Threads / 100 solicitudes por segundo aprox.
    - Escenario 3: 15 ramp up - 2000 Threads / 133 solicitudes por segundo aprox.
    - Escenario 4: 10 ramp up - 2000 Threads / 200 solicitudes por segundo aprox.
    - Escenario 5: 5  ramp up - 2000 Threads / 400 solicitudes por segundo aprox.

 - Componente Batch
    - 5 Repeticiones por escenario: (25 ejecuciones)
    - Escenario 1: xx ramp up - xx Threads / xx solicitud por segundo aprox.
    - Escenario 2: xx ramp up - xx Threads / xx solicitudes por segundo aprox.
    - Escenario 3: xx ramp up - xx Threads / xx solicitudes por segundo aprox.
    - Escenario 4: xx ramp up - xx Threads / xx solicitudes por segundo aprox.
    - Escenario 5: xx ramp up - xx Threads / xx solicitudes por segundo aprox.

## Los resultados de cada escenario genera los siguientes carpetas:

 - `result` -> Resultados CSV de la ejecución de cada solicitud / reporte de la utilización de los recursos de computo.
 - `graphs` -> Distintas gráficas generadas pe acuerdo a los resultados obtenidos de la prueba y utilización de recursos.



## Análisis de Capacidad - Pruebas realizadas con JMeter

Este documento contiene la estrategia y desarrollo de las pruebas planteadas sobre la nube de GCP.
