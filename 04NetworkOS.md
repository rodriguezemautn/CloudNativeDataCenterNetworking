# CAPÍTULO 4: Opciones de Sistemas Operativos de Red

*"Todos los modelos están equivocados, pero algunos son útiles."*
—George E.P. Box

*"Todos los sistemas operativos apestan, pero Linux apesta menos."*
—Linus Torvalds

La ruptura en el corazón de las redes de centros de datos nativos de la nube fue diseñada por los operadores de red insatisfechos con el grado de control que los proveedores estaban dispuestos a ceder. Cada vez que ocurre una ruptura, las posibilidades parecen ilimitadas, y hay una tendencia natural a explorar nuevas ideas y formas de ser que no parecían posibles antes. Pero después de un tiempo, nos damos cuenta de que algunas de las viejas formas de ser eran realmente buenas. Solo porque no nos gustaba ver otro episodio de Los Expedientes X con pizza cada viernes por la noche no significaba que la pizza fuera el problema. No necesitamos desechar las cosas que funcionan junto con las que no funcionan.

Así fue que la evolución de las aplicaciones modernas de big data y nativas de la nube dio lugar a un conjunto completamente nuevo de ideas sobre cómo hacer redes. Algunas nacieron de la necesidad del momento, algunas eran realmente requisitos fundamentales, y algunas aún están probando su valía en el nuevo mundo. En este capítulo, seguimos las posibilidades y modelos explorados por la mitad del software (¿la mejor mitad?) de la desagregación de red.

El capítulo tiene como objetivo ayudarte a responder preguntas como las siguientes:

• ¿Cuáles son los requisitos principales de un NOS nativo de la nube?
• ¿Qué son OpenFlow y las redes definidas por software? ¿Dónde tienen sentido y dónde no?
• ¿Cuáles son las posibles opciones para un NOS en una caja desagregada?
• ¿Cómo se comparan los modelos con los requisitos del NOS nativo de la nube?

## Requisitos de un Dispositivo de Red

En el espíritu de Hobbes, el estado del NOS alrededor de 2010 podría resumirse como: propietario, manual e integrado. El NOS fue diseñado en torno a la idea de que los dispositivos de red eran appliances y, por lo tanto, el NOS tenía que funcionar muy parecido a un OS integrado, incluida la operación manual. Lo que esto significaba era que el NOS se interponía en el camino de todo lo que los operadores de centros de datos nativos de la nube querían. James Hamilton, un arquitecto clave de Amazon Web Services (AWS), escribió una publicación de blog muy leída titulada "Datacenter Networks Are in my Way" discutiendo estos problemas.

Los operadores que compraban equipos a gran escala eran extremadamente conscientes de los costos: el costo tanto del equipo como del costo de operarlo a escala. Para controlar el costo de ejecutar la red, los operadores querían cambiar el modelo de operaciones. Así, un factor principal que distingue una infraestructura de red nativa de la nube de modelos anteriores es el enfoque en operaciones eficientes. En otras palabras, reducir la carga de gestionar dispositivos de red. La otra característica distintiva es el enfoque en la agilidad: velocidad de innovación, velocidad de mantenimiento y actualizaciones, y la velocidad con la que se pueden desplegar nuevos servicios y dispositivos. De estas dos necesidades surgieron los siguientes requisitos de cualquier dispositivo de red en la era nativa de la nube:

### Programabilidad del dispositivo
Para operaciones eficientes que puedan escalar, la automatización es un requisito clave. La automatización se logra haciendo que tanto la configuración del dispositivo como el monitoreo del dispositivo sean programables.

### Capacidad de ejecutar aplicaciones de terceros
Esto incluye ejecutar agentes de configuración y monitoreo que no dependan de modelos anticuados proporcionados por los proveedores de switches. También incluye escribir y ejecutar scripts definidos por el operador en lenguajes de programación modernos como Python. Algunos prefieren ejecutar estas aplicaciones de terceros como aplicaciones en contenedores, principalmente para aislar y contener una aplicación de terceros que se comporte mal.

### Capacidad de reemplazar componentes suministrados por el proveedor con sus equivalentes
Un ejemplo de este requisito es reemplazar la suite de enrutamiento suministrada por el proveedor con una versión de código abierto. Este es un requisito menos común para la mayoría de los operadores de red, pero es esencial para muchos operadores de mayor escala para probar nuevas ideas que podrían resolver problemas específicos de sus redes. Esto también es algo que los investigadores en el ámbito académico querrían. Durante mucho tiempo, el ámbito académico ha tenido muy poco que contribuir a las tres capas más bajas del stack de redes, incluidas las innovaciones de protocolos de enrutamiento. La red era algo con lo que innovabas alrededor en lugar de con ella. El objetivo de este requisito era abrir las capas inferiores para permitir que partes distintas a los proveedores hicieran contribuciones relevantes en redes. Como ejemplo de la innovación que puede resultar, imagina el diseño, prueba y despliegue de nuevos algoritmos de optimización de rutas o protocolos de enrutamiento.

### Capacidad para que el operador corrija errores en el código
Esto permite a los operadores adaptarse a su entorno y necesidades tan rápido como quieran, no solo tan rápido como el proveedor puede.

En otras palabras, el dispositivo de red debe comportarse más como una plataforma de servidor que como la caja integrada o appliance especializado que había sido durante mucho tiempo.

## El Surgimiento de las Redes Definidas por Software y OpenFlow

La primera salva en la búsqueda de un mejor modelo operativo vino del ámbito académico, que estaba luchando contra un problema diferente. La comunidad de investigación en redes enfrentaba un problema aparentemente insuperable: cómo realizar investigación útil con un switch integrado verticalmente compuesto de silicio de conmutación propietario y un NOS que no fue diseñado para ser una plataforma. Ni los proveedores de red ni los operadores de red permitirían que se ejecutara código arbitrario en el switch. Entonces los académicos idearon una respuesta que esperaban superaría estos problemas. Su respuesta, expresada en el influyente paper de OpenFlow, se basaba en las siguientes ideas:

• Usar las tablas de flujo disponibles en la mayoría del silicio de conmutación de paquetes para determinar el procesamiento de paquetes. Esto permitiría a los investigadores dictar un comportamiento novedoso de reenvío de paquetes.

• Permitir el particionamiento de la tabla de flujo para permitir a los operadores ejecutar datos de producción e investigación en la misma caja. Esto permitiría a los investigadores probar ideas novedosas en redes reales sin interferir con el tráfico de producción.

• Definir un nuevo protocolo para permitir que el software ejecutándose remotamente programe estas tablas de flujo e intercambie otras piezas de información. Esto permitiría a los investigadores programar remotamente las tablas de flujo, eliminando la necesidad de ejecutar software en el switch mismo, evitando así el modelo de no-plataforma de los sistemas operativos de red de switches de ese entonces.

Las tablas de flujo (usualmente llamadas tablas de Lista de Control de Acceso en la mayoría de la literatura de switches) son tablas de búsqueda que usan al menos los siguientes campos en su clave de búsqueda: direcciones IP de origen y destino, el tipo de protocolo de Capa 4 (L4) (Protocolo de Control de Transmisión [TCP], Protocolo de Datagramas de Usuario [UDP], etc.), y los puertos de origen y destino L4 (puertos TCP/UDP). El resultado de la búsqueda podría ser una de las siguientes acciones:

• Reenviar el paquete a un destino diferente al proporcionado por el enrutamiento IP o el bridging
• Descartar el paquete
• Realizar acciones adicionales como conteo, Traducción de Direcciones de Red (NAT), y así sucesivamente.

El nodo que programa remotamente las tablas de flujo se llama el **controlador**. El controlador ejecuta software para determinar cómo programar las tablas de flujo, y programa los nodos OpenFlow. Por ejemplo, el controlador podría ejecutar un protocolo de enrutamiento tradicional y configurar las tablas de flujo para usar solo la dirección IP de destino del paquete, causando que el nodo OpenFlow individual funcione como un router tradicional. Pero como el protocolo de enrutamiento no es una aplicación distribuida—una aplicación ejecutándose en múltiples nodos con cada nodo decidiendo independientemente el contenido de la tabla de enrutamiento local—los investigadores podrían crear nuevos algoritmos de reenvío de rutas sin ningún soporte del proveedor del switch. Además, los investigadores también podrían probar comportamientos de reenvío de paquetes completamente nuevos muy diferentes del enrutamiento IP tradicional.

Esta separación del plano de datos (el comportamiento de reenvío de paquetes) y el plano de control (el software que determina la población de las tablas que gobiernan el reenvío de paquetes) permitiría a los investigadores hacer cambios al plano de control desde la comodidad de un OS de servidor. El NOS simplemente gestionaría recursos locales al dispositivo. Basado en los comandos del protocolo enviados por el programa del plano de control, el NOS en el dispositivo local actualizaría las tablas de flujo.

Este modelo de red, teniendo un plano de control central y un plano de datos distribuido, se conoció como **redes definidas por software (SDN)**. La idea era hacer de las tablas de flujo una abstracción de software universal del comportamiento de reenvío construido en el hardware de silicio de conmutación. Este fue un nuevo enfoque para abrir el mundo específico del proveedor de las redes.

## Más Detalles sobre SDN y OpenFlow

La Figura 4-1 muestra los dos componentes centrales de un switch con SDN. La Figura 4-1(a) muestra cómo OpenFlow gestiona una red ejecutada por dispositivos con tablas de flujo que gobiernan el reenvío de paquetes, como se muestra en la Figura 4-1(b).

![alt text]({FD9B67CB-73B0-41C9-A8B5-30FE51420FB4}.png)
**Figura 4-1. OpenFlow y SDN**

La Figura 4-1(a) muestra que la configuración y el monitoreo se pueden hacer en un lugar central. El operador de red tiene una vista omnisciente de toda la red. La esperanza era que este modelo también aliviara a los operadores de red de tratar de traducir su comportamiento deseado a nivel de red en configuración específica de cada caja.

La Figura 4-1(b) muestra que el silicio de conmutación puede ser bastante simple con OpenFlow. Las tablas de flujo originales consistían en solo un puñado de campos. Para permitir ideas interesantes, los defensores de OpenFlow querían hacer la clave de búsqueda de la tabla de flujo muy genérica: solo incluir todos los campos del encabezado del paquete hasta un tamaño específico—digamos los primeros 40 u 80 bytes. Un ejemplo de este enfoque que se citaba a menudo era el soporte automático para nuevos encabezados de paquetes, como nuevos encabezados de túnel. Discutimos túneles en más detalle en el Capítulo 6, pero para el propósito de esta discusión, asume que el encabezado del túnel es un nuevo encabezado de paquete insertado antes de un encabezado de paquete existente como el encabezado IP. Porque la búsqueda involucraba todos los bytes en el paquete hasta cierta longitud, la búsqueda en tabla obviamente podría manejar la presencia de estos encabezados de túnel, u otros nuevos encabezados de paquetes, si se programara para reconocerlos.

Las tablas de flujo en el silicio de conmutación tradicional eran bastante pequeñas comparadas con las tablas de enrutamiento o bridging. Era bastante costoso construir silicio con tablas de flujo muy grandes. Entonces el paper de OpenFlow también sugirió no prepoblar las tablas de flujo, sino usarlas como un cache. Si no había coincidencia para un paquete en la tabla de flujo, enviar el paquete al controlador. El controlador central consultaría sus tablas de software para determinar el comportamiento apropiado para el paquete y también programar la tabla de flujo para que los paquetes subsecuentes para este flujo no se enviaran al controlador central.

## FoRCES

Lo que poca gente sabe sobre SDN es que la separación de los planos de control y datos era una idea perseguida en el mismo organismo que estandariza los protocolos de enrutamiento distribuido, el IETF. Había un grupo de trabajo dentro del IETF llamado Separación de Elementos de Reenvío y Control (FoRCES). Un componente clave del stack de redes de Linux, la API Netlink, es una de las salidas del grupo de trabajo FoRCES. Recuerdo algunas conversaciones iniciales alrededor de FoRCES. Un ex colega mío incluso estaba trabajando en esto en Intel. Pero la idea nunca obtuvo tracción, ni con los proveedores ni con los operadores.

## El Problema con OpenFlow

OpenFlow se encontró con problemas casi inmediatamente desde el principio. El modelo simple de búsqueda en tabla de flujo realmente no funcionaba ni siquiera con enrutamiento simple porque no manejaba ECMP (introducido en "Enrutamiento como el Modelo de Interconexión Fundamental" en la página 22). En el lado del plano de control, enviar el primer paquete de cada nuevo flujo a un plano de control central no escalaba. Estos eran ambos problemas fundamentales. En el mundo de las redes, la idea de enviar el primer paquete de un flujo al plano de control ya había sido explorada en varios productos comerciales y se consideró un fracaso. Esto era porque no escalaban, y los caches se degradaban mucho más frecuentemente de lo que los desarrolladores originalmente anticipaban.

Los problemas no terminaron ahí. La conmutación de paquetes involucra mucha más complejidad que una simple búsqueda en tabla de flujo. Se buscan múltiples tablas, y a veces la misma tabla se busca múltiples veces para determinar el comportamiento de conmutación de paquetes. ¿Cómo controlarías la capacidad de decrementar un TTL, o no, para realizar checksums en el encabezado IP, manejar virtualización de red, y así sucesivamente? La invalidación de tablas de flujo era otro problema. ¿Cuándo debería el controlador decidir remover un flujo? La respuesta no siempre era directa.

Para manejar todo esto y el hecho de que una tabla de flujo simple no es suficiente, OpenFlow 1.0 se actualizó a la versión 1.1, que era tan compleja que ningún proveedor de silicio de conmutación de paquetes sabía cómo soportarla. De eso surgió la versión 1.2, que era un poco más pragmática. Los diseñadores también revisaron el plano de control para prepoblar las tablas de búsqueda y no requerían enviar el primer paquete a un controlador. Pero la mayoría de los operadores de red habían comenzado a perder interés en este punto. Como punto de datos, alrededor de 2013, cuando comencé a hablar con clientes como empleado de Cumulus Networks, OpenFlow y SDN era todo sobre lo que me preguntaban. Un año y medio o dos años después, raramente salía el tema. Tampoco lo vi surgir con operadores con los que hablé que no eran clientes de Cumulus.

OpenFlow no tuvo tanto éxito como su publicidad había indicado por al menos las siguientes razones:

• OpenFlow confluyó múltiples problemas en uno. La programabilidad que los usuarios deseaban era para constructos como configuración y estadísticas. OpenFlow presentó una abstracción completamente diferente y requirió reinventar demasiado para resolver este problema.

• La implementación en silicio de las tablas de flujo no podía escalar de manera económica comparada con las tablas de enrutamiento y bridging.

• A los operadores de centros de datos no les importaban las preguntas de investigación como si reenviar todos los paquetes con un TTL de 62 o 12 diferentemente de otros paquetes, o cómo realizar una búsqueda basada en 32 bits de una dirección IPv4 combinada con los 12 bits inferiores de una dirección MAC.

• Los modelos de abstracción de OpenFlow eran o demasiado limitantes o demasiado sueltos. Y como otros intentos de modelar comportamiento, como el Protocolo Simple de Gestión de Red (SNMP), estos intentos terminaron con más vendor lock-in en lugar de menos. Dos controladores SDN diferentes programarían las tablas OpenFlow muy diferentemente. En consecuencia, después de que elegías un proveedor para un controlador, realmente no podías cambiar fácilmente de proveedores.

• Finalmente, la gente se dio cuenta de que OpenFlow presentaba una mentalidad muy diferente del modelo clásico de redes de enrutamiento y bridging, y por lo tanto un nivel de madurez más bajo. Internet, la red más grande del mundo, ya funcionaba bastante bien (aunque no sin su parte de problemas). La gente no veía el beneficio de desechar lo que funcionaba bien (protocolos de enrutamiento distribuido) junto con lo que no funcionaba (la incapacidad de acceder programáticamente al switch).

### Mi Perspectiva sobre las Limitaciones de OpenFlow

OpenFlow acababa de salir y estaba obteniendo mucha atención. Yo junto con algunos otros fuimos invitados a visitar un gran operador de red para explicar nuestra posición sobre OpenFlow, porque este cliente estaba muy interesado en el potencial de OpenFlow. Estos eran aún los días de OpenFlow 1.0. Entonces era fácil criticar OpenFlow. Les dijimos a los ejecutivos senior e ingenieros en esta reunión que abordaríamos sus preocupaciones con un mejor OpenFlow que OpenFlow. Todos estaban muy contentos, se habló de pruebas, problema resuelto. En ese punto, planteé una pregunta: "Imaginen que tienen lo que les estamos prometiendo en sus laboratorios hoy. ¿Cómo lo usarían? ¿Cuál sería su primer objetivo al probarlo?" Una de las personas senior en la reunión dijo: "Oh Dinesh, es bastante simple. Lo usaría para configurar VLANs y recuperar estadísticas de las interfaces." Recuerdo una sensación distinta de caerme de mi silla. Le pedí que explicara un poco más porque me sentía claramente equivocado sobre lo que estaba diciendo. Fue en esa reunión que me di cuenta del dolor de los operadores de red debido a la falta de programabilidad y la escasez de SNMP. Metafóricamente, el cliente carecía de un abrelatas pero estaba pidiendo un martillo neumático.

Cuando comencé a escuchar ecos similares de otros clientes y operadores, mi sentimiento de que OpenFlow era la herramienta equivocada se volvió más firme.

## OVS

Open Virtual Switch (OVS) es una implementación de código abierto bien considerada del switch OpenFlow en Linux. ovs-vswitchd es la aplicación de espacio de usuario que implementa el switch OpenFlow, que incluye las tablas de flujo y acciones OpenFlow. No usa las tablas de búsqueda o la lógica de reenvío de paquetes del kernel de Linux. Entonces ovs-vswitchd reimplementa mucho código estándar como Protocolo de Resolución de Direcciones (ARP), IP y Conmutación de Etiquetas Multiprotocolo (MPLS). Las tablas de flujo en ovs-vswitchd son típicamente programadas por un controlador OpenFlow. Al momento de escribir esto, OVS estaba en la versión 2.11.90 y soporta la versión 1.5 del protocolo OpenFlow. El sitio web proporciona más detalles sobre todo esto. El uso de OVS es el uso más extendido de OpenFlow que he encontrado.

OVS viene con un componente llamado servidor OVSDB o simplemente OVSDB, que se usa para configurar y consultar OVS mismo. El controlador OpenFlow puede consultar el estado de OVS a través de OVSDB usando el esquema exportado por el servidor OVSDB para tales consultas. La especificación OVSDB ha sido publicada como RFC 7047 por el IETF. La Figura 4-2 muestra la relación entre el controlador OpenFlow, OVSDB y OVS.

![alt text]({A10364CB-EF84-49EE-904E-59FD457806F3}.png)
**Figura 4-2. Componentes de OVS y controlador OpenFlow**

OVSDB también es usado por proveedores de hipervisor y OpenStack para configurar OVS con información sobre las VMs o endpoints que controlan en switches de hardware. Por ejemplo, este último enfoque se usa para integrar soluciones tipo SDN que configuran OVS en hipervisores con servidores bare-metal que se comunican con las VMs hospedadas por los hipervisores. En tal modelo, el proveedor del NOS del switch suministra una implementación OVSDB que traduce la configuración especificada por OVSDB en su equivalente NOS y en el estado del silicio de conmutación. NSX de VMware es un usuario prominente de OVSDB. Switches de varios proveedores prominentes, viejos y nuevos, soportan tal versión de OVSDB para obtener su switch certificado para uso con NSX.

Puedes configurar OVS para usar el Kit de Desarrollo de Ruta de Datos (DPDK) de Intel para realizar procesamiento de paquetes de alta velocidad en espacio de usuario.

## El Efecto de SDN y OpenFlow en la Desagregación de Red

OpenFlow y los tambores de SDN continúan sonando. De ninguna manera están moribundos. En algunos dominios como redes de área amplia (WANs), la introducción de WAN definida por software (SD-WAN) ha sido bastante exitosa porque sí presentó un modelo que era más simple que los que reemplazó. También, como un modelo de optimización de tráfico global en la WAN, era más simple y más fácil de usar y desplegar que el complicado modelo RSVP-TE. Otros han ideado un SDN basado en BGP. Aquí, BGP se usa en lugar de OpenFlow como el mecanismo para comunicar información de ruta para cambiar la ruta de ciertos flujos, no cada flujo. Otro caso de uso es como controlador de overlay de virtualización de red como el producto NSX de VMware.

Pero dentro del centro de datos, como método para reemplazar protocolos de enrutamiento distribuido con un plano de control centralizado y un switch con tablas de búsqueda definidas por OpenFlow, mis observaciones indican que no ha sido exitoso. Fuera de un puñado de operadores, raramente he encontrado este modelo para construir infraestructura de red de centro de datos.

Los autores de OpenFlow no estaban tratando de resolver los problemas del centro de datos nativo de la nube o de redes desagregadas. Su promesa de proporcionar algo como un dispositivo de red programable intrigó a muchas personas y las atrajo por el camino de OpenFlow.

Pero SDN enturbiaron bastante las aguas de la desagregación de red. Primero, hizo que muchos operadores de red pensaran que todas sus habilidades adquiridas durante muchos años a través de certificaciones y práctica—habilidades en protocolos de enrutamiento distribuido y bridging—iban a volverse obsoletas. Luego, los proveedores de switches tradicionales usaron esta idea de programación para decir que los operadores de red tenían que aprender codificación y convertirse en desarrolladores para operar redes basadas en SDN. Esto hizo que muchos de ellos fueran reacios a siquiera considerar la desagregación de red. Y conozco a otros operadores que pasaron mucho tiempo tratando de ejecutar experimentos de prueba de concepto (PoC) para verificar la viabilidad de OpenFlow y SDN en la construcción de una red de centro de datos, antes de rendirse y correr de vuelta al abrazo cálido de los proveedores de red tradicionales. Además, muchos de los proveedores que surgieron alrededor del uso de SDN para controlar la infraestructura de red de centro de datos soportaban solo bridging, que, como discutimos, no escala.

## Modelos de Diseño de NOS

Si OpenFlow y SDN realmente no despegaron como se predijo, ¿cuál es la respuesta al NOS en un mundo desagregado? Extrañamente, el paper de OpenFlow aludió a un enfoque diferente, pero lo rechazó como impracticable. Del paper:

> Un enfoque—que no tomamos—es persuadir a los proveedores de equipos comerciales de "marca reconocida" para que proporcionen una plataforma abierta, programable y virtualizada en sus switches y routers para que los investigadores puedan desplegar nuevos protocolos.

¡Ay, el cliché del camino no tomado—otra vez! Examinemos los varios modelos de NOS en boga. Comenzamos mirando las partes que son comunes antes de examinar las partes que son diferentes.

Aquí están los dos elementos comunes en todos los sistemas operativos de red modernos:

### Linux
Esta es la base del OS para casi todos los NOS. Por base del OS, me refiero a la parte que hace gestión de procesos y memoria y E/S de dispositivos que no son de red, principalmente almacenamiento.

### Procesadores Intel x86/ARM
Un NOS necesita una CPU para ejecutarse. Intel y ARM son las arquitecturas de CPU más comunes para switches. ARM es la familia de procesadores más común usada en switches de gama baja: aquellos que tienen puertos Ethernet 1GbE o menores. Los switches de 10GbE y velocidades superiores que usan Intel son típicamente procesadores de doble núcleo con dos a ocho gigabytes de memoria.

Estos dos elementos se pueden encontrar tanto en los nuevos sistemas operativos de red desagregados como en los proveedores de switches de centros de datos tradicionales. El holdout más conocido de esta combinación es Juniper, cuyo Junos OS usa FreeBSD en lugar de Linux como su OS base. Sin embargo, la próxima generación de Junos, llamada Junos OS Evolved, se ejecuta en Linux en lugar de FreeBSD.

Un OS actúa como el moderador entre recursos y las aplicaciones que quieren usar esos recursos. Por ejemplo, la CPU es un recurso, y el acceso a ella por diferentes aplicaciones es controlado por la programación de procesos dentro del OS.

Cada OS tiene un espacio de usuario y un espacio de kernel, distinguidos principalmente por el acceso a memoria protegida. El software en espacio de kernel, excepto por los controladores de dispositivos, tiene acceso completo a todos los recursos de hardware y software. En el espacio de usuario, cada proceso tiene acceso solo a su propio espacio de memoria privado; cualquier otra cosa requiere una solicitud al kernel. Esta separación es reforzada por la CPU misma a través de anillos de protección o dominios proporcionados por la CPU. Un OS también proporciona una Interfaz de Programación de Aplicaciones (API) estándar para permitir a las aplicaciones solicitar, usar y liberar recursos.

En cualquier switch, desagregado o no, el complejo de CPU está conectado al silicio de conmutación de paquetes, el puerto Ethernet de gestión, almacenamiento, y así sucesivamente, como se muestra en la Figura 4-3.

![alt text]({6468711B-D121-4888-A825-6028E7DFC09A}.png)
**Figura 4-3. CPU y silicio de conmutación de paquetes en un complejo de switch**

El silicio de conmutación de paquetes está conectado a la CPU a través de un bus de entrada/salida periférico, usualmente PCI express (Interconexión de Componentes Periféricos). El ancho de banda de interconexión entre el silicio de conmutación de paquetes y el complejo de CPU es solo una fracción de la capacidad del silicio de conmutación. Por ejemplo, un silicio de conmutación común disponible circa 2018 tiene 32 puertos de 100GbE, lo que suma 3.2 Terabits por segundo. Sin embargo, el ancho de banda de interconexión varía entre 400 Mbps y como máximo 100 Gbps, aunque raramente alcanza el límite superior.

Las tareas principales de un NOS son ejecutar protocolos de control y gestión, mantener estado adicional como contadores, y configurar el silicio de conmutación de paquetes para reenviar paquetes. Excepto cuando se usa OpenFlow, el NOS en un switch no está en la ruta de reenvío de paquetes. Una pequeña cantidad de tráfico está destinada al switch mismo, y esos son manejados por el NOS. Los paquetes destinados al switch son usualmente paquetes del plano de control, como aquellos enviados por un protocolo de enrutamiento o protocolo de bridging. El otro tipo de paquete que el NOS ve consiste en paquetes erróneos, para los cuales debe generar paquetes de mensaje de error.

Así, el NOS en el switch ve un porcentaje minúsculo del ancho de banda total soportado por el silicio de conmutación de paquetes. Por ejemplo, el NOS podría procesar como máximo 150,000 paquetes por segundo, mientras que el silicio de conmutación estará procesando más de 5 mil millones de paquetes por segundo. El NOS usa policers para limitar la velocidad del tráfico que lo golpea y prioriza el tráfico del protocolo de control sobre los otros. Esto asegura que el NOS nunca se vea abrumado por paquetes enviados a él.

Sin embargo, los sistemas operativos de red modernos difieren en las siguientes áreas, cada una de las cuales se examina en las próximas secciones:

• Ubicación del estado de red del switch
• Implementación del controlador del silicio de conmutación
• Modelo de programación

Cada una de estas piezas afecta el grado de control que un ingeniero o arquitecto de red puede ejercer. Las primeras dos consideraciones están interconectadas, pero las he separado para resaltar el efecto de cada una en el operador de red. Además, una solución elegida para una de estas consideraciones no necesariamente dicta la respuesta a las otras. Concluiremos la comparación viendo cómo cada una de las opciones aborda los requisitos presentados en "Requisitos de un Dispositivo de Red" en la página 54.

## Ubicación del Estado de Red del Switch

El estado de red del switch representa todo lo asociado con el reenvío de paquetes en el switch, desde las tablas de búsqueda hasta las Listas de Control de Acceso (ACLs) hasta los contadores. Esta pieza es importante de entender porque define en gran medida cómo funcionan las aplicaciones de terceros en el NOS.

Hay tres modelos principales para esto.

### Modelo de espacio de usuario específico del proveedor
El modelo más común al momento de escribir esto almacena el estado de red solo en software específico del NOS-proveedor en el espacio de usuario. En otras palabras, la fuente última de verdad en el NOS en tal modelo es el software específico del proveedor. En este modelo, el stack de protocolo de control suministrado por el proveedor escribe directamente a este almacén de datos específico del proveedor. NX-OS de Cisco y los sistemas operativos de red basados en DPDK implementan este modelo.

### Modelo híbrido
El segundo modelo, que es el modelo híbrido, es una variación del primer modelo. La fuente última de verdad en estos casos es la misma que el primer modelo, el stack específico del proveedor del espacio de usuario del proveedor. Sin embargo, el NOS también sincroniza partes de este estado con las partes equivalentes en el kernel. Por ejemplo, en este modelo, el NOS sincroniza la tabla de enrutamiento con la tabla de enrutamiento del kernel. Solo un subconjunto del estado total se sincroniza. Por ejemplo, conozco un NOS que sincroniza todo excepto el estado de bridging. Otro NOS sincroniza solo las interfaces y el estado de enrutamiento IP, incluido el estado ARP/ND. El resto no se sincronizan en el kernel. En la mayoría de los casos, los proveedores también sincronizan cambios en la otra dirección: cualquier cambio hecho al kernel en esas estructuras también se reflejan en el stack propietario del proveedor.

¿Entonces hay una justificación detrás de qué estados se sincronizan, por qué esos y no los otros? He escuchado diferentes razones de diferentes proveedores de NOS. Algunos proveedores de NOS tratan el silicio de conmutación como el único reenviador de paquetes en el sistema. Cuando la CPU envía un paquete al silicio de conmutación, espera que ese chip se comporte muy parecido a si el paquete entrara en un puerto del silicio de conmutación, y reenvíe el paquete en hardware; lo mismo se asume en la dirección inversa. Entonces el único estado que se sincroniza es lo que sea necesario para preservar esta ilusión. De esta manera, el único modelo de reenvío de paquetes usado es el modelo del silicio de conmutación. En otros casos, el blob de espacio de usuario del proveedor se sincroniza con el estado del kernel solo en la medida en que permite a ciertos operadores de red de gran escala que usan solo funciones de enrutamiento escribir sus propias aplicaciones encima de tal NOS. Esto se hace principalmente para retener (o adquirir) el negocio de tales operadores de red de gran escala.

En cualquier caso, las aplicaciones proporcionadas por el proveedor, como suites de protocolo de control, actualizan el estado directamente en la parte del espacio de usuario específico del proveedor en lugar del kernel. EOS (Sistema Operativo Extensible) de Arista, SONiC de Microsoft, OcNOS de IP Infusion, OpenSwitch de Dell, y muchos otros siguen este modelo híbrido, aunque cada uno difiere en qué partes se sincronizan con el kernel.

### Modelo de kernel completo
El tercer modelo, uno que es relativamente nuevo, es usar las estructuras de datos del kernel de Linux como la fuente última de verdad del estado de red. El kernel hoy soporta casi todos los constructos críticos relevantes para la infraestructura de red de centro de datos, como IPv4, IPv6, virtualización de red y switches lógicos. Porque el reenvío de paquetes está sucediendo en el silicio de conmutación, este modelo requiere sincronizar contadores y otro estado del silicio con el estado equivalente en el kernel. Estoy asumiendo que en este modelo, el proveedor del NOS no usa ninguna llamada API de Linux no estándar para realizar cualquiera de las funciones requeridas. Cumulus Linux es el proveedor principal de NOS detrás de este modelo.

En algún nivel, puedes argumentar que la mayoría de los proveedores siguen el modelo híbrido, incluso uno como Cumulus, porque no todo del silicio de conmutación está siempre disponible en el kernel de Linux. Sin embargo, la discusión aquí es sobre la filosofía general del modelo en lugar del estado de una implementación en un punto particular del tiempo. El kernel de Linux es sofisticado, maduro y evoluciona continuamente a través del trabajo de una comunidad vibrante.

Consideremos ahora qué modelos permiten cuando quieres ejecutar una aplicación de terceros en el switch mismo. El modelo de espacio de usuario específico del proveedor requiere modificaciones a la aplicación para usar la API del proveedor del NOS. Incluso aplicaciones simples de todos los días como ping y Secure Shell (SSH) necesitan ser modificadas para trabajar en tal NOS. El modelo de kernel funcionará con cualquier aplicación escrita para trabajar con la API estándar de Linux. Por ejemplo, investigadores que quieren probar un nuevo protocolo de enrutamiento pueden explotar este modelo. Además, porque la API de Linux casi garantiza que los cambios no romperán aplicaciones de espacio de usuario existentes (aunque podrían necesitar ser recompiladas), el código será prácticamente garantizado para trabajar en versiones futuras del kernel también. En el modelo híbrido, si la aplicación de terceros depende solo de lo que sea que esté sincronizado con el kernel (como el enrutamiento IP), puede usar la API estándar de Linux. De otra manera, debe usar la API específica del proveedor.

## Programando el Silicio de Conmutación

Después de que el estado de red local está en el NOS, ¿cómo se empuja este estado al silicio de conmutación? Porque el silicio de conmutación es un dispositivo como una NIC Ethernet o disco, un controlador de dispositivo está obviamente involucrado. El controlador puede ser implementado como un controlador de dispositivo tradicional—es decir, en el kernel de Linux—o puede ser implementado en espacio de usuario.

Al momento de escribir esto, el modelo más común pone el controlador en espacio de usuario. Una de las razones principales para esto es que la mayoría de los proveedores de silicio de conmutación proporcionan el controlador en espacio de usuario solamente. La otra razón es que hasta recientemente, el kernel de Linux no tenía una abstracción o modelo para silicio de conmutación de paquetes. El kernel proporciona muchas abstracciones de dispositivo como dispositivo de bloque, dispositivo de caracteres, dispositivo de red, y así sucesivamente. No había tal equivalente para silicio de conmutación de paquetes. Otra razón para la prevalencia del modelo de espacio de usuario es que muchos consideran más simple escribir un controlador en espacio de usuario que en el kernel.

¿Cómo obtiene el controlador de espacio de usuario la información para programar el silicio de conmutación? Cuando el estado de red está en el espacio de usuario, el blob de espacio de usuario se comunica con el controlador para programar la información relevante en el silicio. Cuando la fuente última de verdad está en el kernel, el controlador de espacio de usuario abre un socket Netlink y obtiene notificaciones sobre cambios exitosos hechos al estado de redes en el kernel. Luego usa esta información para programar el silicio de conmutación. La Figura 4-4 muestra estos dos modelos.

![alt text]({7CF0CD5F-4DD9-4E7C-96BA-4880AC6A338F}.png)
**Figura 4-4. Cómo un controlador de silicio de conmutación de espacio de usuario obtiene información**

El bloque pequeño y ligero justo encima del switch de silicio representa un controlador de muy bajo nivel que es responsable de la gestión de interrupciones del silicio de conmutación, configuración de DMA, y así sucesivamente.

## Netlink

La magia de sincronizar el estado de red en el kernel con el espacio de usuario o usar la información para programar el silicio de conmutación es posible debido a una característica en el kernel de Linux llamada Netlink. Netlink es tanto una API para programar el estado de varias estructuras de redes en el kernel como un bus de publicar-suscribir. Netlink se proporciona como una familia de sockets en el kernel de Linux, AF_NETLINK. Un proceso de espacio de usuario puede crear un socket AF_NETLINK y usar los métodos de socket de send y recv para programar las estructuras de redes en el kernel. Más de un proceso puede abrir un socket AF_NETLINK y programar el kernel.

Por ejemplo, para agregar una entrada a la tabla de enrutamiento, un proceso de espacio de usuario como el protocolo de enrutamiento abre un socket AF_NETLINK y envía un mensaje formateado según la API rt_netlink del kernel. Si la actualización es exitosa, el kernel envía un mensaje Netlink con la información cambiada a todos los procesos de espacio de usuario que tienen un socket Netlink abierto. El proceso que emitió la solicitud de cambio también recibe una copia de este cambio además de recibir un reconocimiento del cambio exitoso.

Un controlador de silicio de conmutación de espacio de usuario también puede abrir un socket Netlink. Así, todas las actualizaciones exitosas a la tabla de enrutamiento también son recibidas por este controlador de silicio de conmutación de espacio de usuario. Usa esta información para programar el silicio de conmutación para reflejar el estado del kernel. Por ejemplo, un usuario que quiere apagar una interfaz de puerto de conmutación puede emitir el comando de Linux `ip link set down swp1`. El programa "ip"—que pertenece a la familia de comandos iproute2—abre un socket Netlink y envía un mensaje apropiadamente formateado para apagar la interfaz. El kernel luego apaga la interfaz reflejada en el kernel de Linux. El kernel también envía una notificación de este enlace caído a todos los procesos de espacio de usuario que tienen un socket Netlink abierto. Así, el controlador de silicio de conmutación de espacio de usuario recibe notificación del enlace caído. En consecuencia puede enviar los comandos apropiados al silicio de conmutación para apagar el puerto real en el chip.

Similarmente, en el modelo NOS híbrido, el stack del proveedor también puede sincronizar sus tablas de enrutamiento internas (y cualquier otra tabla que soporte) con el kernel, y actualizar su estado interno con cualquier cambio en las tablas del kernel causado por un proceso diferente.

El socket Netlink proporciona varios tipos de mensaje para permitir a un proceso de espacio de usuario señalar interés en solo ciertos eventos del kernel. Por ejemplo, un proceso de espacio de usuario puede abrir un socket y señalar interés solo en cambios al estado de interfaz. En tal caso, el kernel no envía cambios exitosos de otros tipos, como en la tabla de enrutamiento, a este socket. ifplugd, una herramienta popular de Linux de espacio de usuario que monitorea el estado de interfaz, funciona de esta manera.

Casi todas las facetas del estado de red en el kernel de Linux son programables y notificables a través de Netlink. Netlink también es extensible. Soporta tipos de mensaje definibles por el usuario para uso, digamos, entre un componente de espacio de usuario y un componente de kernel completamente nuevo. Cada vez que un proceso de espacio de usuario no drena los paquetes de notificación del socket Netlink lo suficientemente rápido, causando que se descarten paquetes en el kernel, el proceso obtiene un mensaje de error en la próxima operación de E/S. El proceso debe entonces reabrir el socket y resincronizar el estado con el kernel. Para evitar tales escenarios, se recomienda que el tamaño del buffer para sockets Netlink se establezca a un tamaño grande.

No puedes abrir un socket Netlink en un host remoto. Sin embargo, nada impide a un usuario escribir una aplicación simple que actúe como un proxy entre clientes remotos y un socket Netlink local. Por ejemplo, uno puede imaginar un controlador central programando dispositivos individuales usando Netlink, muy parecido a OpenFlow. Como se mencionó anteriormente ("FoRCES" en la página 58), Netlink surgió del trabajo en FoRCES alrededor de separar planos de control y datos.

## Interfaz de Abstracción de Switch

Porque el controlador del switch de silicio está en el espacio de usuario, la mayoría de los proveedores de NOS han definido su propia Capa de Abstracción de Hardware (HAL) y una parte específica del silicio que usa el controlador del proveedor del silicio. Esto les ha permitido soportar múltiples tipos de silicio de conmutación mapeando operaciones lógicas en código específico del silicio. La definición HAL es específica de cada proveedor de NOS.

Microsoft y Dell definieron un HAL genérico, agnóstico del NOS para silicio de conmutación de paquetes y lo llamaron Interfaz de Abstracción de Switch (SAI). Definieron tanto como necesitaban de un silicio de conmutación para alimentar los centros de datos Azure de Microsoft y donaron el trabajo al OCP. OCP adoptó esto como un subproyecto bajo el paraguas de redes. Microsoft requiere que cualquier silicio de conmutación soporte SAI para que sea considerado en Microsoft Azure. Por lo tanto, muchos proveedores de silicio merchant anunciaron soporte para SAI; es decir, proporcionaron un mapeo específico para su silicio de conmutación para las abstracciones soportadas por SAI. Como se definió originalmente, SAI soportaba enrutamiento y bridging básicos y poco más. El desarrollo de SAI ha continuado desde entonces y es un proyecto de código abierto disponible en GitHub.

SAI no hace suposiciones sobre el resto de los problemas que definimos al comienzo de esta sección. En otras palabras, SAI no aborda los problemas asociados con soportar aplicaciones de terceros en un NOS. SAI ni asume que el comportamiento de reenvío de paquetes es el del silicio de conmutación ni asume que el kernel de Linux es la fuente última de verdad.

## Switchdev

Para contrarrestar la falta de una abstracción de kernel para silicio de conmutación de paquetes, Cumulus Networks y Mellanox, junto con algunos otros desarrolladores de kernel, iniciaron un nuevo modelo de abstracción de dispositivo en el kernel de Linux. Esto se llama switchdev.

Switchdev funciona de la siguiente manera:

• El controlador switchdev para un silicio de conmutación se comunica con el silicio de conmutación y determina el número de puertos de conmutación para los cuales el silicio está configurado. El controlador switchdev luego instancia tantos dispositivos Netdev como puertos de silicio configurados hay. Estos dispositivos netdev luego se encargan de descargar la E/S real de paquetes al silicio de conmutación. netdev es el modelo de Linux para interfaces Ethernet y es usado por NICs hoy. Al usar la misma abstracción de kernel, y agregar hooks para permitir descarga de estado de tabla de reenvío, estado de ACL, estado de interfaz, y así sucesivamente, todos los comandos de red de Linux existentes como ethtool, comandos iproute2, y otros automáticamente funcionan con puertos del silicio de conmutación de paquetes.

• Cada estructura de datos de reenvío de paquetes en el kernel proporciona hooks de backend bien definidos que se usan para invocar el controlador del silicio de conmutación para descargar el estado del kernel al silicio de conmutación. Los controladores del silicio de conmutación pueden registrar funciones para ser llamadas a través de estos hooks. Por ejemplo, cuando se agrega una ruta, esta función hook llama a un controlador switchdev de Mellanox que luego determina si esta ruta necesita ser descargada al silicio de conmutación. Las rutas que no involucran el silicio de conmutación típicamente no se descargan.

Entonces cuando el kernel almacena todo el estado de red local, programar el silicio de conmutación es más eficiente usando switchdev.

Switchdev hizo su primera aparición en la versión 3.19 del kernel. Mellanox ha proporcionado soporte completo de Switchdev para el chipset Spectrum de Mellanox.

## API

Cuando el kernel mantiene el estado de red local en estructuras estándar, la API estándar del kernel de Linux es la API de programación. No es específica del proveedor y es gobernada por la comunidad del kernel de Linux. Cuando el espacio de usuario mantiene el estado de red local, la API del proveedor del NOS es la única manera de acceder de manera confiable a todo el estado de red. Esta es la razón por la que los operadores demandan APIs agnósticas del proveedor. A pesar de que la API del kernel de Linux ya es agnóstica del proveedor, el modelo de kernel es considerado como solo otro modelo de proveedor por los operadores. Así, algunos operadores demandan que la API agnóstica del proveedor se proporcione incluso en Linux nativo.

Estas llamadas APIs agnósticas del proveedor son un throwback continuo a la posición de dispositivos de red en gran medida como appliances en lugar de plataformas. Entonces los operadores continúan la búsqueda de un modelo de datos uniforme para los dispositivos de red a través de las APIs agnósticas del proveedor. Tan pronto como los operadores han definido una API, una nueva característica agregada por el proveedor causa una extensión específica del proveedor a la API. Esto pasó mucho; por ejemplo, con las estructuras de datos de Base de Información de Gestión (MIB) consultadas por SNMP. Pasó con OpenFlow. Está pasando con NETCONF. Me recuerda al gag del fútbol americano de la caricatura Peanuts en el que Lucy sigue animando a Charlie Brown a patear la pelota, solo para quitarla de debajo de él en el último minuto. Temo que los operadores son tratados similarmente cuando sus modelos agnósticos del proveedor son prontamente contaminados por extensiones específicas del proveedor.

## Las Razones Detrás de las Diferentes Respuestas

Los diferentes modelos de dónde se almacena el estado de red y las diferencias en la programación del silicio de switch tienen dos causas principales, en mi opinión:

• El período de tiempo cuando fueron concebidos y desarrollados por primera vez, y las características de red del kernel de Linux durante ese período
• El modelo de negocio y su relación con el licenciamiento

El tiempo es relevante debido a la evolución del kernel de Linux. Al momento de escribir esto, se ha lanzado la versión 5.0 del kernel de Linux. Los proveedores enmarcaron su diseño en el estado del kernel de Linux en el momento en que el proveedor decidió adoptar el kernel de Linux. Como tal, se pierden cuando las versiones en evolución de Linux proporcionan más características, mejor estabilidad y mayor rendimiento. El tiempo del modelo y su relación con el kernel es como sigue:

1. El primer modelo fue desarrollado alrededor de 2005. La versión del kernel de Linux era aproximadamente 2.4.29. NX-OS de Cisco tuvo sus raíces en el OS que fue construido para su familia de Switch de Canal de Fibra MDS. NX-OS primero comenzó a usar el kernel de Linux alrededor de 2002, cuando Linux 2.2 era la versión más estable. Además, NX-OS congeló su versión del kernel de Linux en la serie 2.6 porque realmente no necesitaba mucho del kernel.

2. Arista, que era el proveedor de red principal impulsando el modelo híbrido, comenzó operaciones alrededor de 2004. Aunque no conozco los orígenes de su modelo de kernel de Linux, se mantuvo en gran medida con la versión 2.6 del kernel de Linux (Fedora Release 12, por lo que puedo recopilar) durante mucho tiempo. Las últimas versiones de su OS al momento de escribir esto ejecutan la versión 4.9 del kernel de Linux.

3. Cumulus Networks, que anunció el comienzo del tercer modelo de NOS, usa la distribución Debian como su modelo de distribución base. Esto significa que cualquier versión de kernel que esté ejecutándose en la distribución Debian que eligió, es en gran medida la versión de kernel que tiene. Al momento de escribir esto, está basado en la versión 4.1, con backports significativos de las características útiles de los kernels de Linux más nuevos. En otras palabras, aunque se supone que la versión del kernel es 4.1, contiene correcciones y características avanzadas elegidas de los kernels de Linux más nuevos. Al mantenerse con el kernel base 4.1, el software de la distribución base Debian funciona tal como es.

Las consideraciones de licenciamiento fueron otra razón crítica por la que los diferentes modelos de NOS se desarrollaron y persistieron. El kernel de Linux está bajo la Licencia Pública General GNU (GPL) versión 2. Entonces si un proveedor de NOS parchea el kernel, como mejorando el stack TCP/IP del kernel, debe liberarlo de vuelta a la comunidad si el proveedor tiene la intención de hacer una versión públicamente utilizable de su kernel. En 2002, cuando el kernel de Linux aún era relativamente naciente, los ingenieros de proveedores de NOS sintieron que no querían ayudar a los competidores con las mejoras del stack de redes del kernel. Entonces cambiaron a diseñar y desarrollar un stack de redes de espacio de usuario. Los módulos del kernel pueden ser blobs propietarios, aunque la comunidad de Linux desalienta fuertemente su uso. Esta idea continuó con proveedores de NOS posteriores, que desarrollaron nuevas características (considera VRF, VXLAN y MPLS) en el espacio de usuario en su propio blob privado.

Finalmente, trabajar en una comunidad de código abierto involucra una dinámica diferente de aquellas a las que las empresas con fines de lucro están acostumbradas. Primero, encontrar desarrolladores de kernel buenos, talentosos y conocedores es difícil. Luego, a menos que las organizaciones estén convencidas de los beneficios de desarrollar software de código abierto, son reacias a desarrollar algo abiertamente que temen que potencialmente permita a los competidores y reduzca su propia propuesta de valor. Proveedores de NOS como Cumulus Networks construyeron sus negocios desarrollando todas las características de capa de red exclusivamente en el kernel de Linux, y entonces trabajar estrechamente con la comunidad del kernel era parte de su ADN.

## Interfaz de Usuario

Los operadores de red están acostumbrados a una línea de comandos que es específica de un dispositivo de redes. La interfaz de línea de comandos (CLI) que proporcionan los dispositivos de redes no es un shell programable, a diferencia de Linux. A menudo es un CLI modal—por ejemplo, la mayoría de los comandos son válidos solo dentro de un contexto específico del CLI. Por ejemplo, `neighbor 1.1.1.1 remote-as 65000` solo es válido dentro del contexto de configurar BGP. Entras a este contexto escribiendo varios comandos previos como "configure" y "router bgp 64001." Los comandos de Linux son no modales y programables. Están destinados a ser escritos en scripts. Los operadores de red están acostumbrados a escribir "?" en lugar de presionar TAB para obtener las completaciones de comandos, no escribir "--" o "-" para especificar opciones a un comando, y así sucesivamente. Lo que esto significa es que cuando se les suelta en un shell Bash, la mayoría de los operadores de red están demasiado paralizados para hacer algo. Escriben "?" y no pasa nada. Presionan Tab y lo más probable es que no pase nada. Un operador de red no acostumbrado al shell Bash o, más importante, acostumbrado al CLI de dispositivo de red tradicional estará perdido sobre cómo proceder.

Hay un dicho popular: "Unix es amigable con el usuario. Solo es muy selectivo sobre quiénes son sus amigos." Solo porque el kernel de Linux hace un OS de red poderoso y sofisticado, no significa automáticamente que Bash puede ser el único CLI para interactuar con redes en una plataforma Linux. Linux creció como un OS host y como tal no hace automáticamente las cosas fáciles desde una perspectiva de interfaz de usuario para aquellos que quieren usarlo como un router o un bridge. Además, cada suite de enrutamiento tiene su propio CLI. FRR, la suite de enrutamiento que usamos en este libro, sigue un modelo de CLI más familiar para Cisco. BIRD, otra suite de enrutamiento de código abierto popular, usa una sintaxis como Junos OS de Juniper. goBGP usa un CLI más familiar para personas acostumbradas a Linux y otras aplicaciones modernas basadas en Go.

Por lo tanto, no hay una sola manera unificada y de código abierto de interfaz con comandos de redes bajo Linux. Hay paquetes de código abierto publicados por Cumulus como ifupdown2 que funcionan con sistemas basados en Debian como Ubuntu, pero no funcionan con sistemas basados en Red Hat. FRR parece la cosa más cercana a un CLI unificado y homogéneo. Tiene una comunidad activa y vibrante, y la gente está agregando nuevas características todo el tiempo. Si estás configurando una red de enrutamiento pura, FRR puede ser tu CLI de redes unificado único. Si estás haciendo virtualización de red, tienes que usar comandos nativos de Linux o ifupdown2 para configurar interfaces VXLAN y bond (port-channel), aunque hay esfuerzos en curso para agregar este soporte a FRR. El soporte de bridging puro como MSTP lo más probable es que permanezca fuera del ámbito de FRR. La comunidad de FRR también está trabajando en una capa de gestión que puede soportar API REST, NETCONF, y así sucesivamente.

Para resumir, usar el kernel de Linux como el OS de red nativo no significa que el shell Bash con el conjunto de comandos existente definido por iproute2 es la única opción. FRR parece la mejor alternativa, aunque la configuración de interfaz está limitada a la configuración de interfaz enrutada al momento de escribir esto.

## Comparando los Modelos de NOS con los Requisitos del NOS Nativo de la Nube

Comparemos los tres modelos de NOS con respecto a los requisitos planteados por el NOS nativo de la nube. La Tabla 4-1 especifica el requisito como se aplica a ejecutarse en el switch mismo.

### Tabla 4-1. Comparando los modelos de NOS

| Requisito | Modelo de espacio de usuario | Modelo híbrido | Modelo de kernel | Modelo de kernel con switchdev |
|-----------|------------------------------|----------------|------------------|--------------------------------|
| Puede ser programable | API propietaria | API propietaria | Mayormente código abierto | Código abierto |
| Puede agregar nuevo agente de monitoreo | Solo soportado por NOS | Mayormente solo soportado por NOS | Mayormente sí | Mayormente sí |
| Puede ejecutar aplicación distribuida lista para usar | Solo soportado por NOS | Mayormente solo soportado por NOS | Sí | Sí |
| Puede reemplazar suite de protocolo de enrutamiento | No | No | Sí | Sí |
| Puede parchear software por operador | No | No | En componentes de código abierto | En componentes de código abierto |
| Soportar nuevo silicio de conmutación | Soporte del proveedor de NOS | Soporte del proveedor de NOS | Soporte del proveedor de NOS | Soporte del silicio de conmutación |

## Ilustrando los Modelos con un Ejemplo

Profundicemos un poco más en explorar cómo funcionan los modelos híbrido y de espacio de kernel cuando una aplicación de terceros está involucrada. Podemos ignorar el modelo puro de espacio de usuario aquí, porque cada aplicación de redes debe ser proporcionada por el proveedor y se ejecuta en espacio de usuario sin involucramiento del kernel. En las siguientes secciones, describo aplicaciones en EOS de Arista, aunque EOS no es un NOS desagregado, aunque otros sistemas operativos de red desagregados se comportan de manera algo similar. Uso EOS principalmente porque es uno con el que estoy familiarizado, aunque no tanto como estoy con Cumulus.

### Ping

Veamos qué pasa cuando la aplicación ping se usa para ver si una dirección IP es alcanzable. Asumamos que estamos tratando de hacer ping a 10.1.1.2, que es alcanzable a través del puerto 2 del switch. En ambos modelos, asumimos que la tabla de enrutamiento del kernel contiene esta información.

Primero, en ambos modelos de kernel e híbrido, los puertos del silicio de conmutación se representan en el kernel de Linux como puertos Ethernet regulares, excepto que se nombran diferentemente. Cumulus nombra estos puertos swp1, swp2, y así sucesivamente, mientras que Arista los nombra Ethernet1, Ethernet2, y así sucesivamente.

En cualquier modelo, algunas implementaciones pueden elegir implementar un controlador de kernel propietario que se conecta detrás de los netdevs que representan los puertos del silicio de conmutación. Otras implementaciones pueden elegir usar el controlador Tun/Tap del kernel (descrito más tarde en "Dispositivos Tun/Tap" en la página 77) para rebotar los paquetes de vuelta al componente de espacio de usuario del proveedor del NOS, que maneja el reenvío. En el caso de Cumulus, el controlador propietario es proporcionado por el proveedor del silicio de conmutación cuyo silicio está en uso en el switch. En el caso de Arista, el controlador propietario es proporcionado por Arista mismo.

El proveedor del silicio de conmutación define un encabezado de paquete interno para comunicación de paquetes entre el complejo de CPU y el silicio de conmutación. Este encabezado interno especifica cosas como de qué puerto se recibe el paquete o necesita ser enviado, cualquier procesamiento de paquete adicional que se requiera del silicio de conmutación, y así sucesivamente. Este encabezado interno se usa solo entre el silicio de conmutación y el complejo de CPU y nunca sale del switch.

Con respecto al controlador del kernel responsable de enviar el paquete al silicio de conmutación, cuando se emite un comando ping, ocurre la siguiente secuencia de acciones:

1. La aplicación, ping, abre un socket para enviar un paquete a 10.1.1.2. Esto es igual que sería en un servidor ejecutando Linux.

2. Las tablas de enrutamiento del kernel apuntan a swp2 como el siguiente salto. El controlador de tx/rx del silicio de conmutación entrega el paquete al silicio de conmutación, para entrega al router del siguiente salto.

3. Cuando llega la respuesta del ping, el silicio de conmutación entrega el paquete al kernel. El controlador de tx/rx del silicio de conmutación recibe el paquete, y el kernel procesa el paquete como si viniera en una NIC.

4. El kernel determina el socket al cual entregar el paquete, y la aplicación ping lo recibe.

La Figura 4-5 presenta este flujo de paquetes. Como se muestra, el controlador de silicio de conmutación de espacio de usuario no está involucrado en este procesamiento.

![alt text]({394B028C-90C6-411B-B2BA-6BA983278801}.png)
**Figura 4-5. Flujo nativo de tx/rx de paquetes del kernel**

Aunque la misma secuencia de comandos ocurre en un switch Arista también, el switch Arista solicita al silicio de conmutación que trate este paquete como si viniera en uno de sus puertos y lo reenvíe apropiadamente. Esta solicitud se indica a través del encabezado de paquete interno mencionado anteriormente. En otras palabras, el silicio de conmutación rehace el comportamiento de reenvío de paquetes aunque el kernel ya había hecho lo correcto. Esto permite a Arista reclamar que todos los paquetes, originados localmente o de otra manera, se reenvían de la misma manera, a través del silicio de conmutación. En otras palabras, el comportamiento de reenvío de paquetes es el del silicio, no del kernel de Linux.

Hay otros sistemas operativos de red comerciales que usan dispositivos de red virtuales llamados Tun/Tap para crear puertos de switch dentro del kernel que mapean a los puertos del silicio de conmutación. El comportamiento principal de un dispositivo Tun/Tap es rebotar el paquete de vuelta del kernel al espacio de usuario. En tal caso, el proveedor del NOS implementa reenvío de paquetes en su stack de espacio de usuario cuando se ejecuta como una VM. La secuencia de pasos para el ping ahora funciona como se muestra en la Figura 4-6:

1. La aplicación ping abre un socket para enviar un paquete a 10.1.1.2.

2. El kernel hace el reenvío de paquetes para este paquete y lo envía por el puerto et2, como especificado por la tabla de enrutamiento del kernel.

3. et2 es un dispositivo Tun/Tap, entonces el paquete se envía al stack de espacio de usuario del proveedor del NOS.

4. El stack de espacio de usuario realiza cualquier procesamiento específico del proveedor necesario y luego usa el controlador real para el silicio de conmutación de paquetes para transmitir el paquete por el puerto de panel frontal apropiado.

5. Cuando se recibe la respuesta del ping, el silicio de conmutación entrega el paquete al stack de espacio de usuario.

6. Después de procesar el paquete, el stack de espacio de usuario escribe el paquete al dispositivo Tun/Tap apropiado. Por ejemplo, si la respuesta se recibe a través del puerto 3 del silicio de conmutación, el paquete se escribe a et3, el puerto Tun/Tap correspondiente a ese puerto.

7. El kernel recibe este paquete y lo procesa como si viniera en un dispositivo de red regular como una NIC.

8. Finalmente, el kernel entrega el paquete al proceso ping.

![alt text]({FBA0DEBD-BBF4-405E-B1E0-9807F96B7D6D}.png)
**Figura 4-6. Flujo de tx/rx de paquetes Tun/tap**

Esto completa el bucle de envío y recepción de paquetes por una aplicación de terceros como ping. Algunos proveedores de NOS que implementan el modelo híbrido también usan el modelo Tun/Tap cuando se ejecutan en un switch real.

### Dispositivos Tun/Tap

El kernel de Linux soporta dos dispositivos de red virtuales llamados el controlador Tun (para túnel) y el controlador Tap. El controlador Tun soporta enrutamiento, mientras que el controlador Tap soporta bridging. Juntos soportan stacks de red de espacio de usuario. En el diseño original, los dispositivos Tun se usaban para implementar características como software de encriptación/desencriptación para uso de Red Privada Virtual (VPN) en espacio de usuario. También se usaban para agregar soporte para protocolos de túnel IP como Encapsulación de Enrutamiento Genérico (GRE).

Los controladores Tun/Tap crean un dispositivo de red llamado /dev/tapN (donde N es un número que aumenta cuando se agregan dispositivos tap). El stack de espacio de usuario se enlaza a este dispositivo. Si las tablas de búsqueda de red, como tablas de enrutamiento y bridging, tienen entradas que apuntan al dispositivo Tap, el kernel reenvía el paquete coincidente a esta interfaz, y los paquetes son entonces recibidos por el stack de espacio de usuario. Cuando el stack de espacio de usuario envía un paquete al dispositivo Tap, el kernel interpreta esto como recibir un paquete en un dispositivo de red regular y lo procesa como tal, finalmente entregándolo a la aplicación que es el destinatario del paquete.

### Ejecutando un protocolo de enrutamiento diferente

Si quieres ejecutar una suite de protocolo de enrutamiento diferente de la suministrada por el proveedor, ciertamente es posible en el modelo de solo kernel. Esta suite necesita ejecutarse en Linux y ser capaz de programar el estado en el kernel de Linux usando Netlink.

En el modo híbrido, si la suite de protocolo de enrutamiento necesita programar estado que no está sincronizado con el kernel, necesita ser modificada para usar la API del proveedor del NOS. Incluso si esta suite de enrutamiento de terceros quiere programar el kernel, debe adoptar las peculiaridades de la implementación del proveedor del NOS de interfaces de silicio de conmutación en el kernel.

## ¿Qué Más Queda por Hacer para un NOS?

Además de programar el silicio de conmutación, el NOS también necesita leer y controlar los varios sensores en la caja, como energía, ventilador y los LEDs en las interfaces. El NOS también debe descubrir el modelo de la caja, la versión del silicio de conmutación, y así sucesivamente. Además de todo esto, el NOS necesita saber cómo leer y programar la óptica de las interfaces. Nada de este material es estándar a través de white boxes y brite boxes. Entonces un proveedor de NOS debe escribir sus propios controladores y otros parches para manejar todo esto. El NOS por supuesto tiene muchas otras cosas que proporcionar como una interfaz de usuario, posiblemente una API programática, y así sucesivamente.

## Resumen

El propósito principal de este capítulo fue educarte sobre las opciones de NOS nativo de la nube. La razón por la que esta educación es importante es que estas opciones imponen algunas consecuencias fundamentales en el futuro de las redes y los beneficios que producen. El modelo elegido tiene efectos en lo que los operadores pueden hacer: qué aplicaciones pueden ejecutar en la caja, qué información pueden recuperar, y quizás qué características de protocolo de red son soportadas.

El filósofo y segundo presidente de India, Sarvepalli Radhakrishnan, se cita que dijo: "Todos los hombres desean la paz, pero no todos los hombres desean las cosas que llevan a la paz." De manera similar, no toda elección lleva al florecimiento de un NOS que es verdadero al espíritu nativo de la nube. Entonces ser reflexivo sobre las opciones es muy importante, especialmente para diseñadores y arquitectos de red. Los ingenieros de red también pueden cultivar sus conjuntos de habilidades para cada una de las opciones. La información en este capítulo debería ayudarte a determinar qué opciones son fáciles hoy pero posiblemente desaparecidas mañana, y qué opciones realmente empoderan a tu organización. En el próximo capítulo, nos movemos arriba en el stack de software para examinar protocolos de enrutamiento y cómo seleccionar uno que sea apropiado para tus necesidades.

## Referencias

• Hamilton, James. "Datacenter Networks are in my Way".
• McKeown, Nick, et al. "Linux kernel documentation of switchdev".
• "OpenFlow: Enabling Innovation in Campus Networks".
• Lista de NOS, Open Compute Project.