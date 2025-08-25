# CAPÍTULO 3
# Desagregación de Redes

> *"Romper es como volcar una máquina de Coca-Cola. No puedes hacerlo de un solo empujón. Tienes que mecerla de un lado a otro unas cuantas veces, y entonces se cae."*
> — Jerry Seinfeld

Jerry bien podría haber estado hablando sobre la desagregación de redes. Después de todo, la desagregación es una ruptura. El hardware y el software ya no están satisfechos viviendo bajo el mismo techo. Cada uno quiere seguir su sueño, encontrar su verdadero norte.

Este capítulo sigue la mitad del hardware de esta separación. El siguiente capítulo sigue la mitad del software.

La desagregación de redes es una de las consecuencias clave de la nueva arquitectura introducida en el Capítulo 2. Al final de este capítulo, deberías poder responder preguntas como:

• ¿Qué es la desagregación de redes?
• ¿Por qué es importante?
• ¿Cuáles son las tecnologías habilitadoras clave para la desagregación de redes?
• ¿Quiénes son los actores principales en el mercado de hardware para la desagregación de redes?
• ¿Cómo difieren las operaciones con un switch desagregado de uno tradicional?

## ¿Qué es la Desagregación de Redes?

El término "desagregación de redes" tiene sus raíces en el movimiento que lo precedió por una década o más: la **desagregación de servidores**. Con la desagregación de servidores, el nodo de cómputo se dividió en una serie de componentes—CPU, hardware que aloja el sistema, SO, aplicaciones, etc.—y cada componente podía comprarse por separado, típicamente de diferentes proveedores.

En los términos más amplios, la desagregación implica **separar el hardware del software** que componen un dispositivo, de tal manera que cada uno puede comprarse por separado. Típicamente, cada uno era fabricado por una empresa diferente.

De manera similar, la desagregación de redes (o más precisamente "desagregación de switches" o "desagregación de switches de red") es la separación del router/bridge en sus componentes de hardware y software (que incluye el SO de red), permitiendo que cada uno se compre por separado.

### Razones Principales para la Desagregación

Las razones primarias para la desagregación son:
1. **Reducir el costo** del sistema completo
2. **Permitir que cada pieza se desarrolle e innove** independientemente de las otras piezas

Los arquitectos de aplicaciones que han estado examinando las motivaciones detrás de los microservicios verán un patrón paralelo aquí.

### Componentes de un Switch de Red
![alt text]({1E9481D1-F1E9-43DE-A231-E569F646922B}.png)

La Figura 3-1 ilustra los componentes principales de un switch de red, específicamente el de un switch de factor de forma fijo. Obviamente hay muchos más componentes involucrados, como RAM, disco, etc. Pero en la desagregación de redes, estos son los componentes principales de interés.

Como se mencionó anteriormente, en términos amplios, un switch de red puede dividirse en **hardware y software**:

**Hardware:**
- Silicio de conmutación de paquetes
- CPU
- La caja que contiene todo
- Ópticas
- Cables

**Software:**
- Sistema Operativo (SO)
- Aplicaciones (suite de enrutamiento, agentes de monitoreo y configuración, otras piezas del plano de control)

### Modelo Tradicional vs. Desagregado

Incluso al momento de escribir esto, un switch de red se compra más frecuentemente de un solo proveedor (por ejemplo, Cisco). Típicamente, el switch es completamente propietario e integrado, con el proveedor fabricando (o subcontratando la fabricación de) todas las piezas mostradas en la Figura 3-1.

Este modelo no es muy diferente de cómo los servidores se fabricaban y vendían anteriormente. Sun Microsystems fabricaba su propia CPU (Sparc), su propia estación de trabajo, y su propio SO (SunOS y luego Solaris). El mismo modelo se repitió con SGI, HP, IBM y muchos otros.

Las **computadoras personales (PCs)** usaron un modelo diferente:
- **CPU**: fabricada por Intel (y luego algunas más con el tiempo)
- **Hardware**: fabricado por IBM (aunque eventualmente muchos más compitieron)
- **SO**: fabricado por Microsoft (y otros con el tiempo)
- **Aplicaciones**: fabricadas por Microsoft y eventualmente muchos otros

La historia ha mostrado qué modelo ganó al final. La pregunta que los operadores de centros de datos muy grandes comenzaron a hacer en la industria de redes fue: **"¿Por qué la red no debería estar desagregada?"**

## Una Perspectiva General sobre la Desagregación

Como dijo Mark Twain: *"La historia no se repite, pero a menudo rima."* La desagregación es una de esas rimas que ocurren en varios momentos de la historia, a través de diferentes áreas.

Esto es especialmente cierto desde el amanecer de la revolución industrial, con su enfoque en:
- **Especialización del trabajo** para innovar más rápido
- **Economía de números grandes** para reducir costos

### Patrón de Evolución

1. **Campo inmaduro**: Muchos enfoques para resolver problemas comunes
2. **Batalla en el mercado**: Las empresas compiten con diferentes enfoques
3. **Emergencia de ganadores**: Algunos líderes comienzan a emerger
4. **Terceras partes especializadas**: Se vuelve ventajoso que terceros resuelvan partes específicas del problema

Estos factores, específicamente el dominio gradual de Ethernet e IP, estaban en juego cuando Broadcom y Mellanox se diversificaron de construir NICs a switches Ethernet.

## ¿Por Qué es Importante la Desagregación de Redes?

Si eres ingeniero o arquitecto de redes, **predigo que la desagregación de redes está en tu futuro**. 

### Estado Actual

- **Casi todas las empresas** (Cisco, Juniper) tienen productos basados en silicio comercial de conmutación de paquetes
- **Filosofía de Arista**: construida en no desarrollar su propio silicio, sino usar silicio comercial
- **Mayoría de proveedores**: usan Linux como SO base
- **Realidad no pública**: Cisco y Arista venden solo sus cajas a algunos de los operadores de centros de datos más grandes y dejan que esos operadores ejecuten su SO

### Importancia Empresarial

La desagregación es **un modelo de negocio, no un problema técnico**, aunque hay decisiones técnicas afectadas por esto. Es importante más por razones empresariales que técnicas.

## Control de Costos

### Problema de Elección Limitada

Los diseños de productos de proveedores como Cisco, Juniper y Arista limitaban las opciones de sus clientes:

**Ejemplo: Ópticas y Cables**
- Cada proveedor permitía solo las ópticas y cables que ellos vendían
- Comprar cables de otros lugares no estaba soportado
- **Resultado**: Los proveedores cobraban 10 a 20 veces más por los cables de lo que costarían normalmente
- Esta era una gran fuente de ingresos para los proveedores

Desde el advenimiento de la desagregación de redes, cada proveedor ha relajado lenta pero reluctantemente esta práctica.

### Gastos Operacionales vs. Gastos de Capital

**El gasto de capital es solo una pequeña parte del costo.** El gasto operacional—el costo de gestionar la red—es mucho más caro:

- **Administración manual**: Las cajas se administraban principalmente de forma manual, no escalable
- **Resistencia de proveedores**: Los proveedores de red tardaron en resolver este problema para los operadores de centros de datos
- **Complejidad persistente**: El precio de las operaciones de red según los proveedores tradicionales sigue siendo más difícil y complejo comparado con los nodos de cómputo

## Evitar el Bloqueo de Proveedor

### Objeción y Respuesta

**Críticos argumentaban**: El bloqueo de proveedor puede ocurrir en software (ejemplo: PowerPoint y Word).

**Respuesta**: Si el proveedor es la comunidad de código abierto, el resultado puede ser diferente:
- **Linux como NOS**: Ofrece mucho menos riesgo de bloqueo que cualquier SO propietario
- **Características bien definidas**: Disminuyen el potencial de bloqueo de proveedor

### Realidad del Bloqueo

> *"El bloqueo de proveedor siempre es un peligro. Es un reflejo de nuestra falta de disposición a cambiar tan fácilmente como nos gustaría. Todo lo que puedes hacer, como dijo David Foster Wallace, es asegurarte de que los demonios que impulsan el bloqueo de proveedor estén lo menos posible en el asiento del conductor."*

Una plataforma desagregada tiene la tendencia a empujar contra el bloqueo de proveedor más que un switch integrado.

## Estandarización de Características

### Ventajas de las Características Estándar

- **Evitar soluciones propietarias**: Como Qfabric, FabricPath y Overlay Transport Visualization (OTV)
- **Evaluación equitativa**: El silicio de conmutación conocido ayuda a evaluar las fortalezas competitivas de diferentes proveedores de NOS en medidas como:
  - Uso de recursos
  - Convergencia de enrutamiento
  - Velocidad

### Beneficio Adicional

Los proveedores de silicio comercial entregan actualizaciones más regulares que el silicio integrado, facilitando que los operadores planifiquen actualizaciones.

## ¿Qué Hizo Posible la Desagregación de Redes Ahora?

### Tres Factores Primarios

#### 1. Realización de los Pioneros
Los pioneros del centro de datos moderno se dieron cuenta de que los proveedores de red tradicionales estaban ralentizando su negocio, especialmente en operaciones de red.

#### 2. Adopción de Topología Clos
En lugar de la topología acceso-agregación, esto eliminó la necesidad de características propietarias complejas requeridas para bridging y redujo el conjunto de características a un mínimo estandarizado.

#### 3. Proveedores de Silicio Independientes
El surgimiento de proveedores independientes de silicio de conmutación de paquetes que venden chips a otras empresas en lugar de integrarlos en switches que ellos mismos producen.

### Silicio Comercial (Merchant Silicon)

Los chips hechos por estas empresas se llaman frecuentemente **silicio comercial**. Estos chips han crecido para ser extremadamente sofisticados y hoy están entre los primeros en soportar nuevas características.

Las empresas pioneras pidieron a fabricantes chinos y taiwaneses que construyeran switches de red para ellos, inicialmente basados en el chipset Trident de Broadcom, pero luego con chips de otros proveedores de silicio comercial.

> **Nota**: Un switch de red sin NOS también se llama **switch bare-metal**, usando el término "bare metal" de manera diferente al concepto detrás de servidores bare-metal.

## Diferencias en Operaciones de Red con Desagregación

### Dos Diferencias Principales

Ambas son **problemas del día cero**, meaning que el ingeniero de red los enfrenta desde el inicio:

#### 1. Adquisición de Hardware y Software
- **Switch tradicional**: Un solo proveedor (Cisco, Arista)
- **Switch desagregado**: Hardware de una empresa, NOS de otra, cables de una tercera

#### 2. Secuencia de Operaciones
Después de que lleguen las piezas, la secuencia de operaciones a realizar.

### Terminología: ODMs

**Fabricantes de Diseño Original (ODMs)**: Fabricantes solo del hardware—la caja de conmutación sin software.

**Diferencia clave**: A diferencia de un switch tradicional donde el proveedor especifica al fabricante cómo construir el dispositivo y posee el diseño, el ODM de un switch desagregado diseña la caja.

## Compra y Soporte

### Proceso Tradicional
- Contactar una sola empresa (Cisco/Arista)
- Cables típicamente vendidos por la misma empresa

### Proceso Desagregado
- Orden de hardware con una empresa
- NOS de otra empresa
- Cables de una tercera empresa

### Problemas Comunes en Empresas Medianas-Grandes

#### Modelo de Adquisición Interno
- Los ODMs nunca habían vendido directamente a empresas
- Habían fabricado miles de unidades para pocas empresas web-scale
- No sabían vender decenas/cientos de unidades a muchas empresas diferentes

#### Expectativas de Características
- Empresas construyeron requisitos basados en el modelo acceso-agregación antiguo
- Longitud de lista de características como proxy de calidad del producto
- Startups tuvieron que agregar características innecesarias para competir

### Solución: Garganta Única para Asfixiar

Contrario al mito, incluso los primeros proveedores de NOS proporcionaron un modelo de "garganta única para asfixiar":
- **Dell**: Ofrece soporte para sistemas donde aparece su hardware
- **Cumulus**: Ofrece soporte cuando el ODM es Quanta o Edgecore

## Primer Arranque

### Switch Integrado vs. Bare-Metal

**Switch Integrado**:
- Se envía con NOS preinstalado
- No se puede cambiar

**Switch Bare-Metal**:
- Sin NOS inherente
- Los clientes pueden instalar cualquier NOS soportado
- **Problema**: Los ingenieros de red no están familiarizados con este paradigma

### Soluciones de Fabricantes

Algunos fabricantes abordan este problema:
- **Mellanox**: Envía la caja con NOS ya instalado
- **Cumulus Express**: Vende switches con NOS preinstalado

**Importante**: Estas empresas están simplemente facilitando la carga de trabajo del cliente. El switch que venden puede ser reemplazado con otro NOS por el cliente.

## Entorno de Instalador de Red Abierto (ONIE)

### El Problema de la Diversidad

Los PCs tenían un diseño de referencia (producido por IBM) que todos los fabricantes debían seguir. Desafortunadamente, los ODMs de switches no tenían tal diseño de referencia, por lo que cada switch era diferente en múltiples formas pequeñas.

### Solución: Open Compute Project (OCP)

Facebook inició una iniciativa llamada **Open Compute Project (OCP)** con Intel, Rackspace, Goldman Sachs y Andy Bechtolsheim para proporcionar un nuevo diseño de equipo para construir centros de datos eficientes.

**Logros de OCP**:
- 38% más eficiente energéticamente para construir
- 24% menos costoso de operar
- Ha llevado a aún mayor innovación

### ONIE: La Solución de Firmware

OCP también se encargó de estandarizar el diseño de switches de red bare-metal. La primera y principal necesidad era un firmware que permitiera instalar y aprovisionar un NOS de manera escalable y automatizada.

**Cumulus había diseñado ONIE**: Open Network Installer Environment
- OCP adoptó esto
- Declaró que cualquier switch bare-metal necesita soportar ONIE para ser compatible con OCP
- **Resultado**: Cada ODM que quería jugar en el mercado desagregado soporta ONIE

### ¿Por Qué No PXE?

**PXE (Pre-boot eXecution Environment)** hacía esta tarea en el lado del cómputo, pero:

#### Limitaciones de PXE:
- Solo funcionaba en servidores con CPU x86
- Servidores con otros chipsets (ARM, PowerPC) tenían que usar u-boot diferente
- Switches bare-metal se enviaban con chipsets PowerPC y x86

#### Ventajas de ONIE:
- **Instalador único** independiente del chipset
- **Soporte IPv6** desde el día uno
- **Mejoras adicionales** sobre PXE y u-boot
- **Determinación automática** de imagen de NOS basada en modelo y CPU del switch

### Diseño de ONIE

En lugar de depender de una imagen de firmware específica, los diseñadores de ONIE eligieron **usar Linux mismo como bootloader**. Esto hace a ONIE mucho más poderoso al vincularse con el conjunto de características disponible en un kernel estándar de Linux.

## Cómo Funciona ONIE

### Arquitectura Técnica

ONIE usa un **kernel de Linux** (versiones más recientes usan kernel versión 4.9.95) con un entorno **Busybox** para proporcionar la funcionalidad deseada.

**Busybox**: Descrito por sus desarrolladores como "la navaja suiza de Linux embebido" que "combina versiones pequeñas de muchas utilidades comunes de UNIX en un solo ejecutable pequeño."

### Características de ONIE

#### Protocolos Soportados
- HTTP
- TFTP (Trivial File Transfer Protocol)
- Varios drivers de Ethernet
- Incluso inalámbrico (aunque no por defecto)

#### Restricción Importante
ONIE usa solo los puertos Ethernet de gestión para acceso de red. **NO usa los puertos de silicio de conmutación** para acceso de red.

**Razón**: El silicio de conmutación viene con su propio driver sofisticado, y intentar usarlo dentro de ONIE se consideró demasiado pesado e innecesario.

### Cuándo Se Activa ONIE

ONIE se activa solo cuando:
- Un NOS no está instalado, O
- El NOS lo configura para ejecutarse nuevamente

De lo contrario, en el reinicio, el switch arranca con el NOS instalado.

### Orden de Carga del NOS

La selección de dónde cargar el NOS sigue el siguiente orden:

1. **Unidad flash USB local**
2. **URL del servidor DHCP**
3. **URL obtenida vía DNS Service Discovery**
4. **Sondeo sobre cualquier vecino local IPv4 o IPv6**
5. **Sondeo sobre HTTP**
6. **Sondeo sobre TFTP**

#### Proceso de Sondeo

En el caso de sondeo, ONIE usa ping y ping6 a la dirección local de subred:
- IPv4: 255.255.255.255
- IPv6: ff02::1

Para obtener una lista de direcciones IP conectadas localmente. ONIE luego usa una serie de especificaciones de nombre de archivo por defecto para sondear una imagen de instalador.

#### Proceso de Instalación

1. Si encuentra una imagen de instalador de NOS usando cualquiera de estas técnicas
2. Intenta descargar e instalar la imagen obtenida
3. Si esta instalación falla, ONIE pasa al siguiente método en la cadena
4. Esto continúa en un bucle para siempre hasta que se instale un NOS

### Variables de Entorno

Antes de instalar el NOS, ONIE configura variables de entorno para que el instalador de NOS las use si es necesario:

**Ejemplos**:
- Nombre del switch (obtenido vía DHCP)
- Número de serie del switch
- ID del proveedor

El script de instalación del NOS puede usar estos valores para tomar acciones específicas.

### Actualización de ONIE

ONIE también puede actualizarse usando el mismo proceso, excepto que la imagen del SO apuntada será la nueva imagen de ONIE en lugar de un NOS.

**Sitio web dedicado**: ONIE tiene un sitio web dedicado con muchos ejemplos bien documentados.

## Los Actores en la Desagregación de Redes: Hardware

### Silicio de Conmutación de Paquetes

Sin el surgimiento de empresas especializadas en silicio comercial de buena calidad con suficientes características para usarse en centros de datos, la desagregación de redes podría nunca haber despegado.

#### Broadcom
- **Pionero y líder claro** en el mercado de silicio comercial
- **Familia Trident**: Principalmente usados como switches leaf (también llamados top of rack [ToR])
- **Familia Tomahawk**: Usados en spines
- **Chipset Jericho**: Para routers de borde empresarial o orientados a internet

#### Mellanox
- **Segundo actor** que ha estado presente por mucho tiempo
- **Familia Spectrum**: Su producto estrella para uso en switches ToR y spine

#### Barefoot
- Uno de los actores más nuevos
- **Característica distintiva**: Silicio de conmutación de paquetes programable
- Cisco y Arista tienen productos de conmutación basados en silicio de Barefoot

#### Otros Actores
- **Innovium**
- **Marvell**
- Algunos otros fabricantes de silicio comercial

### Meta Actual: 128 Puertos 100GbE

Un chip con **64 puertos de 100GbE** está comúnmente disponible hoy de múltiples proveedores de silicio comercial.

**El santo grial**: Lograr 128 puertos de 100GbE en un solo silicio de conmutación, lo que permite construir redes muy grandes.

**Estado actual**: Con la introducción del Teralynx 7 de Innovium y Tomahawk 3 de Broadcom, ahora puedes obtener:
- 128 puertos de 100GbE, O
- 32 puertos de 400GbE

*Por supuesto, las metas siguen moviéndose.*

## ODMs (Fabricantes de Diseño Original)

### Principales ODMs de Switches
- **Edgecore**
- **Quanta**
- **Agema**
- **Celestica**

*Casi exclusivamente soportan la familia de switches Broadcom.*

**Dell**: Otro ODM importante; también vende switches más tradicionales que incluyen su propio NOS, que no puede ser reemplazado por el cliente.

## Cajas Blancas y Cajas Brite

### Cajas Blancas (White Boxes)
Los switches bare-metal también se llaman **switches de caja blanca** porque carecen de una etiqueta de marca bien conocida.

### Cajas Brite (Brite Boxes)
Cuando más proveedores establecidos comenzaron a subirse al carro de la desagregación, comenzaron a anunciar su hardware como capaz de ejecutar NOS distintos al suyo, pero aún marcaron el switch con su marca conocida. Tales cajas se llamaron **cajas blancas de marca** o **cajas brite**.

**Ejemplo**: Dell es un buen ejemplo de proveedor de caja brite:
- Tiene su propio SO
- También permite NOS de terceros como Cumulus y Big Switch ejecutarse en su hardware

**Para empresas**: Las cajas brite son mucho más atractivas porque tienen un factor nuevo menos con el que lidiar y un solo jugador confiable: el fabricante de la caja.

## Complejo de CPU

### Evolución de CPUs

**Días tempranos**: Los ODMs enviaban con CPUs basadas en PowerPC.

**Actualidad**: Como en el mercado de servidores, los chips Intel x86 ahora dominan en cajas de gama alta.

**Diferencia**: A diferencia de las versiones de escritorio, las versiones de switch son típicamente menos potentes y usan menos energía como consecuencia.

**Cajas de gama baja**: Para aquellas usadas solo para gestión de red, los chips ARM-core son el estándar de facto.

**Ventaja**: Ambos tipos de CPU son fáciles de ejecutar Linux.

## Los Organismos de Estándares

### Open Compute Project (OCP)
- **Organización principal** responsable de la desagregación de redes
- Cualquier proveedor que quiera anunciar un switch desagregado necesita adherirse a las especificaciones de OCP
- **Ejemplo**: ONIE es un requisito obligatorio para el sello de aprobación de OCP

### Linux Foundation
- **Organización primaria** detrás de todo lo relacionado con Linux
- También soporta la suite de enrutamiento de código abierto **FRR**

### Open Network Foundation (ONF)
- **Charter**: Jugar en el espacio de redes abiertas
- **Enfoque principal**: Modelo diferente para NOS llamado OpenFlow (discutido en el próximo capítulo)

### Nota sobre IETF e IEEE

> **IETF (Internet Engineering Task Force)**: El organismo de estándares clave que gobierna la suite de protocolos TCP/IP e internet, NO está involucrado de ninguna manera en la desagregación de redes. La desagregación de redes no es un problema técnico y por lo tanto está fuera de su jurisdicción.
>
> **IEEE**: Continúa siendo el organismo de estándares para estandarizar Ethernet y el desarrollo de nuevas velocidades de Ethernet. Con el dominio actual del enrutamiento, no hay papel en el centro de datos moderno para las partes de bridging del IEEE, específicamente la división 802.3 del estándar.

## Mitos Comunes sobre la Desagregación de Redes

Los proveedores establecidos siempre están aterrorizados de la desagregación. Usualmente significa menores ingresos, márgenes de ganancia más bajos y muchas menos posibilidades de bloqueo de proveedor.

Para contrarrestar el surgimiento de la desagregación, los proveedores de red han difundido mitos como parte de una campaña **FUD (Fear, Uncertainty, Doubt - Miedo, Incertidumbre, Duda)**. La idea era sembrar miedo de que los ingenieros de red perderían algo esencial cuando las empresas se movieran a switches de caja blanca.

### Mito 1: "Es un emprendimiento muy DIY (Hazlo Tú Mismo)"

**El mito**: Como si los ingenieros de red tuvieran que soldar el ASIC de conmutación y CPU a la placa, atornillar la caja y escribir protocolos de enrutamiento.

**La realidad**: 
- Era cierto que los ingenieros acostumbrados a líneas de comando de jardín cerrado se sintieron nerviosos por el acceso amplio del shell de Linux
- Usar Linux no era fácil
- Pero una **interfaz de usuario no familiar no constituye DIY**

### Mito 2: "Es solo para operadores de centros de datos muy grandes"

**El mito entrelazado**: 
- Las cajas eran difíciles de gestionar
- Requerían mucho ensamblaje
- Los costos de desagregar eran demasiado altos para clientes pequeños y medianos

**La realidad contradictoria**: 
- Los proveedores establecidos ofrecían descuentos inusualmente profundos a los operadores de centros de datos más grandes para evitar que persiguieran el modelo de switch bare-metal
- Hicieron que la automatización de redes pareciera demasiado inconsequencial para cualquiera excepto los operadores más grandes

### Mito 3: "Sin una 'garganta única para asfixiar', el soporte es un desastre"

**El mito**: Los usuarios no acostumbrados a tratar con hardware y software por separado encontraron esta leyenda urbana fácil de aceptar.

**La realidad**: Incluso los primeros proveedores de cajas blancas proporcionaron un modelo de garganta única para asfixiar, independientemente de si fabricaron el hardware.

### Mito 4: "El conjunto de características es limitado"

**El mito**: Los proveedores tradicionales señalaron un conjunto de características "escaso" como problema con los switches de caja blanca.

**La realidad**: 
- Estos mismos proveedores cobraban extra para incluso habilitar enrutamiento en sus productos
- Comparado con el conjunto de características complejo requerido por bridging, el conjunto simple de enrutamiento no era una maldición, sino una bendición
- La desagregación permitía a los operadores probar diferentes sistemas operativos

### Mito 5: "Los switches desagregados son de mala calidad"

**La refutación histórica**: JR Rivers, uno de los fundadores de Cumulus Networks, iba a reuniones de clientes con un switch de red que tenía su parte superior removida e interior expuesto para mostrar que la caja ODM de Cumulus era la misma caja que el producto de marca que el cliente estaba usando actualmente.

**La realidad**: Dada la amplia gama de fabricantes ODM disponibles, es posible que algunos switches pudieran haber sido peores que otros, pero en general, la calidad era la misma porque las mismas empresas fabricaron ambas cajas.

### No es una Panacea

> **Importante**: Los seguidores de muchos adoptadores tempranos sintieron que comprar switches de caja blanca automáticamente mejoraría sus redes. Pero una caja rara vez es un sustituto de buenas prácticas. Solo ejecutar Linux como NOS no arreglará automáticamente nada a menos que el usuario cambie su forma de pensar y la práctica de construir y gestionar redes.

## Mejores Prácticas para Interactuar con la Desagregación de Redes

Durante mis años tratando con clientes intentando desplegar switches de caja blanca o caja brite, he notado algunos patrones que en mi opinión obstaculizan su interacción con la desagregación de redes.

### Decide Cómo Manejar Repuestos

**Pregunta clave**: Si una caja falla, ¿preferirías tener un repuesto en tu inventario que puedas reemplazar, o devolver la caja al fabricante del switch y que te envíen una nueva ASAP?

**Consideraciones**:
- Los switches bare-metal son mucho menos costosos, facilitando hospedar repuestos
- Si prefieres que el fabricante envíe rápidamente un repuesto, elige uno con tiempo de respuesta aceptable

### Elige Cables y Ópticas Probados por el Proveedor de NOS

**Recomendación**: Aunque teóricamente puedes usar cualquier cable y óptica, la experiencia enseña que no todos son iguales en calidad ni en disponibilidad de información para agregar soporte.

**Estrategia**: Pide al proveedor de NOS su lista de cables y ópticas probados, al menos para la fase inicial de interacción.

### Repiensa tu Diseño de Red

**No trabajes con el modelo antiguo** de mirar listas de características para determinar qué NOS es mejor.

**Principio clave**: **Mientras más minimalista o esencialista sea tu diseño de red, mejor será la red.**

**Aclaración importante**: Si piensas que esto significa que necesitas comprometer la calidad de tu red, estás cayendo en la escuela antigua de diseño de red.

*Discutimos esto y otros conceptos de rediseño de red en el Capítulo 12.*

## Resumen

En este capítulo, introdujimos la **desagregación de redes**, un desarrollo nuevo clave en el mundo de las redes. Las repercusiones de esta elección harán eco en el futuro.

### Puntos Clave Cubiertos

1. **Componentes de un switch de red** y cambios en operaciones para ingenieros desplegando switches bare-metal
2. **Mitos surrounding network disaggregation** y consejos para hacer exitosa una incursión inicial
3. **ONIE** y su papel en la estandarización
4. **Actores principales** en el ecosistema de hardware
5. **Mejores prácticas** para adopción exitosa

### Perspectiva Futura

Algunos consideran los switches de caja blanca una moda que tuvo su momento al sol. Yo creo que **aún estamos meciéndola de un lado a otro. La separación se volverá mainstream pronto.**

En el próximo capítulo, examinamos el NOS con más detalle.

---

## Referencias

• Lista de NOS mantenida por OCP