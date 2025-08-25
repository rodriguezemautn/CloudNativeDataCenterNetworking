# Capítulo 6. Virtualización de Redes

*"Es por lo que venimos, para contemplar todas esas capas, expuestas."*  
—Wendy Barker

La computación en la nube es posible únicamente gracias a las tecnologías que permiten la virtualización de recursos. Si vas a tener múltiples endpoints virtuales compartiendo una red física, pero diferentes endpoints virtuales pertenecen a diferentes clientes, la comunicación entre estos endpoints virtuales también necesita estar aislada unos de otros. En otras palabras, la red es también un recurso, y la virtualización de redes es la tecnología que permite el compartir una infraestructura de red física común. En el centro de datos, el uso de virtualización de redes no se limita a la computación en la nube. Este capítulo por tanto busca familiarizar al ingeniero o arquitecto de redes con esta tecnología fundamental.

Este capítulo ayuda a un ingeniero o arquitecto de redes a responder las siguientes preguntas:

• ¿Qué es la virtualización de redes?
• ¿Cuáles son los usos de la virtualización de redes?
• ¿Cuáles son las diferentes opciones en virtualización de redes?
• ¿Cuáles son las opciones del plano de control para la virtualización de redes?
• ¿Cómo funcionan el bridging y routing con VXLAN?

## ¿Qué es la Virtualización de Redes?

La virtualización de redes permite a un operador de red dividir una sola red física en múltiples redes virtuales aisladas. El concepto es similar a la virtualización de servidores. En la virtualización de servidores, el elemento de cómputo que consiste en CPU, memoria e interfaces de E/S se divide en múltiples elementos de cómputo virtuales. Cada elemento de cómputo virtual cree que es la única instancia ejecutándose en la máquina y no está consciente de los otros elementos de cómputo virtuales. La VM ve una abstracción de la CPU, memoria e interfaces de E/S que en realidad están siendo compartidas e intercambiadas entre múltiples VMs. El software de virtualización de servidores, llamado hypervisor, proporciona una abstracción genérica de un elemento de cómputo y aísla cada instancia virtual de las otras.

En redes de paquetes, cada red virtual asume que posee los siguientes recursos:

• Interfaz o enlace
• Tablas de forwarding
• Otras tablas como para hacer cumplir políticas (control de acceso, por ejemplo) y realizar otra manipulación de paquetes (Network Address Translation [NAT], por ejemplo)
• Buffers de paquetes y colas de enlace

A un nivel más alto de abstracción, cada red virtual asume que es toda la red. Para permitir esta ilusión, cada red virtual está aislada de otras redes virtuales. Para habilitar la ilusión de poseer todo el espacio de direcciones, la tabla de forwarding de paquetes se particiona a través de las múltiples redes virtuales. Para asegurar el aislamiento del tráfico entre redes virtuales, ya sea que se asigne una interfaz completa a una red virtual, o que una sola interfaz se divida lógicamente para cada red virtual que comparte ese enlace.

Para habilitar el compartir eficiente, la partición del recurso es dinámico y de grano fino. Cada recurso se etiqueta con la red virtual a la que pertenece. Por ejemplo, para habilitar el compartir una interfaz física a través de múltiples redes virtuales, el header del paquete lleva un identificador de red virtual. Las búsquedas de headers de paquetes en las tablas de forwarding y de flujo se califican entonces con este ID de red virtual de un paquete. 

Así como puede haber más redes virtuales que interfaces físicas, relativamente pocos buffers de paquetes y colas de enlace pueden servir a un conjunto mucho más grande de redes virtuales debido a la escasez de estos recursos en comparación con el número de redes virtuales que están presentes. Esto es especialmente cierto en switches, más que para tarjetas de interfaz de red en hosts finales. Entonces los buffers de paquetes y colas típicamente no tienen buffers o colas mínimas garantizadas por red virtual.

> **NOTA**
> 
> Las redes virtuales han sido implementadas tantas veces, de tantas maneras diferentes, como veremos más adelante. Cada tecnología tiene su propio nombre y su propia jerga. El nombre del campo que identifica la red virtual es diferente en cada una de estas tecnologías. VLAN usa VLAN ID, VRF usa un nombre típicamente, las VPNs tienen un VPN ID, VNID significa VXLAN Network ID, y así sucesivamente. No hay un término único para abarcar todos estos en un ID abstracto como identificador de red virtual. Uso VNID para significar este término, pero su expansión oficial es la asociada con VXLAN. Y como testimonio de esta ausencia, a menudo no hay un ID uniforme usado extremo a extremo para identificar la red virtual asociada con un paquete.

Examinamos la virtualización de redes con más detalle después de que entendamos los usos de la virtualización de redes en el centro de datos. Mapearemos los diferentes tipos de virtualización de redes a estos casos de uso más adelante en el capítulo.

## Usos de la Virtualización de Redes en el Centro de Datos

Hay tres casos de uso principales para la virtualización de redes en el centro de datos moderno:

• **Forzar el tráfico a través de ciertos servicios**
• **Proporcionar conectividad de Capa 2 (L2) sobre una red de Capa 3 (L3)**
• **Multitenencia**
• **Separar el tráfico de gestión de switches del tráfico de datos**

Examinemos cada uno un poco más.

### Forzar el Tráfico a Tomar una Ruta Específica

El primer caso de uso es usar virtualización de redes para forzar el tráfico a través de ciertos nodos que proporcionan un servicio específico. Un ejemplo simple es un firewall entre el tráfico externo al centro de datos y la red interna. Por ejemplo, los servidores pueden comunicarse entre sí internamente para devolver los resultados de una consulta externa. Por tanto, es importante asegurar la seguridad del centro de datos asegurando que solo estos servidores que dan hacia el exterior puedan comunicarse con el mundo externo, y que un ataque a estos servidores no comprometa la red interna. (Asumo que el firewall mismo no está comprometido.) Este es un caso de uso común de virtualización de redes dentro del centro de datos.

La Figura 6-1 muestra un diseño típico para este caso de uso. La Figura 6-1(a) muestra la conexión física entre una red externa y una sola red interna. La Figura 6-1(b) muestra cómo se logra la separación creando redes virtuales separadas para la red externa y la red interna. El tráfico entre las redes virtuales internas y externas debe pasar a través del firewall porque el firewall es el único nodo con conexiones en ambas redes, la interna y la externa. La Figura 6-1(b) podría parecer como una configuración tradicional de firewall, pero aquí los dos routers de borde son realmente el mismo router. Su tabla de routing se divide en dos, de manera que un lado (la red interna) no puede hablar al otro lado (la red externa) directamente.

![Figura 6-1. Forzar tráfico a través de un firewall](imagen-6-1)

Si hay múltiples redes internas, cada una con diferentes políticas para comunicarse con el mundo exterior, crear múltiples redes virtuales es una solución práctica para este caso de uso.

Este caso de uso para virtualización de redes también es valioso cuando los requisitos de cumplimiento fuerzan que ciertas clases de tráfico sean explícitamente autorizadas para que ocurra la comunicación. Al forzar tal tráfico en redes virtuales separadas y usar firewalls únicamente para permitir el flujo de tráfico a través de las redes virtuales, el ingeniero de redes puede demostrar cumplimiento (vía logs, por ejemplo).

### Aplicaciones que Requieren Adyacencia L2

Muchas aplicaciones, predominantemente en el espacio empresarial, todavía dependen de conectividad L2. Por ejemplo, VMware demanda que se mantenga conectividad L2 para soportar VMotion. Aunque se ha demostrado que VMotion puede funcionar sin requerir conectividad L2, o no está soportado por VMware o los administradores de VMware son renuentes a dejar ir un método probado y testado. Otro ejemplo es el uso de multicast L2 (o broadcast) para detectar nuevos miembros del cluster y para mantener la membresía del cluster.

Cualquiera que sea la razón, este requisito de mantener conectividad L2 requiere que funcione sobre una red L3 porque el centro de datos moderno con la topología Clos es inherentemente L3. La virtualización de redes se usa para proporcionar esta funcionalidad.

### Nube

El caso final para virtualización de redes está en las nubes. Las nubes son inherentemente multitenant, con un proveedor de servicios en la nube soportando múltiples clientes en una infraestructura común y compartida, ya sea de cómputo o de redes. La virtualización de redes es una tecnología fundamental para este caso de uso.

### Separar la Red de Gestión de Switches del Tráfico de Datos

El uso más ubicuo de virtualización de redes en el centro de datos es su uso para mantener el tráfico de gestión de switches separado del tráfico de datos. Cada switch tiene un puerto Ethernet separado, fuera de banda, que se usa únicamente para que los servidores de gestión se comuniquen con el switch. Por ejemplo, tareas de gestión de switches como descarga de imágenes, acceso vía SSH, configuración vía automatización de redes, monitoreo vía SNMP, y otras soluciones se realizan comúnmente sobre esta red de gestión fuera de banda separada. Este puerto de gestión Ethernet no está conectado al silicio de conmutación de paquetes y no necesita que el driver del silicio de conmutación esté presente para configurar el switch. Esta es la manera más común que he encontrado en cómo los operadores gestionan switches (routers o bridges, solo para ser claro). El tráfico de datos—es decir, el tráfico para el cual existe esta red—no usa esta red de gestión. Discutimos la noción de una ruta por defecto en el Capítulo 5. El tráfico de datos requiere una ruta por defecto diferente comparada con la de esta red de gestión. La única manera para un switch de tener dos rutas por defecto separadas es vía el uso de Virtual Routing and Forwarding (más sobre esto en un momento). Management VRF es un concepto bien conocido entre operadores de redes.

## Modelos de Virtualización de Redes

Las soluciones de virtualización de redes pueden clasificarse a lo largo de dos dimensiones principales: por la abstracción de servicio que proporcionan (L2 o L3), y si son basadas en inline u overlay. Hay otras maneras de clasificar las soluciones de virtualización de redes, como por el tipo de encapsulación usada, pero considero esas como detalles en lugar de un modelo de clasificación de alto nivel. Otra manera de diseccionar la virtualización de redes es por la naturaleza del plano de control. Sin embargo, considero esa una discusión ortogonal, que examinamos por separado. Otra abstracción de virtualización es la de network namespaces usados en contenedores, que examinamos en el Capítulo 7.

### Abstracción de Servicio: L2 o L3

Aunque las redes tradicionalmente se dividen en siete capas, desde la perspectiva de virtualización de redes, las únicas que importan son L2 y L3. Por encima de estas dos capas, la funcionalidad es más una virtualización de servicios que virtualización de redes. Tanto las redes virtuales L2 como L3 son populares, dentro y fuera del centro de datos.

#### REDES VIRTUALES L2

Como una abstracción de servicio L2, una red virtual L2 no hace suposiciones sobre la capa de red en la cual se rutea el paquete. Asume que el forwarding de paquetes usa la tabla de forwarding L2 (o MAC) y que las direcciones son únicas a través de toda la capa L2. Pero una red virtual L2 no hace que las direcciones IP sean únicas a través de redes virtuales L2, de la manera que lo hace para una dirección MAC. El abuelo de las redes virtuales es la red de área local virtual (VLAN) que proporcionó una abstracción de servicio L2.

En bridging tradicional (incluyendo con VLANs), STP construye un solo árbol a través de la red bridgeada para reenviar todos los paquetes, incluyendo paquetes unicast y multidestino (unicast desconocido, multicast, y broadcast). Así, las tramas unicast y multidestino siguen la misma ruta. Con VLANs, a menudo se crea un árbol separado por VLAN.

No todas las tecnologías de redes virtuales L2 soportan este modelo, especialmente aquellas que no usan STP. El modelo de una sola ruta para tramas unicast y multidestino no está soportado, por ejemplo, por EVPN con VXLAN, TRILL estándar, o FabricPath de Cisco. Muchos operadores de redes inicialmente desconfiaban de esta diferencia en comportamiento en redes EVPN y TRILL. Pero después de que se dieron cuenta de que las aplicaciones no sufrían como consecuencia de este cambio, los operadores de redes dejaron de preocuparse por esta diferencia en comportamiento de forwarding entre redes bridgeadas virtuales y físicas.

#### REDES VIRTUALES L3

Como una abstracción de servicio L3, una red virtual L3 proporciona direcciones L3 únicas. Así como en redes físicas, una red virtual L3 es a menudo—si no siempre—una red IP. Cada red virtual L3 obtiene su propia copia de la tabla de routing. La tabla de routing de cada red virtual se puebla similar a la tabla de routing de una red física: ya sea administrativamente o dinámicamente por un protocolo o por el stack de red. Si la tabla de routing se puebla por un protocolo de routing, hay ya sea instancias separadas del protocolo de routing—una por red virtual L3—o hay una sola instancia del protocolo de routing que puede distinguir entre las direcciones de las diferentes redes virtuales L3. Ambos modelos son bastante populares y comunes.

La tecnología de redes virtuales L3 más común es la VPN. Las VPNs dependen de una abstracción fundamental requerida para soportar redes virtuales L3 llamada Virtual Routing and Forwarding (VRF). La tarea primaria de VRF es proporcionar una tabla de routing separada para cada red virtual L3. Esto se hace a menudo agregando un campo VRFID a la búsqueda de tabla de routing. En la implementación más simple de VRF, el VRFID se deriva de la interfaz de entrada del paquete. El paquete mismo no proporciona ninguna información de la cual se pueda derivar el VRFID. Sin embargo, una VPN lleva un VPN ID en el paquete.

Las VPNs han evolucionado desde entonces para soportar redes virtuales L2, también. Entonces una VPN que soporta una red virtual L3 se llama a menudo una L3VPN para distinguirla de una L2VPN.

### Redes Virtuales Inline versus Overlay

El otro eje de clasificación primario para redes virtuales es si la red virtual se implementa como una red inline o una red overlay. En el modelo inline, cada salto entre la fuente y el destino está consciente de la red virtual a la que pertenece el paquete y usa esta información para hacer búsquedas en la tabla de forwarding. En el modelo de red overlay, solo los bordes de la red mantienen registro de las redes virtuales; el núcleo de la red no está consciente de las redes virtuales. VLAN y VRF son ejemplos del modelo inline de redes virtuales, mientras que MPLS, VXLAN, y otras VPNs basadas en IP son ejemplos del modelo overlay.

Los beneficios primarios del modelo inline son transparencia y overhead reducido de header de paquete. Sin embargo, requerir que cada nodo a lo largo de la ruta esté consciente de las redes virtuales hace que el modelo sea muy no escalable e ineficiente. Escala pobremente porque, mientras llegamos al núcleo de la red, los dispositivos del núcleo deben mantener registro de cada sola red virtual para reenviar paquetes apropiadamente. Es ineficiente porque cualquier cambio a la red virtual afecta a cada nodo en la red. Mientras más partes móviles hay, más posibilidad hay de introducir un error y causar problemas inesperados. Cualquiera que haya desplegado VLANs está bien consciente de estos dos problemas. Lo mismo se aplica para VRFs, también.

Por tanto, las redes virtuales overlay son más populares y preferidas en el centro de datos, especialmente cuando se requieren cientos o miles de redes virtuales. Por esta razón, nos enfocamos en redes virtuales basadas en overlay para el resto de este capítulo.

## Túneles de Red: El Constructo Fundamental de Overlay

A menudo he dicho, cuando las cosas se ponen difíciles, el ingeniero de redes hace que otro túnel funcione. En un caso tras otro, cuando se enfrenta a un problema aparentemente insuperable, se han ideado túneles de red para venir al rescate. Los túneles de red son una tecnología madura, y por eso se usan en la construcción de redes virtuales overlay, también.

Un túnel de red es un constructo suficientemente simple: agregar un conjunto adicional de headers de paquete para ocultar el header del paquete original. Estos headers de paquete adicionales, llamados el header del túnel, contienen una nueva dirección de fuente y destino y se insertan arriba del header del paquete original. La red entre los endpoints del túnel ahora está felizmente inconsciente de todo lo que está debajo del header del túnel. Otra manera de pensar en un túnel de red es como un enlace virtual con el nuevo header del túnel proporcionando la abstracción requerida. De hecho, un túnel se crea como una interfaz de red pseudo en todos los stacks de redes de los que estoy consciente.

Usemos la Figura 6-2 para entender el forwarding de paquetes en túneles de red. R1, R2, y R3 son routers, y su estado de tabla de routing se muestra en las cajas arriba de ellos. Cada flecha ilustra el puerto que el router necesita enviar el paquete para alcanzar el destino asociado con esa entrada. Como se muestra por su tabla de routing, R2 sabe únicamente cómo reenviar paquetes destinados a R1 o R3. Entonces, como se muestra en la Figura 6-2(a), cuando un paquete de A a B alcanza R2, R2 descarta el paquete. En la Figura 6-2(b), R1 agrega un nuevo header al paquete, con un destino de R3 y una fuente de R1. R2 sabe cómo reenviar este paquete. Al alcanzar R3, R3 remueve el header externo y envía el paquete a B porque sabe cómo alcanzar B. Entre R1 y R3, el paquete se considera que está en un túnel de red. Un ejemplo común de túneles de red es el uso de VPNs.

El comportamiento de R1, R2, y R3 se asemeja al comportamiento de un overlay de red virtual. A y B están en una red privada que es desconocida para el router del núcleo R2. Es por esto que las redes virtuales overlay usualmente se implementan por un túnel de red.

![Figura 6-2. Forwarding de paquetes en túneles de red](imagen-6-2)

En un overlay de red virtual, un endpoint de túnel (R1 y R3 en la Figura 6-2) se denomina un network virtualization edge (NVE). El NVE de ingreso, que marca el inicio del overlay de red virtual (R1 en nuestro ejemplo), agrega el header del túnel. El NVE de egreso, que marca el final del overlay de red virtual (R3 en nuestro ejemplo), quita el header del túnel. La red que conecta los NVEs se llama el underlay.

El header del túnel también lleva el ID de red virtual del paquete. El endpoint remoto del túnel puede así dirigir el paquete a la red virtual correcta.

Los túneles de red pueden ser punto a punto o punto a multipunto. En un túnel punto a punto, hay exactamente un solo endpoint en cada extremo del túnel. En un túnel punto a multipunto, hay múltiples endpoints de túnel de egreso para un solo endpoint de ingreso. Es posible que algo de tráfico se envíe a un solo destino incluso en un túnel punto a multipunto, haciéndolo aparecer como punto a punto. Los túneles L3 son típicamente túneles punto a punto, mientras que los túneles L2 pueden ser cualquiera de los dos.

### Beneficios de los Túneles de Red

Los túneles de red son extremadamente populares por las siguientes razones:

#### Escalabilidad

Como se discutió anteriormente, los túneles de red soportan mayor escalabilidad, especialmente en el plano de datos. Considera la topología Clos. Excepto por la capa más baja, ninguna de las otras capas en la topología Clos necesita saber nada sobre redes virtuales. Además, cada switch en la capa más baja necesita saber únicamente las redes virtuales que están conectadas a él. En nubes públicas, que pueden tener millones de redes virtuales, esta es la única solución. Los operadores de nubes públicas más grandes van más allá empujando la capa de túneles hasta los mismos endpoints, logrando incluso mayor escalabilidad.

#### Evitar una actualización completa de equipos

Al restringir únicamente aquellos dispositivos que necesitan saber sobre redes virtuales para soportar túneles de red, el operador de red no necesita actualizar por fuerza el equipo existente para soportar redes virtuales. No hace falta decir que este es un beneficio significativo.

#### Administración simplificada

Este mismo modelo también simplifica la administración de redes virtuales al requerir configuración únicamente de aquellos nodos que necesitan saber de una red virtual. Mientras menos partes móviles, más simple, menos propenso a errores, y por tanto más confiable se vuelve una red.

#### Flexibilidad

Un último beneficio de los túneles de red es que podemos usarlos para otros propósitos además de construir redes virtuales. Esta flexibilidad también se manifiesta en el conocimiento que diferentes niveles de la topología Clos (el host o la capa más baja de Clos) tienen sobre redes virtuales. Un diseño que ilustra esta flexibilidad es tener únicamente ciertos pods dedicados que soporten redes virtuales, si toda la red no lo requiere. Esta solución puede entonces crecer de un solo pod a más pods según se desee en lugar de actualizar todo el equipo porque podrías necesitarlo algún día.

Podrías haber notado que todas las ventajas provienen de una sola elección de diseño: restringir el conocimiento únicamente a los bordes de la red y dejar al resto de la red libre de este conocimiento. Esto también soporta el modelo de infraestructura inmutable de construir redes. Después de que construyes y configuras la red, no se requieren más cambios, liberando a la red en el futuro de errores que podrían introducirse por cambios de configuración o nuevas características.

### Las Desventajas de los Túneles de Red

Ninguna solución está sin sus desventajas, y así sucede con los túneles de red. En la discusión que sigue, si una desventaja específica puede superarse, discutimos la solución, también.

#### BALANCEO DE CARGA DE PAQUETES

Los paquetes tunelizados (o encapsulados) plantean un problema crítico cuando se usan con equipo de redes existente. Ese problema radica en cómo funciona el forwarding de paquetes en presencia de múltiples rutas a un destino. Un nodo tiene la opción de ya sea seleccionar aleatoriamente un nodo al cual reenviar el paquete, o asegurar que todos los paquetes que pertenecen a un flujo tomen la misma ruta.

Como se define en "Flujos y Congestión", un flujo se define aproximadamente como un grupo de paquetes que pertenecen juntos. Más comúnmente, un flujo TCP o UDP se define como la tupla de cinco del dirección IP fuente, direcciones IP destino, el protocolo de Capa 4 (L4) (TCP/UDP), el puerto fuente L4, y el puerto destino L4. Los paquetes de otros protocolos tienen otras definiciones de flujo.

Una razón primaria para identificar un flujo es asegurar el funcionamiento apropiado del protocolo asociado con ese flujo. Si un nodo reenvía paquetes del mismo flujo a lo largo de diferentes rutas, estos paquetes pueden llegar al destino en un orden diferente del orden en el cual fueron transmitidos por la fuente. Esta entrega fuera de orden puede afectar severamente el desempeño del protocolo.

Sin embargo, también es crítico asegurar la utilización máxima de todo el ancho de banda de red disponible; es decir, todas las rutas de red a un destino. Cada nodo de red toma decisiones que balancean los dos tipos de optimización.

Cuando un paquete está tunelizado, los nodos de tránsito o underlay ven únicamente el header del túnel. Usan este header del túnel para determinar qué paquetes pertenecen a un flujo. Un header de túnel L3 típicamente usa un tipo de protocolo L4 diferente para identificar el tipo de túnel (por ejemplo, IP GRE) usa el tipo de protocolo IP 47). Para tráfico entre el mismo NVE de ingreso y egreso, las direcciones fuente y destino son siempre las mismas. Sin embargo, un túnel usualmente lleva paquetes que pertenecen a múltiples flujos. Pero esta información de flujo está embebida dentro del header del túnel. Porque el equipo de redes existente no puede mirar más allá de un header de túnel, todos los paquetes entre los mismos endpoints de túnel de ingreso y egreso toman la misma ruta. Así, los paquetes tunelizados no pueden tomar ventaja completa del multipathing entre los endpoints. Esto lleva a una reducción dramática en el ancho de banda de red utilizado. Las redes tempranas tenían poco multipathing, y entonces esta limitación no tenía impacto práctico. Pero el multipathing es bastante común en redes modernas, especialmente redes de centros de datos. Entonces este problema necesitaba una solución.

Una solución inteligente para este problema fue usar UDP como el túnel. Los routers (y bridges) han balanceado carga de paquetes UDP por mucho tiempo. Como TCP, envían todos los paquetes asociados con un flujo UDP a lo largo de la misma ruta. Cuando se usa como un header de túnel, el puerto UDP destino identifica el tipo de túnel. El puerto fuente no se usa. Entonces el ingreso del túnel establece el puerto fuente como el hash de la tupla de cinco del header del payload subyacente. Asegurar que el puerto fuente para todos los paquetes que pertenecen a un flujo TCP o UDP se establezca al mismo valor permite al equipo de redes más viejo hacer uso máximo del ancho de banda disponible para paquetes tunelizados sin reordenar paquetes del payload subyacente. El Locator Identity Separation Protocol (LISP) fue el primer protocolo en adoptar este truco. VXLAN copió la idea.

#### COMPORTAMIENTO DE NIC

En nodos de cómputo, una NIC proporciona varias funciones importantes para mejorar el desempeño. Una función tal es descargar la segmentación TCP; otra es el cómputo de checksum para paquetes en las capas IP, TCP, y UDP. Realizar estas funciones en el hardware de la NIC libera a la CPU de tener que realizar estas tareas intensivas en cómputo. Así, las estaciones finales pueden transmitir y recibir a un ancho de banda sustancialmente más alto sin quemar ciclos costosos y valiosos de CPU.

La adición de encapsulaciones de paquetes o túneles frustra esto. Porque la NIC no sabe cómo analizar más allá de estos nuevos headers de paquete para localizar el payload TCP/UDP/IP subyacente o para proporcionar descargas adicionales para el header UDP/IP del túnel, el desempeño de red toma un golpe significativo cuando estas tecnologías se emplean en el endpoint mismo. Aunque algunas de las NICs más nuevas entienden el header VXLAN, este problema ha sido una razón primaria por la cual VXLAN desde el host no ha despegado. Entonces la gente se ha volcado a la red para hacer la encapsulación y desencapsulación VXLAN. Esto a su vez contribuyó al auge de EVPN.

Para un ingeniero de aplicaciones, esto específicamente tiene un impacto en si elegir soluciones como Flannel o Weave (discutidas en el Capítulo 7) con Kubernetes, Mesos, o incluso OpenStack.

#### UNIDAD MÁXIMA DE TRANSMISIÓN

En una red L3, cada enlace está asociado con un tamaño máximo de paquete, llamado la unidad máxima de transmisión (MTU). Cada vez que se agrega un header de paquete, el payload máximo permitido en un paquete se reduce por el tamaño de este header adicional. La razón principal por la que esto es importante es que las redes modernas típicamente no fragmentan paquetes IP, y si las estaciones finales no están configuradas con la MTU reducida apropiada, la introducción de redes virtuales en una ruta de red puede llevar a problemas de conectividad difíciles de diagnosticar.

#### FALTA DE VISIBILIDAD

Los túneles de red oscurecen el ecosistema por el que aran. Las herramientas clásicas de debugging como traceroute fallarán en revelar la ruta real a través de la red, presentando en su lugar toda la ruta de red representada por el túnel como un solo salto. Esto hace que la resolución de problemas sea dolorosa en redes que usan túneles.

## Soluciones de Virtualización de Redes para el Centro de Datos

Hay muchas soluciones de redes virtuales overlay e inline, pero solo un pequeño subconjunto se despliega en el centro de datos.

### VLAN

VLAN se despliega casi universalmente en el borde de la red; es decir, en el router de primer salto. Incluso algunas de las redes más grandes usan este modelo. Pero porque VLAN está limitado a un solo salto, esto es menos interesante como una solución de red virtual. Sin embargo, se usa a menudo para simplificar el despliegue, como se muestra en la siguiente sección.

### VRF

Este es un constructo simple para proporcionar tablas de routing aisladas en un nodo. Mapear tablas de routing aisladas a través de múltiples nodos para proporcionar aislamiento de tráfico extremo a extremo es un problema dejado a otros constructos.

VRF es una solución inline. Cada nodo a lo largo de la ruta desde la fuente al destino está consciente de las redes virtuales. Esto requiere que cada nodo sea responsable de asociar independientemente un paquete a su red virtual. Los nodos hacen esto derivando la red virtual de la interfaz de entrada del paquete.

Una sola interfaz física típicamente se divide en múltiples interfaces lógicas usando la etiqueta VLAN. La VLAN en este caso no es un constructo L2, sino meramente una etiqueta para separar las redes virtuales. Porque las VLANs se terminan en cada salto L3, cada router a lo largo del camino puede usar una VLAN diferente para representar el mismo VRF. Sin embargo, para simplificar el despliegue, mejorar la observabilidad de la red, y crear una red más robusta y predecible, la misma VLAN usualmente identifica un VRF a través de toda la infraestructura compartida.

### VXLAN

VXLAN es un túnel L2 sin estado que te permite construir una sola red virtual L2 sobre una infraestructura de red L3. Esta es la solución de red virtual overlay predominante que he encontrado en el centro de datos. Es relativamente nueva (menos de una década de antigüedad al momento de esta escritura). En el centro de datos, VXLAN se acopla con VRF para proporcionar una solución completa de overlay de bridging y routing.

VXLAN usa UDP sobre IP como la tecnología de encapsulación para permitir al equipo de red existente balancear carga de paquetes sobre múltiples rutas, un requisito común en redes de centros de datos. VXLAN se despliega primariamente en centros de datos. En VXLAN, los bordes del túnel se llaman VXLAN Tunnel Endpoints (VTEPs).

El header VXLAN se ve como la Figura 6-3.

![Figura 6-3. Formato de header VXLAN](imagen-6-3)

Como se mencionó en la sección sobre balanceo de carga, el puerto fuente UDP se computa en el VTEP de ingreso usando el header del payload interno del paquete. Esto permite que un paquete VXLAN sea correctamente balanceado en carga por todos los nodos de tránsito. El resto de la red reenvía paquetes basado en el header IP externo.

VXLAN es un túnel punto a multipunto. Los paquetes multicast o broadcast pueden enviarse desde un solo VTEP a múltiples VTEPs en la red.

> **LA HISTORIA INTERNA DE VXLAN**
> 
> Los lectores educados pueden ver varias rarezas en el header VXLAN. ¿Por qué necesitábamos otro protocolo de tunelización? ¿Por qué se dedican 24 bits a la Virtual Network Instance (VNI)? ¿Por qué hay tantos bits reservados? Todo el header VXLAN podría haber sido solo cuatro bytes, entonces ¿por qué es ocho? ¿Por qué tener un bit que siempre es 1? La razón principal para todo esto es histórica, y yo soy principalmente responsable.
>
> Alrededor de 2010, AWS había despegado en grande, especialmente su Elastic Compute Service (ECS). VMware, el rey reinante de virtualizar cómputo, se acercó a Cisco, el rey reinante de redes, por ayuda con virtualización de redes. VMware quería habilitar a sus clientes empresariales a construir sus propias infraestructuras internas similares a AWS (llamadas nubes privadas). Querían una red virtual L2, como VLANs, pero basada en un modelo overlay con la habilidad de soportar millones de redes virtuales. También lo querían basado en IP debido a la ubicuidad de IP y su escalabilidad superior comparada con tecnologías basadas en L2. El uso de MPLS no era una opción, porque MPLS se consideraba demasiado complejo y no soportado dentro de una empresa.
>
> Como uno de los arquitectos clave en la unidad de negocios del centro de datos en Cisco, fui encargado de idear tal túnel de red. Primero miré IP-GRE, pero rápidamente lo rechacé porque queríamos un protocolo que fuera fácil para que los firewalls lo dejaran pasar. Configurar un puerto UDP para paso a través de un firewall era fácil, mientras que un protocolo L4 como GRE no lo era. Además, GRE era una encapsulación genérica, sin manera específica de identificar el uso de GRE para propósitos que no fueran virtualización de redes. Esto significaba que los campos del header podrían usarse diferentemente por otros usos, previniendo que el hardware subyacente hiciera algo específico para virtualización de redes. Estaba cansado de soportar más y más protocolos de tunelización en el silicio de conmutación, cada uno solo un poco diferente.
>
> Ya necesitaba soportar los protocolos OTV, un precursor propietario de EVPN, y LISP. Quería que VXLAN se viera como OTV y que ambos se asemejaran a LISP porque LISP ya se estaba discutiendo en los cuerpos de estándares. Pero ya había despliegues existentes de OTV y LISP, entonces cualquier header que construyera tenía que ser compatible hacia atrás.
>
> Entonces asigné 24 bits para la VNI, porque muchas redes virtuales L2 ya soportaban VNIs de 24 bits y no quería construir gateways con estado solo para mapear VNI entre diferentes protocolos de tunelización. Los bits reservados y el bit siempre-1 están ahí porque esos bits significan algo más en caso de LISP y OTV. En otras palabras, el resto del formato del header es una consecuencia de tratar de preservar compatibilidad hacia atrás. El resultado es el header VXLAN que ves.

### Otras Soluciones de Virtualización de Redes

Network Virtualization over GRE (NVGRE) fue usado por Microsoft en lugar de VXLAN, pero no sé si todavía lo usa. Algunos otros pioneros tempranos usaron el túnel IP-GRE original. VMware está presionando por un nuevo túnel de red llamado Geneve para proporcionar un conjunto de características mejorado y extensible sobre un solo tipo de túnel de red, pero no he encontrado mucho despliegue del mundo real de Geneve todavía.

NVGRE ya es un estándar informacional publicado por el IETF. Un enfoque similar está actualmente en progreso para Geneve. Geneve también está soportado en el kernel de Linux, tanto en el stack nativo del kernel como como parte de OVS.

El otro abuelo de túneles de red, MPLS, también ha sido considerado para uso en el centro de datos por algunos operadores de redes grandes y sofisticados, pero no estoy consciente de un despliegue real usando uno.

## Límites Prácticos en el Número de Redes Virtuales

Como discutimos anteriormente, los modelos inline y overlay soportan diferentes números de redes virtuales. En esta sección, examinamos los números.

Los factores primarios que afectan los números desplegados reales dependen de lo siguiente:

• **Tamaño del ID de red virtual en el header del paquete**
• **Límites impuestos por hardware**
• **Escalabilidad del plano de control y software**
• **Modelo de despliegue**

El número máximo de redes virtuales es el número más bajo que resulta de todos estos factores. Los factores se listan en el orden en el cual ese factor limita absolutamente el límite superior. Por ejemplo, si el header del paquete soporta únicamente cuatro mil redes virtuales, hay poco que se pueda hacer para aumentar eso por cualquiera de los otros factores, excepto tal vez usando estrategias de despliegue más complejas. Similarmente, si el silicio de conmutación de paquetes soporta únicamente 512 redes virtuales, la habilidad para que el header del paquete soporte 16 millones de redes virtuales podría ser irrelevante.

### Tamaño del ID de Red Virtual en el Header del Paquete

El tamaño del ID de red virtual en el header del paquete es un factor limitante clave para el número de redes virtuales que pueden soportarse en una sola infraestructura física común. Este número se aplica igualmente a redes inline y overlay. Los límites comunes siguen:

• **VLAN** tiene 12 bits en su header para llevar la red virtual. Esto significa que puede soportar a lo más cuatro mil redes virtuales en una red física contigua.

• **MPLS** soporta 20 bits, lo que lleva su límite a un millón de redes virtuales, aunque MPLS teóricamente podría soportar incluso más simplemente agregando otra etiqueta MPLS.

• **VXLAN y GRE** soportan 24 bits, y entonces pueden ejecutar 16 millones de redes virtuales simultáneas.

### Limitaciones de Hardware

El siguiente factor que limita el número de redes virtuales soportadas en una red es el límite impuesto por hardware. Por ejemplo, aunque VXLAN soporta 16 millones de redes virtuales, la mayoría del silicio de conmutación de paquetes soporta únicamente 16K a 64K redes virtuales en un solo dispositivo. El límite de hardware depende no solo de lo que la tabla de forwarding de paquetes soporta, sino también de otras tablas como tablas ACL. Pero, si no todas las redes virtuales necesitan ser conocidas a través de todos los dispositivos—por ejemplo, están restringidas a un solo pod—puedes soportar un número significativamente mayor de redes virtuales a través del centro de datos que lo que un solo dispositivo puede soportar.

### Escalabilidad del Plano de Control y Software

El plano de control para virtualización de redes (discutido en "Protocolos de Control para Virtualización de Redes") proporciona el siguiente límite práctico en el número de redes virtuales; aquí está el por qué:

• Una sola instancia del protocolo de control llevando información sobre todas las redes virtuales es más escalable que cuando una instancia separada del protocolo de control está involucrada para cada red virtual. Por ejemplo, si se invoca un proceso diferente para cada instancia del plano de control, soportar 16 millones de procesos (el resultado potencial porque VXLAN tiene una VNID de 24 bits) es claramente impráctico.

• Si un protocolo de control codifica la red virtual con un tamaño de ID específico, ese es el límite que puede soportarse, independientemente de las otras consideraciones que hemos discutido.

En redes overlay, los switches del núcleo no están conscientes de las redes virtuales en el plano de forwarding de paquetes. Pero en el plano de control, el protocolo de control todavía puede estar manteniendo información de estado sobre todas las redes virtuales porque los switches del núcleo podrían estar relayando la información de una hoja a las otras hojas. Esto coloca una carga adicional en el protocolo de control, aunque esto típicamente no es el factor limitante primario.

Además de estos límites, podría haber otros problemas de escalado de software como la implementación del protocolo de control, la sincronización del estado del software al hardware, y así sucesivamente. Preguntar por límites probados o soportados por el proveedor es importante aquí.

### Modelo de Despliegue

Si el despliegue de red empuja todo el conocimiento de redes virtuales a los endpoints, e incluso el router de primer salto es ignorante de redes virtuales, la escalabilidad en el plano de control es el único límite que gobierna el número de redes virtuales soportadas. Por supuesto, el límite superior sigue siendo el tamaño del ID de red virtual en el header del túnel.

La automatización también cambia cuántas redes virtuales pueden desplegarse. Conozco a un cliente que no pudo desplegar un modelo overlay, pero logró ejecutar más de 128 redes virtuales inline con la ayuda de automatización de redes.

Si usas iBGP, también puedes empujar límites hacia arriba localizando el reflector de ruta iBGP en la red, en servidores, en lugar de en los routers del núcleo.

Otro factor crítico que no tiene nada que ver con límites de software o hardware es el imperativo de un dominio de fallo de grano fino. Los operadores exitosos de nubes públicas les gusta limitar el dominio de fallo tanto como sea posible y hacer posible identificar qué redes virtuales están afectadas cuando ocurre una falla dada. Entonces podrían no desplegar realmente tantas redes virtuales como sea posible.

Aquí están los rangos típicos que he visto para soluciones inline en el centro de datos moderno:

**VRF**: De 2 a 64 redes virtuales, ocasionalmente 128.

**VLAN**: Estos pueden alcanzar cuatro mil redes virtuales, pero porque las VLANs están restringidas a un solo salto en el borde de la red, este límite es menos interesante.

**VXLAN**: Porque su uso con EVPN solo ahora está ganando prominencia, no he encontrado números mayores a cuatro mil. Esto también es porque la mayoría de los despliegues de EVPN con VXLAN ejecutan aplicaciones empresariales legadas en una topología Clos.

Los operadores de nubes públicas más exitosos inician la red virtual en el host mismo y ejecutan un modelo de distribución propietario para la información. Entonces sus números de escalado son vastamente diferentes—y no divulgados públicamente.

## Protocolos de Control para Virtualización de Redes

Esta sección examina el plano de control para forwarding de paquetes en virtualización de redes. El objetivo primario es dejarte con un entendimiento de los dos modelos disponibles y ayudarte a determinar cuál es la mejor respuesta para tu red.

### Relación del Plano de Control Virtual y Físico

Los planos de control para virtualización de redes inline típicamente involucran ejecutar múltiples instancias del plano de control estándar para una red física. Las VLANs, por ejemplo, usan múltiples instancias de STP. En el modelo tradicional y más popular, PVST ejecutó una instancia separada de STP por VLAN. Debido a límites de escalado, los cuerpos de estándares evolucionaron una variación llamada MSTP que ha ganado tracción, aunque lentamente.

En un modelo algo diferente, VRF comúnmente usa múltiples instancias del protocolo de routing, una por VRF. Pero un solo proceso de protocolo de routing usualmente soporta todas estas instancias.

En el modelo overlay, un protocolo del plano de control para redes virtuales necesita intercambiar al menos las siguientes piezas de información:

• Un mapeo de la dirección destino del payload interno a la dirección destino del header del túnel
• Una lista de redes virtuales soportadas en cada endpoint overlay

Piezas adicionales de información podrían intercambiarse—como el tipo de túnel usado—dependiendo del protocolo de control y características usadas.

### El Modelo de Control Centralizado

La pregunta primaria que surge al elegir un protocolo de control es cómo se incorpora la virtualización de redes, especialmente en el centro de datos moderno. ¿Es un overlay de red virtual una aplicación que ejecuta sobre la infraestructura de red física, o es una parte inherente del tejido de redes mismo?

Escribí un artículo argumentando que la virtualización de redes en el centro de datos moderno es realmente una aplicación. Opiné, como algunos otros, que las redes virtuales overlay representaban el uso real de SDNs (cuya historia describí en "El Auge de Software-Defined Networking y OpenFlow"). NSX de VMware, Nuage Networks, y Midokura, entre otros, encarnaron este modelo. Porque los endpoints virtuales son conocidos únicamente por los endpoints de cómputo, tiene sentido lógico tener al creador del endpoint virtual también distribuir la información de mapeo e iniciar el overlay de red en el endpoint de cómputo.

VXLAN evolucionó en gran parte como una respuesta a este modelo y fue adoptado por los operadores de nubes públicas más exitosos. OVS de Linux (discutido en "OVS") fue un ejemplo de este modelo. Incluyó una base de datos global llamada OVSDB que almacenó la información de mapeo, junto con alguna otra información. Esta base de datos se consultó para recuperar la información relevante por cada endpoint overlay. Para permitir servidores bare-metal, que no tenían ningún endpoint virtual para comunicarse con servidores que usaban endpoints virtuales, el router de primer salto fue designado para proporcionar la función de tunelización. Routers de varios proveedores soportaron OVSDB para que un controlador central pudiera configurar túneles de red entre servidores bare-metal y endpoints virtuales. Esta solución también fue escrita como un documento estándar IETF (RFC 7047).

Sin embargo, el modelo centralizado no tuvo tanto éxito como se esperaba.

### El Modelo de Control Basado en Protocolos

Las decepciones con VXLAN llevaron al segundo modelo, que usa los protocolos de control ejecutándose en los dispositivos de red mismos para distribuir esta información de mapeo. EVPN es un ejemplo de tal solución. EVPN se ha vuelto bastante popular y se ve cada vez más como el modelo más aceptable para desplegar redes virtuales overlay. Esto se llama popularmente la solución VXLAN sin controlador.

Con el advenimiento de soluciones de routing de código abierto, como FRR que soporta EVPN, he comenzado a ver clientes desplegando EVPN en los endpoints de cómputo para implementar una solución estilo controlador con el overlay comenzando en los endpoints de cómputo mismos, pero usando EVPN en lugar de OVSDB u otros protocolos similares.

Discutimos EVPN con más detalle en el Capítulo 17.

## Soporte de Proveedores para Virtualización de Redes

Esta sección examina el soporte para redes virtuales tanto en el ecosistema de redes abiertas como en redes tradicionales. También examinamos brevemente el trabajo en varios cuerpos de estándares asociados con estas tecnologías.

### Silicio Comercial

La era de ASICs de conmutación personalizados construidos por compañías de redes parece estar llegando a su fin. Todos están cada vez más dependiendo de proveedores de silicio comercial, como se describe en el Capítulo 3, para chips de conmutación. Como para resaltar este mismo cambio (juego de palabras intencionado), casi todos los proveedores de redes tradicionales primero soportaron VXLAN en silicio de conmutación comercial. Broadcom introdujo soporte para él con su plataforma Trident2, agregando soporte de routing VXLAN en Trident2+ y en las próximas plataformas Trident3. Mellanox primero agregó soporte para bridging y routing VXLAN en su chipset Spectrum. Otros proveedores de silicio comercial como Barefoot Networks, Prestera de Marvell, e Innovium Networks también soportan VXLAN, incluyendo bridging y routing. Todos estos chips también soportan VRF. Algún silicio de conmutación, especialmente los más nuevos al momento de esta escritura—como Spectrum de Mellanox y Trident3 de Broadcom—soportan usar IPv6 como el header de túnel VXLAN, mientras que los más viejos en su mayoría no. VXLAN, sin embargo, encapsula felizmente y transmite payloads IPv6 internos.

### Software

El kernel de Linux mismo ha soportado nativamente VXLAN por mucho tiempo. El soporte VRF en el kernel de Linux fue agregado por Cumulus Networks en 2015. Esto ahora está disponible ampliamente a través de múltiples distribuciones de Linux (por ejemplo, Ubuntu tuvo soporte básico IPv4 VRF tan temprano como la versión 16.04, lanzada en abril de 2016). Para una versión estable del kernel de Linux con soporte VRF completo, apunta a la versión 4.14 del kernel.

Cumulus Linux en el mundo de redes abiertas, así como todos los proveedores de redes tradicionales, han soportado VXLAN por varios años. El routing a través de redes VXLAN es más nuevo. Aunque el kernel de Linux ha soportado routing a través de redes VXLAN desde el inicio, algún soporte adicional que se requería para EVPN ha sido agregado. La versión 4.18 del kernel de Linux tiene todo el soporte requerido para EVPN.

### Estándares

El IETF es el cuerpo primario involucrado con tecnologías de virtualización de redes, especialmente aquellas basadas en IP y MPLS. VXLAN es un RFC informacional, RFC 7348. La mayoría del trabajo de virtualización de redes toma lugar bajo los auspicios del grupo de trabajo NVO3 (Network Virtualization Overlay over L3) en el IETF. El progreso es lento, sin embargo. Excepto por algún acuerdo en terminología básica, no estoy consciente de que cualquier trabajo del grupo de trabajo NVO3 esté soportado por cualquier proveedor principal de redes o por Linux. Sin embargo, el trabajo relacionado con EVPN está ocurriendo en el grupo de trabajo L2VPN. EVPN en conjunción con VXLAN todavía está en las etapas de borrador del flujo de trabajo de estándares. Pero la especificación misma ha sido estable por bastante tiempo. Múltiples proveedores, junto con la suite de routing de código abierto FRR, soportan EVPN con la mayoría de sus características principales.

## Ilustrando Bridging y Routing de VXLAN

Nada funciona tan bien como un recorrido de flujo de paquetes cuando se trata de entender un protocolo. VXLAN no es diferente. En esta sección, usamos una red de muestra para ilustrar cómo funciona el forwarding de VXLAN, tanto para los escenarios de bridging como de routing. Hay muchas preguntas asociadas en cada uno de estos escenarios. En esta sección, nos preocupamos únicamente con el plano de datos; es decir, forwarding de paquetes en VXLAN. Estudiamos cómo se pueblan las varias tablas vía un plano de control en el Capítulo 16. También ignoraremos detalles de implementación—específicamente implementación de silicio—y nos enfocaremos únicamente en la funcionalidad y tablas funcionales. Igualmente, pospondremos algunos de los conceptos más avanzados de VXLAN, como supresión ARP, a un capítulo posterior. También asumimos que los switches actúan como VTEPs; en otras palabras, hacen encapsulación y desencapsulación VXLAN.

Comencemos con una descripción terse de bridging y routing básicos en el contexto de VXLAN, ignorando errores de la red para mantener las cosas simples:

1. En bridging, el forwarding de paquetes funciona buscando la dirección MAC destino de un paquete en la tabla MAC. Cada paquete, ya sea ruteado o no, típicamente se busca en una tabla MAC si la interfaz receptora es una interfaz bridgeada.

2. Si la interfaz recibida no es una interfaz bridgeada, como en enlaces entre switches, la dirección MAC destino debe ser poseída por la interfaz receptora o el paquete se descarta. Si la dirección MAC destino en el paquete recibido pertenece al router, el paquete se marca para routing. En caso de una interfaz bridgeada, la dirección MAC del router local se marca para entrega a una interfaz lógica perteneciente al router en ese bridge. Esto se llama comúnmente una Switched VLAN Interface (SVI). Si la dirección MAC destino pertenece a la interfaz ruteada del switch, el paquete se marca para routing. Estos conceptos se ilustran en la Figura 6-4.

![Figura 6-4. Interfaces SVI y ruteadas en un switch](imagen-6-4)

3. Si la dirección MAC destino no está dirigida al router, el switch realiza una búsqueda en tabla MAC dado el VNI entrante y la dirección MAC destino. Si la interfaz de salida es un túnel VXLAN, el header del túnel VXLAN se agrega al paquete. Después de que el header VXLAN se agrega al paquete, el nuevo paquete se rutea. En esta ronda de routing, la dirección IP destino usada para la búsqueda de routing es la dirección IP destino del header del túnel, que es la dirección IP del VTEP de egreso.

4. Si, sin embargo, en el paso anterior, el paquete se marca para routing, la lógica de forwarding de paquetes hace una búsqueda en la tabla de routing para la dirección IP destino en el paquete y deriva una interfaz de salida para el paquete. (Si hay múltiples interfaces de salida posibles, solo una se selecciona.) La salida de esta búsqueda también identifica la dirección MAC destino del paquete, incluyendo cualquier información adicional como el VNID asociado con esta dirección MAC.

5. Si la interfaz de salida es una interfaz bridge, lógicamente esta dirección MAC se busca entonces en la tabla MAC otra vez para derivar la interfaz de salida para enviar el paquete. Si la interfaz de salida especificada por esta búsqueda de tabla MAC es un túnel VXLAN, el forwarding de paquetes funciona como en el paso 3. De otra manera, el paquete se reenvía por la interfaz de salida identificada.

6. Si la dirección IP destino es una dirección IP VTEP local y el paquete se identifica como un paquete VXLAN, el header VXLAN se quita y el paquete subyacente se arroja de vuelta al inicio de la lógica de forwarding de paquetes, al paso 1. Esto podría resultar en que el paquete salga encapsulado VXLAN otra vez, aunque usualmente con un VNID diferente del que entró.

Cuando los paquetes pueden encapsularse post-routing o los paquetes pueden rutearse post-desencapsulación, esta funcionalidad se refiere a menudo como Routing In and Out of Tunnels (RIOT).

Usamos la topología mostrada en la Figura 6-5 para ilustrar el forwarding de paquetes VXLAN. La red física contiene dos redes virtuales: una VNI púrpura (y VLAN púrpura) con una subred de 10.1.0.0/24 representada por la línea más oscura conectando un servidor a una hoja, y una VNI verde (y VLAN verde) con una subred de 10.2.0.0/24 y mostrada con la línea más clara conectando un servidor a una hoja.

![Figura 6-5. Topología de muestra para explicar flujo de paquetes VXLAN](imagen-6-5)

Las direcciones IP mostradas para las hojas L1 a través de L4 son las direcciones IP VTEP de esos switches. Por ejemplo, 10.127.1.3 es la dirección IP VTEP de L3.

### Ejemplo de Bridging VXLAN: H1 a H5

En esta sección, observamos un paquete viajar a través de una red virtual en la topología de muestra en la Figura 6-5. Los endpoints ven únicamente su red virtual púrpura y no se dan cuenta de que el paquete atraviesa sistemas que no son parte de esa red:

1. H1 determina que la dirección IP de H5, 10.1.1.30, está en la propia subred de H1. Entonces determina la dirección MAC de H5 vía ARP. H1 entonces envía un paquete al switch L1 con esta dirección MAC como la dirección MAC destino y la dirección MAC fuente como su propia dirección MAC. Envía el paquete en la VLAN púrpura.

2. L1 recibe este paquete y hace una búsqueda en la tabla MAC con la VLAN púrpura y la MAC de H5. Esto ahora se determina que es el túnel VXLAN asociado con la VNID púrpura y un VTEP de egreso de L4, 10.127.1.4.

3. L1 encapsula el paquete con un header VXLAN con el VTEP destino como 10.127.1.4 y el VTEP fuente como 10.127.1.1.

4. L1 ahora hace una búsqueda de routing en 10.127.1.4 para determinar el siguiente salto para alcanzarlo. Porque hay dos opciones posibles para el siguiente salto, S1 y S2, usa el hash del header VXLAN para elegir uno aleatoriamente. Asumamos que elige S2. Entonces usa la dirección MAC destino de S2 para enviar el paquete por la interfaz a S2.

5. S2 recibe este paquete. Porque la dirección MAC destino pertenece a la interfaz receptora y la interfaz es una interfaz ruteada, S2 hace una búsqueda de routing en la dirección IP destino del paquete, 10.127.1.4. Identifica el paquete como saliendo de la interfaz a L4. Entonces envía el paquete a L4 con la dirección MAC destino establecida a la dirección MAC de L4 y la dirección MAC fuente establecida a sí mismo; en otras palabras, S2.

6. L4 recibe este paquete. Porque la dirección MAC destino pertenece a la interfaz receptora y la interfaz es una interfaz ruteada, L4 hace una búsqueda de routing en la dirección IP destino del paquete, 10.127.1.4. Esto coincide con su propia dirección IP VTEP, entonces L4 desencapsula el header VXLAN.

7. El paquete desencapsulado va a una búsqueda de tabla MAC porque VXLAN es un túnel overlay L2. La dirección MAC destino en este paquete desencapsulado es la dirección MAC de H5. La búsqueda en la tabla MAC con la VNID púrpura y esta dirección MAC destino devuelve el resultado como saliendo del puerto a H5. Entonces L4 envía el paquete desencapsulado a H5.

8. H5 recibe este paquete. Porque la dirección MAC destino pertenece a la interfaz receptora, H5 acepta el paquete y hace una búsqueda de routing en la dirección IP destino, que es 10.1.1.30. Este resultado de búsqueda indica que el paquete está destinado al mismo H5, entonces el host lo programa para entrega local al proceso asociado con este paquete. Esto termina la entrega del paquete.

La Figura 6-6 muestra los headers del paquete mientras el paquete progresa de H1 a H5.

![Figura 6-6. Headers de paquete con bridging básico VXLAN](imagen-6-6)

Como se muestra en la figura, el paquete original como fue creado por H1 no es modificado por ninguno de los VTEPs.

#### MANEJO DE TRAMAS MULTIDESTINO EN VXLAN

VXLAN proporciona dos modelos para manejar tramas destinadas a más de un destino. Ejemplos de tales tramas son tramas broadcast, tramas unicast desconocidas, y tramas multicast.

En el modelo más común, el VTEP de ingreso replica la trama a cada VTEP destino individual. Esto se llama replicación head-end porque el VTEP de ingreso (o la cabeza) replica una copia del paquete a cada destino. Para evitar crear paquetes duplicados y bucles, ningún VTEP que reciba tal paquete replica el paquete a ningún otro VTEP.

El beneficio primario de este enfoque es que no requiere protocolos de control adicionales para proporcionar manejo de tramas multidestino y entonces es bastante simple. La desventaja de este enfoque es que no funciona bien si tienes que replicar el paquete a un número muy grande de VTEPs o si el número de tramas multidestino en la red es pequeño. No es incomún para silicio de conmutación de paquetes soportar eficientemente replicación a cualquier lugar desde 128 a 750 VTEPs. Más allá de eso, el overhead comienza a volverse notorio. Si las tramas multidestino más comunes son solicitudes ARP, paquetes de descubrimiento de cluster, y paquetes de membresía de cluster, este modelo funciona bastante bien porque tal tráfico consume muy poco ancho de banda. Sin embargo, si hay tráfico multicast extensivo, debido a soluciones como IPTV o aplicaciones tradicionales, esta solución no es óptima.

El segundo modelo crea un multicast ruteado en el underlay para entregar los paquetes a múltiples VTEPs destino. En tal escenario, el VTEP de ingreso usa una dirección multicast IP como la dirección IP destino, y usa routing multicast para reenviar el paquete (cubrimos routing multicast en el Capítulo 8). Todos los nodos en el underlay—VTEPs y nodos de tránsito como spines—necesitarán soportar routing multicast con esta opción.

Como se discutió en "Protocolo de Routing Multicast", el protocolo de routing multicast más comúnmente usado se llama PIM-SM. Sin embargo, el borrador EVPN recomienda usar PIM Source-Specific Multicast (PIM-SSM) porque es más apropiado para este caso de uso. No obstante, PIM-SSM no se despliega comúnmente en redes empresariales. Por otro lado, PIM-SM requiere protocolos adicionales como Multicast Source Discovery Protocol (MSDP) para un despliegue confiable. No tenemos el espacio para entrar en explicar multicast aquí. Pero desplegar multicast ruteado es suficientemente doloroso que todos lo evitan si es posible.

El beneficio primario de usar multicast es que puede manejar eficientemente tanto números grandes de VTEPs como grandes cantidades de tráfico multidestino. Pero las desventajas superan por mucho cualquier ventaja. Además de la complejidad de habilitar PIM y lidiar con multicast ruteado, este modelo tiene muchas otras limitaciones. Para asegurar que para cada red virtual únicamente los VTEPs asociados obtengan el paquete, cada red virtual debe estar en su propio grupo multicast. Pero esto resultaría en demasiados grupos multicast para escalar bien. Entonces el administrador debe ahora mapear manualmente todas las redes virtuales en un número menor de grupos multicast. Esto a su vez lleva a algunos VTEPs recibiendo paquetes Broadcast, Unknown unicast, y Multicast (BUM) para redes virtuales en las cuales no tienen interés. Mapear una red virtual a un grupo multicast también agrega complejidad de configuración significativa. Un administrador debe configurar el mapeo de red virtual a grupo multicast en cada VTEP individual. No hay manera simple de asegurar que esta configuración sea consistente y correcta a través de todos los VTEPs.

La mayoría, si no todos, los operadores de centros de datos, proveedores de servicios, y proveedores de servicios en la nube deshabilitan el uso de multicast debido a su complejidad. Pero algunas empresas piensan que necesitan esto ya sea porque verdaderamente tienen mucho tráfico multicast L2 o porque ciertos proveedores empujan el uso de este modelo en nombre de la eficiencia. Entonces a menos que tu red tenga una cantidad significativa de tramas multidestino, evita usar multicast ruteado en el underlay.

### VXLAN y Routing: H1 a H6

Consideremos ahora el escenario en el cual H1 quiere hablar a un endpoint en una subred diferente, H6. Porque H6 está en una subred diferente, el paquete debe rutearse. Esto invoca la funcionalidad que llamamos RIOT anteriormente.

Como muestra la Figura 6-5, las subredes 10.1.1.x y 10.2.1.x están distribuidas a través de múltiples hojas. En tal escenario, el modelo común es tener cada VTEP que lleva una subred ser el gateway por defecto para esa subred. Entonces por ejemplo, H1, H4, y H5 todos usarán la misma dirección de gateway por defecto, pero L1 rutea los paquetes de H1, L3 rutea los paquetes de H4, y L4 rutea los paquetes de H5. Esto se llama el modelo de routing distribuido.

También es posible tener únicamente un subconjunto de routers realizar el routing para una subred. Por ejemplo, para la subred 10.2.1.x, es posible tener únicamente la hoja L2 ser el router. Esto se llama el modelo de routing centralizado. Discutimos los escenarios de despliegue para los diferentes modelos en un capítulo posterior. Para el ejemplo que sigue, asumimos el modelo de routing distribuido.

Aquí están los pasos en el flujo de paquetes cuando H1 envía un paquete a H6:

1. Porque H1 sabe que H6 está en una subred diferente basado en la dirección IP de H1 (10.1.1.10/24 está en una subred diferente de 10.2.1.40), envía un paquete con la MAC destino establecida al gateway por defecto, que en este caso es la dirección MAC de L1.

2. L1 recibe este paquete. Viendo que está dirigido al router, L1 procede a rutear el paquete. Porque la subred representando la dirección IP de H6 está distribuida a través de múltiples hojas, la búsqueda de routing (más ARP) produce el VTEP de egreso específico asociado con la dirección IP de H6. Hay dos maneras en que la búsqueda de routing puede lograr esto. La búsqueda puede producir la dirección MAC de H6 directamente, o puede producir la dirección MAC del router del VTEP de egreso, L4. El enfoque anterior se llama routing asimétrico y el posterior se llama routing simétrico. El protocolo de control y modelo de despliegue dictan qué modelo se elige, y la tabla de routing se puebla apropiadamente. En cualquier modelo, la VNID en el header VXLAN debe estar presente tanto en el VTEP de ingreso como en el de egreso. En el modelo asimétrico, la VNID usada es la VNI a la que pertenece 10.2.1.0/24, verde en este ejemplo. En el modelo simétrico, una nueva VNI que representa el VRF compartido por las subredes 10.1.1.0/24 y 10.2.1.0/24 se usa como la VNID en el paquete enviado de L1 a L4.

3. Independiente del modelo de routing elegido por L1, L4 es siempre el VTEP de egreso; el header VXLAN siempre lleva la dirección IP de L4 como la dirección IP destino. Después de que se agrega el header VXLAN, el forwarding de paquetes funciona similar al caso de bridging, con el paquete encapsulado VXLAN ruteado a L4 vía S2 (o S1).

4. Al llegar a L4, el header VXLAN se quita porque L4 es el VTEP de egreso y la dirección IP destino en el paquete recibido es la dirección IP de L4. Porque VXLAN es un túnel L2, en cualquier modelo de routing, L4 hace una búsqueda de tabla MAC con la dirección MAC destino del paquete desencapsulado y la VNI proporcionada en el header VXLAN. En caso de routing asimétrico, porque la dirección MAC destino pertenece a H6, el paquete se puentea directamente a H6. En caso de routing simétrico, porque la dirección MAC destino es la del router, L4 hace otra búsqueda de routing, esta vez en la dirección IP destino del paquete desencapsulado. La búsqueda de routing resulta en que el paquete sea reenviado a H6.

La Figura 6-7 muestra los headers de paquete para routing asimétrico de H1 a H6. El header VXLAN se ve muy parecido al caso de bridging excepto que la VNI es diferente porque H6 está en una subred diferente que H1. Sin embargo, las direcciones MAC del paquete original de H1 se reescriben en el VTEP de ingreso, L1. Alternativamente, la Figura 6-8 muestra los headers de paquete para routing simétrico de H1 a H6. La dirección MAC destino post-routing en L1 apunta a la dirección MAC de L4, no la de H6. L4 por tanto rutea el paquete a H6.

![Figura 6-7. Flujo de paquetes de routing asimétrico VXLAN](imagen-6-7)

![Figura 6-8. Flujo de paquetes de routing simétrico VXLAN](imagen-6-8)

#### SOPORTE PARA ROUTING MULTICAST EN REDES OVERLAY

Discutimos usar multicast en la red underlay como un mecanismo para entregar eficientemente tramas de overlay de redes virtualizadas multidestino. Adicionalmente, también es posible que una red migrando de una red tradicional acceso-agregación-núcleo a la red basada en Clos requiera routing multicast en la red overlay. Algunos protocolos de control como EVPN han evolucionado para soportar este modelo. Sin embargo, no he encontrado a menudo este modelo. En mi opinión, agregar este nivel de complejidad degrada la confiabilidad y simplicidad de las redes basadas en Clos. Dado esto y porque tales aplicaciones no son comunes en el centro de datos, recomiendo que los usuarios consideren seriamente si es mejor quedarse con redes existentes si requieren overlay multicast.

### Resumiendo Bridging y Routing VXLAN

Como se describió anteriormente, VXLAN es un overlay de red virtual L2—un túnel de red. Un túnel típicamente se ve como un solo salto a los endpoints del túnel desde la perspectiva de, digamos, un comando como traceroute. La Figura 6-9 resume esta perspectiva de alto nivel de VXLAN.

![Figura 6-9. VXLAN y traceroute, ilustrando el túnel](imagen-6-9)

En el ejemplo de bridging, la salida de traceroute de 10.1.1.10 (H1) a 10.1.1.30 (H5) muestra únicamente los nodos H1 y H6 porque todo el paquete se considera bridgeado. Los VTEPs mismos no se ven como siendo parte de la ruta en el caso de bridging. Entonces aunque el túnel VXLAN comienza en L1 y termina en L4, desde la perspectiva de los hosts finales H1 y H6, parece que están conectados por un cable. Esto se muestra en la Figura 6-9(a).

En el caso de routing, la Figura 6-9(b) muestra el mundo como lo ve traceroute para routing asimétrico, y la Figura 6-9(c) muestra la perspectiva para routing simétrico. Entonces un traceroute de routing asimétrico revela únicamente tres saltos—H1, L1, y H6—mientras que un traceroute de routing simétrico revela cuatro saltos—H1, L1, L4, y H6.

En todos los casos, el paquete encapsulado VXLAN se rutea de L1 a L4.

## Resumen

En este capítulo, estudiamos la virtualización de redes como otra herramienta fundamental usada dentro del centro de datos. Específicamente, examinamos tres tecnologías de virtualización específicas—VLAN, VRF, y VXLAN—y examinamos sus casos de uso. Notamos los pros y contras de los túneles de red. En el siguiente capítulo, examinamos los varios constructos de redes disponibles en la plataforma Linux para uso con contenedores, porque estos forman la base para construir comunicaciones eficientes para microservicios.