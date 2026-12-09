# Análisis de requisitos

La PYME necesita un sitio de cara al público y una aplicación interna con datos independientes. Sistemas administra mediante VPN. Se presupone que el cliente facilita aplicaciones compatibles con PHP 8.3, el dominio y una VPN corporativa. El diseño usa tres máquinas pequeñas. El dimensionamiento inicial será revisado tras medir tráfico y consumo.

| ID | Requisito | Criterio de aceptación para la futura implantación |
| --- | --- | --- |
| R1 | HTTPS para la web | Petición HTTP redirige y HTTPS presenta un certificado válido y responde 200 |
| R2 | Gestión restringida | Acceso HTTPS desde VPN y rechazo desde fuera, incluso si se conoce el nombre interno |
| R3 | Dos esquemas aislados | Cada cuenta de aplicación lee y escribe su esquema. El intento de lectura cruzada devuelve acceso denegado |
| R4 | Administración y red privadas | SSH por clave desde VPN. MariaDB accesible solo desde Apache |
| R5 | Avisos accionables | La caída de un endpoint genera un evento y la consola externa avisa si faltan comprobaciones |
| R6 | Copia y restauración | Snapshot diario verificado por sumas y restaurado en un entorno aislado |

Objetivos propuestos para validar con el cliente: RPO de 24 horas desde la última copia publicada correctamente y RTO de 4 horas desde la declaración del incidente. Una copia fallida puede comprometer el RPO. No hay alta disponibilidad con un solo servidor Apache y uno MariaDB. El desarrollo de aplicaciones, la compra de infraestructura y la instalación efectiva quedan fuera del ejercicio.

[Diseño](02-diseno.md) · [Plan de recuperación](06-recuperacion.md)
