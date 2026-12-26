cat << 'EOF' > README.md
# Arquitectura Dual-WAN con Failover y Segmentación por VLANs (MikroTik CHR + Cisco IOSvL2)

Laboratorio virtualizado en **GNS3** sobre **Fedora Linux (QEMU/KVM)** que implementa una red empresarial segmentada por VLANs con salida redundante a Internet (**Dual-WAN**), **NAT** unificado, **firewall** de aislamiento y **failover automático** ante caída del enlace principal.

---

## 1. Objetivo del proyecto

Diseñar, configurar y validar una topología de red capaz de:
- Segmentar el tráfico interno en **4 VLANs** (Admin, POS, CCTV y Guest).
- Proveer direccionamiento dinámico (**DHCP**) independiente por VLAN.
- Garantizar continuidad operativa mediante **dos enlaces WAN** (`tap1` principal y `tap2` respaldo).
- Aplicar políticas de **firewall** para aislar redes críticas (CCTV e Invitados).

---

## 2. Entorno y tecnologías utilizadas

| Componente | Detalle |
| :--- | :--- |
| **Hipervisor / Host** | Fedora Linux con QEMU/KVM (`qemu-system-x86_64`) |
| **Simulador de red** | GNS3 |
| **Router principal** | MikroTik Cloud Hosted Router (CHR) v7.24.6 (`x86_64`) |
| **Switch de acceso / distribución** | Cisco IOSvL2 (`15.2(4.0.55)E`) |
| **Clientes de prueba** | VPCS (`PC1`, `PC2`, `PC3`) |
| **Enlaces WAN** | Interfaces TAP en host (`tap1` y `tap2`) conectadas a `Cloud1` y `Cloud2` |

---

## 3. Topología y plan de direccionamiento

### Diagrama de red (GNS3)

![Topología Dual-WAN MikroTik CHR + Cisco IOSvL2 en GNS3](./images/topologia.png)

> **Descripción visual:** El router **MikroTikCHR7.24.6(x86_64)-1** se conecta a **Cloud1** (WAN1/`tap1`) y **Cloud2** (WAN2/`tap2`). Hacia la LAN, un enlace troncal conecta con el switch **sw1-1**, que distribuye hacia **PC1** (VLAN 10 – Admin), **PC2** (VLAN 20 – POS) y **PC3** (VLAN 30 – CCTV).

### Plan de VLANs y subredes

| VLAN ID | Nombre | Interfaz en MikroTik | Subred | Gateway | Propósito |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **10** | `ADMIN` | `vlan10-admin` | `192.168.10.0/24` | `192.168.10.1` | Administración y gestión |
| **20** | `POS` | `vlan20-pos` | `192.168.20.0/24` | `192.168.20.1` | Puntos de venta |
| **30** | `CCTV` | `vlan30-cctv` | `192.168.30.0/24` | `192.168.30.1` | Videovigilancia |
| **99** | `GUEST` | `vlan99-guest` | `192.168.99.0/24` | `192.168.99.1` | Red de invitados |

---

## 4. Configuración paso a paso

### 4.1. Preparación del host (Fedora – Interfaces TAP)
```bash
ip addr show tap1   # 10.10.10.1/24 (WAN1 Principal)
ip addr show tap2   # 10.20.20.1/24 (WAN2 Respaldo)
