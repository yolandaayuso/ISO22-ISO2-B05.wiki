La iteración corresponde con el desarrollo del CDU 1 (Realizar login) y con el FR1 (Acceso a la aplicación con credenciales que los identifiquen). En esta iteración debe permitir el inicio de sesión con los credenciales correspondientes. 

# REQUISITOS **(#22/11/22 --> Raúl y Yolanda)**
En el FR1 el usuario, en nuestro caso el peregrino, debe ser capaz de: 
* Registrarse en caso de ser un nuevo usuario
* Iniciar sesión con usuario y contraseña
* Opción recuperar contraseña olvidada

Por otro lado, este FR1 en vista del servidor debería se capaz de: 
* Comprobar validez de credenciales 
* Enviar nueva contraseña al correo asociado al peregrino

El sistema debe validar estas credenciales a través de un servicio LDAP y creará una persona.

>Requisitos realizados en la versión 0.1 de PROYECTO.vpp de la iteración [Rama iteración 1](https://github.com/yolandaayuso/ISO22-ISO2-B05/tree/iteracion1).

> **Issues**
[issue20](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/20)
[issue21](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/21)


# ANÁLISIS **(#22/11/22 --> Enrique y Álvaro)**

Durante esta fase pensamos en la utilización de dos entidades como lo son el nombre de usuario y la contraseña para formar otra nueva: la entidad peregrino. Dichos atributos serán accedidos por una clase de control llamada que gestionará los datos del usuario y que, en el caso de la aplicación del cliente, se comunicará con su interfaz.

Por otro lado, en la aplicación del servidor se añade una entidad de persistencia que actuará como base de datos para las credenciales.

>Clases de análisis realizadas en la versión 0.2 de PROYECTO.vpp de la iteración [Rama iteración 1](https://github.com/yolandaayuso/ISO22-ISO2-B05/tree/iteracion1).

> **Issues**
[issue22](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/22)
[issue23](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/23)

# DISEÑO **(#23/11/22 --> Raúl y Yolanda)**

Para la fase de diseño decidimos hacer un diagrama de clases.

Hemos realizado dos diagramas de clase: uno para la app del peregrino y otro para la app del servidor

Dividimos el de peregrino en tres paquetes, presentación_V1, dominio_V1, persistencia_V1.

En presentación podemos encontrar la interfaz IU_Usuario.

En dominio podemos encontrar el ControlEnvioMensajes y  una clase para el usuario, que podrá ser un peregrino. En ella encontramos los datos de inicio de sesion, además de, el metódo para iniciar sesión(iniciarSesion) y otro adicional para recuperar la contraseña(recuperarContraseña)

En el del servidor, definimos sólo dominio_V1 y persistencia_V1.

>Clases de diseño realizadas en la versión 0.3 de PROYECTO.vpp de la iteración [Rama iteración 1](https://github.com/yolandaayuso/ISO22-ISO2-B05/tree/iteracion1).

> **Issues**
[issue24](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/24)
[issue25](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/25)

# IMPLEMENTACIÓN **(#23/11/22 --> Laura y Javier)**
Versiones de las clases requeridas (decididas en la [reunión 5](https://github.com/yolandaayuso/ISO22-ISO2-B05/wiki/DIARIO-DE-GRUPO#reuni%C3%B3n-5-22112022)):
* Usuario (Versión 0.1.0)
* Peregrino (Versión 0.1.0)
* Agente (Versión 0.1.0) 
* IU_Usuario (Versión 0.1.0)
* ControlEnvioMensajes (Versión 0.1.0)

La clase de IU_Usuario es necesaria sólo para la aplicación de peregrinos, debido a que la del servidor no tiene interfaz. Ambas aplicaciones tienen la version 0.1.0.

> **Issues**
[issue26](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/26)
[issue27](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/27)


# PRUEBAS (#24/11/22 --> Enrique y Álvaro)
**No realizado**