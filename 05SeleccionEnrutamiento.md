# CAPÍTULO 5.
# Elección de Protocolos de Enrutamiento

*Un nombre indica lo que buscamos. Una dirección indica dónde está. Una ruta indica cómo llegamos allí.*
—John F. Schoch

## Introducción

El enrutamiento unicast es una tecnología habilitadora fundamental para el centro de datos nativo de la nube. Y aunque el enrutamiento unicast es tan antiguo como Internet, su aplicación en el centro de datos ha llevado a cierta perplejidad. Parte de esta perplejidad condujo a mejoras y cambios en los protocolos de enrutamiento para adaptarlos a los centros de datos. Pero algunas de las reexaminaciones de las prácticas antiguas resultaron en pronunciamientos erróneos. Estos errores están basados ya sea en una aplicación excesivamente estricta de la teoría a la topología Clos (diciendo, por ejemplo, que los protocolos de estado de enlace son demasiado "charlatanes") o en conceptos erróneos populares (por ejemplo, que BGP es demasiado lento).

Otra barrera para el enrutamiento adecuado dentro del centro de datos es que, para muchos operadores de red criados en la construcción de redes puenteadas, el enrutamiento parece un arte arcano. Por lo tanto, este capítulo es un intento de limpiar las telarañas en el camino hacia una mejor comprensión del enrutamiento y los protocolos de enrutamiento, específicamente con su aplicación a la topología Clos. Con el auge de tecnologías como Kubernetes, incluso los ingenieros que no son de redes tienen que echar un vistazo al enrutamiento; Kube-router y Calico requieren una comprensión del enrutamiento y los protocolos de enrutamiento.

Este capítulo debería ayudarte a responder preguntas como las siguientes:
- ¿Cómo funciona el enrutamiento?
- ¿Cuáles son los tipos de protocolos de enrutamiento?
- ¿Cuál es la adecuación de los protocolos de enrutamiento a las topologías Clos?
- ¿Qué son las interfaces no numeradas y por qué importan?
- ¿Cómo puedo determinar el protocolo de enrutamiento que mejor se adapta a mis necesidades?

Las personas cómodas con su conocimiento del enrutamiento y las tablas de enrutamiento pueden omitir la siguiente sección. En el resto de este capítulo, uso "enrutamiento" como abreviatura de "enrutamiento unicast". El enrutamiento multicast aparece en un capítulo separado. Este capítulo también evita profundizar en los detalles específicos de los protocolos de enrutamiento BGP u OSPF. Tenemos capítulos separados para abordar esos detalles específicos.

## Descripción General del Enrutamiento

En los términos más simples, el **enrutamiento** es el proceso de usar la dirección IP de destino de un paquete para reenviar el paquete desde su origen hasta su destino. Un dispositivo que reenvía un paquete utilizando enrutamiento se llama **router** o **enrutador**.

El enrutamiento IP requiere que cada router tome decisiones de reenvío de paquetes independientemente de los otros routers. Por lo tanto, un router IP está interesado únicamente en encontrar el siguiente salto en el camino hacia el destino final de un paquete. Se puede decir que el enrutamiento IP es un poco miope de esta manera. Pero esta miopía es una fortaleza porque permite que IP enrute fácilmente alrededor de las fallas. Una cita popular atribuida a John Gilmore, uno de los fundadores de la Electronic Frontier Foundation, es: "La Red interpreta la censura como daño y enruta alrededor de ella". Cuando dice "La Red", realmente está hablando del enrutamiento IP. A menos que el router esté en la misma subred que el destino de un paquete, el siguiente salto será otro router, que repite el proceso de enrutamiento, hasta que se alcance el destino.

Un router encuentra el siguiente salto para un paquete buscando la dirección IP de destino del paquete en una tabla de búsqueda llamada **tabla de enrutamiento**. El router luego reenvía el paquete a través de la interfaz de red devuelta por esta búsqueda.

Para expandir esta descripción un poco más, el enrutamiento consiste en los siguientes pasos:

1. **Buscar** la dirección IP de destino del paquete en la tabla de enrutamiento para obtener una lista de entradas de siguiente salto.
2. **Seleccionar** un siguiente salto de esta lista.
3. **Determinar** la dirección MAC de este siguiente salto.
4. **Actualizar** los encabezados del paquete y la trama, una tarea que incluye reescribir la dirección MAC de destino y el TTL en el encabezado IP.
5. **Reenviar** el paquete a través de la interfaz de red especificada por el siguiente salto seleccionado.

### IPv6
IPv4 e IPv6 coexisten hoy, siendo IPv4 más popular. Estas versiones manejan el enrutamiento de maneras similares. Por lo tanto, usamos IPv4 para los ejemplos en este capítulo con el entendimiento de que problemas similares se aplican a IPv6.

## Cómo Funcionan las Búsquedas en la Tabla de Enrutamiento

Brevemente, una tabla de enrutamiento contiene entradas cuya clave es el **prefijo de dirección IP** y cuyo resultado es una lista de **siguientes saltos**.

Una tabla de enrutamiento no contiene una entrada para cada dirección IP posible que sea alcanzable en la red. En su lugar, las direcciones se agrupan en **subredes**, donde una subred es un grupo de direcciones que comparten el mismo número de bits más a la izquierda. El número de bits compartidos se denota por una **longitud de máscara** (un modelo alternativo pero más antiguo es denotar los bits compartidos con una máscara de red). Un **prefijo de dirección IP** se define como el inicio de los bits compartidos junto con la longitud de la máscara. Por ejemplo, el prefijo de dirección 1.1.1.0/24 (cada número antes de un . son 8 bits, y así con tres números tenemos 24 bits) incluye cada dirección IP desde 1.1.1.0 hasta 1.1.1.255 porque los 24 bits superiores, 1.1.1, son compartidos a través de todas esas direcciones.

![alt text]({29BDE31A-4E93-4F65-87D3-9D196EB2879A}.png)
**Figura 5-1** ilustra estos conceptos. En la figura, cada primera línea expande la dirección o prefijo de dirección a la izquierda en los cuatro octetos asociados de 8 bits, para un total de 32 bits. La primera línea expande 1.1.1.0/24, mostrando que cada uno de los primeros tres octetos contiene 1 en binario, mientras que el último octeto se muestra lleno de asteriscos (*), significando que el bit puede ser 0 o 1. Así, las direcciones 1.1.1.1 y 1.1.1.16 serán coincidentes con el prefijo 1.1.1.0/24. Pero la dirección 1.1.2.1 no será coincidente con este prefijo, porque los 24 bits superiores de 1.1.2.1 difieren de los 24 bits superiores de la entrada del prefijo.

[Aquí se incluiría la Figura 5-1: Ilustrando el prefijo de dirección IP y la coincidencia]

¿Por qué es esto interesante? Un prefijo de dirección nos permite agregar un montón de direcciones en una sola entrada. Considera un router con dos enlaces que pueden alcanzar un bloque de aproximadamente doscientas direcciones. Podría ser capaz de alcanzar el primer conjunto de estas direcciones, comenzando desde 1.1.1.1, a través del enlace 1, mientras que alcanza el segundo conjunto de estas direcciones, comenzando desde 1.1.1.129, a través del enlace 2. La tabla de enrutamiento en este router necesita solo dos entradas—una para 1.1.1.0/25, y la otra para 1.1.1.128/25—en lugar de doscientas entradas de tabla de enrutamiento.

En un escenario diferente, asumamos que solo dos direcciones en el bloque de direcciones, digamos 1.1.1.31 y 1.1.1.67, viven en el enlace 1, mientras que el resto vive en el enlace 2. Ahora necesito tres entradas de tabla de enrutamiento, una cada una asociando 1.1.1.31/32 y 1.1.1.67/32 con el enlace 1, y una entrada para 1.1.1.0/24 que asocia el resto de las direcciones con el enlace 2. Esto sigue siendo un ahorro significativo sobre listar cada una de las doscientas direcciones.

Por lo tanto, dada una tabla de búsqueda que contiene estos tres prefijos de dirección, una búsqueda de tabla de enrutamiento para 1.1.1.31 necesita devolver el enlace 1, y una búsqueda de tabla de enrutamiento para 1.1.1.2 necesita devolver el enlace 2. Esto se hace seleccionando una entrada con la longitud de prefijo más larga de un conjunto dado de prefijos coincidentes. Para 1.1.1.31, la entrada con el prefijo coincidente más largo es 1.1.1.31/32, mientras que para la dirección 1.1.1.2, la entrada con el prefijo coincidente más largo es 1.1.1.0/24. Por lo tanto, este algoritmo de coincidencia se llama **coincidencia de prefijo más largo** (LPM, por sus siglas en inglés).

Esta habilidad de representar múltiples direcciones IP con una sola entrada en la tabla de enrutamiento permite que las redes IP escalen. Porque una dirección IPv4 es de 32 bits, puede haber casi cuatro mil millones de direcciones IPv4. Construir una tabla de enrutamiento tan grande sería imposiblemente costoso e ineficiente. Una dirección IPv6 es de 128 bits, lo que representa un espacio de direcciones total alucinante de 340,282,366,920,938,463,463,374,607,431,768,211,456.

Una entrada de tabla de enrutamiento tiene una lista de uno o más siguientes saltos. Cada siguiente salto en la lista contiene la interfaz de salida, y opcionalmente la dirección IP del router del siguiente salto. Cuando el siguiente salto es otro router, la entrada del siguiente salto contiene la dirección IP del router del siguiente salto. Cuando un paquete llega a un router que tiene una interfaz con la dirección de destino misma o con una dirección IP en la misma subred que la dirección de destino, el enrutamiento se termina exitosamente. En este caso, el router busca en la tabla de vecinos IP (también llamada tabla ARP/ND), usando la dirección de destino y la interfaz de salida para determinar la dirección MAC del nodo de destino. Finalmente, reenvía el paquete a ese nodo. Este último paso de entregar el paquete a un nodo con una dirección MAC de destino dada puede involucrar atravesar una red puenteada.

Si no hay entrada en la tabla ARP/ND, la pila de red usa el Protocolo de Resolución de Direcciones (ARP) para direcciones IPv4, o el Protocolo de Descubrimiento de Vecinos (NDP) para direcciones IPv6, para determinar la dirección MAC asociada con la dirección IP.

Además de una terminación exitosa, el enrutamiento también termina en caso de los siguientes dos fallos:
- No hay ruta disponible para seguir.
- El paquete no puede ser reenviado debido a un error.

En tales casos, el paquete se descarta y un mensaje de error a menudo se devuelve al origen del paquete. Estos mensajes de error son lo que se llama el Protocolo de Mensajes de Control de Internet (ICMP).

## Cómo se Eligen las Rutas

Considera la red simple mostrada en la **Figura 5-2**.
![alt text]({8C1C6CFE-8C99-449D-A746-5E6B0372C586}.png)

En la figura, los routers se muestran con un solo enlace al rack de servidores. En realidad, hay enlaces físicos separados desde R1 y R4 a cada servidor en un rack. El enlace único es un enlace lógico que representa la subred de la que todos los servidores son parte. R1 tiene una dirección de 10.1.1.1/24 en la subred 10.1.1.0/24, una dirección de 10.1.2.1/24 en la subred 10.1.2.0/24, y así sucesivamente.

Decimos que las redes 10.1.1.0/24 y 10.1.2.0/24 están conectadas al router R1, y las redes 10.4.1.0/24 y 10.4.2.0/24 están conectadas al router R4. Los servidores individuales en la red 10.1.1.0/24 obtienen direcciones como 10.1.1.2/24, 10.1.1.3/24, y así sucesivamente. Lo mismo se aplica a los servidores conectados a la red 10.4.2.0/24, donde los servidores obtienen las direcciones 10.4.2.2/24, 10.4.2.3/24, y así sucesivamente. Entonces, cuando el servidor 10.1.1.2 envía un paquete a 10.4.2.20, la ruta de enrutamiento es de R1 a R4.

Si un prefijo tiene múltiples siguientes saltos, la búsqueda de enrutamiento selecciona uno. Típicamente, el router selecciona el mismo siguiente salto para todos los paquetes pertenecientes a un flujo, para evitar reordenar paquetes dentro de un flujo. Como se define en "Flujos y Congestión", un flujo es un conjunto de paquetes que comparten las mismas cinco características: dirección IP de origen, dirección IP de destino, protocolo de Capa 4 (L4), puerto de origen y puerto de destino.

Cada entrada de tabla de enrutamiento también puede tener atributos adicionales. Los atributos asociados con cada entrada incluyen información como qué entidad creó esta entrada.

## Tipos de Entradas de Tabla de Enrutamiento

Una tabla de enrutamiento contiene tres tipos de entradas:

### Rutas Conectadas
Estas son rutas asociadas con las direcciones asociadas con las interfaces de un dispositivo. La pila de red (el kernel de Linux o la pila del proveedor) agrega estas entradas automáticamente cuando ocurre la asignación de direcciones. Por ejemplo, cuando agregas una dirección IP 10.1.1.1/24 a una interfaz en el kernel de Linux, el kernel agrega la ruta a 10.1.1.0/24 (la subred) a la tabla de enrutamiento automáticamente. Así, cuando un paquete se dirige al par en el otro lado del enlace, el kernel sabe cómo reenviar el paquete correctamente. Las rutas conectadas permiten comunicarse con pares directamente conectados sin requerir un protocolo de enrutamiento.

### Rutas Estáticas
Las rutas estáticas son rutas agregadas manualmente, por un administrador. Por ejemplo, en redes muy pequeñas, el administrador de red podría configurar la ruta predeterminada apuntando hacia la interfaz conectada a la red del proveedor de servicios porque no hay protocolo de enrutamiento configurado entre el proveedor de servicios y la empresa. Las rutas estáticas siempre son obedecidas y toman precedencia sobre las rutas que se llenan a través de un protocolo de enrutamiento. Una ruta estática se marca como inutilizable cuando no tiene interfaz de siguiente salto operacional (es decir, el enlace está caído).

### Rutas Dinámicas
Estas son rutas que son llenadas por un protocolo de enrutamiento después de que calcula la ruta más corta a varios destinos que aprende comunicándose con sus pares. Estas típicamente forman la mayor parte de las entradas en una tabla de enrutamiento. En servidores, el Protocolo de Configuración Dinámica de Host (DHCP) automáticamente agrega una ruta predeterminada apuntando al gateway que aprende a través de la comunicación con un servidor DHCP. Este es un ejemplo de una entrada de enrutamiento dinámico siendo agregada por algo distinto a un protocolo de enrutamiento.

La discusión en este capítulo es toda sobre rutas llenadas a través de un protocolo de enrutamiento. Pero antes de llegar allí, consideremos cómo una pila de enrutamiento resuelve conflictos entre estos tres tipos de entradas.

## RIB y FIB

¿Puede un router ejecutar múltiples protocolos? ¿Qué sucede si un router recibe información de un router remoto sobre un prefijo que también es una ruta conectada? ¿O si un operador de red accidentalmente agrega una ruta estática que anula una ruta conectada?

Estas preguntas son algunas de los muchos conflictos que surgen porque múltiples entidades (protocolos de enrutamiento, la pila de red, el operador) proporcionan la misma información o información conflictiva. Para resolver tales preguntas, las implementaciones de enrutamiento dividen la tabla de enrutamiento en dos partes. La primera está asociada con el software del plano de control y se llama **Base de Información de Enrutamiento** (RIB, por sus siglas en inglés). La otra se usa en la ruta de datos durante el reenvío de paquetes y se llama **Base de Información de Reenvío** (FIB, por sus siglas en inglés). En este libro, cuando decimos "tabla de enrutamiento", nos referimos al FIB.

El RIB contiene todas las diferentes piezas de información aprendidas a través de todas las diferentes maneras (conectadas, estáticas y protocolos de enrutamiento). Un componente de software llamado **administrador RIB** selecciona los prefijos a ser enviados al FIB de todos estos diferentes métodos. A cada protocolo de enrutamiento se le asigna un número único llamado **distancia**. En caso de que múltiples protocolos proporcionen el mismo prefijo, el administrador RIB elige el prefijo del protocolo con la distancia más baja. Las rutas conectadas tienen la distancia más baja. Las rutas estáticas tienen una distancia más baja que la de las rutas obtenidas a través de un protocolo de enrutamiento. El administrador RIB luego empuja la entrada ganadora al FIB usado durante el reenvío de paquetes. La diferencia entre RIB y FIB se ilustra en la **Figura 5-3**.

![alt text]({64FF35DF-9D14-4355-9099-BB21148A52FD}.png)

### Visualización de la Tabla de Enrutamiento de Linux

Si vienes de un entorno que usa una pila de proveedor tradicional, estás acostumbrado a la visualización de la tabla de enrutamiento que se ve así (tomado de una caja Arista):

```
eos#show ip ro
VRF: default
Codes: C - connected, S - static, K - kernel,
O - OSPF, IA - OSPF inter area, E1 - OSPF external type 1,
E2 - OSPF external type 2, N1 - OSPF NSSA external type 1,
N2 - OSPF NSSA external type2, B I - iBGP, B E - eBGP,
R - RIP, I L1 - IS-IS level 1, I L2 - IS-IS level 2,
O3 - OSPFv3, A B - BGP Aggregate, A O - OSPF Summary,
NG - Nexthop Group Static Route, V - VXLAN Control Service,
DH - Dhcp client installed default route

Gateway of last resort:
S0.0.0.0/0 [1/0] via 192.168.121.1, Management1
C10.10.0.0/24 is directly connected, Vlan10
O10.20.0.0/24 [110/20] via 10.127.0.0, Ethernet1
via 10.127.0.2, Ethernet2
C10.127.0.0/31 is directly connected, Ethernet1
C10.127.0.2/31 is directly connected, Ethernet2
C10.254.0.1/32 is directly connected, Loopback0
O10.254.0.2/32 [110/10] via 10.127.0.0, Ethernet1
via 10.127.0.2, Ethernet2
C192.168.121.0/24 is directly connected, Management1
```

La salida del kernel de Linux en el router par a este router (tomado de un router ejecutando Cumulus) se ve así:

```
vagrant@vx:~$ ip route show
default via 192.168.121.1 dev eth0
10.10.0.0/24 proto ospf metric 20
nexthop via 10.127.0.1 dev swp1 weight 1
nexthop via 10.127.0.3 dev swp2 weight 1
10.20.0.0/24 dev vlan20 proto kernel scope link src 10.20.0.1
10.127.0.0/31 dev swp1 proto kernel scope link src 10.127.0.0
10.127.0.2/31 dev swp2 proto kernel scope link src 10.127.0.2
10.254.0.1 proto ospf metric 20
nexthop via 10.127.0.1 dev swp1 weight 1
nexthop via 10.127.0.3 dev swp2 weight 1
192.168.121.0/24 dev eth0 proto kernel scope link src 192.168.121.44
```

La salida de `ip route show` en Linux es la salida del FIB del kernel, no del RIB. Como consecuencia, la información mantenida por el RIB, como la distancia, no se muestra en la salida. Un par de términos no familiares, que denotan controles específicos de la implementación de Linux, vale la pena describir:

**métrica**: Un número usado internamente por el kernel de Linux cuando hay múltiples rutas con la misma distancia. El kernel siempre elige entradas con la métrica más baja. Esto puede usarse, por ejemplo, para implementar algo avanzado como reruteo rápido IP, donde las rutas de respaldo se precargan con una métrica más alta, y así se usa solo cuando la entrada de ruta principal se vuelve inválida.

**peso**: Usado cuando hay múltiples siguientes saltos, para identificar la proporción de distribución de tráfico a través de los siguientes saltos. Por ejemplo, considera una ruta con dos siguientes saltos, uno con un peso de 2 y el otro con un peso de 1. El kernel envía dos tercios de los flujos de paquetes sobre el siguiente salto con un peso de 2 y un tercio de ellos sobre el siguiente salto con un peso de 1. Típicamente, todos los siguientes saltos tienen el mismo peso, y los flujos se distribuyen igualmente a través de todos los siguientes saltos.

Para ver la distancia en el RIB, los operadores tienen que examinar la tabla de enrutamiento desde la perspectiva de una pila de protocolo de enrutamiento, como Free Range Routing (FRR). La visualización en ese caso se ve más como la visualización de una pila de proveedor tradicional:

```
vx# show ip route
Codes: K - kernel route, C - connected, S - static, R - RIP,
O - OSPF, I - IS-IS, B - BGP, E - EIGRP, N - NHRP,
T - Table, v - VNC, V - VNC-Direct, A - Babel, D - SHARP,
F - PBR,
> - selected route, * - FIB route

K>* 0.0.0.0/0 [0/0] via 192.168.121.1, eth0, 00:37:56
O>* 10.10.0.0/24 [110/110] via 10.127.0.1, swp1, 00:36:20
*via 10.127.0.3, swp2, 00:36:20
O 10.20.0.0/24 [110/10] is directly connected, vlan20, 00:36:38
C>* 10.20.0.0/24 is directly connected, vlan20, 00:36:38
O 10.127.0.0/31 [110/100] is directly connected, swp1, 00:37:55
C>* 10.127.0.0/31 is directly connected, swp1, 00:37:56
O 10.127.0.2/31 [110/100] is directly connected, swp2, 00:37:54
C>* 10.127.0.2/31 is directly connected, swp2, 00:37:56
O>* 10.254.0.1/32 [110/110] via 10.127.0.1, swp1, 00:37:47
*via 10.127.0.3, swp2, 00:37:47
O 10.254.0.2/32 [110/0] is directly connected, lo, 00:37:55
C>* 10.254.0.2/32 is directly connected, lo, 00:37:56
C>* 192.168.121.0/24 is directly connected, eth0, 00:37:56
```

La acción del RIB es claramente visible en esta salida. La ruta a 10.127.0.0/31 se anuncia en dos líneas separadas: una comenzando con O para mostrar que OSPF la anuncia, y una comenzando con C para mostrar que está directamente conectada. La ruta conectada gana sobre la ruta anunciada por OSPF, como se ve por el asterisco (*) antes de la ruta directamente conectada. OSPF tiene una distancia de 110, por defecto.

## Descripción General de los Protocolos de Enrutamiento

Un protocolo de enrutamiento comunica información de alcanzabilidad de rutas a sus pares para permitir la construcción automática de una topología de reenvío consistente a través de todos los routers en la red. Hay muchas maneras de definir un protocolo de enrutamiento. Todos transmiten la misma esencia básica.

Un protocolo de enrutamiento realiza las siguientes tareas principales:

1. **Rastrea el estado local** (enlaces, direcciones, y tal)
2. **Intercambia información** sobre alcanzabilidad a destinos
3. **Calcula rutas más cortas** a los destinos que los routers aprenden comunicándose con sus pares
4. **Programa la tabla de enrutamiento** con los siguientes saltos para estos destinos

Hay muchas maneras de lograr estas tareas. Por ejemplo, un protocolo podría centralizar el cálculo de rutas (tarea 3), mientras que otro deja que cada router haga el cálculo de rutas autónomamente. El modelo anterior lleva hacia OpenFlow y un plano de control centralizado. El último es cómo funciona Internet y es el modelo clásico de enrutamiento IP. Nos enfocamos en el modelo clásico de protocolo de enrutamiento distribuido IP. Sin embargo, incluso este modelo clásico viene con muchos enfoques para resolver el rompecabezas del enrutamiento de un paquete. Consideramos los dos enfoques principales y sus diferencias en las siguientes secciones.

## Protocolos de Vector Distancia versus Protocolos de Estado de Enlace

Hay dos enfoques principales para diseñar un protocolo de enrutamiento en el molde clásico: **protocolos de vector distancia** y **protocolos de estado de enlace**.

El Protocolo de Información de Enrutamiento (RIP), el Protocolo de Enrutamiento de Gateway Interior Mejorado (EIGRP), y BGP son ejemplos de protocolos de vector distancia. La única opción práctica para un protocolo de vector distancia en el centro de datos es BGP. OSPF e IS-IS son ejemplos de protocolos de estado de enlace. Veamos las diferencias más básicas entre los enfoques.

La diferencia principal entre estos dos tipos de protocolos de enrutamiento es cómo eligen transmitir información de rutas. Un protocolo de vector distancia lleva la distancia a cada red de destino. Un protocolo de estado de enlace, por otro lado, lleva información sobre la conectividad de un router a sus vecinos. Desmembremos el significado en estas palabras un poco más.

Considera la **Figura 5-2** de nuevo. El objetivo final de cualquier enfoque es que todos los routers R1 a R4 sepan cómo alcanzar las redes de destino 10.1.1.0/24, 10.1.2.0/24, 10.4.1.0/24, y 10.4.2.0/24. Enfoquémonos solo en la propagación de rutas desde R1 hacia R4. Esto enfoca la discusión en la distribución de las redes 10.1.1.0/24 y 10.1.2.0/24. Al ignorar la propagación de la red 10.4.x.x, simplificamos la discusión.

En cualquier enfoque, los routers primero se configuran para indicar con quién pueden comunicarse. A R1 se le dice que puede hablar con R2 y R3, a R2 se le dice que puede hablar con R1 y R4, y así sucesivamente. Los routers necesitan primero establecer que pueden hablar entre ellos antes de que puedan intercambiar anuncios de rutas. Los routers también deben configurarse para indicar qué información pueden originar.

### Vector Distancia Diseccionado

Un protocolo de vector distancia anuncia las rutas de R1 a través de la secuencia simplificada mostrada en la **Figura 5-4**.

![alt text]({3133ECE1-EB31-4C8D-AAF8-600AA31D1EAC}.png)

1. R1 anuncia a R2 y R3 que puede alcanzar las dos redes con una distancia de 1. Hace esto porque ha sido configurado para saber que sus pares de enrutamiento son R2 y R3. También ha sido configurado para obtener la información de subred sobre estas dos redes de las interfaces enrutadas lógicas. Si un router no está explícitamente configurado para anunciar una subred o dirección localmente conectada, el router no la anunciará.

2. R2 recibe esta información. No tiene otra información sobre cómo alcanzar esas dos redes. Entonces, acepta el anuncio de R1 como la mejor ruta para alcanzar las dos redes. Ahora, desde la perspectiva de R2, la manera de alcanzar cualquiera de las redes es a través del enlace P1 que lleva a R1. R2 ahora anuncia esta información al otro router con el que está configurado para comunicarse, R4. Pero en su anuncio, incrementa el valor de la distancia a 2. En otras palabras, cada salto incrementa la distancia por un costo antes de anunciar la información a los otros routers. R3, mientras tanto, hace lo mismo que R2.

3. Asumamos que R4 recibe el anuncio de R2 antes que el de R3. Porque R4 no ha aprendido ninguna otra manera de alcanzar las dos redes, calcula que R2 es la mejor ruta para alcanzar las dos redes. Los únicos routers con los que R4 ha sido configurado para hablar son R2 y R3. Porque R4 aprendió la distancia a las dos redes a través de R2, el único router que queda para anunciárselo es R3. Y así R4 anuncia a R3 que puede alcanzar las dos redes con una distancia de 3. R3 recibe el anuncio de R4. Sin embargo, ya ha calculado que conoce las dos redes que R4 está anunciando, y que son alcanzables con una distancia de 1. Porque una distancia de 3 es más alta, no cambia la información de que la mejor manera de alcanzar las dos redes es a través de R1. Por lo tanto, no tiene nada nuevo que anunciar a su único otro router conectado, R1. Recuerda que R3 ya anunció que puede alcanzar las dos redes con un costo de 2 a R4, después de que recibió el anuncio de R1.

Cuando R4 recibe el anuncio de R3 enviado en el paso 2, calcula que las dos redes son nuevamente alcanzables con un costo de 2, igual que a través de R2. R4 ahora actualiza su información para decir que puede alcanzar las dos redes a través de R2 y R3. Porque la distancia a las subredes 10.1.1.0/24 y 10.1.2.0/24 no cambió al recibir el anuncio de R3, R4 no tiene nada más que anunciar a R2.

Al final de este intercambio de paquetes, todos los routers saben cómo alcanzar las dos redes eficientemente, y hemos terminado. Un detalle menor es que R4 y R1 cada uno necesita elegir una "mejor ruta" para alcanzarse mutuamente. Por ejemplo, aunque tanto R2 como R3 están equidistantes de R1, R4 debe seleccionar uno como la mejor ruta, y el otro como una ruta de costo igual a la mejor ruta (esta parte varía entre protocolos de vector distancia, pero se hace de esta manera en BGP).

### Estado de Enlace Diseccionado

El intercambio de paquetes de protocolo de estado de enlace es más complicado que el mostrado para vector distancia.

1. Como se muestra en la **Figura 5-5(a)**, todos los routers inicialmente intercambian su propia información de estado de enlace con sus pares. Esto es diferente de cómo se comportan los protocolos de vector distancia. Después de establecer la sesión de emparejamiento, si no hay rutas que anunciar, un router ejecutando un protocolo de vector distancia no envía más tráfico a sus pares. En contraste, con un protocolo de estado de enlace, después del establecimiento de sesión, cada router anuncia su información de estado de enlace a sus pares. Incluso aquellos routers con solo enlaces a otros routers, como R2 y R3, intercambian esta información de enlace con sus pares. R2, por ejemplo, anuncia a R1 que tiene dos enlaces, uno a R1 y el otro a R4. R1 y R4, por supuesto, anuncian su alcanzabilidad a sus subredes localmente conectadas también, excepto que las anuncian a través de enlaces localmente conectados a esas subredes (hay otras maneras como a través de redistribuir, pero las ignoraremos por ahora). Usamos colores (o sombras en escala de grises) para identificar los Anuncios de Estado de Enlace (LSAs) de los varios routers como siendo diferentes.

![alt text]({C9121E97-FEF9-4AEB-8C94-A835E81788DE}.png)

2. A diferencia de un protocolo de vector distancia, cuando un router recibe un LSA de un router par, inunda el paquete a todos sus otros pares sin modificarlo, si no tiene conocimiento del LSA o la información recibida en este LSA es más nueva que la que tiene actualmente. Las reglas de inundación pueden ser complicadas dependiendo del protocolo de estado de enlace específico, pero el comportamiento básico de inundar sin modificar es el mismo a través de todos ellos. El único cambio al LSA es que cada router incrementa la edad del campo LSA antes de inundar. La inundación, por supuesto, no envía el paquete por el puerto por el que entró. Esta inundación del LSA de R1 por los otros routers se muestra en la **Figura 5-5(b)**. Los números indican el orden en el que se envían los paquetes. R4 inunda el LSA de R2 a R3, asumiendo que recibió el LSA de R2 antes de que recibiera el de R3. R4 ignora el LSA de R1 recibido de R3 porque es idéntico al LSA de R1 recibido de R2. Similarmente, R3 descarta el envío de R4 del LSA de R1 ya que es idéntico al recibido de R1 mismo.

3. Cuando este proceso está completo, todos los cuatro routers contienen copias idénticas del LSA de cada otro router.

4. Después de que un router recibe un LSA, independientemente de su propagación de ese LSA, dispara una recomputación de ruta. Esta computación de ruta involucra calcular la ruta más corta a cada otro router. Asumamos que, como en el ejemplo de vector distancia, R4 recibe la información a través de R2 antes de que reciba la información a través de R3. R4 calcula primero que puede alcanzar R1 a través de R2. Porque R1 ha anunciado que está conectado a las dos subredes, R4 también calcula que la ruta más corta a esas subredes es a través de esta ruta que calculó a R1. Cuando recibe el LSA de R3, actualiza esta información para establecer que puede alcanzar R1 y sus subredes conectadas a través de tanto R2 como R3.

### Resumiendo Vector Distancia versus Intercambio de Rutas de Estado de Enlace

Así, podemos resumir la diferencia entre protocolos de vector distancia y estado de enlace como sigue. En protocolos de vector distancia, un router le dice a sus vecinos solo su costo de alcanzabilidad a cada subred de destino, no de cómo aprendió esta información. En protocolos de estado de enlace, un router le dice a sus vecinos solo sobre a quién está conectado; cada router trabaja la alcanzabilidad a una subred de destino de esta información de estado de enlace. Comúnmente se dice que en un protocolo de vector distancia, un router chismea sobre todos en la red con sus vecinos, mientras que en un protocolo de estado de enlace cada router en la red chismea sobre sus vecinos con todos los demás.

Por supuesto, las rutas resultantes elegidas por cada router son las mismas al final del proceso que cada protocolo emprende.

## Comparando Protocolos de Vector Distancia y Estado de Enlace

Ahora exploramos algunas características clave de ambos protocolos de vector distancia y estado de enlace. Examinamos algunas más de las diferencias en la siguiente sección con el contexto de su aplicación en una topología Clos. El libro *Interconnections* de Radia Perlman (Addison-Wesley), listado en la sección de referencias de este capítulo, proporciona información comparativa adicional.

### Escalamiento en Protocolos de Estado de Enlace y Vector Distancia

En protocolos de vector distancia, cada nodo lleva solo la información sobre la distancia de prefijos de sus vecinos. Esto es porque en protocolos de vector distancia, cada router le dice a su vecino solo sobre su vista del mundo. La información se consolida a medida que pasa de un router al siguiente.

En protocolos de estado de enlace, cada router lleva información sobre la vecindad de todos los routers en la red. Esto puede volverse bastante grande a medida que las redes se expanden. Además, mantener cada router actualizado sobre los cambios de vecindad de cada otro router aumenta el número de mensajes intercambiados por el protocolo de enrutamiento. Para limitar la cantidad de charla y la memoria consumida por redes grandes, los protocolos de estado de enlace rompen la red en una jerarquía. IS-IS usa el término intuitivo **nivel** para cada parte de la jerarquía, mientras que OSPF lo llama un **área**. Dentro de un nivel o área dado, todos los routers conocen la vecindad de unos y otros en toda la gloria requerida por estado de enlace. Pero un router en un área no conoce la información detallada de estado de enlace sobre otra área si no tiene una interfaz en esa área. En tales casos, el router solo conoce lo que un router de borde de área anuncia. En otras palabras, a través de áreas o niveles, los protocolos de estado de enlace se vuelven como protocolos de vector distancia. Pero a diferencia de los protocolos de vector distancia, los prefijos llevados a través de áreas siempre se etiquetan por separado de aquellos en la misma área.

OSPF soporta solo dos niveles de jerarquía: **área backbone** y **área no-backbone**. IS-IS soporta múltiples niveles, pero no había una descripción de cómo hacer que ese soporte funcionara hasta recientemente. Tony Li, uno de los autores del BGP y un arquitecto e ingeniero de red altamente considerado en Internet, recientemente introdujo un borrador para especificar este comportamiento.

¿Cuántos routers serían demasiados para un solo nivel? Dado el poder de los routers modernos de centro de datos, números en las centenas no se consideran preocupantes. Conozco despliegues donde al menos 384 nodos en un solo nivel no se consideran un problema. Aunque no conozco ningún despliegue más grande personalmente, he escuchado de la implementación IS-IS de FRR exitosamente probada con 1,000 nodos en un solo nivel, con routers ejecutando una CPU Intel moderna.

### Multipatheo en Protocolos de Vector Distancia y Estado de Enlace

Considera la topología en la **Figura 5-6**, en la que R1 a R7 son routers. Desde la perspectiva de R7, hay dos rutas para alcanzar 1.1.1.0/24, a través de R5 y a través de R6. R6, sin embargo, tiene dos rutas a 1.1.1.0/24, una a través de R3 y la otra a través de R4, mientras que R5 tiene una sola ruta, a través de R2. Un protocolo de enrutamiento de vector distancia considera solo la distancia a través de cada router conectado, no el número de rutas posibles. R6 puede multipath, pero esa es una decisión local a R6. Entonces R7 asume que tiene dos rutas de costo igual para alcanzar 1.1.1.0/24: una a través de R6 y la otra a través de R5. Envía la mitad del tráfico a 1.1.1.0/24 a través de R6 y la otra mitad a través de R5. Esto es una sobresuscripción grave de la ruta a través de R5, y una subsuscripción de la ruta a través de R6. En cuanto a R6, aunque trata tanto a R3 como a R4 como costo igual, aún marca solo uno de ellos como su mejor ruta para 1.1.1.0/24.

![alt text]({B1E057CC-17B2-4FF2-9329-61C078D5BC82}.png)

Con un protocolo de enrutamiento de estado de enlace, en su lugar, R7 tiene la información para saber que la ruta a través de R6 es más atractiva que la ruta a través de R5. Sin embargo, el algoritmo **shortest path first** (SPF) no toma esto en cuenta. R7 trata ambas rutas como siendo de costo igual y envía la misma cantidad de tráfico tanto a R5 como a R6 en lugar de un tercio a R5 y dos tercios a R6. Entonces la información sobre los estados de enlace para R5 y R6 no alteró los cálculos en R7. El resultado final es el mismo para tanto estado de enlace como vector distancia.

### No hay Noticias son Buenas Noticias

Considera otro escenario en el que el enlace entre R1 y R4 se cae en la **Figura 5-6**. Desde la perspectiva de R7, esta falla no tiene efecto en su alcanzabilidad a 1.1.1.0/24. Cuando un protocolo de vector distancia está en uso, R6 podría ni siquiera molestarse en actualizar a R7 sobre esta falla de enlace (a menos que R6 marcara la ruta a través de R4 como mejor ruta). En un protocolo de estado de enlace, R6 notifica a R7, y la actualización se propaga a todos los routers. De hecho, R4 también notifica a cada router sobre este cambio de enlace. R7 recomputa su ruta a 1.1.1.0/24 y no encuentra diferencia de su estado existente (aún es alcanzable a través de R5 y R6).

Entonces, mientras que el protocolo de vector distancia no requirió recálculo, el protocolo de estado de enlace en este caso forzó a R7 a gastar algo de tiempo recomputando rutas cuando no había necesidad de hacerlo. Cuando los protocolos de estado de enlace eran nuevos, esto se consideraba un gran problema debido a las CPUs de bajo poder que los routers usaban. Para mitigar este problema, se inventó el algoritmo **incremental shortest path first**. Este algoritmo ahora se usa en prácticamente cada implementación de la que estoy consciente.

### Retraso de Propagación en Protocolos de Estado de Enlace y Vector Distancia

La ruptura en el enlace entre R1 y R4 en la **Figura 5-6** también causa cambios a los estados de reenvío de los otros routers. Por ejemplo, R3 ya no tiene multipatheo a R4 (previamente podía alcanzar R4 a través de R1 y R6, pero ahora solo a través de R6). R1 debe encontrar su ruta a R3 (a través de R4), R2 ahora tiene multipatheo a R4 (R1-R3-R6-R4 y R5-R7-R6-R4), y así sucesivamente. ¿Qué tan eficientemente ocurren todos estos cambios entre los dos modelos, en términos de tiempo requerido para llegar al estado final, número de mensajes intercambiados, y así sucesivamente? El tiempo tomado para llegar al estado final y correcto se llama **convergencia**. Hay convergencia específica del nodo y una convergencia de toda la red.

En estado de enlace, porque la información de estado de enlace del router original se reenvía sin ninguna modificación, la información se propaga a todos los nodos rápidamente. Todos los routers pueden ejecutar su cálculo de ruta en paralelo porque todos tienen la información actualizada. En vector distancia, un router no puede reenviar ninguna actualización sin calcular la distancia primero, porque lo que un router anuncia es su distancia a un prefijo. Entonces, teóricamente, los protocolos de estado de enlace deberían converger más rápido que un protocolo de vector distancia. Los protocolos de vector distancia también podrían tener otros mecanismos, como ejecutar un temporizador de hold-down para evitar el problema de "contar hasta infinito". Todo esto da lugar a la reputación de los protocolos de vector distancia por convergencia lenta comparada con sus hermanos de estado de enlace. Esto no es cierto de BGP, especialmente en el centro de datos. Cubrimos esto un poco más tarde en este capítulo.

Además, esta propagación rápida de LSAs toma lugar solo dentro del mismo nivel. A través de niveles, la consolidación de LSAs por los routers de borde de área ralentiza las cosas.

### Soporte Multiprotocolo

Las redes necesitan reconocer múltiples protocolos de Capa 3 (L3), notablemente IPv4, IPv6, y MPLS. IPv6 es el heredero aparente de IPv4, y ha estado esperando en las alas para siempre (bueno, en realidad por 20 años, que en tiempo de Internet parece para siempre) para asumir el manto de IPv4 como el protocolo clave. MPLS es otra solución de enrutamiento que usa etiquetas de 20 bits para guiar un paquete a través de la red.

Las redes también manejan direcciones de Capa 2 (L2) o MAC. Encima de todo esto, una sola red puede tallarse en múltiples redes virtuales (algo que estudiamos en el Capítulo 6), y un protocolo de enrutamiento necesita saber cómo llevar las direcciones de estas redes virtuales sin mezclarlas. Cada una de estas variantes en la información llevada se conoce comúnmente como una **familia de direcciones de red**.

Los protocolos de enrutamiento que pueden transportar información de enrutamiento para múltiples familias de direcciones se llaman **protocolos de enrutamiento multiprotocolo**. Así, tanto BGP como IS-IS son suites de enrutamiento multiprotocolo. OSPF tuvo que someterse a una evolución a una actualización incompatible llamada OSPFv3 solo para soportar IPv6. OSPFv3 está tratando de ser una suite de enrutamiento multiprotocolo, pero solo soporta IPv4 e IPv6 en este punto, y no todas las implementaciones soportan anunciar prefijos IPv4 con OSPFv3. IS-IS es más versátil porque no solo anuncia IPv4 e IPv6, sino que también anuncia etiquetas MPLS. BGP soporta todos estos y más, incluyendo direcciones MAC, información de flujo, y direcciones multicast.

En resumen, tanto los protocolos de estado de enlace como de vector distancia pueden ser protocolos de enrutamiento multiprotocolo, pero BGP lidera en su rango de familias de direcciones soportadas.

## Interfaces No Numeradas

En la jerga de enrutamiento, una **interfaz numerada** es una con su propia dirección IP única. Consecuentemente, una **interfaz no numerada** es una sin su propia dirección IP única. Una interfaz no numerada toma prestada la dirección IP de otra interfaz operacional.

Tomar prestada una dirección IP, por supuesto, lleva a una dependencia que podría convertirse en un problema. Si una interfaz se cae, elimina cualquier dirección IP asociada. Por ejemplo, una falla de enlace causa que la interfaz se vuelva no operacional, renuncia a su dirección IP. Entonces las interfaces no numeradas comúnmente toman prestada la dirección IP de la interfaz loopback (la globalmente válida, no la del subnet solo para host 127.x.x.x), porque esa interfaz siempre está presente.

En redes, las interfaces numeradas proporcionan un mecanismo para mejor solucionar problemas de conectividad. En traceroute, si cada interfaz tiene una dirección IP única, esto aparece en la salida de traceroute. Esto permite a un operador de red saber qué enlace está atravesando el traceroute, durante la solución de problemas, por ejemplo. Este uso con traceroute, junto con soporte deficiente en implementaciones de proveedores, hizo de las interfaces no numeradas un hijo huérfano en las redes.

Las redes Clos cambian esta decisión significativamente. En topologías Clos, la mejor práctica es permitir solo un enlace único entre dos nodos en niveles adyacentes. Esto hace fácil identificar el enlace atravesado entre dos nodos adyacentes. Asignar una dirección IP separada por interfaz es redundante. Además, la mejor práctica dentro del centro de datos recomienda no anunciar direcciones de interfaz para reducir el vector de ataque para malware y reducir el tamaño del FIB. Las interfaces numeradas también complican la automatización de la configuración del router. Por estas razones, en el centro de datos, las interfaces no numeradas son una gran ganancia.

OSPF e IS-IS han soportado interfaces no numeradas desde el principio. Pocos proveedores lo soportan, especialmente para OSPF sobre Ethernet, pero existe. FRR, la popular suite de enrutamiento de código abierto, soporta interfaces no numeradas para OSPF e IS-IS.

BGP ejecuta encima del Protocolo de Control de Transmisión (TCP), mientras que los protocolos de estado de enlace usan una dirección multicast local de enlace para enviar sus mensajes. Esto significa que los protocolos de estado de enlace no necesitan conocer la dirección de su par, solo qué interfaz para enviar paquetes y recibir paquetes. BGP, por otro lado, al usar TCP, requiere que la pila de red determine qué interfaz comunicar. Esto lo hace teniendo la pila de red enrutar el paquete BGP a su par como cualquier otro paquete.

Tradicionalmente, BGP usa una ruta conectada o requiere otro protocolo de enrutamiento (como OSPF o IS-IS) para configurar el enrutamiento para alcanzar el par remoto. Tan extraño como puede sonar, esto tiene sentido en el caso de uso para el cual BGP fue originalmente derivado: en redes de proveedores de servicios. Pero en el centro de datos, cuando BGP se usa, es el único protocolo en uso—ningún otro protocolo como OSPF o IS-IS se usa con él. Por lo tanto, BGP requiere una ruta conectada, lo que significa que cada interfaz necesita usar una dirección IP específica de una subred en la que el par remoto también está. Por ejemplo, si usas 10.1.1.0/31 como la dirección IP de una interfaz, BGP ahora puede establecer comunicación con un par cuya dirección IP es 10.1.1.1/31 porque la pila de red configura el 10.1.1.0/31 como una ruta conectada. (El prefijo 10.1.1.0/31 incluye tanto las direcciones 10.1.1.0 como 10.1.1.1.) En otras palabras, BGP requiere una dirección IP diferente por interfaz, que es exactamente lo opuesto de las interfaces no numeradas.

Junto con el equipo de enrutamiento en Cumulus, ideé una manera de hacer que BGP funcione sin requerir la asignación de una dirección de interfaz. Llamamos a esto **BGP no numerado** y ha estado disponible en FRR por varios años ahora. BGP no numerado es cómo he visto a cada operador de centro de datos usando FRR desplegar BGP. Cubrimos BGP no numerado en "BGP Unnumbered: Eliminando Direcciones IP de Interfaz Molestas".

En resumen, el uso de interfaces no numeradas es posible hoy con tanto protocolos de vector distancia como de estado de enlace. Sin embargo, no todas las pilas de enrutamiento de proveedores de centro de datos soportan interfaces no numeradas con ninguno de los dos tipos de protocolos.

## Complejidad de Configuración de Enrutamiento

¿Cómo se compara la configuración de un protocolo de estado de enlace con su rival de vector distancia? Una configuración más simple y fácil de entender ayuda en la construcción de una red libre de errores. Los errores de configuración humana están entre las principales causas de errores de red. Por lo tanto, es útil considerar si un estilo de protocolo ofrece beneficio significativo sobre otro.

BGP es famoso por ser complejo de configurar, con más perillas que la población de algunas de las naciones isleñas pequeñas. ¿Favorece esto por lo tanto a los protocolos de estado de enlace?

Para ayudar a responder esta pregunta, examinemos las piezas básicas de una configuración de protocolo de enrutamiento. Cada protocolo de enrutamiento requiere la configuración para responder las siguientes preguntas obligatorias:

- **¿Quién soy yo?**
- **¿Con quién hablo?**
- **¿Qué les digo?**

Los protocolos de enrutamiento tienen un montón de otras cosas que configurar como logging, temporizadores, perillas específicas del protocolo, y así sucesivamente. No las discuto porque no son relevantes para la conversación aquí. Las cubro en detalle suficiente en los Capítulos 13 y 15.

### ¿QUIÉN SOY YO?

Cada configuración de router contiene un campo de identidad, usualmente llamado **router ID**. Esto permite que otros routers sepan quién originó la información bajo consideración. Esto puede ser útil en la solución de problemas, también. El router ID es usualmente un entero de 32 bits típicamente escrito como una dirección IPv4 en BGP y OSPF (v2 y v3). La práctica común es tener un router ID que es típicamente la dirección IP de la interfaz loopback. IS-IS usa un **system ID** que tiene el formato bastante largo, XX.XXXX.XXXX.XXXX.XXXX.XX, para identificar el hablante.

Si no se configura router ID, la mayoría de las implementaciones escogen la primera interfaz con una dirección IP válida y usan esa dirección IP como el router ID. Esto puede llevar a comportamiento inesperado, entonces es mejor asignar el router ID explícitamente. Esto es lo mismo para tanto protocolos de estado de enlace como de vector distancia.

### ¿CON QUIÉN HABLO?

Esta es la siguiente pieza crítica de información a configurar. En protocolos de estado de enlace, esto es tan simple como el nombre de la interfaz a la cual el vecino está conectado. Aunque muchos operadores de red fallan en usar este modelo, es altamente recomendado porque simplifica tremendamente la automatización de la configuración. La mayoría de los proveedores soportan este modelo.

Además, necesitas configurar el nivel del enlace en la jerarquía IS-IS (o el área del enlace en OSPF).

En BGP, la opción es mucho más compleja. No solo necesitas configurar la dirección IP del par, también debes configurar un concepto BGP clave concerniente al vecino, llamado **Número de Sistema Autónomo** (ASN). (Discutimos un poco más sobre ASNs en el Capítulo 15.) Si la dirección IP o el ASN está configurado incorrectamente, la sesión de emparejamiento no se levantará y no se pueden intercambiar rutas con ese par.

En FRR, puedes configurar la interfaz sobre la cual quieres que BGP emparejar con el vecino. También puedes eliminar especificar el ASN exacto del par. Esto hace que la configuración BGP sea tan simple como la de OSPF.

Las pilas de enrutamiento de Cisco y otros intentan simplificar la configuración asignando a todos los routers en un nivel dado en el nivel Clos el mismo ASN, incluyendo los routers en el nivel más bajo de la topología Clos. Usan una de las perillas infinitas disponibles para permitir que las hojas vean los prefijos de unas y otras. Esto es innecesariamente complejo. Además, cuando todas las hojas tienen el mismo ASN, pierdes la habilidad de identificar fácilmente el origen de una ruta o la ruta asociada con la ruta. Esto afecta la solución de problemas efectiva en muchas situaciones. Entonces, no recomiendo usar ASNs así. Esto es un hack para hacer la automatización fácil. Pide al proveedor que soporte BGP no numerado en su lugar.

### ¿QUÉ LES DIGO?

La siguiente pregunta es qué anunciar a los pares de enrutamiento después de que se establece la comunicación. En protocolos de estado de enlace, configurar la interfaz sobre la cual el router se comunicará automáticamente anuncia la dirección IP de esa interfaz. Para otras interfaces como loopback, puedes agregar una cláusula para anunciar la dirección en esa interfaz sin intentar emparejar.

En protocolos de vector distancia, las declaraciones de **network** especifican qué prefijos anunciar.

Para soportar múltiples familias de direcciones de red, cada familia de direcciones debe "activarse" para iniciar el anuncio.

En ambos tipos de protocolos, el prefijo debe estar en la tabla de enrutamiento local antes de que los protocolos anuncien la información. Otra práctica común en ambos protocolos es usar el modelo "redistribute" de anuncio. Esto involucra escoger las direcciones asignadas a través de otro método—conectadas o estáticas, por ejemplo—y anunciarlas.

Entonces aquí, tanto los protocolos de estado de enlace como de vector distancia tienen complejidad aproximadamente comparable cuando se trata de las piezas esenciales.

## Protocolos de Enrutamiento en Redes Clos

Muchas decisiones sobre protocolos de enrutamiento fueron concebidas en los días cuando los enlaces eran delgados y las redes escasamente conectadas. Examinemos ahora el comportamiento de los protocolos de estado de enlace y vector distancia donde importa a este libro: en la red de centro de datos ricamente conectada. (Ver Capítulo 2 para discusión de topologías de red de centro de datos.)

La **Figura 5-7** muestra una topología Clos de tres niveles con los routers L* representando routers hoja, routers S* representando routers spine, y routers SS* representando routers super-spine. Hay dos pods, Pod 1 y Pod 2, usando la arquitectura descrita por la Figura 2-5(c) en el Capítulo 2.

![alt text]({71ED4F5A-310E-493D-8696-A246391E97A5}.png)]

Usando el modelo de despliegue de estado de enlace normal, en cada pod, los enlaces de router hoja y spine pertenecen al nivel 1 (área 1). Los enlaces de router spine y super-spine pertenecen al nivel 2 (o backbone) área.

### Estado de Enlace versus Vector Distancia Cuando Enlaces o Nodos Fallan

En esta sección, examinamos qué sucede en cada uno de los protocolos de vector distancia y estado de enlace cuando un enlace o nodo falla en una topología Clos.

### COMPORTAMIENTO DE BGP EN UNA RED CLOS

El comportamiento de BGP aquí gira alrededor de la asignación de un ASN a cada nodo. El ASN es uno de los conceptos centrales en BGP. Cada hablante BGP (un router ejecutando protocolo BGP) debe tener un ASN. Recuerda que los prefijos en BGP se llevan con la ruta completa del anuncio de ese prefijo. La ruta que se codifica en el prefijo es la lista de ASNs. Esta lista se llama **ASPATH**.

Asumiendo que el ASN de un router en la **Figura 5-6** es su sufijo numerado, el ASN de R1 es 1, el ASN de R6 es 6, y así sucesivamente. El anuncio para el prefijo 10.1.1.0/24 de R6 a R7 lleva el ASPATH de 6-3-1.

Usando el modelo de despliegue BGP descrito en el Capítulo 15:
- Cada hoja obtiene su propio ASN.
- Todos los spines dentro de un solo pod obtienen el mismo ASN.
- Los spines en cada pod obtienen un ASN diferente de los spines en otros pods.
- Todos los super-spines obtienen el mismo ASN.

Este modelo de asignación evita el problema de caza de rutas de BGP, y resulta en un enrutamiento simple de arriba hacia abajo. El enrutamiento de arriba hacia abajo significa que los paquetes no pueden rebotar entre niveles de un nivel Clos. La **Figura 5-8** ilustra lo que queremos decir con enrutamiento de arriba hacia abajo. La figura muestra flujos de paquetes que no están permitidos como consecuencia del enrutamiento de arriba hacia abajo. Como ejemplo, el tráfico de SS2 no puede alcanzar SSo como se indica por el enlace tachado.

![alt text]({F51C75F6-673D-4C98-B1DC-24ECFDDA4099}.png)

Esto significa que las hojas pueden hablar entre sí, los spines en un pod no pueden hablar entre sí, y los super-spines no pueden hablar entre sí.

Ahora consideremos qué sucede cuando hay cambios en la red.

Por ejemplo, en la **Figura 5-7**, si un enlace entre una hoja y spine se cae, como entre L11 y S11, S11 envía una actualización retirando la alcanzabilidad a L11 y sus prefijos localmente conectados a las otras hojas conectadas a él. Esas hojas eliminan L11 como alcanzable para S11 y sus prefijos. Para ilustrar esto, en la **Figura 5-7**, S11 actualiza los otros spines conectados sobre su conectividad perdida a S11. Esos spines descartan esta actualización, porque comparten el mismo ASN. S11 también envía una actualización sobre su conectividad perdida a L11 y sus prefijos a los super-spines a los que está conectado. Actualizan sus tablas de enrutamiento para indicar que no pueden alcanzar L11 y sus prefijos a través de S11. Eso es todo. No se propagan otras actualizaciones de ruta a ningún otro lugar. Las actualizaciones no pueden ser más simples que esto.

L11 retira la alcanzabilidad a la dirección IP loopback de S11 porque la alcanzabilidad a las otras hojas aún es posible a través de las otras hojas. Pero porque los spines nunca pudieron hablar entre sí debido a cómo se configuraron los ASNs, la actualización de L11 a los otros spines es descartada por ellos.

> **NOTA**
> En el centro de datos, la mejor práctica es configurar el temporizador de intervalo de anuncio de BGP a 0 para que las actualizaciones se despachen inmediatamente. El valor predeterminado para el intervalo de anuncio en el espacio del proveedor de servicios es 30s, entonces el administrador debe cambiar explícitamente el intervalo a 0.

### COMPORTAMIENTO DEL PROTOCOLO DE ESTADO DE ENLACE EN UNA RED CLOS

Con IS-IS u OSPF, cada pod está en su propio nivel o área, nivel 1 o el área no-backbone. Las hojas son los routers de borde de área. Las hojas y spines forman los routers de nivel 2 (o backbone).

Consideremos qué sucede cuando el enlace entre S11 y L11 se cae:

1. S11 envía un nuevo LSA con el enlace entre S11 y L11 eliminado. Esto se propaga a través del pod, golpeando las hojas y luego los otros spines. Un solo nodo puede recibir múltiples copias del mismo paquete debido a la manera en que funciona la inundación LSA en un protocolo de estado de enlace.

2. Similarmente, L11 envía su LSA actualizado con el enlace entre L11 y S11 eliminado. Este LSA se inunda como el LSA de S11.

3. Cada nodo en la red recomputa su SPF basado en estos nuevos LSAs.

4. Las hojas se dan cuenta de que ya no pueden usar S11 como una manera de alcanzar L11 y así lo eliminan de los siguientes saltos como una manera de alcanzar L11 y sus prefijos.

5. Todas las hojas también calculan las rutas de resumen de área para anunciar a los otros routers de área backbone. S11, que vio el cambio, envía las nuevas actualizaciones a sus vecinos en el área backbone, los super-spines. Esta actualización se propaga a través del área backbone hasta que todos los routers en el área backbone la han recibido. Esto incluye hojas en otros pods. Estamos asumiendo que los spines no están resumiendo en este caso (ver "Resumición de Rutas en Redes Clos" para detalles sobre resumición).

6. Cada router de área backbone recomputa sus rutas. Los routers spine eliminan S11 de su lista de siguiente salto para alcanzar L11 y sus prefijos. Las hojas en los otros pods no encuentran cambios después del cálculo y así no tienen actualizaciones de enrutamiento locales.

Un posible beneficio de la computación y intercambio de mensajes adicional del estado de enlace es que cualquier paquete en vuelo a L11 puede encontrar su camino a T11 eventualmente. Sin embargo, es muy probable que estos paquetes puedan hacer loop o llegar fuera de orden. Los loops pueden suceder mientras la topología de reenvío converge al estado final. Esto es cierto de todos los protocolos de enrutamiento, que es por lo que un TTL está presente en el encabezado IP. Antes de que un router reenvíe un paquete, decrementa el TTL, y cuando el TTL va a ser decrementado a 0, el paquete se descarta.

TCP no funciona bien si encuentra demasiados paquetes fuera de orden. Asume pérdida de paquetes y estrangula su ventana de congestión, reduciendo así el rendimiento. Por lo tanto, el pequeño beneficio de los protocolos de estado de enlace puede ser socavado por la reacción de TCP a paquetes mal ordenados.

## Resumición de Rutas en Redes Clos

El enrutamiento escala. Esta es la razón por la que se usa en la construcción de redes muy grandes, sea Internet o los centros de datos más grandes en existencia hoy. El enrutamiento escala debido a su habilidad de resumir direcciones IP. La **resumición de rutas** es la habilidad de anunciar un solo prefijo que cubre la alcanzabilidad a varias redes. Como se describió anteriormente en este capítulo, el prefijo 10.1.1.0/24 resume las rutas para las 256 direcciones desde 10.1.1.0 hasta 10.1.1.255. Similarmente, 10.1.0.0/16 resume las rutas a 64,000 direcciones. Estos son ahorros significativos. ¿Cómo funciona la resumición de rutas en redes Clos?

Una red Clos resume rutas solo en las hojas. No podemos resumir en los spines, porque la falla de enlace entre un spine y una hoja hará que esa ruta sea inalcanzable o cause congestión adicional en la red. Considera que en la **Figura 5-8**, los spines anunciaron una ruta de resumen de 10.1.0.0/16 que cubría todos los prefijos anunciados a través de todas las hojas. Si S11 pierde conexión a L11, porque está anunciando una ruta resumida, aún puede atraer tráfico al prefijo de L11; por ejemplo, de los otros pods o del mundo externo. Pero S11 no tiene manera de entregar el paquete a L11 (el caso con BGP) o lleva a rebotar el paquete de otros spines y hojas (en el caso de OSPF o IS-IS).

Si no permites que una subred se desvíe más allá de un solo rack, la hoja necesita solo anunciar prefijos de subred. En los primeros años de las redes de centro de datos actuales descritas en este libro, el silicio de conmutación mercante no tenía más de 16K entradas en la tabla de enrutamiento. Entonces, si solo anunciabas prefijos de subred, el silicio de conmutación tenía suficientes entradas de tabla de enrutamiento para mantener la información perteneciente a todo el centro de datos (y sí, los centros de datos también eran más pequeños por los estándares de hoy). En estos días, el silicio de conmutación mercante soporta hasta 256K de entradas de tabla de enrutamiento. Entonces soportar hasta 256K direcciones de endpoint (en lugar de prefijos de subred) a través del centro de datos es una posibilidad, una que es explotada por soluciones de virtualización de red como EVPN. Sin embargo, es buen diseño de red restringir una subred a un solo rack si puedes. En el Capítulo 6, consideramos la resumición en redes grandes con virtualización de red.

## Seguridad y Salvaguardas

El emparejamiento en protocolos de enrutamiento involucra configurar ambos pares. Esta es una barra suficientemente alta para evitar ataques de malware drive-by. Los protocolos de enrutamiento también soportan medidas de seguridad para prevenir emparejamiento no autorizado, y para proteger la integridad de paquetes. Dentro del centro de datos, la seguridad para protocolos de enrutamiento usualmente no es una preocupación. Pero con el advenimiento de protocolos de enrutamiento en los hosts a través de Kube-router y Calico, es importante proteger la seguridad e integridad del estado de enrutamiento de errores accidentales o maliciosos introducidos por el host final.

La configuración adicional mínima para asegurar tu protocolo de enrutamiento es asignar una contraseña que necesita intercambiarse para que el emparejamiento continúe. BGP, OSPF, e IS-IS todos soportan asignar contraseñas e intercambio de contraseñas. Todos estos protocolos de enrutamiento proporcionan emparejamiento autenticado por contraseña.

BGP ejecuta encima de TCP y así, en teoría, puede soportar mecanismos de seguridad adicionales. Ejemplos de tales mecanismos son Seguridad de Capa de Transporte (TLS) y Opción de Autenticación TCP. Desafortunadamente, ninguna implementación soporta BGP con estas opciones. BGP también puede usarse con IPsec, aunque eso es poco común.

OSPF ejecuta encima de IP y así puede soportar encriptación del intercambio del protocolo mismo usando IPsec además de contraseñas. IS-IS ejecuta encima de Ethernet y así no tiene otra opción de seguridad además de contraseñas.

Calico y Kube-router usan BGP, entonces buena seguridad para BGP es importante. Conozco algunos clientes de Cumulus que han desplegado FRR con OSPF en los hosts, pero esto es una rareza.

También es importante asegurar que el protocolo de enrutamiento tenga salvaguardas en lugar para prevenir errores humanos o malware de anunciar prefijos que causen una falla de red. Por ejemplo, deberías configurar el protocolo para asegurar que solo ciertos prefijos sean aceptados de vecinos, y que solo ciertos prefijos sean anunciados a un vecino (solo la ruta predeterminada, por ejemplo).

El **filtrado de rutas** es la manera más común de asegurar tales salvaguardas. El filtrado de rutas se soporta ya sea a través de route-maps o un lenguaje de filtrado en la mayoría de las suites de enrutamiento. FRR soporta route-maps. BGP tiene el soporte más extenso para configurar route-maps, tanto entrantes como salientes, para vecinos específicos y para todos. OSPF e IS-IS proporcionan filtrado de rutas entrantes a través de un comando distribute-list.

En resumen, BGP tiene el soporte más extenso para seguridad y salvaguardas. Esto es tanto más apropiado porque las herramientas de software de infraestructura de aplicaciones están comenzando a usar BGP en los hosts en los que ejecutan.

## Detección de Reenvío Bidireccional

La **Detección de Reenvío Bidireccional** (BFD, por sus siglas en inglés) es un protocolo estándar que detecta fallas en la ruta entre dos routers. Tales fallas incluyen fallas en cables, interfaces, y posiblemente el pipeline de reenvío mismo. El protocolo es suficientemente granular para detectar fallas en escalas de tiempo de menos de un segundo. Aunque BFD típicamente se configura en conjunto con un protocolo de enrutamiento (como se muestra en los Capítulos 13 y 15), es un protocolo separado y funciona independiente de cualquier protocolo de enrutamiento específico o medio.

Detectar fallas rápidamente es importante en redes de alta velocidad. Algunas fallas pueden ser difíciles de notar inmediatamente, como cuando un cable falla en una dirección pero continúa funcionando en la otra dirección. Todos los protocolos de enrutamiento ejecutan temporizadores para detectar fallas, pero si el protocolo de enrutamiento tiene que detectar todas las fallas por sí mismo, el administrador tiene que ejecutar los temporizadores keepalive o hello a altas frecuencias, digamos menos de un segundo. Pero esto pone una carga indebida en el proceso de enrutamiento. También, si hay múltiples protocolos de enrutamiento, como un protocolo interno como OSPF junto con un protocolo exterior como BGP, tener cada uno de ellos ejecutar temporizadores rápidos para atrapar la misma condición parece redundante y excesivo. BFD fue inventado para abordar estas condiciones. Con el uso de BFD, los protocolos de enrutamiento pueden ejecutar con temporizadores más relajados. Cuando BFD detecta una falla, notifica al protocolo de enrutamiento para tomar la acción apropiada como derribar la sesión de enrutamiento asociada con ese enlace.

Cuando los routers están conectados a través de un medio compartido, como solían estar en el modelo access-agg, BFD juega un papel aún más importante porque atrapa problemas que no pueden atraparse fácilmente en enlaces punto a punto, como fallas de enlace. Pero en el centro de datos, todos los enlaces inter-router son punto a punto. Y así, podrías preguntarte, ¿no es BFD redundante porque las rupturas de cable se atrapan instantáneamente? Sin embargo, BFD se usa para atrapar problemas que no resultan en una falla completa, como cables unidireccionales o silicio defectuoso. La única falla que BFD no atrapa es donde un proceso de protocolo de enrutamiento mismo se ha colgado y no responde. Solo los temporizadores del protocolo de enrutamiento pueden atrapar este error. Pero debería ser raro en pilas de enrutamiento robustas.

BFD se define en RFC 5880 y RFC 5881. Hay muchos modos BFD diferentes. La implementación más común usa las dos sesiones unidireccionales independientes llamadas modo Asíncrono. FRR soporta BFD. Una nota final: BFD funciona solo entre routers; no soporta enlaces entre puentes.

## Requisitos de un Protocolo de Enrutamiento en el Centro de Datos

Un protocolo de enrutamiento en el centro de datos necesita satisfacer un número de requisitos básicos. Más allá de eso, hay requisitos avanzados aplicables a un conjunto grande de redes. Finalmente, podemos considerar requisitos que uno podría llamar futuristas o menos definidos. Esta clasificación está basada en mi experiencia tratando con cientos de clientes—durante mi tiempo en Cisco y Cumulus—junto con discusiones que he tenido con otros expertos de la industria.

### Requisitos Básicos

Dada la dominancia de la topología Clos en el centro de datos, los requisitos básicos de un protocolo de enrutamiento son los siguientes:

- **Distribuir prefijos de red** para las redes de elección para el centro de datos. En prácticamente cada caso, esto involucra al menos prefijos IPv4. En algunos casos, prefijos IPv6 podrían requerirse.

- **Soporte para convergencia rápida** del estado de enrutamiento a través de la red.

- **Soporte para drenar tráfico** de un nodo a ser tomado por mantenimiento o fin de vida. Ejemplos de tal soporte incluyen el bit de sobrecarga en IS-IS, la opción max-metric en OSPF, y las varias opciones en BGP para drenar tráfico.

- **Soporte para configuración de red** que es amigable a la automatización.

### Requisitos Avanzados

Los siguientes requisitos abordan requisitos que surgen de despliegues más avanzados como aquellos involucrando virtualización de red o enrutamiento en el host:

- **Soporte multiprotocolo**. Esto es cada vez más requerido en empresas que buscan ejecutar aplicaciones legacy que requieren una red puenteada o tienen otros requisitos de multitenencia. El soporte de virtualización de red es el requisito principal aquí.

- **Soporte para redes de gran escala**; es decir, desde unos pocos routers hasta decenas de miles de routers.

- **Soporte para ejecutar en servidores**. Con el advenimiento de Calico y Kube-router, los protocolos de enrutamiento también podrían ejecutar en servidores, no solo en routers. Entonces un protocolo de enrutamiento que funciona en hosts así como en routers es importante. Los servidores usualmente ejecutan versiones de código abierto de protocolos de enrutamiento, notablemente FRR, BIRD, o goBGP.

- **Tan pocos protocolos como sea necesario**. Este punto se vuelve particularmente importante cuando se requiere soporte multiprotocolo. La razón principal por la que enfatizo este punto es que menos protocolos implica menos cosas que pueden salir mal, y menos lugares que necesitas mirar para solucionar un problema. Usar una sola sesión eBGP es mejor que usar OSPF + PIM + iBGP (más sobre esto en el siguiente capítulo).

- **Soporte para un gran número de prefijos**. Esto comienza a volverse importante cuando los servidores pueden anunciar direcciones de contenedores individuales o cuando se usa EVPN.

- **Soporte para filtrar anuncios entrantes y salientes**.

- **Soporte para asegurar comunicaciones** (establecimiento al menos).

### Requisitos Raros o Futuristas

Esta última lista contiene requisitos que surgen de usos que un conjunto extremadamente limitado de despliegues avanzados han estado considerando:

- **Soporte para MPLS y Enrutamiento de Segmento**. Esto se encuentra largamente en algunos de los operadores de red más avanzados.

- **La habilidad de obtener la conectividad física de toda la red** desde un solo nodo (o solo un puñado de nodos). Algunos operadores de red desean esta información de conectividad para ejecutar algoritmos de optimización de ruta globales en una ubicación central y empujar rutas para flujos individuales que necesitan optimización adicional a los nodos individuales.

- **Escalar anuncio de prefijos a millones de rutas**.

## Eligiendo el Protocolo de Enrutamiento para Tu Red

Varios factores determinan la elección apropiada de protocolo para tu red. Muchos son técnicos, pero hay factores no técnicos, también. En mi experiencia, la mayoría de los clientes con los que he tratado, y redes de las que he escuchado de amigos y otras fuentes, usan BGP como el protocolo de enrutamiento dentro del centro de datos. OSPFv2 queda en segundo lugar cercano, y eso es todo. No he escuchado de otros protocolos de enrutamiento usados dentro del centro de datos. A veces, el protocolo usado está atado a un producto más complejo, como en el caso del producto ACI (Infraestructura Centrada en Aplicaciones) de Cisco donde IS-IS se usa como el protocolo base junto con BGP. Los clientes no pueden necesariamente controlar esta elección.

Aquí hay algunas preguntas para ayudarte a decidir qué protocolo de enrutamiento es mejor para tu red. El criterio que sigo es usar tan pocos protocolos como sea posible.

- **¿Necesitas soportar solo IPv4?** (El mundo es tu ostra.)
- **¿Necesitas soportar EVPN?** (Listo. La respuesta es BGP.)
- **¿Necesitas soportar IPv6?**
- **¿Necesitas que el router empareje con un host?** (Listo. La respuesta es BGP.)
- **¿Tu proveedor soporta interfaces no numeradas?** (Úsalas.)
- **¿Tienes experiencia interna en un protocolo específico?**
- **¿Tu proveedor soporta EVPN solo con eBGP?** (Elígelo.)

## Resumen

El objetivo de este capítulo fue desmitificar el enrutamiento y los protocolos de enrutamiento. Los detalles de protocolos específicos se dejan para capítulos posteriores, pero con la ayuda de las preguntas en la sección anterior, esperemos que tengas la habilidad de tomar una decisión informada, en lugar de ceder a la elección de un proveedor particular.

En el espíritu del "zen de python", permíteme sugerir un "zen de protocolos de enrutamiento":

- **Hermoso es mejor que feo.**
- **Simple es mejor que complejo.**
- **Complejo está bien, complicado no es tan bueno.**
- **Así que solo porque puedes, no significa que debes.**
- **Uno es mejor que muchos.**
- **No numerado es mejor que numerado.**
- **La legibilidad cuenta.**
- **Aunque la practicidad vence a la pureza, esfuérzate por automatizar.**
- **Una perilla a veces es mejor sin usar.**
- **Una red suficientemente buena dura más que una perfecta.**

Que esto te guíe en tus respuestas para buscar un protocolo de enrutamiento suficientemente bueno para tu red.

## Referencias

- Perlman, Radia. 1999. *Interconnections: Bridges, Routers, Switches, and Internetworking Protocols*. New York: Addison-Wesley Professional.
- Keshav, Srinivasan. 1997. *An Engineering Approach to Computer Networking: ATM Networks, the Internet, and the Telephone Network*. New York: Addison-Wesley Professional.

---

**Notas al pie:**

1. Porque IP es la única capa de red en la práctica, usamos IP en lugar del término más genérico "capa de red."
2. Para los puristas, sí, BGP usa dos distancias, un detalle con el que no nos molestaremos hasta llegar a él en el Capítulo 15.

---

