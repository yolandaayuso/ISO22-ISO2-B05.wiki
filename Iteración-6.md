La iteración corresponde con el desarrollo del CDU 6 (Reservar oferta) y con el FR6 (Aceptar y reservar las ofertas disponibles).
Esta iteración trata de añadir la funcionalidad para que los peregrinos tengan la posibilidad de aceptar las propuestas que consideren convenientes de entre las que recibió en el FR5. Para ello, además deberán elegir el horario de asistencia disponible que sea de su agrado.

# REQUISITOS (#07/12/22 --> Raúl y Yolanda)

En el FR6 el usuario, en nuestro caso el peregrino, debe ser capaz de:
* Aceptar una oferta disponible  
* Elegir horario de asistencia al local  

Por otro lado, este FR6 en vista del servidor debería se capaz de:
* Almacenar las reservas junto al usuario que las realizó.   
* Notificar dichas reservas a sus respectivos establecimientos ofertantes. 

>Diagrama de requisitos y de casos de uso realizados en la versión 0.16 de PROYECTO.vpp de la [Rama iteración 4](https://github.com/yolandaayuso/ISO22-ISO2-B05/blob/iteracion6/PROYECTO_IT6.vpp).

> **Issues**
[issue62](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/62)
[issue63](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/63)

# ANÁLISIS (#07/12/22 --> Enrique y Álvaro)

Para afrontar esta fase en función del caso de uso utilizado en esta iteración, pensamos en diferentes clases de análisis en función de la app destino:

App de los peregrinos: Se empleará una clase "boundary", para representar la interfaz que el usuario tendría al utilizar sistema; otra clase "control" que gestionará el envío de información que quiera manipularse; y una serie de clases "entity" que contendrán cada uno de los datos que quieren registrarse sobre las ofertas como su nombre, descripción, o local de origen (además de una clase específica que las guardará representando en sí una determinada oferta). Por otro lado, existirá a su vez unas clases "entity" destinadas a la representación de la reserva de una determinada oferta, junto a atributos tales como la hora y fecha seleccionada.

App del servidor: En este caso, salvo por la clase "boundary" anterior, el resto de ellas están presentes. En adición, se incluye una clase "entity" con el objetivo de representar una base de datos para las reservas de ofertas manejadas en el propio servidor.

[issue64](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/64)
[issue65](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/65)


# DISEÑO (#07/12/22 --> Raúl y Yolanda)

Hemos realizado dos diagramas de clase: uno para la app del peregrino y otro para la app del servidor

Dividimos el de peregrino en tres paquetes, presentación_V6, dominio_V6, persistencia_V1.
En este caso, este diagrama es modificado en presentación, donde se añaden las funcionalidades necesarias para satisfacer el FR6. Se añade, dentro de la interfaz IU_ManejoApp, la función "submmitSolicitarReservaOferta()", que permitirá, la reserva de  una oferta concreta.  
Por otro lado, en domino se modifican las clases "Peregrino" y "ControlEnvioMensajes". Por su parte, en  la clase "Peregrino" se añade el método, "generarReserva", que como se puede decicir por su nombre, permitirá generar una reserva y almacenarla en la base de datos. Por último, en la clase "ControlEnvioMensajes" se añade las función "notificarSolicitudReserva", que se encargará de notificar al local afectado la realización de una reserva en su establecimiento.  


Respecto al diseño de la app del servidor, se mantiene igual que la app del peregrino en la versión V6 (exceptuando, que ésta no contiene presentación).

> **Issues**
[issue66](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/66)
[issue67](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/67)

# IMPLEMENTACIÓN (#08/12/22 --> Laura y Javier)

**Clases y versiones utilizadas**
* Usuario  (Versión 0.1.0)
* Peregrino (Versión 0.6.0)
* Agente  (Versión 0.1.0)
* ControlEnvioMensajes (Versión 0.5.0)
* Oferta  (Versión 0.1.0)
* IU_ManejoApp (Versión 0.5.0)
* IU_Peregrino (Versión 0.3.0)
* IU_Usuario (Versión 0.1.0)

Estas últimas 3 clases sólo serán usadas en la aplicación del peregrino.

> **Issues**
[issue68](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/68)
[issue69](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/69)


# PRUEBAS (#08/12/22 --> Enrique y Álvaro)

Realizado en [it6 testing](https://github.com/yolandaayuso/ISO22-ISO2-B05/blob/iteracion6/PILGRIMFY_Testing_it6.zip)

> **Issues**
[issue72](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/72)
[issue73](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/73)
