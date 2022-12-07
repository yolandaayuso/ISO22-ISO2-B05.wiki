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

# ANÁLISIS 


# DISEÑO (#07/12/22 --> Raúl y Yolanda)

Hemos realizado dos diagramas de clase: uno para la app del peregrino y otro para la app del servidor

Dividimos el de peregrino en tres paquetes, presentación_V6, dominio_V6, persistencia_V1.
En este caso, este diagrama es modificado en presentación, donde se añaden las funcionalidades necesarias para satisfacer el FR6. Se añade, dentro de la interfaz IU_ManejoApp, la función "submmitSolicitarReservaOferta()", que permitirá, la reserva de  una oferta concreta.  
Por otro lado, en domino se modifican las clases "Peregrino" y "ControlEnvioMensajes". Por su parte, en  la clase "Peregrino" se añade el método, "generarReserva", que como se puede decicir por su nombre, permitirá generar una reserva y almacenarla en la base de datos. Por último, en la clase "ControlEnvioMensajes" se añade las función "notificarSolicitudReserva", que se encargará de notificar al local afectado la realización de una reserva en su establecimiento.  


Respecto al diseño de la app del servidor, se mantiene igual que la app del peregrino en la versión V6 (exceptuando, que ésta no contiene presentación).

> **Issues**
[issue66](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/66)
[issue67](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/67)
# IMPLEMENTACIÓN 

# PRUEBAS
