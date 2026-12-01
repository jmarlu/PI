# Plantilla Linux, servidor y cliente

**Sesiones 13-20.** El nodo y el diseño deben estar validados.
Elige VM o LXC según tu investigación, no por apariencia del asistente.

Para entender qué vas a reutilizar, revisa el
[ejemplo de ISO, plantilla y clon](clonado-teoria.md#iso-plantilla-clon).
Después elige un recorrido: [ejemplo VM](#ejemplo-vm) o
[ejemplo LXC](#ejemplo-lxc). Las dos rutas son alternativas.

## Ruta VM

1. Descarga la ISO Linux aprobada y registra versión y fuente.
2. En tu nodo, crea una VM base con ID libre, nombre, CPU, RAM, disco y red
   previstos. Selecciona el storage correcto y el medio de instalación.
3. Instala un Linux mínimo. Documenta particiones, usuario administrativo,
   hostname y red.
4. Desde el invitado, prepara los paquetes comunes.
5. Si utilizas cloud-init, añade su disco desde Proxmox y prepara el paquete
   en el invitado. Configura usuario, clave pública y parámetros de cada clon.
6. Limpia datos de prueba, secretos e identidades específicas mediante el
   procedimiento de tu distribución y apaga de forma ordenada.
7. Convierte la base en plantilla desde Proxmox.
8. Crea un clon de prueba con ID, nombre e IP distintos y verifica su identidad.

Una plantilla convertida deja de ser una VM normal de trabajo. Conserva un
plan para actualizar la base o generar una nueva versión.
[Manual de VMs](https://pve.proxmox.com/pve-docs/chapter-qm.html).

## Ruta LXC

1. En el storage habilitado, descarga una plantilla CT Linux autorizada.
2. Crea un CT base con ID libre, hostname, cuota y red del diseño.
3. Mantén el CT **no privilegiado** salvo necesidad justificada y autorizada.
4. Configura paquetes y usuario administrativo dentro del CT.
5. Detén el CT de forma ordenada y conviértelo en plantilla reutilizable.
6. Clona y asigna nombre e IP diferentes; comprueba permisos, SSH y servicio.

No habilites nesting, dispositivos o contenedores privilegiados simplemente
para evitar un error. Investiga el requisito y consúltalo.
El CT usa el kernel del nodo y no necesita `qemu-guest-agent`.
[Manual de contenedores](https://pve.proxmox.com/pve-docs/chapter-pct.html).

## Configuración común dentro del Linux base

Ejemplo para Debian/Ubuntu con permisos sudo, **no para el nodo Proxmox**:

~~~bash
sudo apt update
sudo apt install openssh-server sudo curl nano rsync acl python3
timedatectl
sudo systemctl enable --now ssh
~~~

El usuario administrativo debe existir y disponer del sudo autorizado.
Si aún no lo tiene, el profesor supervisará su creación desde la consola.
Solo en una VM añade `qemu-guest-agent` y activa su opción en Proxmox.
Cloud-init también es una preparación específica de la ruta VM, no un requisito
de los contenedores.

Desde el equipo de administración comprueba SSH con la cuenta no root.
Antes de convertir en plantilla, retira claves privadas, tokens y datos de pruebas.
No dupliques direcciones, identidad del sistema ni claves privadas de host SSH.
Usa los mecanismos de cloud-init o de inicialización de la distribución para
regenerar identidades; verifica el resultado en los clones.
[Cloud-init y limpieza](https://cloudinit.readthedocs.io/en/latest/reference/cli.html#clean).

## Ejemplos guiados: de la base al clon de ensayo {#ejemplos-guiados}

Los valores siguientes sirven para seguir la explicación. Antes de usarlos,
comprueba IDs e IP libres y adapta los recursos al presupuesto de la fase 4.
Se utiliza la [red local del proyecto](virtualbox.md#red-local).

| Dato | Base de ejemplo | Clon de ensayo |
|---|---|---|
| ID en Proxmox | `900` | `910` |
| Nombre | `linux-base-v1` | `prueba-plantilla` |
| IP durante la preparación o prueba | `192.168.56.40/24` | `192.168.56.50/24` |
| Bridge de invitados | `vmbr1` | `vmbr1` |
| Gateway y DNS | `192.168.56.10` y `10.0.2.3` | Los mismos, si mantienes ese diseño |

El ID 900 se usa para **una VM o un CT**; no crees ambos con ese ID.
El clon 910 sirve para aceptar la plantilla en la fase 5. El servidor y el
cliente definitivos se despliegan en la fase 6; no hace falta adelantarlos.

### Ejemplo VM: Linux mínimo sin cloud-init {#ejemplo-vm}

Este recorrido permite practicar la personalización manual. Necesitas que
la virtualización anidada del montaje funcione para arrancar la VM con KVM.
Una asignación inicial orientativa es 1 vCPU, 1 GiB de RAM y 8 GiB de disco,
sin escritorio; ajusta esos valores a la distribución y al espacio disponible.

1. En Proxmox, abre **Create VM**. Usa el ID libre, el nombre de la base,
   la ISO Linux aprobada, el almacenamiento de discos validado y `vmbr1`.
   Completa la instalación mínima desde la consola.
2. Dentro de la VM, configura el acceso administrativo y los paquetes comunes
   del apartado anterior. Configura la IP temporal `.40` con el mecanismo de
   red de tu distribución. Comprueba SSH desde el anfitrión antes de limpiar.
3. Registra versión, recursos, paquetes y qué datos deberá generar o recibir
   el clon. Aplica el procedimiento de limpieza revisado para esa distribución.
   Debe prever también cómo se crearán las nuevas claves de host SSH y la
   identidad del sistema; anota si requiere una intervención por consola.
4. Apaga Linux de forma ordenada. En Proxmox, comprueba el estado detenido y
   utiliza **Convert to template** en el menú de la base. El icono confirma la
   conversión; la prueba del siguiente paso confirma si puede reutilizarse.
5. En la plantilla, elige **Clone** y crea el ID 910, `prueba-plantilla`.
   Para este ejemplo selecciona **Full Clone** si hay espacio suficiente.
   Registra el almacenamiento y espera a que la tarea termine correctamente.
6. Antes de arrancar, deja desconectada su interfaz virtual desde **Hardware**
   para evitar que use `.40` mientras personalizas el sistema. Entra por la
   consola, asigna hostname `prueba-plantilla` e IP `.50` y completa la
   inicialización de identidades. El nombre del panel y una MAC nueva no
   sustituyen estos pasos dentro de Linux.
7. Con el direccionamiento revisado, reconecta la interfaz y realiza las
   [pruebas de aceptación](#registro-validacion). Si falla alguna, documenta
   la causa y repite la prueba tras corregirla.

Los nombres de las opciones pueden variar con el idioma de la interfaz.
Referencia: [plantillas y clones de VM de Proxmox](https://github.com/proxmox/pve-docs/blob/master/qm.adoc).

### Ejemplo LXC: preparar un CT no privilegiado {#ejemplo-lxc}

Una asignación inicial orientativa para la base es 1 core, 512 MiB de RAM y
4 GiB de rootfs, sin escritorio. Confirma que la distribución y el servicio
previsto caben en esos recursos.

1. En el almacenamiento que admite **Container template**, abre **CT Templates**
   y descarga el archivo Debian/Ubuntu autorizado. Anota el nombre exacto.
   Ese archivo es el origen del CT; todavía no contiene tu preparación propia.
2. Abre **Create CT**. Usa el ID 900 libre, el hostname de la base y el archivo
   descargado. Mantén **Unprivileged container** activado. Elige el almacenamiento
   validado para `rootfs` y la red `vmbr1`, `.40/24`, gateway `.10` y DNS indicado
   en la tabla. Introduce las credenciales por el asistente, sin publicarlas.
3. Arranca el CT y entra en su consola. Prepara la cuenta administrativa,
   SSH, actualizaciones y paquetes comunes. Prueba el acceso desde el
   anfitrión. Aquí no se instala QEMU Guest Agent ni se añade un disco cloud-init.
4. Documenta y aplica la preparación de identidades de la distribución para
   su clonación con LXC. Comprueba el resultado en el clon; no presupongas que
   cualquier archivo CT o configuración personalizada se comporta igual.
5. Apaga el CT de forma ordenada y, cuando esté detenido, utiliza
   **Convert to template**. Después abre **Clone**, crea 910 con hostname
   `prueba-plantilla` y elige **Full Clone** para este ejemplo si hay espacio.
6. Antes del primer arranque, revisa **Network** en el nuevo CT y configura
   `.50/24`, manteniendo el bridge y el gateway previstos. Revisa también el
   hostname en **DNS**. Confirma después esos valores desde la consola interior.
7. Ejecuta las [pruebas de aceptación](#registro-validacion), incluidas las
   identidades de Linux y SSH. Conserva el estado no privilegiado.

El archivo de plantilla descargado y el `rootfs` del CT pueden estar en
almacenamientos diferentes: uno guarda el archivo de origen y otro el sistema
del invitado. Referencia: [manual oficial de LXC](https://github.com/proxmox/pve-docs/blob/master/pct.adoc).

### Antes de convertir: acuerdo sobre la limpieza

Completa esta revisión con el profesor para la distribución elegida:

| Qué revisar en la base | Qué debe quedar previsto |
|---|---|
| Archivos personales, historiales y datos de prueba | Qué se retira y cómo se comprueba |
| Acceso administrativo | Cuenta y permisos necesarios; credenciales fuera del repositorio |
| Nombre y red temporales | Dónde y cuándo se asignan los valores del clon |
| `machine-id` y claves de host SSH | Procedimiento concreto de preparación y regeneración, y prueba posterior |

No apliques una receta de limpieza de VM a un LXC sin revisarla. Si retiras
las claves de host, SSH necesitará claves nuevas para funcionar. Disponer de
consola y comprobar el acceso posterior forma parte del procedimiento.

## Comprobar la identidad sin adivinar

Después de clonar, entra por la **consola del clon** antes de conectarte por
SSH. En un Debian/Ubuntu con systemd y OpenSSH puedes consultar:

~~~bash
hostnamectl
ip -br addr
ip route
cat /etc/machine-id
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
~~~

La última orden muestra la huella de una clave pública de host; no muestra
su clave privada. Si ese tipo de clave no existe, revisa las claves públicas
de host que haya generado OpenSSH en tu distribución. Compara los resultados
con otro clon o con el registro de la base y anota qué ha cambiado.

Desde el **anfitrión**, prueba SSH con la cuenta administrativa del clon.
`cli-linux` todavía no existe en esta fase: se creará después. Conserva la
consola mientras compruebas el acceso.

Por ejemplo, cuando hayas creado `srv-aso` y le hayas asignado `.20`:

~~~bash
ssh USUARIO_ADMIN@192.168.56.20
~~~

En S14 pruebas la base desde el anfitrión. Tras desplegar servidor y cliente
en la fase 6, repite el acceso en ambos y comprueba la comunicación entre ellos.

Si dos clones comparten IP, nombre o claves de host, revisa la preparación
de la base con el profesor y repite la prueba. Los pasos de limpieza dependen
de la distribución y de si usas VM o LXC; las órdenes de consulta anteriores
no sustituyen esa preparación.

## Desplegar las dos máquinas

| Máquina | Función | Comprobaciones |
|---|---|---|
| `srv-aso` | Servicio ASO | Nombre/IP únicos, sudo, SSH, paquetes |
| `cli-linux` | Pruebas independientes | Nombre/IP únicos, conectividad y cliente del servicio |

Crea ambas desde la plantilla validada. Un clon completo consume más espacio
pero no depende del disco base; un clon enlazado depende de su base y del
storage que lo soporte. Justifica tu elección.

Verifica en cada invitado:

~~~bash
hostnamectl
ip -br addr
ip route
free -h
df -h
~~~

Compara nombres, IP, `/etc/machine-id` y huellas públicas de SSH cuando correspondan.
No publiques claves privadas. No cambies una huella conocida en el cliente SSH
sin comprobar antes que realmente has recreado ese invitado.

## Ejemplo de validación de un clon

Escenario didáctico: la plantilla tiene ID 900 y has creado la VM 101
`srv-aso`, con la IP prevista `192.168.56.20/24`. Los números son ejemplos,
no IDs que debas reutilizar sin comprobarlos.

1. En Proxmox comprueba el ID, disco, bridge y recursos del clon.
2. En su consola comprueba hostname e IP antes de conectarlo donde pueda
   duplicar la dirección de otra máquina.
3. Desde el equipo de administración, verifica su identidad SSH mediante
   el mecanismo autorizado y prueba acceso.
4. Confirma que no heredó datos personales ni secretos de la base.
5. Repite con `cli-linux` y compara los resultados de ambos.

Si Proxmox muestra `srv-aso` pero el sistema interior conserva el hostname
de la base, **la clonación del objeto no ha resuelto toda la inicialización**.
Registra qué debe generar la plantilla y qué debes configurar en cada clon.

El QEMU Guest Agent es otro ejemplo de comprobación en dos lados: en una VM
debe estar instalado y funcionando dentro, y Proxmox debe tener habilitado
su uso. Una casilla marcada no demuestra la comunicación. En un CT no
necesitas ese agente porque no es una VM QEMU.

Las relaciones entre [base, disco e identidad](clonado-teoria.md#ejemplo-identidad)
explican por qué estas pruebas forman parte de aceptar la plantilla.

## Registrar las pruebas de aceptación {#registro-validacion}

Realiza estas consultas **dentro del clon Linux**, por consola:

~~~bash
hostnamectl --static
ip -br addr
ip route
systemctl is-active ssh
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
~~~

Para comparar `machine-id`, consulta localmente `cat /etc/machine-id` como se
explica arriba y registra si es diferente, sin publicar el valor completo.
Si no existe esa clave SSH, utiliza una clave pública de host del tipo que
realmente haya generado el sistema.

Después, **desde el anfitrión**, verifica la huella por el mecanismo autorizado
y prueba `ssh USUARIO_ADMIN@192.168.56.50`. Ya dentro de esa sesión, comprueba
`sudo -v` con los permisos acordados.

| Prueba | Resultado esperado en el ejemplo | Qué registrar |
|---|---|---|
| Arranque | Consola accesible y Linux operativo | Resultado y errores, si aparecen |
| Hostname | `prueba-plantilla` también dentro de Linux | Salida de la consulta |
| Red | `.50/24`, bridge `vmbr1` en Proxmox y ruta prevista | IP, bridge y ruta observados |
| Identidad systemd | Distinta de la base y de otro clon cuando se compare | Comparación local, sin copiar el identificador completo |
| Host SSH | Huella propia, diferente de la base y del otro clon | Huella de la clave pública y resultado de la comparación |
| Administración | Acceso con usuario no root y sudo autorizado | Equipo de origen, usuario y resultado |
| Contenido heredado | Paquetes comunes presentes y sin datos privados de prueba | Qué revisaste y qué encontraste |
| Reutilización | Un nuevo clon vuelve a cumplir las comprobaciones | Resultado de la repetición si hubo que corregir la base |

Una fila pendiente debe seguir marcada como pendiente. **Ver el icono de
plantilla o poder hacer ping no completa todas las pruebas.**

## Incidencias para practicar el diagnóstico {#incidencias-plantilla}

| Situación | Primera comprobación | Cómo cerrar la incidencia |
|---|---|---|
| Dos clones aparecen con nombres distintos pero la misma IP | Consola de cada clon y configuración de red interior | Asignar IP únicas y repetir el acceso sin conflicto |
| El panel muestra el nombre nuevo y Linux el antiguo | Comparar nombre del objeto con `hostnamectl --static` | Completar la personalización según la ruta y comprobarla dentro |
| No funciona SSH después de limpiar | Por consola: estado de SSH, claves de host, red y usuario | Corregir la causa y probar desde el anfitrión |
| El clon enlazado no está disponible | Tipo de invitado, plantilla de origen y almacenamiento | Elegir una opción soportada y justificarla |
| Una plantilla corregida deja clones antiguos sin corregir | Fecha y origen de cada clon | Mantenerlos con un procedimiento propio o recrearlos cuando proceda |

No retires la base para comprobar si un clon depende de ella. La dependencia
se estudia en la configuración y en el tipo de clon elegido.

## Entrega

En `docs/04-plantilla-linux.md`: sistema, versión, preparación, limpieza,
conversión y prueba de clon.

En `docs/05-vms-lxc.md`: ID, nombre, tipo, origen, recursos, IP, bridge,
función y pruebas de ambas máquinas. Incluye una captura de tu nodo con ellas.

Continúa con el [servicio ASO de la práctica](../proyecto/fase-7-servicio.md).
