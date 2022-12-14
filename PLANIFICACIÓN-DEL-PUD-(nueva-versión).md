### INTRODUCCIÓN
Tras la **[REUNIÓN 4](https://github.com/yolandaayuso/ISO22-ISO2-B05/wiki/DIARIO-DE-GRUPO#reuni%C3%B3n-4-16112022)**, se decidió por simplicidad, reducir el número de aplicaciones a desarrollar, a un total de 2. 
Consideramos que las más importantes son la aplicación de los peregrinos y la aplicación del servidor.
Esta decisión se tomó tras negociar con el cliente **Ismael Caballero**.
Ocasionó, que surgiera una nueva planificación, junto a cambios en los casos de uso. Además, generará un coste diferente, ocasionado por la reducción de la planificación temporal.
Todo ello queda detallado a continuación.


### REQUISITOS

* FR1. Acceso a la aplicación con credenciales que los identifiquen.
* FR2. Comunicación entre usuarios.
* FR3. Acceder a la información de utilidad de cada una de las rutas almacenadas en la aplicación.
* FR4. Proponer puntos de interés sobre rutas pre-existentes.
* FR5. Acceder a las ofertas disponibles a través de la aplicación.
* FR6. Aceptar y reservar las ofertas disponibles.

![DiagramaRequisitos](https://user-images.githubusercontent.com/72313586/203281918-b0b5d0a0-3771-42e8-863c-f49554130cd6.png)


### CASOS DE USO E ITERACIONES

Según lo decido en la segunda reunión, asignamos un caso de uso a una iteración, por mantener cierta simplicidad. Además, decidimos realizar solapamiento, ya que estimamos que así la estimación temporal de nuestro proyecto sería menor.

* CDU 1: "Realizar login": Se debe poder acceder mediante el uso de credenciales (nombre de usuario y contraseña) a una cuenta asociada dentro de la aplicación. Gracias a ella podrán disfrutarse de las posibilidades de Pilgrimfy.

* CDU 2. "Dejar comentario": Este caso de uso, trata de crear un feedback entre los distintos usuarios pertenecientes a la aplicación. Todo peregrino será capaz de publicar ciertos mensajes de texto para que éstos queden asociados a su perfil de forma pública.

* CDU 3: "Acceder información rutas": Cualquier persona que esté realizando el camino de Santiago podrá tener acceso a toda la información que contengan las bases de datos de la aplicación sobre diferentes rutas que pueden tomar. Esto incluirá duración, longitud, nivel de dificultad, situación geográfica o puntos de interés, entre otras.

* CDU 4.  "Proponer punto de interés" : Los peregrinos tendrán la opción de solicitar el registro de ciertos lugares que consideren enriquecedores del camino que están realizando, tanto por su alta importancia histórica o belleza. Hacer recomendaciones de lugares donde encontrar sitios únicos y  adjuntar imágenes de ellos quedará convertido en realidad en la aplicación.

* CDU 5.  "Acceder a ofertas" : Los peregrinos que utilicen la aplicación podrán visualizar las ofertas disponibles que les hayan propuesto los dueños de los negocios; así como obtener su información (qué se ofrece, cantidad de la misma, local asociado a ella, ...).

* CDU 6.  "Reservar oferta" : Cualquier peregrino tendrá la posibilidad de aceptar las propuestas que consideren convenientes de entre las que recibió su usuario. Para ello, además deberán elegir el horario de asistencia disponible que sea de su agrado.

### DIAGRAMAS DE CASO DE USO 

![DiagramaCDUPeregrino](https://user-images.githubusercontent.com/72313586/203282162-4d2485af-7a49-4cb1-844f-a49c6c3dc989.png)

![DiagramaCDUServidor](https://user-images.githubusercontent.com/72313586/203282230-7c7e72d6-44dc-4592-8794-19945a8c394e.png)


### TABLA RESUMEN DE LOS DISTINTOS CASOS DE USO 

|**FR**|**CDU**|**ITERACIÓN**|**PRIORIDAD**|**DEFINICIÓN**|
| :-: | :-: | :-: | :-: | :-: |
|FR 1|CDU1|1|1|Realizar login|
|FR 2|CDU2|2|2|Dejar comentario|
|FR 3|CDU3|3|2|Acceder información de rutas|
|FR 4|CDU4|5|3|Proponer punto de interés|
|FR 5|CDU5|4|2|Acceder a ofertas|
|FR 6|CDU6|6|3|Reservar oferta|

**No habrá solapamiento entre iteraciones**
- El CDU1 tendrá prioridad 1 (es decir, todos los casos de uso dependen de él, es la línea base de nuestro programa).
- Los CDU2,CDU3,CDU5 tienen prioridad 2.
- Encontramos con prioridad 3 al CDU4 puesto que depende del CDU3(ya que para proponer un punto de interés, primero debes acceder a la información de 
  las rutasa) y al CDU 6, ya que depende del CDU5(puesto que para reservar una oferta, antes debe haber accedido a ellas).


### ESTIMACIÓN DE TIEMPOS DE CADA APLICACIÓN 
 - APLICACIÓN DE LOS PEREGRINOS

|**REQ**|**CDU**|**DEFINICIÓN**|**PRIORIDAD**|**REQUISITOS**|**ANÁLISIS**|**DISEÑO**|**IMPLEMENTACIÓN**|**PRUEBAS**|
|:-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|FR 1|CDU1|Realizar login|1|1|2|3|2|1|
|FR 2|CDU2|Dejar comentario|2|1|2|3|2|1|
|FR 3|CDU3|Acceder información rutas|2|2|1|2|3|1|
|FR 4|CDU4|Proponer punto de interés|3|1|1|3|2|1|
|FR 5|CDU5|Acceder a ofertas|2|1|2|2|3|1|
|FR 6|CDU6|Reservar oferta|3|1|1|1|3|1|


- APLICACIÓN DEL SERVIDOR

|**REQ**|**CDU**|**DEFINICIÓN**|**PRIORIDAD**|**REQUISITOS**|**ANÁLISIS**|**DISEÑO**|**IMPLEMENTACIÓN**|**PRUEBAS**|
|:-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|FR 1|CDU1|Realizar login|1|1|2|3|2|1|
|FR 2|CDU2|Dejar comentario|2|1|2|3|2|1|
|FR 3|CDU3|Acceder información rutas|2|2|1|2|3|1|
|FR 4|CDU4|Proponer punto de interés|3|1|1|1|3|1|
|FR 5|CDU5|Acceder a ofertas|2|1|2|2|3|1|
|FR 6|CDU6|Reservar oferta|3|1|1|3|2|1|



La siguiente estimación surge de la agrupación de valores provenientes de las anteriores tablas en función de cada caso de uso y para cada disciplina por la que éste es tratado:

|**REQ**|**CDU**|**DEFINICIÓN**|**PRIORIDAD**|**REQUISITOS**|**ANÁLISIS**|**DISEÑO**|**IMPLEMENTACIÓN**|**PRUEBAS**|
|:-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|FR 1|CDU1|Realizar login|1|2|4|6|4|2|
|FR 2|CDU2|Dejar comentario|2|2|4|6|4|2|
|FR 3|CDU3|Acceder información rutas|2|4|2|4|6|2|
|FR 4|CDU4|Proponer punto de interés|3|2|2|4|5|2|
|FR 5|CDU5|Acceder a ofertas|2|2|4|4|6|2|
|FR 6|CDU6|Reservar oferta|3|2|2|4|5|2|



### COSTE DEL PROYECTO
Tras la planificación temporal nueva realizada, obtenemos el siguiente coste para cada equipo:

![image](https://user-images.githubusercontent.com/114437997/205634852-4fd76c89-bf06-4fb6-8f94-30d2a26ebdb6.png)

A ello debemos sumarle el coste de la iteración 0 es de 1000 € , y el coste de la iteración final,que es de 2000 €.

En esta nueva planificación, omitiremos el coste adiccional que planteamos en la planificación inicial, ya que tras tener una visión general del proyecto, consideramos que no sería necesario.

Por tanto, el cálculo total del proyecto, queda:

Costo: 
![image](https://user-images.githubusercontent.com/114437997/205637398-1c2528a9-8188-4bb8-b43f-4afe87fb07be.png)

Por tanto, concluimos que el coste del proyecto final será de 6.270 euros


### CALENDARIO PLANIFICACIÓN 
![image](https://user-images.githubusercontent.com/114437997/207011014-bbcd3ea5-7a2d-4a48-b855-a88cee08cc76.png)
![image](https://user-images.githubusercontent.com/114437997/207011069-5102820f-164c-42e5-b5f4-bfb683492097.png)


### CONCLUSIONES 

- TIEMPO DEL PROYECTO

En esta nueva planificación, comenzamos nuestras iteraciones el día 22 de noviembre de 2022, iniciándo con la It 1.
Según lo estimado, y considerando que no hay ningún imprevisto, acabaríamos las iteraciones el día 8 de diciembre de 2022.
Según la planificación temporal estimada del proyecto, y atendiendo a nuestros supuestos, tendría una duración total de 102 horas. Podemos observar, que en esta nueva consideración, se han reducido las horas de trabajo en el proyecto, esto se debe a 2 factores:
>La reducción del poryecto a 2 aplicaciones sólamente (en la inicial, desarrollábamos 4 aplicaciones).

>La  formación por parte de todos los integrantes del grupo en las distintas fases del PUD, durante los días que el proyecto ha estado parado debido a los distintos cambios en la orientación de desarrollo del proyecto.

Además, en esta nueva planificación, hemos decidido no solapar iteraciones.
Las horas de trabajo de cada equipo, quedarían distribuidas de la siguiente manera:

  _ - EQUIPO 1: 42 horas_
   _- EQUIPO 2: 30 horas_
   _- EQUIPO 3: 30 horas_

- COSTE DEL PROYECTO 

El presupuesto total es de 6.270 euros.
Se ha reducido notablemente el coste respecto a la planificación anterior.
