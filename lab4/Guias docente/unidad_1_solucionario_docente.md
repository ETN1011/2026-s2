# Unidad 1 — Solucionario del docente
**Curso:** Fundamentos de enrutamiento IP y protocolo BGP  
**Material complementario:** Unidad 1 — Fundamentos de direccionamiento IP  
**Uso:** Respuestas razonadas a las preguntas del material del estudiante.

## Pregunta de la sección 2.2: direcciones privadas
**¿Por qué dos redes domésticas diferentes pueden utilizar simultáneamente `192.168.1.10`?**

Porque `192.168.1.10` pertenece al espacio privado RFC 1918, que puede reutilizarse en redes independientes. Las direcciones privadas no son globalmente únicas ni se enrutan directamente en Internet pública. Cada red doméstica mantiene su propio ámbito de direccionamiento; para acceder a Internet, habitualmente utiliza NAT en su router. Si se interconectan esas redes sin traducción o renumeración, las direcciones superpuestas pueden producir conflictos de encaminamiento.

## Sección 8 — Preguntas de comprobación

### 1. ¿Cuántos bits tiene una dirección IPv4?
**Respuesta:** 32 bits, distribuidos en cuatro octetos de ocho bits. Por ejemplo, `192.168.1.10` tiene cuatro valores entre 0 y 255.

### 2. ¿Qué diferencia existe entre una dirección IP y una dirección de red?
**Respuesta:** Una dirección IP, junto con su prefijo, identifica una dirección asignable a una interfaz (salvo direcciones reservadas). La dirección de red identifica el conjunto de direcciones de una subred: se obtiene poniendo en cero los bits de host. Por ejemplo, para `192.168.1.10/24`, la dirección de red es `192.168.1.0/24`.

### 3. ¿Qué significa el número 24 en `192.168.1.10/24`?
**Respuesta:** Que los primeros 24 bits corresponden al prefijo de red. Equivale a la máscara `255.255.255.0` y deja ocho bits para direcciones dentro de la subred. La subred contiene 2⁸ = 256 direcciones, de las cuales normalmente 254 son utilizables por hosts en una LAN IPv4 convencional.

### 4. ¿Cuántas direcciones contiene una subred `/30`?
**Respuesta:** 2^(32−30) = **4 direcciones**. Por ejemplo, `10.0.0.0/30` contiene `10.0.0.0` (red), `10.0.0.1` y `10.0.0.2` (hosts), y `10.0.0.3` (broadcast). Normalmente dos son asignables a hosts.

### 5. ¿Pertenecen `192.168.1.10/24` y `192.168.2.20/24` a la misma subred?
**Respuesta:** No. La primera pertenece a `192.168.1.0/24` y la segunda a `192.168.2.0/24`. En una topología IP convencional, se requiere encaminamiento entre ambas subredes.

### 6. ¿Qué función cumple la puerta de enlace predeterminada?
**Respuesta:** Es el siguiente salto utilizado cuando la tabla de rutas del equipo no contiene una ruta más específica hacia el destino. Suele ser una interfaz de un router accesible por la red local. No es necesariamente la conexión directa a Internet.

### 7. ¿Por qué un router necesita conocer los prefijos de las redes de destino?
**Respuesta:** Porque consulta la dirección IP de destino y elige una ruta cuyo prefijo coincida con ella, normalmente mediante la regla de **coincidencia de prefijo más largo**. La ruta indica por qué interfaz y, cuando corresponda, hacia qué siguiente salto enviar el paquete. Si no existe ruta aplicable, descarta el paquete y puede enviar un mensaje ICMP de destino inalcanzable.

## Sección 9 — Ejercicio de cierre

**Datos:**
- Equipo A: `10.10.1.20/24`, gateway `10.10.1.1`
- Equipo B: `10.10.2.30/24`, gateway `10.10.2.1`

### 1. ¿Cuál es la dirección de red de cada equipo?
**Respuesta:** Equipo A: `10.10.1.0/24`. Equipo B: `10.10.2.0/24`. La máscara `/24` fija los primeros tres octetos y deja ocho bits de host.

### 2. ¿Pertenecen a la misma subred?
**Respuesta:** No: sus prefijos de red son diferentes (`10.10.1.0/24` y `10.10.2.0/24`).

### 3. ¿Necesitan un router para comunicarse?
**Respuesta:** Sí, en el diseño habitual de dos subredes distintas, necesitan un dispositivo que realice encaminamiento IP entre ellas. No necesariamente son dos routers: un solo router con interfaces en ambas subredes basta.

### 4. ¿Qué información necesita el router para permitir la comunicación?
**Respuesta:** Rutas hacia `10.10.1.0/24` y `10.10.2.0/24`, con las interfaces de salida o siguientes saltos correspondientes. Si ambas redes están directamente conectadas al mismo router, las rutas conectadas suelen instalarse automáticamente. Los equipos también deben tener gateways correctos y existir conectividad de enlace y permisos de filtrado para el tráfico.

### 5. ¿Qué sucedería si no existiera una ruta hacia la red de destino?
**Respuesta:** El router no podría reenviar el paquete hacia ese destino y lo descartaría, salvo que disponga de una ruta menos específica aplicable, como una ruta por defecto. Puede generar un mensaje ICMP de destino inalcanzable. También es importante disponer de una **ruta de retorno** para que la comunicación bidireccional funcione.

## Observaciones didácticas
- Distinguir **direcciones totales** de **direcciones utilizables**; no enseñar «restar dos» como regla universal para todos los prefijos IPv4 (por ejemplo, `/31` en enlaces punto a punto).
- Recordar que un prefijo identifica una red; BGP intercambia información de alcanzabilidad de prefijos, no una ruta individual para cada host.
- Pregunta de transición a la Unidad 2: **Si un router conoce varias rutas que coinciden con una IP de destino, ¿cómo decide cuál usar?** Respuesta inicial: la coincidencia de prefijo más largo tiene prioridad en la búsqueda de rutas.
