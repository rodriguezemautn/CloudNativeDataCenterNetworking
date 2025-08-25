# Capítulo 10: Automatización de Redes

> *Hay mucha automatización que puede suceder que no es un reemplazo de humanos sino de comportamientos que entumecen la mente.*
> 
> —Stewart Butterfield

> *Los trabajadores especializados históricamente han sido ambivalentes hacia la automatización, sabiendo que los cuerpos que augmentaría o reemplazaría eran la ocasión tanto para su dolor como para su poder.*
> 
> —Shoshana Zuboff

Con el ascenso de la inteligencia artificial (IA) y el aprendizaje automático en particular, todo el mundo parece estar tomando una postura sobre la automatización. Abundan los libros sobre automatización; abundan las charlas sobre los beneficios y daños de la automatización. Propongo que la cuestión de la automatización de redes es mucho más simple que la discusión en general, aunque creo que sí refleja un poco de la tensión en esa discusión más amplia—la tensión a la que alude Shoshana Zuboff. La visión de la automatización de redes que estoy discutiendo en este capítulo es más del tipo de Stewart Butterfield, la liberación del tiempo y las mentes de los administradores de red del trabajo aburrido y repetitivo.

Este capítulo tiene como objetivo desmitificar la automatización de redes. Como he dicho antes, un concepto central que distingue a los centros de datos nativos de la nube de sus contrapartes de generaciones anteriores es el enfoque en operaciones eficientes. La automatización de redes es un habilitador clave de ese objetivo.

Con este fin, este capítulo aborda preguntas como las siguientes:

- ¿Qué es la automatización de redes y por qué debería importarme?
- ¿Necesito aprender programación para aprender automatización de redes?
- ¿Por qué es difícil la automatización de redes?
- ¿Cómo puedo probar la automatización en una exploración gradual de sus beneficios?
- ¿Qué herramientas de automatización de redes son adecuadas para mí?
- ¿Cómo puedo asegurarme de que mis procedimientos automatizados funcionen?

También proporcionaremos una breve descripción general de Ansible para ayudar a familiarizarte con los trazos generales del modelo para una herramienta de automatización popular. Leer la descripción general te permitirá entender los playbooks utilizados más adelante en este libro.

## ¿Qué es la Automatización de Redes?

Aunque pueda parecer obvio, creo que vale la pena definir qué es la automatización de redes. La automatización en el contexto de la administración de redes se refiere al proceso de permitir que los programas realicen las tareas que los operadores de otro modo necesitarían realizar manualmente, trabajando en cada caja individual, una tras otra.

Considera la tarea de actualizar la caja con una actualización de seguridad. La tarea está bien definida, y también lo están los comandos para realizar el trabajo. Tener un programa que inicie sesión en cada caja que necesite la actualización y realice la actualización sin requerir intervención manual es un ejemplo de automatización.

Otro ejemplo es verificar el estado de algún servicio, por ejemplo el estado de ejecución de BGP, en todas las cajas. En lugar de ejecutar un comando show caja por caja, si puedes tener un solo programa que ejecute el comando en todas las cajas deseadas, eso sería automatización. El programa también podría hacer más, como reorganizar la salida de alguna manera significativa o solo mostrar el valor de un campo determinado, y así sucesivamente.

En el otro extremo del espectro de automatización de redes está la capacidad de que la red arregle automáticamente los problemas que detecta.

Entonces, ¿qué automatizas? Cualquier tarea que esté bien definida y sea repetible en múltiples cajas. Si los pasos repetibles son muchos y complicados, la automatización es aún más claramente beneficiosa para eliminar la posibilidad de errores introducidos debido al proceso laborioso e involucrado.

Lamentablemente, las redes en la mayoría de las empresas todavía se gestionan manualmente. Esta es una de las principales causas de la ineficiencia en el funcionamiento de un centro de datos en las instalaciones. Y la automatización de redes es una de las principales razones (junto con las eficiencias de escala) por las que los operadores de la nube son exitosos.

Cuando se trata de automatización de redes, la configuración es hasta donde ha llegado la práctica. Los operadores de la nube, especialmente los dos o tres grandes y algunos otros, han pasado a automatizar otros aspectos de la gestión de la red, como el monitoreo y las alertas. Dentro de la configuración también, el uso de automatización de redes a menudo se limita a la configuración del día cero. La verificación de esta configuración, día dos, y las tareas de configuración posteriores siguen siendo en gran parte manuales.

## ¿Quién Necesita Automatización de Redes?

Si estás ejecutando o apuntas a ejecutar más de un puñado de switches, te beneficiarás de la automatización de redes. Si estás diseñando una nueva red greenfield o gestionando una red existente, te beneficiarás de la automatización de redes. Si eres una pequeña empresa, empresa mediana o gran empresa, te beneficiarás de la automatización de redes.

Si no hay nada más que recuerdes de este capítulo, espero que recuerdes esa conclusión clave. A diferencia de muchas modas de networking que has vivido en tus días en redes, la automatización tiene sentido. Te ayuda a construir redes predecibles, escalables y ágiles sin perder tu cabello o tu vida. Permíteme usar esta sección para explicar por qué.

La configuración de red en las redes más antiguas de acceso-agregación-core era compleja y no repetitiva entre las cajas. Además, la mayor parte de la configuración compleja ocurría en los grandes switches de agregación basados en chasis. Estos rasgos, combinados con el modelo tipo-appliance del equipo de red, hicieron posible solo la operación manual.

Sin embargo, con el aumento de la topología Clos y muchos switches de factor de forma pequeño, gran parte de la configuración de red es repetitiva. Esto entumece a cualquier asistente humano y hace difícil no cometer errores. Tales errores introducen errores aleatorios, y si hay una cosa que es desafiante de identificar, son los errores aleatorios.

Los datos de varios estudios indican que los errores introducidos por humanos en la configuración son la primera o segunda razón más grande para las fallas de red. Incluso si te consideras un habitante de la famosa ciudad mítica, Lake Wobegon—donde todos están por encima del promedio y son guapos—y por lo tanto por encima de tales datos, la pregunta debe hacerse: "¿Vale la pena el esfuerzo?"

El tiempo es el recurso último limitado. Cualquier tiempo que hayas decidido dedicar a tareas repetitivas o rastrear errores difíciles de capturar es tiempo que no estarás gastando en obtener perspectiva sobre problemas, en una visión, y en avanzar. No puedes construir redes predecibles sin automatizar las tareas.

A medida que la red crece, se vuelve aún más consumidor de tiempo implementar nuevo equipo o actualizar. Una red moderna de centro de datos contiene muchas más cajas para gestionar, mientras que los gerentes enfatizan el imperativo de reducir el dominio de falla tanto como sea posible. Incluso si estás ejecutando una red relativamente pequeña con dos switches spine y ocho leaves, hay decenas de direcciones de interfaz para configurar y mucha duplicación en la configuración. Sin automatizar, es difícil llevar un registro de toda la información y agregar nuevo equipo rápidamente.

En escala aún ligeramente mayor, la tarea rápidamente se vuelve realmente problemática: trabajo manual, escribiendo comandos una y otra vez, iniciando sesión en una caja tras otra. Y en escalas cada vez más grandes, es imposible sobrevivir sin automatización.

La agilidad es la otra diferencia dominante en las redes modernas de centros de datos. No es solo una cuestión de hacer el trabajo—necesita hacerse rápido. De hecho, necesitaba hacerse ayer. La automatización combinada con la arquitectura y tecnología adecuadas puede hacer los cambios rápidos. Y pueden hacerse con más confianza.

Por lo tanto, la automatización es una habilidad esencial para los próximos años, ya sea directamente aplicable en tu red misma, o potencialmente útil en el próximo trabajo que busques. No temas o resistas la automatización como algo demasiado complejo o innecesario. Como operador de red, ya has dominado habilidades más complejas.

## ¿Significa la Automatización de Redes Aprender Programación?

Una pregunta frecuente es si la automatización de redes requiere aprender programación. La automatización es dejar que un programa haga la tarea y así sí, en ese sentido estarás programando. Pero puedes hacer bastante, aprendiendo solo cómo escribir en YAML y usar plantillas con Jinja2, ninguno de los cuales llamaría programación como se usa en el sentido temido de la palabra.

Aprender Python es definitivamente una ventaja y tiene el potencial de facilitar muchas de tus tareas. Python es relativamente fácil de aprender, y no necesitas aprender mucho para ponerlo a buen uso. Sí, podrías necesitar acostumbrarte a que los desarrolladores se rían de tu código o escribas el llamado "código espagueti". Pero para lo que estarás haciendo, al menos hasta bastante tarde en el juego, esto no importará.

Muchos administradores de red confunden a los sysadmins con programadores, y definitivamente no lo son, al menos no en el sentido tradicional de un desarrollador. Solo busca en la web sysadmin y developer, y encontrarás bastantes artículos que te dirán lo mismo. Pero los sysadmins pueden escribir scripts de shell Bash y pequeños programas para aliviar la monotonía de repetir una operación. En el mismo sentido, los administradores de red pueden estar hasta la cintura en automatización sin conocimiento serio de programación.

En cualquier caso, herramientas como Ansible hacen fácil para ti comenzar el viaje de automatización sin requerir ningún conocimiento de programación. Más tarde en este capítulo, muestro cómo muchos administradores de red se sumergieron en la automatización de redes, comenzando con solo copiar archivos y YAML. (YAML, cuya abreviación jocosamente significa Yet Another Markup Language, es un formato muy simple pero estructurado para proporcionar información de configuración.)

## ¿Por Qué es Difícil la Automatización de Redes?

![Figura 10-1. Una red Clos de dos niveles de ejemplo](data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iODAwIiBoZWlnaHQ9IjYwMCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8IS0tIFNwaW5lcyAtLT4KICA8cmVjdCB4PSIxMDAiIHk9IjUwIiB3aWR0aD0iMTAwIiBoZWlnaHQ9IjQwIiBmaWxsPSIjZGRkIiBzdHJva2U9IiMzMzMiLz4KICA8dGV4dCB4PSIxNTAiIHk9Ijc1IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEyIj5zcGluZTAxPC90ZXh0PgogIDx0ZXh0IHg9IjE1MCIgeT0iMTA1IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEwIj4xMC4wLjAuMjEvMzI8L3RleHQ+CiAgCiAgPHJlY3QgeD0iMzAwIiB5PSI1MCIgd2lkdGg9IjEwMCIgaGVpZ2h0PSI0MCIgZmlsbD0iI2RkZCIgc3Ryb2tlPSIjMzMzIi8+CiAgPHRleHQgeD0iMzUwIiB5PSI3NSIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSIxMiI+c3BpbmUwMjwvdGV4dD4KICA8dGV4dCB4PSIzNTAiIHk9IjEwNSIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSIxMCI+MTAuMC4wLjIyLzMyPC90ZXh0PgoKICA8IS0tIExlYXZlcyAtLT4KICA8cmVjdCB4PSI1MCIgeT0iMjUwIiB3aWR0aD0iMTAwIiBoZWlnaHQ9IjQwIiBmaWxsPSIjZGRkIiBzdHJva2U9IiMzMzMiLz4KICA8dGV4dCB4PSIxMDAiIHk9IjI3NSIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSIxMiI+bGVhZjAxPC90ZXh0PgogIDx0ZXh0IHg9IjEwMCIgeT0iMzA1IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEwIj4xMC4wLjAuMTEvMzI8L3RleHQ+CiAgPHRleHQgeD0iMTAwIiB5PSIzMjAiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGZvbnQtc2l6ZT0iOSI+MTcyLjE2LjEuMS8yNDwvdGV4dD4KCiAgPHJlY3QgeD0iMTgwIiB5PSIyNTAiIHdpZHRoPSIxMDAiIGhlaWdodD0iNDAiIGZpbGw9IiNkZGQiIHN0cm9rZT0iIzMzMyIvPgogIDx0ZXh0IHg9IjIzMCIgeT0iMjc1IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEyIj5sZWFmMDI8L3RleHQ+CiAgPHRleHQgeD0iMjMwIiB5PSIzMDUiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGZvbnQtc2l6ZT0iMTAiPjEwLjAuMC4xMi8zMjwvdGV4dD4KICA8dGV4dCB4PSIyMzAiIHk9IjMyMCIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSI5Ij4xNzIuMTYuMi4xLzI0PC90ZXh0PgoKICA8cmVjdCB4PSIzMTAiIHk9IjI1MCIgd2lkdGg9IjEwMCIgaGVpZ2h0PSI0MCIgZmlsbD0iI2RkZCIgc3Ryb2tlPSIjMzMzIi8+CiAgPHRleHQgeD0iMzYwIiB5PSIyNzUiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGZvbnQtc2l6ZT0iMTIiPmxlYWYwMzwvdGV4dD4KICA8dGV4dCB4PSIzNjAiIHk9IjMwNSIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSIxMCI+MTAuMC4wLjEzLzMyPC90ZXh0PgogIDx0ZXh0IHg9IjM2MCIgeT0iMzIwIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjkiPjE3Mi4xNi4zLjEvMjQ8L3RleHQ+CgogIDxyZWN0IHg9IjQ0MCIgeT0iMjUwIiB3aWR0aD0iMTAwIiBoZWlnaHQ9IjQwIiBmaWxsPSIjZGRkIiBzdHJva2U9IiMzMzMiLz4KICA8dGV4dCB4PSI0OTAiIHk9IjI3NSIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSIxMiI+bGVhZjA0PC90ZXh0PgogIDx0ZXh0IHg9IjQ5MCIgeT0iMzA1IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEwIj4xMC4wLjAuMTQvMzI8L3RleHQ+CiAgPHRleHQgeD0iNDkwIiB5PSIzMjAiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGZvbnQtc2l6ZT0iOSI+MTcyLjE2LjQuMS8yNDwvdGV4dD4KCiAgPCEtLSBTZXJ2ZXJzIC0tPgogIDxyZWN0IHg9IjUwIiB5PSI0MDAiIHdpZHRoPSI4MCIgaGVpZ2h0PSIzMCIgZmlsbD0iI2Y5ZiIgc3Ryb2tlPSIjMzMzIi8+CiAgPHRleHQgeD0iOTAiIHk9IjQyMCIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSIxMCI+c2VydmVyMDE8L3RleHQ+CiAgPHRleHQgeD0iOTAiIHk9IjQ0NSIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSI5Ij4xNzIuMTYuMS4xMDEvMjQ8L3RleHQ+CgogIDxyZWN0IHg9IjE0MCIgeT0iNDAwIiB3aWR0aD0iODAiIGhlaWdodD0iMzAiIGZpbGw9IiNmOWYiIHN0cm9rZT0iIzMzMyIvPgogIDx0ZXh0IHg9IjE4MCIgeT0iNDIwIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEwIj5zZXJ2ZXIwMjwvdGV4dD4KICA8dGV4dCB4PSIxODAiIHk9IjQ0NSIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSI5Ij4xNzIuMTYuMi4xMDEvMjQ8L3RleHQ+CgogIDwhLS0gQ29ubmVjdGlvbnMgLS0+CiAgPGxpbmUgeDE9IjE1MCIgeTE9IjkwIiB4Mj0iMTAwIiB5Mj0iMjUwIiBzdHJva2U9IiMzMzMiIHN0cm9rZS13aWR0aD0iMiIvPgogIDxsaW5lIHgxPSIxNTAiIHkxPSI5MCIgeDI9IjIzMCIgeTI9IjI1MCIgc3Ryb2tlPSIjMzMzIiBzdHJva2Utd2lkdGg9IjIiLz4KICA8bGluZSB4MT0iMTUwIiB5MT0iOTAiIHgyPSIzNjAiIHkyPSIyNTAiIHN0cm9rZT0iIzMzMyIgc3Ryb2tlLXdpZHRoPSIyIi8+CiAgPGxpbmUgeDE9IjE1MCIgeTE9IjkwIiB4Mj0iNDkwIiB5Mj0iMjUwIiBzdHJva2U9IiMzMzMiIHN0cm9rZS13aWR0aD0iMiIvPgogIA0KICA8bGluZSB4MT0iMzUwIiB5MT0iOTAiIHgyPSIxMDAiIHkyPSIyNTAiIHN0cm9rZT0iIzMzMyIgc3Ryb2tlLXdpZHRoPSIyIi8+CiAgPGxpbmUgeDE9IjM1MCIgeTE9IjkwIiB4Mj0iMjMwIiB5Mj0iMjUwIiBzdHJva2U9IiMzMzMiIHN0cm9rZS13aWR0aD0iMiIvPgogIDxsaW5lIHgxPSIzNTAiIHkxPSI5MCIgeDI9IjM2MCIgeTI9IjI1MCIgc3Ryb2tlPSIjMzMzIiBzdHJva2Utd2lkdGg9IjIiLz4KICA8bGluZSB4MT0iMzUwIiB5MT0iOTAiIHgyPSI0OTAiIHkyPSIyNTAiIHN0cm9rZT0iIzMzMyIgc3Ryb2tlLXdpZHRoPSIyIi8+CgogIDxsaW5lIHgxPSIxMDAiIHkxPSIyOTAiIHgyPSI5MCIgeTI9IjQwMCIgc3Ryb2tlPSIjMzMzIiBzdHJva2Utd2lkdGg9IjIiLz4KICA8bGluZSB4MT0iMjMwIiB5MT0iMjkwIiB4Mj0iMTgwIiB5Mj0iNDAwIiBzdHJva2U9IiMzMzMiIHN0cm9rZS13aWR0aD0iMiIvPgo8L3N2Zz4=)

**Figura 10-1.** Una red Clos de dos niveles de ejemplo

Estudiamos en detalle cómo configurar los protocolos de enrutamiento OSPF y BGP para tal topología en capítulos posteriores. Pero por ahora, consideremos los siguientes fragmentos de configuración BGP para una red Clos de dos niveles. Por razones de brevedad, en las Tablas 10-1 y 10-2, mostramos fragmentos de configuración para solo dos leaves—leaf01 y leaf02—así como los dos spines—spine01 y spine02.

**Tabla 10-1.** Configuración BGP de muestra para spines

| spine01 | spine02 |
|---------|---------|
| ```! Configuration for spine01<br>!<br>interface lo<br> ip address 10.0.0.21/32<br>!<br>interface swp1<br> ip address 10.127.0.0/31<br>!<br>interface swp2<br> ip address 10.127.0.2/31<br>!<br>interface swp3<br> ip address 10.127.0.4/31<br>!<br>interface swp4<br> ip address 10.127.0.6/31<br>!<br>router bgp 65000<br> bgp router-id 10.0.0.21<br> neighbor 10.127.0.1 remote-as 65001<br> neighbor 10.127.0.3 remote-as 65002<br> neighbor 10.127.0.5 remote-as 65003<br> neighbor 10.127.0.7 remote-as 65004<br> network 10.0.0.21/32``` | ```! Configuration for spine02<br>!<br>interface lo<br> ip address 10.0.0.22/32<br>!<br>interface swp1<br> ip address 10.127.1.0/31<br>!<br>interface swp2<br> ip address 10.127.1.2/31<br>!<br>interface swp3<br> ip address 10.127.1.4/31<br>!<br>interface swp4<br> ip address 10.127.1.6/31<br>!<br>router bgp 65000<br> bgp router-id 10.0.0.22<br> neighbor 10.127.1.1 remote-as 65001<br> neighbor 10.127.1.3 remote-as 65002<br> neighbor 10.127.1.5 remote-as 65003<br> neighbor 10.127.1.7 remote-as 65004<br> network 10.0.0.22/32``` |

**Tabla 10-2.** Configuración BGP de muestra para leaves

| leaf01 | leaf02 |
|--------|--------|
| ```! Configuration for leaf01<br>!<br>interface lo<br> ip address 10.0.0.11/32<br>!<br>interface swp1<br> ip address 10.127.0.1/31<br>!<br>interface swp2<br> ip address 10.127.1.1/31<br>!<br>interface vlan10<br> ip address 172.16.0.1/24<br>!<br>router bgp 65001<br> bgp router-id 10.0.0.11<br> neighbor 10.127.0.0 remote-as 65000<br> neighbor 10.127.1.0 remote-as 65000<br> network 10.0.0.11/32<br> network 172.16.0.0/24``` | ```! Configuration for leaf02<br>!<br>interface lo<br> ip address 10.0.1.12/32<br>!<br>interface swp1<br> ip address 10.127.0.3/31<br>!<br>interface swp2<br> ip address 10.127.1.3/31<br>!<br>interface vlan10<br> ip address 172.16.1.1/24<br>!<br>router bgp 65002<br> bgp router-id 10.0.0.12<br> neighbor 10.127.0.2 remote-as 65000<br> neighbor 10.127.1.2 remote-as 65000<br> network 10.0.0.12/32<br> network 172.16.1.0/24``` |

Lo principal que espero que te salte a la vista es que las configuraciones son casi idénticas, excepto por las direcciones IP y los números 65xxx. Y son estas direcciones IP y números los que son un punto primario de dolor en la automatización de redes. Podrías haber notado patrones incluso en estos números como se usan a través de las cajas, pero eso no reduce mucho el dolor. Profundicemos un poco más.

### El Problema con las Direcciones IP e Interfaces

En las redes IP, las interfaces tienen direcciones IP. Este es un hecho fundamental de la arquitectura IP. La estructura y sintaxis de estas direcciones pueden haber evolucionado con el tiempo, pero un hecho invariable es que cada interfaz debe tener una dirección IP para participar en el enrutamiento; en otras palabras, el reenvío de paquetes basado en direcciones IP.

Este modelo plantea un problema de huevo o gallina para los protocolos de enrutamiento. Un protocolo de enrutamiento se usa para aprender dinámicamente sobre destinos no locales y actualizar la ruta a estos destinos basándose en el estado de la red. Pero, ¿cómo se comunica un protocolo de enrutamiento con su par?

La respuesta más común ha sido poner los dos extremos del enlace en una subred común, típicamente un /31 o un /30. Esto permite que un extremo se comunique con el otro usando bridging, dado que los dos extremos están en la misma subred. Por ejemplo, en la Figura 10-1, la dirección IP en el extremo spine del enlace y en el extremo leaf del enlace debe estar en la misma subred. De hecho, la interfaz spine01 con dirección 10.127.0.0/31 se enlaza a la interfaz leaf01 con dirección 10.127.0.1/31. Estas dos direcciones pertenecen a la misma subred /31.

Incluso con IPv6, en el que cada interfaz automáticamente obtiene una dirección link-local, se inventó un protocolo para asegurar que un extremo obtuviera la dirección IPv6 link-local del otro extremo.

Después de que se conoce la dirección IP del otro extremo (link-local o de otro tipo), ARP (o su equivalente IPv6, NDP) puede usarse para determinar su dirección MAC. Como se describe en el Capítulo 5, obtener esta dirección MAC del siguiente salto es fundamental para el enrutamiento.

¿Cómo automatizas la generación de una configuración para la cual los dos extremos de cada interfaz son únicos en cada caja? Lo que es peor es que para que esto sea correcto, debes saber cuáles son los dos extremos de un enlace. Esta asignación pareada de direcciones IP es una de las razones primarias por las que la automatización de redes es técnicamente difícil.

### Escala

Algunas personas podrían pensar que pueden arreglar el problema de las direcciones IP usando algunas variables adicionales en su herramienta de automatización de redes. Por ejemplo, con una herramienta como Ansible, asumen que pueden simplemente proporcionar estas direcciones IP adicionales como variables en un archivo. O que pueden usar una herramienta de asignación de direcciones de red como Infoblox para crear estas direcciones.

Pero la escala complica este problema de configurar direcciones IP en una interfaz. Una topología Clos de 4-spine, 32-leaf tiene 4 × 32 × 2 = 256 interfaces que necesitan direcciones IP. Además, si la configuración asume una sola subred simple para cada leaf y los servidores a los que enruta, una dirección IP adicional necesita ser asignada a la subred del servidor, más una dirección IP para el loopback. Si hay más de una subred por leaf, lo cual no es poco común en redes empresariales, hay aún más direcciones.

Escribir tantas direcciones como variables manualmente es doloroso, por decirlo suavemente.

### Complejidad de Configuración de Protocolos de Red

Cada protocolo de enrutamiento viene con sus peculiaridades, ninguno más que BGP, el protocolo de enrutamiento más popular en el centro de datos. BGP no solo requiere que los dos extremos de peering tengan las direcciones IP correctas, sino también que se especifiquen en la configuración de peering.

Además, la configuración BGP tradicional requiere que emparejes única y correctamente el peering con otra pieza de información llamada ASN. Por lo tanto, la Tabla 10-1 y la Tabla 10-2 especificaron tanto direcciones IP como ASNs para el sistema que se está configurando y para cada par. Esto hace una tarea difícil aún más difícil.

La configuración OSPF tradicionalmente viene con problemas similares a los descritos para BGP. OSPF requiere que especifiquemos las direcciones IP sobre las cuales OSPF va a hacer peering. Además, requiere especificar el área OSPF para cada interfaz o dirección. Una topología Clos de dos niveles tiene solo una sola área, por lo que esta parte es algo simple comparada con BGP. Además, necesitas especificar interfaces pasivas, que son interfaces cuyas direcciones anuncias pero nunca haces peering sobre ellas usando OSPF.

IS-IS tiene dificultades algo diferentes: necesitas crear un ID de router en un formato de dirección obsoleto.

Cuando se usa virtualización de red, aumenta la complejidad de configuración del protocolo de enrutamiento aún más. A menudo, debes configurar perillas de protocolo más arcanas como Route Distinguisher (RD)/Route Target (Target) o routemaps. Cada parte de este trabajo es nuevamente específica de la caja, resultando en la necesidad de algo de programación básica.

Los protocolos L2 a menudo van más alto en la curva de complejidad. Hay múltiples protocolos para configurar, no solo un solo protocolo de enrutamiento. Las VLANs deben configurarse en cada interfaz, y los valores en cualquier extremo deben coincidir. Para mantener contenido el dominio de broadcast, los administradores a menudo son cuidadosos de configurar solo las VLANs en una interfaz que importan al otro extremo. Esto también lleva a configuración específica de caja e interfaz que no se presta a automatización sin la ayuda de programación.

En los fragmentos de configuración del router en la Tabla 10-1 y la Tabla 10-2, vemos que la misma dirección IP se repite múltiples veces. Esta duplicación de información agrega otro vector para introducir errores.

### Falta de Acceso Programático

La CLI ha sido el modelo de facto para acceder al equipo de networking. La CLI es bastante restrictiva y carece de cualquier acceso programático o características. A menudo no hay manera de acceder a un lenguaje de programación como Python, y si hay manera, es solo lo que el proveedor proporciona; descargar extensiones y librerías no es posible.

La CLI ni siquiera proporciona códigos de error válidos si un comando falla. Así que el análisis textual de salida ha sido la única manera para que una herramienta de configuración evalúe el éxito de un comando. Además, cada proveedor tenía una variación de la entrada y salida del comando para una tarea específica como agregar una VLAN o agregar una ruta. La mayoría de las herramientas de servidor dependían de alguna capacidad para ejecutar su propio agente o código en el dispositivo.

Además, SSH y SNMP eran los únicos dos modos soportados de acceder a cualquier información en el dispositivo. Aunque concebido como una herramienta de configuración y monitoreo, SNMP hoy se usa solo para monitoreo.

Piensa en herramientas como Puppet o Chef o el abuelo de todos ellos, CFEngine. Todas eran basadas en agentes y requerían que el SO soportara lenguajes de programación estándar como Ruby o Python. Esto explica en cierta medida el éxito de Ansible como la herramienta de automatización de redes de elección: Ansible no depende de ejecutar un agente en el dispositivo de red.

### Limitaciones del SO de Red Tradicional

Los sistemas operativos de networking tradicionales están diseñados para no ser plataformas, sino appliances. Esto significa que no es posible para nadie excepto el proveedor extender o agregar al dispositivo. Simplificaciones como globbing no están soportadas. Muchos sistemas operativos, incluyendo Linux, proporcionan información en un formato de texto no estructurado, no un formato estructurado como JSON. Esto está cambiando, pero ni tan rápido ni tanto como es necesario. Simplificaciones como soporte de interfaz sin número están faltando en todo el software de networking tradicional.

Las suites de enrutamiento de código abierto como FRR están mucho más avanzadas en este sentido porque han agregado características que ayudan a simplificar la configuración o han repensado completamente cómo se hace la configuración.

## ¿Qué Pueden Hacer los Desarrolladores de Red para Ayudar a la Automatización de Redes?

Ningún software de servidor del que esté consciente presenta los dolores de cabeza asociados con la configuración de dispositivo de red delineados en la sección anterior. Los sysadmins están acostumbrados a herramientas como Sed y Awk, e incluso acceso a lenguajes de programación para superar las limitaciones de la falta de entrada/salida estructurada. Los servidores Windows se usan raramente, principalmente porque sus diseñadores ignoran en gran medida las súplicas para hacer esas cajas fáciles de gestionar. Algún nuevo interés en Windows es en gran parte porque proporciona una shell: PowerShell.

Hay un paper clásico del número del 22 de diciembre de 2010 de ACM Queue titulado "A Plea to Software Vendors from Sysadmins—10 Do's and Don'ts." Te urgo a leer el paper, es bastante corto. La lista en el artículo es una hoja de ruta bastante buena para que los proveedores de red implementen, así como una visión para hacer las vidas de los administradores de red más fáciles a través de la automatización. Resumo los requisitos clave como sigue:

- Archivos de configuración ASCII, no blobs binarios
- Acceso programático, no solo una interfaz gráfica de usuario (GUI)
- Un mecanismo crisp y simple de backup/restore para toda la configuración, o al menos la configuración de componentes individuales
- Una opción de instalación silenciosa; es decir, no hacer instalaciones o actualizaciones manuales
- Una opción para usar logs del sistema en lugar de archivos de log individuales
- Buena instrumentación

A esta lista original, agrego lo siguiente:

- Configuración de protocolo amigable para automatización
- Entrada/salida estructurada

## Herramientas para Automatización de Redes

Habiendo estudiado los dolores de cabeza asociados con la automatización de redes y los requisitos para una buena administración de red, ahora volvamos a las opciones de herramientas para la administración de redes.

Estas herramientas caen en dos categorías amplias:

### El kit de herramientas del sysadmin

Ansible, Salt, Puppet, Chef, y así sucesivamente fueron desarrollados primero para configurar el SO y aplicaciones en un sistema individual, pero encontraron uso para configuración de red más tarde.

### El kit de herramientas del administrador de red

Las opciones aquí incluyen NETCONF, Yet Another Next Generation (YANG), y quizás Restconf. NETCONF es el transporte y puede usarse con configuración de archivo plano o modelos de datos YANG.

La diferencia primaria entre el kit de herramientas del administrador de servidor y el kit de herramientas del administrador de red yace en la suposición fundamental hecha por los dos modelos. El modelo del administrador de red asume un modelo de datos uniforme a través de todos los proveedores para un componente, mientras que un modelo de sysadmin no hace tal suposición.

Desafortunadamente, el modelo de datos uniforme es un espejismo. Comenzó con SNMP y continuó con OpenFlow y ahora YANG. Como cualquiera que haya experimentado esas herramientas te dirá, el modelo de datos uniforme es un mito que se revienta justo fuera de los bloques de inicio. Cada proveedor de red modifica el modelo de datos "estándar" en su propia manera única ya sea para extenderlo para nuevas características o remover secciones que no son aplicables o simplemente no están implementadas.

Mientras los arquitectos del proveedor y los escritores de borradores pelean sobre lo que el modelo de datos debería ser, los desarrolladores de red se quedan sin opción sino proporcionar sus propias versiones, y los operadores necesitan lidiar con las diferencias. En mi opinión, este modelo nace de la mentalidad de appliance y la preferencia de hacer borradores en lugar de código.

Como consecuencia, la suposición del modelo de datos uniforme proporciona solo una apariencia de una promesa mientras hace difícil la administración de red en la práctica. También fuerza una manera rígida de pensar. Por ejemplo, el modelo de datos BGP no soporta el modelo BGP sin número; el modelo EVPN no soporta las simplificaciones FRR a la configuración. El globbing de interfaz u otras formas de globbing no están soportadas, haciendo por un modelo de acceso remoto ineficiente. La innovación está ya sea sofocada o no reconocida en parte debido al mito del modelo de datos uniforme.

En comparación, considera el modelo del servidor. La gestión de paquetes e interfaces son dos funciones que necesitan realizarse a través de distribuciones Linux. Red Hat y Debian son dos campos prominentes donde estas dos funciones se realizan. Cada campo proporciona su propio modelo de datos coherente, consistente y autocontenido. Las herramientas del administrador de servidor no demandan que los dos campos proporcionen un modelo uniforme.

En la súplica de los sysadmins, el modelo de datos uniforme no es una petición. Similarmente, las herramientas de automatización no intentan cubrir la diferencia de configuración entre PostgreSQL, MySQL, y Microsoft SQL Server, aunque todos son bases de datos SQL tradicionales.

¿Cómo afecta esta diferencia al operador de red, preguntas? Acordar en un modelo uniforme toma mucho tiempo, como cualquiera familiarizado con SNMP o YANG te dirá. Mientras los cuerpos de estándares están debatiendo, las redes están esperando. Para que esto funcione, cada proveedor de red proporciona su versión del modelo. Cuando el modelo se acuerda—un año o dos después de que tu red se despliega—¿qué va a hacer un proveedor de red? En sus releases de software, ¿proporcionan la versión estándar, rompiendo así tu flujo de trabajo si actualizas, o mantienen ambos modelos? Un camino lleva a código hinchado y el otro a dolor operacional.

Para hacer peor el dilema de compatibilidad, el proveedor no ha estado quieto. Más características han sido agregadas al componente, características que no están soportadas por el modelo estándar. ¿Qué pasa con configurar esas características?

Obtienes la imagen. En el modelo del servidor, cada proveedor proporciona el modelo más sensible para su dispositivo. Si el proveedor A proporciona mucho mejores abstracciones y un modelo más amigable para el operador, los operadores tienen la opción de usar eso como otro factor decisorio. Un modelo que ayuda a construir una red escalable, más predecible es una ventaja que vale la pena considerar.

Mi propia experiencia personal es que el kit de herramientas del administrador de red siempre ha sido un Neanderthal comparado con la madurez, sofisticación, y opción ofrecidas por los kits de herramientas del administrador de servidor. A menos que estés lidiando con una caja que no es capaz de trabajar con una de las herramientas del administrador de servidor como Ansible, mi recomendación es mantenerse alejado de los kits de herramientas del administrador de red.

En términos de herramientas, si no tienes preferencia, mi recomendación es usar Ansible para automatización de redes. Aquí están las razones primarias para esta recomendación:

- Ansible probablemente tiene la mayor participación mental entre operadores de red.
- Comenzando desde la versión 2.2, el soporte para equipo de networking ha crecido constantemente. Prácticamente cada proveedor de red está soportado.
- Es bastante simple para alguien que conoce la CLI migrar a Ansible.
- Ansible usa una herramienta de plantillas poderosa y flexible llamada Jinja2.
- Casi cero conocimiento de programación se requiere. Puedes usar las estructuras de control de Jinja2 para hacer if/for/while simples.
- Ansible corre en múltiples plataformas: Linux, por supuesto, pero también macOS y Windows.
- Por último pero no menos importante, como corresponde a las soluciones nativas de la nube, Ansible es código abierto.

Ansible no es perfecto. De hecho, tiene bastantes fallas, pero es la herramienta de automatización de configuración con el mayor momentum entre proveedores de red y operadores. Para alguien que está comenzando desde cero, ese soporte de la comunidad es crítico. Por ejemplo, hay muchos playbooks de Ansible para examinar, y están libremente disponibles en internet.

## Mejores Prácticas de Automatización

La automatización es posible solo cuando hay patrones regulares que pueden ser explotados. Escribir el mismo comando a través de múltiples cajas es un ejemplo de tal patrón. Como mínimo, el deseo de automatizar puede ayudarte a limpiar la red y hacer las cosas más manejables, ayudándote a traer algo de orden a tu red.

Los practicantes experimentados de automatización recomiendan las siguientes mejores prácticas, que son independientes de qué herramienta uses:

### Empieza simple

La automatización de redes puede parecer desalentadora si intentas morder una tarea grande o compleja. Las posibilidades de que te mantengas en el camino de automatización son mayores si empiezas con tareas más simples. Por ejemplo, automatiza las tareas de habilitar enrutamiento y asignar direcciones IP de loopback.

### Separa el código de los datos

A medida que te vuelves más sofisticado, necesitas asegurar que el código, que es lo que haces, sea independiente de los valores específicos para cada uno de los dispositivos. Por ejemplo, si empiezas una tarea muy simple como asignar direcciones IP de loopback a routers, mantén las direcciones IP en un archivo separado (o archivos) del comando que hace la asignación. O, empieza automatizando comandos de solo lectura como obtener los números de serie o modelos de varios dispositivos. Ansible te ayuda en esto definiendo archivos especiales solo para variables.

### Valida

Las herramientas que uses deberían proporcionarte mecanismos para validar toda la configuración que estás empujando antes de aplicarla. Por ejemplo, Ansible tiene una palabra clave validate cuando empuja archivos. Usa una herramienta de simulación como una con Vagrant para validar los cambios antes de realmente empujarlos a dispositivos reales.

### Mételo en tu alma (Git)

Usa un sistema de control de código fuente como Git para guardar versiones de tu código. No tengas miedo de commit lo que funciona tan rápidamente como sea posible. Esto te permite revertir de vuelta a versiones funcionando rápidamente.

### Haz actualizaciones progresivas

La topología Clos te ayuda a controlar el "radio de explosión" en caso de errores. Pero necesitas asegurar que no apliques un cambio erróneo a todos los nodos a la vez. Aplica un cambio a un spine y un leaf y asegura que funciona. Solo entonces pasa a aplicarlo a otros spines y leaves.

### Elige herramientas y lenguaje consistentes

Ansible y Python van juntos. Puppet o Chef y Ruby van juntos. No mezcles lenguajes y herramientas. Solo significa más dolores de cabeza para ti tratando de ajustar uno en el otro. Esto no significa que necesites aprender Python para usar Ansible, pero que si eliges programar en Python a medida que te vuelves más sofisticado, serás bien servido por Ansible, no tanto si tu herramienta es Puppet o Chef.

### Itera

A medida que tu habilidad mejora, encontrarás que puedes mejorar las tareas de automatización encontrando patrones más grandes, un patrón más eficiente, y así sucesivamente. Esto es natural. Toma el tiempo para iterar a la solución que es correcta para tu ambiente. Como dijo el famoso programador de software Martin Fowler, "Deberías usar desarrollo iterativo solo en proyectos que quieras que tengan éxito."

### Involucra a la comunidad

Usa herramientas que tengan una comunidad grande y útil. Por ejemplo, las preguntas de Ansible pueden hacerse en múltiples foros, incluyendo el popular Stack Overflow. La comunidad puede ayudarte con la manera apropiada de usar la herramienta, incluso si carecen de la experiencia de dominio de networking mismo. He incluido algunos recursos en línea al final del capítulo donde puedes obtener ayuda en automatización de redes.

## Ansible: Una Descripción General

Esta sección proporciona una descripción general de Ansible. No estoy tratando de ser comprensivo—hay libros enteros dedicados a enseñar Ansible. El punto de esta sección no es enseñar Ansible tanto como es familiarizarte con algunos conceptos básicos que te permitirán seguir el uso de Ansible en los capítulos sobre despliegue.

Ansible es una herramienta de automatización que proporciona un modelo basado en push para automatizar el despliegue de configuración en nodos de red y cómputo, como se demuestra en la Figura 10-2.

![Figura 10-2. Cómo funciona Ansible](data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNjAwIiBoZWlnaHQ9IjQwMCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8IS0tIEFuc2libGUgTWFuYWdlbWVudCBDb25zb2xlIC0tPgogIDxyZWN0IHg9IjUwIiB5PSIxNTAiIHdpZHRoPSIxNTAiIGhlaWdodD0iMTAwIiBmaWxsPSIjNGE5MGU2IiBzdHJva2U9IiMzMzMiLz4KICA8dGV4dCB4PSIxMjUiIHk9IjE4MCIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSIxMiIgZmlsbD0id2hpdGUiPkFuc2libGU8L3RleHQ+CiAgPHRleHQgeD0iMTI1IiB5PSIyMDAiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGZvbnQtc2l6ZT0iMTIiIGZpbGw9IndoaXRlIj5NYW5hZ2VtZW50PC90ZXh0PgogIDx0ZXh0IHg9IjEyNSIgeT0iMjIwIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEyIiBmaWxsPSJ3aGl0ZSI+Q29uc29sZTwvdGV4dD4KCiAgPCEtLSBOZXR3b3JrIERldmljZXMgLS0+CiAgPCEtLSBTcGluZXMgLS0+CiAgPHJlY3QgeD0iMzUwIiB5PSI1MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjQwIiBmaWxsPSIjZGRkIiBzdHJva2U9IiMzMzMiLz4KICA8dGV4dCB4PSIzOTAiIHk9Ijc1IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEwIj5TcGluZTwvdGV4dD4KCiAgPHJlY3QgeD0iNDUwIiB5PSI1MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjQwIiBmaWxsPSIjZGRkIiBzdHJva2U9IiMzMzMiLz4KICA8dGV4dCB4PSI0OTAiIHk9Ijc1IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEwIj5TcGluZTwvdGV4dD4KCiAgPCEtLSBMZWF2ZXMgLS0+CiAgPHJlY3QgeD0iMzAwIiB5PSIxNTAiIHdpZHRoPSI4MCIgaGVpZ2h0PSI0MCIgZmlsbD0iI2RkZCIgc3Ryb2tlPSIjMzMzIi8+CiAgPHRleHQgeD0iMzQwIiB5PSIxNzUiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGZvbnQtc2l6ZT0iMTAiPkxlYWY8L3RleHQ+CgogIDxyZWN0IHg9IjQwMCIgeT0iMTUwIiB3aWR0aD0iODAiIGhlaWdodD0iNDAiIGZpbGw9IiNkZGQiIHN0cm9rZT0iIzMzMyIvPgogIDx0ZXh0IHg9IjQ0MCIgeT0iMTc1IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEwIj5MZWFMPC90ZXh0PgoKICA8cmVjdCB4PSI1MDAiIHk9IjE1MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjQwIiBmaWxsPSIjZGRkIiBzdHJva2U9IiMzMzMiLz4KICA8dGV4dCB4PSI1NDAiIHk9IjE3NSIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZm9udC1zaXplPSIxMCI+TGVhZjwvdGV4dD4KCiAgPCEtLSBTZXJ2ZXJzIC0tPgogIDxyZWN0IHg9IjMwMCIgeT0iMjc0IiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIGZpbGw9IiNmOWYiIHN0cm9rZT0iIzMzMyIvPgogIDx0ZXh0IHg9IjMzMCIgeT0iMzA1IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEwIj5TZXJ2ZXI8L3RleHQ+CgogIDxyZWN0IHg9IjQwMCIgeT0iMjcwIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIGZpbGw9IiNmOWYiIHN0cm9rZT0iIzMzMyIvPgogIDx0ZXh0IHg9IjQzMCIgeT0iMzA1IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEwIj5TZXJ2ZXI8L3RleHQ+CgogIDxyZWN0IHg9IjUwMCIgeT0iMjcwIiB3aWR0aD0iNjAiIGhlaWdodD0iNjAiIGZpbGw9IiNmOWYiIHN0cm9rZT0iIzMzMyIvPgogIDx0ZXh0IHg9IjUzMCIgeT0iMzA1IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LXNpemU9IjEwIj5TZXJ2ZXI8L3RleHQ+CgogIDwhLS0gQXJyb3dzIC0tPgogIDxwYXRoIGQ9Ik0gMjAwIDIwMCBMIDI5MCA3MCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMzMzIiBzdHJva2Utd2lkdGg9IjIiIG1hcmtlci1lbmQ9InVybCgjYXJyb3doZWFkKSIvPgogIDxwYXRoIGQ9Ik0gMjAwIDIwMCBMIDM5MCA3MCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMzMzIiBzdHJva2Utd2lkdGg9IjIiIG1hcmtlci1lbmQ9InVybCgjYXJyb3doZWFkKSIvPgogIDxwYXRoIGQ9Ik0gMjAwIDIwMCBMIDI5MCAyMDAiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzMzMyIgc3Ryb2tlLXdpZHRoPSIyIiBtYXJrZXItZW5kPSJ1cmwoI2Fycm93aGVhZCkiLz4KICA8cGF0aCBkPSJNIDIwMCAyMDAgTCA0OTAgMjAwIiBmaWxsPSJub25lIiBzdHJva2U9IiMzMzMiIHN0cm9rZS13aWR0aD0iMiIgbWFya2VyLWVuZD0idXJsKCNhcnJvd2hlYWQpIi8+CiAgPHBhdGggZD0iTSAyMDAgMjAwIEwgMjkwIDMwMCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMzMzIiBzdHJva2Utd2lkdGg9IjIiIG1hcmtlci1lbmQ9InVybCgjYXJyb3doZWFkKSIvPgogIDxwYXRoIGQ9Ik0gMjAwIDIwMCBMIDQ5MCAzMDAiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzMzMyIgc3Ryb2tlLXdpZHRoPSIyIiBtYXJrZXItZW5kPSJ1cmwoI2Fycm93aGVhZCkiLz4KCiAgPCEtLSBBcnJvdyBNYXJrZXIgLS0+CiAgPGRlZnM+CiAgICA8bWFya2VyIGlkPSJhcnJvd2hlYWQiIG1hcmtlcldpZHRoPSIxMCIgbWFya2VySGVpZ2h0PSI3IiByZWZYPSIxMCIgcmVmWT0iMy41IiBvcmllbnQ9ImF1dG8iPgogICAgICA8cG9seWdvbiBwb2ludHM9IjAgMCwgMTAgMy41LCAwIDciIGZpbGw9IiMzMzMiIC8+CiAgICA8L21hcmtlcj4KICA8L2RlZnM+Cjwvc3ZnPg==)

**Figura 10-2.** Cómo funciona Ansible

Ansible es una aplicación que corre en un servidor Linux (o Mac). Sus entradas principales son:

- Un inventario, que es una lista de dispositivos a los cuales empujar configuración
- Playbooks, que son un conjunto de instrucciones indicando qué es la tarea, ya sea generar una configuración o ejecutar un comando

A continuación están las características básicas de Ansible:

### Herramienta de automatización

Ansible es usado en gran medida para configuración, aunque un punto de inicio más común es obtener un reporte de inventario. También puedes usarlo para validación después de configuración, pero no tan bien, porque YAML y Jinja2 son solo definiciones estáticas de formatos, no lenguajes de programación. Sin embargo, demostramos el uso de Ansible para validación en el Capítulo 18.

### Sin agente

Ansible funciona con cualquier dispositivo sin la necesidad de instalar ningún agente específico de Ansible en el dispositivo. Esto lo hace más fácil para operadores de red en una red brownfield. Cambiar versiones del SO de red no afecta la usabilidad de la herramienta. Ansible ha agregado un modelo basado en agente, pero nunca he oído de que se use.

### Soporte de transporte nativo múltiple

Por defecto, Ansible usa SSH nativamente para comunicarse con el dispositivo que está configurando. Pero puede usar cualquier transporte que el proveedor del SO proporcione. Por ejemplo, Arista proporciona un módulo Ansible que usa la API REST del SO para obtener más eficiencia que la que SSH proporciona. Juniper y algunos de los sistemas operativos de Cisco proporcionan NETCONF como el transporte. Pero si no se proporciona un módulo específico del proveedor, se asume SSH. Para hacer el uso de SSH sin dolor, se asume un modelo sin contraseña vía un archivo de clave o usando una bóveda para almacenar las contraseñas.

### YAML

Ansible usa YAML como su lenguaje de configuración básico. YAML es usado como el lenguaje de configuración por muchas herramientas nativas de la nube, como Kubernetes. Por lo tanto, conocer YAML ayuda en más que solo Ansible.

### Plantillas para separar código de datos

El modelo básico para Ansible es usar una plantilla basada en la herramienta de plantillas Jinja2 para permitir a los operadores expresar la configuración en una plantilla genérica y luego renderizar la plantilla con los parámetros específicos del dispositivo proporcionados en un archivo diferente. Los parámetros para un dispositivo son automáticamente derivados de archivos separados basados en el hostname del dispositivo y qué grupos definidos por el usuario pertenece el dispositivo.

### Extensible por el usuario

Además de los módulos estándar proporcionados por Ansible mismo, un operador de red puede extender la funcionalidad de Ansible escribiendo su propio módulo personalizado para realizar ciertas acciones. Muchos módulos, tanto para equipo de networking como servidores, son desarrollados y mantenidos tanto por Ansible como por proveedores. Esto hace por una solución rica en características.

Ansible mismo proporciona un conjunto rico de módulos de recursos. Un módulo de recurso opera en un solo recurso como un gestor de paquetes o un servicio como SSH o configurar el banner mostrado en login. La ventaja principal de estos módulos de recursos para operadores de red nuevos a la automatización es que requieren muy poco del conocimiento de plantillas incluso para lograr una tarea simple, y así son una manera efectiva y eficiente de empezar.

### Inventario

¿Cómo sabe Ansible qué nodos alcanzar y cómo alcanzarlos? Para entidades estáticas como switches de red y servidores físicos, Ansible usa un archivo de inventario. Típicamente el archivo de inventario está en un lugar bien definido, `/etc/ansible/hosts`. Pero puedes cambiar esta ubicación proporcionando la ruta usando la opción `-i` o vía el archivo de configuración `ansible.cfg`. El inventario para el ejemplo mostrado en el resto de esta sección se ve como sigue:

```
vx ansible_host=192.168.121.154
eos ansible_host=192.168.121.109
server01 ansible_host=192.168.121.86
server02 ansible_host=192.168.121.82

[servers]
server01
server02

[cumulus]
vx

[arista]
eos

[linux:children]
cumulus
linux

[routers:children]
vx
eos

[all:vars]
ansible_port=22
ansible_user="vagrant"
ansible_ssh_private_key_file="/vagrant/machines/private_key"

[arista:vars]
ansible_network_os: "eos"
```

Este archivo indica cuatro dispositivos: `vx`, `eos`, `server01`, y `server02`. Asociado con cada entrada hay una línea con información sobre cómo alcanzar el dispositivo.

El inventario también contiene las varias agrupaciones asociadas con estos cuatro dispositivos. Por ejemplo, el grupo `servers` incluye los dispositivos `server01` y `server02`. Hay un grupo predefinido "all" que incluye todos los nodos.

Los grupos pueden incluir otros grupos para que puedas evitar repetir los hostnames una y otra vez cuando un host se usa en múltiples grupos. Por ejemplo, el grupo `linux` contiene tanto routers cumulus como servidores. El inventario también te permite especificar variables para usar con cada grupo.

Aunque es mejor mantener estas variables en otro lugar, puedes definir variables asociadas con ya sea un grupo o host en este archivo también. Por ejemplo, el grupo `all` que incluye cada nodo listado ha definido un montón de variables bajo `[all:vars]`. Muestra que el nombre de usuario para iniciar sesión es `vagrant` para todos los nodos.

### Playbooks

La segunda pieza principal en Ansible es ejecutar flujos de trabajo bien definidos para ejecutar tareas bien definidas. Esto involucra escribir playbooks. Estos son secuencias de tareas o plays. Aquí hay un playbook, llamado `show-version.yml`, mostrando cómo recuperar la versión del nodo:

```yaml
- name: get version for non-linux devices
  hosts: eos
  gather_facts: no
  connection: network_cli
  tasks:
  - name: show version
    cli_command:
      commands: show version
    register: showver
  - debug: var=showver['stdout_lines']

- name: get version for linux devices
  hosts: linux
  gather_facts: no
  tasks:
  - name: show version
    command: hostnamectl
    register: showver
  - debug: var=showver['stdout_lines']
```

## INTERFACES SIN NÚMERO: EL SECRETO DE LA AUTOMATIZACIÓN DE REDES

Sin interfaces sin número, la automatización de redes no habría sido tan simple. Las interfaces sin número son interfaces sin una dirección IP asignada únicamente propia. En otras palabras, con interfaces sin número, las únicas direcciones IP que necesitas en un dispositivo están en la interfaz loopback y en las subredes del servidor. En el caso de BGP, el uso de "remote-as external" junto con la invención de BGP sin número hizo la configuración BGP trivial. Una simplificación similar también ayudó con la configuración de enrutamiento para virtualización de red.

Para obtener una idea de los ahorros en el número de variables de host cubiertas por interfaces sin número, ve la Tabla 10-3. La lista menciona solo las variables de host requeridas para el loopback más todas las interfaces.

**Tabla 10-3.** El impacto de interfaces sin número en variables de host

| Red | Variables de host mínimas (numeradas) | Variables de host mínimas (sin número) |
|-----|--------------------------------------|---------------------------------------|
| 4 spines, 32 leaves | 36 + 4 × 32 × 2 = 288 | 36 (una por router) |
| 4 spines, 64 leaves | 64 + 4 × 64 × 2 = 580 | 68 (una por router) |
| 16 spines, 96 leaves | 112 + 16 × 96 × 2 = 3184 | 112 (una por router) |

El problema con generar programáticamente la configuración de estas direcciones IP de interfaz es que cualquier recableado o cambios a la topología regular, lo cual no es poco común, ya sea renumerará toda la red o requerirá complejidad adicional en programación para manejar las excepciones.

Lamentablemente, ningún stack de enrutamiento tradicional soporta interfaces sin número. Como se discutió antes, esta es una de las razones más grandes por las que la automatización de redes permanece difícil. FRR, la suite de enrutamiento de código abierto, ha sido única en empujar la envoltura en hacer la configuración de enrutamiento más simple y fácil, especialmente para automatización de redes.

## Un Viaje Típico de Automatización

Durante mi tiempo en Cumulus Networks, me encontré con muchos clientes que eran nuevos en la automatización de redes. Había un interés inmenso en la automatización de redes, y como la interfaz Cumulus Linux era la interfaz Linux nativa, todas las herramientas de automatización de servidor automáticamente funcionaban en Cumulus. Ansible había tomado la delantera principalmente porque era el más amigable para gente que no sabía programación. En este tiempo, observé el viaje de muchos clientes progresar de una ignorancia completa de automatización de redes a hacerla parte de su flujo de trabajo normal.

El viaje más común que vi involucró la siguiente progresión:

### Copia de Archivos Glorificada

En su primer paso en el viaje de automatización de redes, los operadores crearon la configuración a mano para unos pocos dispositivos como antes. Necesitaban hacer eso de todos modos, porque no sabían cómo automatizar aún. Después de esto, usaron Ansible para empujar estos archivos de configuración hechos a mano a los otros dispositivos. Lo que esto hizo fue hacerlos cómodos usando Ansible. En el proceso, también comenzaron a notar los patrones y la posibilidad de reemplazar archivos completamente hechos a mano con plantillas.

### Automatizar la Configuración que No era Específica del Dispositivo

Todos los dispositivos necesitan configurar su zona horaria, la configuración del servidor Network Time Protocol (NTP), logging, y otros parámetros similares. Así que en lugar de copiar el mismo archivo una y otra vez para cada host, los operadores copiaron estos archivos a un directorio común.

### Crear Plantillas para la Configuración de Enrutamiento e Interfaz

Cuando FRR introdujo soporte para interfaces sin número, primero con OSPFv2 y luego con BGP, la única dirección asociada con la interfaz era para el loopback. Esto funcionó al menos para los spines, que no tenían otra interfaz para asignar direcciones (en contraste, los leaves tenían las VLANs asociadas con los puertos orientados al servidor). Así que el siguiente paso fue sacar la dirección IP del loopback a un archivo y crear plantillas para la configuración de enrutamiento.

### Más Plantillas y Roles

A partir de aquí, a medida que su comodidad con Ansible y automatización creció, los operadores comenzaron a crear plantillas para más tareas, como configuración de leaf. Algunos incluso siguieron adelante y abrazaron roles.

## Validando la Configuración

Como dice el dicho muy cliché, "Errar es humano, errar mil veces es automatización." En esta sección, examinamos las cosas que podemos hacer para evitar este destino. Miramos las siguientes áreas:

- Validar la configuración y revertir a un buen estado
- Probar el efecto de la configuración antes de desplegarla a producción
- Automatizar la verificación del estado de la red post-despliegue

### Fuente Única de Verdad

En la era de la automatización, ¿cuál es la fuente de verdad sobre el estado de un dispositivo? Convencionalmente, mirarías el estado operacional actual en el dispositivo. Pero si el dispositivo fuera reiniciado, la fuente de verdad es su configuración de inicio. En el caso de Linux (incluyendo Cumulus Linux), estos son los varios archivos almacenados en el directorio `/etc`. En la mayoría de dispositivos de red tradicionales, se almacena en algún formato específico del proveedor que se muestra en forma de texto por `show startup-configuration`.

Si usas Ansible para formatear un dispositivo y reinstalar sus contenidos, la fuente de verdad son los playbooks que regeneran la configuración de inicio.

En una infraestructura funcionando correctamente, no debería haber disparidad entre los siguientes aspectos de configuración: el estado corriendo u operacional, la configuración de inicio, y los scripts de automatización que generan el estado deseado del dispositivo.

### Commit/Rollback en la Era de la Automatización

Muchos dispositivos de red proporcionan un mecanismo commit/rollback que trata de instalar la configuración y luego revierte la configuración escenificada si no se considera apropiada. Típicamente, la configuración escenificada se verifica por cualquier error que pueda haber ocurrido debido a errores tipográficos o de cortar y pegar.

Ansible proporciona una opción `validate` con los módulos copy, template, y assemble, que puede usarse con Linux. La mayoría de dispositivos de red tradicionales proporcionan una opción commit/rollback en su módulo específico.

## Resumen

En este capítulo, aprendiste sobre automatización de redes, especialmente como se aplica a gestión de configuración: por qué es esencial en el centro de datos moderno, qué hace la automatización de redes más difícil que su contraparte del servidor, y cómo abordar el viaje de automatización de redes. Nos sumergimos brevemente en el uso de lo que creo es la herramienta de automatización de redes más popular, Ansible.

El objetivo de este capítulo no era enseñarte automatización de redes, sino darte suficiente información para sumergirte en libros y material en línea que lo harán. Pero este capítulo esperanzadamente empatizó con el dolor de un administrador de red cuando se trata de automatización de redes, y quitó un poco del aguijón del miedo de la automatización de redes.

Al cerrar, permíteme parafrasear el proverbio chino: "El mejor momento para haber comenzado el viaje de automatización de redes fue hace tres años. El segundo mejor momento es ahora."

## Referencias

- Canal Slack de Networktocode
- Listas de correo de Ansible
- Talleres gratuitos de Ansible
- Stack Overflow
- Portal de Información de Ivan Pepelnjak