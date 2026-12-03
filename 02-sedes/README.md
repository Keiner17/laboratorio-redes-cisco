# Simulación 2. Conectividad entre sedes

[Descargar simulacion-2.pkt](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/main/02-sedes/simulacion-2.pkt) · [Volver al portafolio](../README.md)

El archivo contiene dos montajes independientes. En la parte superior se conecta la sede principal con la remota. En la parte inferior, una segunda WAN comunica Barranquilla con Ponedera.

## Sede principal y sede remota

![Montaje superior de la sede principal y la sede remota en Cisco Packet Tracer](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/f15b217dc53ac1685760118097581cd4fd90c9f1/02-topologia-sedes.png)

*Vista lógica del montaje superior. Router0 y Router1 enlazan las dos sedes por Gi0/0.*

Los routers comparten la red `150.10.10.0/30`. Router0 tiene una ruta a `192.168.1.0/24` a través de `150.10.10.2`. Router1 tiene la ruta a `10.120.0.0/16` a través de `150.10.10.1`. Los dos usan subinterfaces 802.1Q para sus VLAN.

| Sede | Área | VLAN | Equipo | Dirección |
| --- | --- | --- | --- | --- |
| Principal | Administrativa | 10 | PC3 | `10.120.10.10` |
| Principal | Financiera | 20 | PC2 | `10.120.20.10` |
| Principal | Técnicos | 30 | PC0 | `10.120.30.10` |
| Principal | Visitantes | 40 | PC1 | `10.120.40.10` |
| Remota | Administrativa | 50 | PC6 | `192.168.1.10/25` |
| Remota | Técnicos | 60 | PC4 | `192.168.1.130/26` |
| Remota | Visitantes | 70 | PC5 | `192.168.1.194/27` |

Switch4 y Switch5 forman Port-channel1 con Fa0/3 y Fa0/4. El enlace Gi0/1 de Switch5 a Router0 transporta las VLAN 10, 20, 30, 40 y 99. En la sede remota, Gi0/1 de Switch2 es el troncal a Router1.

| VLAN remota | Puerta de enlace | Puerto de acceso en Switch2 |
| --- | --- | --- |
| 50 | `192.168.1.1` | Fa0/3 |
| 60 | `192.168.1.129` | Fa0/1 |
| 70 | `192.168.1.193` | Fa0/2 |

El PDU ICMP de PC3 (`10.120.10.10`) a PC5 (`192.168.1.194`) marcó **Successful** al repetir el envío después de la resolución ARP.

![PDU ICMP Successful de PC3 a PC5](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/f15b217dc53ac1685760118097581cd4fd90c9f1/02-icmp-sedes.png)

*Lista de PDU. La fila PC3 → PC5 comprueba el alcance entre la sede principal y la remota.*

## Barranquilla y Ponedera

![Montaje inferior con Barranquilla, Ponedera y la WAN en Cisco Packet Tracer](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/f15b217dc53ac1685760118097581cd4fd90c9f1/02-topologia-wan.png)

*Vista lógica del montaje inferior. Laptop1 está en Barranquilla y Server0 está en Ponedera. La WAN usa la red 21.0.0.0/30.*

| Sede | LAN | Interfaz WAN | Dirección WAN | Siguiente salto hacia la otra LAN |
| --- | --- | --- | --- | --- |
| Barranquilla | `192.168.21.0/24` | Router0(1) Gi0/1 | `21.0.0.1/30` | `21.0.0.2` |
| Ponedera | `172.21.0.0/16` | Router1(1) Gi0/2 | `21.0.0.2/30` | `21.0.0.1` |

Cada router tiene una ruta estática a la LAN del otro sitio. Las interfaces de la WAN se comprobaron en la pestaña **Config** de cada router.

![Interfaz Gi0/1 de Router0(1) con 21.0.0.1 y máscara 255.255.255.252](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/f15b217dc53ac1685760118097581cd4fd90c9f1/02-wan-barranquilla.png)

*Router0(1), Barranquilla. Gi0/1 está habilitada y tiene 21.0.0.1/30.*

![Interfaz Gi0/2 de Router1(1) con 21.0.0.2 y máscara 255.255.255.252](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/f15b217dc53ac1685760118097581cd4fd90c9f1/02-wan-ponedera.png)

*Router1(1), Ponedera. Gi0/2 está habilitada y tiene 21.0.0.2/30. El valor se tomó de la interfaz, cuyo rótulo en la topología muestra otra dirección.*

Desde Laptop1 (`192.168.21.11`) se ejecutó `ping 172.21.0.11` al servidor de Ponedera. Respondieron las cuatro solicitudes ICMP, con **0 % de pérdida**.

![Consola de Laptop1 con cuatro respuestas de Server0 y cero por ciento de pérdida](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/f15b217dc53ac1685760118097581cd4fd90c9f1/02-ping-wan.png)

*Laptop1, Barranquilla. La consola confirma cuatro respuestas de Server0 a través de la WAN.*
