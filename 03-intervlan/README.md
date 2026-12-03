# Simulación 3. Enrutamiento inter-VLAN

[Descargar simulacion-3.pkt](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/main/03-intervlan/simulacion-3.pkt) · [Volver al portafolio](../README.md)

## Topología

El archivo compara dos diseños independientes con las mismas tres VLAN. A la izquierda, un switch multicapa 3560 enruta mediante interfaces VLAN, también llamadas SVI. A la derecha, un switch 2960 transporta las VLAN por un troncal 802.1Q hasta las subinterfaces de un router 2901.

![Dos diseños inter-VLAN abiertos en Cisco Packet Tracer](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/f15b217dc53ac1685760118097581cd4fd90c9f1/03-topologia.png)

*Vista lógica de la simulación 3. A la izquierda está el 3560 y a la derecha el 2960 con el 2901.*

| VLAN | Subred | Puerta de enlace en ambos diseños | Interfaz en el 3560 | Subinterfaz en el 2901 |
| --- | --- | --- | --- | --- |
| 10 | `172.16.32.0/19` | `172.16.32.100` | Vlan10 | Gi0/0.10 |
| 20 | `172.16.64.0/19` | `172.16.64.100` | Vlan20 | Gi0/0.20 |
| 30 | `172.16.96.0/19` | `172.16.96.100` | Vlan30 | Gi0/0.30 |

## Configuración

El 3560 tiene `ip routing` habilitado y proporciona las tres puertas de enlace mediante sus SVI.

![Interfaces Vlan10, Vlan20 y Vlan30 activas en el 3560](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/f15b217dc53ac1685760118097581cd4fd90c9f1/03-3560-svi.png)

*Multilayer Switch0 (3560). Vlan10, Vlan20 y Vlan30 aparecen en estado up/up con las direcciones de la tabla.*

El 2901 usa Gi0/0.10, Gi0/0.20 y Gi0/0.30. Cada subinterfaz procesa la etiqueta 802.1Q de su VLAN.

![Subinterfaces activas de Router0 en la salida de show ip interface brief](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/f15b217dc53ac1685760118097581cd4fd90c9f1/03-2901-subinterfaces.png)

*Router0 (2901). Las tres subinterfaces están up/up y sus direcciones son las puertas de enlace de los equipos.*

El 2960 conecta Gi0/1 a Gi0/0 del 2901. Cuando el tráfico cruza a otra VLAN, sale hacia el router y vuelve por el mismo enlace con la etiqueta de destino.

![Salida de show interfaces trunk en el switch 2960](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/f15b217dc53ac1685760118097581cd4fd90c9f1/03-2960-troncal.png)

*Switch0 (2960). Gi0/1 opera como troncal 802.1Q con VLAN nativa 1. Las VLAN 10, 20 y 30 están activas y en reenvío.*

Los puertos de acceso distribuyen los equipos de esta forma.

| VLAN | Multilayer Switch0 (3560) | Switch0 (2960) |
| --- | --- | --- |
| 10 | Fa0/1–PC0, Fa0/3–PC2, Fa0/5–PC3 | Fa0/1–PC0(1), Fa0/3–PC3(1), Fa0/5–PC2(1) |
| 20 | Fa0/4–PC1, Fa0/6–PC4 | Fa0/2–PC1(1), Fa0/4–PC4(1) |
| 30 | Fa0/2–PC6, Fa0/7–PC5 | Fa0/6–PC5(1), Fa0/7–PC6(1) |

## Pruebas de conectividad

Después de la resolución ARP, los dos PDU ICMP registraron **Successful**. Cada prueba cruza VLAN dentro de su propio diseño.

| Diseño | Origen | Destino |
| --- | --- | --- |
| 3560 | PC5 · VLAN 30 · `172.16.96.1` · Fa0/7 | PC4 · VLAN 20 · `172.16.64.2` · Fa0/6 |
| 2960 y 2901 | PC0(1) · VLAN 10 · `172.16.32.1` · Fa0/1 | PC1(1) · VLAN 20 · `172.16.64.1` · Fa0/2 |

![Dos PDU ICMP Successful para los diseños del 3560 y del 2901](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/f15b217dc53ac1685760118097581cd4fd90c9f1/03-conectividad.png)

*Lista de PDU. PC5 → PC4 comprueba el diseño con el 3560. PC0(1) → PC1(1) comprueba el diseño con el 2901 y el 2960.*
