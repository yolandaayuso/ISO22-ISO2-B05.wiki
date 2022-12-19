# REUNIÓN 1: 21/10/2022
En la primera reunión celebrada, se ha realizado la asignación de roles. Quedando como resultado que Enrique Albalate Prieto será el secretario y el rol de representante lo llevará a cabo Yolanda Ayuso Agúndez.
También se ha decidido las herramientas que se van a utilizar, detalladas en la página inicial.
Por último, tras leer el enunciado y consultar al profesor, hemos llegado a la conclusión, que nuestro proyecto se compondrá de **4 programas**:
* Uno para los dueños de Pilgrimfy 
* Uno para los propios peregrinos 
* Uno para los dueños de los negocios 
* Por último, otro que constituirá el servidor


Se planificó que para la próxima reunión, haber creado **parejas** de trabajo en el grupo con el objetivo de trabajar conjuntamente en la realización de **2 casos de usos**.


# REUNIÓN 2: 30/10/2022

> En ella teníamos como objetivo tratar los siguientes puntos:
>1. Hacer parejas para cumplir con los roles necesarios.
>2. Decidir el tipo de sistema que vamos a crear
>3. Definir los requisitos funcionales y los casos de uso
>4. Organizar las iteraciones según lo definido.
>5. Estimar si habrá algún coste extra.
>6. Repartir tareas y estimar fecha.


## -\> Hacer parejas para cumplir con los roles necesarios. 

Se determinó que las parejas y sus especialidades, respectivamente, serían:

~ Equipo 1: Yolanda y Raúl -\> Requisitos y testing. Con coste 30 euros/hora cada uno.

~ Equipo 2: Álvaro y Enrique -\> Análisis y diseño. Con coste 35 euros/hora cada uno.

~ Equipo 3: Laura y Javier -\> Implementación. Con coste 32 euros/hora cada uno.

## -\> Decidir el tipo de sistema que vamos a crear.

Tras un debate en el que todos pusimos de manifiesto cuál había sido la interpretación personal del enunciado, decidimos que nuestro proyecto se basará en 4 programas (uno para los peregrinos, otro para los dueños de los negocios, otro para los dueños de la aplicación y un último, para el servidor).

Se deliberó a continuación que la naturaleza del sistema a desarrollar sería la de una aplicación cliente-servidor.

## -\> Definir los requisitos funcionales y los casos de uso.

A la hora de tratar este tema, nos encontramos con una pregunta común, la cuál compartiremos con Ismael el próximo día. ESta consistía la duda sobre si los casos de uso seleccionados para el trabajo debían ser comunes a los 4 programas o no. Ante ello decidimos elegir algunos que compartían los 4 programas y otros que solo afectaban a 2 programas o incluso uno único.

Además, llegamos a la conclusión de que lo mejor (y más simple) sería mapear cada requisito funcional en un sólo caso de uso.

Por último, establecimos la prioridad que daríamos a nuestros casos de uso.

## -\> Organizar las iteraciones según lo definido. 

Se estipuló que haríamos 1 iteración por cada caso de uso y que usaríamos solapamiento.

## -\> Estimar si habrá algún coste extra. 

Barajamos las diversas posibilidades de aplicaciones externas que deberíamos poner en uso para nuestra aplicación, y viendo como referencia, en dicha reunión, otras aplicaciones similares a lo que debíamos realizar, decidimos que tendríamos como coste extra la licencia por uso de una aplicación de mapas específicos que ibamos a emplear en nuestro pyoecto.

## -\> Repartir tareas y estimar fecha.

La organización de tareas quedó tal que:

Equipo 1: Raúl y Yolanda: detallarían las funcionalidades que agrupan y planificación temporal de 2 casos de uso ([issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/1#issue-1430256526)), desarrollar el diagrama de caso de uso en Visual Paradigm del programa para los peregrinos ([issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/2#issue-1430261874), además, deben realizar la estimación temporal de su programa en una tabla[issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/11#issue-1433403900) .Tras contar con todo el trabajo de la iteración inicial, deben sacar una conclusión ([issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/3#issue-1430263913)).

Equipo 2: Enrique y Álvaro: detallarían las funcionalidades que agrupan y planificación temporal de 2 casos de uso ([issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/4#issue-1430267627)), desarrollar el diagrama de caso de uso en Visual Paradigm del programa para los dueños de la aplicación y  del servidor ([issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/5#issue-1430268859) )Además, también, además, deben realizar la estimación temporal de su programa en una tabla [issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/10#issue-1433400383).Tras contar con las planificaciones temporales de todos los casos de uso, deben realizar el calendario de finalizaciones de todas las fases de cada caso de uso junto con las iteraciones del proyecto([issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/6#issue-1430270460)).P

Equipo 3: Laura y Javier: detallarían las funcionalidades que agrupan y planificación temporal de 2 casos de uso ([issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/7#issue-1430272015)), desarrollar el diagrama de caso de uso en Visual Paradigm del programa para los dueños de los negocios ([issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/8#issue-1430273280) ) .Además, deben realizar la estimación temporal de su programa en una tabla [issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/12#issue-1433405197)Por último, al contar con la planificación temporal general de todo el proyecto, deben estimar el coste total ([issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/9#issue-1430274895)).

Hicimos una estimación de tiempo que nos llevaría lo hablado sobre la iteración inicial y se decidió, que para el Viernes 04/11/2022 ella debía quedar finalizada.

En esta reunión asistieron todos los integrantes del grupo y no surgió ningún imprevisto.




# REUNIÓN 3: 09/11/2022

> En ella teníamos como objetivo tratar los siguientes puntos: 
>1. Plan de gestión de la configuración.
>2. Hablar sobre las clases que determinan el proyecto.
>3. Repartir tareas y estimar fecha.


## -\> Plan de gestión de la configuración.
En esta reunión, tras un acuerdo de todos los integrantes y haber terminado en clase el tema 2, y habernos introducido Maven en el laboratorio el día 04/11/2022, decidimos que habría que realizar un plan de gestión de la configuración. 
 * Definición de ramas: Acordamos que hariamos una rama por iteración.
 * Tratamiento de versiones del sistema y de los archivos con extensión .vpp, que se encargaría de definirlo el 
   equipo 1 [issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/13#issue-1442831031)
 * Planificación de releases y su respectivo versionado.
 
## -\>Clases del proyecto.
Acordamos que nuestro proyecto lo constituirían varias clases, las cuales serán desarrolladas en un diagrama de clases, del que se encargaría para la próxima semana el equipo 2.[issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/14#issue-1442833875)

## -\>Repartir tareas, y fecha estimada.
 * Subir pdf explicativo del coste económico final del proyecto, añadiendo los costes adicionales establecidos en la reunión 2 (Equipo 3)[issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/15#issue-1442836260)
 * Excel planificación temporal (Equipo 2)[issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/16#issue-1442838338)
 * Desarrollo de pdf casos de usos conjunto y definición de requisitos en archivo .vpp (Equipo 1)[issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/17#issue-1442840245)
 * Ir desarrollando la iteración 1 en base a los roles de cada equipo basándonos en el calendario establecido.

Se acordó que debería estar terminado para el 16/11/2022, día que hemos propuesto volver a reunirnos.

En esta reunión asistieron todos los integrantes del grupo y no surgió ningún imprevisto.


# REUNIÓN 4: 16/11/2022

Tras avanzar con el proyecto, nos encontramos ante diversas dudas y decidimos reunirnos con el cliente para clarificar qué deseaba.
> En ella teníamos como objetivo tratar los siguientes puntos: 
>1. Número de aplicaciones a realizar.
>2. Tiempo deseable de finalización.
 

## -\>Número de aplicaciones a realizar y Tiempo deseable de finalización.
El cliente nos mostró su deseo de finalización del proyecto para el día 22 de Diciembre de 2022.
Ante ello, y la gran carga que suponía llegar a elaborar las 4 aplicaciones, se firmó un acuerdo con él, en el que se decidía que el equipo realizaría solamente 2 aplicaciones (peregrinos y servidor).



## -\>Nueva reunión ante los cambios.
El cambio del proyecto llevó a cabo la paralización de la planificación que se había realizado para el proyecto y acordamos reunirnos el fin de semana >19/11/2022, todos los miembros del grupo para planificar una nueva versión.

En esta reunión asistieron todos los integrantes del grupo menos Javier González y no surgió ningún imprevisto.



# REUNIÓN 5: 22/11/2022

**Por temas de alta carga de trabajo y disponibilidad de todos los miembros del grupo, la reunión se atrasó hasta dicho día**
> En ella teníamos como objetivo tratar los siguientes puntos: 
>1. Nueva planificación.
>2. Nueva organización del proyecto.
>3. Repartir tareas y estimar fecha.
>4. Definir las versiones clases la iteración 1.

## -\>1. Nueva planificación.
En esta reunión, nos encontramos ante una situación crítica. Quedan pocas semanas para la finalización del proyecto y debíamos reducir los tiempos de realización de cada fase del PUD (esto fue posible porque durante el tiempo en que no avanzó el desarrollo del sistema, todos los miembros del grupo, sin excepción, se centró en informarse acerca de las fases de Requisitos, Análisis, Diseño e Implementación para tener claro qué hacer cuando llegase el momento).
Además se decidió, que tras compartir las dos aplicaciones los mismos casos de uso, con distintas funcionalidades para cada aplicación, se realizarían paralelamente en la misma iteración (pensamos que era lo correcto a la hora de tiempos y simplicidad).
Por último, todo el grupo estuvo de acuerdo en que en la nueva planificación, no habrá solapamiento entre iteraciones
## -\>2.Nueva organización del proyecto.
Tras abordar solamente las aplicaciones de los peregrinos y del servidor, decidimos cambiar los CDU5 y CDU6. Pusimos varias propuestas en común, y se acordó que las mejores opciones serían:
   - CDU5: Acceder a ofertas.
   - CDU6: Reservar oferta.
## -\>3.Repartir tareas y estimar fecha.
Tras lo hablado, surge la idea de crear una nueva página en la wiki, que abordaría todas las modificaciones de nuestro PUD, dicha tarea la realizaría el equipo 1 [issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/18#issue-1459505618)
El equipo 2 realizaría el calendario nuevo para la planificación temporal. [issue](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/19#issue-1459510356)
Además, se han asignado los respectivos issues para las fases correspondientes a la iteración 1.
- Equipo 1->[REQUISITOS CDU1 APP PEREGRINOS](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/20#issue-1460124111)  y [REQUISITOS CDU1 APP SERVIDOR](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/21#issue-1460124882)
[DISEÑO CDU1 APP PEREGRINOS](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/24#issue-1460128147)
[DISEÑO CDU1 APP SERVIDOR](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/25#issue-1460128630)
- Equipo 2-> [ANÁLISIS CDU1 APP PEREGRINOS](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/22#issue-1460126263) y [ANÁLISIS CDU1 APP SERVIDOR]
(https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/23#issue-1460127028)
- Equipo 3-> [IMPLEMENTACIÓN CDU 1 APP PEREGRINOS](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/26#issue-1460129526) y [IMPLEMENTACIÓN CDU1 APP SERVIDOR](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/27#issue-1460130293)

## -\>4. Definir las versiones clases la iteración 1.

Tras poner en común diferentes ideas relacionadas con el caso de uso que debía materializarse en código fuente durante la primera iteración (generado en la disciplina de Implementación), realizamos una estimación de qué versiones serían necesarias para sus componentes. 
Esto permitirá mantener la trazabilidad con el paso del tiempo y de los releases de nuevas clases.

>Todo los issues no correspondientes a la iteración 1, deben quedar terminados el mismo día y así empezar las iteraciones con la máxima brevedad posible.
>Además, deben cumplirse los tiempos correspondientes a los issues de las fases de la iteración 1.
>En la reunión asistieron todos los participantes y no hubo ningún imprevisto.





# REUNIÓN 6: 24/11/2022
> En ella teníamos como objetivo tratar los siguientes puntos: 
>1. Comentar avance del proyecto.
>2. Definir las versiones clases la iteración 2.

## -\>1. Comentar avance del proyecto.
Tras realizar la iteración 1, decidimos reunirnos para comentar si había habido algun imprevisto en la misma.
El grupo estuvo de acuerdo que había ido correctamente la evolución.
Por tanto, hoy comenzará iteración 2, quedando asignadas las tareas:
- Equipo 1: [Requisitos it2 app peregrinos](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/28#issue-1463579222)[Requisitos it2 app servidor](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/29#issue-1463579694) [Diseño it2 app peregrinos](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/32#issue-1463581958) [Diseño it2 app servidor](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/33#issue-1463582980)
- Equipo 2:[Analisis it2 app peregrinos](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/30#issue-1463580087)[Analisis it2 app servidor](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/31#issue-1463580355)
- Equipo 3: [Implementacion it2 app peregrinos](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/34#issue-1463583552)[Implementacion it2 app servidor](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/35#issue-1463583942)


# REUNIÓN 7: 28/11/2022
> En ella teníamos como objetivo tratar los siguientes puntos: 
>1. Comentar avance del proyecto y preparar el repositorio para una nueva iteración.
>2. Valorar la unión de las ramas de la iteración 1 y 2 con la principal.


## -\>1. Comentar avance del proyecto.
Tras realizar la iteración 2, decidimos reunirnos para comentar si había habido algún imprevisto en la misma.
A pesar de haberse conseguido mantener un flujo de trabajo esperado, tras poner revisar los pasos realizados durante las fases de la iteración 2 (finalizada este mismo día), apareció un problema. Éste consiste en la incoherencias del nombrado de versiones de los diagramas contenidos en el archivo .vpp publicado en las tres primeras fases (requisitos, análisis y diseño).

Para resolver la situación, hemos acordado por consenso unánime y debido a que al primer diagrama de requisitos del caso de uso 1 (primera iteración) se le asignó la versión 0.1, iríamos incrementando el número situado después del punto en una unidad con cada sucesiva fase de las tres comentadas más arriba. Así, se espera poder alcanzar la versión final detallada en [plan de configuración](https://github.com/yolandaayuso/ISO22-ISO2-B05/wiki/PLAN-DE-CONFIGURACI%C3%93N).
Por tanto, hoy, día 28, tras haber finalizado la iteración 2, hemos modificado el documento PROYECTO.vpp, para definir las versiones correctamente.

Finalmente, hoy comenzará iteración 3, quedando asignadas las tareas (además de la creación de una rama específica para ella):
- Equipo 1: [Requisitos it3 app peregrinos](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/36#issue-1466220415)[Requisitos it3 app servidor](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/37#issue-1466221512) [Diseño it3 app peregrinos](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/40#issue-1466224805) [Diseño it3 app servidor](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/41#issue-1466225676)
- Equipo 2:[Analisis it3 app peregrinos](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/38#issue-1466222942)[Analisis it3 app servidor](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/39#issue-1466223717)
- Equipo 3: [Implementacion it3 app peregrinos](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/42#issue-1466226607)[Implementacion it3 app servidor](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/43#issue-1466228410)


## -\>2. Valorar la unión de las ramas de la iteración 1 y 2 con la principal.
Al haberse desarrollado correctamente hasta ahora dichas iteraciones, pensamos que había llegado el momento de conectar aquello que se tenía en la rama principal del repositorio con todo lo desarrollado en las de ambas fases principales del proyecto.

Esta operación, conocida comúnmente como <<*merge*>> materializaría lo anterior; obteniendo respectivamente, con la iteración 1 la versión 0.1.0, y la con la iteración 2 la versión 0.2.0. Sobre la marcha, pudo dejarse ejecutado el primer merge a partir de una pull request sin dependencias con los archivos implicados. No obstante, ocurrió lo contrario con el segundo, pues requería el uso de comandos para arreglar los conflictos que el propio GitHub no puede resolver por sí mismo. 
**Al no conocer la forma de terminar esta acción, hubo un consenso en dejar abierta la pull request y preguntar al profesor durante la siguiente práctica de laboratorio**.  

>Deben cumplirse los tiempos correspondientes a los issues de las fases de la iteración 3.
>En la reunión asistieron todos los participantes y no hubo ningún imprevisto.



 # REUNIÓN 8: 05/12/2022
> En ella teníamos como objetivo tratar los siguientes puntos: 
>1. Comentar avance del proyecto y preparar el repositorio para una nueva iteración.
>2. Valorar la unión de las ramas de la iteración 3 y 4 con la principal.
>3. Tratar el tema de Gestión de Calidad.
>4. Considerar Maven en el proyecto

## -\>1. Comentar avance del proyecto.
Tras finalizar la iteración 4, decidimos reunirnos para comentar los posibles imprevistos sucedidos en la misma.
No obstante, hemos mantenido el flujo de trabajo esperado, finalizando la iteración 3 y 4 los días planificados.
Finalmente, hoy seguiremos con la iteración 5, la cuál comenzó el día 2 de Diciembre, cumpliéndose así también con lo esperado, quedando asignadas las correspondientes tareas junto con la creación de una rama específica destinada a ella.

## -\>2. Valorar la unión de las ramas de la iteración 3 y 4 con la principal.
Al haberse desarrollado correctamente hasta ahora las iteraciones del título, pensamos que había llegado el momento de conectar aquello que se tenía en la rama principal del repositorio con todo lo surgido de ambas para el crecimiento como consecuencia del proyecto.

Esta operación, conocida comúnmente como <<*merge*>> materializaría lo anterior; obteniendo respectivamente, con la iteración 3 la versión 0.3.0, y la con la iteración 4 la versión 0.4.0. La realización de ello no causó ningún imprevisto y se ejecutó correctamente.

## -\>3. Tratar el tema de Gestión de Calidad.
Cómo nos encontramos en los últimos días de trabajo, decidimos consensuar entre todos los integrantes del grupo, qué características de la calidad realmente había cumplido nuestro proyecto, o cuál podría cumplirse en lo que quedaba de tempo.
Para ello, condensamos nuestras ideas una página nacida explícitamente para ello: [gestión de la calidad](https://github.com/yolandaayuso/ISO22-ISO2-B05/wiki/GESTI%C3%93N-DE-LA-CALIDAD)

## -\>4. Considerar Maven en el proyecto.
A pesar de ser conscientes de llegar tarde, tras cierto tiempo ocupados con otros asuntos relevantes del proyecto unidos a entregas y compromisos con el resto de asignaturas del curso, por fin hemos alcanzado un conocimiento suficiente como para aplicar las ventajas que ofrece Maven. Debido a esto, aunque en las iteraciones 1, 2, 3 y 4 simplemente se hayan publicado el código resultante de las disciplinas anteriores a la implementación, desde la iteración 5 será añadido lo alcanzado hasta el momento: un proyecto Maven compuesto por módulos representando la evolución del proyecto según la iteración y aplicación considerada. 
Por todo esto, la entrega del próximo día 06/12/22 relativa a la disciplina de implementación albergará lo respectivo esta herramienta para las 5 primeras iteraciones del proyecto.



>Deben cumplirse los tiempos correspondientes a los issues de las iteraciones 5 y 6
>En la reunión asistieron todos los participantes y no hubo ningún imprevisto.



# REUNIÓN 9: 09/12/2022
> En ella teníamos como objetivo tratar los siguientes puntos: 
>1. Comentar avance del proyecto.
>2. Consultar dudas de la creacción de nuevas páginas en la wiki: autoevaluación y resolución problemas de testing.
>3. Realización pull-requests.
>4. Feedback con el cliente.
>5. Decisión de hacer commits de testing para iteraciones 5 y 6.


## -\>1. Comentar avance del proyecto.
Tras finalizar todas las iteraciones , decidimos reunirnos para comentar los posibles imprevistos que hubieran surgido durante ellas. Se puso de manifiesto que no ha ocurrido ningún problema durante las iteraciones que quedaban por realizar hasta ahora


## -\>2. Consultar dudas de la creacción de nuevas páginas en la wiki: autoevaluación y resolución problemas de testing.
Llegando al punto final de nuestro proyecto, nos surgía la duda de qué paginas en la wiki faltaban por documentar. Tras la reunión con el cliente hoy, añadimos 2 nuevas secciones : [Autoevaluación](https://github.com/yolandaayuso/ISO22-ISO2-B05/wiki/Autoevaluaci%C3%B3n) y [Resolución Problemas Testing](https://github.com/yolandaayuso/ISO22-ISO2-B05/wiki/Resoluci%C3%B3n-Problemas-Testing)

## -\>3. Realización pull-raclararequests.
Al haberse desarrollado correctamente todas las iteraciones del proyecto , pensamos que había llegado el momento de conectar aquello que se tenía en la rama principal del repositorio con todo lo desarrollado en la iteración e iteración 6, para el crecimiento como consecuencia del proyecto.

Esta operación, conocida comúnmente como <<*merge*>> materializaría lo anterior; obteniendo respectivamente, con la iteración 5 la versión 0.5.0, y la con la iteración 6 la versión 0.6.0. La realización de ello no causó ningún imprevisto y se ejecutó correctamente.


## -\>4.  Feedback con el cliente.
Llegados a este punto, y con la entrega al cliente en una semana, decidimos reunirnos con Ismael, para obtener el visto bueno acerca de todo aquello que habíamos venido desarrollado hasta el momento.
Estuvo de acuerdo con todo lo que se le mostró y obtuvimos buenas sensaciones.

## -\>5. Decisión de hacer commits de testing para iteraciones 5 y 6.
De forma parecida a lo que ocurrió con el uso de la herramienta Mavena a la hora de realizar la implementación, decidimos que realizaríamos el testing únicamente en la iteración 5 y 6. Todo esto debido a que su desarrollo se produjo de forma paralela a la sesión de laboratorio en la que se nos fue explicado cómo realizar pruebas con JUnit.


>Deben cumplirse los tiempos para la finalización del proyecto y en unos días, la liberación de las diferentes versiones acordadas en [plan de configuración](https://github.com/yolandaayuso/ISO22-ISO2-B05/wiki/PLAN-DE-CONFIGURACI%C3%93N)
>En la reunión asistieron todos los participantes y no hubo ningún imprevisto.

# REUNIÓN 10: 16/12/2022
> En ella teníamos como objetivo mostrarle el avance del proyecto al cliente para recibir su opinión al respecto.

Durante el  tiempo en que estuvimos reunidos con él, fuimos conscientes de dos aspectos que podíamos mejorar para que de igual forma evolucionase el resultado de nuestra entrega. 

Por un lado, un descuido había provocado que a la hora de crear diagramas (tanto de requisitos, de clases de análisis o de clases de diseño), estos fueran clasificados en fases erróneas teniendo en cuenta la iteración a la que pertenecían. En un principio, todo artefacto generado en la disciplina de requisitos era introducido en la fase de Inicio; mientras que aquellos nacidos de la disciplina de análisis o diseño en la fase de elaboración. Finalmente corregimos el fallo y englobamos nuestra iteración inicial en la fase de Inicio, las 4 siguientes iteraciones (de a 1 a la 4) en Elaboración, las últimas 2 numeradas (de la 5 a la 6) en Construcción) y la iteración final del proyecto en la fase de Transición.

Por otro lado, fuimos aconsejados por el cliente para que mostráramos en la documentación (páginas de la Wiki) de forma entendible para personal no especialista los componentes (junto con sus dependencias, versiones y clases que albergan) que se habían ido empleando en la construcción del trabajo. De esa forma, se decidió la inserción de una tabla aclarativa con dichos detalles.

**Como consecuencia de estas modificaciones se decidió aplazar (desde el 16/12/2022) unos días el lanzamiento de la versión comercializable del producto hasta el lunes 19 de diciembre del 2021. ** 
