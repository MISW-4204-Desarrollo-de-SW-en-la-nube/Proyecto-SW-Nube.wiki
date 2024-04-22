## Resultados detallados de las pruebas

En la siguiente link, encontrará la carpeta y subcarpetas correspondientes a los resultados obtenidos de cada iteración de pruebas realizadas de acuerdo a los escenarios planteados (5 iteraciones por escenario)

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
    - 5 Repeticiones por escenario: (25 en ejecuciones)
    - Escenario 1: 18 ramp up - 500 Threads / 27 solicitudes por segundo aprox.
    - Escenario 2: 16 ramp up - 500 Threads / 31 solicitudes por segundo aprox.
    - Escenario 3: 14 ramp up - 500 Threads / 35 solicitudes por segundo aprox.
    - Escenario 4: 12 ramp up - 500 Threads / 41 solicitudes por segundo aprox.
    - Escenario 5: 10 ramp up - 500 Threads / 50 solicitudes por segundo aprox.

 - Componente Batch
    - 5 Repeticiones por escenario: (25 en ejecuciones)
    - Escenario 1: 20 ramp up - 20 Threads / 1 solicitud por segundo aprox.
    - Escenario 2: 16 ramp up - 20 Threads / 2 solicitudes por segundo aprox.
    - Escenario 3: 12 ramp up - 20 Threads / 3 solicitudes por segundo aprox.
    - Escenario 4: 8 ramp up - 20 Threads /  3 solicitudes por segundo aprox.
    - Escenario 5: 4 ramp up - 20 Threads / 5 solicitudes por segundo aprox.

## Los resultados de cada escenario genera los siguientes carpetas:

 - `result` -> Resultados csv de la ejecución de cada solicitud / reporte de la utilización de los recursos de computo.
 - `report` -> Documento HTML con todos los datos consolidados del escenario ejecutado.
 - `graphs` -> Distintas gráficas generadas pde acuerdo a los resultados obtenidos de la prueba y utilización de recursos.


### Resultados obtenidos:

La siguiente tabla genera el link de los resultados obtenidos de acuerdo a la prueba realizada

 - Capa web

| Escenario                         | Componente                        | Iteración                         | Resultados                        |
|-----------------------------------|-----------------------------------|-----------------------------------|-----------------------------------|                            
| Escenario_1_T500_18             | Web                                   | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r1/iteration_1_threads_500_rampup_18/results/results.csv)
| Escenario_1_T500_R16              | Web                                   | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r1/iteration_2_threads_500_rampup_16/results/results.csv)
| Escenario_1_T500_R14              | Web                                   | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r1/iteration_3_threads_500_rampup_14/results/results.csv)
| Escenario_1_T500_R12              | Web                                   | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r1/iteration_4_threads_500_rampup_12/results/results.csv)
| Escenario_1_T500_R10              | Web                                   | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r1/iteration_5_threads_500_rampup_10/results/results.csv)                    
| Escenario_1_T500_R18              | Web                                   | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r2/iteration_1_threads_500_rampup_18/results/results.csv)
| Escenario_1_T500_R16              | Web                                   | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r2/iteration_2_threads_500_rampup_16/results/results.csv)
| Escenario_1_T500_R14              | Web                                   | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r2/iteration_3_threads_500_rampup_14/results/results.csv)
| Escenario_1_T500_R12              | Web                                   | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r2/iteration_4_threads_500_rampup_12/results/results.csv)
| Escenario_1_T500_R10              | Web                                   | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r2/iteration_5_threads_500_rampup_10/results/results.csv)                 
| Escenario_1_T500_R18              | Web                                   | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r3/iteration_1_threads_500_rampup_18/results/results.csv)
| Escenario_1_T500_R16              | Web                                   | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r3/iteration_2_threads_500_rampup_16/results/results.csv)
| Escenario_1_T500_R14              | Web                                   | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r3/iteration_3_threads_500_rampup_14/results/results.csv)
| Escenario_1_T500_R12              | Web                                   | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r3/iteration_4_threads_500_rampup_12/results/results.csv)
| Escenario_1_T500_R10              | Web                                   | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r3/iteration_5_threads_500_rampup_10/results/results.csv)                 
| Escenario_1_T500_R18              | Web                                   | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r4/iteration_1_threads_500_rampup_18/results/results.csv)
| Escenario_1_T500_R16              | Web                                   | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r4/iteration_2_threads_500_rampup_16/results/results.csv)
| Escenario_1_T500_R14              | Web                                   | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r4/iteration_3_threads_500_rampup_14/results/results.csv)
| Escenario_1_T500_R12              | Web                                   | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r4/iteration_4_threads_500_rampup_12/results/results.csv)
| Escenario_1_T500_R10              | Web                                   | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r4/iteration_5_threads_500_rampup_10/results/results.csv)          
| Escenario_1_T500_R18              | Web                                   | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r5/iteration_1_threads_500_rampup_18/results/results.csv)
| Escenario_1_T500_R16              | Web                                   | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r5/iteration_2_threads_500_rampup_16/results/results.csv)
| Escenario_1_T500_R14              | Web                                   | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r5/iteration_3_threads_500_rampup_14/results/results.csv)
| Escenario_1_T500_R12              | Web                                   | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r5/iteration_4_threads_500_rampup_12/results/results.csv)
| Escenario_1_T500_R10              | Web                                   | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_1_r5/iteration_5_threads_500_rampup_10/results/results.csv)
 

 - Capa Batch

| Escenario                         | Componente                        | Iteración                         | Resultados                        |
|-----------------------------------|-----------------------------------|-----------------------------------|-----------------------------------|                            
| Escenario_2_T20_R20              | Bath                              | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r1/iteration_1_threads_20_rampup_20/results/results.csv)
| Escenario_2_T20_R16              | Bath                              | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r1/iteration_2_threads_20_rampup_16/results/results.csv)
| Escenario_2_T20_R12              | Bath                              | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r1/iteration_3_threads_20_rampup_12/results/results.csv)
| Escenario_2_T20_R8              | Bath                              | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r1/iteration_4_threads_20_rampup_8/results/results.csv)
| Escenario_2_T20_R4               | Bath                              | 1                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r1/iteration_5_threads_20_rampup_4/results/results.csv)                    
| Escenario_2_T20_R20               | Bath                              | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r2/iteration_1_threads_20_rampup_20/results/results.csv)
| Escenario_2_T20_R16              | Bath                              | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r2/iteration_2_threads_20_rampup_16/results/results.csv)
| Escenario_2_T20_R12              | Bath                              | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r2/iteration_3_threads_20_rampup_12/results/results.csv)
| Escenario_2_T20_R8              | Bath                              | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r2/iteration_4_threads_20_rampup_8/results/results.csv)
| Escenario_2_T20_R4              | Bath                              | 2                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r2/iteration_5_threads_20_rampup_4/results/results.csv)                 
| Escenario_2_T20_R20              | Bath                              | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r3/iteration_1_threads_20_rampup_20/results/results.csv)
| Escenario_2_T20_R16              | Bath                              | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r3/iteration_2_threads_20_rampup_16/results/results.csv)
| Escenario_2_T20_R12              | Bath                              | 3                             | [`Resultado`](https://github.com/MISW-204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r3/iteration_3_threads_20_rampup_12/results/results.csv)
| Escenario_2_T20_R8              | Bath                              | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r3/iteration_4_threads_20_rampup_8/results/results.csv)
| Escenario_2_T20_R4               | Bath                              | 3                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r3/iteration_5_threads_20_rampup_4/results/results.csv)                 
| Escenario_2_T20_R20              | Bath                              | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r4/iteration_1_threads_20_rampup_20/results/results.csv)
| Escenario_2_T20_R16              | Bath                              | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r4/iteration_2_threads_20_rampup_16/results/results.csv)
| Escenario_2_T20_R12              | Bath                              | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r4/iteration_3_threads_20_rampup_12/results/results.csv)
| Escenario_2_T20_R8              | Bath                              | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r4/iteration_4_threads_20_rampup_8/results/results.csv)
| Escenario_2_T20_R4              | Bath                              | 4                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r4/iteration_5_threads_20_rampup_4/results/results.csv)          
| Escenario_2_T20_R20              | Bath                              | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r5/iteration_1_threads_20_rampup_20/results/results.csv)
| Escenario_2_T20_R16              | Bath                              | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r5/iteration_2_threads_20_rampup_16/results/results.csv)
| Escenario_2_T20_R12              | Bath                              | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r5/iteration_3_threads_20_rampup_12/results/results.csv)
| Escenario_2_T20_R8              | Bath                              | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r5/iteration_4_threads_20_rampup_8/results/results.csv)
| Escenario_2_T20_R4              | Bath                              | 5                             | [`Resultado`](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/tree/main/jmeter/jmeter_scripts/scenario_2_r5/iteration_5_threads_20_rampup_4/results/results.csv)
## Video explicativo de la 
[Video explicativo pruebas jMeter](https://www.youtube.com/watch?v=fYdrkSe0guU)
 

>  [![](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/assets/142164473/031a7dda-0f72-41c2-ba57-56c063437b27)](https://www.youtube.com/watch?v=fYdrkSe0guU)


## Análisis de Capacidad - Pruebas realizadas con JMeter

Este documento contiene la estrategia y desarrollo de las pruebas planteadas sobre la nube de GCP.

[E2-Análisis de capacidad.pdf](https://github.com/MISW-4204-Desarrollo-de-SW-en-la-nube/Proyecto-SW-Nube/files/15055135/E2-Analisis.de.capacidad.1.pdf)

