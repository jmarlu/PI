# Taller de copias y restauración

**Fase 9 · sesiones 29–30 · H8.** Parte de un servicio ya probado desde
`cli-linux` y del script de copia de la fase 8. Antes de empezar, revisa la
[diferencia entre snapshot, backup y copia del servicio](operacion-recuperacion.md#snapshot-backup-y-copia-del-servicio).

## Qué debes completar

| Trabajo | Resultado que se comprueba |
|---|---|
| Backup de `srv-aso` en Proxmox | Tarea terminada, copia localizada y alcance documentado |
| Backup de `cli-linux` en Proxmox | Tarea terminada, copia localizada y alcance documentado |
| Copia del servicio con tu script | Datos y configuración previstos, versión identificable y registro de ejecución |
| Recuperación de un fichero de prueba | Contenido recuperado y accesible desde el cliente, con tiempo medido |

La restauración completa de una VM o CT es una **demostración docente o
ampliación**, no otro mínimo obligatorio. No se exige instalar Proxmox Backup
Server. Un snapshot local tampoco sustituye ninguna de las copias anteriores.

## 1. Preparar origen, destino y espacio

En tu diseño anota qué volumen guarda los discos de los invitados, qué destino
recibirá los backups Proxmox y dónde guardará el servidor la copia del servicio.
Identifica el dispositivo físico del que depende cada uno.

**En el nodo Proxmox**, puedes consultar:

```bash
pvesm status
df -h
```

`df` informa sobre sistemas de archivos montados; no representa por sí solo
el espacio libre de todos los almacenamientos, por ejemplo un pool LVM-thin.
Contrasta las cifras con el panel y el tipo de almacenamiento.

El destino debe admitir contenido **Backup**, disponer de espacio y tener los
permisos acordados. `local` puede admitirlo si está configurado así; `local-lvm`
no se utiliza como carpeta de archivos de backup. No crees una carpeta nueva
suponiendo que por ello existe otro disco. Si utilizas un dispositivo externo,
comprueba que está realmente montado.

Si original y copia dependen del mismo disco o VDI, deja escrita esa limitación.
No borres la única copia válida para hacer sitio a la siguiente.

## 2. Copiar ambos invitados desde Proxmox

Repite estos pasos primero con `srv-aso` y después con `cli-linux`:

1. Selecciona el invitado y revisa sus discos o `rootfs` y puntos de montaje.
   Anota los que entrarán en la copia y los que queden fuera.
2. Abre **Backup → Backup now**. Selecciona el almacenamiento autorizado y
   el modo acordado; si usas `Stop`, prepara la interrupción del servicio.
3. Espera al final de la tarea. Revisa el log completo y el resultado;
   una tarea en ejecución todavía no es una copia terminada.
4. Localiza la copia en el destino y registra fecha, ubicación, tamaño y modo.
   En un destino de archivos puedes contrastar el listado desde el nodo:

   ```bash
   # Sustituye el ID del almacenamiento por el real.
   pvesm list ID_ALMACENAMIENTO --content backup
   ```

5. Comprueba el estado del invitado y del servicio después de la operación.
   Conserva evidencias revisadas del resultado de **cada** invitado.

El modo de backup llamado `snapshot` genera una copia; no equivale a guardar
solo una instantánea en el invitado. VM y LXC tienen mecanismos distintos:
en CT, `Stop` mantiene el contenedor detenido durante la copia; el modo
`snapshot` requiere soporte del almacenamiento. Los bind mounts y dispositivos
externos de un CT no se incluyen; revisa la opción de copia de sus volúmenes
adicionales. Consulta los [modos y exclusiones oficiales de Proxmox](https://github.com/proxmox/pve-docs/blob/master/vzdump.adoc).

## 3. Copiar el servicio

**Dentro de `srv-aso`**, revisa y ejecuta tu `scripts/backup_servicio.sh` con
las rutas de datos, configuración y destino de tu servicio. Sigue las
[comprobaciones de automatización](../proyecto/automatizacion.md#dos-scripts-propios-adaptados).

Antes de copiar, evita escrituras concurrentes mediante el procedimiento
aprobado para ese servicio. Por ejemplo, una ventana sin clientes escribiendo
y sin procesos locales que modifiquen los datos. El script inicial de la
plantilla no detiene automáticamente aplicaciones ni garantiza por sí solo
consistencia de bases de datos.

Anota el código de salida, la carpeta exacta de esa ejecución y el contenido
del log. Comprueba datos, configuración y metadatos necesarios. No elijas
una copia solo porque su nombre parezca la más reciente: una ejecución fallida
puede haber dejado una carpeta incompleta.

Para Samba, copiar datos y `smb.conf` no reconstruye por sí solo usuarios,
UID/GID, contraseñas ni todas sus dependencias. Documenta qué cubre tu script
y qué necesitaría una recuperación del servicio en otra máquina.
Si el fichero de configuración es un enlace simbólico, comprueba que la copia
contiene también su contenido real: copiar solo el enlace no garantiza poder
recuperar su destino.

## 4. Ensayar la recuperación de un fichero {#recuperacion-fichero}

Realiza el ensayo únicamente con un fichero prescindible creado para esta
prueba. No es necesario borrar una carpeta de trabajo ni destruir un invitado.

1. **Desde el cliente**, crea o sube un fichero nuevo a través del servicio.
   Guarda una referencia local de su contenido y calcula `sha256sum` sobre
   esa referencia. Verifica que puedes descargarlo antes del incidente.
2. **En el servidor**, ejecuta la copia con ese fichero ya presente. Confirma
   que está en una copia terminada y que su contenido coincide con la referencia.
3. Anota el momento del incidente y modifica o borra **solo ese fichero**
   a través del servicio. Comprueba desde el cliente que cambió o que ya no está.
4. **En el servidor**, restaura únicamente ese fichero desde la copia elegida,
   con el procedimiento aprobado. Revisa su propietario, grupo, permisos y ACL
   cuando proceda. No vuelques toda la copia encima del servicio para recuperar
   un solo dato.
5. **Desde el cliente**, descarga el fichero recuperado a una ruta local nueva,
   para evitar confundirlo con una descarga anterior. Compara el contenido con
   la referencia inicial y repite el acceso con la cuenta autorizada.
6. Detén la medición cuando esa prueba funcione. Registra el intervalo y lo
   que incluye. Si falla, conserva el resultado y explica qué queda pendiente.

Para comparar dos archivos locales dentro del cliente puedes utilizar:

```bash
sha256sum RUTA_REFERENCIA RUTA_DESCARGA_NUEVA
cmp -- RUTA_REFERENCIA RUTA_DESCARGA_NUEVA
```

`cmp` sin diferencias termina con código 0. Un hash igual acredita el contenido
comparado; además debes comprobar el acceso a través del servicio. No equivale
a demostrar la recuperación de todas sus cuentas ni de una VM completa.

## 5. Documentar el ensayo

Completa `docs/08-copias-restauracion.md` con datos reales:

| Copia | Origen y contenido incluido/excluido | Destino y dispositivo | Fecha, tamaño y resultado |
|---|---|---|---|
| Invitado `srv-aso` | | | |
| Invitado `cli-linux` | | | |
| Servicio | | | |

Añade el fichero de ensayo, la copia utilizada, la incidencia simulada,
los pasos de recuperación y la comparación final desde el cliente. Registra
el tiempo observado y compáralo con el objetivo RTO que hayas definido.
Para RPO identifica el estado recuperable de los datos; no lo confundas con
la hora en que terminó la tarea. Revisa el [ejemplo teórico](operacion-recuperacion.md#ejemplo-recuperacion).

Los backups se guardan fuera de GitHub. El repositorio conserva procedimiento,
código y evidencias revisadas; no contiene credenciales ni imágenes de invitados.

## Ampliación: recuperar el invitado completo

Reserva espacio e **ID libre entre todas las VM y CT**. Restaura a ese nuevo
ID, sin sobrescribir el original. Antes del primer arranque, desconecta o aísla
la red y revisa las interfaces y montajes recuperados. Una nueva etiqueta o ID
no elimina la IP ni todas las identidades que contiene el backup.

Comprueba arranque, datos, configuración e identidad antes de habilitar solo
la conexión necesaria para la prueba. Valida después el servicio desde un
cliente autorizado. Indica expresamente si esta ampliación no se ha realizado.

[Volver a la fase 9](../proyecto/fase-9-copias.md).
