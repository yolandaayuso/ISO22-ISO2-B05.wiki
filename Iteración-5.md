La iteración corresponde con el desarrollo del CDU 5 (Acceder a ofertas) y con el FR5 (Acceder a las ofertas disponibles a través de la aplicación).
Esta iteración trata de añadir la funcionalidad para que los peregrinos que utilicen la aplicación podrán visualizar las ofertas disponibles que les hayan propuesto los dueños de los negocios; así como obtener su información (qué se ofrece, cantidad de la misma, local asociado a ella, etc).

# REQUISITOS (#02/12/22 --> Raúl y Yolanda)
En el FR5 el usuario, en nuestro caso el peregrino, debe ser capaz de:
* Visualizar lista ofertas recibidas.
* Obtener todos los datos de una oferta concreta (descripción, nombre, local asociado).

Por su parte, la aplicación servidor debe:
 * Almacenar las ofertas creadas  
 * Hacer llegar las ofertas a los clientes elegidos por los dueños de los negocios  .

>Diagrama de requisitos y de casos de uso realizados en la versión 0.13 de PROYECTO.vpp de la [Rama iteración 5](https://github.com/yolandaayuso/ISO22-ISO2-B05/blob/iteracion5/PROYECTO_IT5.vpp).

> **Issues**
[issue54](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/54)
[issue55](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/55)


Así pues, para hacer más sencilla y visual esta wiki, dejamos a continuación una captura del diagrama de requisitos hasta la iteración 5 (captura realizada a versión 0.14). 

![requistios_it5](https://user-images.githubusercontent.com/72313586/205674941-5daaf053-c42b-4d08-8b33-01fa81e6ba60.png)

# ANÁLISIS (#05/12/22 --> Enrique y Álvaro)

Para afrontar esta fase en función del caso de uso utilizado en esta iteración, pensamos en diferentes clases de análisis en función de la app destino:

App de los peregrinos: Se empleará una clase "boundary", para representar la interfaz que el usuario tendría al utilizar sistema; otra clase "control" que gestionará el envío de información que quiera manipularse; y una serie de clases "entity" que contendrán cada uno de los datos que quieren registrarse sobre las ofertas como su nombre, descripción, o local de origen (además de una clase específica que las guardará representando en sí una determinada oferta).

App del servidor: En este caso, salvo por la clase "boundary" anterior, el resto de ellas están presentes. En adición, se incluye unas clases "entity" con el objetivo de representar una base de datos para las ofertas manejadas en el propio servidor.

> **Issues**
[issue56](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/56)
[issue57](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/57)


# DISEÑO (#05/12/22 --> Raúl y Yolanda)

Hemos realizado dos diagramas de clase: uno para la app del peregrino y otro para la app del servidor

Dividimos el de peregrino en tres paquetes, presentación_V5, dominio_V5, persistencia_V1.
En este caso, este diagrama es modificado en presentación, donde se añaden las funcionalidades necesarias para satisfacer el FR5. Se añade, dentro de la interfaz IU_ManejoApp, las funciones "submmitVerDatosOfertas()" y "submmitVerListaOfertas()", que permitirán, respectivamente, obtener todos los datos de una oferta concreta y ver todas las ofertas disponibles actualmente.  
Por otro lado, en domino se modifican las clases "Peregrino" y "ControlEnvioMensajes", además de la **creación de una nueva clase "Oferta"** con los atributos correspondientes a la misma, que como se ha mencionado en Requisitos serán el nombre, local asociado y descripcion. Por su parte, en  la clase "Peregrino" se añaden dos nuevos métodos, "listarOfertasRecibidas" y "accederDatosOferta", que el primero devolverá una lista con las ofertas disponibles, y el segundo, dada una oferta, nos dirá sus datos. Por último, en la clase "ControlEnvioMensajes" se añaden las funciones "registrarOferta" y "distribuirOferta", que como sus nombres permiten intuir, permiten añadir una nueva oferta, y distribuirla a una serie de usuarios específicos. 


Respecto al diseño de la app del servidor, se mantiene igual que la app del peregrino en la versión V5 (exceptuando, que ésta no contiene presentación).

> **Issues**
[issue58](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/58)
[issue59](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/59)

# IMPLEMENTACIÓN (#08/12/22 --> Laura y Javier)

**Clases y versiones utilizadas**
* Usuario  (Versión 0.1.0)
* Peregrino (Versión 0.5.0)
* Agente  (Versión 0.1.0)
* ControlEnvioMensajes (Versión 0.4.0)
* Oferta  (Versión 0.1.0)
* IU_ManejoApp (Versión 0.4.0)
* IU_Peregrino (Versión 0.3.0)
* IU_Usuario  (Versión 0.1.0)


Estas últimas 3 clases sólo serán usadas en la aplicación del peregrino.

> **Issues**
[issue60](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/60)
[issue61](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/61)

# PRUEBAS (#09/12/22 --> Enrique y Álvaro)

Realizadas en [testing it5](https://github.com/yolandaayuso/ISO22-ISO2-B05/blob/iteracion5/PILGRIMFY_Testing_it5.zip)

> **Issues**
[issue70](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/70)
[issue71](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/71)
