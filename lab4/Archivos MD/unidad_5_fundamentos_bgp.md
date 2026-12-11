# Unidad 5 — Fundamentos del protocolo BGP

**Curso:** Fundamentos de enrutamiento IP y protocolo BGP  
**Duración estimada:** 25 minutos  
**Nivel:** Introductorio  
**Entorno de la práctica posterior:** Ubuntu sobre WSL2, FRRouting y dos *network namespaces*.

## Objetivos de aprendizaje

Al terminar esta unidad, el estudiante podrá:
1. Explicar por qué se necesita BGP para intercambiar rutas entre sistemas autónomos.
2. Distinguir eBGP de iBGP.
3. Describir cómo dos routers establecen una sesión BGP sobre TCP.
4. Identificar los mensajes principales y los estados de una sesión BGP.
5. Interpretar conceptualmente el estado `Established` y diferenciarlo del intercambio efectivo de prefijos.

## 1. ¿Qué problema resuelve BGP? (4 minutos)

Internet está formada por numerosas redes administradas por organizaciones distintas. Cada organización decide qué prefijos IP anuncia, con quién intercambia rutas y qué políticas aplica.

**BGP (Border Gateway Protocol)** es un protocolo de enrutamiento de tipo *path-vector* que intercambia información de alcanzabilidad y atributos de rutas. Su versión utilizada actualmente es BGP-4.

A diferencia de los protocolos de enrutamiento interno, BGP está diseñado para aplicar **políticas** entre dominios administrativos. No busca simplemente el camino con menos saltos físicos.

**Ejemplo:** AS 65001 necesita comunicar que puede alcanzar el prefijo `192.0.2.0/24`; AS 65002 necesita conocer ese anuncio para decidir cómo enviar tráfico hacia ese destino.

> Los prefijos `192.0.2.0/24` y `198.51.100.0/24` están reservados para documentación. Los ASN 65001 y 65002 son privados y adecuados para laboratorio.

## 2. eBGP e iBGP (4 minutos)

- **eBGP:** sesión BGP entre routers pertenecientes a sistemas autónomos distintos.
- **iBGP:** sesión BGP entre routers pertenecientes al mismo sistema autónomo.

En la práctica trabajaremos con **eBGP**, porque cada router tendrá un ASN diferente.

```text
        AS 65001                         AS 65002
   +----------------+               +----------------+
   | R1             |               | R2             |
   | 10.0.12.1/30   +----- veth -----+ 10.0.12.2/30   |
   | FRRouting      |               | FRRouting      |
   +----------------+               +----------------+
                 Sesión eBGP sobre TCP/179
```

**Pregunta 1:** Si ambos routers se configuraran con AS 65001, ¿la sesión sería eBGP o iBGP?

## 3. Vecinos BGP y transporte TCP (5 minutos)

BGP no descubre automáticamente a sus vecinos en este laboratorio: hay que indicar la dirección IP del vecino y su ASN.

Para que una sesión se establezca normalmente se necesita:
- Conectividad IP entre los extremos.
- Configuración coherente de direcciones y ASN.
- Posibilidad de establecer una conexión TCP al puerto **179**.
- Parámetros BGP compatibles y ausencia de filtros que impidan la sesión.

**TCP** proporciona un flujo fiable y ordenado de bytes. BGP utiliza ese transporte para intercambiar mensajes de control; TCP **no decide las rutas**.

**Importante:** un `ping` exitoso verifica conectividad ICMP, pero no demuestra que TCP/179 esté accesible ni que la sesión BGP funcione.

**Pregunta 2:** ¿Puede haber conectividad IP entre R1 y R2 y, aun así, fallar BGP? Explica un motivo.

## 4. Mensajes fundamentales de BGP (4 minutos)

| Mensaje | Función |
|---|---|
| **OPEN** | Inicia la negociación de la sesión e intercambia parámetros como ASN y capacidades. |
| **KEEPALIVE** | Confirma el OPEN y mantiene activa la sesión. |
| **UPDATE** | Anuncia o retira rutas y comunica atributos. |
| **NOTIFICATION** | Informa de ciertos errores y provoca el cierre de la sesión. |
| **ROUTE-REFRESH** | Permite solicitar nuevamente información de rutas, si se negoció la capacidad correspondiente. |

Un router puede mantener la sesión en `Established` aunque no esté anunciando ningún prefijo.

**Pregunta 3:** ¿Qué mensaje se utiliza para retirar un prefijo previamente anunciado?

## 5. Estados de la sesión BGP (5 minutos)

Los estados principales de la máquina de estados finitos BGP son:

`Idle → Connect → Active → OpenSent → OpenConfirm → Established`

Esta secuencia es **esquemática**: pueden producirse reintentos y transiciones distintas.

- **Idle:** espera o reinicia el proceso de conexión.
- **Connect:** intenta establecer la conexión TCP.
- **Active:** reintenta establecer TCP tras no lograrlo.
- **OpenSent:** envió OPEN y espera el OPEN del vecino.
- **OpenConfirm:** espera confirmar la negociación mediante KEEPALIVE.
- **Established:** puede intercambiar mensajes UPDATE.

**Advertencia:** `Active` no significa que BGP esté funcionando correctamente; suele indicar que la conexión TCP no se ha establecido.

**Pregunta 4:** ¿Qué estado indica que la sesión BGP está establecida?

## 6. Puente hacia el laboratorio y la Unidad 6 (3 minutos)

En Ubuntu/WSL2, con FRRouting, observaremos:

```text
show bgp summary
show bgp ipv4 unicast
show bgp neighbors
```

Estos comandos se ejecutarán en el contexto adecuado de cada instancia FRR. La primera comprobación será el estado de la sesión; después verificaremos si se reciben prefijos.

**Tres hechos distintos:**
1. R1 puede alcanzar por IP a R2.
2. La sesión BGP entre R1 y R2 está `Established`.
3. R1 recibe una ruta BGP y esta puede o no resultar seleccionada e instalada en la tabla de enrutamiento.

La **Unidad 6** explicará anuncios y retiros, atributos como `AS_PATH` y `NEXT_HOP`, selección y políticas de rutas.

## Ejercicio de cierre

Considera esta situación:

- R1: AS 65001, IP `10.0.12.1/30`.
- R2: AS 65002, IP `10.0.12.2/30`.
- Ambos responden a `ping`.
- La sesión BGP permanece en `Active`.
- R1 pretende anunciar `192.0.2.0/24`.

Responde:

1. ¿Es una sesión eBGP o iBGP? ¿Por qué?
2. ¿Qué prueba demuestra el `ping` y qué no demuestra?
3. Menciona dos verificaciones razonables para investigar el estado `Active`.
4. ¿Se puede afirmar que R2 ya recibió el prefijo? ¿Por qué?
5. Si la sesión llega a `Established`, ¿queda garantizado que R2 instale el prefijo en su tabla de rutas? Explica.

## Preguntas de comprobación rápida

1. ¿Qué diferencia esencial hay entre BGP y un IGP como OSPF?
2. ¿Qué puerto TCP utiliza BGP?
3. ¿Qué mensaje transporta anuncios y retiros de prefijos?
4. ¿Qué significa `Established`?
5. ¿Por qué tener una sesión BGP establecida no equivale a tener rutas utilizables?

## Idea final

**BGP permite que sistemas autónomos intercambien información de alcanzabilidad bajo políticas propias. Establecer una sesión es solo el primer paso; anunciar, aceptar y utilizar rutas son pasos adicionales.**
