# Laboratorio 12: Infraestructura IPv6 

![Huawei VRP](https://img.shields.io/badge/Huawei-VRP-red.svg)
![Device](https://img.shields.io/badge/Device-AR2220-blue.svg)
![Protocol](https://img.shields.io/badge/Protocol-IPv6%20%2F%20DHCPv6%20%2F%20OSPFv3-green.svg)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)

Práctica de laboratorio sobre infraestructura IPv6 en Huawei VRP. R2 actúa como servidor con direcciones GUA estáticas y *Router Advertisements* (RA): **R1** obtiene su dirección mediante **SLAAC (EUI-64)** y **R3** mediante **DHCPv6 Stateful** (`M=1`, `O=1`). Finalmente se configura **Anycast** anunciado mediante **OSPFv3**.

---

## Topología de Red

![Topología del Laboratorio](./images/01-topology.jpg)

## Plan de Direccionamiento IPv6


| Dispositivo | Interfaz             | Dirección IPv6 / Prefijo   | Método o Rol               |
| :----------- | :-------------------- | :-------------------------- | :-------------------------- |
| **R1**      | GigabitEthernet0/0/1 | `2000:0012::/64` (EUI-64)  | Cliente SLAAC              |
| **R1**      | LoopBack1            | `2001:DB8:FFFF::53/128`    | Anycast (OSPFv3)           |
| **R2**      | GigabitEthernet0/0/1 | `2000:0012::2/64`          | Estática y RA (SLAAC)      |
| **R2**      | GigabitEthernet0/0/2 | `2000:0023::2/64`          | Estática y Servidor DHCPv6 |
| **R3**      | GigabitEthernet0/0/2 | `2000:0023::/64` (`pool1`) | Cliente DHCPv6 Stateful    |
| **R3**      | LoopBack1            | `2001:DB8:FFFF::53/128`    | Anycast (OSPFv3)           |


---

## Configuración Paso a Paso

### I. Configuración Inicial y Habilitar IPv6

```text
# Mismo procedimento para R1, R2 y R3
<Huawei> system-view
[Huawei] sysname R1
[R1] undo info-center enable
[R1] ipv6
```

---

### II. Direccionamiento Estático y Router Advertisements en R2

#### Direcciones GUA estáticas en R2

```text
[R2] interface GigabitEthernet 0/0/1
[R2-GigabitEthernet0/0/1] ipv6 enable
[R2-GigabitEthernet0/0/1] ipv6 address 2000:0012::2 64
[R2-GigabitEthernet0/0/1] ipv6 address auto link-local
[R2-GigabitEthernet0/0/1] quit

[R2] interface GigabitEthernet 0/0/2
[R2-GigabitEthernet0/0/2] ipv6 enable
[R2-GigabitEthernet0/0/2] ipv6 address 2000:0023::2 64
[R2-GigabitEthernet0/0/2] ipv6 address auto link-local
[R2-GigabitEthernet0/0/2] quit
```

#### Habilitar RA en R2 (SLAAC hacia R1 y Stateful hacia R3)

```text
# Hacia R1 (sin flags -> SLAAC)
[R2] interface GigabitEthernet 0/0/1
[R2-GigabitEthernet0/0/1] undo ipv6 nd ra halt
[R2-GigabitEthernet0/0/1] quit

# Hacia R3 (M=1, O=1 -> DHCPv6 Stateful)
[R2] interface GigabitEthernet 0/0/2
[R2-GigabitEthernet0/0/2] undo ipv6 nd ra halt
[R2-GigabitEthernet0/0/2] ipv6 nd autoconfig managed-address-flag
[R2-GigabitEthernet0/0/2] ipv6 nd autoconfig other-flag
[R2-GigabitEthernet0/0/2] quit
```

---

### III. Servidor DHCPv6 en R2 y Clientes (R1 SLAAC y R3 DHCPv6)

#### Servidor DHCPv6 en R2

```text
[R2] dhcp enable
[R2] dhcpv6 pool pool1
[R2-dhcpv6-pool-pool1] address prefix 2000:0023::/64
[R2-dhcpv6-pool-pool1] dns-server 2000:0023::2
[R2-dhcpv6-pool-pool1] quit

[R2] interface GigabitEthernet 0/0/2
[R2-GigabitEthernet0/0/2] dhcpv6 server pool1
[R2-GigabitEthernet0/0/2] quit
```

#### Cliente SLAAC en R1

```text
[R1] interface GigabitEthernet 0/0/1
[R1-GigabitEthernet0/0/1] ipv6 enable
[R1-GigabitEthernet0/0/1] ipv6 address auto link-local
[R1-GigabitEthernet0/0/1] ipv6 address auto global
[R1-GigabitEthernet0/0/1] ipv6 address auto global default
[R1-GigabitEthernet0/0/1] quit
```

#### Cliente DHCPv6 Stateful en R3

```text
[R3] dhcp enable
[R3] interface GigabitEthernet 0/0/2
[R3-GigabitEthernet0/0/2] ipv6 enable
[R3-GigabitEthernet0/0/2] ipv6 address auto link-local
[R3-GigabitEthernet0/0/2] ipv6 address auto dhcp
[R3-GigabitEthernet0/0/2] ipv6 address auto global default
[R3-GigabitEthernet0/0/2] quit
```

#### Verificación de IPs asignadas

```text
[R1] display ipv6 interface GigabitEthernet 0/0/1
[R3] display ipv6 interface GigabitEthernet 0/0/2
```

---

### IV. Anycast con OSPFv3

#### Crear LoopBack1 Anycast en R1 y R3

```text
# En R1 y R3
[R1] interface LoopBack 1
[R1-LoopBack1] ipv6 enable
[R1-LoopBack1] ipv6 address 2001:DB8:FFFF::53 128
[R1-LoopBack1] quit
```

#### Configurar OSPFv3

```text
# R1
[R1] ospfv3 1
[R1-ospfv3-1] router-id 1.1.1.1
[R1-ospfv3-1] quit
[R1] interface GigabitEthernet 0/0/1
[R1-GigabitEthernet0/0/1] ospfv3 1 area 0.0.0.0
[R1-GigabitEthernet0/0/1] quit
[R1] interface LoopBack 1
[R1-LoopBack1] ospfv3 1 area 0.0.0.0
[R1-LoopBack1] quit

# R2
[R2] ospfv3 1
[R2-ospfv3-1] router-id 2.2.2.2
[R2-ospfv3-1] quit
[R2] interface GigabitEthernet 0/0/1
[R2-GigabitEthernet0/0/1] ospfv3 1 area 0.0.0.0
[R2-GigabitEthernet0/0/1] quit
[R2] interface GigabitEthernet 0/0/2
[R2-GigabitEthernet0/0/2] ospfv3 1 area 0.0.0.0
[R2-GigabitEthernet0/0/2] quit

# R3
[R3] ospfv3 1
[R3-ospfv3-1] router-id 3.3.3.3
[R3-ospfv3-1] quit
[R3] interface GigabitEthernet 0/0/2
[R3-GigabitEthernet0/0/2] ospfv3 1 area 0.0.0.0
[R3-GigabitEthernet0/0/2] quit
[R3] interface LoopBack 1
[R3-LoopBack1] ospfv3 1 area 0.0.0.0
[R3-LoopBack1] quit
```

#### Verificación OSPFv3 y Anycast en R2

```text
[R2] display ospfv3 peer
[R2] display ipv6 routing-table
```

---

## Recursos del Laboratorio

- **Configuraciones de los equipos:**
  - [Configuración Router R1](./configs/R1.txt)
  - [Configuración Router R2](./configs/R2.txt)
  - [Configuración Router R3](./configs/R3.txt)
- **Proyecto eNSP:**
  - [Topología](./ensp-project/IPv6.topo)

---

[Volver a la Página Principal](../README.md)