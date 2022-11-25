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
[issue22](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/28)
[issue23](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/29)

# ANÁLISIS (#24/11/22 --> Enrique y Álvaro)

Durante esta fase pensamos en la utilización de dos entidades como lo son el nombre de usuario y la contraseña para formar otra nueva: la entidad peregrino. Dichos atributos serán accedidos por una clase de control llamada que gestionará los datos del usuario y que, en el caso de la aplicación del cliente, se comunicará con su interfaz.

Por otro lado, en la aplicación del servidor se añade una entidad de persistencia que actuará como base de datos para las credenciales.

>Diagrama de clases de análisis realizadas en la versión 0.4 de PROYECTO.vpp de la [Rama iteración 2](https://github.com/yolandaayuso/ISO22-ISO2-B05/tree/iteracion2).

> **Issues**
[issue22](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/30)
[issue23](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/31)

# DISEÑO (#25/11/22 --> Raúl y Yolanda)

> **Issues**
[issue22](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/32)
[issue23](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/33)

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

# PRUEBAS

No realizado

