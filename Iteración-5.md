La iteración corresponde con el desarrollo del CDU 5 (Acceder a ofertas) y con el FR5 (Acceder a las ofertas disponibles a través de la aplicación).
Esta iteración trata de añadir la funcionalidad para que los peregrinos que utilicen la aplicación podrán visualizar las ofertas disponibles que les hayan propuesto los dueños de los negocios; así como obtener su información (qué se ofrece, cantidad de la misma, local asociado a ella, etc).

# REQUISITOS (#02/12/22 --> Raúl y Yolanda)


> **Issues**
[issue54](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/54)
[issue55](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/55)

# ANÁLISIS (#05/12/22 --> Enrique y Álvaro)

Para afrontar esta fase en función del caso de uso utilizado en esta iteración, pensamos en diferentes clases de análisis en función de la app destino:

App de los peregrinos: Se empleará una clase "boundary", para representar la interfaz que el usuario tendría al utilizar sistema; otra clase "control" que gestionará el envío de información que quiera manipularse; y una serie de clases "entity" que contendrán cada uno de los datos que quieren registrarse sobre las ofertas como su nombre, descripción, o local de origen (además de una clase específica que las guardará representando en sí una determinada oferta).

App del servidor: En este caso, salvo por la clase "boundary" anterior, el resto de ellas están presentes. En adición, se incluye unas clases "entity" con el objetivo de representar una base de datos para las ofertas manejadas en el propio servidor.

> **Issues**
[issue56](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/56)
[issue57](https://github.com/yolandaayuso/ISO22-ISO2-B05/issues/57)
