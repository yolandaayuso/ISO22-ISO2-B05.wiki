La iteración corresponde con el desarrollo del CDU 4 (Proponer punto de interés) y con el FR4 (Proponer puntos de interés sobre rutas pre-existentes).
Proponer puntos de interés sobre rutas pre-existentes. En esta iteración trata de añadir la funcionalidad para que los peregrinos puedan solicitar el registro de ciertos lugares que consideren enriquecedores del camino que están realizando, tanto por su alta importancia histórica o belleza. Hacer recomendaciones de lugares donde encontrar sitios únicos y adjuntar imágenes de ellos quedará convertido en realidad en la aplicación.

# REQUISITOS (#30/11/22 --> Raúl y Yolanda)

En el FR4 el usuario, en nuestro caso el peregrino, debe ser capaz de:
* Introducir datos referentes a un nuevo punto de interés (especificar rutas asociadas, adjuntar imágenes, descripción, nombre…)
* Solicitar la aceptación de dicho punto de interés.

Por otro lado, este FR4 en vista del servidor debería se capaz de:
* Recibir propuesta de punto de interés
* Almacenar punto de interés para su futura revisión.

>Diagrama de requisitos y de casos de uso realizados en la versión 0.10 de PROYECTO.vpp de la [Rama iteración 4](https://github.com/yolandaayuso/ISO22-ISO2-B05/blob/iteracion4/PROYECTO.vpp).

> **Issues**
[issue46](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/46)
[issue47](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/47)

# ANÁLISIS (#01/12/22 --> Enrique y Álvaro)

Para afrontar esta fase en función del caso de uso utilizado en esta iteración, pensamos en diferentes clases de análisis en función de la app destino:

App de los peregrinos: Se empleará una clase "boundary", para representar la interfaz que el usuario tendría al utilizar sistema; otra clase "control" que gestionará el envío de información que quiera manipularse; y una serie de clases "entity" que contendrán cada uno de los datos que quieren registrarse sobre los puntos de interés propuestos como su nombre, imagen, ruta o descripción (además de una clase específica que las guardará representando en sí un determinado punto de interés).

App del servidor: En este caso, salvo por la clase "boundary" anterior, el resto de ellas están presentes. En adición, se incluye unas clases "entity" con el objetivo de representar qué punto de interés es elegido por un determinado usuario, además de una base de datos para los puntos de interés en el propio servidor.

> **Issues**
[issue48](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/48)
[issue49](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/49)

# DISEÑO (#01/12/22 --> Raúl y Yolanda)

Hemos realizado dos diagramas de clase: uno para la app del peregrino y otro para la app del servidor

Dividimos el de peregrino en tres paquetes, presentación_V4, dominio_V4, persistencia_V1.
En este caso, este diagrama es modificado en dominio, donde se añade la clase punto de interés, que contiene todos los atributos que un punto de interés puede tener. También en la clase ControlEnviosMensaje se añade transmitirPuntoInteres para dar control a este nuevo requisito. 
Así pues, dejamos una imagen del diagrama de clases de CD4 de peregrinos para poner en contexto el estado actual de la aplicaión: 

![CD4_Peregrinos_diseño](https://user-images.githubusercontent.com/72313586/205135783-e2850283-32b8-4340-87fc-07625b5f5b19.png)


Respecto al diseño de la app del servidor, se mantiene igual que la app del peregrino (exceptuando, que ésta no contiene presentación).

> **Issues**
[issue50](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/50)
[issue51](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/51)

# IMPLEMENTACIÓN (#02/12/22 --> Laura y Javier)

> **Clases y versiones utilizadas**
* Usuario  (Versión 0.1.0)
* Peregrino (Versión 0.4.0)
* Agente  (Versión 0.1.0)
* ControlEnvioMensajes (Versión 0.3.0)
* Ruta  (Versión 0.1.0)
* Nivel_Dificultad  (Versión 0.1.0)
* Punto_Interes  (Versión 0.1.0)
* IU_Usuario  (Versión 0.1.0)
* IU_Peregrino (Versión 0.3.0)
* IU_ManejoApp (Versión 0.3.0)

Estas últimas 3 clases sólo serán usadas en la aplicación del peregrino.

> **Issues**
[issue52](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/52)
[issue53](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/53)


# PRUEBAS
