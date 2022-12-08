La iteración corresponde con el desarrollo del CDU 2 (Dejar comentario) y con el FR2 (Comunicación entre usuarios). En esta iteración debe permitir poder realizar un feedback entre los distintos usuarios pertenecientes a la aplicación.

# REQUISITOS (#24/11/22 --> Raúl y Yolanda)

En el FR2 el usuario, en nuestro caso el peregrino, debe ser capaz de:
* Publicar opiniones respecto a cualquier tema relacionado con la aplicación y experiencias vividas gracias a ella.
* Ver otros comentarios
* Dar like a una reseña en concreta de otro usuario
* Ejecutar la denuncia de un comentario

Por otro lado, este FR2 en vista del servidor debería se capaz de:
* Procesar solicitud de denuncia y almacenar el comentario reportado para su revisión
* Hacer visible comentario para el resto de usuarios.
* Realizar recuento likes en base a un comentario publicado.

>Diagrama de requisitos y de casos de uso realizados en la versión 0.3 de PROYECTO.vpp de la [Rama iteración 2](https://github.com/yolandaayuso/ISO22-ISO2-B05/tree/iteracion2).

> **Issues**
[issue28](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/28)
[issue29](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/29)

# ANÁLISIS (#24/11/22 --> Enrique y Álvaro)

Para afrontar esta fase en función del caso de uso utilizado en esta iteración, pensamos en diferentes clases de análisis en función de la app destino:

- App de los peregrinos: Se empleará una clase "boundary", para representar la interfaz que el usuario tendría al utilizar sistema y otras clases "control" que gestionarán por un lado el envío de información que quiera manipularse y por otro el tratamiento de las valoraciones hacia comentarios de otras personas. En adición, se requieren una serie de clases "entity" que harán referencia tanto a las reseñas (junto con sus likes) como las denuncias que se generen hacia ellas.

- App del servidor: En este caso, salvo por la clase "boundary" anterior, el resto de ellas están presentes. Además, se incluye unas clases "entity" con el objetivo de representar una base de datos dentro del servidor tanto para las reseñas creadas como para las denuncias hacia ellas.

>Diagrama de clases de análisis realizadas en la versión 0.4 de PROYECTO.vpp de la [Rama iteración 2](https://github.com/yolandaayuso/ISO22-ISO2-B05/tree/iteracion2).

> **Issues**
[issue30](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/30)
[issue31](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/31)

# DISEÑO (#25/11/22 --> Raúl y Yolanda)
Para la fase de diseño decidimos hacer un diagrama de clases.

Hemos realizado dos diagramas de clase: uno para la app del peregrino y otro para la app del servidor

Dividimos el de peregrino en tres paquetes, presentación_V2, dominio_V2, persistencia_V1.

En presentación podemos encontrar la interfaz IU_Usuario, además de la interfaz de IU_Peregrino. y la IU_ManejoApp.

En dominio, en la clase peregrinoo, añadimos respecto a la iteración 1, los métodos que éste puede realizar para cumplir con las funcionalidades de dicho caso de uso (publicarComentario,darLikeComentario,denunciarComentario).Además, surge la clase Reseña, que aglutinará los atributos que tendrá una reseña.
El resto, queda conformado como la iteración 1.
Respecto al diseño de la app del servidor, se añade a ControlEnvioMensajes el método enviarSolicitudDenuncia.

> **Issues**
[issue32](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/32)
[issue33](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/33)

# IMPLEMENTACIÓN (#28/11/22 --> Javier y Laura)
* Usuario  (Versión 0.1.0)
* Peregrino (Versión 0.2.0)
* Agente (Versión 0.1.0)
* IU_Usuario  (Versión 0.1.0)
* ControlEnvioMensajes (Versión 0.2.0)
* IU_Peregrino  (Versión 0.1.0)
* Reseña  (Versión 0.1.0)
* IU_ManejoApp  (Versión 0.1.0)

Las clases IU_ManejoApp, IU_Usuario y IU_Peregrino son sólo para la aplicación de peregrino.

# PRUEBAS (#28/11/22 --> Enrique y Álvaro)
**No realizado**

