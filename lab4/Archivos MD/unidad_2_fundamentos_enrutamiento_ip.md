# Unidad 2. Fundamentos del enrutamiento IP

**Curso:** Fundamentos de enrutamiento IP y protocolo BGP  
**Duración estimada:** 20 minutos  
**Nivel:** Introductorio  
**Modalidad:** Exposición teórica con ejemplos y preguntas

## 1. Objetivos de aprendizaje

Al finalizar la unidad, el estudiante podrá:
1. Definir qué es el enrutamiento IP.
2. Distinguir la entrega local del envío entre subredes.
3. Explicar las funciones básicas de un router.
4. Interpretar una tabla de enrutamiento sencilla.
5. Aplicar la coincidencia de prefijo más largo.
6. Explicar el siguiente salto y la ruta predeterminada.
7. Relacionar las rutas con el posterior estudio de BGP.

## 2. ¿Qué es enrutar?

**Enrutar** es determinar hacia dónde enviar un paquete IP para acercarlo a su destino. Cuando un equipo quiere comunicarse con una dirección que no es directamente alcanzable por su red local, normalmente entrega el paquete a un router.

Un router recibe paquetes en una interfaz, examina la **dirección IP de destino**, consulta su tabla de enrutamiento y, si existe una ruta válida, reenvía el paquete por la interfaz apropiada hacia el siguiente salto o destino directamente conectado.

**Pregunta inicial:** ¿Por qué conocer la dirección IP de destino no basta para saber por qué cable o interfaz enviar un paquete?

## 3. Comunicación local y comunicación entre redes

Supongamos:
- PC-A: `192.168.10.20/24`
- PC-B: `192.168.10.30/24`
- PC-C: `192.168.20.40/24`
- Router R1: `192.168.10.1/24` en una interfaz y `192.168.20.1/24` en otra.

PC-A y PC-B están en `192.168.10.0/24`: normalmente pueden intercambiar paquetes mediante su red de enlace sin que un router los reenvíe entre subredes.

PC-A y PC-C están en subredes diferentes. PC-A envía el paquete a su gateway `192.168.10.1`. R1 lo reenvía hacia `192.168.20.0/24`. El paquete IP mantiene como destino `192.168.20.40`; el gateway es el **siguiente salto**, no el destino final.

En Ethernet, las direcciones MAC de la trama pueden cambiar en cada salto, aunque las direcciones IP de origen y destino normalmente se mantienen (si no interviene NAT).

## 4. Funciones básicas de un router

1. **Recibir:** acepta un paquete por una interfaz.
2. **Consultar:** busca en su tabla una ruta que coincida con la IP de destino.
3. **Seleccionar:** elige la ruta aplicable más específica.
4. **Reenviar:** transmite el paquete por la interfaz de salida y hacia el siguiente salto cuando corresponda.
5. **Descartar:** si no hay ruta aplicable, descarta el paquete; también puede enviar un error ICMP.

En IPv4, un router disminuye el campo **TTL** al reenviar. Si el TTL llega a cero, descarta el paquete, lo que ayuda a evitar bucles indefinidos.

## 5. La tabla de enrutamiento

Una tabla de enrutamiento contiene información sobre qué destinos son alcanzables y cómo llegar a ellos.

Ejemplo simplificado de R1:

| Destino | Siguiente salto | Interfaz |
|---|---|---|
| `192.168.10.0/24` | Directamente conectada | `eth0` |
| `192.168.20.0/24` | Directamente conectada | `eth1` |
| `0.0.0.0/0` | `203.0.113.1` | `eth2` |

*Supuesto:* `eth2` tiene conectividad IP con `203.0.113.1`. Las direcciones `203.0.113.0/24` se usan aquí solo como documentación.

**Prefijo de destino:** conjunto de direcciones cubierto por una ruta.  
**Siguiente salto (next hop):** router al que se entrega el paquete.  
**Interfaz de salida:** interfaz utilizada para enviarlo.  
**Ruta conectada:** ruta derivada de una red configurada y activa en una interfaz.  
**Ruta predeterminada:** `0.0.0.0/0`, coincidencia de último recurso.

En Ubuntu, `ip route` muestra las rutas IPv4 del espacio de red actual; `ip route get 192.168.20.40` permite consultar la decisión de ruta para un destino.

## 6. Coincidencia de prefijo más largo

Cuando varias rutas coinciden con una IP, se prefiere la que tenga **mayor longitud de prefijo**, es decir, la más específica.

Tabla de ejemplo:

| Ruta | Siguiente salto |
|---|---|
| `0.0.0.0/0` | R-A |
| `10.0.0.0/8` | R-B |
| `10.10.0.0/16` | R-C |
| `10.10.2.0/24` | R-D |

Para el destino `10.10.2.45`, coinciden las cuatro rutas, pero se selecciona `10.10.2.0/24` → R-D.

Para `10.10.7.5`, la mejor coincidencia es `10.10.0.0/16` → R-C.

Para `8.8.8.8`, solo coincide `0.0.0.0/0` → R-A.

**Importante:** esta regla se aplica a la búsqueda de rutas para el reenvío. Cuando existen varias rutas candidatas al *mismo prefijo*, intervienen otros criterios de selección, que veremos más adelante.

## 7. Ruta predeterminada

La ruta `0.0.0.0/0` coincide con cualquier destino IPv4. Se utiliza cuando no hay otra ruta más específica aplicable.

Ejemplo: una computadora conoce su red local `192.168.10.0/24` y una ruta por defecto vía `192.168.10.1`. Para enviar un paquete a `8.8.8.8`, usa el router `192.168.10.1`.

**No debe confundirse** ruta predeterminada con «Internet»: puede conducir a otro segmento de una red privada, a un firewall o a un router del proveedor.

## 8. Ejemplo integrado: dos subredes y un router

```text
PC-A                    Router R1                     PC-B
10.10.1.20/24      10.10.1.1 | 10.10.2.1         10.10.2.30/24
GW 10.10.1.1        eth0     | eth1              GW 10.10.2.1
        -----------[         R1         ]-----------
```

**Secuencia:**
1. PC-A desea enviar un paquete a `10.10.2.30`.
2. Comprueba que ese destino no pertenece a `10.10.1.0/24`.
3. Usa su ruta por defecto hacia `10.10.1.1`.
4. R1 consulta su tabla: `10.10.2.0/24` está directamente conectada por `eth1`.
5. R1 reenvía el paquete por `eth1` hacia PC-B.
6. PC-B responde usando su gateway `10.10.2.1` para llegar a `10.10.1.20`.

Para que funcione, deben existir rutas de ida y retorno, enlaces operativos y ausencia de filtros que bloqueen el tráfico.

## 9. Relación con protocolos de enrutamiento y BGP

En una red pequeña, un administrador puede configurar rutas manualmente. En redes extensas, los routers necesitan aprender y actualizar información sobre destinos remotos.

Los **protocolos de enrutamiento** intercambian información de alcanzabilidad y contribuyen a construir las rutas utilizadas por los routers. En la Unidad 3 veremos las diferencias entre rutas estáticas y dinámicas. Posteriormente estudiaremos cómo BGP anuncia prefijos y aplica políticas, principalmente entre sistemas autónomos.

**Idea clave:** el reenvío de paquetes usa una tabla de rutas; BGP ayuda a aprender y seleccionar información de rutas, pero no transporta cada paquete de usuario.

## 10. Preguntas de comprobación

1. ¿Qué significa enrutar un paquete IP?
2. ¿Qué campo del paquete examina el router para buscar una ruta?
3. ¿En qué se diferencia el destino final del siguiente salto?
4. ¿Qué representa el prefijo `0.0.0.0/0`?
5. ¿Qué ruta se usa para `10.10.2.45` si existen `/0`, `10.0.0.0/8`, `10.10.0.0/16` y `10.10.2.0/24`?
6. ¿Qué ocurre si un router no encuentra ninguna ruta aplicable?
7. ¿Por qué se necesita también una ruta de retorno?

## 11. Ejercicio de cierre

Un router tiene esta tabla:

| Destino | Siguiente salto |
|---|---|
| `192.168.0.0/16` | R-A |
| `192.168.50.0/24` | R-B |
| `172.16.0.0/12` | R-C |
| `0.0.0.0/0` | R-D |

Responde:
1. ¿Qué siguiente salto se elige para `192.168.50.90` y por qué?
2. ¿Qué siguiente salto se elige para `192.168.80.10`?
3. ¿Qué siguiente salto se elige para `172.20.5.8`?
4. ¿Qué siguiente salto se elige para `8.8.8.8`?
5. Si eliminamos la ruta predeterminada, ¿qué sucede con el destino `8.8.8.8`?

**Conclusión:** enrutar consiste en decidir cómo reenviar paquetes hacia redes de destino usando rutas y reglas de selección. En la siguiente unidad estudiaremos cómo se obtienen esas rutas.

## Referencias técnicas

- RFC 791 — Internet Protocol.
- RFC 1812 — Requirements for IP Version 4 Routers.
- RFC 4632 — Classless Inter-domain Routing (CIDR).
- `man ip-route` — documentación de Linux `iproute2`.
