# Laboratorio de redes con Cisco Packet Tracer

**Keiner Fontalvo Iglesia · Gestión de Redes de Datos**

Tres prácticas de configuración y diagnóstico de redes IPv4. Cada práctica incluye su archivo de Cisco Packet Tracer, el direccionamiento y capturas de la topología, la configuración y las pruebas de conectividad.

| Simulación | Qué se puede revisar |
| --- | --- |
| [1. Comunicación entre siete VLAN](01-vlan/README.md) | Dos bloques de acceso enlazados por tres routers con RIPv2 |
| [2. Conectividad entre sedes](02-sedes/README.md) | Enlaces entre la sede principal y la remota y entre Barranquilla y Ponedera |
| [3. Enrutamiento inter-VLAN](03-intervlan/README.md) | Switch multicapa 3560 y router 2901 con un switch 2960 |

Para reproducir una práctica, descarga su archivo `.pkt` desde el README y ábrelo en Cisco Packet Tracer con **File → Open**. Para repetir los envíos ICMP, usa **Add Simple PDU**, selecciona el origen y el destino y vuelve a enviar tras la resolución ARP de los equipos que intervienen.

También puedes [descargar las tres simulaciones juntas](https://raw.githubusercontent.com/Keiner17/laboratorio-redes-cisco/main/laboratorio-redes.zip).
