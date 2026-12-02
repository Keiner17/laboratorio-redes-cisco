# Enrutamiento inter-VLAN

[Volver al portafolio](../README.md) · [Descargar el paquete original](https://github.com/user-attachments/files/35755529/laboratorio-redes.zip)

Archivo de origen: **Simulación 2.pkt**. En el ZIP, este montaje está en `02-sedes/simulacion-2.pkt`.

## Objetivo y topología

Comparar dos diseños independientes que comunican las mismas tres VLAN. A la izquierda, **Multilayer Switch0** (3560) tiene `ip routing` y proporciona las tres puertas de enlace mediante interfaces VLAN. A la derecha, **Switch0** (2960) se conecta a **Router0** (2901). El enlace une **Gi0/1** del switch, configurado como troncal, con **Gi0/0** del router. Las subinterfaces del 2901 etiquetan cada VLAN con 802.1Q.

| VLAN | Subred | Puerta de enlace en ambos diseños | Interfaz en el 3560 | Subinterfaz en el 2901 |
| --- | --- | --- | --- | --- |
| 10 | `172.16.32.0/19` | `172.16.32.100` | `Vlan10` | `Gi0/0.10` |
| 20 | `172.16.64.0/19` | `172.16.64.100` | `Vlan20` | `Gi0/0.20` |
| 30 | `172.16.96.0/19` | `172.16.96.100` | `Vlan30` | `Gi0/0.30` |

## Conectividad

La documentación previa reportó éxito de PC5 a PC4 y de PC5 a PC1 en el 3560. Según los puertos de acceso guardados, ese par cruza de VLAN 30 a VLAN 20. En el diseño del 2901 se reportó éxito de PC0(1) a PC3(1). Ambos puertos están en la VLAN 10. También se reportó un fallo de PC0 a PC3(1). El cableado guardado confirma que los equipos pertenecen a montajes físicamente separados.

Estas son las pruebas inter-VLAN pendientes de ejecución y captura. Los extremos se identificaron con el direccionamiento y los puertos de acceso guardados.

| Diseño | Origen | Destino |
| --- | --- | --- |
| 3560 | PC5, `172.16.96.1`, VLAN 30, **Fa0/7** | PC4, `172.16.64.2`, VLAN 20, **Fa0/6** |
| 2960 y 2901 | PC0(1), `172.16.32.1`, VLAN 10, **Fa0/1** del 2960 | PC1(1), `172.16.64.1`, VLAN 20, **Fa0/2** del 2960 |

[Evidencias de la práctica](evidencias/README.md)
