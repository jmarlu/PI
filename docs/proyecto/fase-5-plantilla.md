# Fase 5. Plantilla Linux

[Guía de la práctica](practica.md) · **Al terminar:** plantilla reutilizable y prueba de clonado.

**Sesiones de clase:** 13–16. Consulta el [calendario](../clases/index.md).

Crea una base Linux ligera que puedas reutilizar para el servidor y el
cliente. Prepararla una vez te ahorra repetir la instalación y te permite
partir de una configuración conocida. Documenta las decisiones en
`docs/04-plantilla-linux.md` y consulta el
[taller de plantillas](../proxmox/plantillas.md) para el procedimiento.

Opciones válidas:

- VM Linux mínima. Puedes añadir cloud-init si utilizas una imagen preparada
  y quieres automatizar el primer arranque; es una ampliación.
- Contenedor LXC basado en plantilla Debian/Ubuntu.

Configuración mínima de la plantilla:

- Hostname base.
- Usuario administrativo no root.
- SSH instalado.
- Actualizaciones aplicadas.
- Zona horaria correcta.
- Paquetes útiles: `curl`, `vim` o `nano`, `sudo`, `rsync`, `acl`,
  `qemu-guest-agent` si es VM.
- Limpieza de datos específicos antes de convertir en plantilla.

## Qué guardar en tu repositorio

Para desarrollar esta fase puedes seguir el
[ejemplo de VM](../proxmox/plantillas.md#ejemplo-vm) o el
[ejemplo de LXC](../proxmox/plantillas.md#ejemplo-lxc). Utiliza solo la ruta
que hayas justificado. Los IDs, direcciones y recursos de esos ejemplos
se adaptan a tu diseño.

Organiza `docs/04-plantilla-linux.md` en cuatro partes:

1. **Origen y recursos:** distribución y versión, ISO o archivo CT, tipo de
   invitado, ID, nombre, CPU, RAM, disco y almacenamiento.
2. **Preparación:** usuario administrativo, paquetes, acceso y limpieza.
   Distingue lo que hereda el clon de lo que se personaliza.
3. **Conversión y clon de ensayo:** pasos, ID del clon, tipo de clon elegido
   y dependencia de la base, si existe.
4. **Pruebas y correcciones:** adapta la
   [tabla de aceptación](../proxmox/plantillas.md#registro-validacion), anota
   resultados reales y explica cualquier comprobación pendiente.

Es una ayuda para documentar las tareas de esta fase. El clon de ensayo
valida la base; `srv-aso` y `cli-linux` se despliegan en la fase 6.

- Nombre de la plantilla.
- Recursos asignados.
- Comandos o capturas de creación.
- Prueba de clonado correcto.

Arranca el clon y comprueba su nombre, red y acceso. Revisa que no conserve
la identidad ni las claves de host SSH de la base. Explica qué has limpiado
y qué personalizas al crear una máquina nueva.

---

[Anterior](fase-4-configuracion.md) · [Fase 6: Servidor y cliente](fase-6-despliegue.md)
