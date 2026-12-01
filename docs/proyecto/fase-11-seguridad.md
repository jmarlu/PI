# Fase 11. Pruebas de seguridad

[Guía de la práctica](practica.md) · **Al terminar:** puertos, permisos, riesgos y medidas documentados.

**Sesión de clase:** 32. Consulta el [calendario](../clases/index.md).

Revisa qué has dejado accesible y si los permisos coinciden con lo que
necesita el servicio. Realiza las pruebas solo dentro de tu laboratorio
autorizado y completa `docs/09-rendimiento-seguridad.md` con los resultados.

En la consola de **`srv-aso`**, revisa puertos, servicios fallidos y avisos.
Utiliza `sudo` cuando tu cuenta lo necesite para ver los procesos y registros:

```bash
sudo ss -tulpn
systemctl --failed
sudo journalctl -p warning -n 30
```

Desde **`cli-linux`**, prueba los puertos previstos en tu diseño. Para SSH y
Samba, por ejemplo, instala `nmap` si falta y consulta solo tu servidor:

```bash
sudo apt install nmap
nmap -sT -sV -p 22,445 IP_SRV_ASO
```

Adapta la lista si tu servicio utiliza otros puertos. Compara el resultado
con `ss` y explica las diferencias: que el servidor escuche en un puerto
no garantiza que el cliente pueda alcanzarlo por esa red.

Comprueba además:

- SSH sin acceso directo de root si procede.
- Usuarios y grupos del servicio.
- Permisos del directorio compartido.
- Firewall activo si lo has configurado.
- Actualizaciones aplicadas.
- Secretos fuera del repositorio.

## Revisa también las cuentas del panel de Proxmox

Vuelve a la tabla de accesos de la
[fase 4](fase-4-configuracion.md#3-revisa-quien-puede-administrar-el-nodo).
Comprueba qué cuentas siguen siendo necesarias y si conservan el rol y el
ámbito previstos. Si creaste la cuenta limitada, repite sus consultas
permitida y denegada, o indica que la eliminaste al terminar el ensayo.
Actualiza la documentación si has cambiado alguna asignación.

No confundas esos permisos con los del servicio: entrar en Proxmox no
autoriza a usar Samba ni a entrar por SSH en `srv-aso`. En el servicio,
prueba el acceso con una cuenta autorizada y el rechazo con otra que tenga
credenciales válidas, pero carezca del permiso necesario. Una contraseña
incorrecta no demuestra que los permisos estén bien configurados.

## Qué guardar en tu repositorio

- Puertos abiertos y justificación.
- Medidas aplicadas.
- Riesgos pendientes.
- Mejoras propuestas.

Relaciona cada puerto con un proceso y con una necesidad del servicio.
Si corriges un permiso o una configuración, repite la prueba afectada y
guarda el resultado. Cierra indicando qué riesgo sigue pendiente y por qué.

---

[Anterior](fase-10-rendimiento.md) · [Memoria, entrega y defensa](entrega.md)
