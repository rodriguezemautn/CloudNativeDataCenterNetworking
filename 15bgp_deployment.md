# Capítulo 15. Desplegando BGP

*"Dime lo que necesitas, y te diré cómo vivir sin ello."*
—Scott Adams

Este capítulo profundiza en la administración del protocolo de enrutamiento BGP. El objetivo de este capítulo es ayudar a los ingenieros de red a configurar BGP en su red de centro de datos.

## Objetivos del Capítulo

Este capítulo debe ayudar a responder las siguientes preguntas:

• **¿Cuáles son los conceptos fundamentales de configuración de BGP?**
• **¿Cómo configuro BGP para una red Clos?**
• **¿Cómo funciona BGP no numerado?**
• **¿Cómo configuro BGP para emparejarse con speakers BGP en hosts como Kube-router?**
• **¿Cómo configuro BGP para salir graciosamente de la red durante mantenimiento programado?**

Este capítulo también debe ayudar al ingeniero de red a comparar y contrastar la administración de BGP entre varios stacks de enrutamiento. Asumo que has leído el Capítulo 14 o estás familiarizado con los conceptos presentados en ese capítulo.

---

## Conceptos Fundamentales de Configuración BGP

Comenzamos nuestro viaje estudiando los conceptos básicos de la configuración BGP. Consiste en las siguientes partes básicas:

### Configuración Global BGP
- **Configuración de router-id**
- **Configuración de vecinos (o peers)**
- **Definiciones de políticas de enrutamiento**
- **Configuración de temporizadores**

### Configuración Específica de Vecinos
- **Configuración de temporizadores no globales**
- **Configuración no específica de familia de direcciones**

### Configuración Específica de Familia de Direcciones
- **Activación específica de vecinos de AFI/SAFI**
- **Especificación de anuncio de rutas**
- **Aplicación de política de enrutamiento a vecinos específicos**

Parte de la complejidad de la configuración BGP es determinar cuál de las secciones contiene una perilla específica.

---

## Topología de Referencia

Para la discusión en este capítulo, utilizamos la topología del Capítulo 13, reproducida aquí en la Figura 15-1.

**Figura 15-1. Topologías Clos utilizadas para configuración BGP**

```
                    S11      S12      S1m
                 ┌─────┐  ┌─────┐  ┌─────┐
                 │     │  │     │  │     │
                 └─────┘  └─────┘  └─────┘
                    │  \    /│\    /  │
                    │   \  / │ \  /   │
                    │    \/  │  \/    │
                    │    /\  │  /\    │
                    │   /  \ │ /  \   │
                    │  /    \│/    \  │
                 ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐
                 │ L11 │  │ L12 │  │ L1n │  │ L1n │
                 └─────┘  └─────┘  └─────┘  └─────┘
                    │        │        │        │
              ┌─────────┐┌─────────┐┌─────────┐┌─────────┐
              │Servers  ││Servers  ││Servers  ││Servers  │
              └─────────┘└─────────┘└─────────┘└─────────┘

        (a) Red Clos de 2 Niveles de Muestra


         SS1        SS2        SSo
      ┌─────┐    ┌─────┐    ┌─────┐
      │     │    │     │    │     │
      └─────┘    └─────┘    └─────┘
         │ \       │ \       │ /
    ┌────┼──\──────┼──\──────┼──────────┐
    │    │   \     │   \     │          │
    │ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐   │
    │ │ S11 │ │ S12 │ │ S1m │ │ S21 │   │
    │ └─────┘ └─────┘ └─────┘ └─────┘   │
    │    │\     │\     │/     │/        │
    │    │ \    │ \   /│     /│         │
    │    │  \   │  \ / │    / │         │
    │    │   \  │   X  │   /  │         │
    │    │    \ │  / \ │  /   │         │
    │    │     \│ /   \│ /    │         │
    │ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐   │
    │ │ L11 │ │ L12 │ │ L1n │ │ L1n │   │
    │ └─────┘ └─────┘ └─────┘ └─────┘   │
    │    │        │        │        │   │
    │┌─────────┐┌─────────┐┌─────────┐┌─────────┐
    ││Servers  ││Servers  ││Servers  ││Servers  ││
    │└─────────┘└─────────┘└─────────┘└─────────┘│
    └─────────────────────────────────────────────┘

        (b) Red Clos de 3 Niveles de Muestra
```

Al igual que en el caso de OSPF en el Capítulo 13, consideramos cada uno de los siguientes casos, desde el más simple hasta el más complicado:

• **Configurar BGP para IPv4**
• **Configurar BGP para IPv6**
• **Configurar BGP con VRF**
• **Configurar BGP en el servidor**

Abordamos el uso de BGP para configurar virtualización de red en el próximo capítulo. Debido a que ya hemos discutido los conceptos detrás de configurar BGP en una red Clos en el Capítulo 14, profundicemos directamente en la configuración. Comenzamos mirando una configuración BGP tradicional usando interfaces numeradas y luego pasamos a examinar la configuración usando interfaces no numeradas. Después de terminar con esto, examinamos la configuración de BGP para los casos restantes.

La configuración mostrada en las siguientes secciones se basa en la suite de enrutamiento de código abierto, FRR. Las personas que trabajan con stacks de proveedores tradicionales como Arista y NX-OS de Cisco pueden adaptar fácilmente esta configuración FRR a sus configuraciones específicas del stack.

---

## Configuración Tradicional para Topología Clos de Dos Niveles: IPv4

Al igual que en el caso de OSPF, comenzamos con la configuración BGP tradicional usando interfaces numeradas para distribuir rutas IPv4. Utilizamos la versión específica de una topología Clos de dos niveles mostrada en la Figura 15-2.

**Figura 15-2. Una configuración BGP tradicional**

```
                  spine01           spine02
                  65000             65000
                10.0.0.21/32      10.0.0.22/32
                 ┌─────┐           ┌─────┐
                 │     │           │     │
                 └─────┘           └─────┘
        169.254.1.0/31 │ │ 169.254.2.0/31 │ │ 169.254.1.6/31
        169.254.2.0/31 │ │ 169.254.2.2/31 │ │ 169.254.2.6/31
                       │ │                 │ │
        leaf01         │ │   leaf02        │ │   leaf03         leaf04
        65101         ┌─────┐ 65102       ┌─────┐ 65103        65104
      10.0.0.11/32    │     │10.0.0.12/32 │     │10.0.0.13/32  10.0.0.14/32
                      └─────┘             └─────┘
                         │                   │
                   172.16.1.1/24       172.16.2.1/24       172.16.3.1/24    172.16.4.1/24

                   server01           server02           server03           server04
                 172.16.1.101/24    172.16.2.101/24    172.16.3.101/24    172.16.4.101/24

                   server201          server202          server203          server204
                 172.16.1.102/24    172.16.2.102/24    172.16.3.102/24    172.16.4.102/24
```

Como se discutió en el Capítulo 14, estamos usando eBGP. El ASN asociado con cada router se muestra dentro del router, en la parte superior izquierda, y es parte de una serie que comienza con 65000. Los spines tienen el mismo ASN, 65000, mientras que las leaves cada una tiene un ASN diferente, comenzando desde 65011 para leaf01 y terminando con 65014 para leaf04. Como antes, la dirección IP dentro de cada router en la figura es la dirección IP de loopback de ese router. Los servidores están conectados a través de una red bridged a su router leaf asociado.

### Ejemplo 15-1. Configuración BGP tradicional para spine01 y leaf01

```bash
! Configuración para spine01
!
interface lo
  ip address 10.0.0.21/32
!
interface swp1
  ip address 169.254.1.0/31
!
interface swp2
  ip address 169.254.1.2/31
!
interface swp3
  ip address 169.254.1.4/31
!
interface swp4
  ip address 169.254.1.6/31
!
router bgp 65000
  bgp router-id 10.0.0.21
  bgp log-neighbor-changes
  timers bgp 3 9                                     ❶
  no bgp default ipv4 unicast                        ❷
  neighbor 169.254.1.1 remote-as 65011
  neighbor 169.254.1.3 remote-as 65012
  neighbor 169.254.1.5 remote-as 65013
  neighbor 169.254.1.7 remote-as 65014
  neighbor 169.254.1.1 advertisement-interval 0      ❸
  neighbor 169.254.1.3 advertisement-interval 0
  neighbor 169.254.1.5 advertisement-interval 0
  neighbor 169.254.1.7 advertisement-interval 0
  neighbor 169.254.1.1 bfd
  neighbor 169.254.1.3 bfd
  neighbor 169.254.1.5 bfd
  neighbor 169.254.1.7 bfd
  bgp bestpath as-path multipath-relax               ❹
  address-family ipv4 unicast
    neighbor 169.254.1.1 activate                    ❺
    neighbor 169.254.1.3 activate
    neighbor 169.254.1.5 activate
    neighbor 169.254.1.7 activate
    redistribute connected                            ❻
    maximum-paths 64                                  ❼
  exit-address-family

! Configuración para leaf01
!
interface lo
  ip address 10.0.0.11/32
!
interface swp1
  ip address 169.254.1.1/31
!
interface swp2
  ip address 169.254.2.1/31
!
! Esta siguiente declaración es para la subred de servidores
!
interface vlan10
  ip address 172.16.1.1/24
!
router bgp 65011
  bgp router-id 10.0.0.11
  bgp log-neighbor-changes
  timers bgp 3 9                                     ❶
  no bgp default ipv4 unicast                        ❷
  neighbor 169.254.1.0/31 remote-as 65000
  neighbor 169.254.2.0/31 remote-as 65000
  neighbor 169.254.1.0/31 advertisement-interval 0   ❸
  neighbor 169.254.2.0/31 advertisement-interval 0
  neighbor 169.254.1.0/31 bfd
  neighbor 169.254.2.0/31 bfd
  address-family ipv4 unicast
    neighbor 169.254.1.0/31 activate                 ❺
    neighbor 169.254.2.0/31 activate
    redistribute connected                            ❻
    maximum-paths 64                                  ❼
  exit-address-family
```

### Explicación de la Configuración

La configuración se ve notablemente similar a la mostrada en el Ejemplo 13-1. Los puntos principales a tener en cuenta son:

❶ **Los temporizadores BGP predeterminados necesitan ajuste** porque los valores predeterminados no son adecuados para el centro de datos.

❷ **BGP asume un conjunto de comportamiento predeterminado para la familia de direcciones IPv4 Unicast.** El más crítico es su habilitación automática del anuncio de rutas IPv4 por defecto. Pero muchos operadores prefieren activarlo explícitamente. Así que a través de esta línea, especifican desactivar la activación predeterminada para la familia de direcciones IPv4 Unicast.

❸ **Ver "Selección de Multipath"** para una explicación de esta opción.

❹ **Una familia de direcciones debe activarse para cada vecino** para hacer que BGP anuncie las rutas de esa familia de direcciones al vecino. `activate` hace que BGP anuncie la capacidad para esa familia de direcciones en el mensaje BGP OPEN. Solo si el otro lado también soporta el procesamiento de la familia de direcciones se anunciarán las rutas.

❺ **La especificación del comando redistribute** está bajo una sección específica de familia de direcciones. Debido a que BGP es un protocolo de enrutamiento multiprotocolo, usar el comando redistribute bajo una familia de direcciones específica solo redistribuye información de esa familia de direcciones. Si necesitas redistribuir rutas conectadas para más de una familia de direcciones, necesitas especificar el comando redistribute bajo cada sección de familia de direcciones.

❻ **A diferencia de OSPF, que automáticamente usa ECMP, BGP necesita que se le diga explícitamente** que lo haga a través del comando `maximum_paths`. Como el comando redistribute, puedes configurar BGP para usar ECMP solo para un AFI/SAFI específico.

### Problemas con Esta Configuración

Los problemas con esta configuración son similares a OSPF, pero un poco más difíciles:

• **La configuración no es fácil de automatizar**, porque la configuración de cada nodo se ve diferente. La configuración de spine01 se verá diferente de la de los otros spines, la configuración de leaf01 se verá diferente de todas las otras leaves, y así sucesivamente.

• **La configuración requiere que usemos la dirección IP de cada peer remoto** en la configuración de vecino porque esa es la dirección a la que el proceso BGP trata de establecer una conexión o acepta una conexión. Este requisito de necesitar la información de dirección IP del peer hace que la configuración BGP sea un poco más complicada que la de OSPF cuando se trata de automatización y solución de problemas.

• **La configuración también requiere el uso del ASN del peer remoto.** Esto es fácil desde el punto de vista de las leaves porque todos los spines tienen un solo ASN, pero debes hacerlo cuidadosamente en el caso de los spines para asociar el ASN con la dirección IP correcta.

• **Los errores no pueden detectarse fácilmente** (como revisión visual) porque probablemente surgen de las interacciones entre múltiples líneas, por lo que múltiples piezas de información necesitan ser verificadas.

• **El comando neighbor debe repetirse** para configurar varios parámetros como intervalo de anuncio, activación, y así sucesivamente.

• **Debido a que las interfaces tienen direcciones IP, el comando redistribute connected** anuncia las direcciones IP de las interfaces junto con las del loopback y las subredes de servidores. Las direcciones IP de las interfaces agregan overhead (mensajes BGP, los tamaños RIB y FIB, y así sucesivamente) al estado y son innecesarias, como discutimos en el Capítulo 13.

BGP también soporta una configuración `network` que podemos usar para especificar el prefijo que queremos anunciar. Podríamos usar eso para anunciar meramente el loopback y las subredes de servidores en lugar de usar `redistribute connected`. Pero eso nos aleja de derivar una configuración que sea lo más homogénea posible entre los routers.

---

## Simplificando la Configuración

Comenzamos el viaje de simplificar esta configuración usando una característica llamada **peer groups** para crear plantillas. Después de eso, examinamos la eliminación del anuncio de las direcciones IP de las interfaces agregando una política de enrutamiento a la declaración `redistribute connected`.

### Peer Groups

Para simplificar la repetición al configurar múltiples vecinos, la mayoría de las suites de enrutamiento soportan una forma de plantillas llamada **peer group**. El usuario crea un peer group con un nombre y luego procede a configurar los atributos deseados para la conexión de vecinos (como remote-as, temporizadores de conexión, y el uso de BFD). En el siguiente paso, el operador asigna cada vecino real al peer group creado, evitando así la necesidad de escribir las mismas cosas aburridas una y otra vez.

### Ejemplo 15-2. Configuración BGP tradicional con peer groups

```bash
router bgp 65000
  bgp router-id 10.0.0.21
  bgp log-neighbor-changes
  timers bgp 3 9
  no bgp default ipv4 unicast
  neighbor peer-group ISL                            ❶
  neighbor ISL bfd                                    ❷
  neighbor ISL advertisement-interval 0               ❷
  neighbor 169.254.1.1 remote-as 65011               ❸
  neighbor 169.254.1.1 peer-group ISL                ❹
  neighbor 169.254.1.3 remote-as 65012
  neighbor 169.254.1.3 peer-group ISL
  neighbor 169.254.1.5 remote-as 65013
  neighbor 169.254.1.5 peer-group ISL
  neighbor 169.254.1.7 remote-as 65014
  neighbor 169.254.1.7 peer-group ISL
  bgp bestpath as-path multipath-relax
  address-family ipv4 unicast
    neighbor ISL activate
    redistribute connected
    maximum-paths 64
  exit-address-family
```

❶ **Esto define un peer-group llamado ISL.**
❷ **Estos asignan atributos que todos los miembros del peer-group ISL comparten.**
❸ **El valor remote-as es diferente para cada peer** y por lo tanto no podemos tener uno común definido en el peer-group.
❴ **Esto agrega este vecino al peer-group ya definido.** Aquí es cuando el vecino hereda todos los atributos asociados con ese peer-group.

---

## Políticas de Enrutamiento (Route Maps)

La política de enrutamiento, en su forma más simple, especifica cuándo aceptar o rechazar anuncios de rutas. Basándose en dónde se usan, la aceptación o rechazo podría aplicarse a rutas recibidas de un peer, rutas anunciadas a un peer, y rutas redistribuidas. En su forma más compleja, la política de enrutamiento puede modificar métricas que afectan la selección de mejor ruta de un prefijo, y agregar o remover atributos o comunidades de un prefijo o conjunto de prefijos.

Dado el uso de BGP principalmente en conectar diferentes dominios administrativos, BGP tiene las construcciones de política de enrutamiento más sofisticadas de cualquier protocolo de enrutamiento.

### Implementación de Políticas de Enrutamiento: Route Maps

Los **route maps** son una forma común de implementar políticas de enrutamiento. Una política de enrutamiento consiste en una secuencia de declaraciones if-then-else, con coincidencias y acciones a tomar en una coincidencia exitosa.

Por ejemplo, para evitar el problema de anunciar las direcciones IP de las interfaces, como se describió en la sección anterior, el pseudocódigo para la política de enrutamiento se vería así:

```
if prefix equals '169.254.0.0/16' then reject else accept
```

### Sintaxis de Route Maps

Cada sección de route-map tiene la siguiente sintaxis:

```bash
route-map NAME (permit|deny) [sequence_number]
  match classifier
  set action
```

### Ejemplo de Route Map para Filtrar Interfaces

```bash
ip prefix-list DC_LOCAL_SUBNET seq 5 permit 172.16.0.0/16 ge 26
ip prefix-list DC_LOCAL_SUBNET seq 10 permit 10.0.0.0/24 ge 32

route-map ACCEPT_DC_LOCAL permit 10
  match ip-address DC_LOCAL_SUBNET

redistribute connected route-map ACCEPT_DC_LOCAL
```

### Route Map para Interfaces Específicas

En lugar de prefijos IP, podemos usar nombres de interfaces:

```bash
route-map ADV_LO permit 10
  match interface lo

redistribute connected route-map ADV_LO
```

Para anunciar tanto loopback como las direcciones IP de vlan10:

```bash
route-map ADV_LO permit 10
  match interface lo
route-map ADV_LO permit 10
  match interface vlan10

redistribute connected route-map ADV_LO
```

---

## Proporcionando Valores Predeterminados Sensatos para el Centro de Datos

Cuando BGP se adapta para uso en el centro de datos, este comportamiento de configurar explícitamente todo no es necesario. Cada perilla que debe configurarse infunde terror (o al menos potencialmente siembra confusión o agrega a la carga cognitiva) en las mentes de novatos y practicantes intermedios.

### Valores Predeterminados en FRR

FRR soporta la opción de definir los valores predeterminados a usar dependiendo del caso de uso. La opción `frr defaults datacenter` establece los valores predeterminados para el centro de datos. Aquí están los ajustes predeterminados en FRR para BGP cuando eliges `frr defaults datacenter`:

• **Multipath habilitado para eBGP e iBGP**
• **Intervalo de anuncio establecido en 0**
• **Temporizadores Keepalive y Hold establecidos en tres segundos y nueve segundos, respectivamente**
• **Registro de cambios de adyacencia habilitado**

### Ejemplo 15-3. Configuración BGP numerada en FRR para spine01

```bash
router bgp 65000
  bgp router-id 10.0.0.21
  no bgp default ipv4 unicast
  neighbor peer-group ISL
  neighbor ISL bfd
  neighbor 169.254.1.1 remote-as 65011
  neighbor 169.254.1.1 peer-group ISL
  neighbor 169.254.1.3 remote-as 65012
  neighbor 169.254.1.3 peer-group ISL
  neighbor 169.254.1.5 remote-as 65013
  neighbor 169.254.1.5 peer-group ISL
  neighbor 169.254.1.7 remote-as 65014
  neighbor 169.254.1.7 peer-group ISL
  bgp bestpath as-path multipath-relax
  address-family ipv4 unicast
    neighbor ISL activate
    redistribute connected route-map ADV_LO
  exit-address-family

route-map ADV_LO permit 10
  match interface lo
```

---

## BGP No Numerado: Eliminando Direcciones IP de Interfaz Molestas

Para hacer que BGP sea verdaderamente fácil de automatizar, se requiere eliminar las dos fuentes restantes de configuración que hacen que la configuración BGP sea específica para cada router.

### Ejemplo 15-4. Configuración BGP no numerada en FRR

```bash
! Configuración para spine01
!
interface lo
  ip address 10.0.0.21/32                            ❶
!
router bgp 65000
  bgp router-id 10.0.0.21                           ❶
  no bgp default ipv4 unicast
  neighbor peer-group ISL
  neighbor ISL remote-as external
  neighbor ISL bfd
  neighbor swp1 interface peer-group ISL
  neighbor swp2 interface peer-group ISL
  neighbor swp3 interface peer-group ISL
  neighbor swp4 interface peer-group ISL
  bgp bestpath as-path multipath-relax
  address-family ipv4 unicast
    neighbor ISL activate
    redistribute connected route-map ADV_LO
  exit-address-family

route-map ADV_LO permit 10
  match interface lo

! configuración para leaf01
!
interface lo
  ip address 10.0.0.11/32                           ❶
!
! Esta siguiente declaración es para la subred de servidores
!
interface vlan10
  ip address 172.16.1.1/24                          ❷
!
router bgp 65011
  bgp router-id 10.0.0.11                           ❶
  no bgp default ipv4 unicast
  neighbor peer-group ISL
  neighbor ISL remote-as external
  neighbor ISL bfd
  neighbor swp1 interface peer-group ISL
  neighbor swp2 interface peer-group ISL
  address-family ipv4 unicast
    neighbor ISL activate
    redistribute connected route-map ADV_LO_SRVRS
  exit-address-family

route-map ADV_LO_SRVRS permit 10
  match interface lo
route-map ADV_LO_SRVRS permit 20
  match interface vlan10
```

❶ **La definición de router-id es la única diferencia** entre todas las configuraciones BGP.
❷ **Las definiciones de subred de servidores serán diferentes por leaf.**

Como se muestra en el Ejemplo 15-4, las configuraciones BGP difieren solo en el valor del `router-id`. Cualquier configuración que involucre conocimiento de la dirección IP y ASN del peer ha sido eliminada.

### Cómo Funciona BGP No Numerado

Hacer que BGP funcione con una interfaz que no tiene dirección IP explícitamente asignada se basa en cuatro características bien definidas:

1. **El uso de la dirección link-local de IPv6 en una interfaz**
2. **El uso del protocolo Router Advertisement de IPv6 para aprender la dirección link-local del peer**
3. **El uso de RFC 5549 para anunciar una dirección IPv4 con la dirección link-local IPv6 como el siguiente salto**
4. **Poblar la tabla de enrutamiento para usar la información obtenida a través del anuncio de dirección RFC 5549**

#### Dirección Link-Local IPv6

El stack IPv6 ahora está disponible en todos los sistemas operativos de red, ya sea Linux o un stack de proveedor tradicional. Cuando se habilita en un enlace, IPv6 automáticamente genera una dirección IPv6 que es válida solo en ese enlace, una **dirección link-local (LLA)**. Más frecuentemente, la dirección MAC de la interfaz se usa para generar la dirección. Las LLAs IPv6 tienen un formato bien definido: comienzan con fe80.

BGP no numerado usa esta LLA para establecer la conexión TCP.

#### Router Advertisement IPv6

Para permitir que hosts y routers descubran automáticamente routers vecinos, los diseñadores de IPv6 agregaron **router advertisement (RA)**. RA es uno de los mensajes utilizados en NDP de IPv6. Cuando se habilita en una interfaz, RA anuncia periódicamente las direcciones IPv6 de la interfaz, incluyendo la LLA.

#### RFC 5549

RFC 5549 define cómo anunciar una ruta IPv4 con una dirección IPv6 como siguiente salto. El RFC 5549 dice:

• **Puedes usar MP_REACH_NLRI para rutas IPv4 (y VPN-IPv4) también**
• **Usas el campo de longitud del campo Dirección de Red del Siguiente Salto** para identificar si el campo lleva direcciones IPv6 tanto link-local como globales o solo una

### Proceso de BGP No Numerado en FRR

FRR implementa BGP no numerado de la siguiente manera:

1. **FRR implementa IPv6 RA nativamente.** El RA de FRR cuando se habilita en una interfaz anuncia su propia LLA y dirección MAC.

2. **Al recibir un paquete RA de un router peer en una interfaz**, el RA de FRR extrae la dirección MAC y la LLA IPv6 asociada.

3. **Ahora que la dirección de peering de la interfaz es conocida**, FRR activa BGP para comenzar el establecimiento de conexión usando la LLA IPv6 aprendida.

4. **Después de un establecimiento exitoso de conexión BGP**, BGP usa negociación de capacidades para asegurar que ambos lados de la sesión de peering soporten RFC 5549.

5. **BGP recibe un anuncio de ruta** para una ruta, digamos 10.0.0.11/32, del peer con la LLA IPv6 del peer.

6. **Si BGP selecciona esta ruta como la mejor ruta** para alcanzar 10.0.0.11/32, pasa esta ruta al proceso RIB con el siguiente salto establecido a la LLA IPv6 recibida en el mensaje BGP UPDATE.

7. **El proceso RIB ahora agrega una entrada ARP estática** para 169.254.0.1 con esta dirección MAC, con la interfaz de peering como la interfaz de salida.

8. **El proceso RIB luego empuja la ruta en la tabla de enrutamiento del kernel** con un siguiente salto de 169.254.0.1 y una interfaz de salida establecida a la de la interfaz de peering.

### Interoperabilidad

El uso de 5549 no implica que cada router en la red necesite soportarlo para que funcione. Es posible tener una sesión de peering BGP con un router capaz de 5549 y otra con un router no capaz de 5549 e intercambiar rutas que ambos vean.

---

## Configurando IPv6

Agregar soporte para IPv6 en BGP involucra meramente activar el AFI/SAFI y anunciar las rutas relevantes. El fragmento de configuración para agregarlo a la configuración mostrada en el Ejemplo 15-4 es tan fácil como:

```bash
address-family ipv6 unicast
  neighbor ISL activate
  redistribute connected route-map ADV_LO
```

En los primeros días de BGP multiprotocolo, implementaciones con errores llevaron a las personas a configurar sesiones BGP separadas para IPv4 e IPv6. Esto aseguró que la conectividad IPv4 no se perdiera cuando una sesión BGP flaqueara debido a un error en el soporte IPv6. En estos días, la mayoría de las implementaciones manejan IPv6 bastante bien, por lo que una sola sesión para llevar rutas tanto IPv4 como IPv6 es perfectamente aceptable.

---

## BGP y VRFs

Cuando se usa sin MPLS o VXLAN en un contexto no-VPN, usar BGP para anunciar rutas específicas de VRF involucra configurar múltiples instancias de BGP, una por VRF.

### Ejemplo 15-6. Fragmento de configuración BGP VRF en FRR

```bash
! Configuración BGP para spine01
router bgp 65000 vrf private
  bgp router-id 10.0.0.21
  neighbor peer-group ISL
  neighbor ISL remote-as external
  neighbor ISL bfd
  neighbor swp1.100 interface peer-group ISL
  neighbor swp2.100 interface peer-group ISL
  neighbor swp3.100 interface peer-group ISL
  neighbor swp4.100 interface peer-group ISL
  bgp bestpath as-path multipath-relax
  address-family ipv4 unicast
    neighbor ISL activate
    redistribute connected route-map ADV_VRF_PVT
  exit-address-family
!
router bgp 65000 vrf public
  bgp router-id 10.0.0.21
  neighbor peer-group ISL
  neighbor ISL remote-as external
  neighbor ISL bfd
  neighbor swp1.200 interface peer-group ISL
  neighbor swp2.200 interface peer-group ISL
  neighbor swp3.200 interface peer-group ISL
  neighbor swp4.200 interface peer-group ISL
  bgp bestpath as-path multipath-relax
  address-family ipv4 unicast
    neighbor ISL activate
    redistribute connected route-map ADV_VRF_PUB
  exit-address-family
!
route-map ADV_VRF_PVT permit 10
  match interface private
!
route-map ADV_VRF_PUB permit 10
  match interface public
```

### Preguntas Comunes sobre Configuración VRF

**¿Qué debo usar como router-id?**
Cada VRF tiene una interfaz similar a loopback que es el nombre del VRF mismo. Esa interfaz se asigna una dirección IP que puede usarse como el router-id para el VRF.

**¿Qué debo usar como ASN?**
Aunque la mayoría de las implementaciones soportan usar diferentes ASNs con diferentes VRFs, usar el mismo ASN es más simple.

**Si tengo 32 VRFs, ¿necesito 32 de estas secciones BGP individuales?**
Desafortunadamente, sí.

**¿Puedo reutilizar las definiciones de peer-group entre VRFs?**
Desafortunadamente, no en FRR. El modelo de plantilla NX-OS de Cisco te permite hacer esto.

---

## Emparejándose con Speakers BGP en el Host

Con soluciones como Kube-router y Calico, el emparejamiento BGP entre leaves y servidores está llegando al frente. Me enfoco en Kube-router en esta sección.

**Figura 15-5. Topología de muestra para ilustrar el emparejamiento BGP de Kube-router y leaf**

```
         Server21                    Server11
    ┌─────────────────┐         ┌─────────────────┐
    │  Container1  Container2   │  Container1  Container2
    │  10.172.2.10  10.172.2.21 │  10.172.1.13  10.172.1.35
    │       │         │         │       │         │
    │    ┌─────────────────┐    │    ┌─────────────────┐
    │    │  Routing        │    │    │  Routing        │
    │    │  Daemon   User  │    │    │  Daemon   User  │
    │    └─────────────────┘    │    └─────────────────┘
    │         Kernel            │         Kernel
    │    ┌─────────────────┐    │    ┌─────────────────┐
    │    │      cbr0       │    │    │      cbr0       │
    │    └─────────────────┘    │    └─────────────────┘
    └─────────────────┘         └─────────────────┘
           172.16.2.2                  172.16.1.2

           172.16.2.1                  172.16.1.1

         ┌─────────┐                 ┌─────────┐
    leaf02│10.0.0.12│            leaf01│10.0.0.11│
         └─────────┘                 └─────────┘
              │                           │
              └───────────┬───────────────┘
                          │
              ┌─────────────────────┐
         spine02│10.0.0.22│  spine01│10.0.0.21│
              └─────────────────────┘
```

### Configuración con Vecinos Dinámicos

Una configuración trivial de BGP en el leaf para emparejarse con Kube-router sería:

```bash
router bgp 65011
  bgp router-id 10.0.0.11
  neighbor SERVERS peer-group
  neighbor SERVERS remote-as 64512
  bgp listen range 172.16.1.0/24 peer-group SERVERS
  address-family ipv4 unicast
    neighbor SERVERS activate
    redistribute connected route-map ADV_LO_SRVRS
  exit-address-family
```

El comando `listen` notifica a BGP que acepte cualquier conexión BGP que se reciba en la subred 172.16.1.0/24 y trate la configuración para esta sesión de peering como tomada de la plantilla peer-group, SERVERS.

---

## BGP y Actualizaciones

Como se discutió en el Capítulo 13, cuando se actualiza un router, es útil que el router se retire graciosamente de las rutas de reenvío. BGP soporta la misma funcionalidad usando algunos métodos diferentes.

### AS_PATH Prepend

En el centro de datos, AS_PATH es el parámetro principal que afecta la selección de una ruta en el cálculo de mejor ruta de BGP. Por lo tanto, para sacar un router de contención por estar en la mejor ruta hacia un destino, podemos aumentar la longitud de AS_PATH. Esto se hace a través de una opción llamada **as-path prepend**.

```bash
router bgp 65011
  neighbor ISL route-map MAINT out

route-map MAINT
  set as-path prepend 65011
```

### Comunidad GRACEFUL_SHUTDOWN

Una adición relativamente reciente a la lista de estándares BGP es una comunidad BGP bien conocida llamada **GRACEFUL_SHUTDOWN**, que permite a un router retirarse de las rutas de reenvío graciosamente. RFC 8326 define esta comunidad y el comportamiento para hacer que esto funcione correctamente.

```bash
bgp graceful-shutdown
```

### Max-MED

Una tercera forma, pero mucho menos preferida, de anunciar que un nodo quiere retirarse del camino es cambiando el atributo MED en la ruta anunciada.

```bash
router bgp 65000
  bgp router-id 10.0.0.21
  bgp max-med administrative
```

---

## Mejores Prácticas

Aquí están las mejores prácticas para desplegar BGP, basadas en mi experiencia con varias redes de clientes durante los últimos 10 años:

• **Sigue el modelo de numeración ASN descrito**
• **Usa BGP no numerado si puedes.** Muchas más suites de enrutamiento lo soportan ahora
• **Asegúrate de que el loopback tenga una dirección IP válida** y que esta dirección se anuncie
• **En suites no-FRR, habilita multipathing**
• **Habilita la perilla `bgp bestpath as-path multipath-relax`**
• **Habilita el registro detallado de cambios de sesión de peering**
• **Usa una sola sesión eBGP para anunciar accesibilidad de múltiples familias de direcciones**
• **Usa BFD para detectar problemas con cables** como enlaces unidireccionales
• **Usa route maps cuando interactúes con servidores** para asegurar que nunca aceptes prefijos por los que no son responsables
• **Usa vecinos dinámicos con límites** para simplificar el peering con servidores
• **No resumas en ningún lugar excepto en las leaves**
• **Mantén la configuración al mínimo necesario**

---

## Resumen

En este capítulo, profundizamos en configurar BGP para el underlay—topología Clos base. Estudiamos cómo funciona BGP no numerado y las simplificaciones que trae a la configuración. También estudiamos conceptos como peer groups y configuración de políticas de enrutamiento. Examinamos cómo Kube-router usa BGP para anunciar subredes de pod y direcciones IP de servicio y cómo configurar mejor BGP en un leaf para emparejarse con BGP en servidores.

---

## Notas

¹ En OSPF, no usamos redistribute, por lo que no necesitamos discutir el uso de una política de enrutamiento.

² Ver "RIB y FIB" para aprender qué hace un RIB.