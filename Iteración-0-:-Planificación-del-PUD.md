### INTRODUCCIÓN
Primeramente, se informa de los equipos, ya que hemos deicido asignar roles diferentes haciendose así 3 subgrupos, formados por 2 integrantes del grupo, cada uno.
En esta sección se trata los casos de uso establecidos, el modelo de aplicación que seguiremos.Además, se estima la planificación temporal en base a los casos de uso de cada aplicación, ya que desarrollaremos 4. Seguidamente, se detallará el diseño de los casos de uso mediante diagramas, y por último, se calcula el costo del proyecto.
Todo ello se ha acordado en la segunda reunión: 
>30/10/2022.



### EQUIPO ###
El equipo está formado por 6 personas, y auqnue todas hemos adquirido a lo largo de la carrera, más o menos, las mismas competencias, decidimos ponernos en el papel de roles concretos en las diferentes disciplinas de un ciclo, ya que así también estimariamos coste de personal en base a su rol.

Por tanto el equipo se subdivide en grupos 2 y así habrá dos puntos de vista diferentes a la hora de tomar visión sobre el proyecto.
Los equipos son:

1. Yolanda Ayuso y Raúl González --> Requisitos y testing. Con coste 30 euros/hora cada uno.
2. Enrique Albalate y Álvaro García --> Análisis y diseño. Con coste 35 euros/hora cada uno.
3. Laura Fernandez del moral y Javier González --> Implementación. Con coste 32 euros/hora cada uno.


### TIPO DE SISTEMA
Decidimos que en base al enunciado de nuestro proyecto, lo mejor sería escoger una arquitectura cliente-servidor, ya que pensamos que los clientes de la aplicación, que en nuestro caso, serían 3 (peregrinos, dueños de restaurantes, y usuarios de la aplicación), solicitarían informacion sobre los temas que traten nuestro proyecto a un servidor concreto.

### REQUISITOS

Decidimos sacar requisitos funcionales (FR) muy generales que englobaran varias funcionalidades. Según nuestro proyecto, al tener 4 programas que desarrollar, determinamos realizar algunos que afectarán a todos los programas y en cambio, otros que fueran distintivos de un programa en concreto.

Para todos los usuarios:
* FR1. Acceso a la aplicación con credenciales que los identifiquen.

Peregrinos, dueños de los negocios y dueños de la aplicación:
* FR2. Comunicación entre usuarios.

Sólo para los peregrinos:
* FR3. Proponer puntos de interés sobre rutas pre-existentes.
* FR4. Acceder a la información de utilidad de cada una de las rutas almacenadas en la aplicación.

Sólo para los dueños de los negocios:
* FR5. Hacer ofertas a los peregrinos que consideren oportuno.

Sólo para los dueños de la aplicación:
* FR6. Acceder al número de peregrinos que han usado y usan la aplicación; y que han quedado por tanto registrados.


### CASOS DE USO E ITERACIONES

Según lo decido en la segunda reunión, asignamos un caso de uso a una iteración, por mantener cierta simplicidad. Además, decidimos realizar solapamiento, ya que estimamos que así la estimación temporal de nuestro proyecto sería menor.

* CDU 1: "Realizar login": Se debe poder acceder mediante el uso de credenciales (nombre de usuario y contraseña) a una cuenta asociada dentro de la aplicación. Gracias a ella podrán disfrutarse de las posibilidades de Pilgrimfy.

* CDU 2: "Acceder información rutas": Cualquier persona que esté realizando el camino de Santiago podrá tener acceso a toda la información que contengan las bases de datos de la aplicación sobre diferentes rutas que pueden tomar. Esto incluirá distancia, negocios situados de paso y cualquier otro dato relevante.

* CDU 3. "Dejar comentario": Este caso de uso, trata de crear un feedback entre los distintos usuarios pertenecientes a nuestro proyecto final. Así pues, los peregrinos podrán hacer reseñas de los negocios, los dueños de los negocios, podrán responder a esas reseñas y los dueños de la aplicación controlarán que no haya comentarios ofensivos.

* CDU 4. "Crear oferta" : Este caso de uso, propio del programa de los dueños de los negocios, puedan realizar una serie de ofertas referentes a su negocio cuando un peregrino demuestre que es usuario común de Pilgrimfy.

* CDU 5. "Comprobar número peregrinos aplicación":

* CDU 6.  "Proponer punto de interés" :

El CDU1 tendrá prioridad 1 (es decidir, todos los casos de uso dependen de él), los CDU2,CDU3,CDU5 tienen prioridad 2, y encontramos con prioridad 3 al CDU6 ya que depende del CDU2 y  el CDU4 depende del CDU3 

TABLA RESUMEN DE LOS DISTINTOS CASOS DE USO :

|**FR**|**CDU**|**ITERACIÓN**|**PRIORIDAD**|**DEFINICIÓN**|
| :-: | :-: | :-: | :-: | :-: |
|FR 1|CDU1|1|1|Realizar login|
|FR 2|CDU2|2|2|Acceder información de rutas|
|FR 3|CDU3|3|2|Dejar comentario|
|FR 4|CDU4|4|2|Crear oferta|
|FR 5|CDU5|5|2|Comprobar número peregrinos aplicación|
|FR 6|CDU6|6|3|Proponer punto de interés|


### DIAGRAMA DE CASOS DE USO 

### ESTIMACIÓN DE TIEMPOS DEL PROGRAMA DE LOS PEREGRINOS

 
|**REQ**|**CDU**|**DEFINICIÓN**|**PRIORIDAD**|**REQUISITOS**|**ANÁLISIS**|**DISEÑO**|**IMPLEMENTACIÓN**|**PRUEBAS**|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|FR 1|CDU1|Realizar login|1|3|5|7|10|2|
|FR 2|CDU2|Acceder información rutas|2|3|6|9|12|4|
|FR 3|CDU3|Dejar comentario|2|2|4|6|14|6|
|FR 6|CDU6|Proponer punto de interés|3|9|8|5|4|3|

![Diagrama_peregrinos](https://user-images.githubusercontent.com/72313586/199819493-452550b4-3f51-4bf4-9ed0-aabfba555b76.png)



### ESTIMACIÓN DE TIEMPOS DEL PROGRAMA DE LOS DUEÑOS DE LA APLICACIÓN


|**REQ**|**CDU**|**DEFINICIÓN**|**PRIORIDAD**|**REQUISITOS**|**ANÁLISIS**|**DISEÑO**|**IMPLEMENTACIÓN**|**PRUEBAS**|
|:-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|FR 1|CDU1|Realizar login|1|4|3|4|3|2|
|FR 3|CDU3|Dejar comentario|2|8|7|6|11|9|
|FR 5|CDU5|Comprobar número peregrinos aplicación|2|2|2|1|1|3|


![CDUs dueños aplicacion](https://user-images.githubusercontent.com/114253298/199776578-f31dd24d-06c0-418f-9632-1357f540458c.png)



### ESTIMACIÓN DE TIEMPOS DEL PROGRAMA DEL SERVIDOR


|**REQ**|**CDU**|**DEFINICIÓN**|**PRIORIDAD**|**REQUISITOS**|**ANÁLISIS**|**DISEÑO**|**IMPLEMENTACIÓN**|**PRUEBAS**|
|:-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|FR 1|CDU1|Realizar login|1|2|4|6|7|2|
|FR 2|CDU2|Acceder información rutas|2|4|6|8|13|3|
|FR 3|CDU3|Dejar comentario|2|3|5|5|10|7|
|FR 4|CDU4|Crear oferta|2|6|8|4|7|1|
|FR 5|CDU5|Comprobar número peregrinos aplicación|2|5|3|1|7|13|
|FR 6|CDU6|Proponer punto de interés|3|9|8|5|4|3|

![CDUs servidor](https://user-images.githubusercontent.com/114253298/199776607-23407262-a583-4d27-b21f-b33bd7352fb5.png)

### ESTIMACIÓN DE TIEMPOS DEL PROGRAMA DE LOS DUEÑOS DE NEGOCIOS


|**REQ**|**CDU**|**DEFINICIÓN**|**PRIORIDAD**|**REQUISITOS**|**ANÁLISIS**|**DISEÑO**|**IMPLEMENTACIÓN**|**PRUEBAS**|
|:-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|FR 1|CDU1|Realizar login|1|2|5|6|6|3|
|FR 3|CDU3|Dejar comentario|2|5|6|7|5|4|
|FR 4|CDU4|Crear oferta|2|7|3|6|5|4|



![image](https://user-images.githubusercontent.com/92792838/199824068-4577968f-efea-42cf-9291-1e37cb33ba26.png)
