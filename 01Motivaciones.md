# CAPÍTULO 1. 
# Las Motivaciones para una Nueva Arquitectura de Red

"Una vez, hubo lo que hubo, y si nada hubiera sucedido, no habría nada que contar. " 
—Charles de Lint

Si las aplicaciones nunca hubieran cambiado, habría otra historia que contar en lugar de la que tienes en tus manos. Una aplicación distribuida está en una danza con la red, y en esta danza, la aplicación lleva el ritmo. La historia de la red moderna del centro de datos comienza cuando la red quedó descolocada al cambiar la aplicación de ritmo.

Comprender esta transición es útil no solo para entender por qué un cambio era necesario, sino también para superar ciertos obstáculos mentales que aún persisten. Con frecuencia me encuentro con clientes que desean construir una red moderna, pero que siguen aferrándose a formas tradicionales de pensar. Los desarrolladores de aplicaciones procedentes del entorno empresarial también tienden a pensar de maneras que son contrarias a los principios del centro de datos moderno.

Este capítulo te ayudará a responder preguntas como:
- ¿Cuáles son las características de las nuevas aplicaciones?
- ¿Qué es una red de acceso-agregación-núcleo?
- ¿En qué formas falló esta arquitectura ante las nuevas aplicaciones?

---

### **El Baile entre Aplicación y Red**

La Figura 1-1 muestra cómo las aplicaciones han evolucionado desde monolitos únicos hasta el modelo altamente distribuido de microservicios. Con cada etapa de evolución, los requisitos que imponen a la red también han cambiado.

![alt text]({DD6C39BC-AF15-4C1F-94D3-EDF540A0C922}.png)

**Figura 1-1. La evolución de la arquitectura de aplicaciones**

En la era de las aplicaciones monolíticas, que generalmente se ejecutaban en mainframes, las demandas sobre la red eran mínimas. Las interconexiones eran propietarias, al igual que los protocolos (piensa en SNA o DECnet). En consonancia con la etapa inicial del desarrollo de redes y aplicaciones distribuidas, los requisitos de ancho de banda eran insignificantes según los estándares actuales.

La siguiente generación de aplicaciones surgió con la proliferación de estaciones de trabajo y PCs. Esta ola se caracterizó por el auge de la arquitectura cliente-servidor. Las redes comenzaron a volverse más sofisticadas, como lo demuestra el surgimiento de la red de área local (LAN). La demanda de red aumentó, aunque aún era modesta en comparación con los niveles actuales. Con el tiempo, los datos intercambiados por las aplicaciones pasaron de contener solo texto e imágenes a incluir audio y video. Como corresponde a una tecnología en crecimiento, abundaban las interconexiones y protocolos, muchos de ellos propietarios. Ethernet, Token Ring y la Interfaz de Datos Distribuidos por Fibra (FDDI) fueron las interconexiones más populares. Las velocidades de interconexión alcanzaron un máximo de 100 Mbps. Protocolos como IPX de Novell y VINES de Banyan Systems compitieron con IP por el dominio de los protocolos de red de capa superior. Las empresas desconfiaban de la pila TCP/IP, que era de código abierto y libremente disponible. Muchas apostaron por sus contrapartes comerciales. Las aplicaciones estaban aisladas dentro de la empresa, sin posibilidad de acceso desde el exterior, ya que la mayoría de estos protocolos superiores no estaban diseñados para funcionar a gran escala ni entre empresas. Hoy en día, todos esos protocolos comerciales han quedado reducidos a meras notas al pie en la historia de las redes. Ethernet y TCP/IP ganaron. Los estándares abiertos y el software de código abierto obtuvieron su primera gran victoria sobre los sistemas propietarios.

A continuación llegó la omnipresencia de internet y el triunfo definitivo de la pila TCP/IP. Las aplicaciones rompieron las barreras del jardín amurallado de las empresas y comenzaron a diseñarse para ser accesibles desde cualquier parte del mundo. Al permitir que los clientes se conectaran desde cualquier lugar, la escala que debían soportar los servidores aumentó significativamente. En la mayoría de las empresas, una única instancia de servidor no podía manejar toda la carga de todos los clientes. Además, un servidor único representaba un punto único de falla. Por ello, se popularizó ejecutar múltiples instancias de servidores detrás de un balanceador de carga. A su vez, los servidores se dividieron en múltiples unidades: típicamente, el frontend web, la lógica de aplicación y la base de datos o almacenamiento.

Ethernet se convirtió en la interconexión *de facto* dentro de las empresas. Junto con TCP/IP, formó la base sólida de las redes empresariales y sus aplicaciones. Todavía recuerdo el día, a mediados o finales de 1998, cuando mi dirección anunció el fin del desarrollo de Token Ring y FDDI en las familias de switches Catalyst 5000 y 6500. El éxito de Ethernet en el entorno empresarial también comenzó a desplazar a otras interconexiones, como la Red Óptica Síncrona (SONET), en las redes de proveedores de servicios. Al final de esta etapa, Gigabit Ethernet era la interconexión más popular en las redes empresariales.

Con el continuo aumento del poder de cómputo, resultó imposible que la mayoría de las aplicaciones aprovecharan todo el potencial de procesamiento de la CPU. Este exceso de capacidad computacional se agravó cuando los avances en la fabricación de procesadores permitieron integrar más de un núcleo en un solo chip.

La virtualización de servidores fue inventada para maximizar el uso eficiente de las CPUs. Este enfoque resolvió dos necesidades independientes. Primero, ejecutar múltiples servidores sin necesidad de múltiples nodos físicos hizo el modelo más rentable. Segundo, en lugar de reescribir aplicaciones para que fueran multihilo y paralelas, la virtualización permitió a las empresas reutilizar sus aplicaciones existentes ejecutándolas en unidades aisladas llamadas máquinas virtuales (VM).

El sistema operativo (SO) predominante para el desarrollo de aplicaciones en el entorno empresarial era Windows. Los sistemas operativos basados en Unix, como Solaris, eran menos populares como plataformas de aplicaciones, en parte por el alto costo de las estaciones de trabajo que ejecutaban estos SO, y también por el mercado fragmentado de estos sistemas operativos, lo que dificultaba el desarrollo de aplicaciones. No había un líder claro en el segmento de sistemas operativos estilo Unix: todos parecían similares a alto nivel, pero diferían en muchos detalles. Linux, por su parte, se estaba estabilizando y ganando popularidad, pero aún no había superado la brecha entre adoptantes tempranos y el desarrollo masivo.

El éxito de internet, especialmente del web, significó que el flujo de información en línea pasó de ser un goteo a convertirse en una manguera a presión. Encontrar información relevante se volvió crítico. Los motores de búsqueda comenzaron a competir por la supremacía. Google, un entrante tardío en comparación con otros motores, finalmente superó a todos. Incluso entró en el léxico como verbo, sinónimo de búsqueda en la web, al igual que Xerox se usó (y aún se usa en algunas partes del mundo) como sinónimo de fotocopia. En el momento de escribir estas líneas, Google manejaba 3.500 millones de búsquedas diarias, en promedio 40.000 por segundo. Para manejar esta escala, los servidores se desagregaron aún más, y surgieron nuevas técnicas, especialmente arquitecturas de aplicaciones basadas en clústeres, como MapReduce. Esto implicó un cambio histórico: del predominio de la comunicación cliente-servidor al predominio del tráfico entre servidores.

Linux se convirtió en el SO predominante para este nuevo tipo de aplicaciones. La filosofía del desarrollo de aplicaciones en Unix (encarnada ahora en Linux) consistía en diseñar programas que hicieran una sola cosa, la hicieran bien y pudieran trabajar en conjunto con otros programas similares para ofrecer servicios complejos. Por ello, los servidores se descompusieron aún más, un movimiento que hoy se conoce como "microservicios". Esto impulsó el auge de los contenedores, que son más ligeros que las máquinas virtuales. Si todo se ejecutaba en Linux, arrancar una máquina completa parecía un costo excesivo solo para ejecutar una pequeña parte de un servicio más amplio.

El auge de Linux y la economía de gran escala llevaron al surgimiento de la nube, un servicio que para muchas empresas eliminó las complicaciones de gestionar una organización de TI. La nube eliminó la necesidad de decidir qué comprar, cuánto comprar, y cómo escalar, actualizar y solucionar problemas de la infraestructura de red y cómputo. Y lo hizo a un costo que para muchos es solo una fracción del que supondría construir y administrar su propia infraestructura. La historia de la nube es más matizada que esto, pero volveremos a ella más adelante.

La escala de clientes soportada en una infraestructura en la nube superó con creces las tecnologías desplegadas en entornos empresariales. Los contenedores y las redes en la nube también permitieron una comunicación mucho más intensa entre servidores, como en el caso de nuevas aplicaciones como los motores de búsqueda. Todas estas nuevas aplicaciones exigieron también un mayor ancho de banda de la red, y Ethernet de 10 Gbps se convirtió en la interconexión común. Las velocidades de interconexión han seguido aumentando, con switches recientes que ya soportan Ethernet de 400 Gbps.

La escala, el cambio en el estilo de comunicación de las aplicaciones y el creciente carácter distribuido de estas impusieron nuevas demandas a la red. Ahora examinemos el otro lado de esta danza: la red, lo que existía en ese momento y por qué ya no podía seguir el ritmo del nuevo baile.

---

### **El Diseño de Red del Cambio de Siglo**

La Figura 1-2 muestra el diseño de red que dominó a finales del siglo pasado. Esta era la red con la que intentaban "bailar" las aplicaciones modernas del centro de datos. Este diseño se conoce como **acceso-agregación-núcleo**, a menudo abreviado como **acceso-agg-núcleo** o simplemente **acceso-agg**.

![alt text]({2B76544E-7989-4B23-86C5-BB8C09FE933E}.png)
**Figura 1-2. Arquitectura de red acceso-agregación-núcleo**

Los puntos finales o nodos de cómputo se conectan a switches de acceso, que son la capa inferior en la Figura 1-2. Los switches de agregación, también llamados switches de distribución, a su vez se conectan al núcleo de red, vinculando así la red de acceso al resto del mundo. Los enlaces explícitos entre los switches de agregación y los de núcleo no se muestran, ya que varían entre redes y son mayormente irrelevantes para la discusión que sigue.

La razón para tener dos switches de agregación, por supuesto, era evitar el aislamiento de la red si uno de ellos fallaba. En ese momento, se consideraba que dos switches eran suficientes para garantizar tanto el rendimiento como la redundancia, aunque con el tiempo se demostró que eran insuficientes.

El tráfico entre los switches de acceso y los de agregación se reenvía mediante **puenteo (bridging)**. Por encima de los switches de agregación, los paquetes se reenvían mediante **enrutamiento (routing)**. Por tanto, los switches de agregación eran "cajas Jano", con la cara sur (hacia abajo) realizando puenteo y la cara norte (hacia arriba) realizando enrutamiento. Esto se indica en la Figura 1-2 con la presencia de L2 y L3, que se refieren a las capas 2 (puenteo) y 3 (enrutamiento) del modelo OSI.

---

### **Direccionalidad en los Diagramas de Red**

Los ingenieros de red dibujan los diagramas con el equipo de red en la parte superior y los nodos de cómputo en la parte inferior. Las direcciones cardinales como "norte" y "sur" tienen significados específicos:

- **Tráfico norte (northbound)**: va desde los nodos de cómputo hacia la red y hacia internet.
- **Tráfico sur (southbound)**: viene desde internet hacia los nodos locales.
- **Tráfico este-oeste (east-west)**: fluye entre servidores dentro de la misma red.

Este tráfico este-oeste era escaso en la era cliente-servidor, pero es el patrón dominante en las aplicaciones modernas del centro de datos, que son altamente distribuidas y basadas en clústeres.

---

### **Los Atractivos del Puenteo**

La arquitectura acceso-agg-núcleo depende fuertemente del puenteo, a pesar de que surgió en una época en que internet ya era un fenómeno. Si el enrutamiento IP era lo que impulsaba internet, ¿por qué las redes empresariales optaron por el puenteo y no por el enrutamiento?

Había tres razones principales:
1. El auge del conmutado de paquetes en silicio.
2. El auge de pilas de software de red propietarias en las empresas.
3. La promesa de configuración cero del puenteo.

#### **Conmutación de Paquetes por Hardware**

Tanto en el lado de proveedores de servicios (conectando empresas a internet) como en el auge de aplicaciones cliente-servidor, comenzaron a aparecer fabricantes especializados en equipos de red. Estos equipos pasaron de ser estaciones de trabajo de alto rendimiento con múltiples tarjetas de interfaz de red (NIC) a hardware especializado solo para el reenvío de paquetes. Este proceso se revolucionó con el desarrollo de circuitos integrados específicos (ASIC) para el reenvío de paquetes. El uso de silicio para conmutación permitió conectar muchas más interfaces a un solo dispositivo y reenviar paquetes con una latencia mucho menor. Sin embargo, esta tecnología inicialmente solo soportaba puenteo.

#### **Routers, Puentes y Switches: Términos Solapados**

¿Es un router un switch? ¿O un switch es sinónimo de puenteo? Esta pregunta ha generado confusión durante años. Un cliente, al principio de mis días en Cumulus, creía que "switch" significaba solo puenteo, que los switches desagregados solo podían hacer puenteo, y por tanto Cumulus Linux solo podía hacer puenteo. En una tarde, pasó de escéptico a desplegar una red grande con Cumulus Linux, cuando le aclaré esta confusión y le propuse un diseño puramente basado en enrutamiento.

La confusión surgió porque el "switch" originalmente se refería al conmutado por hardware, que durante mucho tiempo solo soportaba puenteo, ya que el lookup de enrutamiento IP era demasiado complejo para implementarlo en hardware. Así, "switch" terminó asociándose con puenteo.

Con el tiempo, el silicio comenzó a soportar también enrutamiento, y ya no había razón para limitar los switches al puenteo. Algunos usan "switch L2" para referirse a switches que solo hacen puenteo, y "switch L3" para los que también hacen enrutamiento. Muchos fabricantes aún usan esta distinción para diferenciar precios y licencias.

En este libro, uso **switch** para referirme a un router o un puente, y especifico su función cuando es necesario. También uso el término **paquete** tanto en capa 2 como en capa 3 (aunque en el modelo OSI, la capa de enlace maneja tramas).

#### **Pilas de Red Empresariales Propietarias**

En la era cliente-servidor, IP era solo otro protocolo de red. Internet no era lo que conocemos hoy. Existían muchas otras pilas de red en las empresas, como IPX de Novell y VINES de Banyan. Curiosamente, todas estas pilas solo diferían por encima de la capa de puenteo. El puenteo era el único elemento común. Funcionaba con todos los protocolos de la época. Así, el diseño acceso-agg permitía a los ingenieros construir una red común para todos estos protocolos, sin necesidad de redes separadas.

#### **La Promesa de la Configuración Cero**

El enrutamiento era difícil de configurar —y en algunos casos aún lo es—. Requería configurar explícitamente subredes, protocolos de enrutamiento, vecinos y políticas. El error humano es una de las principales causas de fallos en redes. Además, el enrutamiento era más lento y consumía más CPU que el puenteo (aunque esto dejó de ser cierto hace más de dos décadas).

Protocolos como AppleTalk se promocionaban por su facilidad de configuración.

Cuando los equipos especializados reemplazaron a las estaciones de trabajo, también cambió el modelo de usuario. Los dispositivos de red se diseñaron como "appliance" (cajas cerradas), no como plataformas. Las interfaces estaban orientadas a comandos de enrutamiento, no a automatización como en servidores Unix.

El puenteo autoaprendiente ofrecía la solución más atractiva: prometía la "nirvana" de la configuración cero.

---

### **Cómo Funciona el Puenteo Transparente Autoaprendiente**

Un puente tiene múltiples interfaces y reenvía paquetes entre ellas. Cada interfaz tiene una dirección MAC (Ethernet) única. El puente construye automáticamente una tabla de reenvío observando los paquetes que pasa.

Cada paquete lleva dos direcciones MAC: origen y destino. El puente busca la MAC de destino en su tabla. Si no la encuentra, envía el paquete por todas las interfaces excepto la de entrada. Esto se llama **flood (inundación)**. Incluye una verificación para evitar autoenvío.

Los paquetes con MAC de destino desconocida se llaman **unicast desconocidos**. También se inundan los paquetes de broadcast y multicast desconocido.

Cuando un nodo emite un paquete, el puente "aprende" en qué interfaz está. Así construye la tabla con el tiempo. Por eso se llama **puente autoaprendiente** o **transparente**, ya que los paquetes no van dirigidos al puente.

---

### **Construcción de Redes de Puenteo Escalables**

El puenteo prometía una red única para todos los protocolos, con conmutación rápida y mínima configuración. Pero tiene limitaciones derivadas del modelo de aprendizaje y del Protocolo del Árbol de Expansión (STP).

#### **Tormentas de Broadcast y el Impacto del STP**

Un problema grave es que los puertos autoaprendientes pueden causar bucles infinitos si no hay TTL en la cabecera MAC. Una sola trama de broadcast en una topología con bucles puede consumir todo el ancho de banda: es una **tormenta de broadcast**.

Para evitarlo, Radia Perlman inventó el **Protocolo del Árbol de Expansión (STP)**, que convierte cualquier topología en un árbol sin bucles.

En redes acceso-agg, el STP bloquea un enlace entre el switch de acceso y uno de los de agregación, reduciendo el ancho de banda a la mitad. Los enlaces funcionan en modo activo-standby.

#### **La Carga del Flood**

El flood por paquetes unicast desconocidos es otro problema. Las tablas MAC tienen un temporizador de 5 minutos. Si un host no comunica en ese tiempo, su entrada se borra y el siguiente paquete se inunda.

ARP, que usa broadcast, genera tráfico innecesario. En una red de 100 hosts, cada uno recibe ~100 consultas ARP. Aunque hoy ARP es eficiente, antes no lo era. Protocolos como NetBIOS eran muy proclives al broadcast.

La solución fue la **red de área local virtual (VLAN)**, que segmenta lógicamente la red física. Cada VLAN se asocia a una subred IP.

#### **¿Qué es una Subred?**

Las direcciones IP se agrupan por una máscara. Por ejemplo, 1.1.1.0/24 representa 256 direcciones (1.1.1.0 a 1.1.1.255).

#### **Aumento de Ancho de Banda con STP por VLAN**

Cisco introdujo el **STP por VLAN (PVST)**, creando un árbol por VLAN. Al distribuir VLANs pares e impares entre los dos switches de agregación, ambos enlaces pueden usarse activamente.

![alt text]({E07DE7CE-9405-41BC-B222-AEF9CA9E018F}.png)
**Figura 1-3. Topología STP activa para una VLAN en una red acceso-agg-núcleo**

#### **Redundancia a Nivel IP**

Los switches de agregación son el enrutador de primer salto. Si uno falla, el otro debe asumir su dirección IP. Para eso se crearon los **Protocolos de Enrutamiento de Primer Salto (FHRP)**, como HSRP de Cisco y el estándar VRRP. Permiten que dos routers compartan una IP virtual, respondiendo solo uno a los ARP.

#### **Mitigación de Fallos: Actualización de Software en Servicio (ISSU)**

Con solo dos switches de agregación, un fallo o mantenimiento reducía el ancho de banda a la mitad. Para evitarlo, los fabricantes introdujeron tarjetas de control dual en modo activo-pasivo. Inicialmente sin sincronización, lo que causaba tiempos de reconvergencia largos.

Luego llegó el **ISSU (In-Service Software Upgrade)**, que sincroniza el estado entre tarjetas. Permite conmutar sin reinicio. Pero es extremadamente complejo y causa más problemas de los que resuelve. Pocos operadores de gran escala lo usan.

---

### **Problemas del Diseño Acceso-Agregación-Núcleo**

Alrededor de 2000, esta arquitectura parecía razonable: soportaba múltiples protocolos, era rápida, barata, simple y adecuada para tráfico norte-sur. Pero cuando las aplicaciones cambiaron, la red quedó desfasada.

Las nuevas aplicaciones tenían mucho más tráfico este-oeste y exigían escalabilidad más allá de lo previsto. La red ya no cumplía con los nuevos requisitos.

#### **Falta de Escalabilidad**

- **Flood y Aprendizaje**: El modelo no escala. Las direcciones MAC no son jerárquicas. Aprender un millón de direcciones con inundaciones periódicas es inviable.
- **Límites de VLAN**: Solo 4096 VLANs (12 bits). Insuficiente para la nube. Intentos con 24 bits fracasaron por el costo de ejecutar millones de instancias de STP.
- **Carga de ARP**: Con el aumento de VMs y contenedores, el número de consultas ARP creció exponencialmente. Un caso concreto: Windows Vista redujo el temporizador ARP a 15 segundos, lo que colapsó switches grandes.
- **Limitaciones de STP**: STP no soporta más de dos switches de agregación. Más de dos crea topologías impredecibles.

#### **Complejidad**

Requiere múltiples protocolos: STP, FHRP, VTP, etc. Cada uno añade complejidad y puntos de fallo. Un fallo puede requerir revisar muchos componentes. VLANs requieren configuración en todos los nodos; un error puede particionar la red. ISSU añade complejidad que ralentiza el desarrollo y pruebas.

#### **Dominio de Fallo**

En centros de datos a gran escala, el fallo es inevitable. El **radio de explosión (blast radius)** debe ser pequeño. Pero en este modelo:

- Un fallo de enlace reduce el ancho de banda a la mitad.
- Un fallo de switch de agregación puede colapsar toda la red.
- Puede haber fallos en cascada si el switch sobreviviente no soporta la carga de control.

#### **Impredecibilidad**

STP es frágil. Si un switch no envía "hello" por sobrecarga (ej. tormenta ARP), los demás asumen que falló y abren el enlace bloqueado, creando un bucle. Bugs en el silicio también pueden causar bucles inadvertidos.

La elección de raíz en STP puede fallar. Un cliente grande exigió que los puertos llegaran deshabilitados para evitar que un nuevo switch se convirtiera en raíz accidentalmente.

#### **Falta de Flexibilidad**

![alt text]({74EE2138-FB51-4F72-B5D2-F2EBF3FDF56E}.png)
**Figura 1-4. Red acceso-agg-núcleo multipod**

Las VLANs terminan en los switches de agregación. No se puede extender una VLAN entre pares diferentes de agregación. Esto limita la asignación de puertos y requiere planificación cuidadosa.

#### **Falta de Agilidad**

En la nube, los inquilinos llegan y se van rápido. Provisionar redes virtuales debe ser ágil. Pero añadir VLANs requiere configuración manual en todos los nodos y aumenta la carga de control (por PVST). Añadir o quitar VLANs toma días. Incluso añadir un nodo requiere múltiples aprobaciones y riesgos.

---

### **Historias No Contadas**

El puenteo no se rindió sin luchar. Se propusieron muchas soluciones. Yo mismo participé en el diseño de algunas, incluso trabajé con Radia Perlman en el protocolo **TRILL (Transparent Interconnection of Lots of Links)**. No enumeraré todas, pero solo una tiene uso limitado hoy: **MLAG (Multichassis Link Aggregation)**, para servidores con doble enlace.

La flexibilidad prometida por el puenteo ya no es útil: IP ganó. Hoy se necesita otro tipo de flexibilidad.

---

### **Resumen**

En este capítulo vimos cómo la evolución de las aplicaciones impulsó un cambio en la arquitectura de red. Las aplicaciones monolíticas eran simples, ejecutadas en hardware especializado, con redes ligeras y protocolos propietarios. La generación siguiente, cliente-servidor, era más compleja, dependía de infraestructura simple pero de redes complejas. Las aplicaciones actuales son distribuidas, a gran escala y exigen una nueva arquitectura de red. En el próximo capítulo examinaremos la arquitectura que ha reemplazado al modelo acceso-agg.