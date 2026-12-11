# Unidad 6 — Operación básica de BGP

**Curso:** Fundamentos de enrutamiento IP y protocolo BGP  
**Duración teórica:** 20 minutos  
**Nivel:** Introductorio  
**Práctica posterior:** Dos routers FRRouting en Ubuntu sobre WSL2, separados mediante network namespaces.

## Objetivos

Al finalizar, el estudiante podrá explicar cómo se originan, anuncian, reciben y retiran prefijos BGP; interpretar los atributos `AS_PATH` y `NEXT_HOP`; distinguir rutas recibidas, seleccionadas e instaladas; y comprender el propósito de los filtros y las políticas.

## 1. Topología de referencia (2 minutos)

```text
         AS 65001                              AS 65002
   +-------------------+                 +-------------------+
   | R1                |                 | R2                |
   | 10.0.12.1/30      +------ veth ------+ 10.0.12.2/30      |
   | Lo: 192.0.2.1/32  |                 | Lo: 198.51.100.1/32|
   +-------------------+                 +-------------------+
        anuncia                              anuncia
      192.0.2.1/32                         198.51.100.1/32
```

Los ASN 65001 y 65002 son privados. Los prefijos de ejemplo pertenecen a rangos reservados para documentación, adecuados para ilustrar el laboratorio aislado.

**Pregunta 1:** ¿Qué prefijo debe anunciar R1 para que R2 aprenda una ruta hacia la dirección de loopback de R1?

## 2. Anuncios y retiros de prefijos (4 minutos)

Una sesión eBGP establecida permite intercambiar mensajes `UPDATE` que contienen información de alcanzabilidad y atributos. Un router **anuncia** un prefijo cuando está configurado para originarlo o propagarlo y sus políticas lo permiten. Puede **retirarlo** cuando deja de anunciarlo.

En FRRouting, la instrucción `network` dentro de la familia de direcciones IPv4 normalmente requiere que exista en la tabla de enrutamiento una ruta exacta al prefijo anunciado (con el comportamiento habitual de `bgp network import-check`). Por eso crearemos loopbacks antes de anunciarlas.

**Secuencia:** R1 tiene `192.0.2.1/32` → lo origina en BGP → lo anuncia a R2 → R2 lo recibe → evalúa si lo acepta y utiliza.

**Pregunta 2:** Si se elimina de R1 la ruta local exacta que respalda el anuncio, ¿qué comportamiento esperamos con `network import-check` habilitado?

## 3. Atributos básicos (5 minutos)

Los atributos describen características de las rutas. No todos tienen el mismo alcance ni se usan de la misma manera.

| Atributo | Significado | En nuestro laboratorio |
|---|---|---|
| `AS_PATH` | Secuencia de ASN atravesados por el anuncio; ayuda a evitar bucles y participa en la selección | R2 ve el AS 65001 en la ruta anunciada por R1 |
| `NEXT_HOP` | Dirección del siguiente salto para alcanzar el prefijo | En eBGP directamente conectado, normalmente la IP del router vecino |
| `LOCAL_PREF` | Preferencia de salida dentro de un AS; mayor suele preferirse | Concepto para redes con más de una salida; no se anuncia normalmente a vecinos eBGP |
| `MED` | Sugerencia de preferencia de entrada hacia un AS, sujeta a políticas | Solo introducción conceptual; requiere escenarios más amplios |

**Importante:** `AS_PATH` no equivale a la lista de routers físicos recorridos. Representa sistemas autónomos.

**Pregunta 3:** Si R2 recibe una ruta de R1, ¿qué ASN debería aparecer en su `AS_PATH`?

## 4. Tres tablas y tres decisiones distintas (4 minutos)

No confundir:

1. **Ruta recibida por BGP:** el vecino envió información sobre un prefijo.
2. **Ruta seleccionada por BGP:** el proceso BGP la considera su mejor ruta según sus reglas y políticas.
3. **Ruta instalada en Linux:** el sistema operativo utiliza esa ruta para reenviar paquetes.

Una ruta puede recibirse y no instalarse, por ejemplo, porque existe una ruta preferida de otro origen o el siguiente salto no es resoluble.

Comandos de observación en FRRouting:

```text
show bgp summary
show bgp ipv4 unicast
show bgp ipv4 unicast 192.0.2.1/32
show ip route
```

En Linux:

```bash
ip route
ip route get 192.0.2.1
```

**Pregunta 4:** ¿Una ruta visible en `show bgp ipv4 unicast` necesariamente aparece en `ip route`?

## 5. Filtros y políticas (3 minutos)

BGP no debe aceptar ni anunciar indiscriminadamente cualquier ruta. Las políticas permiten decidir qué prefijos se permiten, rechazan o modifican.

- Una **prefix-list** identifica prefijos que cumplen ciertas condiciones.
- Un **route-map** puede aplicar condiciones y acciones, como permitir, denegar o modificar atributos.
- Las políticas **inbound** actúan sobre rutas recibidas; las **outbound** sobre rutas anunciadas.

**Ejemplo conceptual:** R2 acepta `192.0.2.1/32` desde R1, pero rechaza otro prefijo de prueba. Se observará que la sesión sigue establecida aunque una ruta sea filtrada.

**Precaución:** el comportamiento predeterminado de filtrado depende de la versión y configuración de FRR. En la práctica definiremos explícitamente las políticas necesarias y comprobaremos los resultados.

**Pregunta 5:** Si un filtro inbound rechaza un prefijo, ¿tiene que caer la sesión BGP?

## 6. Puente hacia la práctica (2 minutos)

La práctica seguirá este orden:

1. Comprobar conectividad IP entre los dos namespaces.
2. Verificar que la sesión eBGP esté `Established`.
3. Crear y anunciar los prefijos de loopback.
4. Inspeccionar rutas y atributos.
5. Comprobar qué rutas llegaron a la tabla de Linux.
6. Retirar un anuncio y aplicar un filtro sencillo.

Con solo dos routers y un enlace no se demuestra una selección real entre caminos alternativos; para ello haría falta ampliar la topología.

## Ejercicio de cierre

R1 (AS 65001) anuncia `192.0.2.1/32` a R2 (AS 65002). La sesión está `Established`. R2 ve el prefijo en su tabla BGP.

Responde:

1. ¿Qué mensaje BGP transporta el anuncio?
2. ¿Qué atributo permite identificar el AS de procedencia?
3. ¿Qué atributo indica por dónde debe alcanzarse el prefijo?
4. ¿Podemos asegurar que Linux instalará esa ruta? Justifica.
5. Si R2 filtra el prefijo entrante, ¿qué debería ocurrir con la sesión?
6. Si R1 retira el anuncio, ¿qué cambio esperas observar en R2?

## Preguntas de comprobación

1. ¿En qué se diferencia una sesión establecida de un anuncio recibido?
2. ¿Qué diferencia existe entre `AS_PATH` y `NEXT_HOP`?
3. ¿Para qué sirven `LOCAL_PREF` y `MED`?
4. ¿Qué diferencia hay entre política inbound y outbound?
5. ¿Por qué BGP no es simplemente un algoritmo de camino más corto?

## Conclusión

**BGP intercambia rutas con atributos y políticas; la recepción de un anuncio no garantiza que el sistema lo utilice para reenviar tráfico.** Esta distinción guiará la práctica con FRRouting.
