# Unidad 2 — Solucionario del docente

**Curso:** Fundamentos de enrutamiento IP y protocolo BGP  
**Uso:** Respuestas razonadas y observaciones didácticas. Mantener separado del material de estudiantes.

## Pregunta inicial (sección 2)

**¿Por qué conocer la IP de destino no basta para saber por qué cable o interfaz enviar un paquete?**

Porque una dirección IP identifica el destino lógico, pero no describe por sí misma la topología ni el siguiente salto. El router necesita consultar rutas para determinar qué interfaz usar y, si corresponde, a qué router vecino entregar el paquete.

## Sección 10 — Preguntas de comprobación

### 1. ¿Qué significa enrutar un paquete IP?
Determinar, mediante la información de enrutamiento, por qué interfaz y hacia qué siguiente salto debe enviarse para acercarlo al destino. En un router, esta decisión forma parte del reenvío de paquetes.

### 2. ¿Qué campo del paquete examina el router para buscar una ruta?
La **dirección IP de destino**. Busca una coincidencia con los prefijos de su tabla de reenvío. Otros campos pueden intervenir en funciones adicionales, como el filtrado o el enrutamiento basado en políticas.

### 3. ¿En qué se diferencia el destino final del siguiente salto?
El destino final es la dirección IP del equipo al que se dirige el paquete; el siguiente salto es el vecino al que se entrega el paquete en la etapa actual. Por ejemplo, para llegar a `8.8.8.8`, el primer siguiente salto puede ser `192.168.10.1`. El destino IP sigue siendo `8.8.8.8`, salvo modificaciones como NAT.

### 4. ¿Qué representa el prefijo `0.0.0.0/0`?
La **ruta predeterminada IPv4**. Tiene cero bits de prefijo y coincide con cualquier dirección IPv4; se usa si no hay una ruta más específica aplicable.

### 5. ¿Qué ruta se usa para `10.10.2.45` si existen `/0`, `10.0.0.0/8`, `10.10.0.0/16` y `10.10.2.0/24`?
`10.10.2.0/24`, porque las cuatro rutas coinciden, pero `/24` es el prefijo más largo y específico.

### 6. ¿Qué ocurre si un router no encuentra ninguna ruta aplicable?
Descarta el paquete; puede enviar un mensaje ICMP de destino inalcanzable. Si existe una ruta predeterminada, sí hay una coincidencia aplicable, por lo que el router puede reenviar mediante ella.

### 7. ¿Por qué se necesita también una ruta de retorno?
Porque la comunicación bidireccional requiere que la respuesta encuentre un camino hacia el origen. Tener ruta de ida no garantiza que el destino pueda responder. Los caminos de ida y vuelta no tienen que ser iguales.

## Sección 11 — Ejercicio de cierre

Tabla de partida:

| Destino | Siguiente salto |
|---|---|
| `192.168.0.0/16` | R-A |
| `192.168.50.0/24` | R-B |
| `172.16.0.0/12` | R-C |
| `0.0.0.0/0` | R-D |

### 1. Destino `192.168.50.90`
**Respuesta: R-B.** Coinciden `/16`, `/24` y `/0`; gana `192.168.50.0/24` por ser la más específica.

### 2. Destino `192.168.80.10`
**Respuesta: R-A.** Coincide `192.168.0.0/16` y la predeterminada; gana `/16`.

### 3. Destino `172.20.5.8`
**Respuesta: R-C.** `172.16.0.0/12` cubre desde `172.16.0.0` hasta `172.31.255.255`, incluido `172.20.5.8`.

### 4. Destino `8.8.8.8`
**Respuesta: R-D.** Ninguna de las rutas específicas coincide; se usa `0.0.0.0/0`.

### 5. Si se elimina la ruta predeterminada, ¿qué sucede con `8.8.8.8`?
**Respuesta:** No coincide con ninguna ruta restante. En el supuesto del ejercicio, el router descarta el paquete y puede emitir un error ICMP de destino inalcanzable.

## Observaciones didácticas

- **Enrutamiento vs. reenvío:** el enrutamiento permite determinar rutas; el reenvío aplica una decisión para cada paquete.
- **Ruta más específica:** la coincidencia de prefijo más largo no equivale a elegir la ruta de menor costo entre varias rutas hacia el mismo prefijo.
- **Siguiente salto:** no confundirlo con el destino final del paquete.
- **Ruta por defecto:** no equivale necesariamente a una salida a Internet.
- **Ida y vuelta:** una respuesta puede utilizar una ruta diferente a la del paquete original.
- **BGP:** intercambia información de alcanzabilidad; los paquetes de usuario no se encapsulan «dentro de BGP».
- **Linux:** `ip route` muestra rutas y `ip route get DIRECCION` permite consultar una decisión; en laboratorios con namespaces, cada namespace tiene su propio contexto de red.

## Pregunta puente a la Unidad 3

**Si una red cambia y deja de ser alcanzable, ¿cómo se enteran los demás routers?**

**Respuesta orientativa:** con rutas estáticas se necesita intervención administrativa o mecanismos complementarios de seguimiento; los protocolos dinámicos pueden intercambiar actualizaciones y adaptar la información de rutas según sus reglas y temporizadores. Esto introduce la Unidad 3: métodos y protocolos de enrutamiento.
