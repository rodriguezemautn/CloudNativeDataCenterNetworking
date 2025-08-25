# CAPÍTULO 8. 
# Enrutamiento Multicast

*"El multicast es una industria de cero mil millones de dólares"*
—Fred Baker

Hace muchos años, cuando aún era relativamente nuevo en el campo de las redes, escuché a Fred Baker, entonces presidente del IETF, declarar: "el multicast es una industria de cero mil millones de dólares". Esa declaración sigue siendo válida en el centro de datos moderno. Si quiere que sus aplicaciones funcionen en la nube, olvídese del multicast. Sin embargo, con las redes empresariales comenzando a adoptar la topología Clos, la necesidad del multicast ha vuelto a surgir. Esto es especialmente cierto en algunos despliegues que involucran EVPN (discutido en el Capítulo 6). El objetivo de este capítulo es explicar el papel del enrutamiento multicast en el contexto del centro de datos moderno. No profundizaremos en aspectos del enrutamiento multicast que tengan menos relación con su caso de uso específico con EVPN.

Este capítulo ayuda a responder preguntas como:

• ¿Qué es el enrutamiento multicast y en qué se diferencia del enrutamiento unicast?
• ¿Por qué usar multicast?
• ¿Por qué se desaprueba el enrutamiento multicast en el centro de datos moderno?
• ¿Cómo funciona el protocolo de enrutamiento central para multicast, Protocol-Independent Multicast Sparse Mode?
• ¿Qué adaptaciones se requieren para desplegar enrutamiento multicast en topologías Clos?

Comenzamos con una visión general del enrutamiento multicast y los problemas fundamentales que está diseñado para abordar.

## Enrutamiento Multicast: Visión General

Aunque presumo que entiende qué es el multicast, permítame tomarme unas oraciones para explicarlo. Considere la Figura 8-1. Hay siete routers: las hojas L1 a L4, las espinas S1 a S3, y un router externo R1. Hay cinco hosts, H1 a H6.

**[Figura 8-1. Topología de ejemplo para ilustrar multicast]**

Imagine un escenario en el que H1 quiere enviar el mismo paquete a H3, H5 y H6. Puede elegir replicar el paquete tres veces, una vez para cada uno de H3, H5 y H6. Esto se llama **replicación de ingreso** o **replicación head-end** (usamos ambos términos indistintamente en este libro). O puede elegir enviar una sola copia dirigida a una dirección especial que se envía a L1. L1 envía una sola copia de este paquete a S2. S2 replica el paquete y envía una copia a L2 y una copia a L4. L4 replica además el paquete, enviando una copia a H5 y H6; L2 mientras tanto envía una copia del paquete a H3. Este segundo modelo se llama **multicast**. Se diferencia del broadcast en que no todos en la red reciben una copia del paquete (H2 y H4 en este ejemplo).

Comparado con el ejemplo de replicación head-end, el principal beneficio del multicast es la utilización eficiente del ancho de banda de red en la entrega de paquetes destinados a múltiples entidades. También es más eficiente al replicar paquetes solo cuando realmente se requiere.

Las **direcciones multicast** son diferentes de las direcciones unicast. Las direcciones MAC multicast tienen el bit menos significativo del primer octeto establecido en 1. Las direcciones multicast IPv4 se identifican por 1110 como los primeros cuatro bits de la dirección IPv4; es decir, el primer octeto de la dirección multicast IPv4 está en el rango de 224 a 239. El número total de direcciones multicast IPv4 es 2²⁸ (ignorando los primeros cuatro bits, que están fijos). En IPv4, las direcciones que comienzan con 224 se consideran multicast link-local y a menudo son utilizadas por protocolos de control como el protocolo de enrutamiento. Por ejemplo, OSPFv2 usa 224.0.0.5 como la dirección multicast link-local para alcanzar todos los routers OSPF en un enlace broadcast como Ethernet. El multicast link-local es realmente multicast bridgeado porque nunca se enruta.

Las direcciones multicast IPv6 tienen los primeros ocho bits establecidos en 1. Las direcciones multicast IPv6 también tienen un ámbito embebido: link-local, node-local, global, etc.

El reenvío de paquetes unicast tiene dos modelos: bridging y routing. De manera similar, el multicast también tiene multicast L2 o bridgeado y multicast enrutado. Como indica el nombre, el multicast bridgeado opera dentro de una sola subred, mientras que el enrutamiento multicast funciona a través de múltiples subredes. Debido a que las redes bridgeadas construyen un spanning tree para el reenvío de paquetes, el mismo árbol se usa para reenviar tanto paquetes unicast como paquetes multicast.

El routing, por otro lado, es inherentemente un mecanismo de reenvío unicast. Por lo tanto, el enrutamiento multicast es una bestia completamente diferente del enrutamiento unicast. Para enrutar paquetes multicast, el enrutamiento multicast construye un **árbol de distribución multicast** sobre la topología de enrutamiento unicast. En otras palabras, con el enrutamiento multicast, la topología de enrutamiento unicast necesita ser construida antes de que el multicast pueda entrar en acción.

Los **grupos multicast** conectan **fuentes** (hosts que envían paquetes multicast) con **oyentes** (receptores de los paquetes). Cuando un host se une a un grupo, puede expresar interés en recibir paquetes de todas las fuentes o de fuentes particulares. Esto lleva a dos tipos de rutas multicast: **(*,G)** y **(S,G)**. La primera acepta paquetes de todas las fuentes en el grupo, mientras que la segunda acepta paquetes de una sola fuente.

En el Capítulo 5, aprendimos que el reenvío de paquetes unicast involucra hacer una coincidencia de prefijo más largo de la dirección de destino del paquete con las entradas de la tabla de enrutamiento. El enrutamiento multicast también usa búsquedas con coincidencia de prefijo más largo para seleccionar la mejor ruta. Como el término prefijo de enrutamiento en el mundo del enrutamiento unicast, la S y G en el enrutamiento multicast se extraen de un paquete y se usan para tomar una decisión de reenvío de paquetes. La fuente viene de la dirección IP de origen y el grupo de la dirección IP de destino. Las entradas (S,G) son más específicas (prefijo más largo) que las entradas (*,G).

En el silicio de conmutación, las entradas de ruta multicast toman el doble de espacio que las entradas unicast. Esto es porque el router debe buscar dos direcciones, la dirección de origen y la dirección de destino (que lleva la dirección del grupo multicast). El enrutamiento multicast también involucra hacer lo que se llama una **verificación de Reverse Path Forwarding (RPF)**. Discutimos RPF más adelante en este capítulo.

## Los Usos del Enrutamiento Multicast

El multicast bridgeado se usa principalmente para descubrir miembros de un clúster y para mensajes de heartbeat (keepalive). Las aplicaciones cloud native no siempre dependen de este mecanismo, pero muchas aplicaciones legacy sí, así como algunas aplicaciones más nuevas.

El multicast enrutado es común en dos escenarios: sitios de trading financiero donde los tickers de acciones vienen como feeds multicast, y medios broadcast como Internet Protocol Television (IPTV). En el centro de datos, el uso de multicast enrutado con EVPN es el único caso de uso del que estoy consciente. Las redes virtuales usan multicast bridgeado o L2, pero debido a la implementación de overlay enrutado de la virtualización de red, una implementación del multicast bridgeado en la red overlay se traduce a multicast enrutado en la red underlay (ver Capítulo 6 para definiciones de overlay y underlay).

## Problemas a Resolver en el Enrutamiento Multicast

Mire nuevamente la Figura 8-1. Hay dos preguntas principales que una solución de enrutamiento multicast debe abordar:

### ¿Cómo prevenir la entrega duplicada de paquetes?

La topología tiene muchos bucles, por lo que la duplicación de paquetes necesita ser evitada. Por ejemplo, asumamos que L1 simplemente reenvía un paquete por todas sus interfaces de router, a S1 y S2. ¿Qué previene que S1 y S2 entreguen ambos una copia a L4? Siguiendo el mismo modelo broadcast, suponga que S1 entrega el paquete de L1 a todos los routers conectados a S1 (L3, L4 y R1), y S2 entrega el paquete a L2, L4 y R1. ¿Cómo sabe R1 que no debe entregar el paquete de S1 a S2, y de manera similar entregar el paquete de S2 a S1?

### ¿Dónde están los oyentes para un grupo multicast?

Si H1 es la fuente de un grupo multicast G1, ¿cómo saben los routers a quién entregar el paquete? Si solo H5 es el oyente, ¿cómo aprende L1 sobre esto? Desde la perspectiva de S1, ¿cómo sabe enviar el paquete solo a L3 y no a L4? ¿Cómo sabe L4 enviar el paquete solo a H5 y no a H6?

La respuesta a ambas preguntas es usar un protocolo que construya un **árbol dirigido acíclico** conectando los oyentes con los emisores. El protocolo también debe permitir a los oyentes expresar interés en grupos específicos y fuentes específicas de esos grupos.

Antes de continuar, ¿cómo sabe un oyente qué grupos multicast están disponibles? Esa pregunta no se aborda dentro del framework multicast IP o L2. En la mayoría de los casos, esto es parte de la aplicación; en otras palabras, o la aplicación usa grupos multicast predefinidos o es parte de la configuración de la aplicación.

## Construyendo un Árbol Multicast

La Figura 8-2 muestra cómo la red de la Figura 8-1 puede ser convertida en un grafo dirigido acíclico para evitar bucles. Construir un grafo acíclico libre de bucles también evita entregar paquetes duplicados (excepto tal vez cuando la topología de red cambia).

**[Figura 8-2. Convirtiendo una red en un árbol multicast]**

Puede haber notado que el árbol ha sido construido con L1 como la raíz. Así que la Figura 8-3 es un redibujo de esta topología, pero desde la perspectiva de L1. La figura muestra una vista lógica de la red desde el punto de vista del multicasting en lugar de una vista física de los routers y sus conexiones. La figura así muestra cómo el overlay multicast crea un grafo acíclico para la entrega eficiente de paquetes.

**[Figura 8-3. Convirtiendo una red en un árbol multicast]**

¿Quién eligió a L1 como la raíz del árbol? Si la fuente del grupo multicast es H3, ¿se convertirá L2 en la raíz del árbol? ¿Qué pasa si tanto H1 como H3 son fuentes para el mismo grupo multicast G1? ¿Habrá dos árboles ahora, uno con L1 como raíz y el otro con L2 como raíz? ¿Y necesita el grafo ser dirigido? Después de todo, cuando STP hizo lo mismo con las redes L2, el árbol no era dirigido.

Las respuestas a todas estas preguntas descansan en la naturaleza del protocolo de enrutamiento multicast.

## Protocolo de Enrutamiento Multicast

Un protocolo de enrutamiento multicast comienza con una fuente y sus oyentes, y construye el grafo acíclico más óptimo para alcanzar los oyentes; esto constituye el árbol de distribución multicast mencionado en "Enrutamiento Multicast: Visión General".

El protocolo de enrutamiento multicast tiene dos piezas. La primera pieza, llamada **Internet Group Membership Protocol (IGMP)**, permite a un oyente expresar interés en un grupo multicast, ya sea como una tupla (*,G) o (S,G). La otra pieza se ejecuta en routers para construir el árbol de distribución y determinar dónde necesitan ser entregados los paquetes. El protocolo de enrutamiento multicast más popular dentro de las empresas se llama **Protocol-Independent Multicast (PIM)**.

Un oyente que quiere recibir tráfico multicast envía un mensaje **IGMP Join** para crear un stream multicast. En contraste, un oyente envía un mensaje **IGMP Leave** para dejar de recibir tráfico de un stream multicast. El router de primer salto para un oyente es el último salto de enrutamiento antes de la entrega al oyente. Por lo tanto, el router de primer salto para un oyente se llama **last-hop router (LHR)** en el árbol de distribución multicast. El router de primer salto para una fuente se llama **FHR** en el árbol de distribución multicast. Así, el LHR convierte el mensaje IGMP Join enviado por un host conectado localmente en un mensaje específico del protocolo de enrutamiento multicast apropiado, por ejemplo PIM Join (discutimos PIM en breve).

Un concepto importante en el enrutamiento multicast es que el estado de enrutamiento multicast es **estado suave**. Dicho de manera diferente, los protocolos necesitan afirmar periódicamente interés en continuar recibiendo tráfico para un grupo multicast. Sin esta expresión periódica de interés, el router upstream más cercano del árbol considera al receptor como muerto o como habiendo perdido interés y elimina ese oyente de su árbol de distribución. El router entonces podará el árbol de vuelta si es necesario.

Más específicamente, si el oyente deja de enviar paquetes IGMP Join y el LHR no tiene otros oyentes para ese grupo multicast, el LHR dejará de enviar paquetes PIM Join completamente para ese grupo multicast. Esto causa que el router upstream del LHR para ese grupo multicast deje de enviar PIM Join para ese grupo multicast si no tiene otros oyentes y así sucesivamente, todo el camino de vuelta al FHR del árbol de distribución multicast.

### NOTA
IGMPv3 es la versión de IGMP más comúnmente encontrada hoy, aunque por mucho tiempo, IGMPv2 fue popular. La diferencia principal es que IGMPv3 puede especificar interés en (S,G) o (*,G), mientras que IGMPv2 soportaba solo la capacidad de especificar interés en (*,G). En otras palabras, IGMPv2 forzaba a los oyentes a recibir tráfico multicast de todas las fuentes.

PIM está definido en RFC 7761. PIM ofrece muchas variaciones, cada una adecuada para una topología específica o caso de uso:

**PIM Sparse Mode (PIM-SM)**
Asume que la mayoría de los receptores no quieren recibir multicast y por lo tanto registra solo routers participantes (oyentes).

**PIM Dense Mode (PIM-DM)**
Usado cuando la mayoría de los routers están interesados en recibir todo el tráfico multicast. Las excepciones—los routers que no quieren recibir ciertas entradas (*,G) o (S,G)—deben enviar un mensaje solicitando que sean podados de la distribución de esos streams multicast. Esto pone la carga en los receptores no interesados para prevenir la entrega de paquetes no deseados.

**PIM Source-Specific Multicast (PIM-SSM)**
Un PIM-SM simplificado, útil en ciertos escenarios.

**Bidirectional PIM (Bidir PIM)**
Como PIM-SM, excepto que el árbol de distribución multicast es compartido y nada es específico de la fuente; no hay rutas (S,G).

PIM-SM es la variación más popular dentro de las empresas, con Bidir PIM siendo un segundo distante. En este capítulo, nos enfocamos en PIM-SM como el protocolo de enrutamiento multicast.

### PAQUETES DE PROTOCOLO PIM-SM

PIM corre directamente sobre IP; no usa ningún protocolo de transporte como TCP o UDP. Los paquetes del protocolo PIM tienen el Tipo de Protocolo L4 en el header IP establecido en 103. PIM usa la dirección multicast reservada ALL-PIM-ROUTERS para enviar mensajes de protocolo que no son unicast, como PIM Join y PIM Prune. La dirección ALL-PIM-ROUTERS para IPv4 es 224.0.0.13, mientras que la dirección IPv6 es ff02::d.

**[Tabla 8-1. Tipos de paquetes del protocolo PIM]**

| Tipo de Paquete | Uso | Periodicidad | Dirección de Destino |
|-----------------|-----|--------------|---------------------|
| PIM Hello | Enviado por todos los routers PIM periódicamente en todas las interfaces habilitadas para PIM | 30 secs | ALL-PIM-ROUTERS |
| PIM Register | Enviado por FHR a RP para transmitir un paquete multicast usando el árbol RP | 60 secs | Dirección IP del RP |
| PIM Register Stop | Enviado por RP a FHR para dejar de enviar paquetes para transmisión por el árbol RP | Enviado en respuesta a PIM Register | Dirección IP del FHR |
| PIM Join/Prune | Usado para construir (Join) o derribar (Prune) el árbol de distribución multicast para un stream multicast | 60 secs | ALL-PIM-ROUTERS |
| PIM Assert | Enviado para notificar o rectificar errores en la distribución de paquetes multicast | — | ALL-PIM-ROUTERS |

### NOTA
El protocolo de enrutamiento IS-IS puede ser usado para construir tanto entradas de tabla de enrutamiento unicast como entradas de tabla multicast. Este método fue adoptado primero en el estándar IETF, TRILL, y luego en soluciones propietarias como ACI de Cisco. Pero no hay estándar definido o implementaciones interoperables que soporten usar IS-IS como el protocolo de enrutamiento multicast IP. Multicast OSPF (MOSPF) fue uno de los primeros protocolos de enrutamiento multicast, pero no está en uso hoy. Otros protocolos de enrutamiento multicast también han caído en gran medida en desuso.

## PIM Sparse Mode

En esta sección examinamos en detalle cómo funciona PIM-SM. La especificación PIM-SM está en RFC 7761.

### Rendezvous Point

El primer término que necesita entender con PIM-SM es el **rendezvous point (RP)**, la raíz de un árbol de distribución multicast compartido. Este árbol de distribución compartido se usa para entregar paquetes de los emisores a los receptores interesados en streams multicast (*,G). El RP es seleccionado por un administrador y configurado en todos los routers PIM. Un RP puede ser configurado para servir solo un conjunto de grupos multicast o todos los grupos multicast.

El árbol construido desde el RP hacia todos los oyentes es un **árbol compartido** porque es común a todas las fuentes de un grupo. Este árbol compartido se llama **RP Tree (RPT)**. Cuando un oyente aprende de una nueva fuente, el oyente también puede construir una ruta potencialmente más optimizada para el stream multicast de esa fuente. Tal árbol es un árbol específico de fuente-grupo y se llama **Shortest Path Tree (SPT)**. El SPT es obviamente la ruta óptima de una fuente a un oyente y por lo tanto es mejor usar el SPT sobre el RPT. Pero el SPT podría no estar disponible cuando el tráfico multicast para un grupo comienza a fluir. Así, cuando el tráfico cambia de usar el RPT al SPT, el proceso se llama **SPT switchover**.

### Construyendo un Árbol de Distribución Multicast

PIM-SM debe abordar los siguientes problemas:

• Conectar un conjunto de oyentes a un grupo cuando los oyentes expresan interés antes de que la fuente haya comenzado
• Conectar un conjunto de oyentes a un grupo cuando la fuente comienza antes de que haya oyentes
• Manejar fallas de endpoints graciosamente
• Manejar cambios a un conjunto de oyentes para un stream multicast (*,G) o (S,G) dado
• Manejar cambios de topología

PIM se llama "independiente de protocolo" porque no construye su propia topología de alcanzabilidad unicast. PIM espera que el enrutamiento unicast esté funcionando correctamente para identificar rutas de reenvío unicast a las fuentes.

Usemos la Figura 8-1 como la topología para el resto de la discusión en esta sección.

Una sesión PIM corre entre el oyente y su LHR, señalizando interés en una tupla (*,G) o (S,G) hacia un RP. La otra pieza corre entre la fuente y el FHR de las fuentes hacia el RP para permitir al RP conocer sobre la fuente. El RP une los dos intereses de endpoints juntos para permitir el flujo de paquetes multicast. La secuencia inicial de pasos en el protocolo PIM-SM es la siguiente:

1. El primer paso es habilitar PIM-SM en todas las interfaces en un router que están en la ruta hacia fuentes multicast, receptores multicast, o el RP. Habilitar PIM-SM en una interfaz inicia la maquinaria PIM.

2. El siguiente paso es configurar la dirección IP del RP en todos los routers, incluyendo el RP mismo. La mayoría de las implementaciones le permiten especificar un RP y los grupos multicast para los cuales es el RP. También hay soluciones que intentan auto-descubrir RPs. Ignoraré esos detalles de nuestra discusión. Simplemente asumamos que R1 es el RP en nuestro ejemplo.

3. PIM envía mensajes Hello desde la interfaz. El PIM Hello es un mensaje multicast link-local, enviado a la dirección ALL-PIM-ROUTERS, y así recibido por todos los routers PIM en ese enlace.

4. Los mensajes Hello se usan para señalar la presencia de un hablante PIM. Esto se usa para elegir un **designated router (DR)** para un enlace. El DR es el único que (1) envía los datos multicast recibidos al segmento bridgeado, (2) reenvía el PIM Join de los receptores al RP, y (3) envía mensajes PIM Register para paquetes recibidos en un enlace. Esto evita que múltiples routers reenvíen paquetes a un segmento bridgeado, causando así duplicación de paquetes.

#### LA FUENTE COMIENZA PRIMERO

Comenzamos nuestro estudio de cómo PIM-SM construye árboles de distribución multicast con el caso en el que una fuente multicast comienza antes de que cualquier oyente haya registrado interés en el stream multicast. La secuencia de pasos que sigue se ilustra en la Figura 8-4.

**[Figura 8-4. Configuración del árbol (*,G1) vía PIM-SM]**

1. Sea H1 la fuente para un grupo G1. Una copia del paquete multicast de H1 se envía al plano de control en L1 (discutimos cómo se hace esto más adelante en el capítulo).

2. El proceso PIM en L1 recibe este paquete. Encapsula el paquete como un mensaje PIM Register, y lo envía al RP como un paquete unicast. Este mensaje Register señala la presencia de una nueva fuente, que podría ser parte de un grupo multicast ya conocido o el comienzo de un nuevo grupo multicast. L1 también crea una entrada de enrutamiento multicast (S,G) para (H1,G1). Porque no hay oyentes registrados en este punto, la lista de interfaces de salida (también llamada olist o lista OIF) para este grupo está vacía. Así que el paquete no se reenvía más lejos.

3. El RP recibe este paquete. El RP crea una entrada (H1,G1) en su tabla de enrutamiento multicast con una olist vacía. Esta entrada es lo que permite a los receptores que se unen más tarde hacer rendezvous con la fuente y comenzar a recibir los paquetes multicast para el grupo. Sin embargo, porque no hay oyentes registrados aún para recibir este stream multicast, R1 envía un mensaje PIM Register Stop a L1 para prevenir más mensajes Register.

4. L1 recibe el mensaje Register Stop del RP y deja de enviar mensajes Register para paquetes multicast de (H1,G1). Porque no hay oyentes, los paquetes de H1 simplemente se descartan en L1. Así, a diferencia del multicast L2, si no hay oyentes registrados en PIM-SM, no se entrega ningún paquete. En multicast L2, incluso sin oyentes registrados, los paquetes multicast se inundan a todos los endpoints en la VLAN. (Muchas implementaciones proporcionan una perilla que puede ser habilitada para enviar paquetes multicast solo a oyentes registrados, justo como L3.) No se envía mensaje como resultado de la actividad en este punto, así que no hay paso 4 en la Figura 8-4. Recuerde que dijimos que todo estado en multicast es estado suave. Por lo tanto, mientras la fuente continúe enviando paquetes, L1 continuará enviando lo que se llaman mensajes **PIM Null Register**. Estos mensajes aseguran que el RP sepa que el oyente sigue vivo. Se llaman Null Register porque no contienen datos, solo la información de fuente y grupo multicast para que el RP sepa qué estado de enrutamiento multicast retener.

5. Ahora comencemos un oyente. Asumamos que H5 envía un IGMP Join indicando interés en el stream multicast (*,G1). L4 atrapa este mensaje IGMP y crea una ruta multicast (*,G1) en la caja. La olist consiste hasta ahora solo de la interfaz hacia H5. L4 consulta la tabla de enrutamiento unicast para identificar la OIF a usar para alcanzar el RP, que es R1. En nuestro caso, hay tres maneras de llegar a R1: vía S1, S2 y S3. Si hay múltiples interfaces, L4 elige una haciendo hash sobre el header del paquete del stream multicast. Esta selección de una interfaz en presencia de múltiples rutas es similar a cómo se selecciona una interfaz de muchas rutas de costo igual para paquetes unicast. Asumamos que L4 elige la interfaz vía S2 para alcanzar R1.

6. L4 envía un mensaje PIM Join indicando interés en el stream multicast (*,G1). L4 envía este mensaje por el puerto a S2 porque seleccionó S2 como la ruta al RP. L4 también marca la interfaz hacia S2 como la **interfaz RPF** para la ruta (*,G1); es decir, la interfaz en la que espera recibir el stream de datos multicast del RP. Cuando se recibe un paquete de datos multicast destinado a este grupo multicast, la lógica de reenvío de paquetes verifica que este paquete llegó en la interfaz marcada como la interfaz RPF. Si es así, el paquete se acepta. Si no es así, el paquete se descarta. Esta verificación en la interfaz entrante se llama **verificación RPF**. Si la verificación RPF falla, usualmente se envía un PIM Assert por la interfaz incorrecta.

7. S2 recibe el mensaje PIM Join de L4. Porque no tiene entrada para (*,G1), S2 crea un estado (*,G1) en su tabla de enrutamiento multicast. Establece la olist como la interfaz hacia L4. S2 marca la interfaz RPF como la interfaz hacia el RP S2 y luego genera un PIM Join para el grupo (*,G1) y lo envía al RP.

8. R1 recibe el mensaje y ve que sí tiene estado para (H1,G1) en su tabla de enrutamiento multicast con una olist vacía. Ahora tiene un oyente interesado, así que debe asegurar que los paquetes de la fuente H1 fluyan hacia el oyente. Tiene dos rutas para alcanzar H1: vía S1 y S2. Elige una de estas basado en hash de flujo, como en otros casos, y envía un mensaje PIM Join para el stream (H1,G1). Asumamos que elige S1. R1 establece la olist para (H1,G1) como saliendo de S2, la interfaz de la cual R1 recibió el PIM Join. R1 también establece la interfaz RPF como la interfaz hacia S1 dado que es la interfaz de la cual espera recibir el stream multicast hacia el grupo G1 de la fuente H1.

9. S1 recibe el mensaje PIM Join de R1 y crea una ruta multicast para (H1,G1) con la olist especificando la interfaz hacia R1. S1 luego hace una búsqueda en la tabla de enrutamiento unicast para la fuente H1. Encuentra que esta es la interfaz a L1. S1 establece la interfaz RPF como la interfaz hacia L1 para el grupo multicast (H1,G1). A continuación, origina un mensaje PIM Join para el grupo multicast (H1,G1) y lo envía a L1.

10. L1 recibe el mensaje PIM Join de S1 y actualiza su entrada de tabla de enrutamiento multicast (H1,G1) con la olist actualizada especificando la interfaz a S1.

Ahora los paquetes multicast enviados por H1 fluyen de H1 → L1 → S1 → R1 → S2 → L4 → H5. El tráfico está ahora fluyendo entre la fuente y el oyente H5, como se muestra en la Figura 8-5.

**[Figura 8-5. Árbol (*, G1) conectando la fuente H1 al oyente H5]**

Sin embargo, esta es una ruta no óptima entre la fuente y el oyente. Hay dos rutas más cortas entre H1 y H5: (L1, S1, L4) y (L1, S2, L4). Por lo tanto, incluso después de que se establece un árbol de distribución multicast, los hosts y routers colaboran para optimizarlo. Eso es lo que veremos suceder ahora. La siguiente secuencia de pasos se ilustra en la Figura 8-6.

**[Figura 8-6. Configuración del árbol (H1, G1) vía PIM-SM]**

1. L4 no sabe o no le importa si la ruta de L4 a L1 es más corta que su árbol (*,G1) actual. Sabe que tiene información sobre una fuente específica para (H1,G1). Consulta la tabla de enrutamiento unicast para identificar la ruta más corta a H1. Descubre que tiene dos rutas posibles, vía S1 y S2. L4 elige una de estas dos rutas vía el método usual de balanceo de carga. Asumamos que elige S2. L4 envía un PIM Join para el mensaje (H1,G1) a S2. Crea una ruta multicast (H1,G1) con la olist como H5, y la interfaz RPF como la interfaz a S2.

2. S2 recibe el PIM Join de (H1,G1). Consulta la tabla de enrutamiento unicast para la ruta a H1 y aprende que sale por la interfaz hacia L1. S2 luego construye una entrada de tabla de enrutamiento multicast (H1,G1) con la OIF siendo la hacia L4 y la interfaz RPF siendo la interfaz hacia L1. A continuación, porque la entrada de ruta multicast para (H1,G1) es nueva, genera un PIM Join de (H1,G1) a L1.

3. L1 recibe el PIM Join de (H1,G1) y agrega S2 a la entrada de tabla de ruta multicast para (H1,G1).

En este punto, el tráfico multicast de H1 en el grupo G1 fluye de H1 → L1 → S2 → L4 → H5. Este es el árbol óptimo. Decimos que L4 ha hecho un **SPT switchover** para (H1,G1). La Figura 8-7 muestra los routers involucrados en la ruta de distribución multicast en gris, y el flujo de tráfico optimizado como líneas azules. Sin embargo, como se muestra por las líneas negras, todavía hay estado para la ruta (*,G1) más grande en la red. L1 sigue enviando el stream multicast para G1 de H1 tanto a S1 como a S2, porque S1 todavía tiene un PIM Join válido para (H1,G1).

**[Figura 8-7. Árbol (H1, G1) conectando la fuente H1 al oyente H5]**

Para evitar este ancho de banda desperdiciado al RP, necesitamos notificar al RP que deje de enviar tráfico para (H1,G1) a S2. Según las reglas de PIM-SM en la sección 4.5.6 de RFC 7761, L4 no puede iniciar la poda del árbol, porque L4 definió la misma interfaz RPF tanto para las interfaces (S,G) como (*,G). Ambas apuntan a la interfaz de S2. Porque S2 es el router con una interfaz RPF diferente para las interfaces (H1,G1) y (*,G1), es S2 el que debe hacer algo. Así, en el siguiente PIM Join que S2 envía al RP para su stream (*,G1), incluye una bandera especial llamada **bandera (S,G,RPT) Prune**. La presencia del calificador (S,G,RPT) Prune le dice al receptor del PIM Join que el emisor del PIM Join sigue interesado en recibir tráfico para el grupo (*,G1), pero no para streams originados por la fuente especificada.

En nuestro ejemplo, S2 envía el PIM Join para (*,G1) a R1 con el (S,G,RPT) Prune para la fuente H1 a R1. Al procesar este mensaje, R1 elimina S2 de la olist para la ruta multicast (H1,G1).

La secuencia de pasos que siguen a la poda se ve como se muestra en la Figura 8-8.

**[Figura 8-8. Flujo de mensaje PIM (S,G,RPT) prune para (H1,G1)]**

1. S2 nota que tiene un estado (H1,G1) y (*,G1), con una interfaz RPF diferente para cada. Dispara un **timer Override**. El punto de este timer es prevenir una ráfaga de mensajes Join de golpear el router upstream, todos con el bit (S,G,RPT) establecido. Si S2 recibe un PIM Join para (*,G1) con el bit (S,G,RPT) establecido, cancela el timer override porque alguien más ya tuvo la misma idea y ha enviado eso en el mensaje. S2 puede procesar el mensaje inmediatamente y así el mensaje (S,G,RPT) para (H1,G1) va al RP. En nuestro ejemplo, ningún otro nodo envía el (*,G1) Join con el (S,G,RPT) establecido para la fuente H1. Así, cuando el timer override expira, S2 generará un PIM Join para el mensaje (*,G1) con el bit (S,G,RPT) establecido para la fuente H1 y enviará esto hacia el RP, en nuestro caso la interfaz a R1.

2. R1 recibe este PIM Join, nota el calificador (S,G,RPT) para la fuente H1, y elimina la interfaz hacia S2 de su olist para (H1,G1). En este punto, la olist para (H1,G1) está vacía en el RP. Esto dispara que R1 envíe un PIM Prune en el árbol (H1,G1) hacia su interfaz RPF, que es la interfaz a S1 en nuestro caso.

3. S1 recibe el PIM Prune para (H1,G1) y elimina la interfaz hacia R1 de la olist para la entrada de ruta multicast (H1,G1). En este punto, nota que la olist para (H1,G1) está vacía. Así que envía un PIM Prune para (H1,G1) a L1.

4. L1 recibe el PIM Prune para (H1,G1) de S1 y elimina S1 de la olist para su entrada de ruta multicast (H1,G1). Ahora los paquetes están fluyendo óptimamente entre la fuente y el oyente y no hay ancho de banda desperdiciado.

Resumamos el flujo de paquetes de control en esta discusión:

• Los mensajes PIM Join/Prune del stream multicast (*,G) fluyen hacia el RP.
• Los mensajes PIM Join/Prune del stream multicast (S,G) fluyen hacia la fuente, S.
• Una verificación RPF asegura que un paquete multicast se acepta solo en la interfaz que necesita ser.
• En presencia de multipath, la selección de interfaz RPF elige una de las muchas rutas usando los mecanismos usuales de balanceo de carga de flujo.
• PIM no construye su propia copia de la topología, sino que depende de lo que construyó la topología unicast. Por eso se llama "Independiente de Protocolo".
• El RP mantiene estado (*,G) y (S,G) según corresponda para conectar fuentes y oyentes independientemente del orden en que se unan.
• El procesamiento de mensajes PIM Join/Prune se hace independientemente por cada nodo. Estos mensajes nunca se reenvían, su recepción podría disparar la máquina de estado en el nodo receptor para generar su propio mensaje PIM Join/Prune.

Puede haber notado que la máquina de estado es bastante complicada con múltiples partes móviles, incluyendo procesamiento incluso en nodos intermedios.

Consideremos a continuación algunos otros escenarios y el comportamiento en esos casos.

#### R1 elige S2 como la ruta para alcanzar H1

En el paso 7 de la Figura 8-4, si R1 elige S2 en lugar de S1 para enviar el PIM Join de (H1, G1), S2 está ahora recibiendo dos PIM Joins: uno de L4 para (*, G1) y uno de R1 para (H1, G1). Estos dos no entran en conflicto, pero resultan en dos entradas de ruta multicast separadas: una entrada (*, G1) con la olist hacia L4 y el RPF siendo la interfaz hacia el RP R1, y una entrada (H1, G1) con la olist incluyendo las interfaces hacia tanto R1 como L4 con el RPF siendo la interfaz hacia L1. Así, los paquetes de la fuente H1 para el grupo multicast G1 golpean la entrada de ruta multicast para (H1,G1). De manera similar, los paquetes para el grupo G1 de una fuente diferente a H1 golpean la entrada (*,G1). Esto demuestra la búsqueda LPM funcionando también para enrutamiento multicast, igual que lo hace para enrutamiento unicast.

#### H5 señala interés en una fuente específica: (H1,G1) en lugar de (*,G1)

Si H5 usa IGMPv3 para señalar interés en solo un receptor específico, H1, L4 envía un PIM Join directamente para el stream multicast (H1,G1). Esto significa que los pasos delineados en la Figura 8-4 no ocurren, y la interacción del protocolo procede directamente a los pasos delineados en la Figura 8-7, con la ausencia obvia de cualquier estado asociado con (*,G1).

#### EL OYENTE COMIENZA PRIMERO

Ahora consideremos el reverso del escenario en la sección anterior. Esta vez, un oyente se une a un grupo multicast antes que cualquier fuente. La Figura 8-9 ilustra la secuencia de pasos.

**[Figura 8-9. Flujo de control PIM cuando el oyente comienza antes que la fuente: (*,G)]**

1. El juego comienza esta vez con H5 expresando interés en un grupo (*,G1) vía un mensaje IGMP.

2. L4 recibe este mensaje IGMP y envía un PIM Join en el grupo (*,G1) hacia el RP, eligiendo S2 como la opción entre S1, S2 y S3. L4 crea una ruta multicast para (*,G1) con una interfaz RPF consistiendo de la interfaz a S2 y una olist conteniendo la interfaz apuntando a H5.

3. S2 recibe el PIM Join y crea una ruta multicast (*,G1) con la interfaz RPF como la interfaz apuntando a R1 y la olist conteniendo la interfaz apuntando a L4. S2 luego genera un mensaje PIM Join para (*,G1).

4. R1 recibe este Join y crea un estado (*,G1) con la OIF siendo la interfaz apuntando a S2. Porque R1 no tiene información sobre ninguna fuente, no tiene interfaz RPF que establecer. En este punto, los oyentes y el RP están listos para entrar en acción si escuchan sobre una fuente.

5. Una fuente H1 comienza a enviar tráfico al grupo G1. Como en el caso anterior, L1 atrapa este paquete, lo encapsula en un mensaje PIM Register, y lo envía como un paquete unicast destinado al RP, R1.

6. R1 recibe este mensaje PIM Register y, después de mirar su estado, se da cuenta de que hay un oyente interesado en este grupo multicast.

7. R1 genera un PIM Join para (H1,G1) hacia la fuente, H1. Asuma que elige S1 como la ruta a H1, como antes. R1 establece la interfaz RPF como la interfaz a S1 y la olist conteniendo la interfaz a S2, de la cual había recibido el PIM Join para (*,G1).

8. S1 recibe el PIM Join para (H1,G1) y crea una ruta multicast para (H1,G1) con una interfaz RPF consistiendo de la interfaz apuntando a L1 y la olist conteniendo la interfaz apuntando a R1. Luego genera un PIM Join para (H1,G1) y lo envía a L1.

9. L1 recibe el PIM Join y crea una ruta multicast (H1,G1) con la olist conteniendo la interfaz hacia S1 y la interfaz RPF siendo la interfaz hacia H1.

El stream de datos multicast ahora fluye de H1 → L1 → S1 → R1. Cuando este stream golpea R1, R1 envía un PIM Register Stop en (H1,G1) a L1, del cual había recibido el mensaje PIM Register original. En este punto hemos establecido estado con tráfico fluyendo de H1 a H5 vía el RPT compartido. L4 ejecuta el SPT switchover tal como se describió antes para cambiar la ruta a la ruta más óptima de H1 a H5. El resultado final es el mismo ya sea que el oyente se una primero o la fuente comience a transmitir primero.

¿Qué pasa si H5 había enviado un IGMP Join en (H1,G1) en lugar de (*,G1) antes de que H1 tuviera oportunidad de comenzar? Sin información sobre G1 en ningún lugar de la red, porque el comportamiento de un PIM Join para un stream multicast (S,G) es fluir hacia la fuente, el resultado es que solo L4, S2 y L1 tienen estado para (H1,G1). Sin embargo, es posible que haya otros oyentes interesados en un stream multicast (*,G1). Esta información es conocida solo por el RP. Por lo tanto, cuando H1 comienza a enviar el stream de datos multicast para G1, L1 todavía debe hacer la lógica de enviar un PIM Register al RP, que debe manejarlo. Si el RP no tiene oyentes (*,G1) registrados, envía un PIM Register Stop inmediatamente. Si tiene oyentes registrados, construye el estado (H1,G1) como en los pasos 7 a 9 de la Figura 8-9.

Esta secuencia de operaciones, asumiendo ningún otro oyente interesado, se ve como se muestra en la Figura 8-10. El stream multicast continúa fluyendo hacia H5 mientras L1 y el RP están trabajando a través del proceso PIM Register.

**[Figura 8-10. Flujo de control PIM cuando el oyente comienza antes que la fuente: (S,G)]**

Considere el caso en el que H5 envía un mensaje IGMP Join (H1,G1) y la secuencia de operaciones en la Figura 8-10 tiene lugar. El RP no sabe del tráfico fluyendo de L1 a L4 vía S2. Ahora si H6 envía un mensaje IGMP Join, pero para la ruta general (*,G1), si L4 meramente sigue la secuencia de pasos descrita para el mensaje (*,G1) de H5, L4 podría obtener paquetes multicast duplicados. Esto es porque el árbol SPT estaría entregando una copia, y el RPT estaría entregando la otra copia. El mensaje (S,G,RPT) Prune entra en acción nuevamente en S2, asegurando que los paquetes duplicados se detengan.

En otro ejemplo, si H3 opta por recibir el stream multicast (H1,G1), la replicación de paquetes más óptima sería que L1 envíe una copia a S2, que luego envía una copia por la interfaz a L2 y otra a L4. Sin embargo, porque cada router decide independientemente la ruta a la fuente para el árbol (S,G), L4 podría elegir S1 como la ruta a H1 mientras L2 elige S2 como la ruta a H1 (ninguna otra ruta es tan corta a H1 como vía S2 desde L3). En esta situación, L1 enviaría una copia cada una a S1 y S2, y S1 enviaría una copia a L4 mientras S2 enviaría una copia a L2. Así que el árbol de distribución multicast no siempre está garantizado de ser predecible en presencia de múltiples rutas entre la fuente y un conjunto de oyentes.

#### ¿CÓMO SE ATRAPA EL PRIMER PAQUETE A LA CPU?

Las discusiones anteriores mencionaron que las copias de paquetes del stream de datos multicast se enviaron a PIM para hacer cosas como PIM Register, comenzar un PIM Join, etc. ¿Cómo sucede exactamente esta trampa?

Cada FHR establece una ruta multicast para atrapar todos los paquetes multicast. Esta entrada envía el paquete solo al plano de control. La entrada causa que el silicio de conmutación (o pila de reenvío de paquetes de software) envíe un paquete perteneciente a una nueva fuente para un grupo multicast al plano de control, que luego entrega el paquete al proceso PIM.

Después de que se crea una entrada (S,G) en el FHR, el FHR envía mensajes PIM Register periódicos. Después de que el RP no tiene necesidad de los paquetes register o ve datos multicast fluyendo para el (S,G), enviará un mensaje Register Stop. Luego el FHR cambia a enviar mensajes PIM Null. El mensaje PIM Null Register se envía sin una copia del paquete de datos multicast. Para disparar el mensaje PIM Null Register del router, la entrada (S,G) se marca para enviar una copia del paquete de datos multicast al plano de control, además de reenviar el paquete a oyentes interesados. Así, si la fuente deja de enviar mensajes, los mensajes Null Register también se detendrán y la ruta puede ser eliminada.

En un LHR, la recepción de un paquete de datos multicast dispara la creación de una entrada (S,G) de la entrada (*,G) presente si un IGMP Join contenía solo una entrada (*,G). El IGMP Join disparará el envío periódico de un mensaje PIM Join. Y un IGMP Leave causa que el router envíe un mensaje PIM Leave. Antes de la recepción de un stream de datos multicast, si el IGMP Join expresa interés en solo una ruta general (*,G), hay solo una entrada de ruta multicast (*,G) en el last-hop router. Esta entrada también se marca para enviar una copia al plano de control. Una nueva fuente para un grupo dispara una copia al plano de control. Después de que se ha creado la entrada de ruta multicast (S,G) para una fuente específica del grupo multicast, la entrada (*,G) no será elegida, gracias a la lógica LPM de IP.

### RPs Múltiples y MSDP

Un solo RP no es una solución robusta. ¿Qué pasa si ese RP falla? Para evitar esto, se recomienda que ejecute más de un RP en una red enrutada multicast. Típicamente, en una red PIM-SM, los RPs comparten una dirección anycast para que los hablantes PIM puedan usar el RP más cercano. Los RPs ejecutan un protocolo llamado **MSDP** para sincronizar el estado (S,G) a través de los RPs. El beneficio del RP anycast es la simplificación en la configuración para los no-RPs. Especificar una sola dirección IP para el RP y permitir que el enrutamiento unicast elija el RP PIM más cercano para procesar el paquete permite a todos los RPs compartir la carga de ser un RP. También ayuda con un switchover robusto cuando uno de los RPs falla, porque el enrutamiento unicast automáticamente enrutará el paquete al siguiente RP más cercano.

Con RP anycast, los administradores obtienen el beneficio de una configuración vastamente simplificada sin tener que preocuparse sobre decidir a priori cómo distribuir la carga de un RP manualmente entre los diferentes RPs y cómo elegir el RP de respaldo. La única pieza faltante es la sincronización del estado PIM a través de los RPs para permitir disrupción mínima cuando las cosas cambian. MSDP es el protocolo que proporciona esa sincronización.

MSDP fue introducido para permitir que RPs ejecutándose en diferentes ISPs sincronicen información de estado de enrutamiento multicast entre sí para árboles de distribución multicast construidos a través de múltiples empresas diferentes. Como BGP, MSDP soporta peers MSDP internos y externos, donde los peers internos son los que están dentro del mismo dominio de enrutamiento. Para nuestra discusión, el peering interno es el único que importa.

MSDP sincroniza estado (S,G) entre los RPs, no (*,G). MSDP corre sobre TCP y forma una malla completa teniendo cada router MSDP hacer peer por separado con cada otro router MSDP ejecutándose en la red enrutada multicast. MSDP se usa solo con PIM-SM en el uso actual. MSDP es un protocolo experimental IETF y no está especificado para IPv6, principalmente porque hubo falta de necesidad para esto en IPv6. MSDP está especificado en RFC 3618.

¿Por qué necesitábamos un nuevo protocolo? ¿No podría PIM mismo haber sido usado para este propósito? El único trabajo de PIM es construir y mantener árboles de distribución multicast, tanto compartidos (RPT) como específicos de fuente (SPT). PIM no tiene soporte para distribuir o sincronizar estado que no afecte su propósito primario.

Alternativamente, ¿no podría BGP haber sido usado en lugar de definir un nuevo protocolo? Mi especulación es que no había razón fuerte para un protocolo independiente para este caso de uso. Así, MSDP no es un RFC estándar, sino uno experimental, y el trabajo adicional en él ha sido discontinuado. Sin embargo, es popular donde se usan multicast y RPs anycast. No discutimos MSDP más en este libro.

NX-OS de Cisco tiene una extensión PIM propietaria para sincronizar estado RP, especialmente cuando se usa con RP anycast. Esta extensión permite al RP que recibe un mensaje PIM Register enviarlo a todos los otros peers RP definidos.

## PIM-SM en el Centro de Datos

El multicast en una topología Clos es una bestia interesante. El uso generalizado de la topología Clos es una adición relativamente nueva a las redes de conmutación de paquetes. El centro de datos cloud native evita el uso de multicast debido a la complejidad que trae para mantener una red robusta y confiable. Como declaramos al inicio de este capítulo, el caso de uso primario para multicast en el centro de datos es en casos con virtualización de red, donde la cantidad de multicast en la red overlay L2 es bastante sustancial.

Como resultado, el uso de multicast en redes Clos no disfruta de la madurez que viene del despliegue generalizado. Dicho esto, veamos el uso de multicast, específicamente el uso de PIM, dentro del centro de datos. Dado que PIM-SM es el protocolo de control multicast más popular dentro de una empresa, comenzamos la discusión con el estudio del uso de PIM-SM en topologías Clos.

La primera pregunta que surge es dónde localizar el RP en una topología Clos: en las espinas (para un Clos de dos niveles) o super-espinas (tres niveles), o en las hojas, por incongruente que suene.

Comencemos con el caso simple: Clos de dos niveles. Si elegimos la espina como el RP, estamos violando un principio fundamental de la topología Clos: la espina es meramente un nodo conectivo, no uno con servicios. Si decidimos ignorar eso y proceder, no podemos ignorar otro principio fundamental de la topología Clos: lo que hace a una espina, debe hacerlo a todas las espinas. No puede hacer un caso especial para solo un subconjunto de espinas, por todas las razones que hemos discutido anteriormente.

Continuando esta lógica, si hacemos todas las espinas en RPs, sí obtenemos mejor resistencia del RP. Sin embargo, esto implica que desplegamos MSDP para mantener el estado (*,G) y (S,G) sincronizado en los RPs, porque diferentes hojas podrían terminar registrándose con diferentes RPs.

En el centro de datos, BGP es el protocolo de enrutamiento unicast más comúnmente usado. Sin embargo, el uso de BGP previene que las espinas hablen entre sí por defecto (ver Capítulo 15 para detalles). Para asegurar que las espinas puedan hablar entre sí, necesita proporcionar configuración adicional (allowas-in 1, descrito en "Razón para allowas-in 1"). Pero usar esto realmente crea el escenario desalentado de path hunting (discutido en el Capítulo 5). Es mejor usar una configuración más restringida que permite a las espinas ver solo la dirección IP de unas a otras y no mucho más (allowas-in origin en FRR).

Pero incluso con esto tenemos un problema. En la Figura 8-1, si hacemos todas las espinas, S1 a S3, el RP, asumamos que cuando L4 envía un PIM Register para el interés de H5 en el grupo (*,G1), elige S3 en lugar de S2 porque ambos son iguales en los ojos de L4. Ahora cuando H1 comienza a enviar tráfico en el grupo G1, el mensaje PIM Register de L1 va a S1, que crea estado para (H1,G1) y sincroniza esto con las otras espinas vía MSDP. Sin embargo, no hay manera para S3 de recibir tráfico de L1 con BGP. Así, hemos puesto en agujero negro el tráfico multicast de una fuente específica a un oyente en el evento de una falla de enlace (como cuando el enlace entre L1 y S3 falla). Usar OSPF en lugar de BGP sí ayuda a evitar este problema al costo de aumentar el número de protocolos usados en el caso de EVPN. Como razón final para no usar las espinas como RP, considere que usualmente hay un gran número de espinas: comúnmente cuatro u ocho. En tal escenario, una malla completa de RPs sincronizando sobre MSDP parece ser excesivo.

Un enfoque alternativo es usar una o más de las hojas como el RP. Después de todo, si los oyentes todos cambian al SPT tan rápido como sea posible, no debería haber paquetes fluyendo vía el RP. En otras palabras, el comportamiento normal de PIM-SM no debería causar que las hojas tengan tráfico adicional fluyendo continuamente a través de él. Esto parece más lógico y encaja con el modelo de redes Clos, donde los servicios se empujan al borde de la red en lugar de ser jalados al núcleo. Porque la ruta del RP se usa raramente debido al SPT switchover, hay beneficio de optimización de ruta al usar las hojas de salida como el RP.

En consideración de todas estas restricciones y requerimientos, abogo por usar hojas de salida—en una red Clos de dos niveles o dentro de un pod—como los RPs. Hay comúnmente dos a cuatro hojas de salida, y usarlas parece mucho más eficiente y apropiado que ejecutar los RPs en espinas. La Figura 8-2 asumió este modelo, donde R1 era una hoja de salida, solo dibujada topológicamente de manera diferente. Sin embargo, el uso de hojas de salida sí lleva a un problema de rutas óptimas, al menos inicialmente como vimos en "Construyendo un Árbol de Distribución Multicast", en el que los streams multicast comenzaron muy ineficientes y tuvieron que ser gradualmente optimizados.

En el caso de EVPN (que estudiamos más en el Capítulo 17), cada VTEP sabe sobre cada otro VTEP y las redes virtuales en las que están interesados. Como puede recordar del Capítulo 6, en el uso de multicast con VXLAN, el operador define un grupo multicast asociado con cada red virtual. Los frames multidestino en una red virtual como broadcast, multicast y unicast desconocido se envían como multicast, con el grupo multicast asociado como la dirección IP de destino.

En este escenario, PIM-SM y RP son útiles para conectar fuentes y grupos multicast que son desconocidos al inicio. Como se discutió anteriormente, si el endpoint envía un IGMP Join para un (S,G), el FHR de este endpoint construye un árbol (S,G) hacia la fuente, evitando completamente el RP. En el caso de EVPN, los grupos de interés y las fuentes en cada uno de esos grupos se conocen con anticipación, como resultado de los anuncios EVPN. Así, cada VTEP puede automáticamente comenzar a construir los árboles (S,G) para todos los grupos multicast que le interesan.

Esto lleva a una configuración y mantenimiento mucho más simple y menos complicado de la red multicast. Aunque hay una propuesta para implementar esto en FRR, esto no ha sucedido aún. Las simplificaciones que resultan de tal propuesta incluyen las siguientes:

• No necesidad de configurar RPs
• No necesidad de usar MSDP
• No preocuparse sobre cambiar de RPT a SPT
• Solución de problemas más simple, porque hay mucha menos configuración y protocolos para hacer que el multicast funcione correctamente

### PIM-SM y Unnumbered

Hemos discutido el uso de OSPF y BGP con interfaces unnumbered como una manera eficiente de abordar la complejidad innecesaria de configurar redes de enrutamiento. La implementación de PIM con el uso de redes unnumbered requiere unas palabras.

Cuando usa OSPF unnumbered, asigna la dirección IP del loopback (o VRF apropiada) a cada interfaz. PIM elige la dirección IP de la interfaz como la fuente para enviar sus paquetes. Sin embargo, con BGP unnumbered, ni siquiera hay una dirección IP en la interfaz. Así que la implementación PIM debe elegir la dirección IP del loopback (o VRF apropiada) para originar los paquetes.

## Resumen

"¿Cree que conoce el enrutamiento? Espere hasta que escuche sobre multicast." Este es un dicho frecuentemente citado entre practicantes y diseñadores de red. Solo tocamos las partes del protocolo multicast que son relevantes para su uso en el centro de datos. Sospecho que está tan confundido como la mayoría de la gente con el enrutamiento multicast. Esto también debería explicar por qué los centros de datos cloud native desaprueban el multicast enrutado y prohíben el multicast en general de sus redes. Puede ser una fuente inmensa de dolor para solucionar problemas cuando las cosas van mal.

---

**Nota sobre las figuras mencionadas**: Las figuras 8-1 a 8-10 y la Tabla 8-1 referenciadas en el texto original contienen diagramas técnicos y tablas que ilustran:

- Topologías de red multicast
- Flujos de mensajes PIM
- Árboles de distribución multicast
- Configuraciones de red Clos
- Tipos de paquetes del protocolo PIM

Estas figuras son esenciales para comprender completamente los conceptos de enrutamiento multicast presentados en el capítulo.