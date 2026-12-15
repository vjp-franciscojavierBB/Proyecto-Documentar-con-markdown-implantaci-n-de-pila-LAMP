# Diseño inicial de la infraestructura

```mermaid
flowchart LR
    Internet -->|HTTPS| Web["Apache y PHP"]
    VPN -->|HTTPS gestión| Web
    VPN -->|SSH| Web
    VPN -->|SSH| BD["MariaDB · red privada"]
    Web -->|Datos de las aplicaciones| BD
    Copias["Servidor de copias"] -->|Recogida vía SSH| Web
    Copias -->|Recogida vía SSH| BD
```

| Componente | Línea de versión | Función |
| --- | --- | --- |
| Ubuntu Server | 24.04 LTS | Sistema base |
| Apache | 2.4.59 | Aloja dos sitios virtuales |
| Certbot | 2.9 | Gestiona certificados TLS con ACME |
| PHP | 8.3 | Ejecuta las aplicaciones |
| MariaDB | 10.11 | Mantiene los esquemas web y gestión |
| OpenSSH y UFW | Paquetes de Ubuntu | Controlan el acceso administrativo y de red |

El sitio web público tendrá su propio dominio y la gestión dispondrá de un dominio interno. El acceso a gestión se limitará a la VPN. MariaDB atenderá conexiones solo desde el servidor web. El almacenamiento de copias se alojará en un nodo separado.

[Requisitos](01-analisis.md) · [Guía de acceso](04-instalacion/ssh-firewall.md)
