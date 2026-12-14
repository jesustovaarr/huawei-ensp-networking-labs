# Laboratorio 11: SNMPv1, SNMPv2c y SNMPv3 (Network Management)

![Huawei VRP](https://img.shields.io/badge/Huawei-VRP-red.svg)
![Device](https://img.shields.io/badge/Device-AR2220-blue.svg)
![Protocol](https://img.shields.io/badge/Protocol-SNMPv1%20%2F%20v2c%20%2F%20v3-green.svg)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)

Práctica de laboratorio sobre **gestión de red mediante SNMP en Huawei VRP**. Se implementa conectividad base con OSPF, **SNMPv1** en R1, **SNMPv2c** en R2 y **SNMPv3** en R3 con vistas MIB restringidas (`system`), grupo USM, autenticación **SHA** y cifrado **AES128**, además de generación y verificación local de *traps*.

---

## Topología de Red

![Topología del Laboratorio](./images/01-topology.png)

## Plan de Direccionamiento IP


| Dispositivo | Interfaz             | Dirección IP / Máscara | Versión SNMP |
| :----------- | :-------------------- | :---------------------- | :------------: |
| **R1**      | GigabitEthernet0/0/0 | `20.20.20.1/24`        | SNMPv1       |
| **R1**      | GigabitEthernet0/0/2 | `30.30.30.1/24`        | -            |
| **R2**      | GigabitEthernet0/0/0 | `20.20.20.2/24`        | SNMPv2c      |
| **R2**      | GigabitEthernet0/0/1 | `40.40.40.2/24`        | -            |
| **R3**      | GigabitEthernet0/0/1 | `40.40.40.3/24`        | -            |
| **R3**      | GigabitEthernet0/0/2 | `30.30.30.3/24`        | SNMPv3       |


---

## Configuración Paso a Paso

### I. Direccionamiento IP y OSPF

```text
# R1
<Huawei> system-view
[Huawei] sysname R1
[R1] interface GigabitEthernet 0/0/0
[R1-GigabitEthernet0/0/0] ip address 20.20.20.1 24
[R1-GigabitEthernet0/0/0] quit
[R1] interface GigabitEthernet 0/0/2
[R1-GigabitEthernet0/0/2] ip address 30.30.30.1 24
[R1-GigabitEthernet0/0/2] quit
[R1] ospf 1
[R1-ospf-1] area 0
[R1-ospf-1-area-0.0.0.0] network 20.20.20.0 0.0.0.255
[R1-ospf-1-area-0.0.0.0] network 30.30.30.0 0.0.0.255
[R1-ospf-1-area-0.0.0.0] quit
[R1-ospf-1] quit

# R2
<Huawei> system-view
[Huawei] sysname R2
[R2] interface GigabitEthernet 0/0/0
[R2-GigabitEthernet0/0/0] ip address 20.20.20.2 24
[R2-GigabitEthernet0/0/0] quit
[R2] interface GigabitEthernet 0/0/1
[R2-GigabitEthernet0/0/1] ip address 40.40.40.2 24
[R2-GigabitEthernet0/0/1] quit
[R2] ospf 1
[R2-ospf-1] area 0
[R2-ospf-1-area-0.0.0.0] network 20.20.20.0 0.0.0.255
[R2-ospf-1-area-0.0.0.0] network 40.40.40.0 0.0.0.255
[R2-ospf-1-area-0.0.0.0] quit
[R2-ospf-1] quit

# R3
<Huawei> system-view
[Huawei] sysname R3
[R3] interface GigabitEthernet 0/0/1
[R3-GigabitEthernet0/0/1] ip address 40.40.40.3 24
[R3-GigabitEthernet0/0/1] quit
[R3] interface GigabitEthernet 0/0/2
[R3-GigabitEthernet0/0/2] ip address 30.30.30.3 24
[R3-GigabitEthernet0/0/2] quit
[R3] ospf 1
[R3-ospf-1] area 0
[R3-ospf-1-area-0.0.0.0] network 40.40.40.0 0.0.0.255
[R3-ospf-1-area-0.0.0.0] network 30.30.30.0 0.0.0.255
[R3-ospf-1-area-0.0.0.0] quit
[R3-ospf-1] quit
```

Verificación OSPF:

```text
<R1> display ospf peer brief
<R1> display ip routing-table
```

---

### II. SNMPv1 en R1 y SNMPv2c en R2

#### SNMPv1 en R1 (autenticación por community)

```text
[R1] snmp-agent
[R1] snmp-agent sys-info version v1
[R1] snmp-agent community read jesusread
[R1] snmp-agent community write jesuswrite
[R1] snmp-agent trap enable
[R1] snmp-agent target-host trap-paramsname R1trap v1 securityname jesusread
[R1] snmp-agent target-host trap-hostname R1nms address 20.20.20.254 udp-port 162 trap-paramsname R1trap
[R1] snmp-agent trap source GigabitEthernet 0/0/0
```

#### SNMPv2c en R2

```text
[R2] snmp-agent
[R2] snmp-agent sys-info version v2c
[R2] snmp-agent community read jesusread
[R2] snmp-agent community write jesuswrite
[R2] snmp-agent trap enable
[R2] snmp-agent target-host trap-paramsname R2trap v2c securityname jesusread
[R2] snmp-agent target-host trap-hostname R2nms address 40.40.40.254 udp-port 162 trap-paramsname R2trap
[R2] snmp-agent trap source GigabitEthernet 0/0/0
```

---

### III. SNMPv3 en R3

Se restringe el acceso a la rama `system` (`1.3.6.1.2.1.1`) del árbol MIB, se crea el grupo `GrupoR3` con privacidad y el usuario `AdminR3` con autenticación **SHA** y cifrado **AES128**.

![Árbol MIB](./images/02-mib-tree.png)

```text
[R3] snmp-agent
[R3] snmp-agent sys-info version v3
[R3] snmp-agent mib-view system-view include 1.3.6.1.2.1.1

[R3] snmp-agent group v3 GrupoR3 privacy read-view system-view write-view system-view notify-view system-view

[R3] snmp-agent usm-user v3 AdminR3 GrupoR3
[R3] snmp-agent usm-user v3 AdminR3 GrupoR3 authentication-mode sha HCIA@Datacom123 privacy-mode aes128 HCIA@Datacom123

[R3] snmp-agent target-host trap-paramsname R3trap v3 securityname AdminR3 privacy
[R3] snmp-agent target-host trap-hostname R3nms address 30.30.30.254 trap-paramsname R3trap
[R3] snmp-agent trap source GigabitEthernet 0/0/2
[R3] snmp-agent trap enable
```

---

### IV. Verificación por CLI y Generación de Traps

#### Comprobación en R1, R2 y R3

```text
# R1 (v1)
<R1> display snmp-agent sys-info
<R1> display snmp-agent community read
<R1> display snmp-agent target-host

# R2 (v2c)
<R2> display snmp-agent sys-info
<R2> display snmp-agent community read
<R2> display snmp-agent target-host

# R3 (v3)
<R3> display snmp-agent sys-info
<R3> display snmp-agent usm-user
<R3> display snmp-agent group
<R3> display snmp-agent mib-view
<R3> display snmp-agent target-host
```

#### Provocar y verificar un trap en R1

```text
[R1] interface GigabitEthernet 0/0/2
[R1-GigabitEthernet0/0/2] shutdown
<R1> display snmp-agent trap all
[R1-GigabitEthernet0/0/2] undo shutdown
```

---

## Recursos del Laboratorio

- **Configuraciones de los equipos:**
  - [Configuración Router R1](./configs/R1.txt)
  - [Configuración Router R2](./configs/R2.txt)
  - [Configuración Router R3](./configs/R3.txt)
- **Proyecto eNSP:**
  - [Topología](./ensp-project/SNMP.topo)

---

[Volver a la Página Principal](../README.md)