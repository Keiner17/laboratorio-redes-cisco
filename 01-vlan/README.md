# Comunicación entre siete VLAN

[Volver al portafolio](../README.md) · [Descargar el paquete original](https://github.com/user-attachments/files/35755529/laboratorio-redes.zip)

Archivo de origen: **Simulación 3.pkt**. En el ZIP, este montaje está en `03-intervlan/simulacion-3.pkt`.

## Objetivo y topología

Comunicar equipos de siete VLAN repartidas en dos bloques de acceso. Router1, Router2 y Router3 forman un triángulo mediante tres enlaces /30. Router1 proporciona las puertas de enlace del bloque izquierdo mediante subinterfaces 802.1Q. El switch multicapa del bloque derecho proporciona las suyas mediante interfaces VLAN y se conecta a Router2 por el enlace enrutado `172.21.0.0/30`. El servidor `192.168.27.1` se conecta a Router3.

| Bloque | VLAN | Equipos | Puerta de enlace |
| --- | --- | --- | --- |
| Izquierdo | 10 | PC1, PC4 | `21.0.0.100` |
| Izquierdo | 20 | PC2, PC3 | `21.32.0.100` |
| Izquierdo | 30 | PC0 | `21.64.0.100` |
| Derecho | 40 | PC9 | `172.27.96.100` |
| Derecho | 50 | PC6, PC10 | `172.27.0.100` |
| Derecho | 60 | PC8, PC11 | `172.27.32.100` |
| Derecho | 70 | PC7 | `172.27.64.100` |

## Configuración guardada

En Switch2, PC6 se conecta a **Fa0/1** en la VLAN 50, PC7 a **Fa0/2** en la VLAN 70 y PC8 a **Fa0/3** en la VLAN 60. **Fa0/4** es un troncal hacia el switch multicapa. Los tres routers y el switch multicapa tienen RIPv2 configurado sin resumen automático. En Router1, las rutas operativas hacia las subredes del bloque derecho quedan por verificar con `show ip route`.

## Conectividad

La documentación previa reportó pruebas ICMP exitosas desde PC1 (`21.0.0.1`) hasta PC7 (`172.27.64.2`), PC6 (`172.27.0.2`) y PC8 (`172.27.32.2`). La configuración guardada confirma que esos pares pertenecen a bloques distintos. La documentación previa también reportó respuestas entre PC1 y PC3 en ambos sentidos, y de PC7 a PC6. Está pendiente repetir una prueba, por ejemplo de PC1 a PC7, y capturar el resultado en Packet Tracer.

[Evidencias de la práctica](evidencias/README.md)
