# Huawei eNSP Networking Labs

[![Huawei VRP](https://img.shields.io/badge/Huawei-VRP-FF0000?style=for-the-badge&logo=huawei&logoColor=white)](https://e.huawei.com)
[![Simulator](https://img.shields.io/badge/Simulator-Huawei_eNSP-0078D4?style=for-the-badge)](https://support.huawei.com)
[![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge)]()
[![Labs](https://img.shields.io/badge/Labs-13%2F13-informational?style=for-the-badge)]()
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**Colección estructurada y progresiva de laboratorios de ingeniería de redes sobre Huawei VRP y Huawei eNSP.**

---

## Descripción General

Este repositorio documenta prácticas completas de diseño, configuración, verificación y resolución de problemas en redes IP, abarcando desde conmutación Capa 2 y enrutamiento Capa 3 hasta servicios de red, seguridad perimetral, tecnologías WAN, monitoreo SNMPv3, IPv6 y redes inalámbricas empresariales (WLAN).

### Stack Tecnológico

![STP/RSTP](https://img.shields.io/badge/STP%20%2F%20RSTP-222222?style=flat-square)
![VLAN & Eth-Trunk](https://img.shields.io/badge/802.1Q%20%2F%20LACP-222222?style=flat-square)
![OSPFv2 & OSPFv3](https://img.shields.io/badge/OSPFv2%20%2F%20OSPFv3-222222?style=flat-square)
![DHCP / FTP / NTP](https://img.shields.io/badge/DHCP%20%2F%20FTP%20%2F%20NTP-222222?style=flat-square)
![ACL & NAT](https://img.shields.io/badge/ACL%20%2F%20NAT%20%2F%20NAPT-222222?style=flat-square)
![AAA / SSH / RADIUS](https://img.shields.io/badge/AAA%20%2F%20SSH%20%2F%20RADIUS-222222?style=flat-square)
![PPP & PPPoE](https://img.shields.io/badge/PPP%20%2F%20PPPoE-222222?style=flat-square)
![SNMPv3](https://img.shields.io/badge/SNMPv3%20(SHA%2FAES)-222222?style=flat-square)
![IPv6](https://img.shields.io/badge/IPv6%20SLAAC%20%2F%20DHCPv6-222222?style=flat-square)
![WLAN CAPWAP](https://img.shields.io/badge/WLAN%20AC6005%20%2F%20CAPWAP-222222?style=flat-square)

---

## Hoja de Ruta y Módulos de Aprendizaje

El repositorio está organizado en **6 módulos** con un total de **13 laboratorios prácticos**:

| # | Módulo | Laboratorio | Tecnologías / Protocolos |
| :-: | :--- | :--- | :--- |
| **01** | **Módulo 1: Conmutación L2** | [01-spanning-tree-protocol-stp](./01-spanning-tree-protocol-stp) | STP, RSTP, Root Bridge, Port Cost, Edge Ports |
| **02** | **Módulo 1: Conmutación L2** | [02-eth-trunk-link-aggregation](./02-eth-trunk-link-aggregation) | Link Aggregation, Manual Load-Balance, LACP Estático |
| **03** | **Módulo 1: Conmutación L2** | [03-inter-vlan-routing](./03-inter-vlan-routing) | VLANs, Subinterfaces 802.1Q, Switching L3 (VLANIF) |
| **04** | **Módulo 2: Enrutamiento L3** | [04-ip-routing-basics](./04-ip-routing-basics) | Static Routing, Floating Backup Routes, Default Routes |
| **05** | **Módulo 2: Enrutamiento L3** | [05-ospf-multi-area](./05-ospf-multi-area) | OSPFv2 Multi-Área, ABR, DR/BDR, LSAs, Autenticación MD5 |
| **06** | **Módulo 3: Servicios IP** | [06-network-services-dhcp-ftp-ntp](./06-network-services-dhcp-ftp-ntp) | Servidor FTP en VRP, DHCP Relay, Reserva MAC, NTP Master |
| **07** | **Módulo 4: Seguridad & NAT** | [07-access-control-lists-acl](./07-access-control-lists-acl) | Basic & Advanced ACLs, Named ACLs |
| **08** | **Módulo 4: Seguridad & NAT** | [08-network-security-aaa-ssh](./08-network-security-aaa-ssh) | Seguridad AAA, Niveles de Privilegio, SSH/STelnet RSA, RADIUS |
| **09** | **Módulo 4: Seguridad & NAT** | [09-network-address-translation-nat](./09-network-address-translation-nat) | Static NAT, Dynamic NAT, NAPT, Easy IP, NAT Server |
| **10** | **Módulo 5: WAN & Monitoreo** | [10-wan-technologies-ppp-pppoe](./10-wan-technologies-ppp-pppoe) | Serial PPP, PAP & CHAP, PPPoE Server/Client, Dialer |
| **11** | **Módulo 5: WAN & Monitoreo** | [11-snmpv3-network-management](./11-snmpv3-network-management) | SNMPv3, USM (SHA/AES), MIB Views Restringidas, Traps |
| **12** | **Módulo 6: IPv6 & WLAN** | [12-ipv6-infrastructure](./12-ipv6-infrastructure) | IPv6 GUA, EUI-64, SLAAC, DHCPv6 Stateful, OSPFv3, Anycast |
| **13** | **Módulo 6: IPv6 & WLAN** | [13-enterprise-wlan-architecture](./13-enterprise-wlan-architecture) | AC6005, CAPWAP Tunnel, AP2050, Perfiles WLAN, WPA2-PSK |

---

## Estructura de cada Laboratorio

```text
[00]-[nombre-laboratorio]/
├── README.md
├── configs/
├── images/
└── ensp-project/
```

| Componente | Descripción |
| :--- | :--- |
| **`README.md`** | Guía completa: objetivos, topología, planificación de red, comandos y validaciones. |
| **`configs/`** | Configuraciones limpias (`.txt`) de cada equipo, listas para copiar y aplicar. |
| **`images/`** | Diagramas de topología y capturas de pantalla de validación en consola. |
| **`ensp-project/`** | Archivo de simulación (`.topo`) listo para abrir y ejecutar directamente en Huawei eNSP. |

---

## Requisitos de Software

* **Huawei eNSP**
* **Oracle VM VirtualBox**

---

## Licencia y Aviso Legal

Este proyecto está distribuido bajo los términos de la Licencia [MIT](LICENSE).

> **Aviso:** Todas las topologías y configuraciones son Pruebas de Concepto (PoC) elaboradas en entornos de simulación con fines personales y de validación técnica de arquitecturas de red.
