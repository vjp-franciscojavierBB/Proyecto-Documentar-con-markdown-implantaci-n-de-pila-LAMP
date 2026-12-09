
# Política de copias de seguridad

## 1. Objetivo

El objetivo de esta política es garantizar la protección de la información de la empresa mediante la realización periódica de copias de seguridad.

Estas copias permitirán recuperar los datos ante situaciones como fallos del sistema, errores humanos, pérdida de información o incidentes de seguridad.

## 2. Información que se protegerá

Se realizarán copias de seguridad de los siguientes elementos:

- Bases de datos MySQL/MariaDB.
- Archivos de la página web.
- Archivos de configuración de los servicios.
- Documentación y datos necesarios para recuperar la infraestructura.

## 3. Herramientas utilizadas

Se utilizarán las siguientes herramientas:

| Herramienta | Función |
|---|---|
| mysqldump | Exportar las bases de datos a archivos SQL. |
| rsync | Copiar archivos y directorios al almacenamiento de copias. |
| cron | Programar la ejecución automática de las copias. |
| gzip | Comprimir los archivos de las copias de seguridad. |

## 4. Frecuencia de las copias

Se establece la siguiente planificación:

| Tipo de copia | Frecuencia | Descripción |
|---|---|---|
| Bases de datos | Diaria | Exportación de las bases de datos mediante mysqldump. |
| Archivos web | Diaria | Copia de los archivos de la aplicación mediante rsync. |
| Configuración | Semanal | Copia de los archivos de configuración de los servicios. |
| Copia completa | Semanal | Reunión de los datos y archivos necesarios para la recuperación. |

Las copias diarias se realizarán durante la madrugada para reducir el impacto sobre el funcionamiento normal de la empresa.

## 5. Realización de las copias

### 5.1. Copia de las bases de datos

Se utilizará mysqldump para exportar las bases de datos MySQL/MariaDB.

Ejemplo de comando:

```bash
mysqldump -u usuario -p nombre_base_datos > backup.sql
```

El archivo generado contendrá la información necesaria para restaurar la base de datos.

Se recomienda utilizar un usuario específico para las copias de seguridad y proteger sus credenciales.

### 5.2. Copia de los archivos del servidor

Se utilizará rsync para copiar los archivos de la página web y otros directorios importantes.

Ejemplo:

```bash
rsync -av /var/www/html/ /backups/web/
```

Esta herramienta permite sincronizar los archivos y conservar información sobre los cambios realizados.

### 5.3. Compresión de las copias

Para reducir el espacio de almacenamiento, los archivos de las bases de datos podrán comprimirse utilizando gzip.

Ejemplo:

```bash
gzip backup.sql
```

El resultado será un archivo comprimido con extensión `.gz`.

## 6. Automatización de las copias

Las tareas se programarán mediante cron para evitar que el administrador tenga que ejecutarlas manualmente.

Ejemplo de entrada en el cron:

```cron
0 2 * * * /usr/local/bin/backup.sh
```

Esta programación ejecutará el script de copias todos los días a las 02:00 horas.

El script deberá registrar los resultados de cada ejecución para facilitar la detección de errores.

## 7. Política de rotación y conservación

Para evitar que el almacenamiento se llene, se establecerá una política de conservación:

| Tipo de copia | Tiempo de conservación |
|---|---|
| Copias diarias | 7 días |
| Copias semanales | 4 semanas |
| Copias mensuales | 3 meses |

Las copias más antiguas se eliminarán automáticamente cuando superen el periodo establecido.

Siempre que sea posible, se conservará una copia adicional en una ubicación externa al servidor principal para proteger la información ante fallos físicos o incidentes de seguridad.

## 8. Seguridad de las copias

Las copias de seguridad deberán cumplir las siguientes medidas:

- Restringir el acceso al personal autorizado.
- Proteger los archivos mediante permisos adecuados.
- Cifrar las copias almacenadas fuera del servidor.
- No guardar las contraseñas directamente en los scripts.
- Mantener copias en una ubicación independiente del servidor principal.

## 9. Verificación de las copias

El administrador deberá comprobar periódicamente que las copias se realizan correctamente.

Se realizarán las siguientes comprobaciones:

1. Verificar que los archivos de copia se han generado.
2. Comprobar que los archivos no están vacíos.
3. Revisar los registros de ejecución.
4. Comprobar que las copias comprimidas pueden abrirse.
5. Realizar pruebas periódicas de restauración en un entorno de pruebas.

## 10. Restauración de la información

En caso de pérdida de información, se utilizarán las copias disponibles para recuperar los datos.

Para restaurar una base de datos se podrá utilizar:

```bash
mysql -u usuario -p nombre_base_datos < backup.sql
```

La restauración de los archivos web se realizará utilizando la copia correspondiente mediante rsync.

Antes de realizar una restauración en producción, se comprobará la integridad de los archivos y se evaluará el alcance de la incidencia.

## 11. Responsabilidades

El administrador de sistemas será responsable de:

- Supervisar la ejecución de las copias.
- Revisar los registros de errores.
- Controlar el espacio de almacenamiento.
- Comprobar la política de rotación.
- Realizar pruebas de restauración.
- Registrar las incidencias relacionadas con las copias de seguridad.
