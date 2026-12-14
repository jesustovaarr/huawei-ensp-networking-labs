# Laboratorio 13: Arquitectura WLAN Empresarial 

![Huawei VRP](https://img.shields.io/badge/Huawei-VRP-red.svg)
![Device](https://img.shields.io/badge/Device-AC6005%20%2F%20S5700%20%2F%20AP2050-blue.svg)
![Protocol](https://img.shields.io/badge/Protocol-CAPWAP%20%2F%20WPA2--PSK-green.svg)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)

Práctica de laboratorio sobre arquitectura WLAN empresarial con controlador AC6005 en Huawei eNSP. Se configuran VLANs de gestión (`VLAN 100`) y servicio (`VLAN 101`), servidores DHCP para APs y STAs, túnel CAPWAP, registro de APs por MAC y perfiles WLAN (WPA2-PSK AES, `HCIA-WLAN`) con *direct-forward*.

---

## Topología de Red

![Topología del Laboratorio](./images/01-topology.jpg)

## Plan de Direccionamiento y VLANs


| Dispositivo            | Interfaz / VLAN  | Dirección IP / Máscara     | Rol                              |
| :---------------------- | :---------------- | :-------------------------- | :-------------------------------- |
| **AC (AC6005)**        | Vlanif100        | `192.168.100.254/24`       | Gestión APs (CAPWAP y DHCP `ap`) |
| **S1 (S5700)**         | Vlanif101        | `192.168.101.254/24`       | Servicio STAs (DHCP `sta`)       |
| **S1 (S5700)**         | LoopBack0        | `10.0.1.1/32`              | Destino de prueba                |
| **S3 / S4 (S5700)**    | GE0/0/1, GE0/0/4 | Trunk (PVID 100 hacia APs) | Switches de acceso               |
| **AP1 / AP2 (AP2050)** | GE0/0/0          | DHCP (`VLAN 100`)          | Puntos de acceso                 |


---

## Configuración Paso a Paso

### I. Nombrar Dispositivos, Crear VLANs y Enlaces Troncales

```text
# En AC, S1, S3 y S4:
<Huawei> system-view
[Huawei] sysname AC   # Adaptar segun equipo
[AC] undo info-center enable
[AC] vlan batch 100 101
```

**Configurar puertos troncales:**

```text
# AC
[AC] interface GigabitEthernet 0/0/1
[AC-GigabitEthernet0/0/1] port link-type trunk
[AC-GigabitEthernet0/0/1] port trunk allow-pass vlan 100 101
[AC-GigabitEthernet0/0/1] quit

# S1 (puertos hacia AC, S3 y S4)
[S1] interface GigabitEthernet 0/0/10
[S1-GigabitEthernet0/0/10] port link-type trunk
[S1-GigabitEthernet0/0/10] port trunk allow-pass vlan 100 101
[S1-GigabitEthernet0/0/10] quit
[S1] interface GigabitEthernet 0/0/13
[S1-GigabitEthernet0/0/13] port link-type trunk
[S1-GigabitEthernet0/0/13] port trunk allow-pass vlan 100 101
[S1-GigabitEthernet0/0/13] quit
[S1] interface GigabitEthernet 0/0/14
[S1-GigabitEthernet0/0/14] port link-type trunk
[S1-GigabitEthernet0/0/14] port trunk allow-pass vlan 100 101
[S1-GigabitEthernet0/0/14] quit

# S3 y S4 (Repetir misma configuración)
[S3] interface GigabitEthernet 0/0/1
[S3-GigabitEthernet0/0/1] port link-type trunk
[S3-GigabitEthernet0/0/1] port trunk allow-pass vlan 100 101
[S3-GigabitEthernet0/0/1] quit
[S3] interface GigabitEthernet 0/0/4
[S3-GigabitEthernet0/0/4] port link-type trunk
[S3-GigabitEthernet0/0/4] port trunk pvid vlan 100
[S3-GigabitEthernet0/0/4] port trunk allow-pass vlan 100 101
[S3-GigabitEthernet0/0/4] quit
```

---

### II. Direcciones IP y Servidores DHCP

```text
# AC (DHCP para APs)
[AC] interface Vlanif 100
[AC-Vlanif100] ip address 192.168.100.254 24
[AC-Vlanif100] quit
[AC] dhcp enable
[AC] ip pool ap
[AC-ip-pool-ap] network 192.168.100.0 mask 24
[AC-ip-pool-ap] gateway-list 192.168.100.254
[AC-ip-pool-ap] quit
[AC] interface Vlanif 100
[AC-Vlanif100] dhcp select global
[AC-Vlanif100] quit

# S1 (DHCP para STAs y LoopBack0)
[S1] interface Vlanif 101
[S1-Vlanif101] ip address 192.168.101.254 24
[S1-Vlanif101] quit
[S1] interface LoopBack 0
[S1-LoopBack0] ip address 10.0.1.1 32
[S1-LoopBack0] quit
[S1] dhcp enable
[S1] ip pool sta
[S1-ip-pool-sta] network 192.168.101.0 mask 24
[S1-ip-pool-sta] gateway-list 192.168.101.254
[S1-ip-pool-sta] quit
[S1] interface Vlanif 101
[S1-Vlanif101] dhcp select global
[S1-Vlanif101] quit
```

---

### III. Configurar CAPWAP y Grupo de APs en el AC

```text
[AC] capwap source interface Vlanif 100
[AC] wlan
[AC-wlan-view] ap-group name ap-group1
[AC-wlan-ap-group-ap-group1] quit
[AC-wlan-view] regulatory-domain-profile name default
[AC-wlan-regulate-domain-default] country-code cn
[AC-wlan-regulate-domain-default] quit
[AC-wlan-view] ap-group name ap-group1
[AC-wlan-ap-group-ap-group1] regulatory-domain-profile default
# Confirmar con 'y'
[AC-wlan-ap-group-ap-group1] quit
```

---

### IV. Registrar AP1 y AP2 por MAC y Verificar Estado Online

Obtener la MAC en AP1 y AP2 con `<Huawei> display interface GigabitEthernet 0/0/0` y registrarlos en el AC:

```text
[AC-wlan-view] ap auth-mode mac-auth
[AC-wlan-view] ap-id 0 ap-mac <MAC-AP1>
[AC-wlan-ap-0] ap-name ap1
[AC-wlan-ap-0] ap-group ap-group1
[AC-wlan-ap-0] quit

[AC-wlan-view] ap-id 1 ap-mac <MAC-AP2>
[AC-wlan-ap-1] ap-name ap2
[AC-wlan-ap-1] ap-group ap-group1
[AC-wlan-ap-1] quit
```

Esperar 1–2 minutos y verificar que los APs muestren estado `nor`:

```text
[AC-wlan-view] display ap all
```

---

### V. Configurar Perfiles WLAN en el AC

```text
[AC-wlan-view] security-profile name HCIA-WLAN
[AC-wlan-sec-prof-HCIA-WLAN] security wpa-wpa2 psk pass-phrase HCIA-Datacom aes
[AC-wlan-sec-prof-HCIA-WLAN] quit

[AC-wlan-view] ssid-profile name HCIA-WLAN
[AC-wlan-ssid-prof-HCIA-WLAN] ssid HCIA-WLAN
[AC-wlan-ssid-prof-HCIA-WLAN] quit

[AC-wlan-view] vap-profile name HCIA-WLAN
[AC-wlan-vap-prof-HCIA-WLAN] forward-mode direct-forward
[AC-wlan-vap-prof-HCIA-WLAN] service-vlan vlan-id 101
[AC-wlan-vap-prof-HCIA-WLAN] security-profile HCIA-WLAN
[AC-wlan-vap-prof-HCIA-WLAN] ssid-profile HCIA-WLAN
[AC-wlan-vap-prof-HCIA-WLAN] quit

[AC-wlan-view] ap-group name ap-group1
[AC-wlan-ap-group-ap-group1] vap-profile HCIA-WLAN wlan 1 radio all
[AC-wlan-ap-group-ap-group1] quit
[AC-wlan-view] quit
```

---

### VI. Verificación Final

```text
[AC] display vap all
[AC] display station all
# Desde una STA conectada a HCIA-WLAN:
ping 10.0.1.1
```

---

## Recursos del Laboratorio

- **Configuraciones de los equipos:**
  - [Configuración Controlador AC](./configs/AC.txt)
  - [Configuración Switch S1](./configs/S1.txt)
  - [Configuración Switch S3](./configs/S3.txt)
  - [Configuración Switch S4](./configs/S4.txt)
- **Proyecto eNSP:**
  - [Topología](./ensp-project/WLAN.topo)

---

[Volver a la Página Principal](../README.md)