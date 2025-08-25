# CAPÍTIULO 9. 
# Vida en el Borde del Centro de Datos

*"Ningún hombre es una isla, completo en sí mismo; cada hombre es una pieza del continente"*
—John Donne

Como los hombres y mujeres, los centros de datos no son islas en sí mismos. Este capítulo trata sobre cómo se conectan al resto del mundo. Debería ayudarte a responder preguntas como estas:

• ¿De qué maneras puede conectarse una topología Clos a una red externa?

• ¿Cuáles son las mejores prácticas para desplegar un protocolo de enrutamiento en el borde?

• ¿Cómo maneja una empresa la conectividad en una nube híbrida?

## Los Problemas

La conectividad al mundo externo es un patrón de tráfico norte-sur, como se describe en Direccionalidad en Diagramas de Red. Un factor fundamental para la selección de la topología Clos fue su capacidad para manejar bien los patrones de tráfico este-oeste. Ahora examinemos cómo conectar una red construida usando topología Clos al mundo externo. Las respuestas a las siguientes preguntas gobiernan varios factores que afectan la conectividad de un centro de datos al mundo externo:

• ¿Por qué se requiere la conectividad externa?

• ¿Cuáles son las demandas de ancho de banda de la conexión al mundo externo?

• ¿A qué dispositivo upstream se conectará la red del centro de datos?

• ¿Qué servicios son necesarios para cualquier tráfico que cruce el mundo interno-a-externo?

La respuesta a las primeras dos preguntas nos lleva a una elección entre modelos para conectarse al mundo externo. Las siguientes dos preguntas guían el resto de la discusión sobre conectividad del borde. La primera pregunta también nos lleva a considerar los modelos por los cuales conectas un centro de datos en las instalaciones con sus hermanos en la nube.

## Modelos de Conectividad

En esta sección, examinamos tres formas diferentes en que la topología Clos puede conectarse a una red externa o al internet. Comenzamos con un estudio de las primeras dos preguntas planteadas en la sección anterior y luego examinamos los modelos que proporcionan las respuestas.

### ¿Por Qué Conectarse al Mundo Externo?

Hay muchas razones para conectar un centro de datos al mundo externo. Si estás proporcionando un servicio, como búsqueda, un sistema de recomendación para publicidad, o entrega de contenido, conectarse al mundo externo es cómo otros acceden a tu aplicación. Otra respuesta cada vez más común es conectarse para acceder a la parte del centro de datos que está en la nube. Una tercera razón es que te estás conectando al mundo externo para extraer datos, como ejecutar un rastreador web, que luego es procesado por la aplicación que se ejecuta dentro del centro de datos (construyendo un índice de búsqueda, por ejemplo, o proporcionando datos de entrenamiento para tus modelos de aprendizaje automático).

### Requisitos de Ancho de Banda para Conectividad Externa

El ancho de banda dentro del centro de datos puede ser bastante significativo. Por ejemplo, si tienes un Clos de dos niveles con cuatro spines y 16 hojas con conectividad de 100GbE entre la hoja y el spine, tienes conectividad de 400GbE entre las hojas. Cada spine está terminando 1.6 Tbps (Terabits por segundo) de ancho de banda (16 × 100GbE). Un spine en una red más grande, con, por ejemplo, 32 hojas o 64 hojas, termina anchos de banda aún mayores (3.2 o 6.4 Tbps). Debido a que cada hoja está conectada a cuatro o más spines, la capacidad total de ancho de banda de la red del centro de datos puede exceder fácilmente 10 Tbps. La alta capacidad de ancho de banda es una forma en que las redes modernas de centros de datos difieren de las del pasado.

Las conexiones al mundo externo rara vez demandan tanto ancho de banda en la mayoría de las organizaciones. Por lo tanto, los routers que dan al internet de la mayoría de las empresas tienen mucha menor capacidad que la capacidad de red interna. Otra forma de ver la red es que los enlaces inter-switch son enlaces de menor velocidad (es decir, 40GbE en lugar de 100GbE), pero prácticamente todo el ancho de banda que viene de los servidores va hacia el mundo externo. Esto último sucede, por ejemplo, cuando el centro de datos está sirviendo entrega de medios de alto ancho de banda. Identificar los requisitos de ancho de banda para conectarse al mundo exterior determinará el diseño de la red que conecta un centro de datos al mundo externo.

### Conectando la Topología Clos al Mundo Externo

La Figura 9-1 muestra la forma más común de conectar una topología Clos de dos niveles al mundo externo. Muestra la introducción de un nuevo tipo de switch hoja, llamado switch hoja de borde o a veces una hoja de salida. Este switch es similar a las otras hojas excepto que en lugar de conectarse a servidores internos, se conecta a routers que dan al internet, que luego se conectan al mundo externo.

![Figura 9-1. Conectando un Clos de dos niveles al mundo externo]

El número de hojas de borde está determinado por la relación de sobresuscripción esperada entre el ancho de banda de tráfico interno y el ancho de banda de tráfico externo. El mínimo son dos hojas de borde, para evitar un punto único de falla. Cada hoja de borde está conectada ya sea a un solo router de internet, o más comúnmente, a un par de routers de internet para que una falla de enlace único no deje inútil una hoja de borde.

Las personas acostumbradas al modelo acceso-agregación-núcleo de construcción de redes asumen automáticamente que la conectividad al mundo externo viene de los spines. Además cometen el error de hacer que solo un subconjunto de spines se conecte a los routers de internet ya que la cantidad de ancho de banda externo es lo suficientemente pequeña como para no requerir el uso de todos los spines. Como se discutió muchas veces antes (ver Capítulo 2, por ejemplo), esta es una mala idea y lleva a todo tipo de problemas de red. En el diseño Clos presentado en esta sección, las hojas de borde están conectadas a todos los spines, como una hoja normal.

Una red más grande, como una red Clos de tres niveles, sigue un modelo similar, excepto que la conexión es a super-spines en lugar de spines, como se muestra en la Figura 9-2.

![Figura 9-2. Conectando un Clos de tres niveles al mundo externo]

En redes muy grandes, si el número de spines excede el conteo de puertos de una hoja de borde, ya no es posible conectar las hojas de borde a todos los spines. En tales situaciones, se agrega otro nivel de switches a la red para mitigar este problema. Dado que puedes encontrar fácilmente switches que son de 64 puertos de 100GbE, necesitas algo que se acerque a esa cantidad de spines para encontrarte con esta condición.

La variación final sobre conectar una topología Clos al mundo externo evita definir hojas de borde. En su lugar, los spines se conectan a los routers de internet. La Figura 9-3 muestra esta variación. Este modelo se usa en redes muy pequeñas o para redes donde el tráfico norte-sur está cerca de la misma cantidad que el tráfico este-oeste. Cuando el operador tiene de dos a cuatro switches spine y es muy sensible a los costos, a veces no quieren gastar el dinero en switches de borde adicionales. Este es usualmente el caso en redes pequeñas.

Cuando la cantidad de tráfico que sale del centro de datos es mayor que, o casi tanto como, el tráfico este-oeste, salir del centro de datos a través de los spines tiene mucho sentido. Pero este no es un caso común, y solo he encontrado un par de escenarios en los que esto fue requerido.

![Figura 9-3. Conectando Clos al mundo externo vía spines]

Algunos operadores también prefieren esta opción porque ahorra un salto adicional, que sería agregado por las hojas de borde, al conectarse al mundo externo. No veo mucha justificación para ese razonamiento en estos días. El silicio de conmutación puede reenviar paquetes en 300 ns o menos. Los 300 ns ahorrados al evitar las hojas de borde no valen el posible gasto adicional. El costo adicional surge porque los puertos en un router de internet son usualmente más caros que los switches de hoja y spine. Por las razones descritas anteriormente en esta sección, el operador debe conectar todos los spines a los routers de internet. Si hay más de dos spines, el costo se suma rápidamente.

Las figuras en esta sección han mostrado hojas de borde o spines conectados al mundo externo vía los routers de internet. En raras ocasiones, las hojas de borde pueden realmente ser los routers que dan al internet, en cuyo caso la red se reduce al ejemplo mostrado en la Figura 9-3. Esto sucede en empresas más pequeñas con conectividad simple al mundo externo. Por simple, me refiero a conectividad a un solo ISP, o conectividad donde ni siquiera hay una sesión de emparejamiento de enrutamiento, solo una ruta estática por defecto apuntando a los enlaces del ISP.

## Enrutamiento en el Borde

Hay poca necesidad de exponer todos los detalles del fabric del centro de datos al mundo externo. Por lo tanto, las hojas de borde son un lugar lógico para proporcionar sumarización de rutas. Como se discutió en el Capítulo 5, la sumarización de rutas dentro del centro de datos no puede suceder en los spines debido a la forma en que funciona el enrutamiento, especialmente con BGP. Las hojas de borde, porque se conectan a todos los spines, aseguran que una hoja de borde nunca pierda conectividad a un prefijo interno. Un gran número de fallas debe suceder antes de que la hoja de borde se aísle de una hoja regular.

Si BGP se usa como el protocolo de enrutamiento Clos, las hojas de borde también eliminan el ASN privado antes de anunciar las rutas al mundo externo.

### Servicios

Las hojas de borde también son buenos lugares para conectar varios servicios de red, como firewalls y balanceadores de carga, para controlar el acceso desde el mundo externo al centro de datos. Los firewalls se despliegan típicamente en las hojas de borde para asegurar que solo el tráfico autorizado fluya entre la red interna y externa. Esto se representa como los muros de ladrillo en la Figura 9-4. Describimos brevemente este escenario como uno de los casos de uso de la virtualización de red en el Capítulo 6. Veamos este escenario con un poco más de detalle aquí.

![Figura 9-4. Conectando Clos vía firewall al mundo externo]

La Figura 9-4 muestra las hojas de borde usando dos VRFs, el VRF verde para la red interna (mostrado por la línea más clara), y el VRF negro para la red externa. Los spines y las hojas no-borde no necesitan saber sobre este uso de VRFs. En lo que a ellos respecta, usan el VRF por defecto para comunicarse entre sí y con las hojas de borde. Similarmente, los routers de internet no necesitan saber nada sobre el uso de VRFs por las hojas de borde. Las hojas de borde aprenden las rutas vía BGP (u OSPF o IS-IS), que pone rutas aprendidas vía la red interna en el VRF verde y rutas aprendidas vía el router de internet (típicamente solo la ruta por defecto) en el VRF gris.

Los firewalls están conectados a las hojas de borde como se muestra en la figura. Las hojas de borde tienen dos (o más) interfaces a un firewall. Las interfaces no necesitan ser enlaces físicos, sino que pueden ser etiquetas VLAN sobre un solo enlace físico para crear múltiples interfaces lógicas. La etiqueta VLAN en tal situación es lo que se llama una subinterfaz L3. Las hojas de borde marcan las dos interfaces como pertenecientes a diferentes VRFs. En nuestro ejemplo, una pertenece al VRF negro y la otra pertenece al VRF verde (representado por la línea más clara). Los firewalls tienen dos sesiones BGP: una sobre la subinterfaz verde y una sobre la subinterfaz negra.

Los firewalls, como los spines y hojas regulares, permanecen inconscientes de los VRFs. Los firewalls simplemente re-anuncian las rutas aprendidas vía el enlace verde a la sesión BGP sobre el enlace negro, y viceversa. Por lo tanto, la ruta por defecto aprendida por el router de borde vía el router de internet se envía al firewall vía el enlace negro. El firewall la re-anuncia sobre la sesión BGP del enlace verde. Desde la perspectiva del tráfico que atraviesa de la red interna a la externa, el tráfico ahora fluye automáticamente a través del firewall.

Para ilustrar esto un poco más, tracemos el tráfico desde los servidores al internet:

1. El tráfico destinado al mundo externo, desde los servidores conectados a L1, llega a L1 porque es su gateway por defecto.

2. L1 ve que la ruta coincide con la ruta por defecto y envía el paquete a uno de los spines, basado en el hash que construye usando el encabezado del paquete, como se describe en el Capítulo 5.

3. El spine entrega el paquete a una de las hojas de borde basado en un hash, como en el paso anterior.

4. La hoja de borde envía el paquete por el enlace verde (o de color más claro) al firewall porque esa es la interfaz de salida para la ruta por defecto.

5. El paquete así llega al firewall. Si el paquete no está autorizado para ser entregado al mundo exterior, el firewall descarta el paquete.

6. Si el firewall considera el paquete válido para entrega, enruta el paquete sobre el enlace negro (ya que ahí es donde aprendió la ruta por defecto).

7. El paquete ahora se entrega de vuelta a la hoja de borde, pero esta vez sobre el enlace negro, que está en el VRF negro.

8. La hoja de borde busca la ruta, pero esta vez en el VRF negro, y despacha el paquete al router de internet.

El proceso se invierte para paquetes que vienen del router de internet a la red interna. En este caso, el VRF negro tiene la ruta para la red interna apuntando la interfaz negra al firewall. Solo si el firewall autoriza el paquete lo entrega de vuelta a la hoja de borde sobre el enlace verde (o de color más claro).

Si otros servicios como balanceadores de carga están presentes, pueden ser encadenados de manera similar, yendo del firewall al balanceador de carga antes de hacer su camino hacia adentro o hacia afuera.

Mostramos los detalles de la configuración y perillas de configuración adicionales que son necesarias para configurar BGP en las hojas de borde en el Capítulo 17.

## Conectividad de Nube Híbrida

Una tendencia creciente en los centros de datos es la nube híbrida. La nube híbrida se define como dividir un centro de datos entre los servidores en las instalaciones de la empresa y los servidores de un proveedor de nube. Los dos conjuntos de servidores se supone que se comuniquen entre sí de manera algo transparente. Muchas empresas usan el modelo de nube híbrida para meter los dedos en las aguas nubladas o como una forma de mover ciertas partes del negocio a la nube. En tal situación, ¿cómo ocurre la comunicación entre el centro de datos en las instalaciones y las instancias de nube pública?

Este libro se enfoca solo en las opciones de conectividad y en el trabajo a realizar en el lado del centro de datos en las instalaciones de la ecuación. Las soluciones de conectividad híbrida están evolucionando constantemente, y cualquier cosa escrita ahora está en peligro de estar desactualizada bastante pronto. Así que nos enfocamos en las partes que espero permanezcan mayormente sin cambios mientras progresa esta rápida evolución. Además, diferentes proveedores de nube proporcionan opciones ligeramente diferentes. En lugar de proporcionar detalles específicos sobre cada uno, solo toco estas diferencias donde afecta la discusión pertinente a este libro.

El modelo más común para ejecutar un servicio dentro de una nube pública es una instancia de Nube Privada Virtual (VPC). Un VPC consiste en múltiples nodos de cómputo conectados vía una red L3. Justo como las redes de centros de datos nativos de nube que hemos estado discutiendo hasta ahora, la conectividad dentro de un VPC es puramente L3. No estoy consciente de ningún proveedor de nube que proporcione conectividad L2 dentro de un VPC. Además, no puedes usar multicast o broadcast dentro de un VPC. El VPC tampoco ejecuta un protocolo de enrutamiento.

Cada VPC contiene una o más subredes. Cada VPC tiene un router privado virtual (llamado gateway privado virtual en algunas soluciones de nube) que enruta entre las subredes y controla el acceso al VPC desde el mundo externo. Por ejemplo, el VPC puede usar NAT para acceder al internet, o proporcionar direcciones IP públicamente alcanzables que son enrutadas a los endpoints vía el gateway. Cada VPC también puede comunicarse con otros VPCs vía el mismo gateway.

Conectarse a un VPC desde afuera involucra usar ya sea un VPN o una conexión enrutada directa con el proveedor de servicios de nube apropiado. La segunda opción tiene dos variaciones: una en la cual la red del cliente está co-ubicada con la red del proveedor de servicios de nube, y la otra en la cual el proveedor de nube proporciona una conexión WAN directa al centro de datos en las instalaciones del cliente. La Figura 9-5 muestra estos métodos de conectar el centro de datos en las instalaciones a un VPC.

![Figura 9-5. Formas de conectarse a un VPC]

Amazon, Microsoft y Google todos proporcionan soluciones aproximadamente equivalentes a los tres métodos: conectividad basada en VPN y conectividad directa basada en co-ubicación, y conectividad directa vía una WAN. Los siguientes criterios ayudan a seleccionar qué opción usar:

**Conectividad basada en VPN**

Esta es la opción más común, pero también la menos flexible y no es de alta capacidad o alto rendimiento debido al cifrado/descifrado del tráfico y la variabilidad de atravesar el internet. Esto se elige a menudo porque es más barato que las otras dos.

**Conectividad directa**

Esta opción se recomienda si necesitas transferir grandes cantidades de datos entre el sitio en las instalaciones y el VPC, o si tu matriz de conectividad es más complicada de lo que podría proporcionar un VPN punto a punto. Diferentes proveedores de servicios de nube usan terminología diferente para describir el servicio. AWS lo llama Direct Connect, Microsoft Azure lo llama ExpressRoute, y Google lo llama Cloud Interconnect. Todos los proveedores de servicios de nube soportan ya sea una conectividad directa vía una co-ubicación o vía una conexión WAN de un proveedor de servicios como Ethernet punto a punto (vía Q-in-Q, por ejemplo) o conexiones MPLS VPN.

Todas las opciones, incluyendo las que proporcionan conectividad Ethernet punto a punto, proporcionan solo conectividad enrutada entre el centro de datos en las instalaciones y el VPC. Por lo tanto, toda la conectividad es L3, tanto dentro de los VPCs como entre los VPCs, y el centro de datos en las instalaciones.

Las opciones de conectividad directa permiten ancho de banda de enlace de interconexión desde 50 Mbps hasta 10 Gbps, con algunos soportando incluso soporte de interconexión de 100 Gbps. Las conexiones Ethernet punto a punto se usan para anchos de banda del orden de 1 Gbps o más, mientras que la opción de conectividad directa basada en MPLS VPN se usa cuando los requisitos de ancho de banda son menores que esto, pero aún lo suficientemente altos para justificar la necesidad de conectividad directa.

Cuando se usa un VPN como en la Figura 9-5(a), se establece un túnel IPsec entre el router en las instalaciones y el gateway VPC. Se configura un protocolo de enrutamiento sobre este túnel IPsec. En ambas Figuras 9-5(b) y (c), se proporcionan una o más interfaces virtuales VLAN 802.1Q para emparejarse con el gateway VPC. Cada proveedor de servicios de nube tiene un conjunto de reglas que necesitan seguirse cuando la conectividad es directa y no sobre VPN. Por ejemplo, Azure requiere una conexión redundante siempre, mientras que AWS no.

Todos los proveedores de servicios de nube que he examinado usan BGP para establecer conectividad entre el centro de datos en las instalaciones y el VPC. Esto es porque BGP es el protocolo por defecto para comunicar información de enrutamiento a través de límites administrativos. Una ventaja clave de BGP en tal contexto es su soporte para comunicar información de política de enrutamiento. Esta información se usa, por ejemplo, para influenciar el enrutamiento para seguir la ruta óptima desde el centro de datos en las instalaciones al VPC.

Considera el ejemplo mostrado en la Figura 9-6. Una empresa tiene oficinas tanto en NYC como en SFO e instancias VPC correspondientes en las regiones de la Costa Este y Costa Oeste del proveedor de servicios de nube. Las rutas de ambos VPCs aparecen en las tablas de enrutamiento en los routers en los centros de datos de NYC y SFO. Lo que quieres asegurar es que los paquetes de la oficina de NYC al VPC de la Costa Este no tomen la ruta más larga mostrada en la figura, sino más bien la ruta más corta y directa. BGP te permite hacer este tipo de decisiones de política vía route-maps, que discutimos en el Capítulo 15.

![Figura 9-6. Escenario de enrutamiento no óptimo con modelo de conexión directa]

Todos los proveedores de servicios de nube te permiten anunciar direcciones IP privadas y públicas vía la sesión BGP. BGP usa ASNs privados en la sesión de emparejamiento, y la versión de BGP usada es una sesión multihop BGP externa (eBGP). Si estás ejecutando IPv4 e IPv6 en el VPC y en tu centro de datos en las instalaciones, necesitas usar sesiones BGP separadas, una para IPv4 y una para IPv6. Esto es actualmente cierto en todos los proveedores de servicios de nube. Cuando se ejecuta desde la red del proveedor de nube directamente a un centro de datos en las instalaciones de un cliente, el emparejamiento BGP sucede en los routers que dan al internet.

También previenen el uso del gateway VPC como un tránsito para alcanzar el internet. En otras palabras, con estos emparejamientos, los gateways VPC pueden usar el centro de datos en las instalaciones para alcanzar el internet, especialmente si el router en las instalaciones anuncia la ruta por defecto. Pero el centro de datos en las instalaciones no puede usar la nube como un tránsito para alcanzar el internet.

Para habilitar detección rápida de fallas, los proveedores de servicios de nube también recomiendan que ejecutes BFD sobre los enlaces de interconexión.

Hay muchos más específicos para hacer que todo esto funcione que están más allá del alcance de este libro. Te refiero a los documentos específicos del proveedor para más detalles en configurar la conectividad de nube híbrida.

## Resumen

En este capítulo, estudiamos cómo conectar el centro de datos para comunicarse con el mundo externo. También estudiamos las formas en que puedes desplegar soluciones de nube híbrida para proporcionar conectividad enrutada sin problemas entre tu centro de datos en las instalaciones y las instancias VPC en la nube.

---

**Notas al pie:**

¹ Discutimos el ASN privado y cómo eliminarlo en el Capítulo 15.

² Explicamos todos estos conceptos en el Capítulo 15.

³ Ver Capítulo 5 para una descripción de BFD.