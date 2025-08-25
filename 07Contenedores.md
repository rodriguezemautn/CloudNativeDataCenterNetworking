# Capítulo 7. Arquitectura de Redes de Contenedores

> "La arquitectura es básicamente un contenedor de algo. Espero que disfruten no tanto la taza de té, sino el té mismo."
> 
> —Yoshio Taniguchi

La evolución de las arquitecturas de aplicaciones ha llevado a la tendencia actual de los microservicios. Los contenedores son la taza de té que entrega el té que son los microservicios. Si las redes existen para servir a las aplicaciones, es importante entender cuáles son las construcciones de red soportadas mejor por los contenedores para un diseño eficiente de sistemas distribuidos. Como tecnología nativa de la nube, los contenedores soportan opciones de red más simples, escalables y sofisticadas. Así, la yuxtaposición de Kubernetes con suites de enrutamiento de código abierto permite la reconsideración de cómo se hace el networking. Las características tradicionales de red como enrutamiento y túneles ya no son el dominio exclusivo de routers y bridges especializados. Una comprensión de las construcciones de red de contenedores ayudará por tanto a un ingeniero o diseñador de redes a usarlas con routers tradicionales para construir una red que se adapte mejor a las necesidades comerciales de la organización. Como Linux es el líder de facto y SO anfitrión en el centro de datos moderno, este capítulo se enfocará en las construcciones proporcionadas por Linux. El objetivo no es tanto alentar a todos a migrar a Linux y contenedores como educar y hacer consciente de las posibilidades. Y cómo algunos de los pioneros están aprovechando estas posibilidades.

¿Cómo es diferente este capítulo sobre redes de contenedores de las docenas de otros que suenan similares? Las diferencias principales creo que son dos. Primero, este es un intento de abordar el networking como lo consideraría un ingeniero o arquitecto de redes, comparado con un ingeniero de aplicaciones. Segundo, la mayoría de las descripciones que he encontrado sobre este tema tratan con una perspectiva de host, asumiendo que no tienes control del lado de red de la ecuación. Así que tienden a descartar o pasar por encima opciones que podrían ser viables y más robustas cuando el desarrollador de aplicaciones y el ingeniero de redes pueden trabajar juntos. Esta es una forma en que los buenos proveedores de nube se vuelven tan eficientes, así como una forma en que he visto construidos los centros de datos más innovadores. Así que espero que este capítulo tenga algo nuevo que ofrecer a la discusión que la suposición usual de que "Aplicación es aplicación, red es red, y nunca deberán hablar los ingenieros de ambas".

Aunque los contenedores son la tecnología de virtualización de servidores de moda y tendencia, las máquinas virtuales (VMs) aún dominan entre las tecnologías desplegadas. Los centros de datos empresariales son todavía en gran medida tiendas de VMware. Además del uso de VMs, las aplicaciones empresariales tradicionales funcionan mucho más a menudo en Windows que en Linux o sobre la web. Pero incluso estas empresas tradicionales despliegan un porcentaje decente de VMs Linux, vía VMware. Desde una perspectiva de networking, VMware proporciona en gran medida solo construcciones de Capa 2 (L2), se despliega de esa manera, y es una pieza cerrada de software. Linux, por otro lado, ha estado haciendo incursiones significativas en su soporte de construcciones de networking. A medida que Linux madura y se encuentra en más lugares, sus características de networking también han crecido. Los sistemas operativos propietarios e hipervisores como VMware e Hyper-V están trabajando para reconstruir la arquitectura de aplicaciones basada en microservicios pionera en Linux.

Este capítulo ayuda a responder las siguientes preguntas:

- ¿Qué construcciones de red de contenedores están disponibles en Linux?
- ¿Cuáles son las restricciones y características de rendimiento de las varias opciones?

## Introducción a los Contenedores

Los contenedores se definen de un par de maneras diferentes, una enfocada en el empaquetado y la otra en el entorno de ejecución. Como modelo de empaquetado, un contenedor agrupa el código de aplicación junto con sus dependencias, configuración y datos de tal manera que puede ejecutarse sin requerir que estas cosas sean proporcionadas por el entorno en el que se ejecuta. Como modelo de ejecución, un contenedor es una unidad de aislamiento que impone límites sobre muchos recursos—CPU, memoria, etc.—que utiliza. Así, un contenedor permite el compartir recursos en un servidor ejecutando un SO común. Un solo contenedor puede ejecutar múltiples procesos.

Un contenedor es más pesado que un proceso pero menos pesado que una VM. Como un proceso y a diferencia de una VM, el contenedor comparte el SO con otros contenedores ejecutándose en el mismo host. Pero a diferencia de un proceso, y similar a una VM, cada contenedor tiene su propia vista privada de la red, incluyendo hostname y nombre de dominio, procesos, usuarios, sistemas de archivos, y comunicación entre procesos. Nuevas propuestas para aislar más características, como tiempo y syslog, están en progreso.

El modelo de ejecución de contenedores es una construcción de espacio de usuario construida sobre las construcciones duales del kernel de Linux de namespaces y grupos de control o cgroups. Los cgroups son una característica del kernel de Linux que impone límites sobre los recursos consumidos por una colección de procesos. Los namespaces proporcionan el aislamiento. Comenzamos nuestra discusión sobre redes de contenedores con una discusión de namespaces de red.

### PANORAMA DE CONTENEDORES Y DELIMITACIÓN DE LA DISCUSIÓN

El panorama de contenedores está lleno de palabras de moda y soluciones que atienden múltiples necesidades. A un nivel fundamental, cualquier red de contenedores debe abordar las siguientes preguntas:

- ¿Cómo obtiene una dirección IP una interfaz de contenedor?
- ¿Cómo se comunica un contenedor con el mundo externo?
- ¿Cómo se comunica un contenedor con otros contenedores? Un contenedor puede estar ejecutándose en el mismo host o en un nodo diferente en un escenario multi-host.

En este capítulo, discutimos principalmente el soporte disponible de Docker. Docker, aunque todavía popular, parece estar dando paso a containerd, y en círculos de Kubernetes, su equivalente CRI-containerd. Sin embargo, estas diferencias no afectan las preguntas pertinentes para nosotros en este libro—preguntas sobre networking. Así que enfocamos la discusión usando Docker, pero no entraremos en soluciones solo de Docker. Aquellos interesados en entender los diferentes runtimes de contenedores pueden encontrarlos en el sitio web de Kubernetes.

## Namespaces

Los namespaces son una construcción de virtualización del kernel de Linux similar a la virtualización de red y servidor. Los namespaces virtualizan recursos específicos gestionados por el kernel, permitiendo así múltiples instancias aisladas de un recurso virtual. Un proceso se asocia con una instancia virtual de tal recurso. Múltiples procesos pueden pertenecer a una instancia virtual común del recurso. Desde la perspectiva de los procesos, parecen poseer completamente el recurso.

Los namespaces son completamente utilizables como construcción de virtualización desde la versión 3.8 del kernel. El kernel soporta virtualización de los siguientes seis recursos:

**Cgroup**
Virtualiza la vista de los cgroups de un proceso como se ve vía `/proc/pid/cgroup` y `/proc/pid/mountinfo`, donde pid es el ID del proceso. Una razón para hacer esto es prevenir que las aplicaciones contenerizadas disciernan que están ejecutándose dentro de un contenedor.

**Comunicación Entre Procesos (IPC)**
Virtualiza las varias construcciones para IPC, como colas de mensajes POSIX, memoria compartida, semáforos, etc. Esto también previene que los procesos alcancen a través de su unidad de aislamiento para interferir con el estado de otro proceso.

**Red**
Virtualiza todos los recursos de networking, como interfaces, sockets, tabla de enrutamiento, tabla MAC, etc. Discutimos los namespaces de red un poco más en la siguiente sección.

**Mount**
Virtualiza los puntos de montaje del sistema de archivos. Esto permite que cada grupo de procesos aislados piense que posee el sistema de archivos raíz, mientras que en realidad su raíz es usualmente solo una vista restringida de un sistema de archivos más grande. chroot, una construcción muy antigua de Unix, meramente restringía la vista de la raíz vista por un solo proceso.

**PID**
Virtualiza el espacio de ID de procesos. Esto también es útil como técnica para prevenir que los procesos descubran que están contenerizados. Cada contenedor tiene un proceso con PID de 1 (el proceso init) tal como en un servidor bare-metal.

**Usuario**
Virtualiza los usuarios y los IDs de usuario y grupo. Cada grupo aislado de procesos tiene un usuario root que actúa como root solo dentro de esa instancia virtual.

**UTS**
Virtualiza el hostname y nombre de dominio de tal manera que cada unidad aislada puede establecer su propio hostname y nombre de dominio sin afectar a los otros o al padre.

Usando namespaces, es posible construir un router lógico. Muchos routers tradicionales tienen CPUs mucho menos potentes que los servidores, así que los namespaces hacen posible soportar routers lógicos de manera más sostenible que con VMs. Tal construcción permite a un administrador de red proporcionar a diferentes inquilinos con su propia vista y gestión de una infraestructura física. Por supuesto, usar VMs para proporcionar routers lógicos significa que puedes proporcionar a cada inquilino con una versión diferente del SO del router, pero sospecho que esto es menos interesante en la mayoría de los casos.

## Namespaces de Red

El concepto de un namespace de red (también conocido como netns) es similar a la virtualización de red, pero una construcción de virtualización más pesada, porque abarca toda la pila de red hasta e incluyendo la capa de transporte de la pila de red. Puedes tener dos contenedores separados ejecutando cada uno un servidor sirviendo tráfico del puerto 80, por ejemplo. Las construcciones comunes de virtualización de red virtualizan solo una sola capa, (L2) o Capa 3 (L3). Múltiples construcciones de tal tipo necesitan ser desplegadas concurrentemente para proporcionar virtualización de múltiples capas.

El kernel de Linux crea una interfaz loopback en el netns cuando se crea un nuevo netns. Por ejemplo, ve la información de enlace en un netns recién creado (para hacer que la salida quepa en el formato para este libro, recortamos las columnas y texto que son irrelevantes para esta discusión usando el carácter de elipsis (...)):

```bash
$ sudo ip netns add myown
$ sudo nsenter --net=/var/run/netns/myown ip -d link show
1: lo: <LOOPBACK> mtu 65536 qdisc noop state DOWN mode DEFAULT ...
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00 ...
    eui64 numtxqueues 1 numrxqueues 1 gso_max_size 65536 gso_max_segs 65535
```

### NAMESPACES DE RED VERSUS ENRUTAMIENTO VIRTUAL Y REENVÍO

Este apartado es un poco tangencial al networking de contenedores, pero está aquí porque es un tema algo importante. Durante mi tiempo en Cumulus Networks, una pregunta crítica en nuestras mentes era si necesitábamos una nueva construcción del kernel de Linux llamada VRF o si podíamos aprovechar la construcción ya existente de namespaces de red. Algunos proveedores como 6Wind y Arista habían implementado una versión de VRF usando namespaces de red. Al final decidimos agregar una nueva funcionalidad porque el aislamiento proporcionado por los namespaces de red era demasiado fuerte. Superarlo implicaba pasar por contorsiones no naturales que solo confundirían a los usuarios de red en lugar de ayudarlos. El objetivo de agregar VRFs era asegurar que la mayoría, si no todas, las aplicaciones pudieran soportar todas las operaciones comunes de un ingeniero de red sin modificar la aplicación.

El modelo de despliegue más común de routers pone el puerto de gestión en un VRF separado, típicamente llamado VRF de gestión (ver "Separando la Red de Gestión del Switch del Tráfico de Datos" para detalles). Como el puerto de gestión no se comparte con el puerto de tráfico de datos actual, asignar el puerto de gestión a un namespace de red de gestión habría funcionado igual de bien sin la necesidad de una construcción VRF. Entrar a través del puerto de gestión pondría automáticamente al usuario que está usando SSH para acceder al nodo en el namespace de gestión también. Hasta ahora, todo bien. Los namespaces de red parecen hacer el trabajo bien.

Sin embargo, los administradores de red están acostumbrados a ejecutar comandos ping y traceroute, mirando tablas de enrutamiento y demás, todo en el contexto del VRF del tráfico de datos, no del VRF de gestión. Para hacer esto con namespaces de red requeriría que conscientemente salten de su namespace al namespace de tráfico de datos vía, digamos, el comando `ip netns exec`. Esto es simplemente engorroso y propenso a errores. Los VRFs permiten a los administradores lograr sus tareas de networking tan fácilmente como en routers tradicionales, sin la posibilidad de errores y sin imponer una carga onerosa en un administrador de red ya sobrecargado.

Con la implementación de una construcción VRF verdadera, los operadores de red pueden ejecutar ping y traceroute para VRFs específicos vía la opción de interfaz tradicional (la opción -I para ping o la opción -i para traceroute). Esto es porque la implementación VRF en el kernel de Linux actúa como una interfaz virtual permitiendo que todos los comandos que se vinculan a una interfaz trabajen automáticamente en el contexto de un VRF sin requerir cambios. Linux soporta la noción de una interfaz maestra asociada con una interfaz que gobierna el comportamiento de reenvío de paquetes de una interfaz. Por ejemplo, las interfaces individuales que conforman un bond (o canal de puerto para aquellos más familiarizados con ese nombre) son esclavas de la interfaz maestra que es el bond. El VRF usa esta misma construcción para proporcionar las tablas de enrutamiento apropiadas y demás, tan pronto como un proceso se vincula a la interfaz VRF.

El siguiente problema que enfrentan los namespaces de red en el contexto de VRF es el soporte para lo que se llama filtrado de rutas entre VRFs. Un recurso compartido debe ser a menudo alcanzable desde múltiples VRFs. En tales casos, un administrador agrega manualmente rutas ("las filtra", en otras palabras) en un VRF que alcanza a otro VRF. También es común tener un VRF global o de internet que abarca la tabla de enrutamiento para alcanzar entidades fuera de un VRF dado si no hay coincidencia para una ruta dentro de ese VRF. Filtrar rutas a través de namespaces implica una contorsión usando interfaces Ethernet virtuales, lo que hace la resolución de problemas difícil y la construcción general más desafiante para que un administrador la siga.

Por estas razones entre otras, se agregó una construcción separada específicamente dirigida a abordar VRFs al kernel de Linux. Los VRFs son utilizables desde la versión 4.14 del kernel.

## Interfaces Ethernet Virtuales

Una interfaz en un netns debe usar una conexión externa para enviar o recibir un paquete de una interfaz en un netns diferente en el mismo sistema físico. Linux proporciona una construcción de interfaz virtual llamada veth, para Ethernet virtual, para permitir comunicación fuera de un netns. Los veths siempre se crean en pares. Lo que entra en un extremo de un veth automáticamente sale por el otro extremo. El siguiente fragmento muestra la creación de veth en pares:

```bash
$ sudo ip link add veth1 type veth
$ ip -br link show type veth
veth0@veth1    DOWN    c2:9c:96:5c:fa:bf <BROADCAST,MULTICAST,M-DOWN>
veth1@veth0    DOWN    8a:69:f2:c9:76:e7 <BROADCAST,MULTICAST,M-DOWN>
```

Así, para permitir comunicación desde dentro de un netns hacia el exterior, pones un extremo del veth en el netns, y el otro extremo en donde quieras que vaya la comunicación externa. Por ejemplo, cuando creas un contenedor vía el comando docker, se crea un par veth con un extremo dentro del netns del contenedor creado y el otro extremo en el netns por defecto o host. De esta manera puedes establecer comunicación entre un contenedor y un mundo exterior. La Figura 7-1 ilustra tal uso de veth en Linux. NS1 y NS2 son namespaces de red separados con una interfaz veth habilitando comunicación entre ellos.

**Figura 7-1. Interfaces veth en Linux**

```
┌─────────┐                    ┌─────────┐
│   NS1   │                    │   NS2   │
│  veth0  │────────────────────│  veth1  │
└─────────┘                    └─────────┘
```

La interfaz de red más común creada dentro de un contenedor, al menos en Docker, es una interfaz veth, especialmente cuando se usa con la red bridge por defecto de Docker. Una manera simple de verificar el tipo de la interfaz en un contenedor es ejecutar el comando `ip -d link show`. Algunos contenedores mínimos como alpine no soportan la opción -d para `ip link show`. En tales casos, si puedes usar el comando nsenter, puedes hacer lo siguiente (asumiendo que el nombre del contenedor que quieres inspeccionar es "container1"):

```bash
$ sudo nsenter -t `docker inspect --format '{{.State.Pid}}' container1` -n ip -d link show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN ...
    default qlen 1
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00 promiscuity ...
17: eth0@if18: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue ...
    link/ether 02:42:ac:11:00:02 brd ff:ff:ff:ff:ff:ff link-netnsid 0 ...
    veth addrgenmode eui64
$
```

Puedes ver que eth0 es de tipo veth.¹ Esta interfaz veth tiene un ifindex² de 17 y la otra interfaz veth de este par está en el ifindex 18, como se muestra por @if18 en la información de la interfaz. Si examinas la salida de `ip link show` en el host, ves lo siguiente:

```bash
$ ip -d link show
...
4: docker0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ... state UP ...
    link/ether 02:42:f5:4c:09:f4 brd ff:ff:ff:ff:ff:ff promiscuity 0
    bridge forward_delay 1500 hello_time 200 max_age 2000 ...
    32768 vlan_filtering 0 vlan_protocol 802.1Q addrgenmode eui64
18: vethcd16cb7@if17: <BROADCAST,MULTICAST,UP,LOWER_UP> ... master docker0 ...
    link/ether ba:66:d1:d2:70:df brd ff:ff:ff:ff:ff:ff link-netnsid 0 ...
    veth
    bridge_slave state forwarding priority 32 cost 2 hairpin off ...
```

vethcd16cb7 es la interfaz veth con un ifindex de 18, y es un miembro del bridge docker0.

## Redes de Contenedores: Profundizando

Las redes de contenedores tienen cuatro modos de operación:

1. Sin red
2. Red de host
3. Red de host único
4. Red multi-host

El primer modo se usa cuando un contenedor no tiene deseo de comunicarse con el mundo exterior y por tanto no tiene conectividad de red de ningún tipo. No hay razón para decir más sobre este modo en este capítulo.

En el segundo modo, el contenedor comparte el namespace de red con el SO host. En otras palabras, el contenedor ve todo lo que el host ve sin aislamiento. El beneficio de esto es que el rendimiento de red es casi el mismo que el rendimiento de red del SO host, porque no hay sobrecargas entre el contenedor y el mundo exterior. Cuando se ejecuta en modo privilegiado, el contenedor puede modificar el estado de red del sistema operativo host como tabla de enrutamiento, tabla MAC, estado de interfaz, etc. FRR, la suite de enrutamiento de código abierto, cuando se ejecuta como contenedor en un servidor, ejecuta en modo privilegiado, permitiendo que el enrutamiento sea proporcionado como servicio contenerizado en un servidor. Esto ayuda, por ejemplo, a usuarios que despliegan todas las aplicaciones como contenedores y prefieren no hacer una excepción solo para el enrutamiento. Mesos, el software de gestión de cluster de cómputo basado en contenedores, también usa networking de host como el tipo de red por defecto. La principal desventaja de este modo es que los contenedores comparten el estado de red, haciendo así difícil tener dos contenedores usando el mismo número de puerto TCP/UDP para comunicarse con el mundo exterior.

La red de host único es la red por defecto proporcionada por Docker. En este modo, los contenedores ejecutándose en el mismo host pueden comunicarse entre sí además de comunicarse con el mundo exterior. Discutimos esto en más detalle en las siguientes secciones.

En el modo final, la red de contenedores multi-host permite a contenedores ejecutándose en diferentes servidores comunicarse entre sí. Discutimos este modelo también en más detalle, después de discutir el modelo de red de host único.

### Redes de Contenedores de Host Único

En esta sección, examinamos las dos maneras comunes en que los contenedores ejecutándose en el mismo host pueden comunicarse entre sí y con el mundo exterior.

#### BRIDGE

Cuando un servicio Docker se instancia por primera vez, crea un dispositivo docker0, que es un bridge de Linux. Cuando se crean nuevos contenedores vía el comando `docker run` sin especificar una opción de red, Docker crea un par de interfaces veth, asigna una de ellas al netns del contenedor, y conecta la otra al bridge docker0. Los contenedores adicionales creados de manera similar tienen el mismo comportamiento. Así, múltiples contenedores creados en el host pueden comunicarse entre sí porque un extremo de las interfaces veth en cada uno de estos contenedores está conectado al bridge docker0, como se ilustra en la Figura 7-2.

**Figura 7-2. Bridge docker0 como red por defecto para contenedores**

```
┌─────────────┐      ┌─────────────┐
│ Container1  │      │ Container2  │
│    veth0    │      │    veth0    │
└──────┬──────┘      └──────┬──────┘
       │                    │
     veth1                veth1
       │                    │
       └────────┬───────────┘
              docker0
```

Docker usa una subred por defecto de 172.17.0.0/16 para el bridge docker0. Asigna la dirección 172.17.0.1 al bridge mismo. Cuando se levanta un contenedor que tiene una interfaz de red asociada con el bridge docker0, Docker automáticamente asigna una dirección IP no usada de la subred docker0, 172.17.0.0/16, al contenedor. Docker también agrega una ruta por defecto en el namespace del contenedor que especifica el siguiente salto como la dirección IP de docker0, 172.17.0.1. Docker por defecto también configura cualquier paquete del bridge destinado al mundo exterior para que sea sometido a NAT de manera que múltiples contenedores puedan compartir una sola IP de host para comunicarse con entidades distintas al host.

La Figura 7-3 muestra la secuencia de acciones en que container1 quiere comunicarse con un servidor web externo. Tanto el host ejecutando el contenedor Docker como el servidor web están en la red 192.168.0.0/24, Docker está en 192.168.0.23, y el servidor web está en 192.168.1.2.

**Figura 7-3. Comunicación externa vía docker0**

```
┌─────────────────────────────────────────────────────────┐
│                     Server1                             │
│  ┌─────────────┐  ┌─────────────┐                      │
│  │ Container1  │  │ Container2  │        User           │
│  │  172.17.0.2 │  │  172.17.0.3 │                      │
│  └──────┬──────┘  └──────┬──────┘                      │
│         │1               │                User         │
├─────────┼────────────────┼─────────────────────────────┤
│         ▼                │                Kernel       │
│      ┌──────────────────────┐                          │
│      │      docker0         │                          │
│      └──────────┬───────────┘                          │
│                 │2                                     │
│                 ▼                                      │
│             ┌───────┐                                  │
│             │  NAT  │               Server1            │
│             └───┬───┘                                  │
└─────────────────┼──────────────────────────────────────┘
         192.168.0.23 │3
              192.168.0.1 ▼        192.168.1.1    192.168.1.2
        ┌─────────────────┐ ──────► ┌─────────────────┐
        │  ●●●●●●●●●●●●●  │         │  ████████████   │ 🌐
        │  ●●●●●●●●●●●●●  │         │  ████████████   │
        └─────────────────┘    4    └─────────────────┘
```

1. Como la dirección 192.168.1.2 está fuera de la subred de Container1 de 172.17.0.5/16, envía el paquete a su gateway por defecto configurado, que es 172.17.0.1, como parte del enrutamiento normal.

2. La pila del kernel de Linux recibe este paquete, hace una búsqueda de ruta, y decide que el paquete está destinado a su gateway por defecto, que es 192.168.0.1, un router externo.

3. Docker ha configurado las reglas de iptables de manera que cualquier comunicación desde docker0 al mundo exterior sea sometida a NAT. Por tanto, el puerto fuente y la dirección IP fuente del paquete son modificados antes de ser enviados al router externo.

4. El router externo enruta el paquete al servidor web.

El Ejemplo 7-1 muestra la salida de iptables.

**Ejemplo 7-1. Salida de iptables mostrando NAT realizado en bridge Docker**

```bash
$ sudo iptables -L -t nat
Chain PREROUTING (policy ACCEPT)
target     prot opt source        destination
DOCKER     all  --  anywhere      anywhere     ADDRTYPE match dst-type LOCAL

Chain INPUT (policy ACCEPT)
target     prot opt source        destination

Chain OUTPUT (policy ACCEPT)
target     prot opt source        destination
DOCKER     all  --  anywhere     !localhost/8  ADDRTYPE match dst-type LOCAL

Chain POSTROUTING (policy ACCEPT)
target     prot opt source        destination
MASQUERADE all  --  172.17.0.0/16 anywhere     ① 

Chain DOCKER (2 references)
target     prot opt source        destination
RETURN     all  --  anywhere      anywhere
$
```

① Esta línea indica la acción NAT post-enrutamiento. Esta línea indica que los paquetes con la dirección fuente coincidiendo con la subred 172.17.0.0/16 y destinados a cualquier otro destino, local o de otra manera, deben ser NAT'd. Masquerade es el módulo de iptables que realiza NAT, entre otras cosas.

Si un contenedor quiere comunicarse con otro contenedor asociado con el mismo bridge, el bridge docker0 puentea el tráfico al contenedor apropiado.

Los contenedores conectados a la misma red, docker0 por ejemplo, pueden comunicarse entre sí por defecto. Sin embargo, los contenedores conectados a otras redes en el mismo host no pueden comunicarse entre sí por defecto. Por ejemplo, si creamos otro bridge llamado docker1 (vía `docker network create docker1`) y creamos un Container3 conectado a él, Container1 conectado a docker0 no puede hablar con Container3 por defecto.

Aunque el modo bridge se usa comúnmente como modo de host único, verás en una sección posterior cómo, cuando se combina con un daemon de enrutamiento en el SO host, también podemos usarlo para comunicación de contenedores multi-host.

#### MACVLAN

Como alternativa al uso de un bridge para comunicación de contenedores de host único, puedes usar un Macvlan, una interfaz de red virtual L2 asociada con una interfaz física. El driver del kernel asigna a cada interfaz Macvlan una dirección MAC única.³ El kernel entrega un paquete entrante a la interfaz Macvlan cuya dirección MAC coincide con la dirección MAC de destino del paquete, y por tanto al contenedor correcto.

La Figura 7-4(a) muestra la red Macvlan a la que los contenedores están conectados, y la red Macvlan misma está directamente conectada a una interfaz física. Los contenedores asociados con la red Macvlan necesitan ser asignados direcciones IP en una subred asociada con la interfaz upstream. En la figura, el router upstream asume que la interfaz está en la subred 192.168.0.0/24 con su propia interfaz siendo asignada la dirección 192.168.0.1. El host es asignado la dirección 192.168.0.101/24, y los contenedores son asignados las direcciones 192.168.0.128 y 192.168.0.129.

**Figura 7-4. Contenedores usando Macvlan como los ve el kernel de Linux**

```
┌─────────────────────────────────────────────────────────────┐
│                        Server1                              │
│  ┌─────────────┐  ┌─────────────┐                          │
│  │ Container1  │  │ Container2  │        Server1           │
│  │ Container2  │  │ Container2  │                          │
│  │192.168.0.128│  │192.168.0.129│                          │
│  └──────┬──────┘  └──────┬──────┘                          │
├─────────┼──User──────────┼─────────────────────────────────┤
│         │                │                Kernel           │
│      ┌──┼────────────────┼──┐                              │
│      │  │    Macvlan     │  │                              │
│      └──┼────────────────┼──┘                              │
└─────────┼────────────────┼─────────────────────────────────┘
    192.168.0.101/24      192.168.0.101/24
  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
  │ Container1      │    │ Container1      │    │ Container1      │
  │ 192.168.0.128/24│    │ 192.168.0.128/24│    │ 192.168.0.128/24│
  └─────────────────┘    └─────────────────┘    └─────────────────┘
  │ Container2      │    │ Container2      │    │ Container2      │
  │ 192.168.0.129/24│    │ 192.168.0.129/24│    │ 192.168.0.129/24│
  └─────────────────┘    └─────────────────┘    └─────────────────┘
        192.168.0.1/24         192.168.0.1/24         192.168.0.1/24
  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
  │  ●●●●●●●●●●●●●  │    │  ●●●●●●●●●●●●●  │    │  ●●●●●●●●●●●●●  │
  │  ●●●●●●●●●●●●●  │    │  ●●●●●●●●●●●●●  │    │  ●●●●●●●●●●●●●  │
  └─────────────────┘    └─────────────────┘    └─────────────────┘

(a) Macvlan Driver in Linux Kernel  (b) Macvlan Driver VEPA Mode Logical View  (c) Macvlan Driver Bridge Mode Logical View
```

Esta convención de direccionamiento plantea la primera consideración en el uso de interfaces Macvlan. Por defecto, Docker asigna la dirección IP cuando se levanta un contenedor. Para evitar conflictos de direcciones IP con cualquier otro no-contenedor en la misma red upstream, necesitas proporcionar a Docker con un rango que no será usado por el asignador de direcciones IP del dispositivo upstream (típicamente un servidor Dynamic Host Configuration Protocol [DHCP]) o asignar manualmente la dirección IP cuando cada contenedor se levanta. Desafortunadamente, no hay un método fácil, precompilado para permitir que la interfaz del contenedor solicite una asignación de dirección usando DHCP al router upstream. Necesitarás usar un driver de plugin de terceros o implementar tu propio módulo de Gestión de Direcciones IP (IPAM) para manejar tales escenarios.

Afortunadamente, el comando `docker network create` resuelve parte del problema. Su opción `--ip-range` hace que Docker use un rango más pequeño dentro de la subred para asignar la dirección IP a los contenedores. El siguiente es un comando de ejemplo:

```bash
$ docker network create -d macvlan \
    --subnet=192.168.0.0/24 \
    --ip-range=192.168.0.128/25 \
    --gateway=192.168.0.1 \
    --aux-address="my-router=192.168.0.129" \
    -o parent=eth1 macv
```

Aunque el host y los contenedores están en la misma subred y ejecutan en el mismo kernel de Linux, no pueden hacer ping entre sí directamente. Las Figuras 7-4(b) y (c) muestran el comportamiento real de un Macvlan. Para hacer ping al host en el que se está ejecutando, el paquete debe subir al dispositivo upstream, el router, y luego volver. Esto se llama hairpinning. Como se muestra en la Figura 7-4(b), incluso los contenedores conectados al mismo dispositivo Macvlan no pueden hacer ping entre sí directamente. Esto se llama el modo VEPA⁴ del driver Macvlan.

Por defecto, Docker crea una red Macvlan en un modo diferente llamado modo bridge, mostrado en la Figura 7-4(c). En modo bridge, los contenedores conectados al mismo Macvlan pueden hablar entre sí directamente sin hairpinning. Sin embargo, comunicarse con el host mismo aún requiere hairpinning.

La Figura 7-5 compara el reenvío de paquetes en un bridge regular versus Macvlan en modo VEPA. El beneficio principal de una red Macvlan en modo VEPA sobre un bridge es mejor rendimiento. La interfaz del Macvlan se asienta directamente en la interfaz física asociada con ella. A diferencia de un bridge, no se requiere procesamiento adicional para entregar un paquete de un extremo de una interfaz veth al otro extremo, de ahí a un bridge, y luego a la interfaz física en su camino de salida. Además, no se realiza NAT en este modelo. Cada contenedor tiene una dirección IP externamente alcanzable. Sin embargo, si los contenedores en el mismo host necesitan comunicarse entre sí, poner la interfaz Macvlan en modo bridge es más eficiente porque previene que el tráfico sea hairpinned para comunicarse entre sí.

**Figura 7-5. Flujo de paquetes en bridge versus Macvlan**

```
TX: Veth in Container              TX: Macvlan in Container
        ▼                                 ▼
TX: Veth in Host Namespace         TX: Physical Interface
        ▼                                 ▼
    RX: Bridge              
        ▼                    
TX: Physical Interface             

(a) Packet Flow through veth and    (b) Packet Flow through Macvlan
    bridge in Linux kernel              (VEPA) in Linux kernel
```

Hay una advertencia cuando se usa un dispositivo Macvlan. La mayoría de las NICs aceptan solo 512 o así direcciones MAC como sus propias direcciones. Más allá de eso, la NIC debe ser puesta en el modo promiscuo de menor rendimiento. Así que asegúrate de no desbordar el filtro de direcciones MAC de las NICs con demasiadas direcciones MAC de contenedores.

### Redes de Contenedores Multi-Host

Hasta ahora, consideramos la comunicación de contenedores restringida a un solo host. En esta sección, vemos cómo funciona la comunicación de contenedores multi-host. Cuando consideras la comunicación de contenedores multi-host, necesitas abordar las siguientes preguntas:

- ¿Están los contenedores conectados en L2 o L3?
- ¿Cómo se maneja la gestión de direcciones cuando los contenedores están esparcidos a través de múltiples hosts?
- ¿Cuáles son las varias implicaciones de las opciones disponibles?

Los Macvlans, discutidos anteriormente, pueden proporcionar una respuesta de networking de contenedores multi-host L2. En esta sección, consideramos dos más.

#### RED OVERLAY

Docker define un tipo de red llamado overlay para conectividad multi-host. Aunque la documentación no lo hace explícito, la red overlay usada es VXLAN, que estudiamos en el Capítulo 6. Esta es una red L2. En otras palabras, los contenedores esparcidos a través de los hosts están en la misma subred. En tal escenario, coordinar asignaciones de direcciones IP para la misma subred a través de hosts ya no es tan simple como el daemon Docker local asignando la dirección en el levantamiento del contenedor. Por tanto, Docker requiere la funcionalidad Swarm cuando se crea una red overlay. Swarm es el plano de control Docker que maneja la Gestión de Direcciones IP (IPAM) a través de múltiples hosts, proporciona abstracción de servicios, etc.

Hay otras soluciones overlay, como Weave y Flannel, que podemos usar con contenedores en lugar del overlay de Docker. Cada una de estas tiene su propio agente específico (Swarm es específico para el overlay de Docker) que sincroniza información de red como asignación de direcciones IP a través de múltiples nodos. Todas ellas usan alguna forma de un almacén de clave/valor distribuido para almacenar la información de coordinación.⁵

La Figura 7-6 muestra cómo todo está conectado en el plano de datos; es decir, desde la perspectiva del reenvío de paquetes. Los contenedores en los dos servidores diferentes pertenecen todos a la misma subred, 172.17.0.0/24. Server 1 tiene una dirección IP VTEP de 192.168.0.23, mientras que la IP VTEP del Server 2 es 192.168.10.41. Los routers habrán intercambiado información de enrutamiento de manera que todos los routers sepan cómo alcanzar las subredes 192.168.0.0/24 y 192.168.10.0/24. Así que un paquete encapsulado VXLAN del Server 1 al Server 2 sería enrutable a través de la red mostrada.

**Figura 7-6. Red overlay con contenedores**

```
┌─────────────────────────────────┐    ┌─────────────────────────────────┐
│            Server1              │    │            Server2              │
│  ┌─────────┐  ┌─────────┐      │    │  ┌─────────┐  ┌─────────┐      │
│  │Container│  │Container│      │    │  │Container│  │Container│      │
│  │  1      │  │    2    │      │    │  │    1    │  │    2    │      │
│  │172.17.0.│  │172.17.0.│      │    │  │172.17.0.│  │172.17.0.│      │
│  │    2    │  │    3    │ User │    │  │    3    │  │    4    │ User │
│  └─────────┘  └─────────┘      │    │  └─────────┘  └─────────┘      │
├─────────────────────────────────┤    ├─────────────────────────────────┤
│          Kernel                 │    │          Kernel                 │
│      ┌───────────┐ VXLAN Tunnel │....│ ┌───────────┐                  │
│      │  docker0  │ ................. │ │  docker0  │                  │
│      └───────────┘              │    │ └───────────┘                  │
│  ┌───────────────────┐          │    │ ┌───────────────────┐          │
│  │ docker_gwbridge   │          │    │ │ docker_gwbridge   │          │
│  └───────────────────┘          │    │ └───────────────────┘          │
└─────────────────────────────────┘    └─────────────────────────────────┘
         192.168.0.23                           192.168.10.41
              │                                       │
        192.168.0.1                             192.168.10.1
      ┌─────────────────┐                   ┌─────────────────┐
      │  ●●●●●●●●●●●●●  │                   │  ●●●●●●●●●●●●●  │
      │  ●●●●●●●●●●●●●  │                   │  ●●●●●●●●●●●●●  │
      └─────────────────┘                   └─────────────────┘
              │                                       │
              └───────────┐         ┌─────────────────┘
                          │         │
                      ┌─────────────────┐  ┌─────────────────┐
                      │  ●●●●●●●●●●●●●  │  │  ●●●●●●●●●●●●●  │
                      │  ●●●●●●●●●●●●●  │  │  ●●●●●●●●●●●●●  │
                      └─────────────────┘  └─────────────────┘
```

Desde la perspectiva del contenedor, una interfaz veth conectada a un bridge de Linux funciona tal como en una red bridge de host único. Sin embargo, bajo las cubiertas, la red overlay también crea un túnel VXLAN entre los nodos en la red. El túnel VXLAN está conectado al bridge (típicamente docker0) al que los veths están conectados. Cada nodo que se une en Swarm (o Flannel o Weave) tiene un túnel VXLAN creado y conectado al bridge para permitir que los paquetes hagan túnel a través de la red underlay.

Cuando se usa networking overlay, Docker configura dos interfaces dentro de un contenedor. Una es para la comunicación entre contenedores en la misma subred usando el overlay. La otra se comunica con el mundo exterior. Esta nueva interfaz también es un veth, pero está conectada a un bridge diferente llamado docker_gwbridge. También obtiene su propia subred IP. La tabla de enrutamiento dentro de un contenedor se configura para usar la interfaz apropiada para cada forma de comunicación. Examinemos esto. Considera la siguiente salida, que muestra una serie de comandos ejecutados y sus salidas resultantes. Para hacer que la salida quepa en el formato para este libro, recortamos las columnas y texto que son irrelevantes para esta discusión usando el carácter de elipsis (...):

```bash
$ docker network create -d overlay --subnet=172.16.86.0/24 \
    --gateway=172.16.86.1 --attachable overlay ①
kjq9b3psbrvtxdaxnxvp1j52y
$ docker run --rm -itd --network overlay --name test1 alpine ②
e02b42e392c05e8d0a34597df7f10687f9afccd597d75f14781c4e787020145c
$ docker attach test1
/ # ip route show ③
default via 172.19.0.1 dev eth1
172.16.86.0/24 dev eth0 scope link src 172.16.86.2
172.19.0.0/16 dev eth1 scope link src 172.19.0.3
/ # read escape sequence
$ sudo nsenter -t `docker inspect --format '{{.State.Pid}}' test1` -n ip -d link show ④
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state ...
    default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00 ...
    numtxqueues 1 numrxqueues 1 gso_max_size 65536 gso_max_segs 65535
111: eth0@if112: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc ...
    link/ether 02:42:ac:10:56:02 brd ff:ff:ff:ff:ff:ff link-netnsid 0 ...
    veth addrgenmode eui64 numtxqueues 1 numrxqueues 1 ...
113: eth1@if114: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ...
    link/ether 02:42:ac:13:00:03 brd ff:ff:ff:ff:ff:ff link-netnsid 1 ...
    veth addrgenmode eui64 numtxqueues 1 numrxqueues 1 ...
$ ip link show veth71a0f27 ⑤
114: veth71a0f27@if113: <BROADCAST, ... master docker_gwbridge
    link/ether 12:8f:e7:bd:7b:92 brd ff:ff:ff:ff:ff:ff link-netnsid 4
```

① Creamos una nueva red del tipo "overlay."
② Creamos un nuevo contenedor y pedimos que use la red overlay recién creada.
③ Dentro del contenedor, vemos el contenido de la tabla de enrutamiento IP. Vemos que la tabla de enrutamiento tiene la ruta por defecto apuntando a 172.19.0.1 y la interfaz eth1.
④ Salimos del contenedor para ejecutar el comando desde el host porque el conjunto de comandos mínimo de alpine incluye una versión limitada del conjunto de comandos iproute2. Esta salida muestra que eth1 es un veth cuyo compañero tiene el ifindex 114 (eth1@if114).
⑤ La salida del comando `ip link show veth71a0f27` muestra que este veth es el que tiene el ifindex 114. También muestra la interfaz maestra para este veth es docker_gwbridge; en otras palabras, esta interfaz es parte del bridge docker_gwbridge.

Los paquetes que pasan por docker_gwbridge son sometidos a NAT por defecto, tal como en el caso del bridge docker0. Aunque es posible cambiar la subred IP por defecto usada por docker_gwbridge, no parece posible cambiar el tipo a ser algo distinto a un bridge de Linux en Docker versión 18.09.4.

#### ENRUTAMIENTO DIRECTO

Una alternativa a una solución overlay es usar enrutamiento, una solución L3. Esta solución usa un driver de red de contenedores de host único, típicamente el driver bridge, para construir contenedores de múltiples hosts que luego se conectan vía enrutamiento. El NAT para la subred bridge debe ser desactivado para usar esta solución. Un daemon de enrutamiento (digamos ospf o bgp de FRR) ejecutándose en los servidores individuales anuncia las direcciones de contenedores individuales o la subred bridge.

### SUPRIMIENDO NAT EN DOCKER

Para desactivar NAT, crea un archivo daemon.json en el directorio /etc/docker conteniendo el siguiente fragmento:

```json
{
    "ip-masq": false
}
```

Reinicia docker vía `systemctl restart docker` y la línea masquerade de la salida de iptables (descrita en el Ejemplo 7-1) habrá desaparecido. Si esto no sucede, podrías necesitar reiniciar el servidor.

Para el caso de anunciar solo la subred bridge, cuando el primer contenedor se conecta al bridge, la ruta de subred se anuncia, y cuando el último contenedor conectado al bridge termina, la ruta de subred se retira. Esto sucede automáticamente usando la lógica de anuncio de enrutamiento existente porque el bridge mueve su estado de interfaz a up cuando el primer contenedor se levanta y se conecta al bridge, y el bridge mueve su estado de interfaz a down cuando el último contenedor conectado al bridge termina.

Drivers como Calico siguen este modelo. También proporcionan características adicionales, como asegurar que las políticas se apliquen independientemente de dónde se instancie un contenedor.

Kube-router es otra solución que podemos desplegar con Kubernetes para proporcionar una solución de enrutamiento directo para conectividad de contenedores multi-host.

La Figura 7-7 muestra esta solución. Nota cómo esto se ve muy parecido a la arquitectura de la Figura 7-3, excepto que no hay NAT en esta solución y hay un daemon de enrutamiento que está anunciando la ruta del contenedor. Si el daemon de enrutamiento usado es un daemon independiente como FRR, la única ruta que puede ser anunciada sin código adicional es la ruta de subred bridge. Cuando el daemon de enrutamiento es parte de la solución del driver, como con Kube-router o Calico, las direcciones de contenedores individuales pueden ser anunciadas.

**Figura 7-7. Enrutamiento para networking de contenedores multi-host**

```
┌─────────────────────────────────┐    ┌─────────────────────────────────┐
│            Server1              │    │            Server2              │
│  ┌─────────┐  ┌─────────┐      │    │  ┌─────────┐  ┌─────────┐      │
│  │Container│  │Container│      │    │  │Container│  │Container│      │
│  │    1    │  │    2    │      │    │  │    1    │  │    2    │      │
│  │10.0.1.20│  │10.0.1.27│      │    │  │10.0.2.5 │  │10.0.2.13│      │
│  └─────────┘  └─────────┘      │    │  └─────────┘  └─────────┘      │
│                                │    │                                │
│ ┌─────────────┐ User            │    │ ┌─────────────┐ User            │
│ │Routing Daemon│                │    │ │Routing Daemon│                │
│ └─────────────┘                │    │ └─────────────┘                │
├─────────────────────────────────┤    ├─────────────────────────────────┤
│          Kernel                 │    │          Kernel                 │
│      ┌───────────┐              │    │      ┌───────────┐              │
│      │  docker0  │              │    │      │  docker0  │              │
│      └───────────┘              │    │      └───────────┘              │
└─────────────────────────────────┘    └─────────────────────────────────┘
         192.168.0.23                           192.168.10.41
              │                                       │
        192.168.0.1                             192.168.10.1
      ┌─────────────────┐                   ┌─────────────────┐
      │  ●●●●●●●●●●●●●  │                   │  ●●●●●●●●●●●●●  │
      │  ●●●●●●●●●●●●●  │                   │  ●●●●●●●●●●●●●  │
      └─────────────────┘                   └─────────────────┘
              │                                       │
              └───────────┐         ┌─────────────────┘
                          │         │
                      ┌─────────────────┐  ┌─────────────────┐
                      │  ●●●●●●●●●●●●●  │  │  ●●●●●●●●●●●●●  │
                      │  ●●●●●●●●●●●●●  │  │  ●●●●●●●●●●●●●  │
                      └─────────────────┘  └─────────────────┘
```

La única desventaja de esta solución es la incapacidad de asignar direcciones IP de la misma subred a través de múltiples nodos.

## Comparando Diferentes Soluciones de Red de Contenedores

Con tantas opciones posibles, ¿cuáles son algunas cosas a considerar antes de decidir sobre una solución? Basado solo en números de rendimiento, mi recomendación es evitar cualquier solución overlay. Los números de rendimiento que vi a finales de 2018 indicaron que el driver de red overlay tenía rendimiento terrible en comparación con los otros drivers. Esto incluye cualquier tipo de overlay, incluyendo Weave y Flannel, no solo el overlay de Docker.

A continuación, considera Macvlan versus un bridge de Linux con respecto al flujo de paquetes en el kernel de Linux, como se muestra en la Figura 7-5. Como se discutió anteriormente, hay procesamiento adicional involucrado en el caso veth/bridge que no está presente en el caso Macvlan. Además, estos paquetes son NAT'd a menos que lo deshabilites explícitamente. Cuando un bridge se usa en conjunto con un daemon de enrutamiento para hacer networking multi-host, NAT no se usa.

Los dispositivos Macvlan no tienen búsqueda de tabla de enrutamiento, y en modo VEPA, no hay búsqueda de tabla MAC, aprendizaje, o cualquiera de las sobrecargas impuestas por el bridge de Linux. Sin embargo, Macvlan aumenta la complejidad de la asignación de direcciones DHCP, debido a la presencia de múltiples maestros IPAM (servidor DHCP para los hosts y el IPAM DHCP para contenedores). Si puedes superar estos problemas en tu despliegue, el rendimiento de Macvlan con modo VEPA es el mejor para networking de contenedores de host único. Para networking de contenedores multi-host, el bridge de Linux con daemon de enrutamiento ofrece el mejor rendimiento y es el más ubicuo. Kubernetes también prefiere el uso del bridge de Linux. Veremos los requisitos de Kubernetes a continuación.

### INTERFACES DE RED DE CONTENEDORES

Discutimos cómo el bridge Docker asigna automáticamente una dirección IP a un contenedor recién levantado. En muchos casos, soluciones más sofisticadas podrían ser requeridas para configurar interfaces de red de contenedores. Dos ejemplos de configuraciones de interfaz de red que son más sofisticadas que la por defecto son Calico y Flannel. Para soportar estas extensiones, Docker y otros runtimes de contenedores proporcionan la capacidad de agregar plugins de red que proporcionan funcionalidad como gestión de direcciones IP.

Dos modelos populares y competidores para proporcionar plugins de red son Container Network Model (CNM) y Container Network Interface (CNI). De estos, CNI parece haber ganado el día. Kubernetes depende de CNI, que también es ahora una iniciativa de Cloud Native Computing Foundation (CNCF). CNCF es la organización principal que proporciona los componentes críticos del panorama de contenedores y microservicios.

Las discusiones de CNI están más allá del alcance de este libro. El CNI bridge por defecto con una suite de enrutamiento proporciona una solución de networking de contenedores de alto rendimiento, especialmente para Kubernetes.

## Networking de Kubernetes

A la fecha de esta escritura, Kubernetes es la manera más popular de desplegar microservicios usando contenedores.

Primero algo de terminología. En Kubernetes, dos términos importantes son pod y servicio. Un pod es un conjunto de contenedores que siempre se levantan y programan para ejecución juntos. Los contenedores en un pod también comparten el mismo namespace de Linux y cgroup. Un pod es efímero; así, comunicarse con un pod directamente no es la práctica recomendada en Kubernetes. En su lugar, un conjunto de pods proporciona un servicio, el microservicio presumiblemente, y el servicio tiene un nombre y una dirección IP. Las entidades externas al servicio acceden al servicio vía su nombre y dirección IP. Por ejemplo, puedes usar DNS para balancear carga a través de los pods o alternativamente usar un mecanismo como iptables de Linux o IP Virtual Server (IPVS) para balancear carga del acceso al servicio a través de los pods proporcionando el servicio. Kubernetes también puede monitorear el estado de los pods y la carga de acceso entrante y usar esto para levantar más pods en caso de cargas altas o apagar pods en caso de carga más ligera o reemplazar un pod fallido.

Kubernetes impone las siguientes restricciones para comunicación pod-a-pod o pod-a-host (ver Kubernetes Networking):

- Todos los contenedores deberían poder comunicarse con todos los otros contenedores en el pod sin el uso de NAT.
- Todos los contenedores en cualquier pod deberían poder comunicarse con cualquiera de los hosts, y viceversa, sin usar NAT.
- La dirección IP de un contenedor es la misma ya sea que la mires desde dentro del pod o fuera. En otras palabras, no NAT fuera de un pod.

Un bridge de Linux en conjunto con un daemon de enrutamiento sirve bien estos requisitos.

Kubernetes también tiene un daemon de enrutamiento, Kube-router, como parte de su paquete. Como se cita en su sitio web, "Uno de los principios de diseño clave de Kube-router es usar la pila de networking estándar de Linux y el conjunto de herramientas. No hay overlays o polvo de hadas SDN, sino solo buen networking tradicional de Linux. Así que es mucho más liviano." Kube-router usa BGP para anunciar la alcanzabilidad de direcciones de contenedores y usa IPVS para proporcionar balanceo de carga. He escuchado de gente usando rutas estáticas, también, en lugar de una suite de enrutamiento en ciertos escenarios más simples.

Cuando se accede a la dirección IP virtual del servicio, el balanceador de carga en forma de IPVS o iptables asegura que las solicitudes sean balanceadas a un pod específico reescribiendo la dirección IP de destino desde la dirección IP del servicio a la dirección IP del pod específico. El balanceador de carga, por supuesto, asegura que todo el tráfico posterior para el servicio del nodo sea enrutado al mismo pod. Así, las restricciones básicas de comunicación impuestas por Kubernetes para comunicación pod-a-pod o pod-a-host cubren el caso para comunicación de entidad externa a servicio, también.

Como estudiamos bajo networking de contenedores, el uso de overlays en Kubernetes no es una solución de rendimiento. Usar el bridge por defecto con un modelo enrutado es la ruta más simple y de mayor rendimiento (juego de palabras intencional).

## Resumen

Cubrimos varios aspectos del networking de contenedores porque los microservicios y contenedores son una parte integral del ecosistema nativo de la nube. Como administrador o ingeniero de red, esperamos que hayas visto los beneficios de usar el bridge por defecto de Linux y no NAT para permitir que los contenedores en el mismo host se comuniquen entre sí. El uso de un daemon de enrutamiento permite una extensión fácil de la mejor solución de host único a networking de contenedores multi-host. Esto habilita networking rápido y simple para Kubernetes. Además, el uso de construcciones básicas de Linux junto con enrutamiento permite la comunicación sin problemas entre contenedores, servidores bare-metal, y VMs. El enrutamiento nuevamente muestra por qué es una tecnología fundamental clave de centros de datos nativos de la nube y aplicaciones.

---

**Notas:**

1. Docker reescribe el nombre de la interfaz a eth0 para proporcionar la ilusión de un entorno de host bare-metal para la aplicación.

2. ifindex es la abreviación de índice de interfaz y es un ID único asignado a cada interfaz en una caja.

3. Docker genera la dirección MAC con los tres bytes superiores establecidos en 02:42:ac, que es un Identificador Organizacionalmente Único (OUI) no asignado.

4. Para Virtual Ethernet Port Aggregator, el estándar IEEE que definió este comportamiento.

5. Es bastante desconcertante para mí que ninguna de estas soluciones haya elegido implementar un plugin de relay DHCP y usar un servidor DHCP común para coordinar todo en lugar de usar un almacén de clave/valor.