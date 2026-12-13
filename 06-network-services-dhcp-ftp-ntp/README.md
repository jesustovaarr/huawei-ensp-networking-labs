# Laboratorio 06: Network Services & Applications (FTP, DHCP, NTP)

[![Huawei VRP](https://img.shields.io/badge/Huawei-VRP-red.svg)](https://e.huawei.com)
[![Device](https://img.shields.io/badge/Device-AR2220%20%2F%20S5700-blue.svg)]()
[![Protocol](https://img.shields.io/badge/Protocol-FTP%20%2F%20DHCP%20%2F%20NTP-green.svg)]()
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)]()

Práctica de laboratorio sobre servicios de red en Huawei VRP. Se implementa un **servidor FTP** en R2 para gestión de archivos desde R1, un **servidor DHCP con DHCP Relay** (pool global y reserva estática por MAC) para la LAN de PC1/PC2, y un **servidor NTP Master** con sincronización de clientes.

---

## Topología de Red

![Topología del Laboratorio](./images/01-topology.jpg)

## Plan de Direccionamiento IP

| Dispositivo | Interfaz | Dirección IP / Máscara | Segmento / Rol |
| :--- | :--- | :--- | :--- |
| **R1** | GigabitEthernet0/0/1 | `192.168.1.1/24` | LAN (DHCP Relay) |
| **R1** | GigabitEthernet0/0/2 | `10.0.12.1/24` | Enlace R1–R2 |
| **R2** | GigabitEthernet0/0/1 | `10.0.12.2/24` | Servidor FTP / DHCP / NTP Master |
| **R2** | GigabitEthernet0/0/2 | `10.0.23.2/24` | Enlace R2–R3 |
| **R3** | GigabitEthernet0/0/2 | `10.0.23.3/24` | Cliente NTP |
| **PC1 / PC2** | Ethernet0/0/1 | DHCP (`192.168.1.0/24`) | Clientes DHCP |

---

## Configuración Paso a Paso

### I. Configuración Básica

#### Configurar R2
```text
<Huawei> system-view
[Huawei] sysname R2
[R2] undo info-center enable
[R2] interface GigabitEthernet 0/0/1
[R2-GigabitEthernet0/0/1] ip address 10.0.12.2 24
[R2-GigabitEthernet0/0/1] quit
[R2] interface GigabitEthernet 0/0/2
[R2-GigabitEthernet0/0/2] ip address 10.0.23.2 24
[R2-GigabitEthernet0/0/2] quit
```

#### Configurar R1
```text
<Huawei> system-view
[Huawei] sysname R1
[R1] undo info-center enable
[R1] interface GigabitEthernet 0/0/2
[R1-GigabitEthernet0/0/2] ip address 10.0.12.1 24
[R1-GigabitEthernet0/0/2] quit
[R1] interface GigabitEthernet 0/0/1
[R1-GigabitEthernet0/0/1] ip address 192.168.1.1 24
[R1-GigabitEthernet0/0/1] quit
```

#### Configurar R3
```text
<Huawei> system-view
[Huawei] sysname R3
[R3] undo info-center enable
[R3] interface GigabitEthernet 0/0/2
[R3-GigabitEthernet0/0/2] ip address 10.0.23.3 24
[R3-GigabitEthernet0/0/2] quit
```

#### Verificar conectividad
```text
[R1] ping 10.0.12.2
[R3] ping 10.0.23.2
```

---

### II. Configuración FTP

#### Preparar archivos de prueba en R1 y R2
```text
<R1> save config_r1.cfg
<R2> save config_r2.cfg
<R1> dir flash:
<R2> dir flash:
```

#### Habilitar servidor FTP y usuario local en R2
```text
[R2] ftp server enable
[R2] aaa
[R2-aaa] local-user ftpuser password cipher Huawei
[R2-aaa] local-user ftpuser service-type ftp
[R2-aaa] local-user ftpuser privilege level 15
[R2-aaa] local-user ftpuser ftp-directory flash:
[R2-aaa] quit
```

#### Conectarse desde R1 y operar archivos
```text
<R1> ftp 10.0.12.2
# User: ftpuser - Password: Huawei
[R1-ftp] ls
[R1-ftp] ascii
[R1-ftp] get config_r2.cfg
[R1-ftp] put config_r1.cfg
[R1-ftp] delete config_r2.cfg
[R1-ftp] bye
```

Verificar en R2 que `config_r1.cfg` aparece en `flash:`:
```text
<R2> dir flash:
```

---

### III. Configuración DHCP

#### Caso 1: Pool global con DHCP Relay

En este modo el servidor DHCP y el cliente están en redes distintas, separados por un router. PC1 está en la red `192.168.1.0/24` y el servidor R2 está en `10.0.12.0/24`. Como los broadcasts de DHCP no atraviesan routers, R1 será el agente relay: intercepta la solicitud de PC1, la convierte en unicast y la reenvía a R2. R2 responde con una IP del pool y R1 la entrega a PC1.

En **R2** (Servidor DHCP):
```text
[R2] dhcp enable
[R2] ip pool LAN1-POOL
[R2-ip-pool-LAN1-POOL] network 192.168.1.0 mask 24
[R2-ip-pool-LAN1-POOL] gateway-list 192.168.1.1
[R2-ip-pool-LAN1-POOL] dns-list 8.8.8.8
[R2-ip-pool-LAN1-POOL] lease day 1 hour 0
[R2-ip-pool-LAN1-POOL] quit

[R2] interface GigabitEthernet 0/0/1
[R2-GigabitEthernet0/0/1] dhcp select global
[R2-GigabitEthernet0/0/1] quit

[R2] ip route-static 192.168.1.0 24 10.0.12.1
```

En **R1** (Agente DHCP Relay):
```text
[R1] dhcp enable
[R1] interface GigabitEthernet 0/0/1
[R1-GigabitEthernet0/0/1] dhcp select relay
[R1-GigabitEthernet0/0/1] dhcp relay server-ip 10.0.12.2
[R1-GigabitEthernet0/0/1] quit
```

En **PC1**, activar **DHCP** en `Basic Config` → `Apply`, y verificar:
```text
[R2] display ip pool name LAN1-POOL
[R1] display dhcp relay all
```
En la terminal de PC1: `ipconfig`.

#### Caso 2: Asignación estática por MAC mediante DHCP Relay

En este modo, el servidor R2 entregará una dirección IP específica (192.168.1.100) a PC2 basándose en su dirección MAC, utilizando el mismo servidor DHCP y agente Relay que en el Caso 1.

Obtener la MAC de **PC2** en `Basic Config` y vincularla en el pool de R2:

```text
[R2] ip pool LAN1-POOL
[R2-ip-pool-LAN1-POOL] static-bind ip-address 192.168.1.100 mac-address xxxx-xxxx-xxxx
[R2-ip-pool-LAN1-POOL] quit
```

Activar **DHCP** en PC2 y verificar con `ipconfig` y en R2:
```text
[R2] display ip pool name LAN1-POOL
```

---

### IV. Configuración NTP

#### Configurar R2 como NTP Master (stratum 1)
```text
[R2] ntp-service refclock-master 1
[R2] display ntp-service status
```

#### Configurar R1 y R3 como clientes NTP
```text
[R1] ntp-service unicast-server 10.0.12.2
[R3] ntp-service unicast-server 10.0.23.2
```

#### Verificación NTP
```text
[R1] display ntp-service status
[R3] display ntp-service status
[R1] display ntp-service sessions
[R3] display ntp-service sessions
```

---

## Anexos

* [List of FTP server return codes](https://en.wikipedia.org/wiki/List_of_FTP_server_return_codes)

---

## Recursos del Laboratorio

* **Configuraciones de los equipos:**
  * [Configuración Router R1](./configs/R1.txt)
  * [Configuración Router R2](./configs/R2.txt)
  * [Configuración Router R3](./configs/R3.txt)
* **Proyecto eNSP:**
  * [Topología](./ensp-project/Network-Services.topo)

---

[Volver a la Página Principal](../README.md)
