<div align="center">
  <img src="https://cdn.simpleicons.org/qemu/666666" width="80" alt="QEMU Logo">
  <h1>🌐 Red y Puertos</h1>
  <p align="center">
    Entiende cómo fluye el tráfico desde internet hasta tu instancia de MikroTik. <br>
    Configuración de reenvío de puertos y optimización de interfaces.
  </p>
</div>

---

### 📥 Arquitectura de Red (Modo SLIRP)



Por defecto, el contenedor utiliza el modo de red **User-mode (SLIRP)**. Esto crea un NAT interno que aísla el router del host para mayor seguridad.

<div align="center">

| Parámetro | Valor Interno |
| :--- | :--- |
| **IP de ether1** | `10.0.2.15` (vía DHCP) |
| **Puerta de enlace** | `10.0.2.2` |
| **DNS Server** | `10.0.2.3` |

</div>

---

<div align="center">
  <h2>🔌 Mapeo de Servicios Estándar</h2>
  <p>Debido a que el Host (Linux) suele usar los puertos 22 y 80, hemos definido estos mapeos por defecto:</p>
</div>

| Servicio | Puerto Host | Puerto RouterOS | Variable de Entorno |
| :--- | :---: | :---: | :--- |
| **SSH** | `2222` | `22` | (Mapeo Fijo) |
| **Winbox** | `8291` | `8291` | (Mapeo Fijo) |
| **WebFig (HTTP)** | `80` | `8080` | (Mapeo Fijo) |
| **WireGuard** | `13231` | `13231` | `PORT_WIREGUARD` |

---

<div align="center">
  <h2>➕ Añadir Puertos Personalizados (EXTRA_PORTS)</h2>
  <p>Si necesitas abrir un puerto que no está en la lista anterior, usa la variable <code>EXTRA_PORTS</code>.</p>
</div>

<div style="background-color: #f6f8fa; padding: 15px; border-left: 5px solid #2496ed; border-radius: 6px;">
  <strong>💡 Ejemplo para OpenVPN (TCP 1194):</strong><br>
  En tu <code>docker-compose.yml</code> debes declararlo en dos sitios:
  <ol>
    <li><code>EXTRA_PORTS: "1194:1194:tcp"</code> (Para que QEMU lo deje pasar).</li>
    <li><code>ports: - "1194:1194"</code> (Para que Docker lo exponga).</li>
  </ol>
</div>

```yaml
environment:
  - EXTRA_PORTS=1194:1194:tcp,500:500:udp
ports:
  - "1194:1194"
  - "500:500/udp"
```

<div align="center"> <h2>🚨 Notas Importantes de Conectividad</h2> </div>

No cambies la IP de ether1: El sistema de reenvío de puertos de QEMU depende de que ether1 mantenga la IP 10.0.2.15. Si necesitas configurar IPs estáticas, hazlo en otras interfaces virtuales o usa una red tipo Bridge (avanzado).

Firewall de RouterOS: Asegúrate de que el firewall interno de MikroTik permita el tráfico en los puertos que abras. Por defecto, en la versión CHR, la cadena input suele estar abierta para el usuario admin.

MTU: En redes virtualizadas, un MTU de 1450 en ether1 evita fragmentación y problemas de carga lenta en páginas web.

<p align="center"> <a href="Home">⬅️ Volver al Índice</a> | <a href="Scripts-RSC">Siguiente: Automatización ➡️</a> </p>