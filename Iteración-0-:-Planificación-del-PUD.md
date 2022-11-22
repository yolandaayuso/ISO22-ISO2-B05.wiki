### INTRODUCCIÓN

En esta sección se tratarán temas como pueden ser los casos de uso establecidos, el modelo de aplicación que seguiremos, la planificación temporal en base a los requisitos funcionales a cumplir para cada aplicación, ya que desarrollaremos más de una, como se indicará más adelante. Seguidamente, se detallará el diseño de los casos de uso mediante diagramas, y por último, se calculará el costo económico del proyecto. 
Adicionalmente, se informará de la decisión de crear 3 subgrupos, formados por 2 integrantes del equipo cada uno.
Todo lo anterior fue acordado en la segunda reunión: 
>30/10/2022.


# IMPORTANTE 
> TRAS LA **[REUNIÖN 4](https://github.com/yolandaayuso/ISO22-ISO2-B05/wiki/DIARIO-DE-GRUPO#reuni%C3%B3n-4-16112022)** APARECE UNA NUEVA [PLANIFICACIÓN](https://github.com/yolandaayuso/ISO22-ISO2-B05/wiki/PLANIFICACI%C3%93N-DEL-PUD-(nueva-versi%C3%B3n))





### EQUIPO ###
El equipo está formado por 6 personas, y aunque todos hemos adquirido a lo largo de la carrera, más o menos, las mismas competencias, decidimos especializar a cada pareja en unas disciplinas u otras, de tal forma que así también asignáramos un coste determinado a la hora trabajada según la persona.

Por tanto el equipo se subdivide en grupos 2 y así habrá dos puntos de vista diferentes a la hora de tomar visión sobre el proyecto.
Los equipos son:

1. Yolanda Ayuso y Raúl González --> Requisitos y Diseño. Con coste 30 euros/hora cada uno.
2. Enrique Albalate y Álvaro García --> Análisis y Pruebas. Con coste 35 euros/hora cada uno.
3. Laura Fernández del moral y Javier González --> Implementación. Con coste 32 euros/hora cada uno.


### TIPO DE SISTEMA
Pensamos que en base al enunciado de nuestro proyecto, lo mejor sería escoger una arquitectura cliente-servidor, ya que pensamos que tanto los clientes, como los dueños de Pilgrimfy y los de los negocios, interactuarían con sus respectivas aplicaciones generando peticiones a ser satisfechas por un servidor concreto.

### REQUISITOS

Decidimos sacar requisitos funcionales (FR) muy generales que englobaran varias funcionalidades. Según nuestro proyecto, al tener 4 programas que desarrollar, determinamos realizar algunos que afectarán a todos los programas y en cambio, otros que fueran distintivos de un programa en concreto.

Para todos los usuarios:
* FR1. Acceso a la aplicación con credenciales que los identifiquen.
* FR2. Comunicación entre usuarios.

Sólo para los peregrinos:
* FR3. Acceder a la información de utilidad de cada una de las rutas almacenadas en la aplicación.
* FR4. Proponer puntos de interés sobre rutas pre-existentes.

Sólo para los dueños de los negocios:
* FR5. Hacer ofertas a los peregrinos que consideren oportuno.

Sólo para los dueños de la Pilgrimfy:
* FR6. Acceder al número de peregrinos que han usado y usan la aplicación; y que han quedado por tanto registrados.

![Diagrama de requisitos](https://user-images.githubusercontent.com/72313586/201071817-f433720c-2911-4364-a110-ff462babd280.png)



### CASOS DE USO E ITERACIONES

Según lo decido en la segunda reunión, asignamos un caso de uso a una iteración, por mantener cierta simplicidad. Además, decidimos realizar solapamiento, ya que estimamos que así la estimación temporal de nuestro proyecto sería menor.

* CDU 1: "Realizar login": Se debe poder acceder mediante el uso de credenciales (nombre de usuario y contraseña) a una cuenta asociada dentro de la aplicación. Gracias a ella podrán disfrutarse de las posibilidades de Pilgrimfy.

* CDU 2. "Dejar comentario": Este caso de uso, trata de crear un feedback entre los distintos usuarios pertenecientes a nuestro proyecto final. Así pues, los peregrinos podrán hacer reseñas de los negocios, los dueños de los negocios, podrán responder a esas reseñas y los dueños de la aplicación controlarán que no haya comentarios ofensivos.

* CDU 3: "Acceder información rutas": Cualquier persona que esté realizando el camino de Santiago podrá tener acceso a toda la información que contengan las bases de datos de la aplicación sobre diferentes rutas que pueden tomar. Esto incluirá distancia, negocios situados de paso y cualquier otro dato relevante.

* CDU 4.  "Proponer punto de interés" : Los peregrinos podrán proponer diferentes puntos de intereses para el camino que realizarán asi como: proponer paradas con alto interés turístico o religioso, hacer recomendaciones de lugares donde encontrar recursos específicos.

* CDU 5. "Crear oferta" : Este caso de uso, propio del programa de los dueños de los negocios, puedan realizar una serie de ofertas referentes a su negocio cuando un peregrino demuestre que es usuario común de Pilgrimfy.

* CDU 6. "Comprobar número peregrinos aplicación": Este caso de uso, propio del programa de los dueños de la aplicación, podrán consultar el numero de peregrinos que usan y que han usado la aplicación.


El CDU1 tendrá prioridad 1 (es decidir, todos los casos de uso dependen de él), los CDU2,CDU3,CDU5 y CD6 tienen prioridad 2, y encontramos con prioridad 3 al CDU4 puesto que depende del CDU2.


### TABLA RESUMEN DE LOS DISTINTOS CASOS DE USO 

|**FR**|**CDU**|**ITERACIÓN**|**PRIORIDAD**|**DEFINICIÓN**|
| :-: | :-: | :-: | :-: | :-: |
|FR 1|CDU1|1|1|Realizar login|
|FR 2|CDU2|2|2|Dejar comentario|
|FR 3|CDU3|3|2|Acceder información de rutas|
|FR 4|CDU4|6|3|Proponer punto de interés|
|FR 5|CDU5|4|2|Crear oferta|
|FR 6|CDU6|5|2|Comprobar número peregrinos aplicación|



### ESTIMACIÓN DE TIEMPOS DE CADA APLICACIÓN JUNTO A SU DIAGRAMA DE CASOS DE USO



 *APLICACIÓN DE LOS PEREGRINOS*
|**REQ**|**CDU**|**DEFINICIÓN**|**PRIORIDAD**|**REQUISITOS**|**ANÁLISIS**|**DISEÑO**|**IMPLEMENTACIÓN**|**PRUEBAS**|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|FR 1|CDU1|Realizar login|1|3|5|7|10|2|
|FR 2|CDU2|Dejar comentario|2|2|4|6|14|6|
|FR 3|CDU3|Acceder información rutas|2|3|6|9|12|4|
|FR 4|CDU4|Proponer punto de interés|3|9|8|5|4|3|

![Diagrama_peregrinos](https://user-images.githubusercontent.com/72313586/201059141-2bc9b4da-5bdc-417d-a2e1-7506b1edf226.png)






*APLICACIÓN DE LOS DUEÑOS DE PILGRIMFY*


|**REQ**|**CDU**|**DEFINICIÓN**|**PRIORIDAD**|**REQUISITOS**|**ANÁLISIS**|**DISEÑO**|**IMPLEMENTACIÓN**|**PRUEBAS**|
|:-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|FR 1|CDU1|Realizar login|1|4|3|4|3|2|
|FR 2|CDU2|Dejar comentario|2|8|7|6|11|9|
|FR 6|CDU6|Comprobar número peregrinos aplicación|2|2|2|1|1|3|


![CDUs dueños aplicacion](https://user-images.githubusercontent.com/114253298/199776578-f31dd24d-06c0-418f-9632-1357f540458c.png)




*APLICACIÓN DE LOS DUEÑOS DE LOS NEGOCIOS*


|**REQ**|**CDU**|**DEFINICIÓN**|**PRIORIDAD**|**REQUISITOS**|**ANÁLISIS**|**DISEÑO**|**IMPLEMENTACIÓN**|**PRUEBAS**|
|:-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|FR 1|CDU1|Realizar login|1|2|6|6|6|3|
|FR 2|CDU2|Dejar comentario|2|5|6|7|5|4|
|FR 5|CDU5|Crear oferta|2|7|3|6|5|4|



![image](https://user-images.githubusercontent.com/114437997/201070780-d4b15d98-bf87-43c4-80d3-b0b4a4403d12.png)




*APLICACIÓN DEL SERVIDOR*


|**REQ**|**CDU**|**DEFINICIÓN**|**PRIORIDAD**|**REQUISITOS**|**ANÁLISIS**|**DISEÑO**|**IMPLEMENTACIÓN**|**PRUEBAS**|
|:-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|FR 1|CDU1|Realizar login|1|2|4|6|7|2|
|FR 2|CDU2|Dejar comentario|2|3|5|5|10|7|
|FR 3|CDU3|Acceder información rutas|2|4|6|8|13|3|
|FR 4|CDU4|Proponer punto de interés|3|9|8|5|4|3|
|FR 5|CDU5|Crear oferta|2|6|8|4|7|1|
|FR 6|CDU6|Comprobar número peregrinos aplicación|2|5|3|1|7|13|

![CDUs servidor](https://user-images.githubusercontent.com/114253298/199776607-23407262-a583-4d27-b21f-b33bd7352fb5.png)



## ESTIMACIÓN DE TIEMPOS GENERAL DEL PROYECTO

La siguiente estimación surge de la agrupación de valores provenientes de las anteriores tablas en función de cada caso de uso y para cada disciplina por la que éste es tratado:

|**REQ**|**CDU**|**DEFINICIÓN**|**PRIORIDAD**|**REQUISITOS**|**ANÁLISIS**|**DISEÑO**|**IMPLEMENTACIÓN**|**PRUEBAS**|
|:-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|FR 1|CDU1|Realizar login|1|11|18|23|26|9|
|FR 2|CDU2|Dejar comentario|2|18|22|24|40|26|
|FR 3|CDU3|Acceder información rutas|2|7|12|17|25|7|
|FR 4|CDU4|Proponer punto de interés|3|18|16|10|8|6|
|FR 5|CDU5|Crear oferta|2|13|11|10|12|5|
|FR 6|CDU6|Comprobar número peregrinos aplicación|2|7|5|2|8|16|

## COSTE GENERAL DEL PROYECTO
![Captura de pantalla_20221111_162647](https://user-images.githubusercontent.com/92792838/201371871-1c194288-d42b-455b-920b-ff64c88b9827.png)

El coste del proyecto se calcula de la siguiente forma:
El precio por hora de los requisitos y de pruebas es de 30 euros, de analisis y 
diseño es de 35 euros y de implementación es de 32 euros.
Por lo que teniendo en cuenta lo anterior sera un total de 13963 euros a lo que se le 
añadiría un gasto adicional de 400 euros haciendo que el total sea de 14363 euros.

# CONCLUSIONES 
### TIEMPO DEL PROYECTO
La iteración 0 comenzó el día 1/11/2022 y se finalizó el 5/11/2022. 
Se decidió que empezaría  a desarrolarse el dia 7 de Noviembre de 2022 y tendría fin el 15 de Diciembre
Según la planificación temporal estimada del proyecto, y atendiendo a nuestros supuestos, tendría una duración total de 225 horas.
Como se decidió solapar iteraciones, si detallamos las horas que trabaja cada equipo, quedan definidas tal que:
 * Equipo 1--> 160 horas.
 * Equipo 2--> 143 horas.
 * Equipo 3--> 119 horas.

### COSTE DEL PROYECTO 
El presupuesto total es 


