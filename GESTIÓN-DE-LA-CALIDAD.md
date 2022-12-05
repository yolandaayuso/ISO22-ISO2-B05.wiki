Esta sección será dedicada a detallar las características de calidad que hemos incluido en nuestro proyecto.
Ello se ha decidido en la reunión (poner enlace reunión).


## 1.SEGURIDAD 
Debido a que la aplicación es utilizada por diferentes tipos de usuarios, se debe alcanzar un nivel de seguridad para evitar el uso incorrecto del software.  
Esto puede lograrse implementando un sistema de inicio de sesión, que diferenciaría entre administradores y clientes. Cada rol tendría restricciones de acceso a los componentes y datos del software con los que no deben trabajar, garantizando la confidencialidad y la integridad. Debe guardarse un registro de las acciones realizadas en el software en la base de datos principal, para garantizar la responsabilidad de cada persona que utilice el sistema; y cada usuario con permisos para ello podría consultar los cambios realizados sobre datos de clientes, campañas, iniciativas o políticas de descuento. 
Esto aumentaría el coste de su diseño e implementación, pero garantizaría un buen uso del sistema por parte de todos los usuarios.

 
## 2.CAPACIDAD DE USO. 
Creemos que sería interesante tener en cuenta ciertas características de la disciplina interacción persona-ordenador (IPO) para garantizar que toda persona que utilice nuestra aplicación disfrute de sus aportaciones. Así, dichos usuarios serían capaces de alcanzar un nivel de uso y conocimiento aceptable en el menor tiempo y esfuerzo posible debido a entre otras cosas a una interfaz estándar con todo tipo de ayudas y que aplique técnicas que favorezcan el empleo de la intuición frente al recuerdo. 
Para lograr dicho objetivo los miembros del proyecto (sobre todo los diseñadores) deberían especializarse en esta área de la informática, ayudándose también de aplicaciones ya distribuidas y guías de desarrollo (Guidelines) enfocadas al entorno en que trabajará nuestra creación.  
  
 
## 3.MANTENIBILIDAD 
Con vistas a futuras modificaciones, consultas, reutilizaciones o pruebas de alguna de las partes relacionadas con todo lo realizado en este proyecto (tanto por miembros del equipo como por personas ajenas a él), una característica de calidad que adquiere gran importancia es la mantenibilidad. 
La implementación de ella se traduciría en poner en práctica ciertos hábitos como la documentación de los pasos llevados a cabo o la modularización de cada uno de los fragmentos de código escrito que quedasen recogidos en una wiki como la ofrecida por la herramienta Git Hub que sirviese de memoria del proyecto pública. 
 

## 4.CORRECCIÓN FUNCIONAL 
Esta es otra característica de calidad que podríamos introducir en el sistema. Se refiere al grado en que se ha probado el sistema, con un alto grado de cobertura como prueba de la calidad del sistema. De hecho, tenemos que entender algo: tener una parte tapada no significa que esté libre de errores, sino que en realidad significa que es menos probable que los tenga. Es por ello que un alto grado de cobertura sobre un banco de pruebas sin errores suele ser garantía de la calidad del sistema. Para implementar la corrección funcional, necesitaríamos requisitos no funcionales como el desarrollo de un conjunto de pruebas inteligente con un número de casos de prueba lo suficientemente bajo, pero que nos permita probar prácticamente todo el sistema, por ejemplo, una prueba suite que tiene un grado de cobertura del 95%, podría implementarse para lograr la corrección funcional en el sistema. 
Esto también tendría algunos efectos secundarios, por ejemplo, si queremos implementar esta característica de calidad, probablemente el plan del proyecto UDP debería modificarse para incluir un poco más de tiempo para las pruebas, porque necesitamos obtener un alto grado de cobertura. 
