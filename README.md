# Laboratorio de redes con Cisco Packet Tracer

**Keiner Fontalvo Iglesia · Gestión de Redes de Datos**

## 1. Comunicación entre siete VLAN

Distribuí los equipos en dos bloques de acceso. El primero reúne las VLAN 10, 20 y 30. El segundo agrupa las VLAN 40, 50, 60 y 70. Tres routers forman un triángulo entre ambos bloques y el router inferior conecta el servidor 192.168.27.1.

Desde PC1 (21.0.0.1) comprobé la comunicación con PC7, PC6 y PC8. Cada destino pertenece a una VLAN diferente del bloque derecho. El registro ICMP también muestra respuestas entre PC1 y PC3 en ambos sentidos y de PC7 a PC6.

## 2. Conectividad entre sedes

En el primer montaje, dos routers Cisco 2911 enlazan la sede principal y la sede remota. La principal reúne cuatro áreas: Administrativa, Financiera, Técnicos y Visitantes. PC3, en Administrativa, alcanzó a PC2 en Financiera y a PC5 y PC6 en la sede remota. Esto permitió comprobar desde un mismo origen tanto la comunicación local como la que atraviesa la WAN.

El segundo montaje conecta Barranquilla (192.168.21.0/24) y Ponedera (172.21.0.0/16) mediante el enlace 21.0.0.0/30. Barranquilla cuenta con un PC y un portátil. En Ponedera se encuentra el servidor 172.21.0.11. Las cinco pruebas ICMP visibles corresponden al primer montaje.

## 3. Dos formas de enrutar entre VLAN

Comparé dos montajes independientes con las mismas subredes. En el primero, un switch multicapa 3560 realiza el enrutamiento. En el segundo, un switch 2960 conecta los equipos y un router 2901 atiende cada VLAN con una subinterfaz.

| VLAN | Subred | Puerta de enlace | Subinterfaz del 2901 |
| --- | --- | --- | --- |
| 10 | 172.16.32.0/19 | 172.16.32.100 | G0/0.10 |
| 20 | 172.16.64.0/19 | 172.16.64.100 | G0/0.20 |
| 30 | 172.16.96.0/19 | 172.16.96.100 | G0/0.30 |

En el bloque del 3560, PC5 alcanzó a PC4 y a PC1. En el bloque del 2901 aparece un envío exitoso de PC0(1) a PC3(1), dos equipos del mismo grupo. El intento de PC0 a PC3(1) figura como fallido: los equipos pertenecen a montajes separados físicamente.


## Archivos de práctica

Descarga el paquete y abre el archivo `.pkt` de cada carpeta en Cisco Packet Tracer.

[laboratorio-redes.zip](https://github.com/user-attachments/files/35755529/laboratorio-redes.zip)
