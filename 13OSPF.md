# CAPÍTULO 13.
# Implementación de OSPF

*"Fue una invención de 20 minutos... Lo diseñé sin lápiz ni papel. Sin lápiz ni papel te ves obligado a evitar todas las complejidades evitables."*
—Edsger Dijkstra

Este capítulo comienza con los detalles reales de implementación en una topología Clos: aquí es donde la goma del link-state se encuentra con el camino de OSPF. Exploramos la configuración del protocolo de enrutamiento OSPF para su uso en una topología Clos. Elegí OSPF porque dentro del centro de datos es más popular que su primo mayor y mejor diseñado, IS-IS. Ambos protocolos, sin embargo, utilizan el algoritmo de ruta más corta—inventado por el científico informático holandés Edsger Dijkstra—para construir la tabla de enrutamiento. Como él afirma en la cita inicial, es un algoritmo simple y elegante y la causa de gran parte de su fama.

El objetivo de este capítulo es ayudar a los ingenieros de redes a determinar la configuración ideal de OSPF para sus redes. Este capítulo debería ayudar a responder las siguientes preguntas:

- ¿Cuándo es útil OSPF en el centro de datos?
- ¿Cuáles son los principios de diseño clave para configurar OSPF?
- ¿Cuáles son las diferencias entre OSPFv2 y OSPFv3, y cómo debo usarlos?
- ¿Cómo configuro OSPF en mi stack de enrutamiento?
- ¿Cómo configuro OSPF en servidores, por ejemplo, para proporcionar un entorno enrutado para contenedores?
- ¿Cómo uso OSPF para ayudar a actualizar el software del router?

Comenzamos describiendo los problemas que necesitamos resolver. Luego mapeamos estos problemas en conceptos OSPF que los abordan, antes de finalmente describir la configuración real. Si ya estás versado en OSPF, puedes omitir la sección sobre conceptos OSPF. Hay varios libros que describen el funcionamiento interno de OSPF en gran detalle. En este capítulo, introducimos solo aquellos conceptos relevantes para los problemas en cuestión y proporcionamos una breve introducción al protocolo. Como se describió en el Capítulo 12, el nuevo ethos de diseño de red debe ser tan simple como sea posible. Además, la topología Clos es una topología regular y, por lo tanto, no deberías necesitar algunas de las partes más complicadas de OSPF. Por ejemplo, no nos molestaremos en estudiar enlaces virtuales OSPF o elección de router designado en este capítulo, porque no se usan en una topología Clos.

Los ejemplos utilizados en este capítulo emplean la suite de enrutamiento de código abierto, FRR, principalmente debido a mi familiaridad con ella. También la uso porque en el espíritu del diseño cloud native, FRR es una suite de enrutamiento de código abierto. Sin embargo, también muestro cómo se verán las configuraciones equivalentes en un equipo Cisco o Arista.

## ¿Por qué OSPF?

BGP es el protocolo de enrutamiento más popular utilizado dentro del centro de datos. ¿Por qué entonces alguien consideraría OSPF? ¿En qué escenarios es apropiado OSPF y en cuáles no?

OSPF es en realidad la opción más familiar para los administradores de red empresarial para usar como protocolo de enrutamiento. BGP está envuelto en el mito de que es muy complejo (aunque en su núcleo, en mi opinión, BGP es mucho más simple que OSPF), y sus usuarios son principalmente los administradores que tratan con el backbone o el lado WAN de una red empresarial.

OSPF pertenece a una clase de protocolos llamados Interior Gateway Protocol (IGP), y es el IGP más popular al momento de escribir esto. Por lo tanto, la razón principal por la que las personas eligen OSPF sobre BGP es porque están más familiarizados con él.

OSPF también se usa a veces en lugar de BGP para construir la red underlay en soluciones de virtualización de red como EVPN. Fuera de FRR, no muchos stacks de enrutamiento propietarios o de código abierto soportan el uso limpio y eficiente de una sola sesión BGP con un vecino para hacer tanto redes overlay como underlay. El modelo tradicional, proveniente del mundo de proveedores de servicios, es usar un IGP para configurar la red underlay, y BGP para configurar la red overlay. Los administradores de red más familiares con este modelo a menudo recurrirán a OSPF. En este caso, usan OSPFv2 en lugar de OSPFv3, porque la mayoría de las redes VXLAN usan un underlay IPv4 exclusivamente.

A medida que el tamaño de la red aumenta, y/o el número de prefijos a ser anunciados aumenta, BGP se convierte en el protocolo de enrutamiento de referencia. Para anunciar menos de 32,000 prefijos, OSPF es una buena opción como protocolo de enrutamiento. Dicho esto, conozco el uso de OSPF en un centro de datos sustancialmente grande, aunque el número de prefijos anunciados está dentro de los límites descritos.

Como se discutió en el Capítulo 5, OSPF ejecuta un protocolo separado para IPv4 (llamado OSPFv2 o simplemente OSPF) e IPv6 (llamado OSPFv3). Si tu red usa solo IPv4, OSPF es adecuado. Cuando agregas IPv6, el modelo más común es usar tanto protocolos OSPFv2 como OSPFv3 para administrar la red. Si tu proveedor de red soporta ejecutar solo OSPFv3 con soporte multiprotocolo, recomiendo usar eso en lugar de ejecutar tanto OSPFv2 como OSPFv3 porque tal elección te da un punto único para configurar, solucionar problemas y entender tu red.

## Los Problemas a Abordar

La Figura 13-1 ilustra dos arquitecturas básicas de red Clos que usamos para ejemplos.

[La figura mostraría las topologías Clos de dos y tres niveles]

Como se describió en el Capítulo 5, si usas un protocolo de enrutamiento link-state, todos los routers en un dominio de enrutamiento conocen la información de estado de enlace local de cada otro router en el dominio. La ruta a todos los destinos se calcula usando esta información de estado de enlace. Debido a que un router puede ser preciso en el conocimiento de su estado de enlace local, usar este conocimiento para calcular rutas de reenvío permite que una red converja rápidamente a un estado estable en caso de fallas de enlaces o nodos.

En este capítulo, usamos OSPF para habilitar enrutamiento en las topologías mostradas en la Figura 13-1. El problema se divide en lo siguiente:

- Configurar OSPF para IPv4
- Configurar OSPF para IPv6
- Configurar OSPF en el servidor
- Configurar OSPF con VRF

### Determinando Dominios de Inundación de Estado de Enlace

Un router se comunica solo con sus vecinos configurados. En la Figura 13-1(a), por ejemplo, L1 intercambia información solo con los routers spine, S1 hasta Sm. Para asegurar que cada router en la red tenga la información local sobre cada otro router, un router debe propagar la información recibida de un vecino a todos sus otros vecinos. Por lo tanto, S1 propaga la información de L1 sin modificar a todos sus vecinos, L2 hasta Ln. Este proceso de reenviar información de enrutamiento sin modificar recibida de un router a otros vecinos se llama **flooding** en la terminología OSPF.

En redes grandes, almacenar el estado de enlace de cada router en la red puede ocupar mucha memoria en cada nodo. Por lo tanto, todos los protocolos link-state restringen la propagación de información no modificada a través del dominio de enrutamiento dividiendo el dominio en segmentos o grupos más pequeños. OSPF usa el término **áreas** para describir este segmento más pequeño. El alcance del flooding está limitado a un área contigua. Cada interfaz de router se asigna a un área. Diferentes interfaces de router pueden asignarse a diferentes áreas.

OSPF soporta dos niveles o jerarquías. El **área backbone** es el nivel superior de la jerarquía de enrutamiento y es el área primaria. Cada dominio de enrutamiento OSPF, sin importar cuán trivial sea, debe tener un área backbone. El segundo nivel en la jerarquía se llama **área no-backbone**. Puede haber múltiples áreas no-backbone, pero solo un área backbone única. Múltiples áreas no-backbone se conectan entre sí a través del área backbone. El área backbone no puede ser particionada; es decir, tiene que ser un segmento contiguo. En otras palabras, OSPF no funcionará si el tráfico de una parte del área backbone tiene que atravesar un área no-backbone para llegar a otra parte del área backbone.

El área se identifica por un número de 32 bits que puede escribirse como una cadena de un solo dígito como 0 o 1, o una cadena decimal punteada IPv4 como 0.0.0.1. El área backbone tiene el identificador de área de 0 o 0.0.0.0.

La primera pregunta para nuestra red de muestra es mapear las áreas OSPF a las topologías mostradas en la Figura 13-1. En la Figura 13-1(a), este mapeo es simple porque OSPF se ejecuta solo entre los routers: todos los enlaces inter-router están en el área backbone. En la Figura 13-1(b), las opciones posibles son ejecutar un área única a través de toda la red, o crear un área separada para cada pod y un área backbone a través de los pods; en otras palabras, entre los routers spine y super-spine. En el último caso, el área backbone cubre los routers spine y los routers super-spine, y cada pod está en un área no-backbone.

### OSPF Numerado vs No Numerado

El modelo de implementación OSPFv2 más común asume que la interfaz en cada extremo de un enlace OSPF está numerada; por ejemplo, cada extremo del enlace se asigna una dirección IP válida. Más específicamente, se les asignan direcciones IP de la misma subred. Típicamente, esta dirección es de la subred /30 o /31 en el caso de IPv4. Debido a que las direcciones se comparten solo entre los dos extremos de un solo enlace, recomiendo el uso de /31 para evitar desperdiciar direcciones IPv4. En los días iniciales de la desagregación de redes, cuando el silicio de switching merchant tenía tablas de enrutamiento pequeñas, los operadores de red pioneros apagaron la publicidad para estas rutas solo de interfaz. IPv6 introdujo direcciones link-local (direcciones que comienzan con fe80) para manejar específicamente tales escenarios.

Como se discutió en el Capítulo 5, las interfaces no numeradas hacen por una tabla de enrutamiento más pequeña, un vector más pequeño para ataques de seguridad, y menos agitación en la tabla de enrutamiento cuando los enlaces o nodos suben o bajan. Además, como discutimos en el Capítulo 10, automatizar la asignación de direcciones IP en interfaces es doloroso sin recurrir a la programación. Evitar el uso de direcciones IP de interfaz sería, por lo tanto, algo bueno.

OSPFv2 ha soportado interfaces no numeradas desde su inicio temprano. En OSPFv2, si una interfaz tiene una dirección /32, se trata como una interfaz no numerada. Típicamente, esta dirección /32 es la de la interfaz loopback. Para anunciar esta dirección más allá de los vecinos, necesitas agregar esta dirección a la interfaz loopback (o cualquier otra interfaz que no baje, como la interfaz VRF maestra en Linux). Así, con OSPFv2 no numerado, asignamos la IP del loopback a cada enlace en el que queremos ejecutar OSPF. Este uso de una dirección única, independiente de lo que esté en el otro lado, simplifica vastamente la automatización de redes.

Lamentablemente, fuera de FRR, la mayoría de los stacks de enrutamiento de red no soportan OSPFv2 no numerado. La falta de soporte para esta característica vastamente útil y simple en stacks de enrutamiento tradicionales es un ejemplo de por qué los operadores de red hiperscale consideraban las redes difíciles de manejar.

### Soporte para IPv6

Como se mencionó anteriormente, el soporte IPv6 requirió una revisión completa de OSPF y resultó en un nuevo protocolo llamado OSPFv3. El resultado de esto es que la mayoría de los stacks de enrutamiento tienen dos implementaciones separadas de OSPF: la original implementando OSPFv2, y una nueva implementando OSPFv3. Aún con esto, menos implementaciones soportaban tanto IPv4 como IPv6 sobre OSPF. Cisco NX-OS y Juniper lo han soportado por un tiempo, y Arista agregó soporte para esto en su versión 4.17.0F. FRR no soporta múltiples familias de direcciones con OSPFv3. La suite de enrutamiento de código abierto, BIRD, no solo soporta múltiples familias de direcciones con OSPFv3, sino que incluso usa una base de código única para soportar tanto OSPFv2 como v3.

Debido a que este capítulo usa FRR como la suite de enrutamiento básica para la cual mostramos la configuración, usamos el modelo de múltiples protocolos para mostrar soporte para IPv6. Incluimos un ejemplo para mostrar cómo hacer la misma configuración usando NX-OS de Cisco.

### Soporte para VRFs

OSPFv2 y v3 soportan VRF, específicamente ejecutando instancias separadas del protocolo, una por VRF. En FRR, solo OSPFv2 soporta VRF a partir de la versión 7.0. El uso de VRFs con OSPF no es muy común. Cuando se usa para construir el underlay en EVPN, el underlay se ejecuta en el VRF predeterminado.

### Requisitos para Ejecutar OSPF en Servidores

Algunos operadores de red quieren ejecutar una red puramente enrutada, comenzando desde los endpoints. Por ejemplo, los operadores que implementan Kubernetes encuentran más simple simplemente ejecutar un protocolo de enrutamiento en el host para anunciar direcciones de contenedores individuales o pod así como direcciones de servicio de Kubernetes. Estos operadores manejan conexiones desde los servidores a múltiples switches a través de ECMP en lugar de una solución L2 como bonding.

La mayoría de las veces, me he encontrado con operadores usando BGP en tal escenario. Kuberouter, el módulo de red Kubernetes que maneja el enrutamiento, usa BGP también. Pero he conocido varios operadores usando OSPF en tal escenario. Usar OSPF en servidores plantea las siguientes preguntas adicionales:

**¿Cómo defines áreas, dado que los servidores agregan otra capa de jerarquía?**

Con servidores ejecutando OSPF, en una topología Clos de dos niveles como la mostrada en la Figura 13-1(a), los servidores se asignan a un área no-backbone. En una topología Clos de tres niveles, los servidores se asignan al área no-backbone y todos los routers desde las hojas hasta los super-spines se asignan al área backbone. Con FRR, también es posible usar OSPF multi-instancia para ejecutar dos instancias separadas de OSPF en los routers spine del pod. Una instancia (un proceso OSPF separado en el caso de FRR) se usa para conectar servidores, hojas y spines. Una segunda instancia se usa para conectar los spines y los super-spines. Puedes redistribuir las rutas aprendidas de una instancia de OSPF en la otra.

**¿Cómo aseguras que los servidores estén protegidos de la charla de los protocolos link-state?**

Los protocolos link-state pueden ser bastante charlatanes en su esfuerzo por actualizar la red de cambios en la información de estado local de cada router en el área. Un servidor con solo una salida al mundo externo tiene poca necesidad de estar al tanto de todas estas actualizaciones. OSPF define un área no-backbone como siendo un área totalmente stub para proteger a los routers en un área del conocimiento sobre cambios en el resto de la red. Al colocar los servidores en tal área, pueden ser protegidos de ver fluctuaciones en otras partes de la red. Esto también previene que los servidores tengan una tabla de enrutamiento grande o lidiar con la sobrecarga del protocolo de ejecutar OSPF.

## Tipos de Rutas OSPF

En esta sección, profundizamos en algunos detalles OSPF que nos ayudarán a entender cómo OSPF construye el mundo y las implicaciones de tal construcción para nuestras topologías Clos en la Figura 13-1. Para entender cómo OSPF construye el mundo, consulta la Figura 13-2.

[La figura mostraría la topología de muestra para ilustrar conceptos OSPF]

En redes enrutadas, un Sistema Autónomo (AS) representa una colección autónomamente administrada de redes. Por ejemplo, la red empresarial de una sola organización se considera un AS. En la Figura 13-2, toda la red en la caja punteada grande es un AS.

Como se definió anteriormente, en OSPF, cada interfaz de un router puede pertenecer a un área diferente. El área backbone del AS en la Figura 13-2 consiste en las interfaces entre los routers R1 y R4 mostrados en el rectángulo encuadrado superior. El Área 1 consiste en los cuatro routers R11 hasta R14 y sus conexiones a R3 y R4. El Área 2 consiste en un solo router R21 y su conexión a R4.

R1 y R2 están conectados al mundo externo, que hemos simplificado a una mancha. En realidad, R1 podría estar más cerca de algunos destinos en el mundo externo que R2, y similarmente, R2 podría estar más cerca de algunos destinos externos que R1. Así que preferiblemente, R3 (y R4) enviará a R1 tráfico que termine más cerca de R1, y otro tráfico a R2 que termine más cerca de R2.

A menudo en tales redes, R1 y R2 ejecutan múltiples protocolos de enrutamiento. R1 y R2 ejecutan OSPF hacia los routers internos al AS: R3 y R4. R1 y R2 también típicamente usan BGP para comunicarse con routers fuera del AS. Al ejecutar ambos protocolos, R1 y R2 pueden unir sin problemas el mundo externo con el interno. Usan BGP para aprender sobre destinos en el mundo externo y para anunciar sobre los destinos en su propio AS. Usan OSPF para aprender sobre los destinos internos a este AS y para informar a la red interna sobre los destinos externos.

En redes pequeñas, R1 y R2 pueden configurarse estáticamente con una ruta predeterminada apuntando al router de siguiente salto en el mundo externo, y los routers externos pueden configurarse estáticamente con una sola subred (o muy pocas subredes) que cubra toda la red interna. En tales casos, los routers aún necesitan anunciar en OSPF la ruta predeterminada que ha sido configurada estáticamente. Así, los protocolos de enrutamiento necesitan la capacidad de anunciar sobre rutas pobladas por medios diferentes a OSPF mismo (como programadas estáticamente o vía BGP).

Anunciar rutas aprendidas vía un protocolo en otro protocolo se llama **redistribuir rutas**. Redistribuir rutas también se aplica a rutas aprendidas estáticamente (administrativamente). En OSPF, las rutas redistribuidas se refieren como **rutas externas** porque fueron aprendidas externas a OSPF. En contraste, las rutas aprendidas entre los routers en las áreas de un AS se llaman **rutas internas** porque fueron aprendidas vía OSPF. OSPF llama a R1 y R2 **Routers de Borde de Sistema Autónomo (ASBRs)** porque son el borde entre este AS y el mundo externo. OSPF generaliza este concepto y llama a cualquier router que anuncia rutas externas un ASBR. Así, si R13 redistribuye una ruta estática o una ruta conectada, R13 es un ASBR aunque sea parte del mismo AS.

Las rutas aprendidas vía OSPF por R1 y R2 serán anunciadas al mundo externo, porque así es como el mundo sabe cómo comunicarse con esta red. Esos anuncios típicamente ocultarán los detalles de la red interna y anunciarán solo rutas resumidas. Por ejemplo, si la red interna toma una subred /24 y la divide en dos subredes /25 entre las áreas 1 y 2, R1 y R2 anunciarán solo la subred /24, no las subredes individuales /25.

R3 y R4 tienen enlaces en más de un área. Están conectados al área backbone (vía enlaces a R1 y R2) y al área no-backbone 1 (vía enlaces a R11 y R12). Adicionalmente, R4 está conectado al área no-backbone 2 (vía enlaces a R21). OSPF llama a R3 y R4 **Routers de Borde de Área (ABRs)**. Los routers en el área 1 aprenden sobre las rutas de los demás vía flooding OSPF normal dentro del área 1. También aprenden sobre las rutas de R21 y potencialmente las rutas externas vía R3 y R4.

Las rutas aprendidas dentro de un área se llaman **rutas intra-área**, mientras que las rutas aprendidas de un ABR se llaman **rutas inter-área**. Las rutas externas aprendidas vía un ABR siguen siendo rutas externas. Cuando calcula rutas, el algoritmo de OSPF elige rutas intra-área sobre rutas inter-área, y ambas sobre rutas externas. En el caso de redes Clos, la preferencia de rutas intra-área sobre rutas inter-área es irrelevante porque dos áreas no están conectadas. Por ejemplo, en la Figura 13-2, el tráfico entre las áreas tiene que pasar por R3 y R4.

### La Complejidad de la Stubbiness

Las rutas inter-área y externas son información adicional para almacenar y procesar para un router OSPF. En tiempos antiguos, muchos routers no podían manejar mucha información, ya sea porque tenían memoria más pequeña o CPUs de baja potencia. Tales routers de baja potencia se usan incluso hoy en lugares como oficinas sucursales, donde no procesan ninguna información sobre el mundo externo excepto la ruta a todo lo que no sea local a la sucursal. Tales routers necesitan solo una ruta predeterminada simple que los lleve fuera de la oficina sucursal. Los servidores pueden considerarse equivalentes a routers de baja potencia o sucursales, en el sentido de que necesitan solo una ruta predeterminada única que los lleve a cualquier otro lugar excepto a ellos mismos.

OSPF define múltiples tipos de área no-backbone para abordar estas condiciones. Cuando un ABR anuncia solo la ruta predeterminada como una forma de llegar a todo fuera del área, el área se llama **área totalmente stub**. Para mantener el cálculo simple, esta ruta predeterminada se anuncia como una ruta inter-área. Las reglas bastante desordenadas de OSPF prohíben que tal área anuncie cualquier ruta externa. En otras palabras, no puedes usar el comando redistribute para redistribuir rutas en los routers dentro de un área totalmente stub.

Debido a que esto es muy restrictivo y problemático en muchos casos, Cisco introdujo un nuevo tipo de área stub llamada **área not-so-stubby (NSSA)**. La estructura LSA inflexible de OSPFv2 hizo esta operación bastante simple en un desorden complejo en un ABR. Un ASBR en un área stub anuncia rutas externas vía un LSA de tipo 7. Los ABRs de tal área convierten las rutas tipo 7 en las rutas tipo 5 bien entendidas para el consumo de todos los demás.

El resultado de todo esto para un operador de red ejecutando OSPF en servidores es poner los servidores en un área totalmente stub y no usar redistribución de rutas. Alternativamente, puedes definir el área como NSSA, pero lleva a desórdenes innecesarios cuando necesitas solucionar problemas.

## Temporizadores OSPF

Como cualquier otro protocolo, OSPF tiene temporizadores que afectan la convergencia y varios otros aspectos del funcionamiento de OSPF. Un buen stack de enrutamiento debe proporcionar valores predeterminados sensibles para un entorno dado para que usualmente no tengas que preocuparte por configurar estos temporizadores. FRR, por ejemplo, establece valores predeterminados para varios entornos en los que se implementa. Uno de estos entornos es un centro de datos. Sin embargo, es útil entender los varios temporizadores que OSPF usa y cómo determinar sus valores:

**Hello Interval**
Este es el temporizador keepalive de OSPF; determina qué tan seguido OSPF envía paquetes a sus vecinos para indicar que está vivo. Típicamente, se establece en 10 segundos. Si hay cables defectuosos, como cables unidireccionales, este temporizador puede derribar el peering OSPF y permitir que la red enrute alrededor de tales cables. La otra razón para este temporizador es asegurar que el proceso OSPF mismo no haya muerto.

Establecer este temporizador en un valor bajo fuerza al proceso OSPF a procesar los paquetes keepalive de todos los pares a una tasa bastante rápida, lo que agrega a la carga de CPU. Por defecto, los administradores usan Bidirectional Fault Detection (BFD) para atrapar cables defectuosos, así que la única razón para usar un valor más bajo para el temporizador Hello es atrapar procesos con errores. Asumiendo que estás tratando con un buen stack de enrutamiento, dejar este valor en su predeterminado es mejor.

**Dead Interval**
Esta es la cantidad de tiempo a esperar antes de declarar que el par está muerto. Típicamente se establece en cuatro veces el Hello Interval. En otras palabras, cuatro paquetes Hello consecutivos deben perderse para que un par derribe un peering. Este temporizador asegura que un par se declare muerto solo después de cuatro ventanas consecutivas de intervalo hello. Si uno o dos paquetes hello se pierden debido a caída de paquetes o porque el proceso estaba ocupado con algo como cálculo SPF, los pares no declararán muerto a un router. El valor predeterminado es 40 segundos y, como con el Hello Interval, el predeterminado es un valor fino. Si cambias el Hello Interval, cambia este temporizador también para mantener la razón deseada de fallas.

**Retransmit Interval**
Esta es la cantidad de tiempo a esperar por un reconocimiento de un paquete que contiene información de estado de enlace antes de retransmitirlo. Ejemplos de tales paquetes incluyen paquetes LSA, paquetes Link-State Request, y paquetes Database Description. El valor predeterminado es cinco segundos. Este es otro temporizador mejor dejado en su valor predeterminado. Aumenta esto si estás haciendo peering con un router de baja potencia que toma mucho más tiempo para procesar y reconocer paquetes de estado de enlace.

**Transmit Delay**
Cada paquete LSA OSPF contiene la edad del paquete. Hay una edad máxima asociada con el LSA, y si la edad del LSA excede este valor máximo, el LSA se elimina y las rutas se recomputan. Para mantener la edad LSA precisa, cada router OSPF incrementa la edad del LSA por una cantidad configurada para dar cuenta del retraso de procesamiento y propagación por el router. Esta cantidad configurada se gobierna por el temporizador Transmit Delay. Por defecto, esto se establece en un segundo, y recomiendo dejar el valor en el predeterminado.

**SPF Computation Timers**
OSPF usa un conjunto de temporizadores para decidir el tiempo óptimo para comenzar a recomputar rutas después de aprender sobre un cambio en el estado de la red. Recomputar rutas puede ser computacionalmente intensivo, especialmente en redes grandes. Además, en los días cuando OSPF fue diseñado, los routers tenían CPUs comparativamente débiles comparados con los modernos, así que los implementadores OSPF querían optimizar la recomputación. La optimización requería lograr un equilibrio entre esperar demasiado después de aprender sobre un cambio (como cuando un router sube o baja) y no esperar lo suficiente para dejar que los cambios se acumulen. Los stacks de enrutamiento tradicionales solían esperar 200 ms (llamado el temporizador SPF delay) desde el momento de recibir el primer cambio para comenzar a calcular las rutas. Las ejecuciones subsecuentes retrasarían la recomputación por hasta 10 segundos (llamado el temporizador max SPF hold), aumentando en incrementos de un segundo (llamado temporizador hold) si los cambios continuaban siendo recibidos.

Un algoritmo más nuevo, llamado SPF incremental, ahora se usa para recomputar solo las rutas que están afectadas en lugar de toda la red. Así que FRR cambia los predeterminados a ser 0 para el temporizador SPF delay, 5 segundos para el temporizador max SPF hold, y 50 ms para el temporizador hold. En la era de CPUs más rápidas y soporte para SPF incremental, estos temporizadores disminuidos parecen sensibles. A menos que tengas una razón para cambiar estos valores, recomiendo dejarlos solos.

Los vecinos de peering deben tener los mismos temporizadores Hello Interval y los mismos temporizadores Dead Interval. De otra manera, OSPF se rehúsa a establecer la relación de peering entre esos vecinos.

Además de estos temporizadores, OSPF tiene un grupo de otros temporizadores, como uno que limita qué tan rápido puedes enviar LSAs al vecino para evitar abrumarlo en presencia de un gran número de actualizaciones. Recomiendo dejar todos estos temporizadores solos.

## Estados OSPF

La Tabla 13-1 presenta una breve descripción de los estados OSPF cuando una interfaz está tratando de establecer una sesión de enrutamiento OSPF en una interfaz. Asumo interfaz punto a punto. Los estados listados aquí son útiles para solucionar problemas de sesiones de peering OSPF que no suben.

| Estado | Significado |
|--------|-------------|
| One-way | El nodo ha enviado un Hello en la interfaz |
| Two-way | El nodo ha enviado y recibido un Hello en la interfaz |
| ExStart | El nodo está negociando con el par sobre cómo intercambiar la base de datos de estado de enlace |
| Exchange | Los dos pares están sincronizando la base de datos de estado de enlace del otro |
| Full | Los pares han sincronizado completamente la base de datos de estado de enlace entre sí |

## Diseccionando una Configuración OSPF

En esta sección, examinamos la configuración real de OSPF en los varios escenarios que describimos al inicio de este capítulo. En el proceso, también consideramos los efectos del estilo de configuración y elección de diseño en la automatización de redes. Los comandos OSPF cubiertos en esta sección son los siguientes:

- `ospf router-id router-id` y `ospf6 router-id router-id`
- `ip ospf area area` e `interface ifname area area`
- `ip ospf network point-to-point` e `ipv6 ospf6 network point-to-point`
- `area area stub no-summary`
- `area area range prefix`
- `max-metric` y `stub-router`
- `passive-interface` e `ipv6 ospf6 passive-interface`
- `network prefix area area`
- `redistribute connected`

### Configuración para Leaf-Spine en una Topología Clos de Dos Niveles: IPv4

Veamos ahora dos formas de escribir configuraciones OSPF numeradas. Al hacerlo, quedará claro que el modelo numerado, que es el más común, no es conducente a la automatización de redes. Progresamos gradualmente hacia el modelo no numerado, incluyendo un fragmento de Ansible, para automatizar la configuración.

Para nuestros ejemplos en esta sección, usamos la arquitectura de red en la Figura 13-3, pero restringimos nuestro foco a leaf01 y spine01 por brevedad. Las direcciones IP dentro de cada router son las direcciones IP de loopback del router. Los servidores están conectados como una red puenteada a su router leaf asociado. La subred del puente se muestra en la Figura 13-3 junto con las direcciones IP individuales de cada una de las interfaces en el puente.

[La figura mostraría la configuración OSPF de interfaz numerada de muestra]

El Ejemplo 13-1 muestra cómo la mayoría de las personas que he encontrado configuran OSPF. Las direcciones IP de las interfaces se especifican junto con el área a la que están asignadas.

**Ejemplo 13-1. Estilo común de configuración OSPF**

```
! Configuración para spine01
!
interface lo
  ip address 10.0.0.21/32
!
interface swp1
  ip address 10.127.0.0/31
  ip ospf bfd
!
interface swp2
  ip address 10.127.0.2/31
  ip ospf bfd
!
interface swp3
  ip address 10.127.0.4/31
  ip ospf bfd
!
interface swp4
  ip address 10.127.0.6/31
  ip ospf bfd
!
router ospf
  ospf router-id 10.0.0.21
  network 10.127.0.0/31 area 0
  network 10.127.0.2/31 area 0
  network 10.127.0.4/31 area 0
  network 10.127.0.6/31 area 0
  redistribute connected

! Configuración para leaf01
!
interface lo
  ip address 10.0.0.11/32
!
interface swp1
  ip address 10.127.0.1/31
  ip ospf bfd
!
interface swp2
  ip address 10.127.1.1/31
  ip ospf bfd
!
! Esta siguiente declaración es para la subred de servidores
!
interface vlan10
  ip address 172.16.0.1/24
!
router ospf
  ospf router-id 10.0.0.11
  network 10.127.0.1/31 area 0
  network 10.127.1.1/31 area 0
  redistribute connected
```

Los problemas con esta configuración, básica como es, incluyen lo siguiente:

- La configuración no es fácil de automatizar, porque la configuración de cada nodo se ve diferente. La configuración de spine01 se verá diferente de la de los otros spines, la configuración de leaf01 se verá diferente de todas las otras hojas, y así sucesivamente.

- Los errores son fáciles en esta configuración porque estamos duplicando la dirección IP en la especificación de la interfaz y en la declaración network.

- Los errores no pueden atraparse fácilmente (como por inspección visual) porque probablemente provienen de las interacciones entre múltiples líneas, así que múltiples piezas de información necesitan ser verificadas.

- OSPF toma tiempo adicional para intercambiar rutas porque los enlaces no se declaran como enlaces punto a punto. Por defecto, OSPF asume que el enlace entre los routers es un enlace puenteado con más de dos routers en el enlace. Esto causa que OSPF ejecute lo que se llama la elección de Router Designado, que es innecesaria en este escenario y agrega al tiempo que toma intercambiar información.

- Redistribuir información conectada meramente duplica toda la información de direcciones IP de interfaz, porque ya intercambiamos esa información vía la declaración network. Si muchas VLANs están enrutadas, usar redistribute connected es una forma fácil de escapar de tipear muchas líneas en la configuración. Pero este ahorro de trabajo viene al costo de duplicar alguna información de ruta, agregando algo de tiempo (aunque sea mínimo) al paso de cálculo de ruta.

El primer paso para arreglar la información es reemplazar la configuración anterior con el equivalente mostrado en el Ejemplo 13-2.

**Ejemplo 13-2. Una configuración OSPF numerada más limpia**

```
! Configuración para spine01
!
interface lo
  ip address 10.0.0.21/32
  ip ospf area 0
!
interface swp1
  ip address 10.127.0.0/31
  ip ospf network point-to-point
  ip ospf area 0
  ip ospf bfd
!
interface swp2
  ip address 10.127.0.2/31
  ip ospf network point-to-point
  ip ospf area 0
  ip ospf bfd
!
interface swp3
  ip address 10.127.0.4/31
  ip ospf network point-to-point
  ip ospf area 0
  ip ospf bfd
!
interface swp4
  ip address 10.127.0.6/31
  ip ospf network point-to-point
  ip ospf area 0
  ip ospf bfd
!
router ospf
  ospf router-id 10.0.0.21
  passive-interface lo

! Configuración para leaf01
!
interface lo
  ip address 10.0.0.11/32
  ip ospf area 0
!
interface swp1
  ip address 10.127.0.1/31
  ip ospf network point-to-point
  ip ospf area 0
  ip ospf bfd
!
interface swp2
  ip address 10.127.1.1/31
  ip ospf network point-to-point
  ip ospf area 0
  ip ospf bfd
!
! Esta siguiente declaración es para la subred de servidores
!
interface vlan10
  ip address 172.16.0.1/24
  ip ospf area 0
!
router ospf
  ospf router-id 10.0.0.11
  passive-interface default
  no passive-interface swp1
  no passive-interface swp2
```

Podrías notar que esta configuración es bastante más simple que la versión anterior; específicamente:

- No duplicamos la información de direcciones de interfaz en declaraciones network.
- Declaramos las interfaces como punto a punto desde la perspectiva de OSPF, evitando así el cálculo innecesario de router designado y acelerando la convergencia.
- Eliminamos distribuir información duplicada removiendo la declaración redistribute. Esto también elimina rutas externas. Hacerlo disminuye además el tiempo de convergencia debido a la forma en que OSPF maneja rutas externas en su lógica de cálculo de rutas.
- Debido a que necesitamos especificar la información de direcciones de interfaz de cualquier manera, automáticamente agregamos las interfaces VLAN enrutadas a OSPF. Las declaraciones passive-interface instruyen a OSPF a meramente anunciar esas interfaces como estando conectadas a él, sin intentar formar un par OSPF sobre esa interfaz.

A pesar de estas mejoras, esta configuración no hace fácil la automatización de esta configuración. La configuración falla en ese sentido porque cada nodo se ve diferente y cada enlace inter-router necesita ser propiamente asignado una dirección IP. Las herramientas de automatización como Ansible fallan en hacer este problema simple para el usuario. Específicamente, el problema para la automatización es asegurar que los dos extremos del enlace pertenezcan a la misma subred.

Consideremos ahora simplificar la configuración aún más, usando OSPF no numerado. La dirección asignada a cada interfaz es la misma que la dirección IP del loopback en el router, como se muestra en la Figura 13-4.

[La figura mostraría la configuración OSPF de interfaz no numerada de muestra]

A primera vista, la Figura 13-4 podría parecer similar a la Figura 13-3. Pero una mirada más cercana revela que solo se usa una dirección para todos los enlaces inter-router, y que es la misma dirección que la dirección loopback. La dirección loopback también es el ID del router. En conjunto, solo una dirección única sufice para todo excepto las subredes expuestas a los servidores.

El Ejemplo 13-3 presenta la configuración asociada.

**Ejemplo 13-3. Una configuración OSPF no numerada**

```
! Configuración para spine01
!
interface lo
  ip address 10.0.0.21/32
  ip ospf area 0
!
interface swp1
  ip address 10.0.0.21/32
  ip ospf network point-to-point
  ip ospf area 0
  ip ospf bfd
!
interface swp2
  ip address 10.0.0.21/32
  ip ospf network point-to-point
  ip ospf area 0
  ip ospf bfd
!
interface swp3
  ip address 10.0.0.21/32
  ip ospf network point-to-point
  ip ospf area 0
  ip ospf bfd
!
interface swp4
  ip address 10.0.0.21/32
  ip ospf network point-to-point
  ip ospf area 0
  ip ospf bfd
!
router ospf
  ospf router-id 10.0.0.21
  passive-interface lo

! Configuración para leaf01
!
interface lo
  ip address 10.0.0.11/32
  ip ospf area 0
!
interface swp1
  ip address 10.0.0.11/32
  ip ospf network point-to-point
  ip ospf area 0
  ip ospf bfd
!
interface swp2
  ip address 10.0.0.11/32
  ip ospf network point-to-point
  ip ospf area 0
  ip ospf bfd
!
! Esta siguiente declaración es para la subred de servidores
!
interface vlan10
  ip address 172.16.0.1/24
  ip ospf area 0
!
router ospf
  ospf router-id 10.0.0.11
  passive-interface default
  no passive-interface swp1
  no passive-interface swp2
```

Atrapar problemas en una configuración tan trivial es fácil. Si usas Ansible para tu automatización de redes, puedes definir una configuración simple, como se muestra en el Ejemplo 13-4.

**Ejemplo 13-4. Plantilla de configuración de spine01 con Ansible**

```
{# frr.j2 #}
interface lo
  ip address {{ loopback_ip }}
{% for i in range({{isl_start}}, {{isl_end+1}}) %}
interface swp{{ i }}
  ip address {{ loopback_ip }}
  ip ospf network point-to-point
  ip ospf area 0
  ip ospf bfd
{% endfor %}
!
router ospf
  ospf router-id {{ loopback_ip }}
  passive-interface lo

hosts: spines
tasks:
  name: Generate config for router
  template:
    src: frr.j2
    dest: /etc/frr/frr.conf
```

- `loopback_ip` es una variable definida en el archivo host_vars de spine01.
- `isl_start` e `isl_end` son variables definidas en el archivo group_vars de spine.
- El módulo template expande la plantilla especificada en el archivo frr.conf y lo almacena en la ubicación especificada por la variable "dest" en el nodo spine.

La complejidad de usar interfaces numeradas en lugar de interfaces no numeradas se discutió en el Capítulo 10. Si el stack de enrutamiento de tu proveedor no lo soporta, pregúntales por qué y demanda que sea soportado. Construirás redes más confiables de esta manera, al menos en el centro de datos.

### Configuración para Leaf-Spine en una Topología Clos de Dos Niveles: IPv6

IPv6 hizo algunas cosas bien en su diseño básico. Ya no hay necesidad de asignar direcciones IP a interfaces individuales en IPv6. IPv6 automáticamente deriva una dirección IPv6 link-local. En otras palabras, el modelo básico de enrutamiento en IPv6 usa interfaces no numeradas. FRR, entre otras suites de protocolo de enrutamiento, usa un bloque de configuración diferente para OSPF con IPv6. Para la misma topología, la configuración OSPFv3 se ve como se muestra en el Ejemplo 13-5.

**Ejemplo 13-5. Una configuración OSPFv3**

```
! Configuración para spine01
!
interface lo
  ipv6 address 2001:10::21/128
  ipv6 ospf6 passive
!
interface swp1
  ipv6 ospf6 network point-to-point
  ipv6 ospf6 bfd
!
interface swp2
  ipv6 ospf6 network point-to-point
  ipv6 ospf6 bfd
!
interface swp3
  ipv6 ospf6 network point-to-point
  ipv6 ospf6 bfd
!
interface swp4
  ipv6 ospf6 network point-to-point
  ipv6 ospf6 bfd
!
router ospf6
  ospf6 router-id 10.0.0.21
  interface lo area 0
  interface swp1 area 0
  interface swp2 area 0
  interface swp3 area 0
  interface swp4 area 0

! Configuración para leaf01
!
interface lo
  ipv6 address 2001:10:0::11/128
  ipv6 ospf6 passive
!
interface swp1
  ipv6 ospf6 network point-to-point
  ipv6 ospf6 bfd
!
interface swp2
  ipv6 ospf6 network point-to-point
  ipv6 ospf6 bfd
!
! Esta siguiente declaración es para la subred de servidores
!
interface vlan10
  ipv6 address 2001:172:16::1/24
  ipv6 ospf6 passive
!
router ospf6
  ospf6 router-id 10.0.0.11
  interface lo area 0
  interface swp1 area 0
  interface swp2 area 0
  interface vlan10 area 0
```

Las mejoras en comparación con la configuración de IPv4 son obvias. Las direcciones IP están completamente ausentes de la configuración en enlaces inter-router.

### Configuración con Clos de Tres Niveles Ejecutando OSPF

Cuando quieres configurar una red Clos de tres niveles con OSPF, como se discutió anteriormente, hay dos casos posibles: uno con OSPF ejecutándose en los servidores y el otro sin él. En el último caso, cada pod es un área no-backbone separada y los enlaces entre el switch spine de cada pod y el switch super-spine se convierten en el backbone, área 0. Puedes asignar a cada pod la misma área no-backbone, área 1.

### Configuración con Servidores Ejecutando OSPF: IPv4

Cuando se usa con contenedores, algunos clientes usan OSPF en el host para anunciar las direcciones IP del contenedor o la subred específica del puente del contenedor. En tal escenario, como discutimos anteriormente, el router leaf anuncia solo una ruta predeterminada al servidor tratando a los servidores como pertenecientes a un área totalmente stub. Miramos la configuración de leaf01 y un servidor llamado server101 adjunto a él.

La primera tarea es conectar los servidores. Esto requiere convertir los puertos orientados al servidor en leaf01 a puertos enrutados. En los ejemplos hasta ahora, los puertos orientados al servidor eran parte de una VLAN; es decir, eran puertos puenteados. Si usas un puente para conectar leaf01 y los servidores adjuntos a él, el comportamiento de OSPF en tal escenario es que cada router OSPF en el segmento puenteado haga peering con cada otro router en el mismo segmento puenteado. En la figura de ejemplo, leaf01 establecería relaciones de peering OSPF con server101 y server102. Pero server101 y server201 también harían peering OSPF entre sí, lo cual es innecesario y solo agrega complejidad y sobrecarga a ejecutar OSPF en los servidores.

En su lugar, si haces los puertos orientados al servidor puertos enrutados puros en el switch (leaf01 en este ejemplo), todos los servidores hacen peering solo con la hoja a la que están conectados y las cosas se vuelven sanas otra vez. La Figura 13-5 muestra el resultado.

[La figura mostraría la configuración de muestra con servidores ejecutando OSPF]

Como per la discusión en "La Complejidad de la Stubbiness", la siguiente elección de configuración es poner todos los servidores en un área diferente, totalmente stub, no-backbone única. Asumiendo un puente docker0, el Ejemplo 13-6 es la configuración desde la perspectiva de leaf01 y el host server101.

**Ejemplo 13-6. Configuración OSPF no numerada para leaf01 y server101**

```
! Configuración para leaf01
!
interface lo
  ip address 10.0.0.11/32
  ip ospf area 0
!
interface swp1
  ip address 10.0.0.11/32
  ip ospf network point-to-point
  ip ospf area 0
  ip ospf bfd
!
interface swp2
  ip address 10.0.0.11/32
  ip ospf network point-to-point
  ip ospf area 0
  ip ospf bfd
!
! Ahora las conexiones del servidor
!
interface swp3
  ip address 10.0.0.11/32
  ip ospf network point-to-point
  ip ospf area 1
  ip ospf bfd
!
interface swp4
  ip address 10.0.0.11/32
  ip ospf network point-to-point
  ip ospf area 1
  ip ospf bfd
!
router ospf
  ospf router-id 10.0.0.11
  passive-interface lo
  area 1 stub no-summary

! Configuración para server101
!
interface lo
  ip address 172.16.0.101/32
  ip ospf area 1
!
interface eth1
  ip address 172.16.0.101/32
  ip ospf network point-to-point
  ip ospf area 1
  ip ospf bfd
!
interface docker0
  ip ospf area 1
  ip ospf bfd
!
router ospf
  ospf router-id 172.16.0.101
  passive-interface lo
  passive-interface docker0
  area 1 stub no-summary
```

La principal diferencia de la versión sin OSPF ejecutándose en el servidor es, por supuesto, la especificación de los puertos adicionales—los puertos orientados al servidor—que ahora están ejecutando OSPF. Una diferencia adicional es la declaración del área 1 como un área totalmente stub, a través del comando `area 1 stub no-summary`. Es importante notar que esta declaración de un área totalmente stub necesita estar tanto en el servidor como en la hoja. Si no haces esto, OSPF no levantará el peering. La palabra clave `no-summary` indica que ni siquiera rutas resumen de otras áreas deben proporcionarse a esta área, solo la ruta predeterminada. Ese cambio la hace un área totalmente stub. Debido a que un área totalmente stub no puede ser un ASBR, no puedes usar `redistribute connected` o cualquier otro redistribute en los servidores.

### Resumiendo Rutas en OSPF

En el caso de los servidores, las hojas son los ABRs. Así que pueden resumir las rutas de los servidores individuales de vuelta a la ruta de subred que estaba presente antes de que los servidores comenzaran a ejecutar OSPF. Aquí está el comando para resumir:

```
area <area> range <ip-summary-route> advertise
```

Por ejemplo, en leaf01, el comando es el siguiente:

```
area 1 range 172.16.1.0/24 advertise
```

En una topología Clos de tres niveles, el único lugar donde la sumarización es posible es en los spines del pod, porque son el único ABR cuando los servidores no están ejecutando OSPF. Si las rutas de todas las hojas del pod pueden resumirse en unas pocas subredes, el comando area puede usarse para resumir en los spines.

Al resumir, es importante considerar el comportamiento en caso de fallas. Con servidores ejecutando OSPF, el problema de resumir en las hojas ocurre solo cuando los hosts están dual-attached a dos switches y el enlace muere entre uno de los switches y un servidor.

## OSPF y Actualizaciones

Es útil poder actualizar una caja sin afectar el tráfico que fluye a través de ella. El método principal para hacer esto es primero drenar todo el tráfico de la caja, y luego actualizarla. A diferencia de los protocolos L2 como LACP o spanning tree, los protocolos de enrutamiento vienen con soporte incorporado para drenar tráfico de un router. El OS de red tiene que hacer trabajo adicional para asegurar que el tráfico esté completamente drenado antes de actualizar la caja después de que los comandos de enrutamiento apropiados hayan sido emitidos.

En OSPF, hay dos métodos para drenar tráfico de un router: uno se usa en OSPFv2 y el otro en OSPFv3.

En OSPFv2, el comando usado se llama `max-metric`. En protocolos link-state, la lógica de cálculo de rutas usa el costo (o métrica) de cada uno de los enlaces entre la fuente y el destino para elegir la ruta con el costo más pequeño. El comando `max-metric` cambia el costo de cada enlace en un router para ser el valor máximo posible. Así que cada router en la red calculará la ruta excluyendo ese router. El tráfico en tránsito debido al cálculo de ruta anterior será entregado sin problema. Pero ningún tráfico nuevo usará la ruta vía ese router.

OSPFv3 ofrece un método más directo para drenar tráfico, llamado **stub router**. Cuando estableces un router para que sea stub router, anuncia sus LSAs con los bits "R" y "V6" limpiados. Esto indica a todos los otros routers que excluyan tal router de IPv6 y otros cálculos de ruta.

## Mejores Prácticas

Aquí están las mejores prácticas para implementar OSPF en el centro de datos:

- **Usa interfaces no numeradas, si están soportadas.**

- **El número de área para un pod, o número de área para servidores puede ser reutilizado.** En otras palabras, dos hojas diferentes pueden usar el mismo número de área para direccionar los servidores conectados a ellas. Similarmente, dos pods diferentes pueden usar el mismo número de área. Este número de área puede ser 1, por ejemplo. Así que solo tienes dos áreas, área 0 y área 1.

- **Usa `ip ospf area` en lugar de declaraciones `network` en la configuración de interfaz numerada.** Esto ayuda a evitar duplicar la dirección IP en múltiples lugares. Con no numerado, tienes que usar el modelo `ip ospf area` en cualquier caso.

- **Cuando uses interfaces no numeradas, ya sea en servidores o en routers, siempre asigna la dirección IP a la interfaz loopback también, y asegura que la interfaz loopback esté declarada como interfaz pasiva y en el área correcta.**

- **Usa BFD y deja los valores de temporizador predeterminados sin cambiar.** Esto lleva a una configuración más robusta y simple.

- **Siempre habilita el logging detallado de cambios de adyacencia OSPF vía el botón de configuración `log-adjacency-changes detail`.**

- **Evita el uso de `redistribute connected`.** Podría parecer una simplificación a la configuración, pero terminas anunciando información innecesaria y duplicada. Evitar rutas externas también simplifica el procesamiento OSPF en routers.

- **Mantén la configuración OSPF al mínimo necesario para asegurar una red robusta.**

## Resumen

Este capítulo exploró el uso de OSPF como protocolo de enrutamiento dentro del centro de datos. Aunque BGP sigue siendo el protocolo de enrutamiento más popular dentro del centro de datos, OSPF sigue siendo una elección válida en ciertas situaciones. Miramos el diseño apropiado de OSPF para varios escenarios, incluyendo ejecutar OSPF en redes Clos de tres niveles y en los servidores mismos. Vimos los beneficios de usar OSPF no numerado, incluyendo reducir el vector de ataque y facilitar la automatización de redes.

El objetivo de este capítulo fue dar a un administrador de red toda la información apropiada para configurar OSPF en el centro de datos. En el siguiente capítulo, miramos usar BGP como el protocolo de enrutamiento en el centro de datos.

---

**Notas al pie:**

1. Esta es la razón por la que se inventaron los enlaces virtuales.
2. El soporte VRF es diferente del soporte OSPFv2 multi-instancia en FRR.
3. Docker asigna la dirección IP para el puente docker0 vía el archivo /etc/docker/daemon.json.