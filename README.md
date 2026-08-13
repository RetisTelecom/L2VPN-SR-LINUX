# Nokia SR Linux - L2VPN EVPN-VXLAN Lab

Este laboratorio implementa un servicio **L2VPN (MAC-VRF)** sobre un túnel **VXLAN** utilizando **BGP EVPN** como plano de control Overlay y **OSPFv2** como protocolo de enrutamiento Underlay. Todo el escenario está desplegado sobre contenedores utilizando **Containerlab** y routers **Nokia SR Linux**.

---

## 📐 Topología de Red


[ Client 1 ] (192.168.100.1/24)| eth1| e1-2[ PE1 ] (1.1.1.1)| e1-1| OSPF Area 0 + BGP EVPN (AS 65000)| e1-1[ PE2 ] (2.2.2.2)| e1-2| eth2[ Client 2 ] (192.168.100.2/24)
---

## 🛠️ Requisitos Previos

* **Linux** (Ubuntu 20.04/22.04 LTS o superior recomendados)
* **Docker**
* **Containerlab**
* Imagen Docker de **Nokia SR Linux** (`ghcr.io/nokia/srlinux`)

---

## 🚀 Archivo de Despliegue (`lab-l2vpn.clab.yml`)

```yaml
name: lab-l2vpn-2nodos

topology:
  nodes:
    pe1:
      kind: nokia_srlinux
      image: ghcr.io/nokia/srlinux
    pe2:
      kind: nokia_srlinux
      image: ghcr.io/nokia/srlinux
    client1:
      kind: linux
      image: alpine:latest
    client2:
      kind: linux
      image: alpine:latest

  links:
    - endpoints: ["pe1:e1-1", "pe2:e1-1"]
    - endpoints: ["pe1:e1-2", "client1:eth1"]
    - endpoints: ["pe2:e1-2", "client2:eth2"]
    
    
Para desplegar la topología:

sudo containerlab deploy -t lab-l2vpn.clab.yml


⚙️ Configuración de los Routers (Nokia SR Linux)


1. Configuración de PE1Entra a la CLI (sudo docker exec -it clab-lab-l2vpn-2nodos-pe1 sr_cli) y ejecuta:


enter candidate
# 1. Enlace Core (e1-1) y Loopback
set / interface ethernet-1/1 admin-state enable
set / interface ethernet-1/1 subinterface 0 admin-state enable
set / interface ethernet-1/1 subinterface 0 ipv4 admin-state enable
set / interface ethernet-1/1 subinterface 0 ipv4 address 10.0.12.1/24

set / interface system0 subinterface 0 admin-state enable
set / interface system0 subinterface 0 ipv4 admin-state enable
set / interface system0 subinterface 0 ipv4 address 1.1.1.1/32

# 2. Interfaz de Acceso a Client1 (e1-2)
set / interface ethernet-1/2 admin-state enable
set / interface ethernet-1/2 vlan-tagging false
set / interface ethernet-1/2 subinterface 0 admin-state enable
set / interface ethernet-1/2 subinterface 0 type bridged

# 3. Interfaz Túnel VXLAN
set / tunnel-interface vxlan1 vxlan-interface 1 type bridged
set / tunnel-interface vxlan1 vxlan-interface 1 ingress vni 100

# 4. Underlay (OSPF)
set / network-instance default interface system0.0
set / network-instance default interface ethernet-1/1.0
set / network-instance default protocols ospf instance default version ospf-v2
set / network-instance default protocols ospf instance default admin-state enable
set / network-instance default protocols ospf instance default router-id 1.1.1.1
set / network-instance default protocols ospf instance default area 0.0.0.0 interface system0.0
set / network-instance default protocols ospf instance default area 0.0.0.0 interface ethernet-1/1.0

# 5. Overlay BGP EVPN
set / network-instance default protocols bgp autonomous-system 65000
set / network-instance default protocols bgp router-id 1.1.1.1
set / network-instance default protocols bgp afi-safi evpn admin-state enable
set / network-instance default protocols bgp group ibgp-evpn peer-as 65000
set / network-instance default protocols bgp neighbor 2.2.2.2 peer-group ibgp-evpn
set / network-instance default protocols bgp admin-state enable

# 6. Instancia L2VPN (MAC-VRF)
set / network-instance L2VPN-CLIENTE type mac-vrf
set / network-instance L2VPN-CLIENTE admin-state enable
set / network-instance L2VPN-CLIENTE interface ethernet-1/2.0
set / network-instance L2VPN-CLIENTE vxlan-interface vxlan1.1
set / network-instance L2VPN-CLIENTE protocols bgp-evpn bgp-instance 1 admin-state enable
set / network-instance L2VPN-CLIENTE protocols bgp-evpn bgp-instance 1 vxlan-interface vxlan1.1
set / network-instance L2VPN-CLIENTE protocols bgp-evpn bgp-instance 1 evi 100
set / network-instance L2VPN-CLIENTE protocols bgp-vpn bgp-instance 1 route-target export-rt target:65000:100
set / network-instance L2VPN-CLIENTE protocols bgp-vpn bgp-instance 1 route-target import-rt target:65000:100

commit stay
quit


2. Configuración de PE2Entra a la CLI (sudo docker exec -it clab-lab-l2vpn-2nodos-pe2 sr_cli) y ejecuta:


enter candidate
# 1. Enlace Core (e1-1) y Loopback
set / interface ethernet-1/1 admin-state enable
set / interface ethernet-1/1 subinterface 0 admin-state enable
set / interface ethernet-1/1 subinterface 0 ipv4 admin-state enable
set / interface ethernet-1/1 subinterface 0 ipv4 address 10.0.12.2/24

set / interface system0 subinterface 0 admin-state enable
set / interface system0 subinterface 0 ipv4 admin-state enable
set / interface system0 subinterface 0 ipv4 address 2.2.2.2/32

# 2. Interfaz de Acceso a Client2 (e1-2)
set / interface ethernet-1/2 admin-state enable
set / interface ethernet-1/2 vlan-tagging false
set / interface ethernet-1/2 subinterface 0 admin-state enable
set / interface ethernet-1/2 subinterface 0 type bridged

# 3. Interfaz Túnel VXLAN
set / tunnel-interface vxlan1 vxlan-interface 1 type bridged
set / tunnel-interface vxlan1 vxlan-interface 1 ingress vni 100

# 4. Underlay (OSPF)
set / network-instance default interface system0.0
set / network-instance default interface ethernet-1/1.0
set / network-instance default protocols ospf instance default version ospf-v2
set / network-instance default protocols ospf instance default admin-state enable
set / network-instance default protocols ospf instance default router-id 2.2.2.2
set / network-instance default protocols ospf instance default area 0.0.0.0 interface system0.0
set / network-instance default protocols ospf instance default area 0.0.0.0 interface ethernet-1/1.0

# 5. Overlay BGP EVPN
set / network-instance default protocols bgp autonomous-system 65000
set / network-instance default protocols bgp router-id 2.2.2.2
set / network-instance default protocols bgp afi-safi evpn admin-state enable
set / network-instance default protocols bgp group ibgp-evpn peer-as 65000
set / network-instance default protocols bgp neighbor 1.1.1.1 peer-group ibgp-evpn
set / network-instance default protocols bgp admin-state enable

# 6. Instancia L2VPN (MAC-VRF)
set / network-instance L2VPN-CLIENTE type mac-vrf
set / network-instance L2VPN-CLIENTE admin-state enable
set / network-instance L2VPN-CLIENTE interface ethernet-1/2.0
set / network-instance L2VPN-CLIENTE vxlan-interface vxlan1.1
set / network-instance L2VPN-CLIENTE protocols bgp-evpn bgp-instance 1 admin-state enable
set / network-instance L2VPN-CLIENTE protocols bgp-evpn bgp-instance 1 vxlan-interface vxlan1.1
set / network-instance L2VPN-CLIENTE protocols bgp-evpn bgp-instance 1 evi 100
set / network-instance L2VPN-CLIENTE protocols bgp-vpn bgp-instance 1 route-target export-rt target:65000:100
set / network-instance L2VPN-CLIENTE protocols bgp-vpn bgp-instance 1 route-target import-rt target:65000:100

commit stay
quit

💻 Configuración de Clientes Linux
Ejecuta desde la terminal host para asignar IP a las interfaces conectadas:

# Asignar IP a Client1 (Interfaz eth1)
sudo docker exec -it clab-lab-l2vpn-2nodos-client1 ip addr add 192.168.100.1/24 dev eth1

# Asignar IP a Client2 (Interfaz eth2)
sudo docker exec -it clab-lab-l2vpn-2nodos-client2 ip addr add 192.168.100.2/24 dev eth2


✅ Verificación de Resultados
1. Prueba de Conectividad End-to-End
Lanza un ping entre client1 y client2:

sudo docker exec -it clab-lab-l2vpn-2nodos-client1 ping -c 4 192.168.100.2

Resultado Esperado: 0% packet loss con latencias < 2\ms

2. Inspección de la Tabla MAC en Nokia SR Linux
Dentro de PE1 (sr_cli), ejecuta:

show network-instance L2VPN-CLIENTE bridge-table mac-table all

Salida Esperada:

MAC Local: Aprendida en ethernet-1/2.0 (tipo learnt).
MAC Remota: Aprendida vía EVPN apuntando al VTEP remoto 2.2.2.2 con VNI 100 (tipo evpn).


3. Rutas EVPN Tipo 2 (MAC/IP Routes)

show network-instance default protocols bgp routes evpn route-type 2 summary


💾 Guardar Configuración

Para respaldar la configuración y evitar que se borre al destruir el lab:

sudo containerlab save -t lab-l2vpn.clab.yml

Listo.
