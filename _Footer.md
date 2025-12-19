🤖 Automatización con Scripts .rsc (ZTP)
Este contenedor incluye un sistema de Auto-Configuración que permite ejecutar scripts de MikroTik (.rsc) en el primer arranque. Es la herramienta perfecta para tener un router listo para usar sin tener que entrar manualmente a configurar lo básico.

📂 Cómo funciona
Crea un archivo llamado autorun.rsc (el nombre debe ser exacto).

Colócalo en la carpeta que montaste como volumen en ./config (que corresponde a /routeros/config dentro del contenedor).

Al iniciar, el contenedor detectará el archivo y lo inyectará en el router mediante SSH interno.

Una vez ejecutado con éxito, el sistema creará un archivo oculto llamado .applied para evitar que el script se vuelva a ejecutar en cada reinicio.

🔐 Ejemplo: Script de Configuración Segura (Hardened)
Aquí tienes un ejemplo de un script autorun.rsc profesional que asegura el router, cambia la contraseña y limpia servicios innecesarios. Puedes copiarlo y adaptarlo a tus necesidades:

Snippet di codice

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