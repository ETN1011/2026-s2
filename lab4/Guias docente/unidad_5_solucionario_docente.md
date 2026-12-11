# Unidad 5 — Solucionario del docente

**Curso:** Fundamentos de enrutamiento IP y protocolo BGP  
**Correspondencia:** Unidad 5 — Fundamentos del protocolo BGP  
**Uso:** Material reservado al docente.

## Respuestas a las preguntas intercaladas

### Pregunta 1
**Si ambos routers se configuraran con AS 65001, ¿la sesión sería eBGP o iBGP?**

Sería **iBGP**, porque ambos extremos pertenecen al mismo AS. En la topología original (65001 frente a 65002) es **eBGP**. Aclarar que no basta con cambiar el ASN: deben existir configuraciones de vecinos y conectividad adecuadas.

### Pregunta 2
**¿Puede haber conectividad IP y fallar BGP?**

Sí. Ejemplos: bloqueo del puerto TCP/179, ASN remoto mal configurado, demonio `bgpd` inactivo, configuración incorrecta del vecino o problemas de negociación. El `ping` prueba conectividad ICMP, no el establecimiento de BGP.

### Pregunta 3
**¿Qué mensaje retira un prefijo?**

**UPDATE**, mediante información de rutas retiradas (withdrawn routes; la codificación exacta depende de la familia de direcciones y extensiones negociadas).

### Pregunta 4
**¿Qué estado indica que la sesión está establecida?**

**Established**. Esto habilita el intercambio de UPDATE, pero no garantiza que se anuncien, acepten o instalen rutas.

## Respuestas al ejercicio de cierre

**1. Tipo de sesión.** eBGP, porque los ASN son diferentes: 65001 y 65002.

**2. Significado del ping.** Comprueba que los paquetes ICMP de prueba pueden llegar al destino y que existe respuesta. No prueba que TCP/179 esté disponible ni que los parámetros BGP sean correctos.

**3. Dos verificaciones para `Active`.** Verificar que `bgpd` esté activo y escuchando, y comprobar la conectividad TCP/179 y las direcciones de vecinos. También revisar ASN configurados, logs y posibles filtros de tráfico. No atribuir automáticamente el problema a una única causa.

**4. ¿R2 recibió el prefijo?** No se puede afirmar. Una sesión en `Active` no está establecida; no existe intercambio normal de UPDATE en esa sesión. Se debe verificar la tabla BGP y la configuración de anuncios.

**5. ¿`Established` garantiza la instalación?** No. El prefijo debe originarse o recibirse, superar políticas de importación, tener atributos y siguiente salto válidos, ser seleccionado y resultar elegible para instalación en la tabla de rutas del sistema. Una ruta BGP recibida no siempre termina instalada.

## Respuestas a la comprobación rápida

1. **BGP frente a OSPF:** BGP intercambia alcanzabilidad con atributos y políticas, especialmente entre AS; OSPF es un IGP de estado de enlace diseñado para calcular rutas dentro de un dominio de enrutamiento.
2. **Puerto:** TCP 179.
3. **Mensaje:** UPDATE.
4. **Established:** sesión BGP negociada y operativa para intercambiar UPDATE.
5. **Sesión frente a rutas:** la sesión puede existir sin prefijos; también pueden existir filtros, problemas de `NEXT_HOP` o rutas alternativas preferidas.

## Orientaciones didácticas

- **No confundir IP con TCP:** un `ping` exitoso no certifica que BGP funcione.
- **No confundir vecino con ruta:** el vecino es el extremo de la sesión; el prefijo es la información de alcanzabilidad intercambiada.
- **No confundir sesión con instalación:** insistir en la secuencia conectividad → sesión → anuncio → aceptación → selección → instalación.
- **No enseñar `Active` como estado exitoso:** en BGP indica un intento de conexión, no una sesión establecida.
- **No equiparar BGP a menor distancia física:** la política administrativa es central.
- **Separar BGP de FRRouting:** BGP es el protocolo; FRR es una implementación.

## Preguntas para discusión oral

**¿Por qué BGP usa TCP si IP ya puede transportar paquetes?**  
Porque TCP aporta entrega fiable y ordenada del flujo utilizado para intercambiar mensajes BGP. IP por sí solo no ofrece esas garantías.

**¿Por qué no basta con que R1 y R2 estén conectados?**  
Porque conocer la IP del vecino no implica conocer los prefijos remotos; el intercambio de rutas requiere anuncios y políticas.

**¿Qué mirar primero durante la práctica?**  
Primero conectividad IP, luego estado de la sesión (`show bgp summary`), después tabla BGP y finalmente tabla de enrutamiento Linux.

## Transición a la Unidad 6

Preguntar: **Si R1 anuncia `192.0.2.0/24` a R2, ¿cómo sabe R2 por dónde llegar y qué criterios utiliza para aceptar o preferir esa ruta?**

La respuesta introduce `NEXT_HOP`, `AS_PATH`, filtros y selección de rutas, sin desarrollar todavía algoritmos de decisión complejos.

## Nota sobre el tiempo

Distribución sugerida: problema que resuelve BGP (4 min), eBGP/iBGP (4 min), vecinos/TCP (5 min), mensajes (4 min), estados (5 min) y transición al laboratorio (3 min). Total: **25 minutos**.
