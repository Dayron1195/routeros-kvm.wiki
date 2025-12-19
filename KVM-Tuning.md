<div align="center">
  <img src="https://cdn.simpleicons.org/intel/666666" width="80" alt="CPU Logo">
  <h1>⚡ KVM Tuning & Rendimiento Extremo</h1>
  <p align="center">
    Lleva tu MikroTik CHR al límite. <br>
    Configuraciones avanzadas para reducir latencia y optimizar el uso de hilos de CPU.
  </p>
</div>

---

### 🚀 El corazón del rendimiento: `/dev/kvm`

<p align="center">
  Sin aceleración de hardware, QEMU debe emular cada instrucción de red por software. <br>
  <b>Esto aumenta el ping y el uso de CPU un 500%.</b>
</p>



#### Verificación de estado
Asegúrate de que el módulo KVM esté cargado en tu kernel:
```bash
lsmod | grep kvm
```

Si no ves resultados, intenta cargarlo manualmente: ``` sudo modprobe kvm_intel ``` (Intel) o ``` sudo modprobe kvm_amd ``` (AMD).

<div align="center"> <h2>🧵 Optimización de CPU (CPU Pinning)</h2> <p>Por defecto, Docker deja que el SO decida en qué núcleo corre el router. En producción, esto causa "jitter".</p> </div>

Para un rendimiento estable en VPNs pesadas (como WireGuard o IPsec), fija el contenedor a núcleos específicos en tu docker-compose.yml:
```yaml
services:
  routeros:
    # ... otras configuraciones
    cpuset: "0,1"  # El router solo usará los núcleos 0 y 1 del procesador
    environment:
      - ROUTEROS_CPU=2 # Asegúrate de que coincida con el cpuset
```
<div align="center"> <h2>📡 Optimización de Red (MTU y Colas)</h2> <p>Al estar virtualizado, el tamaño de los paquetes es crítico para evitar la fragmentación.</p> </div>

<table width="100%"> <tr style="background-color: #24292e; color: white;"> <th align="left">Ajuste</th> <th align="left">Comando en MikroTik</th> </tr> <tr> <td><b>MTU Optimizado</b></td> <td><code>/interface ethernet set [ find name=ether1 ] mtu=1450</code></td> </tr> <tr> <td><b>Queue Type</b></td> <td><code>/queue interface set ether1 queue=ethernet-default</code></td> </tr> </table>

[!IMPORTANT] Reducir el MTU a 1450 en la interfaz ether1 suele solucionar problemas de túneles VPN que se desconectan o páginas web que no cargan completamente detrás del contenedor.
<div align="center"> <h2>🧠 Gestión de Memoria (Hugepages)</h2> <p>Si tu host tiene mucha RAM, puedes habilitar "Hugepages" para reducir el overhead de la tabla de páginas.</p> </div>

Reserva memoria en el host: sudo sysctl -w vm.nr_hugepages=256

El contenedor detectará automáticamente el rendimiento mejorado al acceder a los bloques de memoria asignados.

<div align="center"> <h3>🏆 Checklist de Producción</h3> <ul style="display: inline-block; text-align: left;"> <li>✅ Dispositivo <code>/dev/kvm</code> mapeado correctamente.</li> <li>✅ <code>cap_add: NET_ADMIN</code> habilitado.</li> <li>✅ Versión de RouterOS actualizada a la rama <b>Stable</b>.</li> <li>✅ CPU Cores asignados según el tráfico esperado.</li> </ul> </div>

<p align="center"> <a href="https://www.google.com/search?q=https://github.com/dayron95/mikrotik-docker/wiki">🏠 Volver al Índice Principal</a> </p>