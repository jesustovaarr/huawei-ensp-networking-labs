# Laboratorio 10: WAN Technologies (PPP, PAP, CHAP y PPPoE)

[![Huawei VRP](https://img.shields.io/badge/Huawei-VRP-red.svg)](https://e.huawei.com)
[![Device](https://img.shields.io/badge/Device-AR2220%20%2F%20S3700-blue.svg)]()
[![Protocol](https://img.shields.io/badge/Protocol-PPP%20%2F%20PPPoE%20%2F%20OSPF-green.svg)]()
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)]()

Práctica de laboratorio sobre tecnologías WAN en Huawei VRP. Se configura un enlace serial **PPP** entre R1 y R2 validando autenticación **PAP** y **CHAP** (incluyendo pruebas de falla), y un enlace **PPPoE** (Servidor en R2, Cliente Dialer en R3) integrado con OSPF para conectividad extremo a extremo entre las LANs.

---

## Topología de Red

![Topología del Laboratorio](./images/01-topology.jpg)

## Plan de Direccionamiento IP

| Dispositivo | Interfaz | Dirección IP / Máscara | Rol |
| :--- | :--- | :--- | :--- |
| **R1** | GigabitEthernet0/0/0 | `192.168.10.254/24` | LAN PC1 |
| **R1** | Serial4/0/0 | `10.10.10.1/30` | Enlace PPP (Autenticador) |
| **R2** | Serial4/0/0 | `10.10.10.2/30` | Enlace PPP (Par) |
| **R2** | GigabitEthernet0/0/1 | `192.168.20.254/24` | LAN PC2 |
| **R2** | Virtual-Template1 (GE0/0/0) | `10.10.20.1/30` | Servidor PPPoE |
| **R3** | Dialer1 (GE0/0/0) | Negociada (`10.10.20.0/30`) | Cliente PPPoE |
| **R3** | GigabitEthernet0/0/1 | `192.168.30.254/24` | LAN PC3 |
| **PCs** | Ethernet0/0/1 | `192.168.{10,20,30}.1/24` | Hosts finales |

---

## Configuración Paso a Paso

### I. Configuración Básica

#### Configurar R1, R2 y R3
```text
# R1
<Huawei> system-view
[Huawei] sysname R1
[R1] undo info-center enable
[R1] interface GigabitEthernet 0/0/0
[R1-GigabitEthernet0/0/0] ip address 192.168.10.254 24
[R1-GigabitEthernet0/0/0] quit
[R1] interface Serial 4/0/0
[R1-Serial4/0/0] ip address 10.10.10.1 30
[R1-Serial4/0/0] link-protocol ppp
[R1-Serial4/0/0] quit
[R1] ospf 1
[R1-ospf-1] area 0
[R1-ospf-1-area-0.0.0.0] network 192.168.10.0 0.0.0.255
[R1-ospf-1-area-0.0.0.0] network 10.10.10.0 0.0.0.3
[R1-ospf-1-area-0.0.0.0] quit
[R1-ospf-1] quit

# R2
<Huawei> system-view
[Huawei] sysname R2
[R2] undo info-center enable
[R2] interface GigabitEthernet 0/0/1
[R2-GigabitEthernet0/0/1] ip address 192.168.20.254 24
[R2-GigabitEthernet0/0/1] quit
[R2] interface Serial 4/0/0
[R2-Serial4/0/0] ip address 10.10.10.2 30
[R2-Serial4/0/0] link-protocol ppp
[R2-Serial4/0/0] quit
[R2] ospf 1
[R2-ospf-1] area 0
[R2-ospf-1-area-0.0.0.0] network 192.168.20.0 0.0.0.255
[R2-ospf-1-area-0.0.0.0] network 10.10.10.0 0.0.0.3
[R2-ospf-1-area-0.0.0.0] quit
[R2-ospf-1] quit

# R3
<Huawei> system-view
[Huawei] sysname R3
[R3] undo info-center enable
[R3] interface GigabitEthernet 0/0/1
[R3-GigabitEthernet0/0/1] ip address 192.168.30.254 24
[R3-GigabitEthernet0/0/1] quit
```

#### Configurar PCs y verificar conectividad básica
- **PC1:** `192.168.10.1/24`, GW `192.168.10.254`
- **PC2:** `192.168.20.1/24`, GW `192.168.20.254`
- **PC3:** `192.168.30.1/24`, GW `192.168.30.254`

```text
[R1] display ip interface brief
[R1] display ospf peer brief
[R1] ping 10.10.10.2
```

---

### II. Escenario 1: Autenticación PAP

PAP utiliza un *handshake* de dos vías donde la contraseña viaja en texto plano.

```text
# R1 (Autenticador)
[R1] aaa
[R1-aaa] local-user cisco password cipher 1234
[R1-aaa] local-user cisco service-type ppp
[R1-aaa] quit
[R1] interface Serial 4/0/0
[R1-Serial4/0/0] ppp authentication-mode pap
[R1-Serial4/0/0] quit

# R2 (Par)
[R2] interface Serial 4/0/0
[R2-Serial4/0/0] ppp pap local-user cisco password cipher 1234
[R2-Serial4/0/0] quit

# Forzar renegociación LCP en R1
[R1] interface Serial 4/0/0
[R1-Serial4/0/0] shutdown
[R1-Serial4/0/0] undo shutdown
[R1-Serial4/0/0] quit
```

Verificación PAP:
```text
[R1] display ip interface brief
[R1] display interface Serial 4/0/0
[R1] ping 10.10.10.2
```

#### Prueba de Falla PAP
Introduzca intencionalmente una contraseña incorrecta para observar el comportamiento:

1. **Credencial incorrecta en R2:**
```text
[R2] interface Serial 4/0/0
[R2-Serial4/0/0] undo ppp pap local-user
[R2-Serial4/0/0] ppp pap local-user cisco password cipher INCORRECTA
[R2-Serial4/0/0] quit
```

2. **Forzar renegociación en R1 y verificar que el enlace cae:**
```text
[R1] interface Serial 4/0/0
[R1-Serial4/0/0] shutdown
[R1-Serial4/0/0] undo shutdown
[R1-Serial4/0/0] quit

[R1] display ip interface brief
[R1] display interface Serial 4/0/0
```

3. **Restaurar credencial correcta y verificar que vuelve a `up/up`:**
```text
[R2] interface Serial 4/0/0
[R2-Serial4/0/0] undo ppp pap local-user
[R2-Serial4/0/0] ppp pap local-user cisco password cipher 1234
[R2-Serial4/0/0] quit

[R1] interface Serial 4/0/0
[R1-Serial4/0/0] shutdown
[R1-Serial4/0/0] undo shutdown
[R1-Serial4/0/0] quit
```

---

### III. Escenario 2: Autenticación CHAP

CHAP utiliza un *handshake* de tres vías con hash MD5; la contraseña nunca viaja por el enlace.

#### Limpieza de PAP y configuración CHAP
```text
# Limpieza en R1 y R2
[R1] interface Serial 4/0/0
[R1-Serial4/0/0] undo ppp authentication-mode
[R1-Serial4/0/0] quit
[R2] interface Serial 4/0/0
[R2-Serial4/0/0] undo ppp pap local-user
[R2-Serial4/0/0] quit

# R1 (Autenticador)
[R1] aaa
[R1-aaa] local-user huawei password cipher huawei123
[R1-aaa] local-user huawei service-type ppp
[R1-aaa] quit
[R1] interface Serial 4/0/0
[R1-Serial4/0/0] ppp authentication-mode chap
[R1-Serial4/0/0] quit

# R2 (Par)
[R2] interface Serial 4/0/0
[R2-Serial4/0/0] ppp chap user huawei
[R2-Serial4/0/0] ppp chap password cipher huawei123
[R2-Serial4/0/0] quit

# Forzar renegociación en R1
[R1] interface Serial 4/0/0
[R1-Serial4/0/0] shutdown
[R1-Serial4/0/0] undo shutdown
[R1-Serial4/0/0] quit
```

Verificación CHAP:
```text
[R1] display ip interface brief
[R1] display interface Serial 4/0/0
[R1] ping 10.10.10.2
```

#### Prueba de Falla CHAP
En CHAP la falla ocurre porque el hash MD5 que calcula R2 no coincide con el que calcula R1:

1. **Contraseña incorrecta en R2:**
```text
[R2] interface Serial 4/0/0
[R2-Serial4/0/0] undo ppp chap password
[R2-Serial4/0/0] ppp chap password cipher INCORRECTA
[R2-Serial4/0/0] quit
```

2. **Forzar renegociación en R1 y verificar que el enlace cae:**
```text
[R1] interface Serial 4/0/0
[R1-Serial4/0/0] shutdown
[R1-Serial4/0/0] undo shutdown
[R1-Serial4/0/0] quit

[R1] display ip interface brief
```

3. **Restaurar contraseña correcta y verificar que vuelve a `up/up`:**
```text
[R2] interface Serial 4/0/0
[R2-Serial4/0/0] undo ppp chap password
[R2-Serial4/0/0] ppp chap password cipher huawei123
[R2-Serial4/0/0] quit

[R1] interface Serial 4/0/0
[R1-Serial4/0/0] shutdown
[R1-Serial4/0/0] undo shutdown
[R1-Serial4/0/0] quit
```

---

### IV. Escenario 3: PPPoE

PPPoE encapsula tramas PPP dentro de Ethernet. R2 actúa como servidor PPPoE y R3 como cliente mediante interfaz `Dialer 1` sobre `GE0/0/0`.

#### Servidor PPPoE (R2)
```text
[R2] ip pool pppoe_pool
[R2-ip-pool-pppoe_pool] network 10.10.20.0 mask 30
[R2-ip-pool-pppoe_pool] gateway-list 10.10.20.1
[R2-ip-pool-pppoe_pool] quit

[R2] aaa
[R2-aaa] local-user pppoe password cipher jueves
[R2-aaa] local-user pppoe service-type ppp
[R2-aaa] quit

[R2] interface Virtual-Template 1
[R2-Virtual-Template1] ppp authentication-mode chap
[R2-Virtual-Template1] remote address pool pppoe_pool
[R2-Virtual-Template1] ip address 10.10.20.1 30
[R2-Virtual-Template1] quit

[R2] interface GigabitEthernet 0/0/0
[R2-GigabitEthernet0/0/0] pppoe-server bind virtual-template 1
[R2-GigabitEthernet0/0/0] quit

[R2] ospf 1
[R2-ospf-1] area 0
[R2-ospf-1-area-0.0.0.0] network 10.10.20.0 0.0.0.3
[R2-ospf-1-area-0.0.0.0] network 192.168.20.0 0.0.0.255
[R2-ospf-1-area-0.0.0.0] quit
[R2-ospf-1] quit
```

#### Cliente PPPoE (R3)
```text
[R3] interface Dialer 1
[R3-Dialer1] ppp chap user pppoe
[R3-Dialer1] ppp chap password cipher jueves
[R3-Dialer1] ip address ppp-negotiate
[R3-Dialer1] dialer user pppoe
[R3-Dialer1] dialer bundle 1
[R3-Dialer1] quit

[R3] interface GigabitEthernet 0/0/0
[R3-GigabitEthernet0/0/0] pppoe-client dial-bundle-number 1
[R3-GigabitEthernet0/0/0] quit

[R3] ospf 1
[R3-ospf-1] area 0
[R3-ospf-1-area-0.0.0.0] network 192.168.30.0 0.0.0.255
[R3-ospf-1-area-0.0.0.0] network 10.10.20.0 0.0.0.3
[R3-ospf-1-area-0.0.0.0] quit
[R3-ospf-1] quit
```

#### Verificación PPPoE y conectividad extremo a extremo
```text
[R2] display pppoe-server session all
[R3] display pppoe-client session summary
[R3] display ip interface brief
[R2] display interface Virtual-Template 1
[R3] display ip routing-table

[R3] ping 10.10.20.1
[R3] ping 10.10.10.1
[R1] ping 192.168.30.254
[R1] ping 192.168.30.1
# Desde PC1: ping 192.168.30.1
```

---

## Recursos del Laboratorio

* **Configuraciones de los equipos:**
  * [Configuración Router R1](./configs/R1.txt)
  * [Configuración Router R2](./configs/R2.txt)
  * [Configuración Router R3](./configs/R3.txt)
* **Proyecto eNSP:**
  * [Topología](./ensp-project/WAN-Technologies.topo)

---

[Volver a la Página Principal](../README.md)
