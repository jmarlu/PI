# Cómo usar los materiales durante el proyecto

No hace falta leer toda la web antes de empezar ni convertir cada ejemplo
en una entrega. Abre la fase en la que estás trabajando y utiliza la teoría
y los procedimientos para resolver esa parte del proyecto.

## Qué abrir en cada momento

| Necesitas | Dónde buscar | Cómo utilizarlo |
|---|---|---|
| Saber qué toca hoy | [Calendario de sesiones](../clases/index.md) | Localiza la sesión y la fase; una fase puede ocupar varias clases |
| Saber qué debes hacer y guardar | [Práctica por fases](../proyecto/practica.md#recorrido-por-fases) | Sigue el enunciado de tu fase y completa el documento que indica |
| Entender una decisión | [Teoría de Proxmox](../proxmox/conceptos.md#recorrido-de-teoria) | Lee el apartado relacionado con tu duda y vuelve a tu montaje |
| Montar y revisar la red | [VirtualBox local](../proxmox/virtualbox.md#red-local) | Usa el esquema común y adapta los nombres de las interfaces después de comprobar sus MAC |
| Ajustar recursos a tu equipo | [Memoria y dimensionamiento](../proxmox/recursos.md) | Haz los dos presupuestos: ordenador anfitrión y, dentro de la VM, nodo e invitados |
| Preparar una plantilla | [Taller de plantillas](../proxmox/plantillas.md) | Elige VM o LXC según el diseño aprobado y comprueba el clon |
| Copiar y recuperar | [Taller de copias](../proxmox/copias-restauracion.md) | Copia ambos invitados y el servicio; recupera un fichero y compruébalo desde el cliente |
| Entender una orden | [Comandos explicados](../proyecto/comandos.md) | Identifica dónde se ejecuta, qué cambia y qué resultado debes comprobar |
| Aprender Ansible | [Laboratorio guiado](../ansible/laboratorio.md) | Ensaya primero con archivos locales; después aplica lo aprendido a `srv-aso` |
| Obtener la estructura o un ejemplo | [Descargas](descargas.md) | Lee para qué sirve cada archivo antes de integrarlo en tu repositorio |
| Preparar la entrega | [Memoria y revisión final](../proyecto/entrega.md) | Revisa tus documentos y pruebas; mantén la memoria al día durante el curso |

## Teoría, ejemplos y ampliaciones

La **fase** indica el trabajo que se revisa. La **teoría** te ayuda a explicar
por qué lo haces así. El **ejemplo** muestra un caso posible: sus cifras,
identificadores y capturas no describen tu equipo hasta que lo hayas comprobado.

Las ampliaciones, como cloud-init, los roles de Ansible o un firewall adicional,
se trabajan cuando el montaje y el tiempo lo permiten y se acuerdan con el
profesor. No sustituyen a las comprobaciones básicas de la fase.

Si un curso o un vídeo externo usa otra versión o una red diferente, consulta
las [notas de las fuentes](fuentes.md#curso-cep-de-apoyo-por-sesiones). Para el
montaje de clase, la referencia es la guía local de VirtualBox.

## Un ejemplo al llegar a la fase 4

1. Abre [Configuración base del nodo](../proyecto/fase-4-configuracion.md) y
   localiza sus cuatro revisiones: almacenamiento, red, accesos y recursos.
2. Si dudas entre `local` y `local-lvm`, consulta
   [almacenamiento](../proxmox/almacenamiento-teoria.md). Si el problema es la
   ruta por defecto, vuelve a la guía de red.
3. Haz la comprobación en tu nodo y escribe qué has observado en
   `docs/03-instalacion-proxmox.md`.
4. Añade la captura o salida que lo demuestra y explica qué falta por hacer.
   Después actualiza la bitácora y las decisiones de la memoria.

Una explicación breve con un resultado propio ayuda más que muchas capturas
sin contexto. Si cambias de ordenador, de red o de recursos, actualiza también
la ficha, el inventario y el diseño que utilizas para explicar el montaje.
