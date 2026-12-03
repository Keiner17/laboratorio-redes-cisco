# Simulación 1. Comunicación entre siete VLAN

[Descargar simulacion-1.pkt](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/main/01-vlan/simulacion-1.pkt) · [Volver al portafolio](../README.md)

## Topología

El laboratorio comunica siete VLAN repartidas en dos bloques de acceso. Router1, Router2 y Router3 se conectan en triángulo. Router1 aloja las puertas de enlace del bloque izquierdo. El switch multicapa del bloque derecho aloja las suyas y se conecta a Router2 por un enlace enrutado. Router3 conecta el servidor.

![Topología de los dos bloques de VLAN abiertos en Cisco Packet Tracer](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/f15b217dc53ac1685760118097581cd4fd90c9f1/01-topologia.png)

*Vista lógica de la simulación 1. Los routers unen los bloques de acceso y Router3 conecta con Server0.*

| Bloque | VLAN | Equipos | Puerta de enlace |
| --- | --- | --- | --- |
| Izquierdo | 10 | PC1, PC4 | `21.0.0.100` |
| Izquierdo | 20 | PC2, PC3 | `21.32.0.100` |
| Izquierdo | 30 | PC0 | `21.64.0.100` |
| Derecho | 40 | PC9 | `172.27.96.100` |
| Derecho | 50 | PC6, PC10 | `172.27.0.100` |
| Derecho | 60 | PC8, PC11 | `172.27.32.100` |
| Derecho | 70 | PC7 | `172.27.64.100` |

## Configuración

Router1 recibe las VLAN 10, 20 y 30 por Gi0/0, conectado al troncal Fa0/4 de Switch0. Switch0 y Switch1 usan un Port-channel1 troncal negociado con PAgP. En el bloque derecho, el switch multicapa usa Vlan40, Vlan50, Vlan60 y Vlan70 con máscara /19. Se conecta a Fa0/23 y Fa0/24 de Switch2 por un enlace agregado con LACP.

El Port-channel1 del bloque izquierdo usa PAgP en modo `desirable` en Switch0 y `auto` en Switch1. En el bloque derecho, Fa0/1 y Fa0/2 del switch multicapa se enlazan con Switch2 mediante LACP activo/pasivo. En la VLAN 30, la subinterfaz de Router1 usa /15 y PC0 usa /11. Ambas máscaras incluyen la dirección de PC0 y la de su puerta de enlace.

![Salida de show vlan brief en Switch2](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/f15b217dc53ac1685760118097581cd4fd90c9f1/01-switch2-vlan.png)

*Switch2. Fa0/1 pertenece a la VLAN 50 y conecta con PC6, Fa0/3 pertenece a la VLAN 60 y conecta con PC8, y Fa0/2 pertenece a la VLAN 70 y conecta con PC7.*

Los tres routers y el switch multicapa tienen RIPv2 configurado sin resumen automático. En Router1, la ruta a `172.27.64.0/19` lleva al bloque derecho.

![Ruta RIP a la VLAN 70 en la consola de Router1](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/f15b217dc53ac1685760118097581cd4fd90c9f1/01-router1-rip.png)

*Router1. La ruta se aprendió por RIP con métrica 2. El siguiente salto es 50.0.0.2 por Gi0/1.*

| Extremo A | Extremo B | Red |
| --- | --- | --- |
| Router1 Gi0/1 · 50.0.0.1 | Router2 Gi0/1 · 50.0.0.2 | `50.0.0.0/30` |
| Router1 Gi0/2 · 60.0.0.1 | Router3 Gi0/0 · 60.0.0.2 | `60.0.0.0/30` |
| Router2 Gi0/2 · 70.0.0.1 | Router3 Gi0/1 · 70.0.0.2 | `70.0.0.0/30` |
| Router2 Gi0/0 · 172.21.0.1 | Multilayer Switch0 Gi0/1 · 172.21.0.2 | `172.21.0.0/30` |
| Router3 Gi0/2 · 192.168.27.4 | Server0 Fa0 · 192.168.27.1 | `192.168.27.0/24` |

## Prueba de conectividad

El PDU ICMP de PC1 (`21.0.0.1`, VLAN 10) a PC7 (`172.27.64.2`, VLAN 70) marcó **Successful** al repetir el envío después de la resolución ARP. La dirección de PC7 se verificó en la configuración del equipo. El rótulo del dibujo muestra `172.27.64.1`.

![PDU ICMP Successful de PC1 a PC7 en Cisco Packet Tracer](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/f15b217dc53ac1685760118097581cd4fd90c9f1/01-conectividad.png)

*Lista de PDU. La fila PC1 → PC7 confirma comunicación entre los dos bloques de acceso.*
