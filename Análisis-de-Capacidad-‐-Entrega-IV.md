## Resultados detallados de las pruebas

En la siguiente link, encontrará la carpeta y subcarpetas correspondientes a los resultados obtenidos de cada iteración de pruebas realizadas de acuerdo a los escenarios planteados (5 iteraciones por escenario) de la entrega 4

[Link a los resultados ](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts)

Los escenarios planteados son dos, los cuales corresponden al componente Web y procesamiento Batch


| Escenario                         |  Descripción                       | Api               |
|-----------------------------------|------------------------------------|-------------------|
| Prueba Componente Web             | Api de listar tareas de un usuario | [Listar tareas del usuario](https://documenter.getpostman.com/view/10832015/2sA3Bj7DMh#544a3423-14a1-4233-927b-4a727620f30a)
| Prueba Componente batch           | Api procesar y convertir un video  | [Cargar Video](https://documenter.getpostman.com/view/10832015/2sA3Bj7DMh#0a6a36bf-3e92-4ea8-8094-6954079c810d)


Los resultados de las pruebas ejecutadas se encuentran en la carpeta [`jmeter/jmeter_scripts`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts)

El escenario de pruebas declarado por la herramienta de JMeter corresponden a:

 > Se añade el servicio de Pub/sub para poder realizar una mejor comunicación entre las capas, además de agregar una capa de reintentos para los mensajes mal procesados

 > Se hace una actualización de los escenarios de prueba y el monitoreo de utilización ahora se realiza sobre los agentes desplegados y se supervisan por medio del servicio de monitoreo de métricas de Gcloud.


- [`cloud_E1.jmx`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/blob/main/jmeter/jmeter_scripts/cloud_E1.jmx) - Caso de prueba del componente Web
 - [`cloud_E2.jmx`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/blob/main/jmeter/jmeter_scripts/cloud_E2.jmx) - Caso de prueba del componente batch


La ejecución de las pruebas en rampa se realizaron teniendo en cuenta los siguientes escenarios

 - Componente Web
    - 5 Repeticiones por escenario: (25 ejecuciones)
    - Escenario 1: 25 ramp up - 1500 Threads / 60 solicitudes por segundo aprox.
    - Escenario 2: 20 ramp up - 1500 Threads / 45 solicitudes por segundo aprox.
    - Escenario 3: 15 ramp up - 1500 Threads / 100 solicitudes por segundo aprox.
    - Escenario 4: 10 ramp up - 1500 Threads / 150 solicitudes por segundo aprox.
    - Escenario 5: 5  ramp up - 1500 Threads / 300 solicitudes por segundo aprox.

 - Componente Batch
    - 5 Repeticiones por escenario: (25 ejecuciones)
    - Escenario 1: 25 ramp up - 50 Threads / 2 solicitud por segundo aprox.
    - Escenario 2: 20 ramp up - 50 Threads / 2.5 solicitudes por segundo aprox.
    - Escenario 3: 15 ramp up - 50 Threads / 3.3 solicitudes por segundo aprox.
    - Escenario 4: 10 ramp up - 50 Threads / 5 solicitudes por segundo aprox.
    - Escenario 5: 5  ramp up - 50 Threads / 10 solicitudes por segundo aprox.

## Los resultados de cada escenario genera los siguientes carpetas:

 - `result` -> Resultados CSV de la ejecución de cada solicitud / reporte de la utilización de los recursos de computo.
 - `graphs` -> Distintas gráficas generadas pe acuerdo a los resultados obtenidos de la prueba y utilización de recursos.


### Resultados obtenidos:

La siguiente tabla genera el link de los resultados obtenidos de acuerdo a la prueba realizada

 - Capa web

| Escenario                         | Componente                        | Iteración                         | Resultados                        |
|-----------------------------------|-----------------------------------|-----------------------------------|-----------------------------------|                            
| Escenario_1_T1500_25             | Web                                   | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r1/iteration_1_threads_1500_rampup_25/results/results.csv)
| Escenario_1_T1500_R20              | Web                                   | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r1/iteration_2_threads_1500_rampup_20/results/results.csv)
| Escenario_1_T1500_R15              | Web                                   | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r1/iteration_3_threads_1500_rampup_15/results/results.csv)
| Escenario_1_T1500_R10              | Web                                   | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r1/iteration_4_threads_1500_rampup_10/results/results.csv)
| Escenario_1_T1500_R5              | Web                                   | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r1/iteration_5_threads_1500_rampup_5/results/results.csv)                    
| Escenario_1_T1500_R25              | Web                                   | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r2/iteration_1_threads_1500_rampup_25/results/results.csv)
| Escenario_1_T1500_R20              | Web                                   | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r2/iteration_2_threads_1500_rampup_20/results/results.csv)
| Escenario_1_T1500_R15              | Web                                   | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r2/iteration_3_threads_1500_rampup_15/results/results.csv)
| Escenario_1_T1500_R10              | Web                                   | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r2/iteration_4_threads_1500_rampup_10/results/results.csv)
| Escenario_1_T1500_R5              | Web                                   | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r2/iteration_5_threads_1500_rampup_5/results/results.csv)                 
| Escenario_1_T1500_R25              | Web                                   | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r3/iteration_1_threads_1500_rampup_25/results/results.csv)
| Escenario_1_T1500_R20              | Web                                   | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r3/iteration_2_threads_1500_rampup_20/results/results.csv)
| Escenario_1_T1500_R15              | Web                                   | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r3/iteration_3_threads_1500_rampup_15/results/results.csv)
| Escenario_1_T1500_R10              | Web                                   | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r3/iteration_4_threads_1500_rampup_10/results/results.csv)
| Escenario_1_T1500_R5              | Web                                   | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r3/iteration_5_threads_1500_rampup_5/results/results.csv)                 
| Escenario_1_T1500_R25              | Web                                   | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r4/iteration_1_threads_1500_rampup_25/results/results.csv)
| Escenario_1_T1500_R20              | Web                                   | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r4/iteration_2_threads_1500_rampup_20/results/results.csv)
| Escenario_1_T1500_R15              | Web                                   | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r4/iteration_3_threads_1500_rampup_15/results/results.csv)
| Escenario_1_T1500_R10              | Web                                   | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r4/iteration_4_threads_1500_rampup_10/results/results.csv)
| Escenario_1_T1500_R5              | Web                                   | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r4/iteration_5_threads_1500_rampup_5/results/results.csv)          
| Escenario_1_T1500_R25              | Web                                   | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r5/iteration_1_threads_1500_rampup_25/results/results.csv)
| Escenario_1_T1500_R20              | Web                                   | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r5/iteration_2_threads_1500_rampup_20/results/results.csv)
| Escenario_1_T1500_R15              | Web                                   | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r5/iteration_3_threads_1500_rampup_15/results/results.csv)
| Escenario_1_T1500_R10              | Web                                   | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r5/iteration_4_threads_1500_rampup_10/results/results.csv)
| Escenario_1_T1500_R5              | Web                                   | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r5/iteration_5_threads_1500_rampup_5/results/results.csv)
 


 - Capa Batch

| Escenario                         | Componente                        | Iteración                         | Resultados                        |
|-----------------------------------|-----------------------------------|-----------------------------------|-----------------------------------|                           
| Escenario_2_T25_R25              | Bath                              | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r1/iteration_1_threads_50_rampup_25/results/results.csv)
| Escenario_2_T25_R20              | Bath                              | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r1/iteration_2_threads_50_rampup_20/results/results.csv)
| Escenario_2_T25_R15              | Bath                              | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r1/iteration_3_threads_50_rampup_15/results/results.csv)
| Escenario_2_T25_R10              | Bath                              | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r1/iteration_4_threads_50_rampup_10/results/results.csv)
| Escenario_2_T25_R5               | Bath                              | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r1/iteration_5_threads_50_rampup_5/results/results.csv)                    
| Escenario_2_T25_R25               | Bath                              | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r2/iteration_1_threads_50_rampup_25/results/results.csv)
| Escenario_2_T25_R20              | Bath                              | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r2/iteration_2_threads_50_rampup_20/results/results.csv)
| Escenario_2_T25_R15              | Bath                              | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r2/iteration_3_threads_50_rampup_15/results/results.csv)
| Escenario_2_T25_R10              | Bath                              | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r2/iteration_4_threads_50_rampup_10/results/results.csv)
| Escenario_2_T25_R5              | Bath                              | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r2/iteration_5_threads_50_rampup_5/results/results.csv)                 
| Escenario_2_T25_R25              | Bath                              | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r3/iteration_1_threads_50_rampup_25/results/results.csv)
| Escenario_2_T25_R20              | Bath                              | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r3/iteration_2_threads_50_rampup_20/results/results.csv)
| Escenario_2_T25_R15              | Bath                              | 3                             | [`Resultado`](https://github.com/MISW-204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r3/iteration_3_threads_50_rampup_15/results/results.csv)
| Escenario_2_T25_R10              | Bath                              | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r3/iteration_4_threads_50_rampup_10/results/results.csv)
| Escenario_2_T25_R5               | Bath                              | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r3/iteration_5_threads_50_rampup_5/results/results.csv)                 
| Escenario_2_T25_R25              | Bath                              | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r4/iteration_1_threads_50_rampup_25/results/results.csv)
| Escenario_2_T25_R20              | Bath                              | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r4/iteration_2_threads_50_rampup_20/results/results.csv)
| Escenario_2_T25_R15              | Bath                              | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r4/iteration_3_threads_50_rampup_15/results/results.csv)
| Escenario_2_T25_R10              | Bath                              | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r4/iteration_4_threads_50_rampup_10/results/results.csv)
| Escenario_2_T25_R5              | Bath                              | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r4/iteration_5_threads_50_rampup_5/results/results.csv)          
| Escenario_2_T25_R25              | Bath                              | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r5/iteration_1_threads_50_rampup_25/results/results.csv)
| Escenario_2_T25_R20              | Bath                              | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r5/iteration_2_threads_50_rampup_20/results/results.csv)
| Escenario_2_T25_R15              | Bath                              | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r5/iteration_3_threads_50_rampup_15/results/results.csv)
| Escenario_2_T25_R10             | Bath                              | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r5/iteration_4_threads_50_rampup_10/results/results.csv)
| Escenario_2_T25_R5              | Bath                              | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r5/iteration_5_threads_50_rampup_5/results/results.csv)

                   
 

## Análisis de Capacidad - Pruebas realizadas con JMeter

Este documento contiene la estrategia y desarrollo de las pruebas planteadas sobre la nube de GCP.

[E4-Análisis de capacidad.pdf](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/files/15288839/E4-Analisis.de.capacidad.pdf)
