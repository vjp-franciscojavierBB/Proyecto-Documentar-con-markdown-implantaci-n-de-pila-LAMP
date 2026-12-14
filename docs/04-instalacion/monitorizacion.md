
# Monitorización del sistema

## 1. Objetivo

El objetivo de la monitorización es supervisar el estado y el rendimiento de los servidores de la empresa, detectar posibles incidencias y facilitar su resolución antes de que afecten a los usuarios.

Se utilizará Netdata como herramienta de monitorización, ya que permite consultar métricas del sistema en tiempo real mediante un panel web.

## 2. Herramienta de monitorización

La herramienta seleccionada es **Netdata**, que permitirá supervisar los principales recursos del servidor Linux.

Sus principales características son:

- Monitorización en tiempo real.
- Visualización de gráficos de rendimiento.
- Supervisión del uso de CPU y memoria RAM.
- Control del espacio disponible en disco.
- Supervisión de servicios y procesos.
- Configuración de alertas ante posibles incidencias.

## 3. Elementos que se supervisarán

Se controlarán los siguientes elementos de la infraestructura:

| Elemento | Métrica supervisada | Objetivo |
|---|---|---|
| CPU | Porcentaje de utilización | Detectar sobrecargas. |
| Memoria RAM | Memoria utilizada y disponible | Evitar falta de memoria. |
| Disco | Espacio utilizado y disponible | Prevenir que el disco se llene. |
| Apache | Estado del servicio y peticiones | Comprobar la disponibilidad web. |
| MySQL/MariaDB | Estado del servicio y conexiones | Garantizar el acceso a las bases de datos. |
| Red | Tráfico de entrada y salida | Detectar anomalías de tráfico. |

## 4. Configuración de la monitorización

Netdata se instalará en el servidor Linux y permitirá consultar las métricas desde un navegador web.

El acceso al panel de monitorización estará restringido al personal autorizado de administración de sistemas.

Se recomienda limitar el acceso mediante la red interna o una conexión VPN y utilizar conexiones seguras.

## 5. Sistema de alertas

Se configurarán alertas para detectar situaciones que puedan comprometer el funcionamiento de la infraestructura.

Entre los eventos que deberán generar avisos se encuentran:

- Uso elevado de CPU.
- Consumo excesivo de memoria RAM.
- Poco espacio disponible en disco.
- Caída del servicio Apache.
- Caída del servicio MySQL/MariaDB.
- Problemas de conectividad de red.


### 5.1. Umbrales de alerta

Se establecerán dos niveles de alerta: Warning (advertencia) y Critical (crítico).

Los siguientes valores serán los umbrales iniciales de referencia:

| Recurso | Warning | Critical |
|---|---|---|
| CPU | Superior al 80% durante 5 minutos | Superior al 90% durante 5 minutos |
| Memoria RAM | Superior al 85% de uso | Superior al 95% de uso |
| Disco | Más del 80% de espacio ocupado | Más del 90% de espacio ocupado |
| Apache | Servicio detenido | No disponible para los usuarios |
| MySQL/MariaDB | Servicio detenido | No disponible para las aplicaciones |

Los umbrales se podrán ajustar según la capacidad del servidor y el comportamiento habitual de la infraestructura.

### 5.2. Actuación ante las alertas

Cuando se genere una alerta se aplicará el siguiente procedimiento:

- **Warning:** el administrador revisará las métricas y comprobará si existe un consumo anormal de recursos.
- **Critical:** se deberá investigar la incidencia de forma prioritaria y aplicar las medidas necesarias para recuperar el servicio.
- **Caída de servicios:** se comprobará el estado de Apache o MySQL/MariaDB, se revisarán sus registros y se documentará la incidencia.

Las alertas deberán quedar registradas para facilitar el seguimiento y detectar problemas recurrentes.

## 6. Revisión y mantenimiento

El administrador de sistemas deberá:

- Revisar periódicamente el panel de Netdata.
- Comprobar las alertas generadas.
- Investigar los consumos anormales de recursos.
- Verificar que Apache y MySQL/MariaDB permanecen disponibles.
- Registrar las incidencias detectadas y las medidas aplicadas.

## 7. Gestión de incidencias

Cuando se detecte una alerta, se seguirá este procedimiento:

1. Identificar el recurso o servicio que ha generado la alerta.
2. Consultar las métricas para determinar el origen del problema.
3. Comprobar los registros del sistema y del servicio afectado.
4. Aplicar las medidas correctivas necesarias.
5. Verificar que el servicio vuelve a funcionar correctamente.
6. Registrar la incidencia y su resolución.
