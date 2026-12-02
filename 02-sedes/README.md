# Conectividad entre sedes

[Volver al portafolio](../README.md) · [Descargar Simulación 1.pkt](Simulaci%C3%B3n%201.pkt) · [Descargar el paquete original](https://github.com/user-attachments/files/35755529/laboratorio-redes.zip)

Archivo de origen: **Simulación 1.pkt**. En el ZIP, este montaje está en `01-vlan/simulacion-1.pkt`.

## Objetivo y topología

Revisar el enrutamiento entre LAN a través de dos WAN independientes. La parte superior comunica la sede principal con la remota. La parte inferior conecta Barranquilla con Ponedera.

## Sede principal y sede remota

Router0 y Router1 se conectan por `150.10.10.0/30` mediante **Gi0/0** en ambos equipos. Router0 apunta `192.168.1.0/24` hacia `150.10.10.2`. Router1 apunta `10.120.0.0/16` hacia `150.10.10.1`. Ambos tienen subinterfaces 802.1Q para sus VLAN locales.

| Área en la sede principal | VLAN | Equipo | Dirección guardada |
| --- | --- | --- | --- |
| Administrativa | 10 | PC3 | `10.120.10.10` |
| Financiera | 20 | PC2 | `10.120.20.10` |
| Técnicos | 30 | PC0 | `10.120.30.10` |
| Visitantes | 40 | PC1 | `10.120.40.10` |


| VLAN remota | Equipo | Dirección | Puerta de enlace | Puerto de Switch2 |
| --- | --- | --- | --- | --- |
| 50 | PC6 | 192.168.1.10/25 | 192.168.1.1 | Fa0/3 |
| 60 | PC4 | 192.168.1.130/26 | 192.168.1.129 | Fa0/1 |
| 70 | PC5 | 192.168.1.194/27 | 192.168.1.193 | Fa0/2 |

En la sede principal, Switch4 y Switch5 se conectan mediante Fa0/3 y Fa0/4, agrupados en Port-channel1. El troncal Gi0/1 de Switch5 hacia Router0 tiene configuradas las VLAN 10, 20, 30, 40 y 99. En la sede remota, Gi0/1 de Switch2 es el troncal hacia Router1.

La documentación previa reportó ICMP exitoso desde PC3 hasta PC2 en la sede principal, y hasta PC5 (`192.168.1.194`) y PC6 (`192.168.1.10`) en la sede remota. Las tres sondas están guardadas en el escenario del archivo. La documentación previa también reportó éxito de PC1 a PC0 en la sede principal y de PC4 a PC5 en la remota. Dos nuevos PDU ICMP de PC3 a PC5 marcaron `Failed`.

## Barranquilla y Ponedera

| Sede | LAN | Router e interfaz WAN | Dirección WAN |
| --- | --- | --- | --- |
| Barranquilla | `192.168.21.0/24` | Router0(1), **Gi0/1** | `21.0.0.1/30` |
| Ponedera | `172.21.0.0/16` | Router1(1), **Gi0/2** | `21.0.0.2/30` |

Router0(1) tiene una ruta estática a la LAN de Ponedera por `21.0.0.2`. Router1(1) tiene la ruta de retorno a Barranquilla por `21.0.0.1`. El archivo guarda una sonda de PC0(1) (`192.168.21.10`) a PC1(1) (`172.21.0.10`). El nuevo PDU ICMP de Laptop1 (`192.168.21.11`) a Server0 (`172.21.0.11`) marcó `Failed`. Los dos puertos WAN estaban habilitados y tenían las direcciones de la tabla. La causa de los fallos queda sin confirmar.

## Capturas de Cisco Packet Tracer

### Sede principal y sede remota

![Montaje superior con sede principal y sede remota](02-topologia-sede-principal-remota.jpg)

*Simulación 1.pkt. Los dos routers 2911 separan las LAN de las sedes y se enlazan por Gi0/0.*

![Dos intentos ICMP fallidos entre PC3 y PC5](02-icmp-sede-principal-remota.jpg)

*Los PDU 6 y 7 del Scenario 0 registran Failed de PC3, en la sede principal, a PC5, en la sede remota.*

### Barranquilla y Ponedera

![Montaje inferior con Barranquilla y Ponedera](02-topologia-barranquilla-ponedera.jpg)

*Simulación 1.pkt. Laptop1 está en Barranquilla y Server0 está en Ponedera. Las dos LAN se conectan por la WAN 21.0.0.0/30.*

![Interfaz WAN de Router0(1)](02-wan-router-barranquilla.jpg)

*Router0(1), Barranquilla. Gi0/1 tiene 21.0.0.1 y máscara 255.255.255.252.*

![Interfaz WAN de Router1(1)](02-wan-router-ponedera.jpg)

*Router1(1), Ponedera. Gi0/2 tiene 21.0.0.2 y máscara 255.255.255.252. Este valor proviene de la interfaz, que difiere del rótulo colocado junto al router en el dibujo.*

![PDU ICMP fallido de Laptop1 a Server0](02-icmp-barranquilla-ponedera.jpg)

*El PDU 8 de Scenario 0 registra Failed para Laptop1 → Server0, dentro del montaje inferior.*
