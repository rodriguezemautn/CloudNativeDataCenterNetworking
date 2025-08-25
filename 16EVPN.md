# CAPÍTULO 16. 
# EVPN en el Data Center

*"La simplicidad no precede a la complejidad, sino que la sigue."*  
—Alan Jay Perlis

Antes de estudiar cómo configurar la virtualización de red en el data center, necesitamos familiarizarnos con los fundamentos de EVPN. Como se definió anteriormente, EVPN es una solución que proporciona el plano de control para la virtualización de red. En términos más simples, EVPN es una tecnología que conecta segmentos de red L2 separados por una red L3. EVPN logra esto construyendo la red L2 como una red virtual de Capa 2 superpuesta sobre la red de Capa 3. Utiliza BGP como su protocolo de control, y en el data center usa VXLAN para la encapsulación de paquetes.

En este capítulo deberías encontrar respuestas a preguntas como estas:

- ¿Qué es EVPN y por qué es popular?
- ¿Cuáles son los modelos de plano de control para desplegar EVPN?
- ¿Qué construcciones BGP soportan EVPN?
- ¿Cómo difiere el bridging de EVPN del bridging tradicional 802.1Q?
- ¿Cómo soporto hosts dual-attached?

EVPN es una solución bastante compleja nacida del deseo de encontrar una alternativa al Servicio de LAN Privada Virtual (VPLS) en la red del proveedor de servicios. Encuentro que gran parte del trabajo no es directamente relevante para el uso de EVPN en el data center, aunque los proveedores nunca dejarán de intentar complicar una solución. No estaré discutiendo las partes que encuentro irrelevantes para el data center. Algo de esto es una cuestión de opinión, pero esperemos que una nacida de diseñar tecnologías de red y trabajar en diseños de red durante muchos años.

Ya discutimos cómo funciona el bridging y routing de VXLAN en el Capítulo 6. VXLAN proporciona la encapsulación del plano de datos para una red virtual punto a multipunto L2 sobre un underlay enrutado, mientras que EVPN define la tecnología para el plano de control. Las especificaciones en esto son creadas por el grupo de trabajo de Network Virtualization Overlay over L3 (NVO3) del IETF. En este capítulo nos enfocamos únicamente en los aspectos del plano de control de EVPN.

## ¿Por Qué Es Popular EVPN?

Una vez escribí una publicación de blog titulada "Network Virtualization and the End-to-End Principle" en la cual argumenté que la virtualización de red era solo una aplicación que corría encima de una red enrutada. SDN podría usarse para proporcionar el plano de control para la virtualización de red. De esta manera, el fabric de red podría mantenerse alejado de la virtualización de red. Sin embargo, una solución basada en controlador SDN nunca despegó de la manera que muchos predijeron que lo haría. Las empresas en su lugar comenzaron a considerar seriamente EVPN.

EVPN es una tecnología madura que ha estado disponible en redes MPLS durante algún tiempo. Utiliza BGP como el protocolo de control para intercambiar información de alcanzabilidad para redes virtuales. Un estándar borrador que adoptó esto a VXLAN ha estado disponible y relativamente estable con múltiples implementaciones de proveedores. Ha habido mucho trabajo adicional en progreso en el IETF, el organismo de estándares que gobierna las tecnologías basadas en IP. En resumen, EVPN ya tenía las credenciales para ser la alternativa a las soluciones VXLAN basadas en controlador. Y para el verano de 2017, su momento en el data center había llegado.

Las empresas adoptaron VXLAN y el mundo de la virtualización de red, pero querían routing VXLAN nativo (o RIOT, como se le llama a menudo, por Routing In and Out of Tunnels). El silicio de switching comercial con soporte RIOT comenzó a llegar en volúmenes a mediados de 2017 para soportar despliegues reales. La confluencia de tecnologías maduras (VXLAN y EVPN) se combinó bien con el soporte en silicio de switching comercial que permite el despliegue de data centers de calidad de producción con soporte de virtualización de red. Y esto es lo que hace que EVPN en el data center sea relevante hoy.

## Los Problemas que Debe Abordar un Plano de Control de Virtualización de Red

Un plano de control de virtualización de red de overlay debe resolver los siguientes problemas:

- Proporcionar un mapeo de la dirección interna a la externa
- Identificar la red virtual a la cual pertenece una dirección interna
- Identificar la encapsulación utilizada dado que puede haber múltiples encapsulaciones disponibles

Más allá de esto, VXLAN necesita saber qué VTEPs están interesados en qué redes virtuales, para que las tramas multidestino como el tráfico Broadcast, Unknown unicast y Multicast (BUM) puedan ser entregadas solo a los endpoints interesados.

EVPN va aún más lejos y también proporciona soporte para lo siguiente:

- Supresión ARP/ND
- Routing
- Nodos multihomed
- Multicast L3

Además de esto, necesitas realizar configuraciones individuales específicas del dispositivo como:

- La creación de un VTEP
- Asociar una red virtual VXLAN con su versión local de una red virtual, típicamente VLANs
- Especificar el método para manejar tramas multidestino: replicación de ingreso (también llamada replicación head-end) o multicast de underlay
- Manejar la configuración asociada con el uso de multicast de underlay

Tratamos la configuración específica del dispositivo en el Capítulo 17.

## ¿Dónde Reside un VTEP?

El VTEP, como recordatorio, es el borde del overlay de red virtual, el lugar donde la red no virtual se encuentra con la red virtual; el lugar donde los paquetes son encapsulados en su camino hacia el overlay y desencapsulados en su camino fuera del overlay. Mientras más cerca de los endpoints resida la funcionalidad VTEP, más puede mantenerse el núcleo de la red sin afectarse por cambios en el estado de virtualización de red. Hacer que los endpoints host sean los VTEPs permite que los routers que comprenden la topología Clos funcionen solo como routers y nada más. Esto mantiene la red inmutable, y la virtualización de red se ve más como una aplicación en lugar de una función de la red. Proveedores de nube como Amazon y Microsoft usan este modelo en sus soluciones VPC, excepto que el forwarding dentro de un VPC es vía routing, no bridging. La encapsulación que usan también es específica para cada proveedor de nube, y no usan VXLAN. También usan un plano de control propietario para distribuir el mapeo de las direcciones internas a externas. Los proveedores de servicios de nube no ofrecen ni conectividad L2 ni multicast. Así que no necesitan preocuparse por problemas de manejo de tramas multidestino.

Algunas soluciones de nube privada usando EVPN están usando FRR para iniciar EVPN desde el host mismo. Esta es una solución sin controlador basada en estándares que, junto con soluciones basadas en host como eBPF e iptables, proporcionan una solución equivalente a las proporcionadas por empresas como VMware. Para más detalles, ver "Características iBGP".

En el caso de una topología Clos, además del host, la siguiente ubicación ideal para un VTEP es el leaf. No tiene sentido hacer VTEP en el spine o super-spine, porque EVPN conecta segmentos de red virtual L2 separados por un underlay enrutado, mientras que en una red Clos de dos niveles, las redes L2 terminan en el leaf. Los VTEPs leaf son el modelo de despliegue más común de EVPN en el data center.

## ¿Un Protocolo para Gobernarlos a Todos, O...?

Como se discutió anteriormente, NVO3 consiste en dos partes: un underlay enrutado y el overlay. Discutimos cómo podemos usar OSPF y BGP como los protocolos de routing para construir el underlay enrutado. BGP, específicamente eBGP, es mucho más popular que OSPF en el data center. Sin embargo, cuando se trata de EVPN, dado su uso en el mundo del proveedor de servicios como una solución VPN, los proveedores tradicionales impulsan una solución que se ve similar a cómo se despliega en el mundo del proveedor de servicios. Allí, OSPF (o IS-IS) se usa para construir el underlay enrutado, e iBGP se usa para intercambiar información de red virtual.

Así como FRR innovó la configuración de BGP vía BGP unnumbered, también fue el primero en usar una sola sesión eBGP para construir tanto el underlay enrutado como el intercambio de información de red virtual. En otras palabras, intercambiar direcciones MAC es tan simple como habilitar otro AFI/SAFI, como IPv6, en BGP. Sospecho que con el tiempo, otros seguirán los pasos de FRR nuevamente, buscando alternativas más simples a las opciones tradicionales más complejas. Consideramos ambos modelos en esta sección. Pero antes de hacer eso, necesitamos entender dos características básicas de iBGP.

### Características iBGP

El peering iBGP usualmente toma lugar entre peers que están separados por una red enrutada. Esto es muy diferente del peering eBGP, que casi siempre es entre peers en cualquier lado de un enlace físico. Por ejemplo, el peering iBGP es entre leafs para el caso de uso de NVO3 en una topología Clos. Esto significa que cada leaf establece una sesión de peering iBGP con cada otro leaf. Este peering iBGP full-mesh rápidamente se vuelve no escalable y frágil. Para superar este problema, se inventaron dos soluciones separadas: confederaciones BGP y Route Reflectors (RRs). De los dos, RR es por mucho la solución más popular y la manera en que la gente considera desplegar iBGP con NVO3.

RR sigue un modelo hub-and-spoke, en el cual todos los speakers iBGP se conectan a un grupo de servidores RR centrales. El trabajo de los RRs es computar la mejor ruta para una ruta y anunciar eso a cada uno de los clientes RR. Sin embargo, a diferencia de eBGP, el RR no modifica la dirección de red next-hop para una ruta; en su lugar, la deja como sea que fuera el valor en el anuncio que el RR recibió.

Para ilustrar, considera la Figura 16-1, que ilustra cómo eBGP e iBGP difieren en su propagación del next hop de las rutas que aprenden. En el caso de eBGP, el next hop siempre se modifica para ser el router que anuncia. Esto se llama next-hop self. En el caso de iBGP, el next hop asociado con una ruta no se modifica cuando se anuncia a un peer. En el ejemplo mostrado, A puede entonces elegir una ruta de datos hacia, por ejemplo, 10.1.1.0/24, completamente pasando por alto B. Si asumes B como un RR, solo está descargando la duplicación computacional y la escalabilidad de conexión full-mesh entre los speakers iBGP. Por esta razón, no es raro encontrar nodos de cómputo funcionando como RRs. Si hay múltiples RRs, los RRs ni siquiera tienen que comunicarse entre ellos para cumplir su trabajo como RR. Como se muestra en la Figura 16-2, esto significa que puedes usar la red Clos meramente como una capa de conectividad; es decir, solo como el underlay y mantenerla simple. Sin embargo, esto no es común. Aún.

![Figura 16-1. Comportamiento de eBGP versus iBGP con respecto a la propagación del next-hop](imagen)

En un despliegue más típico, los spines en una topología Clos actúan como RRs. Los spines son parte del underlay y no tienen conocimiento de las redes virtuales. También son los nodos a los cuales todos los leafs se conectan. Así que parece un ajuste natural para que los spines funcionen como RRs. El único requerimiento es que todos los spines puedan actuar como RRs para asegurar que todos los spines compartan las mismas características de rendimiento, y que las características de falla de los RRs permanezcan las mismas que para el underlay y forwarding de paquetes.

![Figura 16-2. RRs como servidores y underlay L3 puro](imagen)

Para resumir, el despliegue iBGP usa RRs. En una topología Clos, los spines son una opción natural para ser los RRs.

### Protocolos de Underlay y Overlay Separados

Como se mencionó anteriormente, los proveedores de red tradicionales usan diferentes protocolos de routing para la red underlay (OSPF o IS-IS) y la red overlay (iBGP). Los spines se usan como RRs iBGP. La solución ACI de Cisco utiliza este modelo también, con IS-IS como el protocolo de routing underlay básico. Aquí están las principales desventajas de este modelo:

- Rip-and-replace del underlay de routing es disruptivo si ya estás corriendo el underlay con eBGP hoy.
- Más protocolos significan más complejidad y son más difíciles de solucionar cuando las cosas se rompen.

Para abordar el primer problema, un proveedor promueve el uso de eBGP como el underlay enrutado e iBGP para el overlay. La mayoría de routers ejecutan un solo proceso BGP para manejar tanto sesiones eBGP como iBGP. Así que esto agrega sesiones BGP adicionales entre leafs y spines, por poco beneficio adicional. Las sesiones separadas significan que las cosas aún pueden salirse de sincronía entre las dos sesiones.

Un proveedor aboga por usar dos sesiones eBGP: una en la dirección IP de la interfaz para el underlay, y otra entre los loopbacks de un leaf y spine para el overlay. Aunque su afirmación oficial es que esto es más robusto, lo que escucho de fuentes internas es que esto se recomienda debido a una implementación con errores que resulta en tiempos de convergencia largos si un enlace falla.

### Solo eBGP

Un enfoque alternativo, implementado primero en FRR, es usar una sola sesión eBGP para intercambiar tanto información de routing underlay como overlay. En mi propia opinión, y después de hablar con muchos expertos BGP, esta opción es la solución más simple y elegante para la topología Clos en el data center.

Para simplificar la configuración para una sesión eBGP que transporta tanto información underlay como overlay, FRR automáticamente evita modificar la dirección next-hop para rutas de red virtual mientras continúa haciéndolo para las rutas underlay. Otras implementaciones que usan una sola sesión eBGP requieren el uso de algo parecido al siguiente fragmento (mostrado como un route map, discutido en "Route Maps: Implementation of Routing Policy"):

```
route-map NH_UNCHANGED permit 10
    set ip next-hop unchanged
router bgp ...
...
    neighbor 169.254.0.1 route-map NH_UNCHANGED out
...
```

El proceso BGP en los spines necesita retener información que recibe tanto sobre el overlay como el underlay. Usa la información underlay para construir la tabla de forwarding de paquetes underlay. Necesita retener la información overlay que recibe de un leaf para pasarla a los otros leafs (funcionando como un RR). Sin embargo, los spines no saben nada sobre redes virtuales y descartarán la información sobre ellas a menos que se les instruya lo contrario. FRR automáticamente hace que los spines mantengan esa información cuando reconoce que la misma sesión se usa para llevar tanto rutas underlay como overlay. En otras implementaciones de proveedores que soportan un modelo de sesión eBGP única, podría necesitarse agregar configuración adicional. Por ejemplo, con routers Cisco, debes agregar `retain-route-target-all` a las configuraciones EVPN.

## Construcciones BGP para Soportar Rutas de Red Virtual

BGP agregó algunas construcciones para soportar el anuncio de rutas de red virtual. Estas surgieron primero en el contexto de MPLS L3VPNs en redes de proveedores de servicios. El primer problema es qué AFI/SAFI usar. EVPN usa el AFI/SAFI de l2vpn/evpn. Esto es porque EVPN se considera como un tipo de L2 VPN. Siguiente, BGP debe manejar el modelo que permite que las direcciones sean duplicadas a través de redes virtuales. Aquí hay una analogía que se me ocurrió para explicar los problemas que esto causa a BGP.

Imagina que Santa Claus es como BGP. En Navidad, muchos niños van a recibir exactamente el mismo regalo, el juguete viral de ese año. Peor aún para el pobre Santa, algunos niños recibirán múltiples copias del mismo juguete, gracias a su familia extendida grande. Santa tiene múltiples responsabilidades. Primero, debe mantener copias de este juguete idéntico separadas. Así que Santa pide a cada dador de regalos que marque su copia con un ID único para evitar mezclar los mismos regalos para niños diferentes. La segunda responsabilidad de Santa es no jugar favoritos entre los familiares. No debe decidir (intencionalmente o no) darle a un niño exactamente una sola copia de un juguete o elegir qué copia de qué familiar recibe un niño. ¿Por qué es esto un riesgo? Porque Santa es como BGP, ejecuta el algoritmo de mejor ruta en cada juguete y escoge solo uno. Sin embargo, depende de cada niño decidir qué copia de un juguete eligen quedarse. Tal vez el niño quiere quedarse con el regalo de su tía favorita. ¿Cómo sabe un joven emocionado qué copia es de qué familiar? Así que Santa pide un identificador único específico de familia para cada regalo también. En otras palabras, cada juguete tiene un identificador que está a través de todos los regalos y otro identificador que es específico para cada familia. Convierte juguetes en direcciones, y tienes Route Distinguisher (RD) como el primer identificador y Route Target (RT) como el segundo identificador. ¿Cómo interactúan estos dos en el procesamiento de un mensaje BGP UPDATE?

Cada implementación BGP que conozco mantiene dos tipos de tablas de routing: una global y una por red virtual. BGP ejecuta el algoritmo de mejor ruta en la tabla global para escoger una sola ruta para anunciar a cada prefijo a sus peers. Porque el RD es único para cada originador, todas las copias de una ruta serán anunciadas a un vecino. Para instalar rutas en la tabla de routing de una red virtual, BGP primero usa la cláusula de import RT para seleccionar rutas candidatas específicas de la tabla global para importar a esta red virtual. Luego, ejecuta el algoritmo de mejor ruta nuevamente en las rutas candidatas importadas, pero esta vez dentro del contexto de la tabla de routing de la red virtual. Si la misma dirección se anuncia con múltiples RTs, el algoritmo de mejor ruta selecciona la mejor. Múltiples RTs pueden ser importados a una sola tabla de routing de red virtual.

### Route Distinguisher

Como se explicó en la sección anterior, un RD es un valor de ocho bytes que se agrega a cada dirección de red virtual para mantener la dirección globalmente única. La Sección 4.2 del RFC 4364 define el RD, sus formatos y su uso. Hay tres formatos RD diferentes. El formato RD usado en EVPN se define por RFC 7432 y se muestra en la Figura 16-3.

![Figura 16-3. Formato de RD para uso con EVPN](imagen)

Si te preguntas cómo el Virtual Network Instance (VNI) es de tres bytes pero puede ser codificado en un espacio de dos bytes en el RD, esto no es un problema, porque se asume que ningún VTEP tendrá, en la práctica, más de 64,000 VNIs. La mayoría del hardware de switching no soporta tantos VNIs en un solo dispositivo hoy. Incluso si pudieran o lo hicieran, soportar tantos VNIs en un solo dispositivo no se considera aceptable debido al número de clientes que serían afectados por una falla del dispositivo. Es la combinación de la dirección IPv4 loopback del router más el VNI lo que hace que el RD sea único a través de la red. Así, el valor de la parte específica del VNI del RD es una codificación local del dispositivo del VNI, no necesariamente el valor absoluto del VNI.

Porque la dirección IP loopback del router es parte del RD, dos nodos con la misma red virtual terminarán teniendo RDs diferentes. Esto resuelve el problema de distinguir fuentes con la misma dirección IP.

El RD se codifica como parte del NLRI en los atributos MP_REACH_NLRI y MP_UNREACH_NLRI.

### Route Target

RT es un atributo de ruta adicional agregado a NLRIs de red virtual. Como se mencionó anteriormente, RT codifica la red virtual a la que pertenece. Un speaker BGP que anuncia redes virtuales y sus direcciones usa un RT específico llamado el export RT. Un speaker BGP que recibe y usa el anuncio usa este RT para decidir a qué red virtual local agregar las rutas. Esto se llama el import RT. En una configuración VPN típica, el administrador de red debe configurar tanto import como export RTs.

La definición y uso de RT se especifica en la sección 4.3.1 del RFC 4364. La codificación del RT para EVPN con VXLAN se describe en la sección 5.1.2.1 del RFC 8365 y se muestra en la Figura 16-4 a continuación.

![Figura 16-4. Formato de RT para uso con EVPN-VXLAN](imagen)

Las definiciones de los diferentes campos son las siguientes:

**ASN**
El ASN de dos bytes del speaker BGP que anuncia la dirección.

**A**
Un bit indicando si el RT es autoderived o configurado manualmente.

**Type**
Un campo de tres bits indicando la encapsulación usada en EVPN. Para VXLAN, es 1, y para VLAN, es 0.

**Domain-ID (D-ID)**
Cuatro bits que típicamente son cero. En ciertos casos, si hay una superposición en el espacio de numeración VXLAN, este campo se usa para calificar el dominio administrativo al cual pertenece el VNI.

**Service ID**
Tres bytes conteniendo el identificador de red virtual. Para VXLAN, es el VNI de 3 bytes; para VLAN es de 12 bits (los 12 bits inferiores del campo de 3 bytes).

### Uso de RD y RT por FRR

El estándar EVPN especifica que el RT puede ser automáticamente derivado, si se desea. No todas las implementaciones soportan este modelo aún, pero FRR sí. Codifica RT como se describió anteriormente, asumiendo VXLAN como la encapsulación. La mayoría de otras implementaciones requieren que declares este objetivo vía una configuración como `route-target import auto`.

FRR mantiene un bitmap en el cual cada bit representa un VNI separado. Los dos bytes específicos del VNI en el RD vienen del valor de esta posición de bit. FRR también permite a un administrador configurar manualmente el RT para una red virtual específica, pero esto no se recomienda debido al potencial de cometer errores.

## Tipos de Ruta EVPN

Como hemos discutido previamente, las rutas no IPv4 unicast se anuncian vía los atributos MP_REACH_NLRI y MP_UNREACH_NLRI. Para la mayoría de combinaciones AFI/SAFI, la estructura y contenido de la información de alcanzabilidad llevada en un mensaje UPDATE es la misma a través de ese AFI/SAFI. Este no es el caso con EVPN. Hay piezas dispares de información para ser intercambiadas. Por ejemplo, la actualización puede ser alcanzabilidad a una dirección MAC específica, o podría ser alcanzabilidad a una red virtual completa. También, a diferencia de IPv4 e IPv6, porque EVPN ya ha consumido tanto un AFI como un SAFI, no hay manera de separar información sobre direcciones unicast y multicast. Para acomodar estas subdivisiones adicionales, EVPN NLRI codifica diferentes tipos de información vía un Route Type. La Tabla 16-1 lista los tipos aplicables en el data center.

**Tabla 16-1. Tipos de Ruta EVPN**

| Tipo de Ruta | Qué lleva | Uso principal |
|--------------|-----------|---------------|
| RT-1 | Ethernet Segment Auto Discovery | Soporta endpoints multihomed en el data center, usado en lugar de MLAG |
| RT-2 | MAC, VNI, IP | Anuncia alcanzabilidad a una dirección MAC específica en una red virtual, y su dirección IP |
| RT-3 | VNI/VTEP Association | Anuncia el interés de un VTEP en redes virtuales |
| RT-4 | Designated Forwarder | Asegura que solo un VTEP reenvíe tramas multidestino a endpoints multihomed |
| RT-5 | IP prefix, VRF | Anuncia prefijos IP, como rutas resumidas, y el VRF asociado con el prefijo |
| RT-6 | Multicast group membership | Contiene información sobre qué grupos multicast un endpoint adjunto a un VTEP está interesado |

Han surgido algunos tipos de ruta más en EVPN además de los listados aquí.

FRR versión 7.0, la última versión al momento de esta escritura, soporta solo Route Types 2, 3 y 5.

### Comunicando la Elección del Manejo BUM

Como se explicó en "Multidestination frame handling in VXLAN", hay un par de opciones al manejar tráfico BUM: replicación head-end o multicast enrutado en el underlay. Por lo tanto, cada VTEP debe informar a los otros VTEPs de lo que puede soportar. Los mensajes RT-3 EVPN pueden llevar un atributo BGP llamado Provider Multicast Service Interface (PMSI), que identifica el tipo de manejo de paquetes BUM soportado por este dispositivo. El atributo PMSI se define en un estándar completamente diferente (RFC 6514) de los estándares EVPN usuales. Los valores sugeridos por el borrador EVPN para señalar el modelo de replicación siguen. La mayoría son variantes de Protocol-Independent Multicast (PIM), descrito en "Multicast Routing Protocol":

- 3 para PIM-SSM
- 4 para PIM-SM  
- 5 para Bidir PIM o Bidirectional PIM
- 6 para replicación de ingreso

Muchas implementaciones anuncian el uso de replicación de ingreso, pero no el uso de multicast. Esto podría tener que ver con que la implementación esté haciendo algo diferente a las opciones listadas. Por ejemplo, la solución ACI de Cisco usa IS-IS para construir los árboles multicast, e IS-IS ni siquiera es un bit definido en RFC 6514. La conclusión es que si usas un underlay multicast enrutado, no hay manera de detectar mala configuración a través de VTEPs, porque la información no es anunciada por la mayoría de implementaciones.

## EVPN y Bridging

Ya profundizamos en el flujo de paquetes en bridging y routing VXLAN en "Illustrating VXLAN Bridging and Routing". En esta sección, exploramos cómo el modelo flood-and-learn de 802.1Q es suplantado por EVPN. La diferencia principal es que EVPN usa BGP para distribuir alcanzabilidad a direcciones MAC y rutas IP junto con la red virtual asociada. También, STP no se usa. Para entender cómo funciona el bridging con EVPN, considera la topología mostrada en la Figura 16-5.

![Figura 16-5. Topología de bridging EVPN de muestra](imagen)

Recuerda que el underlay es enrutado; es decir, los paquetes entre leafs y spines siempre son enrutados, nunca bridged. Los leafs son los VTEPs, como se explicó anteriormente. Para funcionar como un VTEP, necesitan una dirección IP para originar y recibir paquetes. Típicamente, una sola dirección IP se usa a través de todos los VNIs. EVPN también ha sido habilitado en todos los leafs. El bridging 802.1Q está habilitado solo en los puertos entre un leaf y los servidores localmente adjuntos a él, como en una red Clos.

Los spines son solo parte del underlay. Estamos asumiendo un solo peering de sesión eBGP en la siguiente secuencia, pero el comportamiento no es tan diferente si los spines están actuando como RRs.

La configuración local del dispositivo también define el mapeo de la VLAN local al VNI global. En la Figura 16-5, asume que la VLAN roja (representada por la línea gruesa) está mapeada al VNI rojo, y la VLAN azul (representada por la línea más delgada) al VNI azul.

Lo primero a notar es que a diferencia de ilustraciones previas de red Clos, las subredes en esta figura no están confinadas a un solo rack. La subred 172.16.1.0/24 está en el VNI rojo, sin importar donde esté el VNI rojo, y la subred 172.16.101.0/24 está en el VNI azul. Diferentes leafs pueden asociar una subred con diferentes IDs de VLAN siempre que todos esos IDs de VLAN diferentes mapeen al mismo VNI global. Toda la información intercambiada en EVPN es sobre el VNI global, no la instanciación local de VLAN de él. Así, la subred también está asociada con el VNI global porque abarca múltiples routers.

Siguiente, cada leaf tiene una segunda dirección IP, la dirección IP VTEP, asociada con él en la subred 10.0.127.0/24; todos los paquetes encapsulados VXLAN tendrán la dirección IP origen y destino de esta subred. El administrador de red también debe asegurar que esta dirección IP VTEP sea anunciada vía BGP; de otra manera, los otros VTEPs no sabrán cómo alcanzar esta dirección.

Cada leaf aprende sobre las redes virtuales en las que cada otro leaf está interesado vía rutas RT-3. Así leaf01 sabe que leaf02 y leaf04 están interesados en el VNI rojo, y leaf03 y leaf04 están interesados en el VNI azul. Similarmente, otros leafs aprenden esta información de las UPDATEs BGP.

### Bridging EVPN con Replicación de Ingreso

Ahora, sigamos la secuencia de paquetes para entender cómo funciona el bridging EVPN con replicación head-end. Tengamos a server101 enviar un paquete a server104. Porque server101 y server104 pertenecen a la misma subred, server101 envía un paquete de solicitud ARP pidiendo la dirección MAC de server104. Esto va en forma de un paquete broadcast Ethernet con la MAC destino de FF:FF:FF:FF:FF:FF y una dirección MAC origen de MAC₁₀₁:

1. El paquete enviado de server101 a leaf01 no es diferente en este caso del bridging tradicional. leaf01 recibe este paquete y, justo como en bridging tradicional, aprende que MAC₁₀₁ es alcanzable vía el puerto adjunto a server101. leaf01 entiende que el paquete es un paquete broadcast y así necesita ser enviado a todos los destinatarios del VNI rojo. leaf01 usa replicación head-end para inundar el paquete a todos los leafs interesados—en este caso leaf02 y leaf04. La mayoría del silicio comercial requiere que programes la lista de next hops para cada tunnel endpoint en replicación head-end. Así las implementaciones pueden elegir esparcir la carga de replicación head-end a través de los spines.

2. leaf01 encapsula VXLAN el paquete y envía una copia a spine01 (destinado a leaf02) y una a spine02 (destinado a leaf03). El paquete a leaf02 tiene la dirección IP destino del VTEP de leaf02—por ejemplo 10.0.127.12—y la dirección IP origen de leaf01, 10.0.127.11. Similarmente, el paquete a leaf04 tiene la dirección IP destino de 10.0.127.14 y la dirección IP origen de 10.0.127.11.

3. Cuando spine01 recibe el paquete, hace una búsqueda de routing de la IP en el header VXLAN, que es la de leaf02. Luego enruta el paquete por el puerto a leaf02. spine02 hace lo mismo para el paquete destinado a leaf04.

4. Cuando estos paquetes encapsulados VXLAN alcanzan leaf02 y leaf04, cada uno sabe que son el VTEP de egreso porque la dirección IP destino en el paquete es su dirección IP y el puerto destino UDP dice que esto es un paquete VXLAN. Desencapsulan el paquete y usan bridging 802.1Q local para determinar los puertos localmente adjuntos a los cuales enviar el paquete. Ni leaf02 ni leaf04 intentan enviar este paquete en forma encapsulada VXLAN a cualquier otro nodo. Así, evitan inundar un paquete encapsulado VXLAN después de la desencapsulación de vuelta al overlay VXLAN, el equivalente del chequeo de self-forwarding en IP. En EVPN, el chequeo se refiere por su nombre de protocolo de routing, chequeo split-horizon. Ahora server104 y server102 ambos reciben el paquete.

Ni leaf02 ni leaf04 aprenden algo sobre MAC₁₀₁ de este paquete inundado. Sin embargo, leaf01 tiene una nueva entrada local en su tabla de forwarding MAC. Así leaf01 anuncia la alcanzabilidad a MAC₁₀₁ en la red virtual roja vía un mensaje BGP UPDATE. Específicamente, usa un mensaje EVPN RT-2, que lleva el anuncio {VNI, MAC}. El mensaje dice que MAC₁₀₁ en la red virtual roja es alcanzable vía el VTEP leaf01. leaf01 entrega esta información a sus peers BGP, spine01 y spine02. spine01 y spine02 a su vez entregan este mensaje a sus peers, que son leafs leaf02, leaf03 y leaf04. Los leafs reciben múltiples copias de las actualizaciones, una de cada uno de los spines. Estos leafs ahora pueblan sus tablas de forwarding MAC con información sobre MAC₁₀₁. Notan que MAC₁₀₁ es remoto y alcanzable vía la dirección IP VTEP de leaf01, 10.0.127.11. leaf03, que no tiene VNI rojo, simplemente almacena este mensaje (o puede descartarlo). Porque los spines no tienen conocimiento de redes virtuales, no saben que leaf03 no tiene VNI rojo y así no está interesado en este mensaje.

Si la respuesta ARP de server104 a server101 llega antes de la actualización de tabla MAC en leaf04, el paquete de retorno puede ser inundado justo como el paquete broadcast porque leaf04 no sabe sobre MAC₁₀₁ aún. Si la respuesta ARP llega después de que leaf04 ha actualizado su tabla MAC basado en la UPDATE BGP de leaf01, la respuesta puede ser enviada directamente solo a leaf01. Si el paquete es unicast solo a leaf01, el hash del header del paquete de la trama recibida de server104 determina aleatoriamente si leaf04 envía el paquete a spine01 o spine02.

leaf04 también aprende que MAC₁₀₄ en el VNI rojo está adjunto al puerto local apuntando a server104. leaf04 envía un mensaje BGP UPDATE con un tipo EVPN RT-2 indicando que MAC₁₀₄ en el VNI rojo es alcanzable vía leaf04. Este mensaje se entrega tanto a spine01 como spine02. Ellos entregan esta BGP UPDATE a todos los otros leafs. Al final del procesamiento BGP, leaf01, leaf02 y leaf04 saben que MAC₁₀₁ en el VNI rojo es alcanzable vía VTEP leaf01 y que MAC₁₀₄ en el VNI rojo es alcanzable vía leaf04.

Así, aquí están las diferencias principales entre bridging EVPN del bridging 802.1Q tradicional:

- Insertar la dirección MAC remota en la tabla MAC se hace vía UPDATEs BGP en EVPN, en lugar de aprender del paquete de datos mismo en 802.1Q.
- La ruta de la respuesta de server104 a server101 puede tomar una ruta diferente comparada con el paquete de server101 a server104 en EVPN, mientras que son la misma en bridging 802.1Q.

Las partes que permanecen comunes al bridging EVPN y bridging 802.1Q incluyen lo siguiente:

- MACs localmente adjuntas se pueblan en la tabla MAC vía aprendizaje 802.1Q estándar.
- Paquetes inundados se entregan a todas las estaciones finales en la red virtual.
- Cada tupla {red virtual, dirección MAC} está asociada con un solo puerto de egreso.

### Bridging EVPN con Underlay Multicast Enrutado

Consideremos el mismo ejemplo que en la sección anterior, pero con un underlay multicast enrutado. La secuencia de paquetes asume el uso de PIM-SM con los RPs ubicados en los spines. Aunque mencionamos en "PIM-SM in the Data Center" que el uso de spines como RP es problemático, lo usamos en este caso para reducir las secuencias de paquetes que necesitan ser descritas y simplificar la explicación. Asumimos el uso de OSPF para construir el underlay unicast enrutado. Usamos anycast RP para permitir que cualquiera de los spines proporcione la apariencia de un solo RP (como se explicó en "Multiple RPs and MSDP"). Pero ignoramos MSDP en el resto de esta discusión. Presumo que estás familiarizado con el comportamiento PIM-SM como se describe en el Capítulo 8.

Asumamos que la asignación de grupos multicast a VNI es una configuración específica del dispositivo. No se comunica vía BGP. Por simplicidad, asignemos el grupo multicast rojo (G_red) para tráfico BUM en el VNI rojo, y el grupo multicast azul (G_blue) para tráfico BUM en el VNI azul. Esta asignación se hace en cada uno de los leafs.

La Figura 16-6 muestra la secuencia de paquetes. La complejidad de la secuencia de paquetes con multicast comparado con replicación de ingreso debería hacer abundantemente claro qué tan complicada es la opción de underlay multicast enrutado.

![Figura 16-6. Secuencia de paquetes de bridging EVPN con underlay multicast enrutado](imagen)

1. Cuando el grupo multicast rojo se asigna al VNI rojo, cada uno de los leafs envía un mensaje PIM Join con interés en la ruta multicast (*,G_red) al RP. Diferentes leafs pueden escoger diferentes spines para enviar este mensaje.

2. server101 envía la solicitud ARP para server104 como usual. leaf01 obtiene este paquete.

3. leaf01 envía un paquete PIM Register al spine que decide es el RP más cercano a él. Asumamos que escoge spine01.

4. spine01 recibe el mensaje PIM Register. Consultando su estado, spine01 se da cuenta que tiene oyentes interesados, leaf02 y leaf04. Envía un PIM Join para (leaf01,G_red) a leaf01. Crea una entrada multicast para (leaf01,G_red) con la interfaz RPF siendo la hacia leaf01, y la olist siendo las interfaces hacia leaf02 y leaf04. Las implementaciones a menudo tienen el RP enviando el paquete de datos recibido vía PIM Register en el árbol (*, G_red).

5. leaf01 recibe el PIM Join del spine y establece la entrada multicast para (leaf01,G_red) con una olist que apunta a spine01.

6. Las solicitudes ARP necesitan seguir llegando porque estas solicitudes realmente no han llegado a ninguno de leaf02 o leaf04 aún. En el siguiente paquete ARP recibido por leaf01, leaf01 encapsula el paquete en un header VXLAN con la dirección IP destino establecida a G_red y la dirección IP origen establecida a su dirección IP VTEP, 10.0.127.11. La búsqueda en este paquete en la tabla de routing multicast envía el paquete a spine01.

7. spine01, al recibir este paquete, envía un mensaje PIM Register Stop a leaf01, porque leaf01 de otra manera continuará enviando un paquete PIM Register en cada nuevo paquete ARP recibido en el VNI rojo.

8. spine01 también reenvía el paquete según su tabla de routing multicast a leaf02 y leaf04.

9. leaf04 recibe el paquete y nota que no tiene estado (leaf01,G_red) en su tabla de routing multicast. Sí tiene un estado (*,G_red) apuntando a la interfaz hacia server104. El paquete se entrega a server104. Lo mismo ocurre en leaf02 y el paquete se entrega a server102.

10. leaf04 crea una entrada de tabla de routing multicast para (leaf01,G_red) y busca la ruta unicast para alcanzar leaf01. Tiene dos rutas, vía spine01 y spine02. Asumamos que escoge la ruta vía spine01. Ahora establece la interfaz RPF para (leaf01,G_red) a la interfaz hacia spine01 y la olist siendo la interfaz hacia server104. En este punto los paquetes están fluyendo de leaf01 a leaf04 usando underlay multicast enrutado.

11. Ahora leaf02, como leaf04, también decide crear una entrada multicast para (leaf01,G_red). También busca la ruta unicast a leaf01 y descubre que puede usar spine01 o spine02. Asumamos que escoge spine02. Establece la interfaz RPF para la entrada multicast a la interfaz hacia spine02, y establece la olist para la entrada a ser server102. Envía un PIM Join para (leaf01,G_red) a spine02.

12. spine02 recibe el PIM Join para (leaf01,G_red). Ve que la ruta a leaf01 es vía la interfaz a leaf01. Crea la entrada de ruta multicast para (leaf01,G_red) con la interfaz RPF establecida a la interfaz hacia leaf01 y la olist siendo la interfaz hacia leaf02. Envía un PIM Join para (leaf01,G_red) a leaf01.

13. leaf01 recibe el PIM Join de spine02 y establece la olist para la entrada (leaf01,G_red) para apuntar tanto a spine01 como spine02.

14. Los paquetes BUM en el VNI rojo de leaf01 ahora irán tanto a spine01 como spine02. Los paquetes de spine01 a leaf02 serán descartados porque leaf02 ha establecido la interfaz RPF para ese grupo a ser la interfaz hacia spine02.

15. leaf02 ahora envía un mensaje (leaf01,G_red,RPT Prune) a spine01 ya que ya no necesita paquetes del árbol RPT, y termina su switchover SPT.

16. spine01 recibe el mensaje (leaf01,G_red,RPT Prune) de leaf02 y remueve leaf02 de su olist de entrada de ruta multicast (leaf01,G_red).

Algunas implementaciones eligen acelerar la configuración del árbol comenzando la configuración inmediatamente cuando el grupo multicast se asigna a un VNI en un leaf. Examinemos la secuencia de paquetes en tal implementación. Para simplificar el flujo de paquetes, examinamos la configuración desde la perspectiva de leaf01 solamente.

1. Cuando el grupo multicast rojo se asigna al VNI rojo, cada uno de los leafs envía un mensaje PIM Join con interés en la ruta multicast (*,G_red) al RP. Diferentes leafs pueden escoger diferentes spines para enviar este mensaje.

2. leaf01 sabe que es posiblemente una fuente si recibe cualquier paquete BUM de los servidores adjuntos. Así, leaf01 envía un PIM Null Register para el grupo (leaf01, G_red) al RP. Otros leafs hacen lo mismo.

3. El RP usa este Null Register para construir un árbol (leaf01, G_red) hacia leaf01. Envía un PIM Join para (leaf01, G_red) a leaf01 y establece la interfaz RPF a ser la interfaz hacia leaf01. La olist es leaf02 y leaf04.

4. leaf01 recibe el PIM Join y crea una entrada de ruta multicast (leaf01, G_red) con la olist siendo spine01.

5. server101 envía una solicitud ARP.

6. Porque ya hay una entrada de ruta multicast (leaf01, G_red), el paquete encapsulado VXLAN fluye a spine01. El proceso PIM de leaf01, sin embargo, también obtiene una copia del paquete, que luego envía a spine01 como un mensaje PIM Register.

7. Al recibir el paquete encapsulado VXLAN para (leaf01, G_red), spine01 envía un mensaje PIM Register Stop a leaf01.

8. El paquete encapsulado VXLAN también fluye hacia leaf02 y leaf04 que estaban en la olist para (leaf01, G_red).

El resto de la secuencia de paquetes se ve similar a la secuencia de paquetes multicast anterior.

¿Qué pasa si leaf02 envía el PIM Join para (*,G_red) a spine02, y leaf04 lo envía a spine01? Esto es posible porque ambos spines están funcionando como anycast RP y diferentes leafs pueden escoger diferentes spines para enviar su PIM Join. leaf01 enviará el mensaje PIM Register (o el PIM Null Register) a solo uno de los spines, digamos spine01, y solo spine01 creará el árbol (leaf01,G_red). ¿Cómo llegarán los paquetes de leaf01 a leaf02?

Esta parte es manejada por MSDP. Tan pronto como spine01 crea la ruta multicast (leaf01,G_red), MSDP sincroniza esa información a spine02. spine02 usa esta información para enviar un PIM Join para el grupo (leaf01,G_red) porque está conectado a leaf02 y ese leaf ha expresado interés en el stream multicast (*,G_red). spine02 envía la solicitud Join sobre la interfaz RPF a leaf01, que es el enlace hacia leaf01. Marca la ruta multicast como teniendo una olist apuntando a la interfaz a leaf02. Al recibir el PIM Join de spine02, leaf01 agrega la interfaz a spine02 a la olist para la ruta multicast (leaf01,G_red). Ahora los paquetes fluirán tanto a leaf02 como leaf04.

### Manejo de Movimientos MAC

Proporcionar conectividad L2 viene con una serie completa de complicaciones adicionales que un protocolo debe manejar. Manejar movimientos MAC es uno de esos problemas.

En la Figura 16-5, digamos que server101 aloja una VM con una dirección MAC de MACVM₁₀₁. Después de que habla por primera vez, usando el modelo de bridging EVPN, todos los leafs aprenden que MACVM₁₀₁ está siendo asociada con VTEP leaf01. Ahora considera qué pasa si la VM ahora migra a server102. Cuando habla por primera vez después del movimiento, leaf02 aprende que MACVM₁₀₁ está localmente adjunta a él. También tiene una entrada que dice que MACVM₁₀₁ está asociada con leaf01 poblada vía BGP. Porque las entradas localmente adjuntas toman precedencia sobre entradas aprendidas vía BGP, leaf02 cambia su tabla MAC para que MACVM₁₀₁ apunte al puerto a server102. Luego envía un mensaje BGP EVPN RT-2 UPDATE indicando que otros deberían cambiar su asociación para MACVM₁₀₁ a leaf02. leaf04 lo hace sin problema. Pero leaf01 piensa que esa dirección MAC está localmente adjunta a él. Porque las entradas localmente adjuntas toman precedencia sobre entradas aprendidas vía BGP, leaf01 no cambiará su asociación para MACVM₁₀₁ a leaf02, sino que continúa pensando que está localmente adjunta. Esto está mal.

Para arreglar este problema, EVPN define una nueva comunidad extendida BGP llamada MAC Mobility, cuyo formato se muestra en la Figura 16-7.

![Figura 16-7. Formato de comunidad extendida MAC Mobility](imagen)

La primera regla básica sobre usar esta comunidad extendida es que debe usarse para anunciar una dirección MAC que se aprende localmente, si la dirección MAC ya está asociada con un VTEP remoto. El número de secuencia indica el número de veces que esta dirección MAC se ha movido. Por ejemplo, la primera vez que este atributo se adjunta a un anuncio RT-2 de una dirección MAC, el número de secuencia se incrementa a 1. La segunda regla básica es que si recibes un anuncio para una dirección MAC en una red virtual con esta comunidad extendida, debes aceptar este anuncio como la mejor ruta ya sea si no tienes una entrada con esta comunidad extendida o si el número de secuencia en el nuevo anuncio es más alto que el actualmente en tu base de datos. En caso de que se reciban múltiples actualizaciones con el mismo número de secuencia pero de diferentes VTEPs, gana el que tiene la dirección IP VTEP más baja.

Las direcciones MAC estáticas son direcciones MAC que no se permite que se muevan. Al anunciar tales direcciones MAC, la ruta debe estar etiquetada con la comunidad extendida MAC Mobility con el bit "S" en la comunidad establecido. Cuando cualquier VTEP recibe un anuncio MAC con tal etiqueta, debe ignorar cualquier cambio detectado localmente en esa dirección MAC en la red virtual asociada.

A veces, los mensajes indicando que una dirección MAC se movió son incorrectos. Una razón es la seguridad laxa en redes L2, haciendo posible falsificar una dirección MAC y hacer que se mueva de un host seguro a un host comprometido. Otra razón para movimientos espurios es que un problema en una red 802.1Q conectada puede causar que el STP actualice continuamente su árbol. Cuando el árbol se actualiza, una dirección MAC podría aparecer en una ubicación diferente en el árbol, haciendo que parezca que la dirección MAC se movió.

Para manejar todos estos casos, si un VTEP detecta que una dirección MAC se está actualizando muy frecuentemente, puede parar de enviar o manejar actualizaciones adicionales a esa dirección MAC. También debe notificar al administrador que esto está pasando. No hay una manera claramente definida de salir de esta situación.

La implementación EVPN de FRR soporta MAC Mobility como se define en el estándar. Si detecta que una dirección MAC se ha movido demasiadas veces dentro de un período de tiempo especificado, ignora actualizaciones de dirección MAC asociadas con la dirección MAC por algún tiempo, antes de reiniciar el temporizador MAC Mobility. El número de movimientos y los períodos de tiempo pueden especificarse.

## Soporte para Hosts Dual-Attached

Como se discutió anteriormente, en redes empresariales, los nodos de cómputo están frecuentemente adjuntos a más de un switch. Esto se hace principalmente para asegurar que una falla de enlace único o una falla de switch único no deje un nodo de cómputo desconectado de la red. Esto también permite al centro actualizar un switch sin desconectar todos los nodos de cómputo asociados con ese switch durante la ventana de actualización. Como una solución de red empresarial, EVPN también se despliega frecuentemente con hosts dual-attached. No discutimos una variación de la misma idea: adjuntos multisitio en los cuales data centers geográficamente dispersos están conectados vía alguna forma de conexión WAN. Los problemas asociados con tales sitios son más intrincados, y no tenemos espacio para discutirlo en este libro.

La Figura 16-8 muestra la topología usual, pero con hosts server101, server201 y server102 dual attached tanto a leaf01 como leaf02. Aunque el caso común es donde todos los hosts están dual attached, me he encontrado con despliegues en los cuales algunos nodos están dual-attached y algunos están singly attached. Esto pasa cuando el despliegue está alojando múltiples cargas de trabajo, como un cluster Hadoop moderno y una aplicación más tradicional o incluso OpenStack.

![Figura 16-8. Topología con hosts dual-attached](imagen)

Las siguientes subsecciones abordan los problemas de hosts dual-connected y cómo abordarlos. Los siguientes son los problemas a ser abordados:

- ¿Cómo están conectados los hosts dual-attached a los switches?
- ¿Cómo es visto el nodo dual-attached por los otros VTEPs? En otras palabras, ¿cómo ven los VTEPs leaf03 y leaf04 en la Figura 16-8 a server101, server201 y server102?
- ¿Qué pasa cuando algunos de los hosts pierden su conexión a uno de los switches? Por ejemplo, ¿qué pasa si server102 pierde su enlace a leaf01?
- ¿Cómo funciona la entrega de paquetes para una trama multidestino, como un paquete BUM? ¿Los servidores dual-attached obtienen duplicados porque leaf01 y leaf02 cada uno entrega una copia? Los duplicados pueden confundir ciertas aplicaciones si no están corriendo sobre un protocolo de stream confiable como TCP.

### Modelo de Interconexión Host-Switch

En el despliegue más común, el host trata los dos enlaces como estando en un bond (aka agregación de enlaces). Las dos ventajas principales de un bond son que ambos enlaces son usables al mismo tiempo y que como un bond, el enlace necesita una sola dirección IP en lugar de dos. Usar ambos enlaces al mismo tiempo también se refiere como modo activo-activo.

Un bond se crea usando el LACP estándar. LACP asegura que el host esté apropiadamente conectado a los dispositivos apropiados. Por ejemplo, si server102 accidentalmente conecta un cable a leaf03 en lugar de leaf02, esto es capturado por LACP porque server102 descubrirá que no se está comunicando con la misma entidad en ambos enlaces. LACP soporta bonding solo si los enlaces están conectados al mismo par de dispositivos en todos los enlaces. LACP también captura problemas como fallas de enlace unidireccionales.

Algunos proveedores de host cobran extra por habilitar LACP, así que muchas implementaciones de switch soportan la noción de un bond estático en el cual el administrador configura los dos extremos del enlace como estando en un bond sin usar LACP.

Algunos clientes usan la interconexión dual-switch solo para manejar fallas. En este caso, uno de los enlaces está en modo standby. Se activa solo cuando el enlace activo muere. Esto se llama NIC teaming o modo activo-standby. Este modo hace algunas asunciones similares al modo bond. Asume que cuando el enlace standby se activa, tiene la misma dirección IP que el enlace recientemente fallecido. También asume que el gateway por defecto es el mismo en este enlace que en el otro enlace.

Discutimos estos dos casos en los cuales los enlaces están bonded (con o sin LACP) para el resto de esta discusión porque ese es el despliegue más común.

### Modelo VXLAN para Hosts Dual-Attached

La mayoría de implementaciones de silicio de switching de paquetes al momento de esta escritura asumen que una dirección MAC está detrás de un solo VTEP. En la Figura 16-8, hay dos switches diferentes asociados con cada uno de los hosts dual-attached. Así ¿cómo manejan los VTEPs remotos (leaf03 y leaf04 en la figura) este caso?

Hay dos posibilidades: cada VTEP tiene su propia dirección IP o ambos VTEPs comparten una dirección IP común. La dirección IP VTEP compartida es el despliegue más común. La razón principal para esto es que la implementación común de una tabla de forwarding MAC soporta solo un puerto único de salida. En bridging tradicional, nunca hubo una razón para que una dirección MAC tuviera múltiples puertos de salida. STP explícitamente elimina múltiples rutas para eliminar loops. Los bonds se representan como un puerto lógico único para evitar este problema; lógica adicional después de la selección de puerto lógico permitía a las implementaciones escoger un puerto físico saliente único para transmitir el paquete.

Al momento de esta escritura, el kernel Linux y la mayoría del silicio de switching que conozco soportan el modelo de dirección IP común única. Así incluso si tienes un proveedor que soporta el modelo alternativo, usar el modelo de dirección IP común asegura interoperabilidad con otros proveedores.

Siguiendo este modelo, en la topología de ejemplo de la Figura 16-8, leaf01 y leaf02 ambos transmitirán paquetes para todos los hosts dual-attached con una dirección IP VTEP origen que es común a ambos. La mayoría de implementaciones verifican que los switches tengan la misma dirección IP común configurada vía un protocolo como el Multichassis Link Aggregation (MLAG), descrito en breve. No conozco ninguna implementación que use la información de los mensajes EVPN para verificar la dirección IP común. El administrador de red también debe asegurar que esta dirección IP común sea anunciada vía BGP; de otra manera, los otros VTEPs no sabrán cómo alcanzar esta dirección IP VTEP.

### Opciones de Peering de Switch

Antes de proceder a mirar los otros problemas y cómo se manejan, debemos examinar el modelo adoptado por el par de switches a los cuales los hosts dual-attached están conectados. Hay esencialmente dos respuestas: MLAG y EVPN.

#### MLAG

El LACP estándar no soporta crear un bond cuando los enlaces están divididos en un extremo a través de múltiples dispositivos. En otras palabras, el estándar no soporta un modelo donde hosts dual-attached se conectan a dos switches diferentes (leaf01 y leaf02). Por lo tanto, cada proveedor de networking tiene su propia solución propietaria para proporcionar esa ilusión. El nombre genérico para esta solución es MLAG, pero cada proveedor tiene un nombre de marca para su solución, y los detalles específicos de implementación y despliegue varían a través de implementaciones. Por ejemplo, Cumulus y Arista requieren un peer link separado (mostrado como una línea punteada entre L1 y L2) estar presente entre el par MLAG de switches. El NX-OS de Cisco no requiere que el peer link esté presente.

Se puede escribir un libro completo sobre MLAG. Aquí, saltamos todos los detalles y nos enfocamos en cómo resuelve los problemas en cuestión en las siguientes pocas secciones.

#### SOPORTE EVPN PARA MULTIHOMING

EVPN soporta dispositivos dual-attached nativamente. Los llama nodos multihomed. Los detalles principales de esta solución se describen en la sección 8 del RFC 7432 y sección 8 del RFC 8365. Principalmente, EVPN usa tipos de mensaje RT-1 y RT-4 para manejar nodos multihomed. RT-1 le dice a la red qué switches están adjuntos a qué dispositivos comunes o segmentos Ethernet. Un segmento Ethernet en un data center se define como ya sea la red bridged a la cual un VTEP está conectado o un enlace bonded. Cuando se conecta a un bond, el anuncio RT-1 lleva el identificador LACP del nodo remoto (es decir, el host en nuestro caso) como el ID de segmento Ethernet (ESI). Cuando otros VTEPs reciben las actualizaciones BGP de este anuncio RT-1, pueden determinar cuáles de sus peers están adjuntos al mismo host.

RT-4 elige uno de los peers como el designated forwarder para tramas multidestino. El anuncio RT-4 lleva el mapeo del segmento Ethernet al router que sirve el segmento. De todos los anuncios recibidos para un segmento Ethernet, cada VTEP selecciona el segmento con la dirección IP VTEP más baja como el designated forwarder para una red virtual. En este caso, no se requiere una dirección IP VTEP común a través de los dos peers.

Vamos a descomponer esto usando nuestra topología de muestra. Primero, el estándar permite a leaf01 ser el designated forwarder para un conjunto de nodos—digamos server101 y server201—y leaf02 ser el designated forwarder para otro conjunto de nodos—digamos server102. En la Figura 16-8, cada host lleva solo una VLAN única. Pero si los hosts soportaran múltiples VLANs, el estándar permite además a leaf01 ser el designated forwarder para un nodo—digamos server101—para un conjunto de VLANs, y leaf02 como el designated forwarder para ese nodo para un conjunto diferente de VLANs.

### Manejo de Fallas de Enlace

¿Qué pasa si uno de los hosts—por ejemplo, server102 en la Figura 16-8—pierde un enlace a leaf01? La respuesta a esto también es específica de la implementación. Incluso si la solución involucra MLAG, dos implementaciones diferentes podrían hacer cosas diferentes.

En el caso de MLAG, usar el peer link para alcanzar el host vía el otro switch es la implementación más común. En nuestro ejemplo, tanto leaf01 como leaf02 anuncian alcanzabilidad a server102 vía una IP VTEP común. El underlay multipath el tráfico dirigido a la IP VTEP común entre leaf01 y leaf02. Cuando leaf01 pierde su conectividad a server102, retira su anuncio de server102. Sin embargo, porque el anuncio de leaf02 aún es válido, leaf03 y leaf04 ven que MAC₁₀₂ aún es alcanzable vía la IP VTEP común. Así, un paquete a server102 aún puede terminar en leaf01, aunque el enlace entre ellos esté caído y leaf01 no pueda entregar el paquete directamente. En tales casos, leaf01 desencapsula el paquete y usa el peer link para enviar el paquete no encapsulado a leaf02, que luego entrega el paquete a server102.

¿Es posible evitar el uso del peer link, por ejemplo, reanunciando la dirección MAC de server102 e indicando que está singly attached a leaf02? Después de todo, tanto leaf01 como leaf02 tienen direcciones IP únicas que pertenecen solo a ellos. Ay, la mayoría del silicio de switching de paquetes soporta solo una dirección IP única como el origen de un VNI VXLAN, aunque un VNI puede tener tanto hosts dual-attached como singly attached. Así, las implementaciones no pueden indicar que server102 usa la IP VTEP única de leaf02 mientras server101 usa la IP VTEP común. Así incluso si un host dual-attached ha perdido un enlace a uno de los peers VTEP, su dirección se anuncia usando la dirección IP VTEP común; el peer link se usa para entregar el paquete a este host.

Sin un peer link, la mayoría de implementaciones reencapsularán y enviarán el paquete al otro switch. En nuestro ejemplo, leaf01 desencapsula el paquete VXLAN, agrega un nuevo header VXLAN con la IP destino de leaf02, y envía el paquete.

En implementaciones de multihoming EVPN, el switch que perdió la conectividad al host también retirará alcanzabilidad al ESI identificado por el LACP del host. Esto se hace tanto para rutas RT-1 como RT-4. El otro switch eventualmente recibe estos retiros. Al recibir el retiro RT-4, el switch restante se nombra a sí mismo el designated forwarder para server102. Recibir el retiro RT-1 le dice al switch que el host está singly attached a él. El switch no puede intentar reenviar el paquete a su peer cuando pierde conectividad al host. En nuestro ejemplo, cuando leaf02 recibe el retiro originado por leaf01, sabe que si pierde el enlace a server102, no puede reenviar un paquete a leaf01. Sin embargo, reencapsular un paquete VXLAN sin routing viola el chequeo split-horizon. Así, este modelo necesita soporte adicional del silicio de switching subyacente.

### Evitando Tramas Multidestino Duplicadas

Cuando se usan el modelo de IP VTEP común y replicación de ingreso, solo uno del par de switches obtiene un paquete. Esto es porque los otros VTEPs representan el par con una dirección IP VTEP común única, y uno se elige al azar para obtener un paquete anycast. Sin embargo, en el modelo sin una dirección IP VTEP común compartida, ambos switches obtendrán una copia de tramas multidestino (paquetes BUM, por ejemplo).

Para asegurar que solo uno del par envíe un paquete a la estación final, los dos nodos usan el mensaje RT-4 para escoger solo uno de ellos para entregar una trama multidestino en una red virtual. Sin embargo, las actualizaciones de protocolo de control toman tiempo, y durante el proceso de elegir un designated forwarder o durante transiciones, el host puede o no recibir tramas multidestino o recibir duplicados. No hay nada que se pueda hacer al respecto.

## Supresión ARP/ND

Las solicitudes ARP y paquetes ARP gratuitos (GARP) son paquetes BUM porque estos paquetes se envían a la dirección broadcast. En la topología de muestra, si server101 había hecho ARP para la dirección MAC de server104 y la obtuvo, parece innecesario que la solicitud ARP de server201 para la dirección MAC de server104 se comporte de la misma manera que la solicitud de server101. leaf01 puede cachear la información ARP de server104 y responder directamente. Esto tiene el buen efecto de reducir el tráfico BUM en la red.

NDP es el equivalente de ARP para direcciones IPv6. Como resultado, ND se beneficiaría del mismo cacheado y respuesta por leaf01. Esta función de cachear información ARP/ND de un host remoto y responder a solicitudes ARP/ND para esta información es supresión ARP/ND.

La supresión ARP/ND usa mensajes RT-2 para transmitir la dirección IP asociada con una dirección MAC en una red virtual. Depende de la implementación decidir si quiere enviar anuncios MAC y MAC/IP separados o usar un solo mensaje para ambos. FRR usa un modelo de actualización de mensaje único cuando la supresión ARP/ND está habilitada.

Justo como la tabla de forwarding MAC marca cuando las entradas se aprenden vía un protocolo de control, las entradas en el cache ARP (o tabla de neighbor IP en el kernel Linux) se marcan como habiendo sido aprendidas vía un protocolo de control. El kernel no intenta ejecutar refresh ARP para tales entradas. El kernel tampoco envejece entradas que han sido marcadas como aprendidas vía un protocolo de control. El protocolo es responsable de remover estas entradas cuando las entradas remotas, anuncios se retiran. FRR también las remueve en apagado graceful o en recuperación de un crash.

Esta funcionalidad debe ser habilitada vía configuración. Algunas implementaciones permiten esta configuración solo si el VTEP también es el router gateway para esa red virtual. La de Cisco es un ejemplo de tal implementación. Linux (y por ende Cumulus) te permite configurar esto independientemente de si el VTEP es el router gateway para esa red.

El soporte de supresión ARP/ND está disponible en kernels Linux comenzando con la versión 4.18, gracias al trabajo hecho por ingenieros de Cumulus.

### Una Pequeña Nota RT-2

RT-2 es una pequeña ruta tramposa porque puede usarse de tantas maneras que la gente puede confundirse por ella. He proporcionado esta breve nota con la esperanza de que reduzca la confusión.

La Figura 16-9 muestra el formato de mensaje de RT-2. Esto se define en la sección 7.2 del RFC 7432, el estándar EVPN base. En el caso de uso del data center con VXLAN, el Ethernet Tag ID se ignora; es decir, se establece en 0. El Ethernet Segment Identifier es útil cuando EVPN también se usa para hosts multihomed (FRR no soporta esto en la versión 7.2).

![Figura 16-9. Formato de mensaje EVPN RT-2](imagen)

Cuando la supresión ARP/ND o routing está deshabilitada, solo los campos RD, dirección MAC y MPLS Label1 en el mensaje se usan. El campo de longitud de dirección MAC siempre se establece en seis, el campo de dirección MAC lleva la dirección MAC, y el campo MPLS Label 1 lleva el L2 VNI asociado con la dirección MAC.

Cuando la supresión ARP/ND o routing está habilitada, la dirección IP asociada con el {VNI, MAC} también se anuncia. Las implementaciones podrían elegir enviar dos anuncios RT-2 separados, uno para solo el MAC y el otro para el MAC/IP, o solo un anuncio MAC/IP único. FRR envía un anuncio MAC/IP único. La longitud de dirección IP se establece en 4 para IPv4 y 16 si es una dirección IPv6. Si una dirección MAC tiene tanto una dirección IPv4 como IPv6, se envían dos (o tres) anuncios RT-2 separados ya que RT-2 puede contener solo una dirección IP.

Cuando solo se usa routing asimétrico, MPLS Label1 lleva el L2 VNI asociado con el binding MAC/IP, y MPLS Label2 no se usa. Cuando se usa routing simétrico, el campo MPLS Label2 lleva el L3 VNI.

## EVPN y Routing

Ya estudiamos el flujo de paquetes en caso de routing de los paquetes overlay en "Illustrating VXLAN Bridging and Routing". Esta sección, como la de bridging, se enfoca en las partes específicas a EVPN. Al riesgo de repetirme ad nauseam, cuando hablamos de routing con EVPN, estamos hablando de routing del paquete que está debajo de la encapsulación—el paquete original recibido por el VTEP.

### Routing Centralizado Versus Distribuido

Discutimos dos opciones posibles para routing de los paquetes overlay en "Illustrating VXLAN Bridging and Routing": centralizado y distribuido. ¿Cuándo tiene sentido desplegar uno sobre el otro? El routing distribuido debería ser el enfoque preferido a menos que:

- Tengas muchos routers que no soportan RIOT y el costo de actualizar las cajas es prohibitivo. Agregar dos o más routers más nuevos que soporten RIOT y usar routing distribuido podría ser una solución más aceptable.
- Necesitas routing solo cuando sales del data center—por ejemplo, para tráfico norte-sur—así que usar los exit leaves como los routers hace el routing centralizado fácil. Esto también preserva el modelo recomendado de desplegar servicios como firewalls en exit leaves.

Si eliges desplegar routing centralizado, puedes elegir de algunos despliegues posibles. En el primer método, ambos routers están activos para todos los VNIs. En el segundo, cada uno está activo para un subconjunto de los VNIs y está configurado para estar en standby para los otros VNIs.

En el primer método, cuando ambos están activos para todos los VNIs, debes protegerte contra el riesgo de que cualquier paquete inundado resulte en paquetes routing duplicados. Para entender esto mejor, considera cuando server101 envía un paquete a su router de primer salto. Si leaf01 no conoce la dirección MAC del router, replicará el paquete a todos los VTEPs interesados en el VNI rojo (porque server101 está en la red roja). Si dos o más exit leaves están actuando como el router, todos ellos reciben una copia de este paquete inundado, y todos routearán el paquete, resultando en paquetes duplicados. Como se explicó anteriormente, esto puede causar problemas en algunos tipos de tráfico de red.

Usar un modelo como la dirección IP VTEP anycast con replicación de ingreso puede asegurar que solo una de las interfaces duales obtenga el paquete. Alternativamente, un protocolo como Virtual Router Redundancy Protocol (VRRP) puede asegurar que solo uno de ellos routee el paquete para una red. Una tercera manera de asegurar que solo uno de ellos routee un paquete es usar el modelo de designated forwarder descrito para bridging en "EVPN support for multihoming".

Mi recomendación es usar el modelo de IP VTEP anycast con replicación de ingreso debido a su simplicidad (no protocolos adicionales y configuración mínima).

El punto principal a considerar con routing distribuido es repensar las maneras en que servicios como firewalls y load balancers se despliegan. En el modelo de routing centralizado, los servicios se ubicaban en los border leaves. Si estos servicios se necesitan solo para tráfico dentro y fuera del data center, desplegar los servicios en los border leaves aún funciona. Pero si los servicios se necesitan para tráfico dentro del data center mismo, la mejor manera de desplegar los servicios es en cada host mismo. Otra manera de abordar el problema de servicios es vía el uso de VRFs, como se describe en "Services".

### Routing Simétrico Versus Asimétrico

"VXLAN and Routing: H1 to H6" cubrió los diferentes modelos de routing en EVPN: asimétrico y simétrico. La razón principal para elegir el modelo de routing asimétrico es si tienes preocupaciones de interoperabilidad. Todos los principales proveedores en el espacio de data center soportan el modelo simétrico. Juniper y Cumulus también soportan el modelo de routing asimétrico. Si estás desplegando routing centralizado, routing asimétrico es la elección natural. Si anuncias rutas no-EVPN como la ruta por defecto u otras rutas no relacionadas con MAC, entonces routing simétrico es la elección obvia. Recomiendo elegir el modelo simétrico de routing a menos que tengas razones específicas por las cuales no puedes usarlo.

### Anuncios de Ruta

Un anuncio EVPN RT-2 contiene la dirección IP asociada con una tupla {MAC, VNI}. Esta información se usa para poblar la tabla de routing. Pero hay casos para los cuales necesitamos una ruta resumida o una ruta para ser anunciada que ha sido aprendida como una ruta IP.

Considera donde la tabla de routing necesita ser poblada con la ruta por defecto que lleva al mundo exterior. Típicamente, los exit leaves anuncian esta ruta. Un nuevo tipo de ruta, RT-5, se introdujo para anunciar rutas IP. Las rutas IP no se anuncian automáticamente; deben ser configuradas. Las rutas IP siempre se anuncian con un L3 VNI. Cada dispositivo mapea el L3 VNI a un VRF local antes de poblar la tabla de routing.

También discutimos routing simétrico y asimétrico en "Illustrating VXLAN Bridging and Routing". El routing asimétrico funciona bien con anuncios RT-2. El routing simétrico necesita soporte adicional.

Hay tres piezas adicionales de información requeridas para routing simétrico: el VNI para usar entre los VTEPs de ingreso y egreso, la dirección IP next-hop (que es la dirección IP del VTEP de egreso), y la dirección MAC del router del VTEP de egreso. Estas necesitan ser transmitidas en algún mensaje BGP UPDATE. La dirección IP del VTEP de egreso siempre se lleva en el atributo NEXTHOP del anuncio BGP. El mensaje RT-2 tiene provisiones permitiéndole llevar las otras dos piezas de información.

RT-2 soporta llevar dos VNIs (o etiquetas Multiprotocol Label Switching [MPLS] en el estándar EVPN original). Con routing asimétrico, solo uno de los dos campos VNI se usa para anunciar el L2 VNI. Con routing simétrico, ambos campos VNI se usan, uno para L2 VNI y el otro para el tránsito o L3 VNI.

La ruta también necesita llevar la dirección MAC del VTEP de egreso, porque esta dirección se usa como la dirección MAC destino en el paquete interno. Esta dirección MAC se lleva como una nueva BGP Extended Community en el anuncio. Esta nueva comunidad extendida se llama la Router MAC Extended Community.

### El Uso de VRFs

En EVPN, se asume que el routing ocurre dentro del contexto de un VRF. Se asume que la tabla de routing underlay está en la tabla de routing por defecto o global, mientras que se asume que la tabla de routing overlay está en una tabla de routing específica del VRF. Es posible tener routing asimétrico (discutido en "Illustrating VXLAN Bridging and Routing") trabajar sin el uso de VRFs. Pero los VRFs son necesarios si los endpoints tienen que comunicarse al mundo externo, porque los anuncios RT-5 están involucrados. Los anuncios RT-5 siempre ocurren en el contexto de un VRF: el L3 VNI señalado en el anuncio. Así, para preservar un modelo de routing uniforme, recomiendo fuertemente siempre usar VRFs con routing EVPN.

## Desplegando EVPN en Redes Grandes

Como hemos aprendido, excepto por RT-5, las rutas en una red EVPN son en gran parte rutas /32. Esto está bien en redes Clos típicas de dos niveles que escalan a aproximadamente 50,000 a 80,000 endpoints. (Ese número es más mi zona de comodidad para un dominio de falla único en empresas que una limitación de hardware o software; no es específico del proveedor.) Sin embargo, cuando las redes se vuelven más grandes y nos movemos a redes Clos de tres niveles, la falta de resumización comienza a afectar el despliegue.

Esta inhabilidad para resumir afecta no solo qué tan grandes se vuelven las tablas de forwarding, sino también el número de nodos a los cuales la replicación de ingreso necesita replicar y el número total de VNIs en el sistema. Todo esto afecta negativamente la robustez del sistema completo. Si una falla sistémica puede derribar la red completa o renderizarla menos adaptable de lo que necesitas que sea, debes reconsiderar el diseño. Por estas razones, no creo que un Clos de dos niveles con más de 128 leafs pueda ser robusto. Para redes más grandes, recomiendo altamente un diseño Clos de tres niveles.

Una red Clos de tres niveles que proporciona meramente conectividad L3 no puede ser directamente adaptada a una red EVPN. Esto es debido a la respuesta a la pregunta: ¿Dónde resumes? No podemos resumir en la capa spine dentro de cada pod (ver "Route Summarization in Clos Networks"). En un Clos L3 puro, cada rack ya resume todas las subredes localmente adjuntas, porque una subred puede estar adjunta solo a un leaf único (o par de leafs) y así la red puede escalar más efectivamente que con EVPN que anuncia direcciones de endpoint (rutas /32 o /128). Hacer del super-spine el punto de resumización derrota el diseño primario de una red Clos, que es escalar la red esparciendo la carga a los bordes, no succionarla hacia el centro de la red. La escala y complejidad de diseño y funcionalidad de los super-spines se vuelve bastante grande. Además, proporcionar servicios como firewalls para tráfico dentro y fuera de pods se vuelve difícil en este diseño.

Para preservar la distribución eficiente de tareas en la red, recomiendo agregar pod exit leaves, usándolos como los puntos de resumización y como ubicaciones para conectar servicios a nivel de pod como firewalls. Cada pod ahora es bastante auto-contenido, como se muestra en la Figura 16-10.

![Figura 16-10. Despliegue EVPN con redes de tres niveles](imagen)

Déjame decir primero que si esto te parece una red Clos de cuatro niveles, no lo es. Solo he cambiado la posición de los exit leaves en la figura de estar junto a los otros leafs a estar arriba, principalmente para que quepa en la pantalla.

En esta red, los exit leaves principalmente resumen las rutas de prefijo específicas al pod, lo anuncian a los super-spines, y anuncian una ruta por defecto al pod. Los exit leaves reciben rutas de prefijo de los otros pods del super-spine.

¿Cómo maneja este modelo el caso donde un VNI abarca múltiples pods? Los exit leaves en un pod no pueden resumir para esos VNIs. Además, el manejo BUM tiene que lidiar con enviar paquetes a través de pods. Esto complica el procesamiento multicast aún más para grupos que se estiran a través de pods porque estos grupos tienen que encontrar un RP más óptimo que el RP para grupos restringidos a un pod. Aunque las soluciones siempre son posibles, mi recomendación es evitar VNIs estirados tanto como sea posible debido a los estreses adicionales que traen.

## Resumen

En este capítulo, cubrimos las piezas importantes para desplegar EVPN, así como el plano de control para virtualización de red. Este capítulo, en combinación con el forwarding de paquetes descrito en "Illustrating VXLAN Bridging and Routing", establece las bases para entender la teoría detrás del despliegue de virtualización de red en el data center. En el siguiente capítulo, discutimos la configuración real de EVPN.

---

**Notas al pie:**

1. Ay, el blog ya no está disponible.
2. Otro nombre común para VTEP es NVE.