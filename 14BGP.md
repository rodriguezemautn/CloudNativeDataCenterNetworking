# Capítulo 14. BGP en el Centro de Datos

*¿Te ahorraría mucho tiempo si simplemente me rindiera y me volviera loco ahora?*
—Douglas Adams

BGP es como una bestia mítica: respetada pero también muy temida. Desde su nacimiento en 1989 como reemplazo de un protocolo de enrutamiento llamado Protocolo de Gateway Exterior (EGP) hasta el presente, BGP ha evolucionado hacia un protocolo de enrutamiento sofisticado, maduro, rico (y por lo tanto, algunos dirían, complejo), que aún es responsable de unir Internet tal como la conocemos hoy. Además de esto, se ha aplicado para resolver el enrutamiento en nuevas áreas (el centro de datos) que están lejos de sus raíces. Además, también se ha transformado para admitir nuevas ideas como los controladores SDN. Para sus detractores, Douglas Adams probablemente captura perfectamente sus sentimientos sobre entender BGP.

Me gustaría ahorrarte mucho tiempo para no volverte loco. Así que comenzamos con una breve descripción general de solo aquellos conceptos básicos de BGP que se requieren para entender su uso dentro del centro de datos. Después de eso, examinamos las adaptaciones específicas para hacer que BGP funcione en el centro de datos. Este capítulo es una introducción concisa al protocolo. Los lectores interesados en más detalles pueden consultar el estándar u otros libros sobre el tema.

Al final de este capítulo, un lector debería poder responder preguntas como estas:

- ¿Qué significan los términos de BGP como ASN, comunidad, atributo y mejor ruta?
- ¿Debería usar eBGP o iBGP en el centro de datos?
- ¿Cuál es el esquema de numeración ASN al usar BGP en el centro de datos?
- ¿Cómo se modifican los temporizadores de BGP para uso en el centro de datos?

Este capítulo establece el escenario para los próximos dos capítulos, que cubren cómo se configura BGP para una red Clos, sin y con virtualización de red.

## Conceptos Básicos de BGP

Si eres nuevo en BGP, o tal vez quieres un repaso, esta sección es para ti. Esta es una descripción tipo "Cliff Notes" de BGP, como corresponde a un libro como este.

### Visión General del Protocolo BGP

BGP se denomina protocolo de enrutamiento de vector de ruta. Un vector es una matriz o lista de objetos. Por lo tanto, un protocolo de enrutamiento de vector de ruta es uno que construye y distribuye un vector de objetos, cada objeto definiendo la ruta desde una dirección de red (generalmente IP) a otra. Escribo "objetos" y no "enrutadores" porque el objeto es algo llamado AS, sobre lo cual tengo más que decir más adelante.

A la fecha de esta escritura, el número de versión de BGP es 4, también conocido como BGP-4. Se define en RFC 4271, aunque algunas especificaciones en ese documento han sido anuladas por RFCs posteriores (por ejemplo, el RFC de Anuncio de Capacidades).

BGP se ejecuta sobre TCP. Esto permite a BGP ignorar problemas como fragmentación, reensamblaje, manejo de confirmaciones, retransmisiones y otros problemas que otros protocolos de enrutamiento típicamente manejan. De hecho, BGP es el único protocolo de enrutamiento que se ejecuta sobre TCP. Todos los demás protocolos comunes se ejecutan sobre IP, o aún más abajo, como un paquete L2. BGP acepta nuevas conexiones y envía solicitudes de conexión al puerto TCP número 179.

La notoria complejidad de BGP proviene de su versatilidad. Por ejemplo, los pares BGP intercambian información de enrutamiento para múltiples tipos de red, incluyendo IPv4, IPv6 y tecnologías de virtualización de red incluyendo MPLS y VXLAN. Por lo tanto, BGP se denomina protocolo de enrutamiento multiprotocolo. Y debido a que BGP intercambia información de enrutamiento a través de dominios administrativos, admite la capacidad de aplicar políticas de enrutamiento complejas. Estas políticas gobiernan múltiples aspectos del comportamiento de BGP, incluyendo calcular la mejor ruta para alcanzar un destino, las rutas que se anuncian y los atributos con los que se anuncian. BGP admite ECMP, que se definió en el Capítulo 5, así como Multipath de Costo Desigual (UCMP), aunque no todas las implementaciones admiten UCMP.

El emparejamiento BGP entre hablantes en diferentes dominios administrativos (o sistemas autónomos en la jerga de BGP) se denomina BGP externo (eBGP). El emparejamiento BGP entre hablantes dentro de un dominio administrativo (o dentro del mismo sistema autónomo) se denomina BGP interno (iBGP). BGP tiene diferentes reglas para el emparejamiento eBGP e iBGP.

BGP es un protocolo extremadamente extensible. La gente inventa nuevas ideas para él todo el tiempo. De muchas maneras, BGP es el protocolo HTTP para desarrolladores de enrutamiento. Se usa para transportar todo tipo de información entre enrutadores que podrían no tener nada que ver con enrutamiento y para lo cual BGP no fue originalmente diseñado. La extensibilidad de BGP lo hace muy adaptable y poderoso, pero también lo hace difícil de entender si intentas usar todas las miríadas de controles que proporciona. Es por esto que es crucial ser minimalista en el uso de BGP. No uses algo solo porque puedes.

### Emparejamiento BGP

El emparejamiento BGP no es una relación cliente-servidor sino una relación peer-to-peer. La Figura 14-1 muestra una línea de tiempo de muestra en la vida de una sesión de emparejamiento BGP.

**Figura 14-1. Diagrama de secuencia temporal de emparejamiento BGP**

*[Imagen que muestra la comunicación entre Peer A y Peer B, incluyendo TCP SYN, BGP OPEN, BGP KEEPALIVE, intercambio de rutas y terminación de sesión]*

Como pares, ambos extremos de una conexión BGP pueden iniciar la conexión TCP. Ambas conexiones típicamente tienen éxito, dejando a los dos lados con dos conexiones TCP separadas para comunicarse entre sí. Esta condición se denomina colisión de conexión en el estándar BGP. BGP reduce estas dos conexiones TCP a una sola conexión TCP resolviendo la colisión. La conexión TCP ganadora es la iniciada por el hablante con el router-id más alto, donde cada router-id se trata como un número de 32 bits sin signo. Un router-id es el identificador único del hablante BGP. A diferencia de algunos otros protocolos, BGP no define un campo de prioridad durante la iniciación de sesión, porque los detalles de qué conexión lateral se selecciona son un detalle menor que no afecta ninguna otra parte de la toma de decisiones de BGP.

El estándar BGP también define la posibilidad de una conexión "pasiva", en la cual un lado nunca inicia la conexión TCP sino que solo responde cuando otro nodo solicita una conexión. Esto se usa, por ejemplo, cuando endpoints ejecutando Kube-router u otras soluciones similares se emparejan con BGP ejecutándose en un enrutador. Discutimos las conexiones pasivas en el Capítulo 15.

### Máquina de Estados BGP

La máquina de estados BGP es bastante simple. Consiste en tres fases principales: establecimiento de conexión TCP, eliminación de colisión de conexión junto con intercambio de capacidades, e intercambio de rutas. Estas fases pasan por algunos estados más específicos, como se muestra en la Figura 14-2. Las líneas punteadas en la figura indican las transiciones de estado en caso de error, y las líneas sólidas indican las transiciones de estado bajo circunstancias normales. Los nombres de estos estados vale la pena aprenderlos, porque cuando miras la información de vecinos BGP, la salida del comando muestra el estado en el que se encuentra una sesión de emparejamiento.

**Figura 14-2. Máquina de estados BGP**

*[Imagen mostrando los estados: Idle, Connect, Active, OpenSent, OpenConfirm, Established, con las fases de Establecimiento de Conexión TCP, Eliminación de Colisión de Conexión/Intercambio de Capacidades, y Fase de Intercambio de Rutas]*

### Número de Sistema Autónomo

Cada hablante BGP se le asigna un ASN que identifica la organización representada por ese hablante. En el contexto de BGP, una organización se define como una red que está controlada por una entidad única y tiene una política de enrutamiento bien definida. Típicamente, proveedores de servicios como Verizon, AT&T y T-Mobile se les asigna cada uno un ASN único, y también lo son las grandes empresas como ExxonMobil, Apple y Amazon. En algunos casos, una organización podría tener varios ASNs (por ejemplo, como resultado de adquisiciones). Por ejemplo, Apple tiene tres ASNs, mientras que Amazon tiene 14.

El vector de ruta de una dirección de red es la lista de ASNs atravesados por esa dirección. Como tal, la lista de ASNs se usa para identificar bucles de enrutamiento, determinar la mejor ruta a un prefijo y asociar políticas de enrutamiento con redes. En Internet, cada ASN tiene permitido hablar autoritativamente solo sobre prefijos IP particulares.

Los ASNs vienen en dos variaciones: de dos bytes y de cuatro bytes. Los primos de dos bytes son más populares porque han existido más tiempo y también son más fáciles de leer (por ejemplo, el ASN de dos bytes 64000 es mucho más fácil de ver visualmente que el ASN de cuatro bytes 4200000000). La mayoría de suites de protocolos de enrutamiento hoy admiten ambas variantes.

Los ASNs también tienen un espacio de números privados para uso en redes internas, sin que Internet global sea consciente de estos números. Los centros de datos comúnmente usan los ASNs privados para uso interno. Discutimos esto con más detalle más adelante en el capítulo.

### Capacidades BGP

Como protocolo en continua evolución, BGP permite la negociación de capacidades en cada sesión de emparejamiento para asegurar que los dos lados intercambien solo información que sea compatible con ambos lados. Esta negociación se define por RFC 5492. Los tipos de capacidades intercambiadas (en el mensaje BGP Open) incluyen qué familias de direcciones son compatibles por cada lado.

### Atributos BGP, Comunidades, Comunidades Extendidas

Como dice mi amigo y experto BGP notable Daniel Walton, las publicidades de rutas BGP llevan pequeñas notas Post-it. Estas notas Post-it se denominan atributos de ruta BGP. Hay diferentes tipos de atributos, dependiendo de su uso y semántica. Los atributos se codifican usando el modelo bien conocido Tipo, Longitud y Valor (TLV).

El RFC base BGP-4 define siete atributos de ruta que cada implementación compatible debe admitir. Estos atributos se usan en el cálculo de mejor ruta de BGP. Por ejemplo, uno de los atributos, AS_PATH, es lo que lleva el vector de ruta asociado con una ruta.

Algunos atributos son obligatorios; en otras palabras, deben ser siempre transmitidos, mientras que otros podrían no aparecer siempre en un mensaje. Pero si cualquiera de los siete atributos de ruta base está presente, el receptor debe poder procesarlo. Otros atributos definidos fuera del RFC base se denominan atributos opcionales. No todas las implementaciones podrían admitirlos. Por ejemplo, el atributo MP_REACH_NLRI se usa para anunciar etiquetas MPLS, pero no todas las implementaciones necesitan admitir esto. El único requisito para que un receptor procese un atributo opcional es reenviar un atributo marcado como transitivo, incluso si no entiende ese atributo.

BGP también permite agrupación de rutas extensible por el usuario a través de un atributo llamado comunidades. Las comunidades son atributos opcionales transitivos. Las comunidades son usadas por operadores para agrupar un conjunto de rutas anunciadas para aplicar una política de enrutamiento. Una política de enrutamiento influye en la semántica del procesamiento de mensajes de Actualización BGP y cálculo de mejor ruta para esas rutas. Los operadores pueden usar comandos de configuración específicos de su pila de enrutamiento para configurar el etiquetado de rutas con comunidades y para influir en el comportamiento de BGP basado en el valor de una comunidad. Un solo mensaje de Actualización puede llevar múltiples comunidades.

Las comunidades son valores de cuatro bytes, no cadenas de texto arbitrarias. Los primeros dos bytes son siempre el ASN del hablante BGP que originó la comunidad, mientras que los dos bytes restantes se dejan a los operadores de red para usar como quieran. Como mucho de BGP, las comunidades fueron diseñadas en el amanecer temprano de Internet. Con el advenimiento de ASNs de 4 bytes y el deseo de más de 2 bytes de relleno del operador, ahora tenemos comunidades extendidas (8 bytes en lugar de 4), y comunidades grandes (12 bytes). La información de enrutamiento de virtualización de red con ASNs de dos bytes usa comunidades extendidas, mientras que la información con ASNs de cuatro bytes usa comunidades grandes.

### Cálculo de Mejor Ruta BGP

Un enrutador BGP calcula la mejor ruta para cada ruta anunciada, comenzando desde sí mismo. La selección de mejor ruta de BGP se activa cuando se recibe un nuevo mensaje UPDATE de uno o más de sus pares. Las implementaciones pueden elegir amortiguar la activación de este cálculo para que una sola ejecución procese todas las actualizaciones en lugar de activar actualizaciones de ruta rápidas ejecutando el cálculo demasiado frecuentemente. BGP anuncia una ruta solo si el cálculo cambia (agrega, elimina o actualiza) la mejor ruta para un destino de red dado.

OSPF, IS-IS y otros protocolos de enrutamiento tienen una métrica simple por la cual decidir la ruta específica a aceptar. ¡BGP tiene ocho! Puedes usar esta frase mnemotécnica concisa para recordar la prioridad en la cual estas métricas se usan al calcular la mejor ruta:

**Wise Lip Lovers Apply Oral Medication Every Night.**
*(Sabios Amantes de Labios Aplican Medicación Oral Cada Noche)*

Denise Fishburne, una ingeniera de Cisco, inventó esta frase y fue lo suficientemente amable para permitirme usarla en este libro. La Tabla 14-1 ilustra la correspondencia entre la mnemotécnica y las métricas reales. La mejor ruta se considera una que es mejor en el valor de la métrica en el orden especificado (ver sección 9.1 de RFC 4271 para detalles sobre el cálculo de mejor ruta). Si los valores son iguales para una métrica entre una nueva actualización y la mejor ruta existente, la siguiente métrica se compara para romper el empate.

**Tabla 14-1. Métricas de mejor ruta BGP**

| Mnemotécnico | Nombre de métrica BGP |
|--------------|----------------------|
| Wise (Sabio) | Weight (Peso) |
| Lip (Labio) | LOCAL_PREFERENCE |
| Lovers (Amantes) | Locally originated (Originado localmente) |
| Apply (Aplican) | AS_PATH |
| Oral (Oral) | ORIGIN |
| Medication (Medicación) | MED |
| Every (Cada) | eBGP over iBGP |
| Night (Noche) | Nexthop IGP Cost (Costo IGP del siguiente salto) |

Dicho esto, en el centro de datos, solo dos de estas métricas se usan: originado localmente y AS_PATH. En otras palabras, un prefijo que es local a un nodo se prefiere a uno aprendido vía BGP, y una ruta de longitud AS_PATH más corta se prefiere sobre una ruta con una longitud AS_PATH más larga. Si las longitudes AS_PATH son iguales, las rutas se consideran de costo igual. En realidad, la implementación BGP por defecto no solo requiere que las longitudes AS_PATH sean las mismas para ser consideradas de costo igual, sino que los ASNs individuales en el AS_PATH deben ser idénticos. Necesitas activar un control que relaje esta restricción y solo use la longitud AS_PATH para determinar costo igual.

### Soporte para Múltiples Protocolos

BGP puede anunciar cómo alcanzar no solo direcciones IP, sino también otra información como etiquetas MPLS y direcciones MAC. El estándar básico que define soporte para múltiples tipos de direcciones es RFC 4760. Cada protocolo de red compatible con BGP tiene su propio identificador, llamado Indicador de Familia de Direcciones (AFI). El AFI identifica el protocolo de red primario. Por ejemplo, IPv4 e IPv6 cada uno tiene su propio AFI. Sin embargo, incluso dentro de un AFI, hay necesidad de distinciones adicionales. Por ejemplo, la información de alcanzabilidad unicast y multicast difiere significativamente. BGP distingue estos casos usando números de Indicador de Familia de Direcciones Subsecuente (SAFI) separados para direcciones unicast y multicast. El AFI-SAFI IPv4 Unicast es el que se asume en el RFC base. Así que cuando no se especifica AFI/SAFI, se asume que se aplica a IPv4 Unicast.

La lista AFI/SAFI que es de interés para un hablante BGP se anuncia usando capacidades BGP en el mensaje BGP OPEN. Dos pares BGP intercambian información sobre una dirección de red solo si ambos lados anuncian un interés en su AFI/SAFI.

### Mensajes BGP

La Tabla 14-2 lista los diferentes tipos de mensajes enviados por BGP y sus usos específicos.

**Tabla 14-2. Tipos de mensajes BGP y su uso**

| Tipo de Mensaje | Uso | Periodicidad |
|----------------|-----|--------------|
| Open | Enviado en establecimiento de sesión para identificar enrutador e intercambiar capacidades | Una vez |
| Update | Usado para intercambiar anuncio y retiro de rutas | Solo cuando la información cambia |
| Keepalive | Latido, usado para señalar al par remoto que estamos vivos y funcionando | Configurado, usualmente 60 segundos |
| Notification | Enviado en error o cuando se cierra administrativamente la sesión | En error o cierre |
| Route Refresh | Solicitar al par remoto reenviar todas las rutas | Solo según sea necesario |

Cada mensaje BGP se codifica como un TLV. Cada mensaje BGP lleva un encabezado BGP fijo que también incluye el tipo de mensaje BGP.

El mensaje BGP de trabajo es Update, que lleva la lista de rutas anunciadas y la lista de rutas retiradas. A diferencia de OSPF e IS-IS, que retiran información envejeciendo la información de estado de enlace, BGP tiene un mecanismo de retiro explícito. El formato del mensaje Update BGP se muestra en la Figura 14-3(a). BGP usa el término Información de Alcanzabilidad de Capa de Red (NLRI) para significar las rutas anunciadas. Las comunidades se codifican en la sección "Lista de Atributos de Ruta".

**Figura 14-3. Mensaje de actualización BGP y formato para direcciones de red multiprotocolo**

*[Imagen mostrando (a) Formato de Mensaje BGP Update y (b) Formato para Anunciar Rutas Multiprotocolo]*

La Figura 14-3(b) muestra cómo se codifica el NLRI para familias de direcciones no IPv4. Esto se denomina MP_REACH_NLRI. Es un atributo de Ruta opcional, no transitivo. Cuando está presente, está en la parte "Atributos de Ruta" de la Figura 14-3(a). Información clave, como el siguiente salto para los prefijos listados en el NLRI, puede codificarse de manera diferente para IPv4 y otros protocolos. En IPv4, el siguiente salto está presente como un atributo de ruta bien conocido llamado NEXTHOP, codificado en la sección "Lista de Atributos de Ruta" del mensaje. Sin embargo, si estás anunciando rutas IPv6, el siguiente salto y las rutas anunciadas se codifican como se muestra en la Figura 14-3(b). Un solo mensaje Update BGP puede llevar información sobre más de un AFI/SAFI. Por ejemplo, un solo mensaje de actualización BGP puede llevar actualizaciones tanto para IPv4 como para IPv6. En tal escenario, el MP_REACH NLRI y el NLRI estándar están ambos presentes en el mensaje. Si no se está anunciando ningún prefijo IPv4, el atributo NEXTHOP no estará presente en la lista de atributos de ruta y solo el MP_REACH NLRI relevante contendrá la información de siguiente salto apropiada.

## Adaptando BGP al Centro de Datos

Antes de su uso en el centro de datos, BGP se usaba principalmente, si no exclusivamente, en redes de proveedores de servicios. Debido a esta historia, el despliegue de BGP necesita algunas modificaciones que no se discuten en los libros de BGP más comunes porque fueron escritos para redes de proveedores de servicios. Si eres un operador de red, entender estas diferencias y su razón es importante para prevenir errores de configuración.

La conectividad densa de la red del centro de datos es un espacio vastamente diferente de la conectividad relativamente escasa entre dominios administrativos. Por lo tanto, un conjunto diferente de compromisos son relevantes dentro del centro de datos. El uso de BGP en el centro de datos puede resumirse de la siguiente manera:

- eBGP se usa como el único protocolo de enrutamiento
- eBGP se usa con ASNs privados
- El esquema de numeración ASN de BGP debe ser tal que no te encuentres con el problema de caza de rutas de BGP
- Los temporizadores de BGP se adaptan para actualizar más agresivamente que en redes de proveedores de servicios

Examinemos cada uno de estos puntos con más detalle ahora.

### eBGP Versus iBGP

Dado que todo el centro de datos está bajo la égida de un solo dominio administrativo, iBGP parece la respuesta obvia. Pero eBGP se elige en casi todos los despliegues dentro del centro de datos.

La razón principal para esto es que eBGP es más simple de entender y desplegar que iBGP. iBGP puede ser confuso en su algoritmo de selección de mejor ruta, las reglas por las cuales se seleccionan, anuncian las rutas, y sobre qué atributos de prefijo se actúa o se ignoran. También hay limitaciones en el soporte multipath de iBGP bajo ciertas condiciones: específicamente, cuando una ruta es anunciada por dos nodos diferentes. Superar esta limitación es posible pero engorroso.

Un novato también es mucho más probable que se confunda con iBGP que con eBGP debido al número de controles de configuración que necesitan ser ajustados para lograr el comportamiento deseado. Muchos de los controles son incomprensibles para los recién llegados y solo agregan a su malestar.

Una razón no técnica fuerte para elegir eBGP es que hay más implementaciones completas y robustas de eBGP que de iBGP. La presencia de múltiples implementaciones significa que un cliente puede evitar el bloqueo de proveedor eligiendo eBGP sobre iBGP. Esto fue especialmente cierto antes de mediados de 2012; hasta entonces muchas implementaciones iBGP tendían a ser defectuosas y carecían de características requeridas para operar dentro del centro de datos.

### eBGP: Volando Solo

En el modelo tradicional de despliegue, BGP aprende de los prefijos a anunciar de otro protocolo de enrutamiento, usualmente OSPF, IS-IS, o Protocolo de Enrutamiento de Gateway Interior Mejorado (EIGRP). Estos se denominan protocolos de enrutamiento internos porque se usan para controlar el enrutamiento dentro de una empresa. Sin embargo, en el centro de datos, eBGP es el protocolo de enrutamiento interno. No se requiere uno adicional.

### ASNs Privados

Los ASNs privados son ASNs que no son visibles en Internet global. Son internos a una empresa, similar en forma a las direcciones IP privadas como las en la subred IPv4 10.0.0.0/8. Los ASNs privados vienen en ambas variantes de ASN de dos bytes y cuatro bytes. Los ASNs de dos bytes admiten 1,023 ASNs privados (64512–65534), mientras que los ASNs de cuatro bytes vienen con soporte para casi 95 millones de ASNs privados (4200000000–4294967294), más que suficiente para satisfacer un centro de datos de cualquier tamaño en operación hoy.

Nada impide a un operador usar ASNs globales dentro del centro de datos, siempre que sean despojados antes de comunicarse con el mundo exterior. Sin embargo, hay dos razones por las que esto no es una buena idea. La primera es que usar ASNs globales podría confundir a operadores y herramientas que intentan decodificar los ASNs en nombres significativos. Debido a que muchos ASNs son bien conocidos por los operadores, un operador podría muy bien confundirse, por ejemplo, al ver el ASN de Verizon en un nodo dentro del centro de datos.

La segunda razón es evitar las consecuencias de filtrar accidentalmente la información BGP interna a una red externa. Esto puede causar estragos en Internet. Por ejemplo, si un centro de datos usó el ASN de Twitter internamente, y accidentalmente filtró una ruta reclamando, digamos, que Twitter era parte del AS_PATH para una ruta públicamente alcanzable dentro del centro de datos, el operador de red sería responsable de un secuestro global masivo de un servicio bien conocido. Las configuraciones erróneas son la fuente número uno o número dos de todas las interrupciones de red, y evitar esto al no usar ASNs públicos es algo bueno.

### Esquema de Numeración ASN de BGP

Como se discutió en el Capítulo 5, el esquema de numeración ASN de BGP es el siguiente:

- Cada hoja obtiene su propio ASN
- Todas las espinas en un Clos de dos niveles obtienen un solo ASN. En un Clos de tres niveles, todas las espinas dentro de un pod obtienen el mismo ASN, pero el ASN es diferente para cada pod.
- En un Clos de tres niveles, todas las super-espinas obtienen el mismo ASN.

La Figura 14-4 ilustra este esquema de numeración.

**Figura 14-4. Numeración ASN BGP en una topología Clos de tres niveles**

*[Imagen mostrando la topología Clos con ASNs 65534 para super-spines, 65000 y 65020 para spine pods, y ASNs únicos para cada leaf (65001, 65002, 65021, 65022)]*

Como se discutió en el Capítulo 5, este esquema de numeración resulta en un enrutamiento simple arriba-abajo.

### PROBLEMA DE CAZA DE RUTAS DE BGP

Los protocolos de vector de ruta sufren de una variación de un problema llamado cuenta-a-infinito, que aflige a los protocolos de vector de distancia. Aunque no podemos entrar en todos los detalles de la caza de rutas aquí, puedes echar un vistazo a una explicación simple del problema de la topología simple mostrada en la Figura 14-5.

**Figura 14-5. Topología de muestra para ilustrar la caza de rutas**

*[Imagen mostrando la topología con routers R1, R2, R3, R4 donde R4 tiene la dirección 10.1.1.1]*

En esta topología, todos los nodos tienen ASNs separados. Ahora, considera la alcanzabilidad al prefijo 10.1.1.1 desde la perspectiva de R1. R2 y R3 anuncian alcanzabilidad al prefijo 10.1.1.1 a R1. El AS_PATH anunciado por R2 para 10.1.1.1 es [R2, R4], y el AS_PATH anunciado por R3 es [R3, R4]. R1 no sabe cómo R2 y R3 mismos aprendieron esta información. Cuando R1 aprende de la ruta a 10.1.1.1 de ambos R2 y R3, escoge uno de ellos como la mejor ruta. Debido a su soporte local para multipathing, sus tablas de reenvío contendrán alcanzabilidad a 10.1.1.1 vía tanto R2 como R3, pero la selección de mejor ruta de BGP internamente aún usa solo uno de R2 o R3 como la mejor ruta.

Asumamos que R3 es escogido como la mejor ruta a 10.1.1.1 por R1. R1 ahora anuncia que puede alcanzar 10.1.1.1 con el AS_PATH [R1, R3, R4] a R2. R2 acepta el anuncio, pero no lo considera una mejor ruta para alcanzar 10.1.1.1, porque su mejor ruta es el AS_PATH más corto R4.

Ahora, cuando el nodo R4 muere, R2 pierde su mejor ruta a 10.1.1.1, y así recomputa su mejor ruta vía R1, con el AS_PATH [R1, R3, R4]. R2 también envía un mensaje de retiro de ruta para 10.1.1.1 a R1. R3 hace lo mismo. Sin embargo, si el retiro de ruta de R3 llega antes que el de R2, R1 cambia su mejor ruta a R2 y anuncia la ruta a 10.1.1.1 con el AS_PATH [R1, R2, R4]. R3 ahora cambia a usar la ruta vía R2 como la mejor ruta y piensa que la ruta 10.1.1.1 aún es alcanzable. Cuando el retiro de R2 a la ruta 10.1.1.1 alcanza a R1, R1 retira su ruta a 10.1.1.1 y envía su retiro a R3. La secuencia exacta de eventos podría no ser como se describe aquí debido al tiempo de intercambios de paquetes entre los nodos y cómo funciona BGP, pero es una aproximación cercana.

La versión corta de este problema es esta: porque un nodo no conoce el estado de enlace físico de cada otro nodo en la red, no sabe si la ruta realmente se fue (porque el nodo al final se cayó) o es alcanzable vía alguna otra ruta. Y así, un nodo procede a cazar alcanzabilidad al destino vía todas sus otras rutas disponibles. Esto se denomina caza de rutas.

En la topología simple de la Figura 14-5, esto no se veía tan malo. Pero imagina que R1 y R4 son hojas en una topología Clos, y R2 y R3 son las espinas. Considera una topología Clos normal en la cual hay 32 o 64 hojas y cuatro a ocho espinas. Cada hoja puede escoger una espina diferente como su mejor ruta. Cuando R4 muere, cada espina caza la ruta a R4 vía cada una de las hojas, con algo de caza adicional mientras cada hoja escoge una espina diferente como la mejor ruta. El problema puede volverse bastante significativo, con una superabundancia de intercambios de mensajes adicionales y pérdida aumentada de tráfico debido a desinformación propagándose más tiempo del necesario.

### Selección de Multipath

Como se describió anteriormente, dos rutas se consideran iguales si son iguales en cada uno de los ocho criterios mencionados. Uno de los criterios es que los números AS en el AS_PATH coincidan exactamente, no solo que tengan rutas de igual longitud. Esto rompe el multipathing en dos escenarios de despliegue comunes dentro del centro de datos.

El primer escenario de despliegue, en el cual la misma ruta podría ser anunciada desde diferentes ASNs, es cuando un servidor está conectado dualmene, con un ASN separado para cada switch top of rack, como se muestra en la Figura 14-6. En la figura, las formas ovaladas representan un bond o canal de puerto; es decir, los dos enlaces se hacen parecer como un enlace lógico de mayor velocidad a los protocolos de capa superior.

**Figura 14-6. La necesidad de mirar solo las longitudes AS_PATH**

*[Imagen mostrando la configuración de dual-attached server con switches AS 64600 y AS 64601 conectados a spines AS 65500]*

Asumamos que ambas hojas anuncian una ruta de subred a 10.1.1.0/24, la subred del puente al cual el servidor está conectado. En este caso, cada espina ve la ruta a 10.1.1.0/24 siendo recibida, una con AS_PATH de 64600, y la otra con un AS_PATH de 64601. Según la lógica para rutas de costo igual, BGP requiere no solo que las longitudes AS_PATH sean las mismas, sino que los AS_PATHs contengan la misma lista ASN. Debido a que este no es el caso aquí, cada espina no hará multipath; en su lugar, escogerán solo una de las dos rutas.

En el segundo escenario de despliegue, cuando servicios virtuales son desplegados por servidores, múltiples servidores anunciarán alcanzabilidad a la misma dirección IP virtual de servicio. Debido a que los servidores están conectados a diferentes hojas para asegurar confiabilidad y escalabilidad, las espinas nuevamente recibirán una ruta de múltiples ASNs diferentes, para los cuales las longitudes AS_PATH son idénticas, pero los ASNs específicos dentro de la ruta misma no lo son.

Hay múltiples maneras de abordar este problema, pero la más simple es configurar un control que modifica el algoritmo de mejor ruta. El control se denomina `bestpath as-path multipath-relax` en FRR y en otras pilas de enrutamiento. Lo que hace es simple: cuando las longitudes AS_PATH son las mismas en anuncios de dos fuentes diferentes, el algoritmo de mejor ruta omite verificar la coincidencia exacta de los ASNs, y procede a coincidir en el siguiente criterio.

### Arreglando el Tiempo de Convergencia de BGP

Hay cuatro temporizadores que típicamente gobiernan qué tan rápido BGP converge cuando ocurre una falla o cuando se está recuperando de una falla (como un enlace volviéndose disponible nuevamente). Entender estos temporizadores es importante porque afectan la velocidad con la cual la información se propaga a través de la red, y ajustarlos permite a un operador lograr velocidades de convergencia con BGP que coincidan con otros protocolos de enrutamiento internos como OSPF.

#### Intervalo de anuncio

Cuando se trabaja en enrutamiento de tráfico en Internet, la estabilidad es mucho más importante que el cambio rápido. En el centro de datos, lo opuesto es cierto. El temporizador BGP primario responsable de asegurar que se hagan actualizaciones es el intervalo de anuncio. BGP espera la duración configurada para el intervalo de anuncio entre enviar actualizaciones sucesivas a un par. Por defecto, esto es 30 segundos. En el centro de datos, este valor debe establecerse en 0. Este solo cambio puede traer el tiempo de convergencia de eBGP al de otros protocolos IGP como OSPF.

#### Temporizadores Keepalive y Hold

Un hablante BGP envía un mensaje Keepalive cada período configurado en cada sesión establecida. Si el par remoto no recibe un mensaje Keepalive por una duración que es igual a un valor llamado temporizador Hold—usualmente tres veces el tiempo Keepalive—declara el par muerto y termina la sesión de emparejamiento. Por defecto el tiempo Keepalive es 60 segundos. Esto significa que toma tres minutos detectar que un par está caído. Por defecto, para sesiones eBGP para las cuales el par está a un salto de enrutamiento único, una sesión se resetea inmediatamente en falla de enlace. Lo que hacen los temporizadores Keepalive y Hold es atrapar cualquier error de software por el cual el enlace está arriba pero se ha vuelto unidireccional debido a un error, como en cableado. Algunos operadores habilitan un protocolo llamado BFD para detectar errores debido a problemas de cable en menos de un segundo, o a lo mucho un segundo. Sin embargo, para atrapar errores en el proceso BGP mismo, necesitas ajustar los temporizadores Keepalive y Hold. Dentro del centro de datos, tres minutos es una eternidad. Los valores más comunes configurados dentro del centro de datos son tres segundos para Keepalive y nueve segundos para el temporizador hold.

#### Temporizador Connect

Este es el menos crítico de los cuatro temporizadores. Cuando BGP intenta conectar con un par pero falla debido a varias razones, espera por un cierto período de tiempo antes de intentar conectar nuevamente. Este período por defecto es 60 segundos. En otras palabras, si BGP es incapaz de establecer una sesión con su par, espera por un minuto antes de intentar establecer una sesión nuevamente. Esto puede retrasar el reestablecimiento de sesión cuando un enlace se recupera de una falla o un nodo se enciende. Dentro del centro de datos, el valor de este temporizador se establece usualmente en 10 segundos.

## Resumen

Este fue un recorrido vertiginoso de BGP y su adaptación para uso dentro del centro de datos. Ten en mente que mucha de la complejidad de BGP como se usa en redes de proveedores de servicios es irrelevante cuando se usa dentro del centro de datos. BGP en el centro de datos es una bestia mucho más simple y rápida que su configuración de proveedor de servicios. Los fundamentos del protocolo en cualquier caso de uso son los mismos, sin embargo. Armados con este conocimiento, ahora podemos emprender el estudio de la mecánica del despliegue de BGP en el centro de datos.