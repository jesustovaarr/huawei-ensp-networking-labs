# Laboratorio 05: OSPF Multi-Área (OSPFv2)

[![Huawei VRP](https://img.shields.io/badge/Huawei-VRP-red.svg)](https://e.huawei.com)
[![Device](https://img.shields.io/badge/Device-AR2220-blue.svg)]()
[![Protocol](https://img.shields.io/badge/Protocol-OSPFv2-green.svg)]()
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)]()

Práctica de laboratorio sobre enrutamiento dinámico OSPFv2 Multi-Área en Huawei VRP. Se parte de la topología del laboratorio anterior (IP Routing Basics), eliminando el enlace directo entre R2 y R3 para configurar a R1 como ABR (Area Border Router) entre el Área 0 y el Área 1, validando elección de DR/BDR, tipos de LSA, autenticación MD5 por área, anuncio de ruta por defecto y manipulación de costo.

---

## Topología de Red

![Topología del Laboratorio](./images/01-topology.jpg)

## Plan de Direccionamiento IP

| Dispositivo | Interfaz | Dirección IP / Máscara | Área OSPF | Rol |
| :--- | :--- | :--- | :---: | :--- |
| **R1** | GigabitEthernet0/0/1 | `10.0.12.1/24` | Área 0 | ABR / DR (forzado) |
| **R1** | GigabitEthernet0/0/0 | `10.0.13.1/24` | Área 1 | ABR |
| **R1** | LoopBack0 | `10.0.1.1/32` | Área 0 | Router ID `1.1.1.1` |
| **R2** | GigabitEthernet0/0/1 | `10.0.12.2/24` | Área 0 | Internal Router (`2.2.2.2`) |
| **R2** | LoopBack0 | `10.0.1.2/32` | Área 0 | - |
| **R3** | GigabitEthernet0/0/0 | `10.0.13.3/24` | Área 1 | Internal Router (`3.3.3.3`) |
| **R3** | LoopBack0 | `10.0.1.3/32` | Área 1 | - |

---

## Configuración Paso a Paso

### I. Pre-Configuración
Partiendo del laboratorio **04-ip-routing-basics**, se elimina el enlace directo entre R2 y R3 (GigabitEthernet0/0/2) y se retira el direccionamiento IP asociado en ambos equipos:

```text
[R2] interface GigabitEthernet0/0/2
[R2-GigabitEthernet0/0/2] undo ip address
[R2-GigabitEthernet0/0/2] quit

[R3] interface GigabitEthernet0/0/2
[R3-GigabitEthernet0/0/2] undo ip address
[R3-GigabitEthernet0/0/2] quit
```

### II. Configurar OSPF Multi-Área

#### Configurar R1
```text
[R1] router id 1.1.1.1
[R1] ospf 1
[R1-ospf-1] area 0
[R1-ospf-1-area-0.0.0.0] network 10.0.12.1 0.0.0.0
[R1-ospf-1-area-0.0.0.0] network 10.0.1.1 0.0.0.0
[R1-ospf-1-area-0.0.0.0] quit
[R1-ospf-1] area 1
[R1-ospf-1-area-0.0.0.1] network 10.0.13.1 0.0.0.0
[R1-ospf-1-area-0.0.0.1] quit
[R1-ospf-1] quit
```

#### Configurar R2
```text
[R2] router id 2.2.2.2
[R2] ospf 1
[R2-ospf-1] area 0
[R2-ospf-1-area-0.0.0.0] network 10.0.12.2 0.0.0.0
[R2-ospf-1-area-0.0.0.0] network 10.0.1.2 0.0.0.0
[R2-ospf-1-area-0.0.0.0] quit
[R2-ospf-1] quit
```

#### Configurar R3
```text
[R3] router id 3.3.3.3
[R3] ospf 1
[R3-ospf-1] area 1
[R3-ospf-1-area-0.0.0.1] network 10.0.13.3 0.0.0.0
[R3-ospf-1-area-0.0.0.1] network 10.0.1.3 0.0.0.0
[R3-ospf-1-area-0.0.0.1] quit
[R3-ospf-1] quit
```

### III. Verificar vecinos y el rol de ABR
```text
[R1] display ospf peer
[R1] display ospf brief
[R2] display ospf peer brief
[R3] display ospf peer brief
```

### IV. Elección del DR y BDR
Verificar el estado actual en los segmentos R1–R2 (Área 0) y R1–R3 (Área 1):
```text
[R1] display ospf interface GigabitEthernet0/0/1
[R2] display ospf interface GigabitEthernet0/0/1
[R1] display ospf interface GigabitEthernet0/0/0
[R3] display ospf interface GigabitEthernet0/0/0
```

Forzar a R1 como DR en el Área 0 aumentando su prioridad (la elección no es apropiativa, por lo que se reinicia la interfaz para aplicar el cambio):
```text
[R1] interface GigabitEthernet0/0/1
[R1-GigabitEthernet0/0/1] ospf dr-priority 100
[R1-GigabitEthernet0/0/1] shutdown
[R1-GigabitEthernet0/0/1] undo shutdown
[R1-GigabitEthernet0/0/1] quit
```

### V. Observar Tipos de LSA

| Tipo | Nombre | Generado por | Alcance |
| :--- | :--- | :--- | :--- |
| Type 1 | Router LSA | Cada router | Solo dentro del área |
| Type 2 | Network LSA | DR del segmento | Solo dentro del área |
| Type 3 | Summary LSA | ABR | Cruza entre áreas |
| Type 5 | AS External LSA | ASBR | Todo el dominio OSPF |

```text
[R1] display ospf lsdb
[R2] display ospf lsdb
[R3] display ospf lsdb
```

### VI. Configurar autenticación MD5 por área

En Área 0 (R1 y R2):
```text
[R1] ospf 1
[R1-ospf-1] area 0
[R1-ospf-1-area-0.0.0.0] authentication-mode md5 1 cipher Huawei
[R1-ospf-1-area-0.0.0.0] quit
[R1-ospf-1] quit

[R2] ospf 1
[R2-ospf-1] area 0
[R2-ospf-1-area-0.0.0.0] authentication-mode md5 1 cipher Huawei
[R2-ospf-1-area-0.0.0.0] quit
[R2-ospf-1] quit
```

En Área 1 (R1 y R3):
```text
[R1] ospf 1
[R1-ospf-1] area 1
[R1-ospf-1-area-0.0.0.1] authentication-mode md5 1 cipher Huawei
[R1-ospf-1-area-0.0.0.1] quit
[R1-ospf-1] quit

[R3] ospf 1
[R3-ospf-1] area 1
[R3-ospf-1-area-0.0.0.1] authentication-mode md5 1 cipher Huawei
[R3-ospf-1-area-0.0.0.1] quit
[R3-ospf-1] quit
```

Verificar recuperación de adyacencias:
```text
[R1] display ospf peer brief
```

### VII. Anunciar ruta por defecto desde R1
```text
[R1] undo ip route-static 0.0.0.0 10.0.12.2
[R1] ip route-static 0.0.0.0 0 NULL0
[R1] ospf 1
[R1-ospf-1] default-route-advertise always
[R1-ospf-1] quit
```

Verificar la tabla de enrutamiento y el LSA Type 5 en R2 y R3:
```text
[R2] display ip routing-table
[R3] display ip routing-table
[R2] display ospf lsdb
[R3] display ospf lsdb
```

### VIII. Manipular Costo
Consultar el costo actual hacia la LoopBack0 de R3 y elevar temporalmente el costo en GE0/0/0 para observar el cambio en la tabla de rutas:
```text
[R1] display ip routing-table 10.0.1.3

[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] ospf cost 50
[R1-GigabitEthernet0/0/0] quit

[R3] interface GigabitEthernet0/0/0
[R3-GigabitEthernet0/0/0] ospf cost 50
[R3-GigabitEthernet0/0/0] quit

[R1] display ip routing-table
[R3] display ip routing-table
```

Restaurar el costo original:
```text
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] undo ospf cost
[R1-GigabitEthernet0/0/0] quit

[R3] interface GigabitEthernet0/0/0
[R3-GigabitEthernet0/0/0] undo ospf cost
[R3-GigabitEthernet0/0/0] quit
```

---

## Recursos del Laboratorio

* **Configuraciones de los equipos:**
  * [Configuración Router R1](./configs/R1.txt)
  * [Configuración Router R2](./configs/R2.txt)
  * [Configuración Router R3](./configs/R3.txt)
* **Proyecto eNSP:**
  * [Topología](./ensp-project/OSPF-Multi-Area.topo)

---

[Volver a la Página Principal](../README.md)
