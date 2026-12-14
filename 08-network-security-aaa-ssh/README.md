# Laboratorio 08: Seguridad AAA, Niveles de Privilegio, SSH/STelnet y RADIUS

[![Huawei VRP](https://img.shields.io/badge/Huawei-VRP-red.svg)](https://e.huawei.com)
[![Device](https://img.shields.io/badge/Device-AR2220%20%2F%20S5700-blue.svg)]()
[![Protocol](https://img.shields.io/badge/Protocol-AAA%20%2F%20SSH%20%2F%20RADIUS-green.svg)]()
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)]()

Práctica de laboratorio sobre seguridad de acceso en Huawei VRP. Se implementa autenticación AAA local con múltiples dominios (`it.corp`, `rrhh.corp`) y niveles de privilegio mediante Telnet, acceso cifrado mediante SSH/STelnet con claves RSA, y fallback de RADIUS a autenticación local.

---

## Topología de Red

![Topología del Laboratorio](./images/01-topology.jpg)

## Plan de Direccionamiento IP

| Dispositivo | Interfaz | Dirección IP / Máscara | Rol |
| :--- | :--- | :--- | :--- |
| **SW1** | GE0/0/1 – GE0/0/4 | Capa 2 (VLAN 1) | Switch de interconexión |
| **R1** | GigabitEthernet0/0/0 | `10.0.0.1/24` | Cliente Telnet |
| **R2** | GigabitEthernet0/0/0 | `10.0.0.2/24` | Servidor AAA Local, Dominios y SSH |
| **R3** | GigabitEthernet0/0/0 | `10.0.0.3/24` | Cliente SSH (STelnet) |
| **R4** | GigabitEthernet0/0/0 | `10.0.0.4/24` | NAS con RADIUS y Fallback Local |

---

## Configuración Paso a Paso

### I. Configuración Inicial

```text
<Huawei> system-view
[Huawei] sysname SW1
[SW1] interface GigabitEthernet 0/0/1
[SW1-GigabitEthernet0/0/1] port link-type access
[SW1-GigabitEthernet0/0/1] port default vlan 1
[SW1-GigabitEthernet0/0/1] undo shutdown
[SW1-GigabitEthernet0/0/1] quit

[SW1] interface GigabitEthernet 0/0/2
[SW1-GigabitEthernet0/0/2] port link-type access
[SW1-GigabitEthernet0/0/2] port default vlan 1
[SW1-GigabitEthernet0/0/2] undo shutdown
[SW1-GigabitEthernet0/0/2] quit

[SW1] interface GigabitEthernet 0/0/3
[SW1-GigabitEthernet0/0/3] port link-type access
[SW1-GigabitEthernet0/0/3] port default vlan 1
[SW1-GigabitEthernet0/0/3] undo shutdown
[SW1-GigabitEthernet0/0/3] quit

[SW1] interface GigabitEthernet 0/0/4
[SW1-GigabitEthernet0/0/4] port link-type access
[SW1-GigabitEthernet0/0/4] port default vlan 1
[SW1-GigabitEthernet0/0/4] undo shutdown
[SW1-GigabitEthernet0/0/4] quit
```

Verificación en SW1:
```text
[SW1] display vlan
[SW1] display interface brief
```

---

### II. Direccionamiento IP

```text
# R1
<Huawei> system-view
[Huawei] sysname R1
[R1] interface GigabitEthernet 0/0/0
[R1-GigabitEthernet0/0/0] ip address 10.0.0.1 24
[R1-GigabitEthernet0/0/0] undo shutdown
[R1-GigabitEthernet0/0/0] quit

# R2
<Huawei> system-view
[Huawei] sysname R2
[R2] interface GigabitEthernet 0/0/0
[R2-GigabitEthernet0/0/0] ip address 10.0.0.2 24
[R2-GigabitEthernet0/0/0] undo shutdown
[R2-GigabitEthernet0/0/0] quit

# R3
<Huawei> system-view
[Huawei] sysname R3
[R3] interface GigabitEthernet 0/0/0
[R3-GigabitEthernet0/0/0] ip address 10.0.0.3 24
[R3-GigabitEthernet0/0/0] undo shutdown
[R3-GigabitEthernet0/0/0] quit

# R4
<Huawei> system-view
[Huawei] sysname R4
[R4] interface GigabitEthernet 0/0/0
[R4-GigabitEthernet0/0/0] ip address 10.0.0.4 24
[R4-GigabitEthernet0/0/0] undo shutdown
[R4-GigabitEthernet0/0/0] quit
```

Verificar conectividad desde R1:
```text
<R1> ping 10.0.0.2
<R1> ping 10.0.0.3
<R1> ping 10.0.0.4
```

---

### III. Escenario A: AAA Local con Telnet, Múltiples Dominios y Usuarios

**Objetivo:** R1 se conecta a R2 por Telnet. R2 gestiona los dominios `it.corp` y `rrhh.corp` con usuarios de distintos niveles de privilegio.

#### Esquemas AAA y Dominios en R2
```text
[R2] aaa
[R2-aaa] authentication-scheme authen-local
[R2-aaa-authen-authen-local] authentication-mode local
[R2-aaa-authen-authen-local] quit

[R2-aaa] authorization-scheme author-local
[R2-aaa-author-author-local] authorization-mode local
[R2-aaa-author-author-local] quit

[R2-aaa] domain it.corp
[R2-aaa-domain-it.corp] authentication-scheme authen-local
[R2-aaa-domain-it.corp] authorization-scheme author-local
[R2-aaa-domain-it.corp] quit

[R2-aaa] domain rrhh.corp
[R2-aaa-domain-rrhh.corp] authentication-scheme authen-local
[R2-aaa-domain-rrhh.corp] authorization-scheme author-local
[R2-aaa-domain-rrhh.corp] quit

[R2-aaa] domain default
[R2-aaa-domain-default] authentication-scheme authen-local
[R2-aaa-domain-default] authorization-scheme author-local
[R2-aaa-domain-default] state active
[R2-aaa-domain-default] quit
```

#### Usuarios por Dominio y Telnet en R2
```text
[R2-aaa] local-user admin@it.corp password cipher admin
[R2-aaa] local-user admin@it.corp service-type telnet
[R2-aaa] local-user admin@it.corp privilege level 15
[R2-aaa] local-user tecnico@it.corp password cipher tecnico
[R2-aaa] local-user tecnico@it.corp service-type telnet
[R2-aaa] local-user tecnico@it.corp privilege level 3

[R2-aaa] local-user maria@rrhh.corp password cipher maria
[R2-aaa] local-user maria@rrhh.corp service-type telnet
[R2-aaa] local-user maria@rrhh.corp privilege level 1
[R2-aaa] local-user juan@rrhh.corp password cipher juan
[R2-aaa] local-user juan@rrhh.corp service-type telnet
[R2-aaa] local-user juan@rrhh.corp privilege level 0
[R2-aaa] quit

[R2] telnet server enable
[R2] user-interface vty 0 4
[R2-ui-vty0-4] authentication-mode aaa
[R2-ui-vty0-4] user privilege level 15
[R2-ui-vty0-4] quit
```

#### Verificación Escenario A
Conectar desde R1 (`<R1> telnet 10.0.0.2`) probando `admin@it.corp` / `admin`, `tecnico@it.corp` / `tecnico` y `maria@rrhh.corp` / `maria`, y revisar en R2:
```text
[R2] display users
[R2] display local-user
[R2] display domain
[R2] display authentication-scheme
```

---

### IV. Escenario B: AAA Local con SSH

**Objetivo:** R3 se conecta a R2 por SSH (STelnet) con tráfico cifrado.

#### Configuración en R2
```text
[R2] rsa local-key-pair create
# Longitud: 2048

[R2] stelnet server enable

[R2] aaa
[R2-aaa] local-user usuariossh password cipher ssh
[R2-aaa] local-user usuariossh service-type ssh
[R2-aaa] local-user usuariossh privilege level 3
[R2-aaa] quit

[R2] ssh user usuariossh authentication-type password

[R2] user-interface vty 0 4
[R2-ui-vty0-4] authentication-mode aaa
[R2-ui-vty0-4] protocol inbound ssh
[R2-ui-vty0-4] quit
```

#### Verificación Escenario B
En **R3**:
```text
[R3] ssh client first-time enable
[R3] stelnet 10.0.0.2
# Usuario: usuariossh | Confirmar clave pública: y | Contraseña: ssh
```

En **R2**:
```text
[R2] display users
[R2] display ssh server status
[R2] display ssh user-information usuariossh
```

---

### V. Escenario C: Fallback RADIUS a Local

**Objetivo:** R4 intenta autenticar contra un servidor RADIUS (`10.0.0.99`); al no existir en eNSP, el timeout activa el fallback a autenticación local.

#### Configuración en R4
```text
[R4] radius-server template RADIUS-SRV
[R4-radius-RADIUS-SRV] radius-server authentication 10.0.0.99 1812
[R4-radius-RADIUS-SRV] radius-server accounting 10.0.0.99 1813
[R4-radius-RADIUS-SRV] radius-server shared-key cipher radius
[R4-radius-RADIUS-SRV] quit

[R4] aaa
[R4-aaa] authentication-scheme authen-fallback
[R4-aaa-authen-authen-fallback] authentication-mode radius local
[R4-aaa-authen-authen-fallback] quit

[R4-aaa] authorization-scheme author-local
[R4-aaa-author-author-local] authorization-mode local
[R4-aaa-author-author-local] quit

[R4-aaa] domain corp.net
[R4-aaa-domain-corp.net] authentication-scheme authen-fallback
[R4-aaa-domain-corp.net] authorization-scheme author-local
[R4-aaa-domain-corp.net] radius-server RADIUS-SRV
[R4-aaa-domain-corp.net] quit

[R4-aaa] domain default
[R4-aaa-domain-default] authentication-scheme authen-fallback
[R4-aaa-domain-default] authorization-scheme author-local
[R4-aaa-domain-default] state active
[R4-aaa-domain-default] quit

[R4-aaa] local-user backup@corp.net password cipher backup
[R4-aaa] local-user backup@corp.net service-type telnet
[R4-aaa] local-user backup@corp.net privilege level 3
[R4-aaa] quit

[R4] telnet server enable
[R4] user-interface vty 0 4
[R4-ui-vty0-4] authentication-mode aaa
[R4-ui-vty0-4] quit
```

#### Verificación Escenario C
Desde **R1**:
```text
<R1> telnet 10.0.0.4
# Username: backup@corp.net | Password: backup
```

En **R4**:
```text
[R4] display radius-server configuration
[R4] display local-user
[R4] display users
```

---

## Recursos del Laboratorio

* **Configuraciones de los equipos:**
  * [Configuración Switch SW1](./configs/SW1.txt)
  * [Configuración Router R1](./configs/R1.txt)
  * [Configuración Router R2](./configs/R2.txt)
  * [Configuración Router R3](./configs/R3.txt)
  * [Configuración Router R4](./configs/R4.txt)
* **Proyecto eNSP:**
  * [Topología](./ensp-project/AAA-SSH.topo)

---

[Volver a la Página Principal](../README.md)
