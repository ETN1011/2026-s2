# Unidad 1. Fundamentos de direccionamiento IP

**Curso:** Fundamentos de enrutamiento IP y protocolo BGP  
**Duración estimada:** 20 minutos  
**Nivel:** Introductorio  
**Modalidad:** Exposición teórica con ejemplos y preguntas

## 1. Objetivos de aprendizaje

Al finalizar esta unidad, el estudiante deberá ser capaz de:

1. Explicar qué es una dirección IP y para qué sirve.
2. Distinguir entre una dirección de red y una dirección de host.
3. Interpretar una dirección IPv4 y su máscara de subred.
4. Comprender la notación CIDR.
5. Determinar si dos dispositivos pertenecen a la misma subred.
6. Explicar para qué sirve una puerta de enlace predeterminada (*default gateway*).

## 2. ¿Qué es una dirección IP?

Una dirección IP (Internet Protocol) es un identificador lógico asignado a una interfaz de red que permite identificarla y localizarla dentro de una red IP.

Su función principal es permitir que los paquetes de datos sean enviados desde un origen hasta un destino.

A diferencia de las direcciones MAC, utilizadas principalmente en la comunicación dentro de redes de enlace como Ethernet, las direcciones IP permiten el enrutamiento entre redes diferentes.

### 2.1. IPv4

Una dirección IPv4 tiene 32 bits, normalmente representados mediante cuatro números decimales separados por puntos.

Ejemplo: `192.168.10.25`

Representación binaria: `11000000.10101000.00001010.00011001`

Cada grupo de ocho bits se denomina *octeto* y puede representar valores entre 0 y 255.

El espacio IPv4 contiene 2³² = 4.294.967.296 direcciones posibles. No todas están disponibles para asignación pública, ya que existen rangos reservados para distintos usos.

### 2.2. Direcciones públicas y privadas

Las direcciones IPv4 privadas se utilizan en redes internas y no son globalmente enrutables en Internet.

Los rangos privados definidos por RFC 1918 son:

| Rango | Notación CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

En muchas redes domésticas y empresariales, los dispositivos utilizan direcciones privadas y acceden a Internet mediante traducción de direcciones, conocida como NAT.

**Pregunta:** ¿Por qué dos redes domésticas diferentes pueden utilizar simultáneamente la dirección `192.168.1.10`?

## 3. Redes y hosts

Una dirección IPv4 se interpreta junto con una máscara de subred o longitud de prefijo. Esta información permite distinguir dos partes:

- **Parte de red:** identifica la subred a la que pertenece la dirección.
- **Parte de host:** identifica una dirección dentro de esa subred.

Ejemplo: `192.168.10.25/24`

- Dirección IP: `192.168.10.25`
- Longitud del prefijo: 24 bits
- Dirección de red: `192.168.10.0`
- Identificador de host: 25, correspondiente a los últimos ocho bits

La dirección completa identifica una interfaz; el prefijo identifica la red a la que pertenece.

## 4. Máscaras de subred y notación CIDR

### 4.1. Máscara de subred

La máscara indica qué bits de la dirección IPv4 corresponden a la parte de red.

- Dirección IP: `192.168.10.25`
- Máscara: `255.255.255.0`
- Máscara en binario: `11111111.11111111.11111111.00000000`

Los primeros 24 bits corresponden al prefijo de red. Los ocho bits restantes permiten identificar direcciones dentro de esa subred.

### 4.2. Notación CIDR

CIDR significa *Classless Inter-Domain Routing*. Permite representar una dirección y su longitud de prefijo utilizando una barra seguida del número de bits de red.

| Prefijo | Máscara | Total de direcciones |
|---|---|---:|
| /8 | 255.0.0.0 | 16.777.216 |
| /16 | 255.255.0.0 | 65.536 |
| /24 | 255.255.255.0 | 256 |
| /30 | 255.255.255.252 | 4 |

En una subred IPv4 convencional `/24`, normalmente hay 254 direcciones asignables a hosts, porque la dirección de red y la de broadcast no se asignan a interfaces ordinarias. En una `/30`, normalmente hay dos direcciones asignables a hosts, por lo que resulta útil para enlaces punto a punto.

**Concepto importante:** cuanto mayor es la longitud del prefijo, menor es el número de direcciones que abarca.

### 4.3. Ejemplo resuelto

Dada la dirección `192.168.10.70/26`:

- Máscara: `255.255.255.192`
- Bits de host: 6
- Direcciones por subred: 2⁶ = 64

Las subredes `/26` dentro de `192.168.10.0/24` comienzan en `192.168.10.0`, `192.168.10.64`, `192.168.10.128` y `192.168.10.192`.

La dirección `192.168.10.70` pertenece a la segunda subred.

| Elemento | Valor |
|---|---|
| Dirección IP | 192.168.10.70 |
| Prefijo | /26 |
| Dirección de red | 192.168.10.64 |
| Primera dirección de host | 192.168.10.65 |
| Última dirección de host | 192.168.10.126 |
| Broadcast | 192.168.10.127 |

## 5. Comunicación dentro y fuera de una subred

| Dispositivo | Dirección IP |
|---|---|
| PC1 | 192.168.10.10/24 |
| PC2 | 192.168.10.20/24 |
| PC3 | 192.168.20.30/24 |

PC1 y PC2 pertenecen a la misma subred: `192.168.10.0/24`. En una red Ethernet convencional, pueden comunicarse directamente mediante la infraestructura de enlace, sin necesitar un router para transportar sus paquetes entre subredes.

PC3 pertenece a `192.168.20.0/24`. Para que PC1 pueda comunicarse con PC3, normalmente necesitará enviar sus paquetes a un router que tenga una ruta hacia la red de destino.

Esta diferencia introduce el concepto de enrutamiento, que estudiaremos en la siguiente unidad.

## 6. Puerta de enlace predeterminada

La puerta de enlace predeterminada (*default gateway*) es el siguiente salto al que un dispositivo envía los paquetes cuando no dispone de una ruta más específica hacia el destino.

| Parámetro | Valor |
|---|---|
| Dirección del equipo | 192.168.10.25 |
| Máscara | 255.255.255.0 |
| Gateway | 192.168.10.1 |

Si el equipo desea comunicarse con `8.8.8.8`:

1. Consulta su tabla de enrutamiento.
2. Determina que el destino no pertenece a su subred directamente conectada.
3. Si no existe otra ruta más específica, selecciona la ruta predeterminada.
4. Envía el paquete al router `192.168.10.1`.
5. El router consulta su propia tabla para decidir cómo continuar el envío.

**Aclaración:** el gateway no necesariamente es la salida directa a Internet. Puede ser simplemente el siguiente router de una red más extensa.

## 7. Relación con BGP

Las direcciones IP se organizan en redes identificadas mediante prefijos, por ejemplo `192.168.10.0/24`. Ese prefijo representa un conjunto de direcciones IP.

Los routers necesitan saber qué redes son alcanzables y por dónde deben enviar los paquetes destinados a ellas. BGP permite que routers intercambien información de alcanzabilidad de prefijos IP, principalmente entre sistemas autónomos.

**Comprender qué representa un prefijo IP es un requisito fundamental para entender BGP.**

En el futuro laboratorio utilizaremos prefijos para representar redes conectadas a dos routers FRRouting.

## 8. Preguntas de comprobación

1. ¿Cuántos bits tiene una dirección IPv4?
2. ¿Qué diferencia existe entre una dirección IP y una dirección de red?
3. ¿Qué significa el número 24 en `192.168.1.10/24`?
4. ¿Cuántas direcciones contiene una subred `/30`?
5. ¿Pertenecen `192.168.1.10/24` y `192.168.2.20/24` a la misma subred?
6. ¿Qué función cumple la puerta de enlace predeterminada?
7. ¿Por qué un router necesita conocer los prefijos de las redes de destino?

## 9. Ejercicio de cierre

**Equipo A:** IP `10.10.1.20/24`; gateway `10.10.1.1`.

**Equipo B:** IP `10.10.2.30/24`; gateway `10.10.2.1`.

Responder:

1. ¿Cuál es la dirección de red de cada equipo?
2. ¿Pertenecen a la misma subred?
3. ¿Necesitan un router para comunicarse?
4. ¿Qué información necesita el router para permitir la comunicación?
5. ¿Qué sucedería si no existiera una ruta hacia la red de destino?

**Conclusión:** una dirección IP identifica una interfaz dentro de una estructura de redes y subredes. Cuando el destino no es directamente alcanzable, se necesita una decisión de enrutamiento. Esta necesidad constituye el punto de partida de la Unidad 2: Fundamentos del enrutamiento.

## Referencias técnicas

- RFC 791 — Internet Protocol.
- RFC 1918 — Address Allocation for Private Internets.
- RFC 4632 — Classless Inter-domain Routing (CIDR).
- RFC 1812 — Requirements for IP Version 4 Routers.
