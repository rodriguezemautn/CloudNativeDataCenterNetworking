# Capítulo 11. Observabilidad de Redes

> *Uno de los secretos más sucios en la ingeniería de sistemas es cuántas interrupciones nunca son realmente explicadas o comprendidas completamente. O cuántas no pueden ser explicadas o comprendidas dada la telemetría existente.*
> 
> —Charity Majors

> *Un sistema distribuido es aquel en el que la falla de una computadora que ni siquiera sabías que existía puede hacer que tu propia computadora sea inutilizable.*
> 
> —Leslie Lamport

Dos expertos en sistemas distribuidos, uno teórico y otro práctico, separados por una generación, hacen la misma observación. Los sistemas distribuidos son difíciles de entender, difíciles de controlar y siempre frustrantes cuando las cosas van mal. Y emparedado en el medio entre los endpoints está el operador de red. "¿Es la red?" no está muy abajo en la lista de preguntas universales como "¿Cuál es el significado de la vida, el universo y todo?" Lamentablemente, los operadores de red ni siquiera tienen el humor de una historia de Douglas Adams para apoyarse.

El centro de datos moderno con su escala y la naturaleza cada vez más distribuida de sus aplicaciones solo hace más difícil responder las preguntas que los operadores de red han estado enfrentando desde el amanecer de las aplicaciones distribuidas. La observabilidad representa el último intento del operador para responder adecuadamente a las preguntas. Junto con la automatización, la observabilidad se ha convertido en uno de los pilares centrales del centro de datos nativo de la nube.

El objetivo principal de este capítulo es dejarte con una comprensión de la importancia de la observabilidad y los desafíos únicos de la observabilidad de redes. Deberías ser capaz de responder preguntas como las siguientes dos:

• **¿Qué es la observabilidad y por qué debería importarme?**

• **¿Cuáles son los desafíos de la observabilidad de redes?**

Comenzamos la historia con una definición de observabilidad y cómo es diferente del monitoreo.

## ¿Qué es la Observabilidad?

La observabilidad puede definirse como la propiedad de un sistema que proporciona respuestas a preguntas que van desde lo mundano (¿Cuál es el estado de BGP?) hasta lo existencial (¿Mi red está feliz?). Más precisamente, la observabilidad es una forma para que un operador entienda qué está sucediendo en un sistema examinando las salidas proporcionadas por el sistema. Como ejemplo concreto de esto, sin haber examinado las estructuras de datos del proceso BGP, intercambios de paquetes, máquina de estados, etc., podemos usar el comando `show bgp summary` para inferir el estado de BGP como un todo en un nodo.

Twitter, al que se le atribuye el uso del término en su significado actual, tuvo esto que decir en su anuncio: "El equipo de Ingeniería de Observabilidad en Twitter proporciona bibliotecas de pila completa y múltiples servicios a nuestros equipos de ingeniería internos para **monitorear** la salud del servicio, **alertar** sobre problemas, **apoyar la investigación de causa raíz** proporcionando trazas de llamadas de sistemas distribuidos, y **apoyar el diagnóstico** creando un índice buscable de registros agregados de aplicación/sistema." (El énfasis es mío.)

Los operadores de red hoy tienen dificultades cuando se trata de su capacidad para responder preguntas. Alan Kay, un científico informático pionero, dijo una vez: "Las cosas simples deberían ser simples, y las cosas complejas deberían ser posibles." Los operadores de red no han visto que las operaciones de red satisfagan esta máxima. Su **tiempo medio para inocencia**, para probar si la red tiene la culpa o cuál es la causa, siempre ha sido arduo.

Para describir por qué digo esto con un ejemplo, piensa en lo que se necesita para responder la pregunta: "¿Están todas mis sesiones BGP en estado Established?" Puedes saber eso escaneando una lista del estado de todas las sesiones BGP. Una mejor pregunta podría ser "¿Cuáles de mis sesiones BGP no alcanzaron el estado Established?" Pero no puedes responder esta pregunta a menos que el sistema te proporcione una lista de sesiones fallidas. Proporcionar una lista de todas las sesiones de peering y usar eso para determinar qué peerings fallaron al establecerse exitosamente no es tan bueno.

Para entender por qué, considera una red con 128, o incluso 32, sesiones BGP distribuidas a través de múltiples familias de direcciones y VRFs. No puedes listar todas estas sesiones en una sola pantalla, y toma tiempo examinarlas visualmente para un problema. Automatizar esto también involucra escribir un programa más complejo, y enfrentémoslo, ¿cuántos operadores de red automatizan esta parte de su vida? Si un sistema proporciona la opción de listar solo las sesiones fallidas, puedes enfocar instantáneamente en esas. Aún mejor es un comando que lista sesiones fallidas junto con la razón de la falla. Esto te ahorra examinar registros o usar algún otro mecanismo para identificar la causa de la falla. Y ahora extiende el problema a responder la pregunta a través de decenas a miles de nodos, y puedes entender el objetivo de un sistema bien observado.

Qué tan fácilmente puedes responder tu pregunta es una medida de qué tan observable es un sistema. Mientras más fácilmente puedas recopilar la información de los comandos, mejor puedas captar la información crucial, y menos información necesites mantener en tu memoria a corto plazo para construir un mapa de la red como está funcionando actualmente.

Los operadores de red han tenido alguna medida de monitoreo, pero no observabilidad. Una de las descripciones más claras de la diferencia entre los dos viene de Baron Schwartz, el fundador y CTO del popular software VividCortex. Él escribió una vez: "**El monitoreo te dice si el sistema funciona. La observabilidad te permite preguntar por qué no está funcionando.**" Por ejemplo, el monitoreo puede decirte que una sesión BGP está caída, pero la observabilidad puede ayudarte a responder por qué.

En otras palabras, el monitoreo asume que sabemos qué monitorear, implicando también que conocemos los valores aceptables y anormales para las cosas que monitoreamos. Pero el centro de datos y la arquitectura de aplicación moderna son lo suficientemente grandes y complejos para dejar muchas cosas desconocidas. Para reutilizar un cliché popular: "**El monitoreo es suficiente para capturar las incógnitas conocidas, mientras que la observabilidad es requerida para rastrear qué salió mal al encontrar las incógnitas desconocidas.**"

## El Estado Actual de la Observabilidad de Redes

**SNMP** - una abreviatura para las herramientas disponibles para la observabilidad de redes en la mayoría de las redes. **Caja por caja** - una frase que describe la práctica de observabilidad de redes en la mayoría de las redes.

Examinemos esto en más detalle.

### Los Desencantos de SNMP

El monitoreo de switches (routers y bridges) surgió en una época cuando esos dispositivos eran appliances que solo el proveedor de networking podía modificar. Por lo tanto, acceder a cualquier información sobre el dispositivo requería un protocolo específicamente desarrollado para el propósito. Ese protocolo era SNMP. Fue una de las primeras tecnologías desarrolladas para permitir la recopilación de datos de sistemas remotos.

En SNMP, el modelo de datos para reportar cada característica—ya sean estadísticas de interfaz, información BGP, o algo más—está definido por una Base de Información de Gestión (MIB). Cada característica tiene su propia MIB. Las MIBs fueron diseñadas para hacer que el descubrimiento de la estructura fuera fácil. Al hacer algo llamado un **recorrido MIB**, podrías visitar cada elemento de la MIB soportada por un dispositivo y obtener su valor.

Para soportar esto, todas las MIBs estaban unidos como un árbol con soporte para extensiones tanto estándar como privadas. Un recorrido MIB era esencialmente un recorrido de un árbol. Cada elemento en el árbol estaba numerado jerárquicamente, y ese número nunca cambiaba. Por ejemplo, las estadísticas de interfaz fueron definidas por la MIB de interfaz (ifMIB), y el nombre de ifMIB está codificado como 1.3.6.1.2.1.2. Este nombre codificado se llama el **Identificador de Objeto (OID)**.

Este deseo de mantener las cosas invariantes también significaba que cada interfaz recibía un número único e inmutable en el dispositivo. Sin importar cuántas veces el dispositivo se reiniciara o el software se actualizara, el número asociado con el dispositivo nunca cambiaba. El protocolo entonces definía qué significaba "siguiente" cuando una entidad de gestión como un Sistema de Gestión de Red (NMS) le preguntaba a un dispositivo por el siguiente elemento disponible en el árbol.

Esto significaba que si un dispositivo soportaba solo OSPF pero no BGP, el recorrido MIB permitiría a un NMS automáticamente saltarse BGP y devolver el siguiente elemento disponible en el árbol. Porque este protocolo fue diseñado a finales de los 80 y principios de los 90, cuando el ancho de banda de red era cuatro a seis órdenes de magnitud menor que las velocidades actuales, la codificación eficiente de todos estos datos era esencial. SNMP usaba Notación de Sintaxis Abstracta Uno (ASN.1) como el esquema de codificación para transportar toda esta información.

Hasta ahora, todo esto suena razonable, si un poco anticuado. El problema era el usual asociado con tecnologías nacientes. La tecnología estaba evolucionando rápidamente, con un nuevo protocolo o característica siendo añadida todo el tiempo. Los proveedores orgullosamente consideraban la mayoría de estas características como diferenciadores de valor. SNMP mismo era una de esas características. El examen del estado de un dispositivo haciendo telnet (sí, SSH aún no había sido inventado) al dispositivo y escribiendo comandos era la forma normal de operar la red.

Incluso cuando el soporte para SNMP comenzó a filtrarse a través de la industria de networking, la definición de una MIB para cada nueva característica tomaba dos si no más años para estabilizarse. Así que los proveedores comenzaron a implementar sus propias versiones de la MIB mientras los cuerpos de estándares martillaban un acuerdo. Porque las implementaciones competidoras tenían que acordar, la MIB era a menudo el denominador común más bajo de las diferentes implementaciones.

Cada proveedor tenía así extensiones específicas del proveedor, junto con versiones anteriores de una MIB que tenían que ser soportadas para compatibilidad hacia atrás, lado a lado con soporte para las versiones más nuevas y estandarizadas. El resultado neto fue que los operadores dependían de SNMP en grados variables, con la dependencia en las MIBs estándar de interfaz y plataforma más antiguas siendo la más ubicua.

SNMP también fue definido con un **modelo pull**, donde el NMS extrae la información en lugar de que el dispositivo la empuje. Con routers del tamaño de Godzilla siendo la norma, había mucha información que recuperar. Como resultado, si intentabas un recorrido MIB demasiado frecuentemente, arriesgabas sobrecargar la CPU, ya sea estrellándola o privando a otros procesos de mayor prioridad como protocolos de enrutamiento. Esto significaba que el monitoreo afectaba la estabilidad de la red.

Así que la gente aprendió a espaciar los recorridos, realizándolos no más frecuentemente que un minuto y no más frecuentemente que cinco minutos. ¿Cuál es el problema con esto? Cuando los datos se recopilan en intervalos tan largos, los problemas que ocurren en tiempo más granular no se reflejan en los datos. Considera qué pasa cuando los nodos de cómputo recopilan datos cada segundo o cada 15 segundos mientras los switches recopilan datos cada minuto o más.

Los hipos de red como latencia y pérdidas que son visibles para los endpoints de cómputo no son visibles en la vista mostrada por sus contrapartes de networking. Esto establece la guerra clásica de la aplicación versus la red, donde cada lado se encoge de hombros e insiste que el problema no es por culpa de ellos.

Hasta el día de hoy, SNMP es encajado o atornillado después de que una característica de networking es desarrollada, nunca desarrollado en sincronía o como parte de la característica. En términos prácticos, esto significa que los desarrolladores de router y bridge proporcionan acceso CLI local a mucha más información para su beneficio de depuración, y solo después consideran el acceso basado en SNMP.

Pero el enfoque SNMP para telemetría significa que si no hay un modelo de datos SNMP para proporcionar información, la información no puede ser proporcionada. No es raro que información valiosa sea proporcionada solo por comandos emitidos por el operador y carente de un modelo de datos SNMP.

Como el STP, SNMP es ampliamente considerado como una tecnología cuyo tiempo ha terminado. Los operadores de red han soportado el protocolo y el modelo de datos que creó principalmente debido a la falta de una alternativa.

### Enfoque Caja por Caja para la Observabilidad de Redes

Hace unos años, cuando comencé a interesarme profundamente en la observabilidad de redes, pasé un poco de tiempo hablando con operadores sobre su metodología de resolución de problemas. Lo que se hizo inmediatamente aparente fue que involucró mucho SSH a cajas. Usando ping y traceroute para determinar el locus del problema, el operador de red típicamente abría múltiples ventanas de terminal, iniciando sesión en la caja en el locus y sus cajas vecinas.

Entonces procedían a examinar la configuración de cada router y el estado de varios componentes como la tabla de enrutamiento y el estado del protocolo de enrutamiento, caja por caja, tratando de aislar el problema. Los gráficos y alertas SNMP estaban involucrados, pero realmente no ayudaban a profundizar en el problema demasiado rápido.

Toma un ejemplo simple, en el que estás tratando de determinar por qué una adyacencia OSPF está caída. El problema será más probablemente causado por una configuración incorrecta. Resolverlo involucra mirar múltiples piezas de información a través de las dos cajas para identificar la causa de la configuración incorrecta. Los registros son a veces útiles para encontrar la causa más rápido, pero no siempre (por ejemplo, si las subredes están mal configuradas en los dos extremos).

Como otro ejemplo, vi a un cliente luchar para identificar el mal comportamiento de ciertas aplicaciones cuando la virtualización de red estaba habilitada. Al final, el problema fue causado por un MTU mal configurado en uno de los enlaces de tránsito.

## ¿Por Qué es Difícil la Observabilidad con Networking?

Una observación general es que la observabilidad ha sido más difícil con networking que con la programación de sistemas únicos. Esto es debido a dos razones primarias: el diseño de routers y bridges como appliances en lugar de como plataformas bien definidas (y abiertas), y el diseño del silicio de conmutación de paquetes.

Los nodos de cómputo son plataformas de propósito general. Esto significa que personas distintas a los proveedores de plataforma pueden escribir software que corre en la plataforma. Esto permite innovación a un ritmo más rápido y de maneras que son más apropiadas para un operador que para un desarrollador. Así que el cómputo puede innovar en términos de monitoreo proporcionando múltiples herramientas como **statsd** y **collectd**.

Porque la generación de información de observabilidad está desacoplada de su transporte, un operador puede recopilar la información de cualquier manera que el desarrollador la proporcione, empaquetarla de una manera que sea apropiada para el operador, y transportarla usando cualquier protocolo que sea apropiado en el momento. El operador puede elegir enviar los datos en bruto, masajear los datos a alguna otra forma más apropiada antes de enviarlos, controlar cuán a menudo y cuándo se recopilan, etc.

Nada de esto es posible en routers y bridges, incluso hoy. Algunos proveedores tradicionales como Arista proporcionan mejor soporte que otros, pero no es como tener Linux (incluso si a Arista le gusta hablar de ello de esta manera).

En un nodo de cómputo, puedes hacer un paso único a través de una función. No es posible hacer un paso único a través del silicio de reenvío de paquetes. La velocidad y las capacidades del switch han sido los disuasivos para esta transparencia. Proveedores de chips como Barefoot Networks están tratando de cambiar esto proporcionando información detallada sobre qué pasa al paquete mientras es reenviado de una manera que no era posible antes.

Aunque otros proveedores de silicio comercial están comenzando lentamente a hacer lo mismo, el silicio de conmutación permanece relativamente opaco. Además, las herramientas para procesar lo que sea que produzcan tales chips de conmutación aún están evolucionando.

## Observabilidad en Redes de Centros de Datos: Características Especiales

Las redes siempre han sido difíciles de observar. Pero el advenimiento del centro de datos nativo de la nube hace el problema peor. Aquí hay algunas razones por las que esto es así:

### Multiruta (Multipathing)

Las redes IP evolucionaron en una era de conectividad escasa. El centro de datos es en comparación una red altamente densa. **La multiruta es la norma, no la excepción**. Muchos operadores usan ping para verificar conectividad entre endpoints, pero ping no prueba alcanzabilidad sobre todas las rutas. Así que los operadores tienen que cambiar la forma en que buscan conectividad.

Cuando se trata de esa otra herramienta común de resolución de problemas de red, traceroute, muchas versiones de proveedor de la herramienta no soportan multiruta, hasta donde puedo decir. Las versiones de traceroute enviadas por defecto con servidores (mtr en Ubuntu, por ejemplo) necesitan ser usadas con opciones adicionales (-u) para revelar multiruta.

### Oscurecido por Túneles

Cuando la virtualización de red está desplegada, ninguna implementación popular del comando traceroute puede revelar las múltiples rutas vía el underlay para llegar al destino. Algunos proveedores hacen que esto funcione si todo el equipo es suyo, pero no en el caso general. Una incapacidad para ver las rutas de red de una manera unificada hace que las herramientas de resolución de problemas de red más comunes sean más difíciles de usar.

Así, usar la herramienta traceroute estándar como una forma de fijar el locus de un problema ya no es posible.

### Contenedores y Microservicios

El advenimiento de la arquitectura de microservicios hace que los endpoints sean más efímeros y la comunicación entre los microservicios aún más crítica. Sin embargo, las herramientas de observabilidad de red hoy están compartimentadas entre cómputo y red (y almacenamiento). Esto, combinado con las vidas cortas de los contenedores, hace más difícil para los administradores de red realizar análisis post-mortem.

Una empresa con la que trabajé en mi vida pasada luchó para encontrar el servidor en el que estaba corriendo un contenedor, el prerrequisito esencial para aislar el problema.

### Automatización

La automatización de red es una habilidad fundamental para la eficiencia operacional en el centro de datos nativo de la nube. La automatización es en algún nivel, código, y el código tiene errores. Los errores cometidos con automatización pueden afectar toda la red de maneras más complicadas. Así que la capacidad de validar y resolver problemas rápidamente es importante.

### Switches de Factor de Forma Fijo

La topología Clos libera la red para ser construida enteramente con un solo tipo (o como mucho un puñado de tipos) de dispositivo. Pero la muerte de las godboxes significa que hay muchos más dispositivos que gestionar, así que el enfoque clásico de resolución de problemas caja por caja de las redes no funciona tan bien.

Hay muchos beneficios de tener dispositivos simples y de factor de forma fijo incluso para observabilidad, pero ir más allá del monitoreo simple es importante debido al número de dispositivos.

Habiendo considerado las dificultades con la observabilidad en el centro de datos, consideremos las formas en que la observabilidad se hace más fácil por el centro de datos nativo de la nube:

### Switches de Factor de Forma Fijo (Ventajas)

Cajas más pequeñas significa que podemos sondear el dispositivo más frecuentemente para información, porque cada caja tiene una cantidad mucho menor de información que recopilar y reportar. Tener un solo (o un puñado) tipo de dispositivo hace más factible desplegar una solución de telemetría homogénea.

### Desagregación

La desagregación de red y los requerimientos del centro de datos nativo de la nube han elevado la necesidad de construir switches como plataformas, no como appliances. Como resultado, los switches desagregados corren Linux como el OS de red, permitiendo la unificación de herramientas y de recopilación de ciertos tipos de datos como estadísticas de interfaz.

**"Telemetría de streaming"** es un gran tema en networking hoy. El streaming contrasta con la generación anterior, que recopiló datos usando SNMP en intervalos medidos en minutos. Incluso proveedores tradicionales como Arista y Cisco han comenzado a ofrecer la capacidad de recopilar datos usando métodos no-SNMP.

## Descomponiendo la Observabilidad

Como la declaración de Twitter en la sección anterior indicó, la observabilidad puede ser descompuesta en las siguientes piezas:

• **Telemetría**, o la recopilación de datos

• **Almacenamiento**: cómo los datos recopilados son almacenados

• **Monitoreo**

• **Alertas**

• **Análisis de datos y consultas ad hoc**

### Las Mecánicas de la Telemetría

La telemetría es la recopilación automatizada de datos de sitios remotos en una ubicación central. El proceso de telemetría puede ser dividido en **qué** (qué se recopila), **cuándo** (cuándo se recopila), y **cómo** (cómo se transporta).

En las redes hoy, SNMP controla la respuesta a todas las preguntas. Qué se recopila está limitado a los modelos de datos SNMP soportados por el dispositivo. Cuándo está determinado por la frecuencia que no causa que SNMP se sobrecargue y traiga abajo el sistema. Cómo es simplemente SNMP. Sin embargo, incluso los dispositivos de red tradicionales soportan alguna forma de envío de registros a una ubicación central, usualmente vía el protocolo syslog.

Echemos un vistazo más cercano a cada parte y estudiemos las alternativas.

#### ¿Qué Recopilamos?

Las métricas y registros son constructos bien entendidos que sabemos que necesitamos recopilar. En la arquitectura de microservicios, el **rastreo de llamadas distribuidas** es considerado críticamente importante para rastrear un componente con mal rendimiento o que falla.

En switches de red, las trazas de llamadas pueden ser reemplazadas por trazas de paquetes. Hasta el advenimiento del silicio de conmutación como el Tofino de Barefoot Networks, las trazas de paquetes se basaban en muestreo de paquetes y una tecnología llamada **sFlow**. Además, información de estado sobre el dispositivo, como las tablas de reenvío (tabla MAC, tabla ARP/ND, rutas, etc.), junto con el estado de protocolos de control son todos útiles de recopilar.

Hay dos escuelas de pensamiento sobre qué datos recopilar. La primera escuela de pensamiento viene de Etsy, que fue uno de los pioneros de telemetría cuando introdujo statsd. En un post seminal y humorístico, la compañía escribió: "Si la Ingeniería en Etsy tiene una religión, es la Iglesia de los Gráficos. Si se mueve, lo rastreamos. A veces dibujaremos un gráfico de algo que aún no se está moviendo, solo en caso de que decida hacer una carrera por ello."

**Brendan Gregg** en Netflix, otro pensador prominente y practicante en el diseño y arquitectura de sistemas distribuidos, proporcionó una descripción accionable de qué recopilar. Se le acredita con el **modelo USE** de recopilación de datos sobre un recurso. USE significa **Utilización, Saturación y Errores**.

Por ejemplo, en networking, los enlaces son un recurso crítico. Así que monitorear paquetes recibidos, paquetes transmitidos, y conteos de bytes en la interfaz determina utilización, conteos de pérdidas y errores determinan errores, y utilización de buffer determina saturación. Así, estos parámetros determinan las métricas USE para una interfaz.

Medidas similares pueden ser fácilmente determinadas para otros recursos críticos como CPU, memoria, temperatura, etc. En enrutamiento, puedes considerar una medida de qué tan llena está la tabla de enrutamiento y la distribución de prefijos como ejemplos de estadísticas útiles para recopilar.

También puedes recopilar el estado de todas las tablas de hardware como tablas ACL, tabla MAC, y la tabla de túnel para monitorear qué tan llenas están.

Un parámetro adicional e importante para que los operadores deriven de las estadísticas de interfaz capturadas es lo que llamo la **relación de polarización** entre los uplinks de las hojas. En una topología Clos, alta capacidad se logra cuando el ancho de banda usado en cada uplink es aproximadamente el mismo. Si esto no está sucediendo, podría ser una indicación de que o el hashing de flujo no está funcionando tan bien como es necesario o que hay muchos flujos elefante que han terminado siendo hasheados al mismo enlace.

Puedes identificar esta condición parcialmente mirando la relación de conteos de paquetes a través de los enlaces. Si la relación de polarización no está muy cerca de 1, las aplicaciones podrían estar sufriendo rendimiento subóptimo como consecuencia. Podría ser necesario ajustar los parámetros del algoritmo de hashing de flujo (típicamente la semilla de hashing) para arreglar el problema.

El famoso libro de Google **Site Reliability Engineering** (O'Reilly) añade **latencia** como otra métrica importante para recopilar. Todos los grandes proveedores de servicios en la nube que conozco miden latencia a través de la red y usan variaciones anómalas en esta latencia para detectar problemas.

Las capturas de paquetes usando sFlow son otro tipo de datos útiles para rastrear qué tipo de tráfico está fluyendo a través de la red. He oído de muestreo de paquetes sFlow usando 1 en 30,000 paquetes en ciertas redes grandes.

#### ¿Cómo Recopilamos?

Después de que hayas identificado un conjunto de información para recopilar datos, necesitas determinar cómo recopilarla. Por mucho tiempo, SNMP fue la única respuesta en equipo de red. En nodos de cómputo, herramientas como **collectd** y **statsd** han sido populares por mucho tiempo. Pero ambas están siendo suplantadas por herramientas más nuevas como **Prometheus** e **InfluxDB**.

La popularidad de estas herramientas también se ha extendido al equipo de red, donde su uso está agrupado bajo el apodo de marketing de **telemetría de streaming**. Herramientas de big data como **Kafka** también están siendo cada vez más utilizadas para transmitir los datos de varios endpoints a un recolector.

Cuando se trata de logging, el modelo más común es usar **syslog** para empujar datos a un servidor syslog remoto. De ahí, la gente empuja los datos a analizadores de registros poderosos como **Splunk** o el equivalente de código abierto, **ELK** (que significa Elastic, Logstash, y Kibana, los tres componentes del producto).

Un debate popular que surge cuando se trata de las mecánicas de recopilación de datos es si el **modelo pull o push** es mejor. Específicamente, los operadores argumentan si es más útil empujar datos de los endpoints (que corren agentes de recopilación de datos) a un recolector o hacer que el recolector sondee los agentes a un intervalo de sondeo especificado.

Por mucho tiempo, la gente de cómputo se enfocó en empujar los datos, mientras que los operadores de red estaban extrayendo los datos. Con el advenimiento de Prometheus, el modelo pull se volvió popular incluso con la gente de cómputo.

En mi opinión, la pregunta de cuál es mejor, pull o push, genera la respuesta de ingeniería clásica: **depende**. Podemos usar características clave para medir las fortalezas y debilidades del sistema. Aquí están las diferencias primarias entre los modelos:

##### Monitoreo Justo a Tiempo

Con el modelo push, los agentes pueden empujar los datos al recolector tan pronto como ocurren eventos, permitiendo alertas oportunas y captura de información. En un modelo pull, el recolector sabe de un evento solo cuando decide extraer la información. Si el sistema corriendo el agente sufre una falla catastrófica, el evento podría ni siquiera ser capturado en absoluto porque el sondeo llegó demasiado tarde.

Esto, pienso, es la diferencia central entre un modelo pull y push. El resto puede ser diseñado.

##### Necesidad de Agentes

El modelo pull puede ser diseñado para usar transporte y comandos existentes para extraer los datos. Por ejemplo, puedes usar la API REST disponible con un sistema para extraer los datos relevantes a la frecuencia que desees. Con push, necesitas agentes específicos del NOS para cada solución de telemetría.

Dada la naturaleza cerrada del equipo de red, esto ha sido un factor decisivo. Pero el advenimiento de la desagregación de red ha abierto a los proveedores para comenzar a abordar este problema.

##### Hacer Cambios es Complejo

Si necesitas cambiar la frecuencia de recopilación de datos o qué se recopila, debes tocar cada agente afectado. En un modelo pull, el recolector es el único que tiene que cambiar.

Para abordar la diferencia inasalible entre modelos push y pull, SNMP respondió con "y", no "o". SNMP usó un modelo push usando lo que llamó **traps** para notificar al recolector de eventos críticos y sensibles al tiempo mientras usaba el modelo pull para recopilar datos que eran menos sensibles al tiempo. Un ejemplo de datos críticos y sensibles al tiempo son eventos de enlace arriba o enlace abajo, mientras que las estadísticas de interfaz es un ejemplo de datos que no son críticos en tiempo.

#### ¿Cuándo Recopilamos?

Como discutimos en "Los Desencantos de SNMP", el cómputo y la red deberían recopilar datos a la misma frecuencia—mucho más a menudo de lo que es actualmente común en networking. Recopilar datos muy infrecuentemente hace difícil capturar problemas y entender tu sistema bien. Pero recopilar datos muy frecuentemente también puede ser innecesario.

Por ejemplo, si el NOS extrae estadísticas del hardware cada 30 segundos, sondear para estadísticas más rápido que eso no es útil. Verificar fallas de disco cada 15 segundos es otro ejemplo de frecuencia innecesaria. En general, un período por defecto de **15 segundos** parece apropiado a través tanto de red como cómputo para la mayoría de los casos. Es el tiempo por defecto usado en Prometheus también.

Cualquiera que sea la frecuencia, es importante hacer el intervalo de medición para un servicio específico uniforme a través de todos los nodos: cómputo y red.

### Almacenando los Datos

El modelo usado para recopilación determina cómo los datos son almacenados, a menudo. La mayoría de las herramientas usan una **base de datos de series de tiempo**. En el pasado, cuando el almacenamiento era caro y los sistemas eran más simples, los datos eran frecuentemente **enrollados** o agregados dentro de una hora o así.

En otras palabras, si una métrica era recopilada cada minuto, al final de una hora, la métrica era enrollada para la hora almacenando el promedio para la hora junto con otra información como min, max, y a veces desviación estándar. Con esto, los datos para cada minuto individual se perdían. Similarmente, los datos por hora eran enrollados al día, los datos del día eran enrollados a una semana, etc.

La idea se basaba en la observación de que datos más antiguos son menos útiles y que por lo tanto, datos enrollados eran información suficiente. En nodos de cómputo, statsd enrollaba datos que recopilaba cada segundo en intervalos de cinco segundos o más grandes antes de empujarlos al recolector.

Sin embargo, con almacenamiento barato y más experiencia en resolución de problemas de sistemas, **enrollar datos ahora es mal visto**. Los operadores a menudo quieren resolver problemas de comportamiento no crítico, pero inesperado que podría haber ocurrido durante el fin de semana cuando regresan al trabajo el lunes. Así que datos en bruto, capturados digamos cada 15 segundos, son a menudo almacenados por días y enrollados solo después de una semana o dos. Esta es la nueva norma.

## Los Usos para Múltiples Fuentes de Datos

Así que recopilamos todos estos datos diferentes. **¿Es un tipo mejor adecuado para responder ciertos tipos de preguntas que los otros?** Noto que los operadores de red son llamados para dos clases distintas de problemas: uno donde la comunicación ha fallado, y el otro cuando la comunicación es subóptima.

La primera clase es cuando A no puede hablar con B, mientras que la segunda clase es cuando la comunicación de A con B es muy lenta y con pérdidas. Además de esto, la observabilidad también es necesaria para planificación de capacidad.

Que A no pueda hablar con B es casi siempre el resultado de estado incorrecto o inconsistente, ya sea en la red o en cualquiera de los endpoints, A y B. Por ejemplo, si A está usando el hostname de B para alcanzarlo, el problema podría ser una dirección de servidor DNS mal configurada o simplemente inhabilidad para alcanzar el servidor DNS.

El problema también podría ser que el hostname de B esté mal configurado en DNS, o en A o B mismo. Manejar fallas completas de comunicación es un proceso complejo que involucra examinar el estado a través de múltiples nodos para rastrear el problema.

Sin embargo, en algunos casos, el problema es enteramente causado por un cable malo. Si examinas las métricas y ves que el conteo de errores o conteo de pérdidas está aumentando continuamente en cualquier lugar a lo largo de la ruta de A a B, serás capaz de aislar el problema.

La comunicación subóptima entre A y B similarmente podría ser debido a enlaces congestionados o a bucles de enrutamiento transitorios pero persistentes. Así que examinar métricas para enlaces congestionados es importante, como lo es examinar registros para ver si hay algún bucle de enrutamiento persistente.

**Las capturas de paquetes son útiles más para cumplimiento y seguridad que para observabilidad.** Es bastante caro capturar incluso solo las cabeceras en un router moderno de centro de datos, que transfiere desde 3.2 a 12.8 terabytes por segundo de datos. Usar sFlow es mejor para obtener un muestreo estadístico de los datos fluyendo a través de la red.

Las capturas de paquetes de protocolos de control pueden ser útiles cuando se depuran ciertos problemas de protocolo de control. Estos usualmente involucran correr tcpdump o Wireshark.

**La moraleja de la historia es que necesitarás todos los tipos de herramientas e información para aislar un problema.**

## De Alertas y Dashboards

Toda esta recopilación de datos ha sido tradicionalmente usada para alertas y construcción de dashboards.

### Alertas

Las **alertas** involucran notificar al operador proactivamente de eventos críticos, esperemos que antes de que los efectos de los problemas se vuelvan extendidos o catastróficos. La definición de qué es crítico, cuáles son los valores umbral, el mecanismo de alerta, quién es alertado, etc., son personalizables, porque cada sistema necesita elegir valores altamente específicos para cumplir la misión de notar y recuperarse de problemas serios.

Con el uso creciente de herramientas como HipChat, PagerDuty, y Slack, cualquier framework de alertas moderno debe interactuar con estas herramientas en lugar de meramente enviar email o encender un dashboard.

Tristemente, **las alertas son una de las herramientas más débiles en el toolkit de observabilidad del operador**. Lleva a "fatiga de alertas" como el niño que gritó lobo una vez demasiado. Los operadores empiezan a ignorar alertas porque el sistema de alertas es demasiado simple y las alertas resultan ser falsos positivos.

Muchas encuestas y estudios confirman este problema. Un ejemplo de tal falso positivo es cuando una CPU hace spike momentáneamente pero baja de vuelta a niveles normales. Un sistema de alertas que te permite vigilar una anomalía para que persista sobre unos pocos ciclos antes de disparar una alerta sería mejor en generar menos falsos positivos.

Otro ejemplo de un mal sistema de alertas es notificar a demasiada gente. Una tercera forma de funcionar pobremente es un sistema de alertas que genera alertas duplicadas. Los libros SRE de Google proporcionan buenas ideas sobre cómo construir un buen sistema de alertas.

### Dashboards

La otra cosa para la que se usan los datos es construir **dashboards** del sistema distribuido. El dashboard consiste en gráficos que se supone revelan de un vistazo si algo está mal con el sistema, y alguna pista de cómo buscar la fuente del problema.

Por ejemplo, un simple bloque rojo/amarillo/verde podría indicar si BGP está funcionando apropiadamente a través de la red. Típicamente, el dashboard de red es diferente del dashboard de monitoreo de aplicación, y diferentes equipos son responsables de cada uno.

Además, diferentes herramientas cada una tienen sus propios dashboards. Las herramientas de logging vienen con dashboards que difieren para las herramientas que recopilan estadísticas, las herramientas que hacen muestreo de paquetes, etc.

Las herramientas modernas tratan de superar algo de esta fragmentación integrando otros tipos de datos junto con su competencia central. Por ejemplo, el favorito de logging ELK tiene Beats para recopilar estadísticas. Las herramientas de graficación modernas como **Grafana** te permiten extraer datos de múltiples backends y personalizar tu propio dashboard.

Más allá de eso, la gente está usando herramientas como **Plotly** y **Bokeh** para desarrollar sus propios dashboards sofisticados. Pero todo esto no está disponible para la gran mayoría de operadores de red, porque no están acostumbrados a desplegar dashboards como este.

Sin embargo estén ensamblados, **los dashboards son mejores indicando la existencia de un problema que señalando la causa**. Como Charity Majors dijo una vez: "**No puedes depurar con un dashboard.**"

Con el advenimiento de almacenamiento barato y la capacidad de almacenar datos en bruto por períodos más largos de tiempo, ¿cómo podemos movernos más allá de dashboards y alertas para crear sistemas altamente observables e informativos?

Herramientas de análisis de datos como **pandas de Python**, y lenguajes de consulta de datos como **SQL**, están emergiendo para ayudar a los operadores hacer preguntas de los datos recopilados y buscar correlaciones de maneras que el desarrollador de red no pretendía. En otras palabras, proporcionan un paso hacia una verdadera plataforma de consultas para hacer preguntas no anticipadas por adelantado, de una manera similar a un debugger.

Sin embargo, no existe herramienta de código abierto que proporcione tal funcionalidad.

## Resumen

En este capítulo, examinamos qué es la observabilidad y por qué es tan importante en el centro de datos nativo de la nube. Tristemente, la escasez de herramientas multiproveedor o de código abierto que ayuden a abordar los aspectos de resolución de problemas y consultas ad hoc de la observabilidad de redes me previene de escribir sobre el uso práctico de este aspecto de observabilidad.

No cubro el despliegue de monitoreo y alertas en este libro largamente debido al aumento en el tamaño de este libro y la falta de tiempo. Esperemos que la información presentada en este capítulo ayude a guiar qué es útil recopilar y por qué.

## Referencias

• Schwartz, Baron. "See the Details with 1-Second Resolution Data".

• Majors, Charity. "Observability—A 3-Year Retrospective".

• Volz, Julius. "Pull doesn't scale—or does it?".

• Los libros SRE de Google, *Site Reliability Engineering* y *The Site Reliability Workbook* (O'Reilly).

---

**Nota del Docente:** Este capítulo representa los fundamentos esenciales de la observabilidad en redes modernas. Los estudiantes deben familiarizarse especialmente con las diferencias entre monitoreo tradicional y observabilidad, así como comprender los desafíos específicos que presenta la arquitectura de centros de datos actuales. La evolución desde SNMP hacia telemetría de streaming representa un cambio paradigmático en cómo gestionamos y entendemos el comportamiento de nuestras redes.