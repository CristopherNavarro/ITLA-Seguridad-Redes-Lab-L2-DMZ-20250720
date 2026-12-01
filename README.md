# Práctica Final — Laboratorio L2: DMZ Aislada con Actualizaciones Controladas

**Video de demostración en YouTube:** https://youtu.be/CH5_LDysPuA

---

## Datos Académicos
* **Estudiante:** Cristopher Navarro
* **Matrícula:** 2025-0720
* **Asignatura:** Seguridad de Redes
* **Docente:** Jonathan Esteban Rondón Corniel
* **Institución:** Instituto Tecnológico de Las Américas (ITLA)

---

## 1. Propósito del Laboratorio

En este laboratorio diseñé, implementé y verifiqué una arquitectura de seguridad perimetral con **FortiGate (FortiOS 7.0.9)** para publicar un servidor interno dentro de una **Zona Desmilitarizada (DMZ)** completamente aislada de la red local (**LAN**), garantizando que la DMZ no pueda utilizarse como puente de ataque hacia los segmentos internos. Adicionalmente, implementé control de acceso granular por servicio desde las distintas VLANs corporativas y restringí la salida a Internet de la DMZ exclusivamente hacia los repositorios oficiales de actualización de su sistema operativo mediante objetos **FQDN**.

---

## 2. Diagrama de la Topología

```mermaid
flowchart TB
    INET["NAT-Internet (Salida WAN)"] ---|"DHCP / NAT"| ISP["ISP-20250720 (Cisco 7200)\nFa1/0: DHCP | Fa0/0: 200.7.20.1/30"]
    ISP ---|"200.7.20.0/30"| FGT["FGT-20250720 (FortiGate 7.0.9)\nport1 (WAN): 200.7.20.2/30\nport2 (Trunk): VLAN 10 y 20\nport3 (DMZ): 172.20.7.1/24"]
    FGT ---|"port3 (DMZ)\n172.20.7.0/24"| SRV["SRV-DMZ (Alpine Linux)\n172.20.7.10/24\nHTTPS :443 | SSH :22"]
    FGT ---|"port2 (802.1Q Trunk\nVLAN 10, 20)"| SW["SW-20250720 (Cisco IOSvL2)\nGi0/0: Trunk 10,20"]
    SW ---|"Gi0/1 (VLAN 10)"| PC10["PC-VLAN10 (Usuarios)\n10.7.10.10/24 (DHCP)"]
    SW ---|"Gi0/2 (VLAN 20)"| PC20["PC-VLAN20 (Administración)\n10.7.20.10/24 (DHCP)"]
```

![Identidad y Topología GNS3](assets/01_identidad_topologia.png)

---

## 3. Tabla de Direccionamiento (Base Matrícula `2025-0720`)

| Equipo | Rol | Interfaz / VLAN | Dirección IP / Máscara | Gateway / DNS |
| :--- | :--- | :--- | :--- | :--- |
| **`ISP-20250720`** | Router ISP (Cisco 7200) | `FastEthernet0/0` (LAN ISP) | `200.7.20.1 / 255.255.255.252` | — |
| **`ISP-20250720`** | Router ISP (Cisco 7200) | `FastEthernet1/0` (WAN) | DHCP (`192.168.42.9/24`) | NAT Overload |
| **`FGT-20250720`** | Firewall (FortiOS 7.0.9) | `port1` (WAN) | `200.7.20.2 / 255.255.255.252` | `200.7.20.1` / `8.8.8.8` |
| **`FGT-20250720`** | Firewall (Trunk LAN) | `port2.10` (`VLAN10`) | `10.7.10.1 / 255.255.255.0` | DHCP Server (`10.7.10.10-100`) |
| **`FGT-20250720`** | Firewall (Trunk LAN) | `port2.20` (`VLAN20`) | `10.7.20.1 / 255.255.255.0` | DHCP Server (`10.7.20.10-100`) |
| **`FGT-20250720`** | Firewall (DMZ) | `port3` (`DMZ`) | `172.20.7.1 / 255.255.255.0` | DNS Forwarder activo |
| **`SW-20250720`** | Switch L2 (IOSvL2) | `Gi0/0` (Trunk `10,20`), `Gi0/1` (V10), `Gi0/2` (V20) | Capa 2 (`802.1Q`) | — |
| **`PC-VLAN10`** | PC Usuarios (Alpine) | `eth0` (VLAN 10 - `USUARIOS`) | `10.7.10.10 / 24` (DHCP) | GW: `10.7.10.1` / DNS: `8.8.8.8` |
| **`PC-VLAN20`** | PC Admin (Alpine) | `eth0` (VLAN 20 - `ADMINISTRACION`) | `10.7.20.10 / 24` (DHCP) | GW: `10.7.20.1` / DNS: `8.8.8.8` |
| **`SRV-DMZ`** | Servidor Web/SSH (Alpine) | `eth0` (DMZ) | `172.20.7.10 / 24` (Estática) | GW/DNS: `172.20.7.1` |

---

## 4. Descripción de lo Implementado y Evidencias por Requisito

### Requisito 1: Direccionamiento y Conectividad Base
Configuré los *hostnames* institucionales en todos los equipos de red (`ISP-20250720`, `SW-20250720` y `FGT-20250720`), asigné el esquema de direccionamiento basado en mi matrícula `2025-0720` y rotulé la topología en GNS3 con mi nombre y matrícula. Comprobé la conectividad base desde el FortiGate hacia el router ISP (`200.7.20.1`) y hacia Internet (`8.8.8.8`) con `0% packet loss`, y configuré NAT overload en `ISP-20250720` para proveer salida WAN real.

### Requisito 2: Segmentación, Rutas y DHCP
En `FGT-20250720` configuré las subinterfaces `VLAN10` (`10.7.10.1/24`) y `VLAN20` (`10.7.20.1/24`) sobre `port2` (enlace troncal 802.1Q hacia `SW-20250720`), cada una con su respectivo servidor DHCP activo. La DMZ quedó aislada en la interfaz física separada `port3` (`172.20.7.1/24`). En `SW-20250720` creé las VLAN 10 (`USUARIOS`) y VLAN 20 (`ADMINISTRACION`), asignando `Gi0/1` a VLAN 10, `Gi0/2` a VLAN 20 y `Gi0/0` en modo trunk 802.1Q.

![Interfaces y Segmentación en FortiGate](assets/02_interfaces_segmentacion.png)

![Tabla de Rutas en FortiGate](assets/03_rutas_fortigate.png)

![VLANs en Switch y DHCP en Clientes](assets/04_switch_vlans_dhcp.png)

### Requisito 3: Aislamiento de la DMZ hacia la LAN
Implementé la política explícita **`DMZ_to_LAN_Deny`** (ID 1) en primera posición, con origen `port3 (DMZ)` y destino `VLAN10` y `VLAN20`, acción **`DENY`** y registro de tráfico habilitado (**All**). Al intentar iniciar tráfico ICMP desde `SRV-DMZ` (`172.20.7.10`) hacia `PC-VLAN10` (`10.7.10.10`) y `PC-VLAN20` (`10.7.20.10`), comprobé el bloqueo total (`100% packet loss`) y verifiqué los eventos generados en **Log & Report -> Forward Traffic**.

![Bloqueo de tráfico DMZ hacia LAN](assets/05_aislamiento_dmz_bloqueo.png)

![Logs de bloqueo DMZ_to_LAN_Deny en FortiGate](assets/06_aislamiento_dmz_log.png)

### Requisito 4: Acceso Diferenciado (VLAN 10 HTTPS / VLAN 20 SSH)
Configuré en el servidor `SRV-DMZ` (`172.20.7.10`) los servicios **Nginx con TLS/HTTPS** en el puerto `443` y **OpenSSH** en el puerto `22`. Posteriormente creé las políticas diferenciadas en el FortiGate:
* **`VLAN10_to_DMZ_HTTPS`** (ID 2): permite únicamente el servicio **`HTTPS`** desde `VLAN10` hacia `SRV-DMZ`.
* **`VLAN20_to_DMZ_SSH`** (ID 3): permite únicamente el servicio **`SSH`** desde `VLAN20` hacia `SRV-DMZ`.
* **`LAN_to_DMZ_Deny`** (ID 4): deniega y registra cualquier otro servicio entre las VLANs y la DMZ.

Comprobé desde `PC-VLAN10` el acceso exitoso por HTTPS (`curl -k https://172.20.7.10/`) y la denegación del puerto SSH (`22`). Desde `PC-VLAN20` comprobé el inicio de sesión exitoso por SSH (`ssh root@172.20.7.10`) y el bloqueo hacia el puerto HTTPS (`443`).

![Acceso diferenciado desde VLAN 10](assets/07_acceso_diferenciado_vlan10.png)

![Acceso diferenciado desde VLAN 20](assets/08_acceso_diferenciado_vlan20.png)

### Requisito 5: Internet Restringido por Objetos FQDN
Para permitir únicamente las actualizaciones del sistema operativo de `SRV-DMZ` (Alpine Linux), habilité el servidor DNS en `port3` del FortiGate y creé el objeto de dirección tipo **FQDN** **`FQDN-Alpine-CDN`** apuntando a `dl-cdn.alpinelinux.org`. Luego configuré:
* **`DMZ_to_WAN_Alpine_Updates`** (ID 5): permite `HTTP` y `HTTPS` desde `port3` hacia `port1` con destino `FQDN-Alpine-CDN` y NAT habilitado.
* **`DMZ_to_WAN_Deny`** (ID 6): bloquea y registra cualquier otro tráfico de la DMZ hacia Internet.

Desde `SRV-DMZ`, ejecuté `apk update` obteniendo una actualización exitosa de los repositorios oficiales, mientras que las pruebas hacia otros destinos (`curl -I https://google.com` y `ping 8.8.8.8`) fueron bloqueadas y registradas por `DMZ_to_WAN_Deny`.

![Objeto FQDN en FortiGate](assets/09_objeto_fqdn_fortigate.png)

![Actualización exitosa por FQDN y bloqueo de otros destinos](assets/10_internet_restringido_fqdn.png)

---

## 5. Archivos de Configuración y Topología

* **Topología GNS3:** [PF_L2_DMZ_CristopherNavarro_20250720.gns3](PF_L2_DMZ_CristopherNavarro_20250720.gns3)
* **Configuración FortiGate (`FGT-20250720`):** [configs/FGT-20250720_config.txt](configs/FGT-20250720_config.txt)
* **Configuración Switch (`SW-20250720`):** [configs/SW-20250720_running-config.txt](configs/SW-20250720_running-config.txt)
* **Configuración Router ISP (`ISP-20250720`):** [configs/ISP-20250720_running-config.txt](configs/ISP-20250720_running-config.txt)
