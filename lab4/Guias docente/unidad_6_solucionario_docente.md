# Unidad 6 — Solucionario del docente

**Curso:** Fundamentos de enrutamiento IP y protocolo BGP  
**Correspondencia:** Unidad 6 — Operación básica de BGP  
**Uso:** Docente.

## Respuestas a las preguntas intercaladas

**1. Prefijo anunciado por R1.** `192.0.2.1/32`, la dirección de loopback de R1 con máscara de host. Una dirección sola no sustituye la notación de prefijo.

**2. Eliminación de la ruta local.** Con `bgp network import-check` habilitado y sin otra ruta exacta que respalde el prefijo, BGP dejará de originarlo mediante `network` y normalmente retirará el anuncio. No confundir con la desaparición de cualquier conectividad IP.

**3. AS_PATH visto por R2.** Debe contener `65001` para el prefijo originado por R1 y anunciado directamente por eBGP. El AS_PATH representa AS, no saltos de routers.

**4. ¿Ruta BGP implica ruta en Linux?** No. Puede ser una ruta no seleccionada, no válida por siguiente salto, rechazada por política o desplazada en la tabla de rutas por una alternativa preferida.

**5. Filtro inbound y sesión.** La sesión puede continuar `Established`. El filtro afecta a la aceptación del prefijo, no necesariamente al estado de la vecindad.

## Solución del ejercicio de cierre

1. **Mensaje:** `UPDATE`.
2. **Procedencia / recorrido de AS:** `AS_PATH`; en este caso, contiene `65001`.
3. **Siguiente salto:** `NEXT_HOP`, normalmente la dirección de R1 en el enlace directo, `10.0.12.1`.
4. **Instalación:** no es segura. Es necesario comprobar que la ruta sea aceptada, válida, seleccionada y elegible para la tabla de Linux.
5. **Filtrado inbound:** el prefijo se rechaza según la política, pero la sesión puede permanecer establecida.
6. **Retiro:** R2 deja de disponer de ese anuncio BGP; si la ruta estaba instalada y no existe otra alternativa, también debería desaparecer de la tabla de Linux. La propagación y retirada no tienen por qué ser instantáneas.

## Respuestas a la comprobación

**1. Sesión frente a anuncio.** `Established` indica que la sesión puede intercambiar UPDATE; no prueba que se anuncien o acepten prefijos.

**2. AS_PATH frente a NEXT_HOP.** `AS_PATH` registra la secuencia de sistemas autónomos y ayuda a detectar bucles y elegir rutas; `NEXT_HOP` indica la dirección hacia la que debe enviarse el tráfico para alcanzar el destino.

**3. LOCAL_PREF y MED.** `LOCAL_PREF` expresa una preferencia interna del AS (normalmente, mayor es mejor). `MED` permite sugerir a un AS vecino una entrada preferida (normalmente, menor es mejor cuando es comparable). Su tratamiento real depende de políticas y contexto.

**4. Inbound y outbound.** Inbound evalúa lo recibido desde un vecino; outbound controla lo anunciado hacia ese vecino.

**5. BGP y camino más corto.** La selección BGP depende de atributos, políticas y reglas de decisión, no de calcular la menor distancia física entre routers.

## Observaciones didácticas

- Pedir que los estudiantes dibujen **prefijo**, **AS_PATH** y **NEXT_HOP** por separado.
- No equiparar “recibida”, “mejor ruta BGP” e “instalada en Linux”.
- Aclarar que `LOCAL_PREF` y `MED` se presentan conceptualmente: con dos routers y un enlace no se comparan alternativas reales.
- La dirección `192.0.2.1/32` es un host de documentación, no un prefijo público para anunciar en Internet real.
- La instrucción `network` de FRR depende de que exista la ruta exacta bajo el comportamiento habitual de `network import-check`.
- Los resultados de filtros dependen de la configuración y versión: verificar siempre la política efectiva.
- Si se hace una demostración en vivo, evitar atribuir a BGP una caída causada por conectividad IP o por un proceso FRR mal iniciado.

## Guion breve de corrección oral

**Escenario A:** `show bgp summary` muestra `Established`, pero no aparecen prefijos.  
**Explicación esperada:** no se han originado, no se anuncian, están filtrados o falta configuración; la sesión por sí sola no basta.

**Escenario B:** R2 ve un prefijo en BGP, pero no en `ip route`.  
**Explicación esperada:** revisar validez de siguiente salto, selección de mejor ruta, políticas y rutas competidoras.

**Escenario C:** se retira un prefijo en R1 y R2 deja de verlo.  
**Explicación esperada:** BGP comunica la retirada mediante UPDATE y ajusta la información de alcanzabilidad.

## Cierre y transición

La teoría termina con una secuencia que se debe poder explicar de memoria:

**Conectividad IP → sesión BGP → anuncio → aceptación → selección → instalación.**

La siguiente actividad es el laboratorio guiado con **dos instancias FRRouting aisladas en namespaces de Ubuntu/WSL2**, verificando cada etapa antes de continuar.
