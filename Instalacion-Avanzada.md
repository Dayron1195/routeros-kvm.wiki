<div align="center">
  <img src="https://cdn.simpleicons.org/linux/666666" width="80" alt="Linux Logo">
  <h1>⚙️ Instalación y Configuración Avanzada</h1>
  <p align="center">
    Optimiza tu despliegue de MikroTik CHR para entornos de producción. <br>
    Aprende a gestionar la persistencia de datos y el rendimiento del hipervisor.
  </p>
</div>

---

### 🗄️ Persistencia de Datos (Volúmenes)

<p align="center">
  Por defecto, Docker borra los datos cuando eliminas un contenedor. <br>
  Para evitarlo, <b>debes montar volúmenes externos</b> como se muestra a continuación:
</p>

```yaml
volumes:
  # Almacena el disco virtual (.qcow2) y la imagen descargada
  - ./data:/routeros 
  
  # Carpeta para scripts de auto-configuración y backups
  - ./config:/routeros/config
```
---
[!TIP] Si cambias el valor de ``` DISK_SIZE ``` después de haber creado el contenedor, el script de inicio detectará el cambio y redimensionará el disco automáticamente sin perder tus datos.

<div align="center"> <h2>🚀 Optimización de Rendimiento (KVM)</h2> <p>Sin KVM, el contenedor emula la CPU por software, lo que genera un uso del 100% de CPU en el Host.</p> </div>

1. Verificar soporte en el Host
Ejecuta este comando en tu servidor para confirmar que la aceleración está disponible:
```
ls -l /dev/kvm
```
---
2. Configuración en Docker
Asegúrate de incluir los privilegios y el dispositivo en tu configuración:
<html>
<body>
<!--StartFragment--><html><head></head><body>
Parámetro | Valor | Función
-- | -- | --
devices | /dev/kvm:/dev/kvm | Permite el acceso directo al hardware de virtualización.
cap_add | NET_ADMIN | Necesario para que QEMU gestione las interfaces de red.
cpu_model | host | (Interno) Pasa las instrucciones de tu CPU real al router.

</body></html><!--EndFragment-->
</body>
</html>
---
<div align="center"> <h2>🔄 Gestión de Versiones y Actualizaciones</h2> <p>Puedes cambiar la versión de RouterOS simplemente editando una variable.</p> </div>

Para actualizar o hacer un "downgrade" de tu router:

1 - Edita la variable ``` ROUTEROS_VERSION ``` en tu ``` docker-compose.yml ``` .

2 - Reinicia el contenedor: ``` docker-compose up -d ```

3 - El sistema descargará la nueva imagen  ``` .img.zip  ``` de los servidores de MikroTik y actualizará el arranque manteniendo tu configuración intacta.

<div align="center"> <h2>🛡️ Limitación de Recursos (Control de Logs)</h2> <p>Evita que los logs de Docker consuman todo el espacio en disco de tu servidor.</p> </div>

Añade siempre una política de logs en tu servicio de producción:
```yml
logging:
  driver: "json-file"
  options:
    max-size: "10m"   # Tamaño máximo por archivo
    max-file: "3"     # Mantener solo los últimos 3 archivos
```

<div align="center"> <h3>✅ Verificación Final</h3> <p> Una vez instalado, entra al router y ejecuta <code>/system resource print</code>.


Deberías ver que el modelo de CPU coincide con el de tu servidor físico. </p> </div>

<p align="center"> <a href="https://www.google.com/search?q=https://github.com/dayron95/mikrotik-docker/wiki/Red-y-Puertos">Siguiente: Configuración de Red ➡️</a> </p>
