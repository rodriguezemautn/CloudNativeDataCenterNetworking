# Índice - Cloud Native Data Center Networking
*Por Dinesh G. Dutt*

---

## Prólogo

**Prefacio del Autor**
- Evolución de las redes de data center
- Visión para la era cloud-native
- Cómo usar este libro

---

## **PARTE I: FUNDAMENTOS Y MOTIVACIONES**

### **Capítulo 1: Motivaciones** [`01Motivaciones.md`]
- **1.1** El Cambio de Paradigma en Data Centers
- **1.2** Limitaciones de las Arquitecturas Tradicionales
- **1.3** Requisitos de las Aplicaciones Modernas
- **1.4** Drivers del Cambio Tecnológico
- **1.5** Beneficios de las Arquitecturas Cloud-Native
- **1.6** Casos de Uso y Ejemplos Reales
- **1.7** Resumen de Motivaciones

### **Capítulo 2: Arquitecturas Clos** [`02Clos.md`]
- **2.1** Historia y Evolución de las Redes Clos
- **2.2** Principios de Diseño Clos
- **2.3** Topologías Leaf-Spine
  - 2.3.1 Arquitecturas de dos niveles
  - 2.3.2 Arquitecturas de tres niveles
  - 2.3.3 Super-spine y escalabilidad
- **2.4** Ventajas de las Arquitecturas Clos
- **2.5** Consideraciones de Diseño
- **2.6** Casos de Estudio de Implementación
- **2.7** Comparación con Topologías Tradicionales

### **Capítulo 3: Desagregación** [`03desagreacion.md`]
- **3.1** Concepto de Desagregación de Red
- **3.2** Separación Hardware/Software
- **3.3** Switching Silicon Comercial
- **3.4** Network Operating Systems (NOS)
- **3.5** APIs y Programabilidad
- **3.6** Beneficios de la Desagregación
- **3.7** Desafíos y Consideraciones
- **3.8** Vendors y Ecosistema

---

## **PARTE II: SISTEMAS OPERATIVOS Y CONTROL**

### **Capítulo 4: Sistemas Operativos de Red** [`04NetworkOS.md`]
- **4.1** Evolución de los Network OS
- **4.2** Arquitecturas de NOS Modernos
- **4.3** Linux como Base para Networking
- **4.4** Containerización de Servicios de Red
- **4.5** APIs y Interfaces de Programación
- **4.6** Gestión de Estado y Configuración
- **4.7** Comparativa de Plataformas NOS
- **4.8** Selección de NOS para Data Centers

### **Capítulo 5: Selección de Enrutamiento** [`05SeleccionEnrutamiento.md`]
- **5.1** Fundamentos del Enrutamiento en Data Centers
- **5.2** Algoritmos de Selección de Ruta
- **5.3** Equal-Cost Multi-Path (ECMP)
- **5.4** Load Balancing y Distribución de Tráfico
- **5.5** Métricas de Enrutamiento
- **5.6** Convergencia y Estabilidad
- **5.7** Optimizaciones para Tráfico East-West
- **5.8** Troubleshooting de Enrutamiento

---

## **PARTE III: VIRTUALIZACIÓN Y CONTENEDORES**

### **Capítulo 6: Virtualización de Red** [`06Virtualizacion.md`]
- **6.1** Conceptos de Virtualización de Red
- **6.2** Overlays y Underlays
- **6.3** VXLAN: Fundamentos y Operación
- **6.4** Network Virtualization Overlays (NVO3)
- **6.5** VTEPs y Encapsulación
- **6.6** Bridging y Routing en Overlays
- **6.7** Multicast en Redes Virtualizadas
- **6.8** Casos de Uso de Virtualización

### **Capítulo 7: Redes en Contenedores** [`07Contenedores.md`]
- **7.1** Introducción a Container Networking
- **7.2** Modelos de Red para Contenedores
- **7.3** Container Network Interface (CNI)
- **7.4** Kubernetes Networking
  - 7.4.1 Pods y servicios
  - 7.4.2 Ingress y load balancing
  - 7.4.3 Network policies
- **7.5** Docker Networking
- **7.6** Service Mesh y Microservicios
- **7.7** Performance y Optimización
- **7.8** Seguridad en Container Networks

---

## **PARTE IV: PROTOCOLOS DE ENRUTAMIENTO**

### **Capítulo 8: Routing Multicast** [`08RoutingMulticast.md`]
- **8.1** Fundamentos del Multicast
- **8.2** Protocol Independent Multicast (PIM)
  - 8.2.1 PIM-SM (Sparse Mode)
  - 8.2.2 PIM-SSM (Source-Specific Multicast)
  - 8.2.3 PIM-BIDIR
- **8.3** Rendezvous Points (RP)
- **8.4** Multicast en Arquitecturas Clos
- **8.5** IGMP y MLD
- **8.6** Optimizaciones para Data Centers
- **8.7** Troubleshooting Multicast

### **Capítulo 13: OSPF en Data Centers** [`13OSPF.md`]
- **13.1** OSPF: Repaso de Fundamentos
- **13.2** OSPF en Arquitecturas Clos
- **13.3** Áreas OSPF y Jerarquía
- **13.4** LSA Types y Propagación
- **13.5** Optimizaciones para Data Centers
- **13.6** OSPF vs Otros Protocolos IGP
- **13.7** Configuración y Best Practices
- **13.8** Limitaciones y Consideraciones

### **Capítulo 14: BGP Fundamentals** [`14BGP.md`]
- **14.1** Border Gateway Protocol: Fundamentos
- **14.2** iBGP vs eBGP
- **14.3** Path Selection y Atributos
- **14.4** Route Reflectors y Confederaciones
- **14.5** BGP en Data Centers
- **14.6** Multi-Protocol BGP (MP-BGP)
- **14.7** BGP Communities y Control de Políticas
- **14.8** Troubleshooting BGP

### **Capítulo 15: Despliegue de BGP** [`15bgp_deployment.md`]
- **15.1** Estrategias de Despliegue BGP
- **15.2** BGP en Arquitecturas Leaf-Spine
- **15.3** eBGP Unnumbered
- **15.4** Route Distribution y Policies
- **15.5** BGP Templates y Automatización
- **15.6** Scaling BGP Deployments
- **15.7** Migration Strategies
- **15.8** Operational Considerations

### **Capítulo 16: EVPN en el Data Center** [`16EVPN.md`]
- **16.1** Introducción a EVPN
- **16.2** ¿Por Qué Es Popular EVPN?
- **16.3** Problemas del Plano de Control de Virtualización
- **16.4** Ubicación de VTEPs
- **16.5** Modelos de Control: iBGP vs eBGP
- **16.6** Construcciones BGP para Redes Virtuales
  - 16.6.1 Route Distinguisher (RD)
  - 16.6.2 Route Target (RT)
  - 16.6.3 Tipos de Ruta EVPN
- **16.7** EVPN y Bridging
  - 16.7.1 Bridging con Replicación de Ingreso
  - 16.7.2 Bridging con Underlay Multicast
  - 16.7.3 Manejo de Movimientos MAC
- **16.8** Soporte para Hosts Dual-Attached
  - 16.8.1 MLAG vs EVPN Multihoming
  - 16.8.2 Manejo de Fallas de Enlaces
- **16.9** Supresión ARP/ND
- **16.10** EVPN y Routing
  - 16.10.1 Routing Centralizado vs Distribuido
  - 16.10.2 Routing Simétrico vs Asimétrico
  - 16.10.3 Uso de VRFs
- **16.11** EVPN en Redes Grandes
- **16.12** Resumen

---

## **PARTE V: OPERACIONES Y GESTIÓN**

### **Capítulo 9: Borde del Data Center** [`09bordeCentrodeDatos.md`]
- **9.1** Arquitecturas de Borde
- **9.2** Conectividad Externa
- **9.3** BGP en el Borde
- **9.4** Servicios de Borde
  - 9.4.1 Load Balancers
  - 9.4.2 Firewalls
  - 9.4.3 DDoS Protection
- **9.5** Multi-homing y Redundancia
- **9.6** Traffic Engineering
- **9.7** Peering y Transit
- **9.8** Optimización del Borde

### **Capítulo 10: Automatización de Redes** [`10automatizacion.md`]
- **10.1** Necesidad de Automatización
- **10.2** Infrastructure as Code (IaC)
- **10.3** Configuration Management
- **10.4** APIs y Programmability
- **10.5** NetDevOps y CI/CD
- **10.6** Herramientas de Automatización
  - 10.6.1 Ansible para Networking
  - 10.6.2 Salt, Puppet, Chef
  - 10.6.3 Custom Scripts y Python
- **10.7** Event-Driven Automation
- **10.8** Testing y Validación Automatizada

### **Capítulo 11: Observabilidad** [`11Observabilidad.md`]
- **11.1** Observabilidad vs Monitoreo
- **11.2** Telemetría de Red
- **11.3** Streaming Telemetry
- **11.4** SNMP vs Modern Telemetry
- **11.5** Logging y Event Management
- **11.6** Métricas y KPIs
- **11.7** Distributed Tracing
- **11.8** Herramientas de Análisis
- **11.9** Alerting e Incident Response

### **Capítulo 12: Repensando el Diseño** [`12RepensandoDiseño.md`]
- **12.1** Evolución del Pensamiento en Redes
- **12.2** Principios de Diseño Modernos
- **12.3** Simplicidad vs Funcionalidad
- **12.4** Fault Domains y Blast Radius
- **12.5** Capacity Planning
- **12.6** Future-Proofing Networks
- **12.7** Lessons Learned
- **12.8** Recomendaciones de Diseño

---
