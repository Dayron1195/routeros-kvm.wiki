<div align="center">
  <img src="https://cdn.simpleicons.org/mikrotik/666666" width="80" alt="MikroTik Logo">
  <h1>🤖 Automatización con Scripts .rsc (ZTP)</h1>
  <p align="center">
    Este contenedor incluye un sistema de <b>Auto-Configuración</b> que permite ejecutar scripts de MikroTik (<code>.rsc</code>) en el primer arranque. <br>
    Es la herramienta perfecta para tener un router listo para usar sin intervención manual.
  </p>
</div>

---

### 📂 Cómo funciona



Para utilizar el sistema de aprovisionamiento automático, sigue estos pasos:

1.  **Crear el archivo:** Crea un archivo llamado `autorun.rsc` (el nombre debe ser exacto).
2.  **Ubicación:** Colócalo en la carpeta que montaste como volumen en `./config` (mapeada a `/routeros/config` en el contenedor).
3.  **Inyección:** Al iniciar, el contenedor detectará el archivo y lo inyectará en el router mediante un túnel SSH interno.
4.  **Persistencia:** Una vez ejecutado con éxito, el sistema creará un archivo oculto `.applied`. Esto evita que el script se ejecute de nuevo en cada reinicio.

---

<div align="center">
  <h2>🔐 Ejemplo: Script de Configuración Segura (Hardened)</h2>
  <p>Copia este contenido en tu archivo <code>autorun.rsc</code> para asegurar tu instancia desde el segundo cero.</p>
</div>

```rsc
# --- Cambiar la contraseña del admin ---
/user set admin password="TuPasswordSegura123"

# --- Configuración de Identidad ---
/system identity set name="MikroTik-Docker-PRO"

# --- Deshabilitar servicios inseguros ---
/ip service disable telnet,ftp,www,api

# --- Configuración de Firewall Básica ---
/ip firewall filter
add action=accept chain=input comment="Aceptar conexiones establecidas y relacionadas" connection-state=established,related
add action=drop chain=input comment="Descartar paquetes invalidos" connection-state=invalid
add action=accept chain=input comment="Permitir ICMP (Ping)" protocol=icmp
add action=drop chain=input comment="Bloquear todo lo que no venga de la LAN" in-interface-list=!LAN

# --- Habilitar servidor DNS ---
/ip dns set allow-remote-requests=yes servers=8.8.8.8,1.1.1.1

```
<div align="center"> <h2>🛠️ Depuración y Solución de Problemas</h2> <p>¿El script no se ejecuta? Revisa estos puntos clave antes de buscar soporte.</p> </div>

<table width="100%"> <thead> <tr style="background-color: #f6f8fa;"> <th align="left" width="30%">Punto de Control</th> <th align="left">Acción Sugerida</th> </tr> </thead> <tbody> <tr> <td><b>Permisos</b></td> <td>Asegúrate de que el archivo <code>autorun.rsc</code> tenga permisos de lectura (ej. <code>chmod 644</code>).</td> </tr> <tr> <td><b>Sintaxis</b></td> <td>Si hay un error en una línea, MikroTik detiene la ejecución. Prueba los comandos en la CLI antes.</td> </tr> <tr> <td><b>Forzar ejecución</b></td> <td>Borra el archivo <code>.applied</code> en tu carpeta <code>./config</code> para forzar el re-arranque del script.</td> </tr> </tbody> </table>

Revisar logs en tiempo real:
```
docker logs -f mikrotik
```
<div align="center"> <h3>💡 Consejo Pro: Scripts Persistentes</h3> <p> Puedes usar el <b>Scheduler</b> de MikroTik para programar tareas que guarden copias de seguridad directamente en <code>/routeros/config</code>.

Al estar vinculado a tu host, ¡tus backups aparecerán automáticamente en tu servidor Linux! </p> </div>

<p align="center"> <a href="Home">⬅️ Volver al Índice de la Wiki</a> </p>