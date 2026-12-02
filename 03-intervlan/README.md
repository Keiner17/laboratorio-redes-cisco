# Enrutamiento inter-VLAN

[Volver al portafolio](../README.md) · [Descargar Simulación 2.pkt](Simulaci%C3%B3n%202.pkt) · [Descargar el paquete original](https://github.com/user-attachments/files/35755529/laboratorio-redes.zip)

Archivo de origen: **Simulación 2.pkt**. En el ZIP, este montaje está en `02-sedes/simulacion-2.pkt`.

## Objetivo y topología

Comparar dos diseños independientes que comunican las mismas tres VLAN. A la izquierda, **Multilayer Switch0** (3560) tiene `ip routing` y proporciona las tres puertas de enlace mediante interfaces VLAN. A la derecha, **Switch0** (2960) se conecta a **Router0** (2901). El enlace une **Gi0/1** del switch, configurado como troncal, con **Gi0/0** del router. Las subinterfaces del 2901 etiquetan cada VLAN con 802.1Q.

| VLAN | Subred | Puerta de enlace en ambos diseños | Interfaz en el 3560 | Subinterfaz en el 2901 |
| --- | --- | --- | --- | --- |
| 10 | `172.16.32.0/19` | `172.16.32.100` | `Vlan10` | `Gi0/0.10` |
| 20 | `172.16.64.0/19` | `172.16.64.100` | `Vlan20` | `Gi0/0.20` |
| 30 | `172.16.96.0/19` | `172.16.96.100` | `Vlan30` | `Gi0/0.30` |


### Puertos de acceso

| VLAN | Multilayer Switch0 (3560) | Switch0 (2960) |
| --- | --- | --- |
| 10 | Fa0/1–PC0, Fa0/3–PC2, Fa0/5–PC3 | Fa0/1–PC0(1), Fa0/3–PC3(1), Fa0/5–PC2(1) |
| 20 | Fa0/4–PC1, Fa0/6–PC4 | Fa0/2–PC1(1), Fa0/4–PC4(1) |
| 30 | Fa0/2–PC6, Fa0/7–PC5 | Fa0/6–PC5(1), Fa0/7–PC6(1) |

En el diseño del 3560, el tráfico entre VLAN pasa por las interfaces VLAN del mismo switch. En el diseño del 2901, el 2960 envía el paquete al router etiquetado con la VLAN de origen. El paquete vuelve por el mismo troncal con la etiqueta de la VLAN de destino.

## Conectividad

Las dos pruebas nuevas usaron PDU ICMP dentro de su respectivo diseño. La asignación guardada de puertos y direcciones confirma que los extremos de cada prueba pertenecen a VLAN distintas.

| Diseño | Origen | Destino | Resultado |
| --- | --- | --- | --- |
| 3560 | PC5 · 172.16.96.1 · VLAN 30 · Fa0/7 | PC4 · 172.16.64.2 · VLAN 20 · Fa0/6 | Successful |
| 2960 y 2901 | PC0(1) · 172.16.32.1 · VLAN 10 · Fa0/1 del 2960 | PC1(1) · 172.16.64.1 · VLAN 20 · Fa0/2 del 2960 | Successful |

La lista también trae sondas anteriores, entre ellas una de PC0 a PC3(1). Los dos diseños carecen de un enlace físico entre sí y reutilizan las mismas direcciones. Para verificar el enrutamiento de cada diseño se usaron las dos sondas nuevas de la tabla.

## Capturas de Cisco Packet Tracer

![Dos diseños inter-VLAN independientes en Packet Tracer](03-topologia.jpg)

*Simulación 2.pkt. El 3560 está a la izquierda. El 2960 y el 2901 están a la derecha.*

![Interfaces VLAN del 3560 activas en Packet Tracer](03-3560-interfaces-vlan.jpg)

*Multilayer Switch0. La salida de show ip interface brief muestra Vlan10, Vlan20 y Vlan30 en estado up/up con sus tres puertas de enlace.*

![Subinterfaces activas de Router0](03-2901-subinterfaces.jpg)

*Router0 (2901). Gi0/0.10, Gi0/0.20 y Gi0/0.30 aparecen up/up con las direcciones de puerta de enlace.*

![Salida de show interfaces trunk en Switch0](03-2960-troncal.jpg)

*Switch0 (2960). Gi0/1 aparece en trunking con 802.1Q, VLAN nativa 1 y VLAN 10, 20 y 30 activas y en forwarding.*

![PDU inter-VLAN exitoso en cada diseño](03-icmp-entre-vlan.jpg)

*Los PDU 6 y 7 registran Successful para PC5 → PC4 en el 3560 y PC0(1) → PC1(1) en el diseño del 2901.*
