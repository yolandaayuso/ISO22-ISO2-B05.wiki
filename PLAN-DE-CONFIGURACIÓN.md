En esta sección, explicamos el plan de configuración que seguirá nuestro proyecto:
>1. Sistema de versionado.
>2. Ramas necesarias para la gestión del proyecto.
>3. Releases que se realizarán.


# 1.SISTEMA DE VERSIONADO.
La gestión de versioning que seguiremos para nuestro proyecto, tendrá la estructura común <Major.minor.patch>.
Inicialmente, los números de versión es 0.0.0. Seguiremos el patrón de por cada iteración a desarollar, aumentaremos en 1 unidad el minor, porque estamos agragando nuevas funcionalidades que son compatibles con la versión anterior, además, reseteariamos el patch a 0, según las reglas establecidas.

Por consiguiente, las versiones del sistemas resultantes por iteración quedarán establecidas tal que:

* 1.ITERACIÓN 1: v0.0.0. -> v0.1.0
La iteración 1 de nuestro proyecto corresponde al caso de uso, (funcionalidad) de inicio de sesion al sistema. Como resultado de añadirla, aumentamos el minor en 1 unidad.
Si hay errores en nuestra implementación, afectaría a nuestra versión, que se vería modificada a v0.1.X, donde estas correciones se realizarían en la rama(de ello se hablará a continuación) especifica para testing de dicha iteración.

* 2.ITERACIÓN 2: v0.1.0 -> v0.2.0
La iteración 2 de nuestro proyecto corresponde al caso de uso (funcionalidad) de dejar comentario en el sistema. Como resultado de ello, aumentamos el minor en 1 unidad.
Si hay erroes, conllevaría a a versión v0.2.X, en las que las correciones de errores X se llevarían a cabo en la rama de testing correpsondiente a dicha iteración.

* 3.ITERACIÓN 3: v0.2.0 -> v0.3.0
La iteración 3 de nuestro proyecto corresponde al caso de uso (funcionalidad) de acceder a la información de las rutas. Como resultado de ello, aumentamos el minor en 1 unidad.
Si hay erroes, conllevaría a a versión v0.3.X, en las que las correciones de errores X se llevarían a cabo en la rama de testing correpsondiente a dicha iteración.

* 4.ITERACIÓN 4: v0.3.0 -> v0.4.0
La iteración 4 de nuestro proyecto corresponde al caso de uso (funcionalidad) de proponer punto de interés . Como resultado de ello, aumentamos el minor en 1 unidad.
Si hay erroes, conllevaría a a versión v0.4.X, en las que las correciones de errores X se llevarían a cabo en la rama de testing correpsondiente a dicha iteración.

* 5.ITERACIÓN 5: v0.4.0 -> v0.5.0
La iteración 5 de nuestro proyecto corresponde al caso de uso (funcionalidad) de crear oferta. Como resultado de ello, aumentamos el minor en 1 unidad.
Si hay erroes, conllevaría a a versión v0.5.X, en las que las correciones de errores X se llevarían a cabo en la rama de testing correpsondiente a dicha iteración.

* 2.ITERACIÓN 6: v0.5.0 -> v0.6.0
La iteración 6 de nuestro proyecto corresponde al caso de uso (funcionalidad) de comprobar el número de peregrinos. Como resultado de ello, aumentamos el minor en 1 unidad.
Si hay erroes, conllevaría a a versión v0.6.X, en las que las correciones de errores X se llevarían a cabo en la rama de testing correpsondiente a dicha iteración.


Las versiones de los archivos de visual paradigm seguirán según lo acardado en la ** reunión 3 ** el formato <major,minor,patch>, se aumentará el minor cada vez que se cargue un nuevo diagrama y el patch, cuando se detecte un error.


# 2. GESTIÓN DE RAMAS.

Respecto a las ramas seguiremos un esquema sencillo (acordado en la reunión 3).
Tendremos una rama main, que será la principal de nuestro proyecto. En ella se hará merge cada vez que acabemos una iteración.De la rama main, surigrán una rama por cada iteración.
Además se creará una rama de testing para  cada iteración.

Por tanto contaremos con: 
 * Un total de 6 ramas por iteración.
 * Una rama principal (main) para el desarrollo, en la cuál cuando se acabe el trabajo destinado a cada una de las ramas citadas arriba, se unirán a una en ella a través de una operación “pull request”.
 * Una rama para la versión alpha
 * Una rama para la versión Beta
 * Una rama para la versión plan, que contendrá la versión que porporcionaremos finalmente al cliente.

# 3. LANZAMIENTOS 
Según lo planificado tendríamos los lanzamientos tal que: 
•	ReleaseAlpha (Liberación Alpha): La fase Alfa del ciclo de lanzamiento es la primera fase para comenzar las pruebas de software. Las versiones Alfa pueden contener potencialmente problemas de estabilidad y no están disponibles para los clientes. Tras acabar la iteración final, en la que se integran los diferentes componentes que conformarán el proyecto final, el día 9,lanzaremos la versión Alpha el 12 de diciembre de 2022 y en caso de que se detecte algún error, crearemos pruebas Alpha para solucionarlos y se fusionará las pruebas Alpha con la versión Alpha. 
 
•	ReleaseBeta (Liberación Beta): La fase Beta del ciclo de lanzamiento es una fase secundaria para comenzar las pruebas de software después de que todas las características del código estén completas y después de que los errores encontrados durante el lanzamiento Alfa hayan sido corregidos 
Sacaremos la versión Beta el día 14 de Diciembre, teniendo así 4 días para corregir los errores que hayamos encontrado al probar la versión Alpha. 
 
•	ReleasePlan (Plan de Liberación/ Publicación): Un plan que describe qué porciones de las funcionalidades de un sistema serán implementadas en cada release y los fundamentos de cada release. Incluye o proporciona referencias a los contenidos de la release, agenda, impactos y notificaciones. 
Por último, lanzaremos al mercado la versión final o también conocida como Plan el día 16 de diciembre, que contendrá todas las funcionalidades para los usuarios y funcionará correctamente. 

 


