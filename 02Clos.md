# Capítulo 2. Clos: Topología de Red para un Nuevo Mundo

*"Las secoyas tienen una superficie enorme que se extiende hacia el espacio porque tienen una propensión a hacer algo llamado reiteración. Una secoya es un fractal. Y cuando desarrollan ramas, las ramas brotan en pequeños árboles, copias de la secoya."*
—Richard Preston

La forma es destino—en redes aún más que en la vida. La estructura de la red establece las bases para todo lo que sigue. Planta un árbol y sus raíces controlan el flujo. Construye una carretera de acceso similar a un toro y obtienes un vecindario rico y bien tejido. Diseña tu red como un Clos, y obtienes este libro.

La estructura del nuevo mundo es la topología Clos (nombrada en honor a uno de sus inventores, Charles Clos). Los pioneros de la infraestructura de centros de datos nativos de la nube querían construir algo que pudiera escalar masivamente. La topología Clos es como un árbol secoya, utilizando un modelo algo fractal para escalar hacia afuera. Las redes en una topología Clos es prácticamente de lo que trata este libro. Por lo tanto, entender la topología Clos y sus propiedades es un requisito clave para cualquier ingeniero o arquitecto de redes.

Este capítulo está diseñado para abordar preguntas como:

• ¿Qué es la topología Clos y en qué se diferencia de la topología access-agg-core?

• ¿Cuáles son las características de la topología Clos?

• ¿Cuáles son las consecuencias de la topología Clos para las redes de centros de datos?

• ¿Cómo se escala una topología Clos?

• ¿Qué problemas surgen en una topología Clos?

Discutimos cómo la topología Clos se conecta a redes externas en el Capítulo 9.

## Introduciendo la Topología Clos

La Figura 2-1 muestra la ilustración más común de una topología Clos básica. Muestra dos capas de switches, una llamada spine (columna vertebral) y la otra llamada leaf (hoja). Por lo tanto, el diseño también se conoce comúnmente como topología leaf-spine.

![alt text]({D131D448-747B-440F-9694-2AA4344FDDB9}.png)
**[Figura 2-1. Ilustración de una topología Clos común]**

Cada leaf está conectado a cada nodo spine. Los spines conectan las leaves entre sí, y las leaves conectan los servidores a la red. Es práctica común colocar los servidores y el switch leaf en un solo rack de hardware, con el switch en la parte superior del rack. Por lo tanto, el leaf a menudo se llama switch top of rack (ToR). En este libro, uso los términos ToR y leaf indistintamente cuando me refiero al nivel al cual se conectan los servidores.

He usado el mismo sombreado tanto para switches spine como leaf para mostrar que tanto el spine como el leaf pueden ser el mismo tipo de dispositivo. Aunque no lo exige la topología Clos, el uso de equipos homogéneos es un beneficio clave de esta arquitectura. Discutimos por qué más adelante en el capítulo.

Esta topología produce una red de alta capacidad, porque hay más de dos rutas entre cualesquiera dos servidores. Agregar más spines aumenta el ancho de banda disponible entre leaves. Agregar más enlaces entre un leaf y un spine no se recomienda para lograr este objetivo. Explicamos más sobre por qué es así en un momento.

Los spines sirven un solo propósito: conectar las diferentes leaves. Los endpoints de cómputo nunca se conectan a spines. Los spines tampoco proporcionan ningún otro servicio. Por lo tanto, los spines son diferentes de los switches de agregación de la arquitectura access-agg-core descrita en el Capítulo 1, aunque estructuralmente ocupan la misma posición. En otras palabras, en una topología Clos, toda la funcionalidad se empuja a los bordes de la red, las leaves y los servidores mismos, en lugar de ser proporcionada por el centro, representado por los spines.

Clos crece de una manera muy consistente gracias a tener lo que se llama una arquitectura de scale-out (escalamiento hacia afuera). Aumentas la cantidad de trabajo soportado por la red agregando más leaves y servidores. Los spines se usan solo para escalar el ancho de banda disponible entre los bordes. En contraste, en la arquitectura access-agg-core, el escalamiento de servicios se proporcionaba mejorando las CPUs de la caja de agregación. Tal arquitectura se llama arquitectura de scale-in (escalamiento hacia adentro).

En Clos, toda la funcionalidad excepto la interconexión se empuja hacia los bordes, por lo que la carga del plano de control en un spine aumenta solo marginalmente a medida que se le agregan más leaves. Por ejemplo, los spines no son responsables de responder a las solicitudes del Protocolo de Resolución de Direcciones (ARP) de las estaciones finales, como lo haría un switch agregado. Como consecuencia, pronto veremos qué fácil es determinar el número máximo de servidores que se pueden conectar en tal red.

---

## DIBUJANDO LA TOPOLOGÍA CLOS

Si buscas Clos en Wikipedia o en el artículo original de Charles Clos, la imagen de la topología Clos se ve diferente de la que dibujé como topología leaf-spine. La imagen se ve más como la mostrada en la Figura 2-2.

![alt text]({65AA8E01-9740-4222-913F-26D235C73FDF}.png)
**[Figura 2-2. Topología Clos clásica de tres etapas]**

La topología se describe como teniendo tres etapas: entrada, medio y salida. La etapa de entrada tiene n entradas y m conexiones a la etapa media, mientras que la etapa de salida tiene las n salidas y m conexiones a la etapa media. Cada switch de etapa de entrada está conectado una vez a cada switch de etapa media. Cada switch de etapa media está conectado a cada switch de etapa de salida una vez. Hay t switches de etapa de entrada y t switches de etapa de salida, por lo que la etapa media tiene t entradas y t salidas.

Aunque esto se ve muy diferente de la Figura 2-1, en realidad se mapea perfectamente a ella. Si imaginas la etapa de salida doblada hacia atrás para que quede en el mismo lado de la etapa media que la etapa de entrada, puedes ver fácilmente que los switches de etapa media son switches spine, y los switches de etapa de entrada y salida son solo las leaves. Si haces n=m=t, obtienes la topología leaf-spine que dibujé anteriormente, que es lo que usan los profesionales de redes hoy en día.

---

## Una Inmersión Más Profunda en la Topología Clos

Ahora tomemos una mirada más profunda a la topología Clos para entender mejor sus propiedades.

### Uso de Equipos Homogéneos

Usando esta topología, Charles Clos hizo económico construir redes telefónicas muy grandes con switches relativamente pequeños. De manera similar, podemos usar la topología Clos para construir redes de conmutación de paquetes muy grandes usando switches simples de factor de forma fijo—un cambio revolucionario. La nueva topología y la economía que la acompaña modernizan todo, desde cómo pensamos sobre las fallas hasta cómo compramos switches, cómo hacemos gestión de inventario y cómo administramos la red.

### Routing como el Modelo Fundamental de Interconexión

Una limitación fundamental de la red access-agg-core es su capacidad de soportar solo dos switches de agregación. Los lectores podrían preguntarse cómo la topología Clos puede entonces soportar más de dos spines. La respuesta corta es que el Protocolo de Árbol de Expansión (STP) no se usa como el protocolo de control de interconexión de switches. ¿Esto significa que el bridging no se soporta en topologías Clos? El bridging se soporta principalmente solo en los bordes, es decir, dentro de un solo rack. Para lograr bridging a través de racks, usamos una solución de virtualización de red más moderna como la Red de Área Local eXtensible Virtual (VXLAN), que cubrimos en el Capítulo 6.

Antes de que la industria se decidiera por el routing IP dentro del centro de datos, se propusieron varias soluciones para soportar bridging como la interconexión sin STP. Surgieron soluciones como TRILL y Shortest Path Bridging (SPB). El FabricPath propietario de Cisco se desplegó en algunas redes. Sin embargo, estas soluciones eran inmaduras aunque estaban basadas en ideas directamente sacadas de redes 101. Además, el bridging había sobrevivido a su utilidad como el método principal de conectividad porque las redes IP eran aproximadamente el único protocolo de capa superior en uso. Prácticamente todos los silicones de conmutación de paquetes soportaban routing IP al mismo costo, latencia y ancho de banda que el bridging, eliminando así las preocupaciones pragmáticas sobre la lentitud tradicional del routing.

Entonces, ¿cómo permite el routing más de dos switches spine? Al soportar algo llamado routing Equal-Cost Multipath (ECMP). Esto permite que un paquete sea reenviado a lo largo de cualquiera de las rutas de costo igual disponibles. Por ejemplo, en la Figura 2-1, un leaf puede alcanzar cualquier otro leaf usando cualquier spine, y el costo para alcanzar cualquier leaf es el mismo.

En el nivel más básico, por lo tanto, la topología Clos fue acompañada por el cambio (juego de palabras intencionado) al routing en lugar del bridging como el modelo principal de reenvío de paquetes.

---

## FLUJOS Y CONGESTIÓN

Cuando hay más de un próximo salto a un destino, un router puede seleccionar aleatoriamente uno para reenviar el paquete, o asegurar que todos los paquetes pertenecientes a un flujo usen el mismo próximo salto. Un flujo se define aproximadamente como un grupo de paquetes que pertenecen juntos. Más comúnmente, un flujo TCP o UDP se define como la tupla de cinco elementos de dirección IP fuente, direcciones IP destino, el protocolo de Capa 4 (L4) (TCP/UDP), el puerto fuente L4 y el puerto destino L4. Los paquetes de otros protocolos tienen otras definiciones de flujo.

Una razón principal para identificar un flujo es asegurar el funcionamiento adecuado del protocolo asociado con ese flujo. Si un nodo reenvía paquetes del mismo flujo a lo largo de diferentes rutas, estos paquetes pueden llegar al destino en un orden diferente al que fueron transmitidos por la fuente. Esta entrega fuera de orden puede afectar severamente el rendimiento del protocolo y, consecuentemente, de las aplicaciones que usan el protocolo. Sin embargo, también es crítico asegurar la máxima utilización de todo el ancho de banda de red disponible; es decir, todas las rutas de red a un destino. Cada nodo de red toma decisiones que balancean estas dos restricciones.

Para asegurar que todos los paquetes asociados con un flujo tomen el mismo próximo salto, los routers (hardware o software) usan hashing de flujo. Esto significa que para cada paquete, el router crea un hash de los encabezados del paquete, junto con alguna otra información como el puerto entrante. Algunos bits fijos del hash se usan como módulo en el número de saltos disponibles para seleccionar el próximo salto. Este método de determinar el próximo salto para un flujo permite a los routers asegurar que todos los paquetes asociados con un flujo tomen la misma ruta sin requerir que mantengan estado por flujo.

Un factor importante a entender es que el hashing de flujo lleva a una distribución igual de flujos a través de los enlaces, pero no una distribución igual de paquetes, porque diferentes flujos tienen diferentes números de paquetes. Esto significa que aunque los flujos se distribuyen uniformemente, el ancho de banda total no lo está. Esto causa congestión en los enlaces, con algunos flujos usando más que su parte justa de paquetes. Los flujos con un número relativamente grande de paquetes se llaman flujos elefante, mientras que los flujos con relativamente pocos paquetes se llaman flujos ratón. Las redes exhiben la distribución clásica de cola pesada, en la cual unos pocos flujos constituyen la mayoría del ancho de banda usado. El problema de que muchos flujos elefante terminen en el mismo enlace causando congestión y afectando los flujos ratón en ese enlace es el llamado problema elefante-ratón.

Incluso sin el problema elefante-ratón, con ciertos patrones de tráfico, el hashing de flujo puede resultar en que algunos enlaces sean preferidos sobre otros enlaces. Esta utilización desbalanceada de uplink se llama polarización de tráfico. La mayoría de los silicones de conmutación de paquetes proporcionan la capacidad de cambiar ciertos parámetros del hash para ver si la polarización puede ser mitigada o eliminada.

---

### Oversubscription en una Topología Clos

En redes de conmutación de paquetes, la oversubscription (sobresubscripción) de un switch se define como la relación del ancho de banda de downlink a uplink. En leaves, los downlinks son los enlaces que dan hacia los servidores, y los uplinks son los enlaces que dan hacia los spines. Así, una relación de oversubscription de 1:1 significa que el ancho de banda total de downlink es igual al ancho de banda total de uplink. Si el ancho de banda de los servidores es el doble del ancho de banda que va hacia los spines, decimos que la relación de oversubscription es 2:1. A menos que haya un nivel adicional, como discutimos en "Escalando la Topología Clos", los spines no tienen una definición de oversubscription en la topología Clos simple de dos niveles de la Figura 2-1.

Asumiendo enlaces de igual velocidad para uplink y downlink, una relación de oversubscription 1:1 significa que cada downlink tiene un uplink correspondiente. Pero no todos los centros de datos preservan una oversubscription 1:1 en el leaf. Muchos usan una relación de oversubscription 2:1 o 4:1. Pero la mayoría de los centros de datos aseguran que los niveles superiores (discutidos en "Escalando la Topología Clos") en la red Clos tengan una relación de oversubscription 1:1. Así, en una red Clos de tres o cuatro niveles, una relación de oversubscription que no sea 1:1 podría encontrarse en el nivel leaf, pero solo en ese nivel. Por supuesto, a medida que construyes el centro de datos, los operadores podrían elegir comenzar con mayor oversubscription (2:1 o así) y llevarla a 1:1 solo cuando la demanda de ancho de banda se dispare.

Una red 1:1 sobresubscrita también se llama red nonblocking (no bloqueante) (técnicamente, es realmente noncontending), porque el tráfico de un downlink a un uplink no contenderá con tráfico de otros downlinks. Sin embargo, incluso con una relación de oversubscription de 1:1, la topología Clos es técnicamente solo rearrangably nonblocking (no bloqueante rearrangeable). Dependiendo del patrón de tráfico, el hashing de flujo puede resultar en paquetes de diferentes downlinks usando el mismo uplink (como se describe en "Flujos y Congestión"). Si pudieras rearreglar los flujos de diferentes downlinks que terminan en el mismo uplink para usar otros uplinks, podrías hacer la red no bloqueante nuevamente. De ahí el nombre rearrangably nonblocking.

Asumiendo que estamos usando switches de n puertos tanto para leaf como spine, y asumiendo una oversubscription 1:1, el número máximo de servidores que se pueden conectar en la topología Clos mostrada en la Figura 2-1 es n²/2. Para entender esto mejor, usemos switches de cuatro puertos. En la Figura 2-3, si todos los switches son switches de cuatro puertos, es fácil ver cómo solo ocho servidores pueden conectarse a tal red Clos. Los leaves L1-L4 tienen dos puertos que dan hacia el servidor y un puerto a cada spine. Eso permite a cada leaf conectarse a dos servidores. El mismo switch de cuatro puertos como spine puede conectarse a cuatro leaves. Así, cuatro leaves multiplicado por dos puertos de servidor por leaf son ocho servidores. Usando la fórmula proporcionada, 4 × 4/2 = 8 servidores.

![alt text]({6C9E4F96-C90C-4252-B460-B8227E1D50DC}.png)
**[Figura 2-3. Ilustrando las matemáticas de Clos con switches de cuatro puertos]**

Si usas números más realistas, como switches de 64 puertos, el número total de servidores que se pueden conectar es 64²/2 = 2,048 servidores. Si duplicas el número de puertos en el switch y compras switches de 128 puertos, el número total de servidores se cuadruplica a 128²/2 = 8,192 servidores. Esto asume que todos los n puertos son del mismo ancho de banda.

El número total de switches necesarios en una topología Clos de dos niveles completamente construida con switches de n puertos es n + n/2. Para un switch de 64 puertos, por lo tanto, el conteo total de puertos es 64 + 64/2 = 96 switches. Para entender esto, considera que cada switch spine puede soportar n switches leaf. Cada switch leaf puede conectar la mitad de sus puertos a los spines y la otra mitad a los servidores. Un spine puede conectar todos los n puertos a leaves. Así, un switch de n puertos tendrá n leaves conectándose a n/2 spines, dando la fórmula recién mostrada.

Aunque 2,048 servidores es suficientemente grande para la mayoría de empresas pequeñas a medianas, ¿cómo nos lleva este diseño a las decenas de miles o cientos de miles de servidores tan promocionados? Abordamos eso en "Escalando la Topología Clos".

### Velocidades de Enlaces de Interconexión

La implementación más común del modelo Clos que he visto es tener servidores a una velocidad y el enlace inter-switch (ISL) a una velocidad mayor. Por ejemplo, un enlace de servidor 1GbE (Gigabit por segundo Ethernet) se usa con un ISL 10GbE; un enlace de servidor 10GbE se usa con un ISL 40GbE. Al momento de escribir esto, un enlace de servidor 25GbE acoplado con un ISL 100GbE se está convirtiendo en la tendencia.

La razón principal para usar uplinks de mayor velocidad es que puedes usar menos switches spine para soportar la misma relación de oversubscription. Por ejemplo, con 40 servidores conectados a 10GbE, el uso de uplinks 40GbE requiere solo 10 spines, mientras que usar uplinks 10GbE requeriría 40 spines. Esta reducción de cuatro veces en el número de spines es importante para la mayoría de operadores de centros de datos porque reduce significativamente el costo del cableado. También reduce el número de switches que necesitan administrar. Una tercera razón es que un ISL uplink de mayor capacidad reduce las posibilidades de que unos pocos flujos de larga duración y alto ancho de banda sobrecarguen un enlace. Todos estos factores son deseables para la mayoría de operadores de centros de datos hoy.

Unos pocos operadores de centros de datos usan la misma velocidad de enlace relativamente baja para uplinks y downlinks. Esto se hace por tres razones.

La primera y principal razón es permitir la construcción de redes mucho más grandes, incluso con switches de menor conteo de puertos. Por ejemplo, los switches de 32 puertos 40GbE eran el estado del arte alrededor de 2013. Usar solo puertos 40GbE significa que el número total de servidores posibles en una red de dos niveles sería 32²/2 = 512. Si en su lugar divides cada puerto 40GbE en 4 puertos de 10GbE, puedes obtener un máximo de 108 puertos de 10GbE (la implementación del switch previene obtener los completos 128 puertos de 10GbE). Con 108 puertos de 10GbE, puedes construir una red mucho más grande: 108²/2 = 5,832.

La segunda razón es un balance de carga mucho mejor. Usar más switches a la velocidad menor significa, basado en el ejemplo del párrafo anterior, usar 54 switches spine en lugar de solo 16 (la mitad de los 32 puertos 40GbE). Con 54 próximos saltos potenciales para elegir en lugar de 16, el riesgo del problema elefante-ratón se reduce enormemente.

Finalmente, la pérdida de un enlace o nodo spine significa un dominio de falla mucho más fino (ver "Dominio de Falla"). Esto es porque, continuando con nuestro ejemplo anterior, la pérdida de un enlace significaría una reducción de solo 1/54avo del ancho de banda.

Hasta ahora, solo unos pocos operadores de centros de datos muy grandes han usado la arquitectura de uplink de igual velocidad.

### Restricciones Prácticas

Los números calculados teóricamente en la sección anterior no corresponden totalmente con la realidad. Las razones no tienen nada que ver con la topología Clos; más bien, tienen que ver con las limitaciones tecnológicas asociadas con enfriamiento, estándares de dimensionamiento de racks, empaquetado de servidores y tecnología de silicio de switching. Consideremos algunas de estas.

Las limitaciones de espacio del rack limitan los servidores a 40 por rack en los centros de datos más grandes. Pero el enfriamiento y la disponibilidad de energía dictan que la mayoría de los racks alberguen tal vez menos de 40 servidores por rack. La mayoría de los sitios están diseñados para alrededor de 10 KVA (Kilo-Volt-Amperes) de potencia. Si quieres quedarte con enfriamiento por aire, 45 KVA es el límite de potencia posible hoy. Dependiendo de la ubicación, las limitaciones de potencia mantienen a muchas empresas en 20 servidores por rack. La adición de Unidades de Procesamiento Gráfico (GPUs) también puede agregar al consumo de potencia de un servidor, reduciendo aún más el número de servidores que puedes encajar en un rack. Me he encontrado con empresas usando tecnología de microservidor para encajar 96 servidores en un solo rack. Pero los números comunes que he visto son 20 o 40 servidores por rack.

Así como se muestra en la Figura 2-4, con 40 servidores por rack, en un switch de 64 puertos 10GbE, tenemos 24 puertos libres. Si usamos solo 20 de estos para un ancho de banda uplink de 200GbE, obtenemos una relación de oversubscription de 400:200 o 2:1.

![alt text]({247FF455-5BDE-40F7-8B2A-6D8AC1D40D9C}.png)
**[Figura 2-4. Ilustrando la relación de oversubscription]**

Con esta matemática, puedes conectar 64 × 40 = 2,560 servidores en un Clos de dos niveles. Esto es mayor que el número teórico de 2,048 servidores (64 × 32). La mayoría de operadores combinan los 24 puertos de 10GbE en 6 puertos de 40GbE (asumiendo que el silicio de switching lo soporta) pero usan solo 4 para una red de 4 spines. Como se muestra en la Figura 2-4, esto lleva a una oversubscription de 400:160 o 2.5:1 (40 puertos de 10G son 400, y 4 puertos de 40G son 160). Esto es bastante aceptable para estos centros de datos pequeños.

¿Qué pasa con la oversubscription en centros de datos con suficiente potencia para solo 20 servidores por rack? Es un poco más complicado.

El silicio de switching comúnmente disponible hoy es 32 o 64 puertos de 100GbE y 32 puertos de 40GbE. Como se mencionó anteriormente, las empresas deciden una de las combinaciones de velocidad 10GbE/40GbE o 25GbE/100GbE y se adhieren a ellas. No he visto otras ocurrencias como 10GbE/100GbE, aunque 1GbE/10GbE era bastante común en tiempos anteriores. El diseño del silicio de switching y las tecnologías de cableado también previenen una manera simple de conectar 10GbE con 100GbE. Porque los servidores en la mayoría de las empresas no son capaces de 40GbE o 100GbE de tráfico, un montón de puertos 40GbE o 100GbE se dividen en puertos 10GbE o 25GbE, y esos se usan para conectar a servidores. Si asumes enlaces que dan hacia servidores de 25GbE, y no más de 40 servidores por rack, necesitas 10 puertos 100GbE que dan hacia servidores (10 × 100 = 25 × 40). Para una oversubscription 1:1, necesitas 10 puertos uplink 100GbE que dan hacia spines. Poniendo juntos los requerimientos de downlink y uplink, un uso de solo 20 puertos de switch te permite conectar los servidores con spines con oversubscription 1:1 completa. Esto deja demasiados puertos sin usar en un switch. Por lo tanto, las organizaciones con huellas de servidor más pequeñas eligen dual-attachar servidores, para terminar con 40 puertos que dan hacia servidores.

Los que usan más servidores por rack, como 96 servidores por rack, terminan con 96 × 25, o 24 puertos, de 100GbE con 8 puertos de 100GbE sobrantes para uplinks. Eso lleva a una relación de oversubscription de 3:1, o si usan solo 4 puertos de 100GbE, una relación de oversubscription de 6:1.

En resumen, aunque los operadores de centros de datos quieren un switch de mayor conteo de puertos para construir redes más grandes, también quieren un switch de menor conteo de puertos para cada leaf. Para satisfacer estas necesidades, los vendedores de switch de silicio usualmente proporcionan dos (si no más) variaciones de silicio de switching, uno para los spines y uno para el leaf. Las familias Trident y Tomahawk de Broadcom son un ejemplo de esta división.

### Dominio de Falla de Grano Fino

Con más de dos spines, la pérdida de un solo enlace o un nodo spine no es catastrófica. Los proveedores de gran escala web y algunos otros usan hasta 16 o 32 spines. Cuatro spines es lo mínimo que he encontrado. Así, con 16 spines, la pérdida de un solo nodo spine o enlace resulta en solo una reducción de 1/16avo del ancho de banda total. Incluso con cuatro spines, la pérdida es un cuarto en oposición a la mitad.

Además, la pérdida de un solo enlace afecta solo el tráfico hacia y desde el leaf que perdió el enlace al spine. El resto de la red continúa usando el ancho de banda completo. Las fallas de enlace son mucho más comunes que las fallas de nodo, así que este dominio de falla es tan fino como se puede obtener. El mismo análisis de dominio de falla también entra en juego cuando un nodo se actualiza.

Considera una topología con spines S1 a través de Sn y leaves L1 a través de Lm. Cuando el enlace falla entre, digamos, leaf L1 y spine S1, todas las otras leaves dejan de usar S1 para alcanzar L1. Es posible que el tráfico que llega a S1 alcance L1 rebotando el tráfico a través de otro leaf y spine. Por ejemplo, S1 puede enviar el paquete a L1 vía L2 y S2. Pero el tráfico rebotando de ida y vuelta entre leaves y spines resultaría en congestionar los enlaces de esos leaves. Esto a su vez causaría daño colateral al tráfico que ni siquiera está fluyendo hacia o desde el leaf afectado. Pero a diferencia de STP, los protocolos de routing restringen el impacto de un enlace fallido a solo los nodos conectados a ese enlace, y nada más.

En contraste a perder un spine o un enlace a un spine, la pérdida de un leaf afecta todos los servidores conectados a él. En centros de datos grandes, esto no es muy problemático porque tienen cientos y miles de racks, así que el trabajo en los servidores perdidos puede simplemente abandonarse y reprogramarse en otros servidores. Los centros de datos más pequeños colocan dos switches leaf en cada rack y conectan los servidores en cada rack a ambos leaves. Discutimos esto más en "Modelos de Conexión de Host".

Las fallas sistémicas del plano de control pueden afectar toda la red. Los centros de datos más pequeños no tienen mucha protección de tales fallas excepto reducir las posibilidades de tales fallas usando protocolos de control robustos y maduros y manteniendo la red simple. Los centros de datos más grandes dividen la red en secciones y aseguran que no exista un solo punto de falla a través de estas secciones. Pero nota que no hay fallas sistémicas del estilo encontrado en redes access-agg debido al uso de routing, no bridging, para switching de paquetes.

## Escalando la Topología Clos

Hasta ahora, hemos visto cómo una topología Clos de dos niveles puede soportar 8,192 servidores. ¿Cómo nos lleva este diseño a las decenas de miles o cientos de miles de servidores tan promocionados? Para eso, mostramos qué elegantemente escala la topología Clos para construir redes mucho más grandes.

Lo importante a recordar es que a medida que agregamos niveles adicionales, asumimos una relación de oversubscription 1:1 entre cada conjunto de capas excepto en el nivel más bajo.

Hay un par de maneras de construir una red Clos de tres niveles. Ilustrarlas es más fácil usando switches de cuatro puertos. Por lo tanto, la Figura 2-5 muestra un Clos de dos niveles construido con switches de cuatro puertos, seguido por dos variaciones de un Clos de tres niveles también usando switches de cuatro puertos.

En una topología Clos de dos niveles, los spines usan los cuatro puertos para conectar a leaves, mientras que los leaves usan dos puertos para conectar a los servidores y dos puertos para conectar a los dos spines. Esto lleva a un total de ocho servidores, como se predijo por la fórmula que mencionamos anteriormente, 4 × 4/2 = 8.

Una manera de construir una topología Clos de tres niveles es tomar la topología Clos de dos niveles de la Figura 2-5(a) pero en lugar de conectar servidores directamente a los leaves, crear otro nivel conectando otra fila de switches. Esto lleva a la topología mostrada en la Figura 2-5(b). Porque podemos soportar ocho servidores con una topología de dos niveles, podemos soportar ocho nuevas filas de switches, que ahora se convierten en los switches leaf. Estos también son switches de cuatro puertos, lo que significa que tienen dos puertos que dan hacia servidores y dos uplinks. Así, obtenemos 16 servidores con un Clos de 3 niveles usando switches de 4 puertos. El modelo en la Figura 2-5(b) es un modelo de tres niveles popularizado por Facebook. Llamo a esto el modelo virtual chassis porque algunos vendedores construyen un solo switch grande basado en chassis que alberga las dos capas representadas por la caja punteada (ver "Un Tipo Diferente de Chassis para Clos" para más detalles).

Otra manera de construir una topología Clos de tres niveles es tomar dos puertos de los switches spine en la topología Clos de dos niveles y usarlos para conectar a otra capa de switches (la capa superior en la figura), como se muestra en la Figura 2-5(c). Este modelo es usado por Microsoft, Amazon y muchos otros operadores de centros de datos de tamaño mediano a muy grande. Este modelo se llama comúnmente el modelo pod o cluster. Cada grupo de cuatro switches que originalmente eran parte de la topología Clos de dos niveles ahora forman una unidad a menudo llamada pod o cluster. La Figura 2-5(c) muestra que podemos tener cuatro pods usando solo switches de cuatro puertos. La nueva capa de switches que conecta los pods se llama con diferentes nombres: algunos se refieren a este nivel como switches super-spine o switches spine inter-pod, mientras que otros simplemente re-etiquetan los tres niveles en los cuales el spine se convierte en el nivel más alto, y lo que llamamos spine-leaf en la topología Clos de dos niveles se convierte en leaf-ToR en la topología Clos de tres niveles. En este libro, seguimos la terminología leaf, spine, super-spine.

![alt text]({E4534A23-B0E2-429D-8966-00DCCE1F9333}.png)
**[Figura 2-5. Topología Clos de tres niveles con switches de cuatro puertos]**

Esta topología se adhiere a mantener una oversubscription de 1:1. Como se esperaba con un switch de cuatro puertos, obtenemos un ECMP de dos en cada nivel de la topología hasta la capa leaf.

Estas imágenes están destinadas simplemente a ilustrar la manera en que se construyen las topologías de tres niveles. Podrías concluir que con solo switches de cuatro puertos, necesitamos más switches que servidores. Pero esto no es cierto en el mundo real. Al igual que la fórmula para un Clos de dos niveles, el número de servidores que puede ser soportado por una red Clos de tres niveles construida con switches de n puertos es n³/4. Para un switch de 64 puertos, el número total de servidores que puede ser soportado es 64³/4 = 65,536. Recuerda, en un Clos de 2 niveles, el número de servidores que podía ser soportado era 2,048. Este es un aumento significativo. Con switches de 128 puertos, podemos soportar 128³/4 = 524,288 servidores. Esta ecuación se cumple para ambas maneras de construir redes Clos de tres niveles.

El número total de switches necesarios en una topología Clos de tres niveles completamente construida está dado por la fórmula n + (n²). Con switches de 64 puertos, obtenemos 64 + (64²) = 4,160 switches. Para entender esto, usemos el modelo pod, sabiendo que el total de este modelo también será el mismo para el modelo virtual chassis. Cada pod tiene tantos spines como la mitad del número de puertos, n/2, y cada spine soporta tantos leaves como la mitad del número de puertos, que también es n/2. Así, cada pod tiene (n/2 + n/2) = n switches. Cada spine conecta hasta la mitad del número de sus puertos en un switch super-spine, y sabemos que hay tantos switches super-spine como puertos, que es n. Así, cada uno de los n switches super-spine se conecta en una red de n switches spine, produciendo un número total de switches dado por la fórmula n + (n × n) = n + n² switches.

### Comparando los Dos Modelos de Tres Niveles

Donde hay una opción, hay una pregunta de cuál es mejor. Esta sección contrasta los beneficios del modelo virtual chassis y del modelo pod basado en dos criterios: cargas de trabajo en la red, y facilidad de crecimiento.

#### Compatibilidad de Aplicaciones

Los dos modelos difieren en qué tan uniforme es el flujo de tráfico, lo que a su vez tiene implicaciones para la división de trabajo en tu red.

Refiriéndose de vuelta a la Figura 2-5, en el modelo virtual chassis (b), la ruta de cualquiera de los leaves (etiquetados T× en la figura) a cualquier otro leaf es mucho más uniforme que en el modelo pod (c). El modelo pod tiene un promedio de tres saltos de cualquier servidor en un pod a otro servidor en el mismo pod, pero cinco saltos a otro servidor en un pod diferente. Así hay dos latencias distintamente diferentes, una dentro del pod y una a través de pods. En el modelo virtual chassis, cada servidor está en promedio cinco saltos de distancia de cualquier otro servidor, así que la latencia es mucho más uniforme a través de toda la red.

Por lo tanto, los modelos sirven diferentes necesidades de carga de trabajo. Los centros de datos que tienden a ejecutar una sola aplicación, como Facebook, tienden a usar el modelo virtual chassis. Por otro lado, los operadores de centros de datos que operan una nube y que necesitan localizar instancias de clientes tienden a usar el modelo pod. El modelo pod también permite a los operadores ejecutar diferentes aplicaciones en cada pod, variando el tamaño del pod según sea necesario. Sin embargo, no es incomún que sitios con una sola aplicación usen el modelo pod.

#### Construcción del Centro de Datos

Tanto como sea posible, los operadores de centros de datos no quieren recablear la red. Después de que está cableada, están dispuestos a agregar nuevos nodos o enlaces y reemplazar unidades fallidas, pero prefieren no recablear un enlace existente de su posición actual a otra. Con esa perspectiva en mente, veamos cómo podemos construir incrementalmente cada una de las dos topologías según se requiera. Por "construir incrementalmente," me refiero a cómo puedes comenzar con solo tantos switches como necesites inicialmente y construir hasta la capacidad total planeada. No hace falta decir que cuando está completamente construido, tanto la arquitectura pod como la virtual chassis usan el mismo número total de switches para una capacidad dada.

En el modelo virtual chassis, comienzas con el número mínimo de switches super-spine y spine dentro de un chassis virtual para construir la red. Este número debe ser multiplicado por el número de chassis virtuales necesarios para preservar la oversubscription deseada. Además, necesitarás suficientes switches leaf para manejar el conteo mínimo de servidores. En el modelo pod, puedes comenzar con menos switches super-spine si la mayoría del tráfico está confinado al pod. Desafortunadamente, esto no es posible en el modelo virtual chassis.

Asumiendo switches de 32 puertos 100GbE—un modelo común al momento de escribir esto—puedes construir una topología pod para un cluster de 200 servidores usando cinco switches leaf (asumiendo 40 servidores por rack) y cinco switches spine, asumiendo una relación de oversubscription de 2:1 (dos puertos que dan hacia servidores por cada puerto uplink) para un total de 10 switches. En el modelo virtual chassis, necesitarás cinco chassis virtuales, cada uno con un spine y cinco switches super-spine para un total de (5 + 1) × 6 + 5 switches = 41 switches.

Por esta razón, la mayoría de operadores de centros de datos que he visto tienden a usar el modelo pod para construir centros de datos. El modelo virtual chassis se usa a menudo cuando el operador del centro de datos tiene un plan de expansión muy claro y sabe que la inversión inicial no será desperdiciada.

## Implicaciones de la Topología Clos

En esta sección, consideramos algunas de las implicaciones de la topología Clos. Estas observaciones son importantes porque afectan la vida día a día de un operador de red. A menudo, no integramos los impactos de un nuevo ambiente o elección de diseño en todos los aspectos de nuestro pensamiento. Estas derivadas de segundo orden de la red Clos ayudan a un operador de red a reconsiderar la gestión día a día de redes de manera diferente a como lo hicieron previamente.

### Repensando Fallas y Resolución de Problemas

Porque la topología Clos permite construir redes grandes con switches relativamente más pequeños, los operadores de red pueden decidir reemplazar switches grandes de múltiples racks basados en chassis con múltiples siliconesde switching con un switch simple de factor de forma fijo (usualmente un rack) alimentado por un solo silicone de switching. Un beneficio clave de estos switches de factor de forma fijo es que fallan de maneras simples. En contraste, un chassis grande puede fallar de maneras complejas porque hay tantas "partes móviles." Las fallas simples permiten resolución de problemas más simple y, mejor aún, repuestos más asequibles, permitiendo a los operadores intercambiar switches fallidos con buenos en lugar de resolver problemas de una falla en una red viva. Así, la resistencia se convierte en una propiedad emergente de las partes trabajando juntas en lugar de una característica de cada caja.

### Cableado

Los switches de factor de forma fijo crean la necesidad de gestionar muchos cables. Los operadores de red más grandes todos tienen alguna tecnología de verificación de cables desarrollada internamente. Un proyecto de código abierto llamado Prescriptive Topology Manager (PTM), que coautoré, maneja la verificación de cables. Esta idea ha sido copiada y usada como soluciones específicas de vendedor. Un cliente grande que conocía dijo que PTM les ahorró varios dolores de cabeza porque tenían hasta 30% de fallas de cableado, y PTM ayudó a la compañía a detectar un problema durante el cableado en oposición a encontrarlo como la fuente oculta de problemas de rendimiento de aplicaciones. En el Capítulo 18, vemos cómo podemos construir una verificación de cableado usando un playbook de Ansible. Esto proporciona la mayoría de los beneficios de PTM para aquellos cuyas plataformas no soportan PTM.

### Gestión de Inventario Simplificada

Construir una red grande con solo switches de factor de forma fijo también simplifica la gestión de inventario. Porque cualquier switch de red es como cualquier otro, o hay como máximo un par de variaciones, es fácil almacenar dispositivos de repuesto y reemplazar uno fallido con uno funcionando. Esto hace que el modelo de inventario de switch o router de red sea similar al modelo de inventario de servidor. Este inventario simplificado fue una razón prominente para cambiar al modelo estándar Intel/Linux para servidores.

### Automatización de Red

Con tantos switches de factor de forma fijo, ya no es posible configurar manualmente la red. La automatización de red se convierte en un must-have en oposición a una arquitectura nice-to-have. Discutimos automatización de red en mayor detalle en el Capítulo 10.

## Algunas Mejores Prácticas para una Red Clos

En esta sección, cubrimos algunas mejores prácticas en una topología Clos. Las dos mencionadas aquí específicamente abordan errores que he visto cometer por ingenieros que aún se aferran a la manera de pensar access-agg-core.

### Uso de Múltiples Enlaces Entre Switches

La manera más común de aumentar el ancho de banda disponible en la red access-agg-core es agregar enlaces adicionales entre el switch de acceso y el switch de agregación y convertir estos múltiples enlaces en un port channel (también conocido como bond o link aggregation). ¿Así que no sería una buena idea agregar más enlaces entre el leaf y el spine, o entre el spine y el super-spine, de manera similar en lugar de agregar un spine adicional?

La respuesta es no, en la mayoría de los casos. La razón es cómo los protocolos de routing típicamente se comportan en tal topología cuando los enlaces fallan. Para entender esto, usemos una topología simplificada de una red Clos, redibujada en la Figura 2-6.

![alt text]({C30B892D-9742-4434-B5C5-8D6BC6464997}.png)
**[Figura 2-6. Ilustrando el problema de usar múltiples enlaces]**

La Figura 2-6(a) muestra múltiples enlaces entre el switch L2 y los spines S1 y S2. No importa si estos enlaces son bonds o solo enlaces ruteados individuales. Desde la perspectiva de L1, ve dos rutas de costo igual a L2, vía tanto S1 como S2. Hasta ahora, todo bien.

Ahora considera una falla de un enlace entre L2 y S1, como se muestra en la Figura 2-6(b). Desde la perspectiva de L1, todavía ve dos rutas de costo igual a L1. Esto resulta en que envíe cantidades iguales de tráfico a través de tanto S1 como S2 destinado a L2. Esto es malo porque S1 tiene solo la mitad del ancho de banda de S2. Como resultado, flujos aleatorios sufren drops de paquetes aumentados o latencia aumentada. Cuando esto se manifiesta como rendimiento degradado de aplicación, el problema puede ser difícil de rastrear.

Si los dos enlaces se tratan como un bond, el comportamiento es diferente con diferentes protocolos de routing. En Border Gateway Protocol (BGP), podemos usar una característica llamada link bandwidth extended community para enviar tráfico proporcional a S1 y S2, pero la manera de hacer que esto funcione en presencia de múltiples enlaces y fallas de enlace no se soporta comúnmente. Usando Open Shortest Path First (OSPF) o Intermediate System to Intermediate System (IS-IS), la falla del enlace resultaría en una caída en el costo del enlace, y L1 simplemente dejaría de usar S1 como una ruta a L2. Así que OSPF e IS-IS tampoco pueden manejar esto.

Por lo tanto, no consideres usar múltiples enlaces para ancho de banda aumentado. En su lugar, agrega nodos spine (o leaf) adicionales y mantén el conteo de enlaces uniforme entre nodos.

### Uso de Spines Solo como Conector

El modelo Clos puro usa spines solo como conectores para nodos leaf. Pero a veces los spines juegan otro papel también, como puntos de salida al mundo externo, como se muestra en la Figura 9-1. En tal escenario, algunos operadores podrían decidir conectar solo algunos de los spines al router de conexión externo. Esto es malo porque resulta en que esos spines reciban más que su parte del tráfico. Por ejemplo, un spine usado tanto para comunicación interna como externa será pedido de manejar más tráfico del que el modelo asume. Este tráfico adicional puede causar hotspots en esos spines. Además, estos spines de caso especial cambian las características de falla de la red. Por ejemplo, si solo dos de cuatro spines se usan para conectividad al mundo externo, la pérdida de un enlace a uno de estos dos spines reduce a la mitad el ancho de banda disponible para comunicación externa.

Así que asegúrate de que si usas los spines para algo más que como conectores, ningún spine sea tratado especialmente. De esa manera, preservas el dominio de falla de grano fino y reduces el riesgo de hotspots. Este es un modelo mental más simple de los spines y hace más fácil entender qué está pasando con la red. A pesar de lo que dicen los vendedores, simple no es una palabra peyorativa. Es una fortaleza, no una debilidad.

### Uso de Chassis como Switch Spine

Algunos operadores de red tienen miedo de lidiar con redes Clos de tres niveles. Así que piensan que para el spine si pueden usar un switch chassis con mucho más puertos que el leaf, pueden construir una red más grande usando solo una red de dos niveles. Por ejemplo, con un switch spine chassis de 256 puertos y un switch leaf de 64 puertos, puedes construir 256 × 32 = 8,192 servidores en lugar de los 2,048 switches disponibles con solo switches de 64 puertos. Más importante, el ingeniero de red podría estar preocupado con el costo y esfuerzo de cableado en una red de tres niveles, comparado con quedarse con solo la red de dos niveles.

Aunque esta proposición puede sonar atractiva, hay muchas consideraciones que argumentan en contra. Las redes más pequeñas pueden arreglárselas con solo una red de dos niveles. Pero a medida que las redes crecen más grandes, hay un trade-off que hacer entre costo y falla completa de red. Una red de dos niveles tiene menos protección de una falla sistémica que una red de tres niveles.

Además, como se describió en el capítulo anterior, cuando un switch chassis falla, falla de maneras complejas, complicando la tarea de resolución de problemas. Con un switch de factor de forma fijo, puedes reemplazar el switch problemático, restaurando la salud de la red, y resolver problemas del switch problemático fuera de la red viva.

Otra razón para reconsiderar el uso del enfoque de switch chassis es que hace una gestión de inventario simple más compleja, como se discutió en "Gestión de Inventario Simplificada". Finalmente, switches de factor de forma fijo ASIC único de 128 puertos más grandes ya están disponibles, permitiéndote construir una red más grande sin recurrir a los switches chassis.

Conozco clientes que eligieron el enfoque de switch chassis y se arrepintieron de esta elección debido a las razones descritas. Como LinkedIn, Dropbox y muchos otros han documentado públicamente, todos se han movido lejos de soluciones basadas en chassis a solo switches de factor de forma fijo.

---

## UN TIPO DIFERENTE DE CHASSIS PARA CLOS

Un chassis es una pieza modular de hardware que alberga linecards junto con una o más linecards de gestión central. Las linecards tienen los puertos de switching. Todas las linecards están conectadas vía un backplane propietario o cross-connect. Un apodo común para este cross-connect interno es el crossbar. La caja de agregación en el modelo access-agg-core es casi siempre este tipo de chassis.

Con el advenimiento de Clos, un tipo diferente de chassis ha evolucionado. Esto se ejemplifica por diseños como el Backpack de Facebook. La razón de ser de estos diseños es reducir el costo de cableado de construir un centro de datos grande. Para hacer esto, construyes un chassis usando una topología Clos como el crossbar a través de todas las linecards de un chassis. Por ejemplo, puedes tomar el modelo virtual chassis de la Figura 2-5(b) y construir una sola caja de hardware que albergue la topología Clos de dos niveles en la caja etiquetada chassis virtual como el cross-connect. Los puertos externamente visibles son las salidas de todos los leaves en la imagen. El crossbar ejecuta un protocolo de routing estándar igual que la topología Clos externa.

Todo el chassis resuelve solo el problema de cableado. A diferencia de un chassis tradicional, este chassis no tiene linecard central o tarjetas que gestionen todo el chassis. Cada linecard se gestiona como un router separado. El cross-connect Clos interno puede opcionalmente exponerse al mundo externo, dependiendo de la implementación.

Este no es un modelo muy popular, pero unas pocas compañías prominentes han adoptado este modelo en su centro de datos.

---

## Modelos de Conexión de Host

En el centro de datos moderno, hosts con una o dos NICs son más comunes. Los servidores se conectan a la red vía un punto de conexión único a un solo leaf o están dual-conectados, como se muestra en la Figura 2-7, con un enlace cada uno a dos leaves diferentes. Las NICs dual-conectadas son populares en el centro de datos empresarial, pero no se usan en centros de datos grandes. La razón principal para dual attachment es que el operador no puede permitirse perder incluso un solo rack de servidores si un leaf se cae, ya sea debido a mantenimiento planificado o falla. Este es usualmente el caso con centros de datos más pequeños.

![alt text]({472258B1-3998-4466-B40A-121E5E3B79D4}.png)
**[Figura 2-7. Modelos de host dual-conectado]**

Cuando los hosts están dual-conectados, algunos operadores eligen usarlos solo en modo active-standby; es decir, solo un enlace está activo a la vez. En este caso, el operador está interesado solo en asegurar que una falla de enlace no corte un servidor de la red. Pero la mayoría de operadores prefieren usar ambos enlaces. En este caso, hay tres modelos posibles, como se muestra en la Figura 2-7. El modelo más común que he visto es usar los dos enlaces en el host como un bond (también conocido como port-channel o link aggregation). Esto se muestra en la Figura 2-7(a). Desde el lado del servidor, se ve como un bond IEEE 802.3ad estándar. En el lado del switch, el método más común es usar un protocolo propietario del vendedor comúnmente llamado MLAG. Diferentes vendedores tienen su nombre específico para este protocolo propietario. Cisco lo llama vPC, mientras que Cumulus lo llama CLAG, y Arista lo llama MLAG. Este protocolo ofrece la magia para hacer que el host piense que está conectado a un solo switch con un bond (o port channel).

Cuando MLAG se usa en conjunto con una tecnología de virtualización de red como Ethernet VPN (EVPN), el enlace entre los dos leaves conectando el host podría no estar presente, como se muestra en la Figura 2-7(b).

Un tercer modelo es usar routing desde el host para usar ambos enlaces en reenvío de tráfico. Esto se muestra en la Figura 2-7(c).

En las redes empresariales más viejas, otro modelo llamado MAC pinning era común con el uso de NICs duales con un hipervisor. En este modelo, las dos NICs se usaban de tal manera que el hipervisor deliberadamente elegía paquetes balanceados en carga a través de los dos enlaces basado únicamente en la dirección MAC fuente del paquete.

## Resumen

En este capítulo, profundizamos en muchos aspectos de la topología Clos, que es el bloque de construcción fundamental del centro de datos moderno. En el siguiente capítulo, consideramos una implicación primaria de la topología Clos: el surgimiento de la desagregación de red.

## Referencias

Clos, Charles. "A study of non-blocking switching networks." Bell System Technical Journal, Vol 32, Issue 2, March 1953.

---

**Nota sobre las figuras**: Este documento hace referencia a las siguientes figuras que deberían incluirse:

- Figura 2-1: Ilustración de una topología Clos común
- Figura 2-2: Topología Clos clásica de tres etapas  
- Figura 2-3: Ilustrando las matemáticas de Clos con switches de cuatro puertos
- Figura 2-4: Ilustrando la relación de oversubscription
- Figura 2-5: Topología Clos de tres niveles con switches de cuatro puertos
- Figura 2-6: Ilustrando el problema de usar múltiples enlaces
- Figura 2-7: Modelos de host dual-conectado

Cada figura debe mantener su diseño y contenido original, solo traduciendo las etiquetas de texto al español.