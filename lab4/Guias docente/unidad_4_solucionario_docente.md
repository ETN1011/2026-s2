# Unidad 4 — Solucionario del docente

**Curso:** Fundamentos de enrutamiento IP y protocolo BGP  
**Unidad:** Organización de Internet y sistemas autónomos  
**Uso:** Material exclusivo del docente, complementario al Markdown del estudiante

## Respuestas a las preguntas de comprobación

**1. ¿Por qué Internet es una «red de redes»?**  
Porque está formada por múltiples redes administradas independientemente, que se interconectan mediante acuerdos técnicos y comerciales. No existe una sola organización que administre todos los routers de Internet.

**2. ¿Un AS es siempre equivalente a un ISP?**  
No. Un ISP puede operar un AS, pero también pueden hacerlo universidades, empresas y redes de contenidos. Una organización puede administrar más de un AS. La característica importante es la política de enrutamiento con la que se presenta frente a otros AS.

**3. ¿Qué es un ASN y para qué lo utiliza BGP?**  
Es un número que identifica un sistema autónomo. En BGP interviene en la configuración de sesiones y en atributos como AS_PATH, que registra la secuencia de AS atravesados por el anuncio y ayuda a evitar bucles entre AS.

**4. ¿Por qué usamos ASN 65001 y 65002 en el laboratorio?**  
Porque pertenecen al rango privado 64512–65534, adecuado para ejercicios que no deben anunciarse como AS públicos en Internet. También existe un rango privado de 32 bits: 4200000000–4294967294.

**5. ¿Qué diferencia hay entre tránsito IP y peering?**  
El tránsito normalmente proporciona acceso a destinos más amplios de Internet a través del proveedor. El peering intercambia tráfico hacia los prefijos que las partes acuerdan anunciar, normalmente sus propias redes y las de sus clientes; no implica tránsito global. Los acuerdos de peering pueden ser gratuitos o pagados.

**6. ¿Un IXP entrega automáticamente acceso a todo Internet?**  
No. Un IXP proporciona infraestructura para interconectar redes; el intercambio de rutas depende de sesiones y acuerdos entre participantes. Un miembro podría seguir necesitando tránsito IP para llegar a otros destinos.

**7. ¿Qué diferencia conceptual existe entre un IGP y BGP?**  
Un IGP, como OSPF o IS-IS, se emplea para calcular rutas dentro de un dominio de enrutamiento. BGP intercambia información de alcanzabilidad y permite políticas, especialmente entre sistemas autónomos. BGP también se usa internamente mediante iBGP; por eso no debe afirmarse que todo BGP es externo.

**8. ¿Qué diferencia hay entre eBGP e iBGP?**  
eBGP establece sesiones entre routers de AS diferentes; iBGP entre routers del mismo AS. Ambos son BGP, pero tienen reglas y usos diferentes.

## Solución del ejercicio de cierre

**1. ¿Cuántos AS aparecen?**  
Tres: 65001, 65002 y 65003.

**2. ¿Qué AS conecta ambos extremos?**  
AS 65002 (B), conectado directamente a A y C.

**3. ¿A necesita conocer todos los routers internos de C?**  
No. Basta recibir información de alcanzabilidad hacia 10.3.0.0/24 y disponer de un siguiente salto utilizable. La topología interna de C no necesita anunciarse a A.

**4. ¿Qué tipo de sesiones BGP existirían?**  
Dos sesiones eBGP: A–B y B–C, dado que cada pareja pertenece a AS diferentes.

**5. ¿Qué ocurre si B deja de anunciar el prefijo de C a A?**  
Si A no tiene otra ruta, dejará de disponer de esa ruta BGP hacia 10.3.0.0/24. Podría existir otra ruta en su tabla (por ejemplo una ruta por defecto), por lo que no debe afirmarse sin condiciones que todo tráfico se interrumpe automáticamente. La observación correcta es la retirada de esa información de alcanzabilidad por BGP.

## Observaciones didácticas

- **No confundir AS con empresa:** el límite de un AS es de política de enrutamiento, no necesariamente jurídico.
- **No confundir peering con tránsito:** peering no equivale a ofrecer rutas hacia todos los destinos.
- **No confundir IXP con ISP:** el IXP facilita conexiones, pero no sustituye los acuerdos de intercambio de rutas.
- **No confundir ruta BGP con tráfico exitoso:** una ruta recibida puede no instalarse en la tabla de enrutamiento; y una ruta instalada puede fallar por problemas de conectividad o políticas.
- **Distinguir eBGP e iBGP:** no presentar BGP exclusivamente como protocolo externo sin explicar su modalidad interna.
- **ASN privados y direcciones privadas:** el ejemplo usa ambos intencionalmente y no describe rutas públicas de Internet.

## Preguntas orales adicionales

**¿Puede una universidad tener ASN propio?** Sí, si cumple las condiciones de asignación aplicables y necesita operar su política de enrutamiento.  
**¿Puede un ISP combinar peering y tránsito?** Sí, es habitual que ambas relaciones coexistan.  
**¿Qué dato intercambiarán los dos routers FRR en el laboratorio?** Anuncios de prefijos y atributos de ruta mediante una sesión BGP, después de establecer la vecindad.

## Transición a la Unidad 5

Pregunta guía: **«Si A y B pertenecen a sistemas autónomos distintos, ¿cómo establecen una sesión confiable para intercambiar rutas?»**

Respuesta esperada: BGP utiliza una sesión TCP (habitualmente puerto 179), negocia parámetros mediante mensajes OPEN, mantiene la sesión con KEEPALIVE y transmite anuncios o retiros mediante UPDATE. Estos mecanismos se desarrollarán en la Unidad 5.
