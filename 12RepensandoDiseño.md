# Capítulo 12: Repensando el Diseño de Redes

> *"La mayoría de nuestras suposiciones han sobrevivido a su utilidad."*
> 
> — Marshall McLuhan

## Introducción

Las redes de centros de datos nativos de la nube se presentan en muchos tamaños y formas diferentes, desde aquellas operadas por los hiperscalares como Amazon, Google y Microsoft hasta las redes de organizaciones mucho más pequeñas, con cualquier cantidad desde 20 hasta 50 switches. Sin embargo, los objetivos comunes en todas ellas son la confiabilidad y la eficiencia de costos. La eficiencia de costos operacionales es mucho más difícil de lograr que la eficiencia de costos de comprar un router.

En mi experiencia trabajando con una amplia gama de organizaciones, las redes de centros de datos nativos de la nube logran redes confiables y costo-eficientes adhiriéndose a los siguientes principios de diseño:

- **Bloques de construcción estándar y simples**
- **Una reconsideración de las fallas de red**
- **Enfoque implacable en la simplicidad**

Cada uno de estos principios derrocó principios fundamentales de diseño de red sobre los cuales se habían construido las redes empresariales y de centros de datos hasta entonces. Toco estos aspectos muchas veces a lo largo de este libro. Sin embargo, dedicar un capítulo corto a estos principios antes de pasar de la arquitectura y tecnología al despliegue real servirá bien, según predigo. Perder uno o más de estos principios hace tropezar a las organizaciones que están tratando de evolucionar y las devuelve al antiguo pantano.

Por cierto, estos tres conceptos se apoyan mutuamente para pintar un cuadro más complejo de lo que presento como conceptos separados. Además, al no haber sido empleado en ninguno de los proveedores de servicios en la nube cuando la nueva arquitectura estaba tomando forma, no puedo decir si estos principios evolucionaron orgánicamente (aunque sospecho que sí) en lugar de haber sido concebidos en una forma completamente madura.

Concluiremos este capítulo considerando las limitaciones que impiden a los operadores de red adoptar estos principios.

## Bloques de Construcción Estándar y Simples

Este principio diferencia marcadamente a los operadores de centros de datos nativos de la nube de los de la era anterior. La topología Clos, junto con la disagregación de redes, permite a los nuevos operadores seleccionar menos de un puñado de tipos de cajas, digamos una para spine y otra para leaf, y construir una red de cualquier tamaño con estas cajas.

Las cajas leaf generalmente soportan un conjunto de puertos de alta velocidad para conectarse a los spines, y otro conjunto de puertos de menor velocidad para conectarse a los servidores. Por ejemplo, un switch leaf podría tener un chipset reciente que ofrece ya sea 8 puertos de 100GbE y 48 puertos de 25GbE, o 6 puertos de 100GbE con 48 puertos de 10GbE. Los spines a su vez podrían tener de 32 a 128 puertos de 100GbE, dependiendo del tamaño anticipado de la red.

Como se discutió anteriormente, una ventaja clave de usar estos bloques de construcción estándar simples es la gestión de inventario. En el mundo de servidores, el uso de la PC basada en Intel (o AMD) y Linux permitió a los operadores mantener simple su gestión de inventario. Lo mismo se aplica a los routers ahora.

En contraste, las redes de la era anterior se construían usando pequeñas cajas de acceso y cajas de agregación mucho más grandes. Las cajas de acceso y agregación funcionaban mucho mejor si eran del mismo proveedor. Los chips de switching utilizados en estas cajas eran específicos de cada proveedor. Cada caja de agregación consistía en tarjetas de control y linecards de switching. A medida que las cajas evolucionaban, mantener registro de qué linecards iban con qué caja significaba un inventario más complicado. Si tenías una estrategia multiproveedor, necesitabas gestionar el inventario a través de estos diferentes proveedores por separado.

Otra ventaja de estas cajas simples de factor de forma fijo es la capacidad de automatizar su configuración. En la red access-agg, la caja de agregación tenía una configuración bastante compleja. Para empeorar las cosas, a menudo alojaba una linecard que funcionaba como firewall o balanceador de carga. Esto hacía que configurar la caja fuera mucho más complicado, sin mencionar que proporcionaba otra vía para el vendor lock-in.

Entonces, ¿por qué la gente compraba estas cajas? Entre otros factores, un beneficio clave del modelo de caja navaja suiza era que podías configurar múltiples funciones en una sola consola de gestión. En otras palabras, proporcionaba un modelo de gestión simplificado. Esto era necesario en ausencia de automatización de red.

Con el advenimiento de la automatización de red y un modelo scale-out con topología Clos, es mucho más eficiente enfocarse en cajas simples y estándar que realizan una función.

### Manejo del Vendor Lock-in

El vendor lock-in siempre es una amenaza, incluso con el movimiento hacia las nubes o con la disagregación de redes. Pero la pregunta es: ¿qué tan fácil es caer en vendor lock-in? Algunas soluciones, como OpenFlow, pueden llevar a tanto vendor lock-in como la era access-agg, quizás incluso más. Así que el mero uso de disagregación de redes o silicon comercial no es suficiente para evitar este problema.

Por otro lado, es más difícil caer en la trampa de desplegar soluciones específicas de proveedor en estas situaciones porque el software y hardware provienen de diferentes proveedores. El uso de soluciones específicas de proveedor como FabricPath de Cisco o QFabric de Juniper es mucho más difícil cuando se usan dispositivos de red simples y estándar.

Una forma en que los operadores caen en la trampa del diseño del mundo antiguo es tratando de reducir el número de cajas para limitar la complejidad y el costo del cableado. En busca de este objetivo, los operadores terminan comprando switches chassis de proveedores como switches spine. Estos switches chassis han cambiado algo, pero preservan muchos de los rasgos negativos de generaciones anteriores. A menudo contienen silicon propietario, complican el manejo de fallas y reducen el poder de la gestión de inventario simplificada.

Los switches chassis del OCP de Facebook, como Minipack, están mejor adaptados para limitar el número de cables mientras preservan las propiedades del nuevo diseño. Primero, el backplane interno que conecta las linecards en estos switches OCP es solo una red Clos construida con el mismo silicon comercial que las tarjetas para el panel frontal. Segundo, cada linecard funciona independientemente de las otras linecards, y no hay un procesador de control central tratando de hacer que todo el chassis parezca una sola caja. Ambas características ayudan a que tal switch chassis preserve las características de un bloque de construcción estándar y simple.

Por otro lado, el aumento de chips de silicon comercial que soportan de 64 a 128 puertos de 100GE pone en duda incluso el uso de estos switches chassis aprobados por OCP. Como discutimos a continuación, mantener las cajas relativamente pequeñas en tamaño, 128 puertos en lugar de 512 puertos, por ejemplo, también juega un papel en el efecto de la falla en la red.

El uso de cajas simples y estándar juega un papel clave en la aplicación de los otros principios en este capítulo.

## Disagregación de Redes

La disagregación de redes hace que la gestión de inventario sea aún más simple. Sin disagregación de redes, una estrategia multiproveedor generalmente requiere que los operadores sean entrenados en el uso de dos appliances diferentes y su interfaz de usuario. Algunos intentan encubrir las diferencias usando herramientas como OpenConfig.

Los hiperscalares y un número creciente de otros se están moviendo en su lugar hacia la disagregación de redes. Con la disagregación de redes, puedes retener el mismo OS, pero para prevenir encontrarse con problemas de cadena de suministro o vendor lock-in, los operadores obtienen estas cajas de diferentes proveedores de hardware. Por ejemplo, comprar switches de Dell y Edgecore es un patrón común que he encontrado.

Con el uso de un OS de red que funciona a través de estos proveedores y tipos de cajas, los arquitectos de red se adhieren al modelo del mercado de servidores de estandarizar en unos pocos tipos diferentes de servidores y un OS común: Linux.

## Falla: Perdiendo el Bosque por los Árboles

El otro cambio fundamental en el diseño de redes fue el retorno al modelo original de las redes IP: las redes no fallan; los componentes individuales sí. Para asegurar que la red siga funcionando ante fallas de componentes individuales, el diseñador de red debe usar la redundancia natural que viene con bloques de construcción más pequeños.

Los routers más pequeños llevan a limitar el alcance de las fallas para que sea tan restringido como posible. En otras palabras, el "radio de explosión" de lo que se ve afectado por una falla se mantiene tan pequeño como sea posible.

El uso de la topología Clos fomenta un modelo scale-out en el cual el núcleo se mantiene libre de tener que realizar tareas complejas y llevar mucho estado. Es mucho más escalable aumentar la escala empujando la funcionalidad compleja a las hojas, incluyendo dentro de los servidores, donde el estado está distribuido. Porque el estado está distribuido entre muchas cajas, la falla de una caja tiene un radio de explosión mucho menor que una sola caja grande que lleva mucho estado.

Cuando los operadores compran switches spine grandes en un esfuerzo por reducir el número de cajas que tienen, también automáticamente aumentan el radio de explosión de una falla. Esto a menudo no se factoriza en el pensamiento del operador. Con un switch spine de 512 puertos, puedes construir una topología Clos de dos niveles de 512 racks. Pero ahora el efecto de una falla es mucho mayor. Si en su lugar dividieras esto en una red Clos de tres niveles con ocho pods de 64 racks cada uno, obtienes una red mucho más confiable.

Las fallas de red de los proveedores de nube hiperscalar son muy públicas. Que fallen tan infrecuentemente como lo hacen a pesar de su escala masiva y la complejidad resultante es algo sobre lo que se comenta menos frecuentemente.

Profundicemos un poco más en otros aspectos del manejo de fallas en redes de centros de datos nativos de la nube.

### Modelo de Falla L2 versus Modelo de Falla L3

Las redes L2 fueron la base de las redes hasta el pasado reciente. El problema principal de las redes L2 es que son poco confiables en cualquier cosa excepto en una escala muy pequeña. STP tiene el problema fundamental de volverse promiscuo cuando falla en lugar de callar educadamente.

En otras palabras, cuando STP agota el tiempo en un puerto esperando un Hello, asume que el otro extremo es un host y así comienza a enviar tráfico por ese puerto. Si este puerto estuviera en un estado STP bloqueado (bloqueado para romper bucles y crear un árbol acíclico, que es lo que hace STP), el resultado sería un bucle que causa que toda la red falle, como se discutió en el Capítulo 1. El switch que falló en enviar el Hello podría haberlo hecho porque tenía un plano de control sobrecargado. Que las redes puedan fallar completamente como resultado de una sola falla está en el ADN de STP.

Las redes L3, la base del centro de datos nativo de la nube, fallan cerradas, en su lugar. En otras palabras, si un router no escucha de un vecino dentro de un período específico de tiempo, el router marca el nodo como muerto y lo remueve de todas sus rutas. Esto significa que un nodo que está sobrecargado o caído deja de recibir tráfico mientras los otros nodos lo rodean.

Así, una red L3 es inherentemente más estable que L2.

### Fallas Simples versus Complejas

Las cajas simples tienden a experimentar fallas simples. Los switches de factor de forma fijo usan un solo chip de switching, una sola CPU, y así sucesivamente. Esto significa que las fallas de hardware pueden ser aisladas bastante rápidamente.

Las grandes cajas de agregación de la era access-agg fallaban de maneras complejas porque había tantas partes móviles: múltiples chips de switching, múltiples CPUs, backplanes duales conectando las linecards a la tarjeta de control central, y así sucesivamente.

Cuando una pieza de hardware fallaba en la era access-agg, la gestión de inventario y el costo de la caja generalmente alentaban a los operadores de red a solucionar el problema mientras la caja continuaba viviendo en la red. Este enfoque puso enorme presión sobre el operador de red porque el reloj continuaba corriendo en el tiempo de inactividad de la red mientras corrían para identificar el problema.

Resolver la falla requería, por ejemplo, determinar si la linecard simplemente no estaba conectada apropiadamente o si falló solo en algún slot específico. Incluso si toda la tarjeta falló, el operador tenía que asegurar que el problema era específico a la linecard, en oposición a algo en el procesador de control o el backplane mismo que pronto afectaría a todas las otras linecards.

Con cajas simples, estándar e inexpensos, es fácil reemplazar una caja con otra de su tipo. Esto significa que la caja defectuosa puede ser removida de la red y depurada offline mientras una caja sustituta permite que la red vuelva al estado operacional completo. La automatización y el uso de funciones bien definidas y simples aseguraron que cambiar cajas no fuera ni laborioso ni consumiera tiempo. Este método es mucho más saludable tanto para la red como para el operador.

### Manejo de Actualizaciones

Los protocolos L2 no permiten que el tráfico se drene graciosamente de un nodo para un mantenimiento programado o reemplazo. Por ejemplo, el Protocolo de Control de Agregación de Enlaces (LACP) no tiene soporte para retirar graciosamente un enlace sin afectar el tráfico que fluye a través de él. No es posible notificar al peer que deje de enviar tráfico en un enlace, permitiendo que el tráfico actualmente fluyendo se drene completamente antes de cerrar el enlace. STP similarmente no tiene método para retirar graciosamente un nodo del árbol. Esto significa que el tráfico existente se ve afectado innecesariamente incluso cuando el evento puede ser planificado.

Los protocolos de enrutamiento, por otro lado, soportan retiro gracioso de la red, manteniendo la confiabilidad.

El principio de hacer una red confiable haciendo nodos individuales confiables llevó a ideas desastrosas como la Actualización de Software en Servicio (ISSU). ISSU también fue promocionada como el antídoto para las actualizaciones del sistema porque permitía que el tráfico existente fluyera sin ser afectado por la actualización. Como casi cualquiera que ha trabajado con ISSU te dirá, es todo menos confiable. Cuando trabajé en Cisco, ISSU era confiable solo como la causa de bugs de alta prioridad. Casi por sí sola ralentizó los lanzamientos.

Los centros de datos nativos de la nube, casi sin excepción, evitaron ISSU. Usaron la capacidad de los protocolos de enrutamiento L3 para retirar el nodo de la red y actualizar en paz. Parece que los proveedores tradicionales también están llegando, aunque solo muy recientemente, a reconocer el mal diseño de ISSU. Una indicación de este entendimiento viene a través de la Figura 12-1, un tweet de Joe Onisick, quien fue director de marketing técnico hasta hace poco en los switches de centro de datos de Cisco.

![Figura 12-1. Tweet de Joe Onisick sobre ISSU](imagen_tweet_onisick)

*Figura 12-1. Tweet de Joe Onisick sobre ISSU*

## La Búsqueda de Menos

Tradicionalmente, los operadores de red fueron entrenados en la escuela de Gordon Gecko, "La codicia, por falta de una palabra mejor, es buena." Así, mientras más características tenga una caja, mejor debe ser la caja. Cuando comencé a involucrarme con clientes durante mi tiempo en Cumulus, a menudo me topé con la temida lista de características. Muchos operadores de red requerían una lista de características a ser soportadas incluso para considerar a un proveedor.

La lista era una mezcla de lo importante, lo útil, y lo simplemente irrelevante o redundante. Por ejemplo, tenían IS-IS en ella como un protocolo de enrutamiento que teníamos que soportar, aunque usaban OSPFv2 en ese momento y no tenían planes para cambiar a IS-IS. Cuando se les preguntaba por qué lo necesitaban, lo que escuché fue racionalización post-hoc. Algunos se dieron cuenta de que la lista venía de una era diferente, y se fueron para volver con una lista más apropiada.

El ethos de los operadores de redes nativas de la nube, por otro lado, se captura mejor en un dicho de Marissa Mayer, "Lo que quieres, cuando lo quieres. En oposición a todo lo que podrías querer, incluso cuando no lo haces." Comparemos y contrastemos la diferencia en las perspectivas que surgen de estas dos formas diferentes de abordar las redes.

### Cómo Ayuda la Arquitectura Correcta

En el nivel más alto, los nuevos operadores abrazaron la arquitectura de la topología Clos. Esto los liberó de los males que plagaron las redes access-aggregation. Una razón principal por la cual los operadores se basaron en listas largas de características fue que la tecnología L2 tiene muchas limitaciones inherentes que impiden que sea una base para redes estables y confiables. Así que los proveedores individuales construyeron muchas características para arreglar estos problemas.

El problema fue que las mejoras eran específicas del proveedor: a veces construidas en el hardware, otras veces construidas en extensiones de un protocolo estándar, y otras veces generando protocolos completamente nuevos. La implementación de características específicas del proveedor a prueba de fallas fue meramente una función de la evolución histórica; es decir, fueron concebidas en un ambiente vastamente diferente del encontrado por los operadores nativos de la nube.

L2, como la rúbrica de una red, también significó una plétora de protocolos. Tenías STP y LACP, ambos mencionados anteriormente. También tenías un FHRP y varias mejoras de STP, algunas estándar y algunas propietarias. Luego tenías un protocolo como Detección de Enlace Unidireccional (UDLD), protocolos multicast, y por supuesto, protocolos de enrutamiento. Todo esto significó mucha complejidad, lo que llevó a fallas complejas e interacciones, como se discutió anteriormente.

Basarse únicamente en una red L3 y eliminar el multicast de la red liberó a los operadores para ejecutar toda la red en esencialmente dos protocolos: el protocolo de enrutamiento y BFD. Esto simplificó significativamente la configuración y la complejidad del protocolo.

### Esencialismo del Conjunto de Características

Un libro bastante popular de tiempos recientes es *Essentialism* de Greg McKeown (Virgin Books). En él, escribe, "El esencialismo no es sobre cómo hacer más cosas; es sobre cómo hacer las cosas correctas. Tampoco significa solo hacer menos por el bien de hacer menos." Aborda el diseño de red y el uso de características de esta manera. En lugar de buscar una plétora de opciones impulsadas por proveedores, regresa a los primeros principios y diseña la red que sirva a tus necesidades basada en la máxima de "lo que quieres, cuando lo quieres."

Incluso dentro de un solo protocolo, por ejemplo, no intentes usar tantos ajustes como sea posible; usa tan pocos como sea posible. En cada caso, si ves opciones más simples entre otros proveedores, considera presionar a tu incumbente para proporcionar la misma funcionalidad.

Por ejemplo, pregunta a tu proveedor por qué no soportan interfaces sin numerar con OSPF y BGP, especialmente ya que esas tecnologías están basadas en estándares y no están sujetas a ninguna patente específica del proveedor. Cuando uses EVPN, no aceptes la interpretación de un proveedor de por qué necesitas múltiples sesiones BGP; presiona al proveedor por una sola. (Discutimos EVPN en el Capítulo 17.) Alternativamente, pregunta si puedes arreglártelas con hacer replicación head-end en lugar de desplegar multicast.

En muchos casos, he notado que los proveedores empujan por soluciones que son mucho más complejas de lo necesario o deseable porque o no soportan la opción más simple o la solución compleja lleva a vendor lock-in. Si tu configuración es tan compacta que puedes revisarla visualmente en busca de errores, las posibilidades son de que tu red será más confiable.

Subiendo otro nivel, el nuevo diseño de red mantiene fuera de la red lo que nunca perteneció a la red. Los proveedores de red tradicionales agregaron más y más características en los switches como una forma de hacer que las cajas jugaran un papel más importante en el centro de datos en lugar de proporcionar conectividad eficiente y de alta velocidad. Este método también lleva a la agrupación de características innecesarias y antinaturales en switches. Esto a su vez lleva a cajas más complicadas y una red que es mucho menos confiable debido a la complejidad inherente de una caja individual.

## Limitaciones en los Principios de Diseño de Redes Nativas de la Nube

Por supuesto, los principios a menudo muerden el polvo ante las realidades prácticas en el terreno. En el caso de repensar el diseño de redes, consideraciones prácticas en una organización particular podrían limitar la adopción de los principios de diseño descritos en este capítulo.

La primera y principal limitación viene de las aplicaciones desplegadas en la red. Los hiperscalares y muchos operadores de centros de datos nativos de la nube tuvieron el lujo de trabajar con una pizarra limpia, escribiendo y siendo dueños de las aplicaciones que corrían en su red. Por ejemplo, AWS, Microsoft Azure y Google pueden todos rechazar proporcionar funcionalidad L2 o multicast en sus ofertas de VPC.

Sin embargo, muchas instituciones financieras y organizaciones maduras podrían estar cargadas con aplicaciones "legacy" antiguas que o no pueden ser reescritas en absoluto o presentan un costo prohibitivo para reescribir. En tales casos, no pueden evitar doblar la red a la voluntad de estas aplicaciones.

Muchas de estas aplicaciones más antiguas hicieron suposiciones sobre la red, como el uso de multicast y broadcast en clustering o descubrimiento; aquí, eliminar L2 sería difícil. Pero aplicaciones más nuevas, especialmente en el área de almacenamiento, también continúan haciendo estas suposiciones erróneas.

Restringir estas aplicaciones a redes más antiguas es una forma en que algunas organizaciones que conozco trataron con este problema. Desalentaron la ejecución de tales aplicaciones cobrando más por ejecutar tales redes para que las aplicaciones más nuevas fueran construidas para no hacer estas viejas suposiciones erróneas.

Otra limitación es cuando estás cargado con equipo más antiguo y no puedes desplegar el nuevo diseño de red.

## Resumen

Este capítulo estableció los principios de diseño que sustentan la nueva red de centro de datos nativa de la nube, y explicó cómo ayudan a construir redes que son estables, escalables y fáciles de gestionar. La Tabla 12-1 resume los principios y cómo difieren de los de la generación anterior.

Estos principios crean un ciclo virtuoso de diseño de red que lleva a mucha mayor escalabilidad, eficiencia de costos y confiabilidad. Mantén los principios en mente mientras ahora profundizamos en el despliegue real de varias tecnologías, como enrutamiento y virtualización de red dentro del centro de datos.

Recuerda la máxima del Esencialismo: "*Weniger aber besser.*" En español: "**Menos pero mejor.**"

### Tabla 12-1. Diferencia en diseño de red entre redes nativas de la nube y access-agg

| **Redes nativas de la nube** | **Redes access-agg** |
|------------------------------|----------------------|
| Bloques de construcción estándar y simples | Bloques de construcción específicos del proveedor y complejos |
| Confiabilidad de la red, no de los nodos | Confiabilidad de redes vía nodos confiables |
| Conjunto de características esencial | Conjuntos de características complejos y largos |

---

**Términos Clave del Capítulo:**
- **Topología Clos**: Arquitectura de red scale-out no bloqueante
- **Disagregación de redes**: Separación del hardware y software de red
- **Vendor lock-in**: Dependencia de un solo proveedor de tecnología
- **Radio de explosión (Blast radius)**: Alcance del impacto de una falla
- **ISSU**: In-Service Software Upgrade (Actualización de Software en Servicio)
- **Scale-out**: Modelo de escalamiento horizontal
- **Silicon comercial (Merchant silicon)**: Chips de switching estándar de la industria