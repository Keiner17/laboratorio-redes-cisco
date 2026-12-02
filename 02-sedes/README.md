# Conectividad entre sedes

[Volver al portafolio](../README.md) · [Descargar el paquete original](https://github.com/user-attachments/files/35755529/laboratorio-redes.zip)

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

La documentación previa reportó ICMP exitoso desde PC3 hasta PC2 en la sede principal, y hasta PC5 (`192.168.1.194`) y PC6 (`192.168.1.10`) en la sede remota. Las tres sondas están guardadas en el escenario del archivo. La documentación previa también reportó éxito de PC1 a PC0 en la sede principal y de PC4 a PC5 en la remota. Está pendiente repetir la prueba entre sedes y capturar su resultado.

## Barranquilla y Ponedera

| Sede | LAN | Router e interfaz WAN | Dirección WAN |
| --- | --- | --- | --- |
| Barranquilla | `192.168.21.0/24` | Router0(1), **Gi0/1** | `21.0.0.1/30` |
| Ponedera | `172.21.0.0/16` | Router1(1), **Gi0/2** | `21.0.0.2/30` |

Router0(1) tiene una ruta estática a la LAN de Ponedera por `21.0.0.2`. Router1(1) tiene la ruta de retorno a Barranquilla por `21.0.0.1`. El archivo guarda una sonda de PC0(1) (`192.168.21.10`) a PC1(1) (`172.21.0.10`). La prueba de Laptop1 (`192.168.21.11`) a Server0 (`172.21.0.11`) está pendiente de ejecución y captura.

[Evidencias de la práctica](evidencias/README.md)
