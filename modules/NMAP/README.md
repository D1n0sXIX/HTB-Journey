# Write-Up: Módulo Nmap - HTB Academy

**Autor:** Alex  
**Fecha inicio:** Febrero 2026  
**Plataforma:** HackTheBox Academy  

---

## Configuración Inicial

### Conexión VPN a HTB

Para conectar con los laboratorios de HackTheBox, usamos OpenVPN con el archivo `.ovpn` descargado:

```bash
sudo openvpn academy-regular.ovpn
```

**Indicadores de conexión exitosa:**
- Mensaje: `Initialization Sequence Completed`
- Interfaz `tun0` creada con IP asignada (rango `10.10.x.x` o `10.129.x.x`)
- Los errores de IPv6 (`Network is unreachable`) son normales, HTB usa IPv4

**Verificar conexión:**
```bash
ip a show tun0
```

> **Nota:** Dejar la terminal con OpenVPN abierta mientras se trabaja. Cerrarla desconecta la VPN.

---

## Ejercicio 1: Escaneo de Todos los Puertos TCP

### Problema
El flag `-F` solo escanea 100 puertos, y el escaneo por defecto solo 1000. Para encontrar TODOS los puertos abiertos necesitamos `-p-`.

### Solución

```bash
nmap -p- --min-rate 3000 -T3 10.129.1.10
```

**Parámetros:**
- `-p-` → Escanea todos los puertos (1-65535)
- `--min-rate 3000` → Mínimo 3000 paquetes/segundo (acelera el escaneo)
- `-T3` → Timing moderado (T4 estaba siendo bloqueado por el firewall)

**Lección aprendida:** T4 puede ser demasiado agresivo y algunos IDS/firewalls lo detectan y dropean paquetes. T3 es más lento pero más fiable.

---

## Ejercicio 2: Identificar el Hostname

### Problema
Necesitaba encontrar el hostname del target, no el sistema operativo.

### Solución

```bash
nmap -F -sV 10.129.1.10
```

**Resultado:**
```
Service Info: Host: NIX-NMAP-DEFAULT; OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

**Clave:** La línea `Service Info:` muestra campos separados:
- `Host:` → **Hostname** (lo que buscábamos)
- `OS:` → Sistema operativo

El hostname era `NIX-NMAP-DEFAULT`, no "Ubuntu" (que es el OS).

---

## Ejercicio 3: Generar Reporte HTML

### Problema
Generar un informe HTML del escaneo completo de puertos.

### Solución

```bash
nmap -p- --min-rate 3000 -T3 -oX reporte.xml 10.129.1.10
xsltproc reporte.xml -o reporte.html
```

**Alternativa con --webxml:**
```bash
nmap -p- --min-rate 3000 -T3 -oX reporte.xml --webxml 10.129.1.10
firefox reporte.xml
```

Con `--webxml` el XML se puede abrir directamente en el navegador y se renderiza como HTML.

---

## Ejercicio 4: Bypass de Firewall con Source Port

### Contexto
Algunos firewalls permiten tráfico desde puertos específicos (como DNS puerto 53) asumiendo que es tráfico legítimo.

### Solución

Usar `ncat` con `--source-port` para conectar desde el puerto 53:

```bash
sudo ncat -nv --source-port 53 10.129.2.252 50000
```

**Resultado:**
```
Ncat: Connected to 10.129.2.252:50000
220 HTB{kjnsdf2n982n1827eh76238s98di1w6}
```

**Lección aprendida:** El firewall permitía conexiones entrantes desde el puerto 53 (DNS), lo que nos permitió bypassear las restricciones y obtener la flag.

---

## Conceptos Clave Aprendidos

### Fingerprinting por TTL

El valor TTL en respuestas ICMP indica el sistema operativo:

| Sistema Operativo | TTL por defecto |
|-------------------|-----------------|
| Windows           | 128             |
| Linux/Unix        | 64              |
| Cisco/Routers     | 255             |
| Solaris/AIX       | 254             |

### Flag -Pn

Desactiva el "host discovery" (ping previo). Útil cuando:
- El firewall bloquea ICMP
- El host no responde a pings pero está activo
- Aparece "Host seems down" pero sabes que está online

---

## Progreso del Módulo

- [x] Conexión VPN configurada
- [x] Escaneo completo de puertos TCP
- [x] Identificación de hostname
- [x] Generación de reportes HTML
- [x] Bypass de firewall con source port
- [ ] (Continuar con próximos ejercicios...)

---

*Última actualización: 17 Febrero 2026*
