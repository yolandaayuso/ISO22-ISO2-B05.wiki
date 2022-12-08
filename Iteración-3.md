La iteración corresponde con el desarrollo del CDU 3 (Acceder información rutas) y con el FR3 (Acceder a la información de utilidad de cada una de las rutas almacenadas en la aplicación.). En esta iteración debe permitir poder tener acceso a toda la información que contengan las bases de datos de la aplicación sobre diferentes rutas que pueden tomar, incluyendo distancia, negocios situados de paso y cualquier otro dato relevante.

# REQUISITOS (#28/11/22 --> Raúl y Yolanda)

En el FR3 el usuario, en nuestro caso el peregrino, debe ser capaz de:
 * Seleccionar una ruta específica entre todas las ofrecidas.
 * Acceder a características concretas de la ruta elegida (duración, longitud, nivel dificultad, situación geográfica, puntos de interés…).

Por otro lado, este FR3 en vista del servidor debería se capaz de:
 * Mantener en la base de datos los datos de las rutas.
 * Manejar solicitudes de datos entrantes de peregrinos.

>Diagrama de requisitos y de casos de uso realizados en la versión 0.7 de PROYECTO.vpp de la [Rama iteración 3](https://github.com/yolandaayuso/ISO22-ISO2-B05/blob/iteracion3/PROYECTO.vpp).

> **Issues**
[issue36](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/36)
[issue37](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/37)

# ANÁLISIS (#29/11/22 --> Enrique y Álvaro)

Para afrontar esta fase en función del caso de uso utilizado en esta iteración, pensamos en diferentes clases de análisis en función de la app destino:

- App de los peregrinos: Se empleará una clase "boundary", para representar la interfaz que el usuario tendría al utilizar sistema; otra clase "control" que gestionará el envío de información que quiera manipularse; y una serie de clases "entity" que contendrán cada uno de los datos que quieren registrarse sobre las rutas (además de una clase específica que las guardará representando en sí una determinada ruta).

- App del servidor: En este caso, salvo por la clase "boundary" anterior, el resto de ellas están presentes. En adición, se incluye unas clases "entity" con el objetivo de representar qué ruta es elegida por un determinado usuario, además de una base de datos tanto para dichas elecciones como para las rutas disponibles en el propio servidor.

# DISEÑO (#29/11/22 --> Raúl y Yolanda)

Hemos realizado dos diagramas de clase: uno para la app del peregrino y otro para la app del servidor

Dividimos el de peregrino en tres paquetes, presentación_V3, dominio_V3, persistencia_V1.
En presentación podemos encontrar la interfaz IU_Usuario, además de la interfaz de IU_Peregrino. y la IU_ManejoApp.
En la interfaz IU_ManejoApp, se añade submmitVerDatosRuta, y en la IU_Peregrino, se añade el método clickConsultarDatos.

En dominio, en la clase peregrino, añadimos respecto a la iteración 2, los métodos que éste puede realizar para cumplir con las funcionalidades de dicho caso de uso (accederDatosRuta).Además, surge la clase Ruta, que aglutinará los atributos que tendrá una ruta. Se añade una enumeración, que hace referencia al atributo dificultad de la clase Ruta. El resto, queda conformado como la iteración 2. 
Respecto al diseño de la app del servidor, se mantiene igual que la app del peregrino (exceptuando, que ésta no contiene presentación).

> **Issues**
[issue38](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/38)
[issue39](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/39)

# IMPLEMENTACIÓN (#30/11/22 --> Javier y Laura)

**Clases y versiones utilizadas**
Usuario  (Versión 0.1.0)
Peregrino (Versión 0.3.0)
Agente  (Versión 0.1.0)
ControlEnvioMensajes (Versión 0.2.0)
Ruta  (Versión 0.1.0)
Nivel_Dificultad  (Versión 0.1.0)
IU_ManejoApp (Versión 0.2.0)
IU_Usuario  (Versión 0.1.0)
IU_Peregrino (Versión 0.2.0)

Estas últimas 3 clases sólo se emplearán en la aplicación de los peregrinos.

> **Issues**
[issue40](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/40)
[issue41](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/41)

# PRUEBAS (#30/11/22 --> Enrique y Álvaro)
**No realizado**



