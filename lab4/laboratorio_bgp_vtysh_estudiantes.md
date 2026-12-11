# Laboratorio BGP: dos routers con FRRouting y `vtysh`

**Curso:** Fundamentos de enrutamiento IP y protocolo BGP  
**Plataforma:** Ubuntu sobre WSL2 · **Modalidad:** dos *network namespaces* y dos instancias FRRouting  
**Objetivo pedagógico:** después de preparar la infraestructura, **configurar interfaces, IP y BGP desde la CLI `vtysh`**, como en un router real.

## Topología

```text
  Namespace r1                                    Namespace r2
  R1 · AS 65001                                   R2 · AS 65002
  veth-r1 10.0.12.1/30  <------ veth ------>  veth-r2 10.0.12.2/30
  lo 192.0.2.1/32                               lo 198.51.100.1/32
                         eBGP · TCP/179
```

Los AS son privados; los bloques 192.0.2.0/24 y 198.51.100.0/24 son reservados para documentación. No anunciar estas redes a Internet.

---

# Parte I. Preparación de infraestructura (opcional si ya está instalada)

**Esta es la única sección que usa comandos de Linux para construir la infraestructura.** El sistema operativo debe crear namespaces, interfaces virtuales y procesos FRR; `vtysh` no puede crear namespaces ni pares `veth`.

### I.1. Comprobar herramientas

Desde PowerShell: `wsl --list --verbose` (Ubuntu debe ser WSL2).

Desde Ubuntu:

```bash
command -v ip
command -v vtysh
ls -l /usr/lib/frr/zebra /usr/lib/frr/bgpd
```

Solo si falta algún paquete:

```bash
sudo apt update
sudo apt install -y frr iproute2 iputils-ping
```

**Requisitos:** acceso `sudo`; FRR con soporte de `-N` (*pathspace*); las dos instancias deben tener sockets, archivos de configuración y procesos separados. El procedimiento debe probarse previamente en la versión de FRR del aula.

### I.2. Crear los dos routers virtuales

Ejecutar **una sola vez** en Ubuntu:

```bash
sudo ip netns add r1
sudo ip netns add r2
sudo ip link add veth-r1 type veth peer name veth-r2
sudo ip link set veth-r1 netns r1
sudo ip link set veth-r2 netns r2
sudo ip -n r1 link set lo up
sudo ip -n r2 link set lo up
```

**No asignar IP desde Linux:** eso se hará dentro de `vtysh` en la Parte II.

### I.3. Preparar archivos mínimos y arrancar FRR

```bash
sudo install -d /etc/frr/r1 /etc/frr/r2 /var/run/frr/r1 /var/run/frr/r2
sudo chown frr:frr /var/run/frr/r1 /var/run/frr/r2

sudo tee /etc/frr/r1/zebra.conf >/dev/null <<'EOF'
hostname R1
EOF
sudo tee /etc/frr/r1/bgpd.conf >/dev/null <<'EOF'
hostname R1
EOF
sudo tee /etc/frr/r2/zebra.conf >/dev/null <<'EOF'
hostname R2
EOF
sudo tee /etc/frr/r2/bgpd.conf >/dev/null <<'EOF'
hostname R2
EOF
sudo chown root:frr /etc/frr/r{1,2}/*.conf
sudo chmod 640 /etc/frr/r{1,2}/*.conf
```

Arrancar las cuatro instancias, cada una en su namespace y pathspace:

```bash
sudo ip netns exec r1 /usr/lib/frr/zebra -d -N r1 -f /etc/frr/r1/zebra.conf
sudo ip netns exec r2 /usr/lib/frr/zebra -d -N r2 -f /etc/frr/r2/zebra.conf
sudo ip netns exec r1 /usr/lib/frr/bgpd -d -N r1 -f /etc/frr/r1/bgpd.conf
sudo ip netns exec r2 /usr/lib/frr/bgpd -d -N r2 -f /etc/frr/r2/bgpd.conf
```

**Nota de compatibilidad:** según el empaquetado de FRR, pueden requerirse permisos, opciones de usuario/grupo o ajustes en los directorios de sockets. Verificar el soporte con `zebra --help` y `bgpd --help`. Si falla el arranque, revisar logs y archivos PID antes de repetirlo; no iniciar demonios duplicados.

### I.4. Entrar a la consola de cada router

Abrir **dos terminales Ubuntu**. En la primera:

```bash
sudo ip netns exec r1 vtysh -N r1
```

En la segunda:

```bash
sudo ip netns exec r2 vtysh -N r2
```

Los comandos siguientes se escriben **dentro de `vtysh`**. El indicador (`R1#`, `R2#`) ayuda a identificar en qué router estamos; no forma parte del comando.

---

# Parte II. Configuración íntegramente desde `vtysh`

## II.1. Configurar interfaces y direcciones IP

**Consola R1:**

```text
configure terminal
hostname R1
interface veth-r1
 ip address 10.0.12.1/30
 no shutdown
exit
interface lo
 ip address 192.0.2.1/32
exit
end
show interface brief
show ip route
```

**Consola R2:**

```text
configure terminal
hostname R2
interface veth-r2
 ip address 10.0.12.2/30
 no shutdown
exit
interface lo
 ip address 198.51.100.1/32
exit
end
show interface brief
show ip route
```

> En FRR, la disponibilidad de `show interface brief` y la aceptación de `no shutdown` dependen de la versión. Si el comando de resumen no está disponible, usar `show interface`. El kernel puede requerir que la interfaz se active antes de que `zebra` pueda aplicar las direcciones; comprobarlo en la prueba piloto. El objetivo sigue siendo que **el alumno configure las IP desde `vtysh`**.

**Verificación desde R1:**

```text
ping 10.0.12.2
```

**Verificación desde R2:**

```text
ping 10.0.12.1
```

El comando `ping` de `vtysh` puede no estar habilitado en todas las compilaciones; en ese caso se hará la comprobación excepcional desde el namespace Linux, sin cambiar la configuración del router.

## II.2. Configurar eBGP

**Consola R1:**

```text
configure terminal
router bgp 65001
 bgp router-id 1.1.1.1
 no bgp ebgp-requires-policy
 neighbor 10.0.12.2 remote-as 65002
 address-family ipv4 unicast
  network 192.0.2.1/32
 exit-address-family
exit
end
show bgp summary
```

**Consola R2:**

```text
configure terminal
router bgp 65002
 bgp router-id 2.2.2.2
 no bgp ebgp-requires-policy
 neighbor 10.0.12.1 remote-as 65001
 address-family ipv4 unicast
  network 198.51.100.1/32
 exit-address-family
exit
end
show bgp summary
```

`no bgp ebgp-requires-policy` simplifica un laboratorio aislado; **no copiar esta excepción a producción**. En instalaciones donde se requiera activación explícita de vecinos para IPv4 unicast, añadir `neighbor <IP> activate` dentro de `address-family ipv4 unicast`.

**Comprobar en ambas consolas:**

```text
show bgp summary
show bgp ipv4 unicast
show ip route
```

Esperado: sesión `Established` y una ruta BGP remota en cada router. Si no hay rutas, revisar primero las IP locales y el `network` exacto. El comando `network` normalmente requiere que el prefijo exista en la tabla de rutas del router (*import-check*).

---

# Parte III. Diez ejercicios desde la CLI del router

**Regla:** permanecer dentro de `vtysh` de R1 y R2 para configurar y consultar. No utilizar `ip addr`, `ip route` ni scripts Linux durante estos ejercicios.

### Ejercicio 1 — Direccionamiento y máscara
Desde cada router ejecutar `show interface` y `show ip route`. Identificar red, máscara, hosts utilizables y broadcast del enlace `10.0.12.0/30`. ¿Por qué las dos IP pertenecen a la misma subred?

### Ejercicio 2 — Rutas conectadas
En ambos routers ejecutar `show ip route`. Identificar rutas conectadas y explicar por qué el enlace funciona antes de aprender rutas BGP.

### Ejercicio 3 — Vecindad eBGP
En R1 y R2 ejecutar `show bgp summary` y `show bgp neighbors`. Anotar ASN local, ASN remoto, dirección del vecino y estado. ¿Qué significa `Established`?

### Ejercicio 4 — Anuncios y rutas recibidas
Ejecutar `show bgp ipv4 unicast` en ambos routers. Identificar el prefijo originado localmente y el aprendido del vecino. ¿Qué diferencia hay entre sesión establecida y prefijo recibido?

### Ejercicio 5 — AS_PATH y NEXT_HOP
En R2 ejecutar `show bgp ipv4 unicast 192.0.2.1/32`. En R1 ejecutar `show bgp ipv4 unicast 198.51.100.1/32`. Registrar `AS_PATH` y `NEXT_HOP`. ¿Qué representa cada atributo?

### Ejercicio 6 — BGP frente a tabla de reenvío
En R2 ejecutar `show bgp ipv4 unicast`, `show ip route` y `ping 192.0.2.1`. ¿La ruta BGP está instalada? ¿Por qué una ruta recibida podría no estar en la tabla de enrutamiento?

### Ejercicio 7 — Retirar y restaurar anuncio
En R1:

```text
configure terminal
router bgp 65001
 address-family ipv4 unicast
  no network 192.0.2.1/32
 exit-address-family
end
```

En R2 comprobar `show bgp ipv4 unicast` y `show bgp summary`. ¿Se retira el prefijo sin perder la sesión? Restaurar en R1:

```text
configure terminal
router bgp 65001
 address-family ipv4 unicast
  network 192.0.2.1/32
 exit-address-family
end
```

### Ejercicio 8 — Agregar otro prefijo desde el router
En R1, configurar una segunda dirección en `lo` y anunciarla:

```text
configure terminal
interface lo
 ip address 192.0.2.2/32
exit
router bgp 65001
 address-family ipv4 unicast
  network 192.0.2.2/32
 exit-address-family
end
```

En R2 ejecutar `show bgp ipv4 unicast`. ¿Cuántos prefijos de R1 aparecen? ¿Por qué debe existir la ruta exacta antes del anuncio?

### Ejercicio 9 — Filtro de entrada
En R2, permitir únicamente el primer prefijo de R1:

```text
configure terminal
ip prefix-list SOLO-R1 seq 5 permit 192.0.2.1/32
ip prefix-list SOLO-R1 seq 10 deny 0.0.0.0/0 le 32
router bgp 65002
 address-family ipv4 unicast
  neighbor 10.0.12.1 prefix-list SOLO-R1 in
 exit-address-family
end
clear bgp 10.0.12.1 soft in
show ip prefix-list
show bgp ipv4 unicast
show bgp summary
```

¿Qué prefijo permanece? ¿La sesión sigue establecida?

**Restaurar en R2:**

```text
configure terminal
router bgp 65002
 address-family ipv4 unicast
  no neighbor 10.0.12.1 prefix-list SOLO-R1 in
 exit-address-family
end
clear bgp 10.0.12.1 soft in
```

### Ejercicio 10 — Diagnóstico desde la CLI
En R2, **simular un error de vecino** sin tocar Linux:

```text
configure terminal
router bgp 65002
 no neighbor 10.0.12.1 remote-as 65001
end
show bgp summary
```

¿Qué ocurre con la sesión y las rutas? Explicar la diferencia entre una falla de configuración BGP y una falla de conectividad IP.

**Restaurar en R2:**

```text
configure terminal
router bgp 65002
 neighbor 10.0.12.1 remote-as 65001
 address-family ipv4 unicast
  neighbor 10.0.12.1 activate
 exit-address-family
end
show bgp summary
```

Si la configuración de vecino fue eliminada por completo, verificar que la familia IPv4 y las políticas esperadas sigan vigentes. Esperar la reconexión.

---

## Entrega

Informe breve con topología, tabla de direccionamiento, evidencias de los **diez ejercicios** y respuestas razonadas. Explicar la cadena:

**Conectividad IP → sesión BGP → anuncio → aceptación → selección → instalación.**

## Advertencias y validación

- Los comandos son una **guía propuesta**, no una ejecución comprobada en tu instalación WSL2.
- Validar previamente `-N`, rutas de sockets, permisos, comandos `interface`, activación de enlaces, `ping` y comportamiento de filtros según la versión de FRR.
- Para guardar configuración desde `vtysh` puede usarse `write memory`, **solo tras comprobar** que los archivos de configuración del pathspace corresponden a cada router.
- Para limpiar el entorno, primero detener **únicamente** los procesos de los pathspaces `r1` y `r2`; después borrar los namespaces con Linux. No ejecutar `pkill bgpd` global.
