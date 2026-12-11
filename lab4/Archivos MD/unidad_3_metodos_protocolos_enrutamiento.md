# Unidad 3. Métodos y protocolos de enrutamiento

**Curso:** Fundamentos de enrutamiento IP y protocolo BGP  
**Duración estimada:** 15 minutos  
**Nivel:** Introductorio  
**Modalidad:** Exposición teórica, ejemplos y preguntas

## 1. Objetivos de aprendizaje

Al terminar, el estudiante podrá:
1. Distinguir rutas conectadas, estáticas y dinámicas.
2. Explicar cómo se instala una ruta estática.
3. Identificar ventajas y limitaciones del enrutamiento dinámico.
4. Reconocer las ideas básicas de RIP y OSPF.
5. Diferenciar el protocolo que aprende rutas de la tabla utilizada para reenviar paquetes.
6. Entender por qué Internet necesita mecanismos de intercambio de rutas como BGP.

## 2. ¿De dónde vienen las rutas? (3 minutos)

En la Unidad 2 vimos que el router consulta su tabla de enrutamiento. Ahora veremos cómo obtiene las rutas.

| Origen | Cómo se obtiene | Ejemplo |
|---|---|---|
| Conectada | La interfaz tiene una red IP configurada y está operativa | `10.1.0.0/24` en `eth0` |
| Estática | El administrador la configura explícitamente | `10.3.0.0/24 via 10.12.0.2` |
| Dinámica | Un protocolo intercambia información entre routers | Ruta aprendida mediante OSPF |

**Importante:** una ruta conectada no es un protocolo de enrutamiento. Una ruta estática tampoco requiere que los routers intercambien mensajes de un protocolo dinámico.

## 3. Ejemplo común: tres routers

```text
Red A                Enlace 1                 Enlace 2               Red C
10.1.0.0/24       10.12.0.0/30             10.23.0.0/30         10.3.0.0/24
    |                  |                        |                      |
   R1 ---------------- R2 -------------------- R3 ------------------ PC-C
  .1.1       .12.1  .12.2       .23.1   .23.2      .3.1
```

*Los sufijos de la figura son abreviaturas de las direcciones completas.* Para mayor precisión:

- R1 LAN: `10.1.0.1/24`; R1–R2: R1 `10.12.0.1/30`, R2 `10.12.0.2/30`.
- R2–R3: R2 `10.23.0.1/30`, R3 `10.23.0.2/30`.
- R3 LAN: `10.3.0.1/24`; PC-C: `10.3.0.20/24`, gateway `10.3.0.1`.

R1 conoce automáticamente sus redes conectadas `10.1.0.0/24` y `10.12.0.0/30`, pero **no necesariamente** conoce `10.3.0.0/24`.

**Pregunta:** ¿cómo puede aprender R1 una ruta hacia la red de PC-C?

## 4. Enrutamiento estático (3 minutos)

El administrador puede configurar en R1:

```bash
sudo ip route add 10.3.0.0/24 via 10.12.0.2
```

Significa: «Para alcanzar `10.3.0.0/24`, envía los paquetes al siguiente salto `10.12.0.2`».

**Condiciones del ejemplo:** R2 debe saber llegar a `10.3.0.0/24` a través de R3 y debe existir un camino de retorno hacia `10.1.0.0/24`. El comando de Linux es ilustrativo y modifica la tabla del espacio de red donde se ejecuta; no configura automáticamente otros routers.

**Ventajas:** sencillez, control explícito y ausencia de intercambio de rutas dinámico.

**Limitaciones:** mantenimiento manual, dificultad para escalar y necesidad de gestionar fallos o cambios de topología.

Una ruta estática no garantiza que el destino remoto esté realmente operativo.

## 5. Enrutamiento dinámico (3 minutos)

Los routers pueden ejecutar un protocolo para intercambiar información sobre redes alcanzables. Según el protocolo, pueden detectar cambios y recalcular rutas.

Secuencia conceptual:

1. Los routers establecen comunicación con otros routers según las reglas del protocolo.
2. Intercambian información sobre redes o topología.
3. Calculan o seleccionan rutas.
4. Instalan rutas elegidas en su tabla de enrutamiento.
5. Ante cambios, pueden actualizar las rutas.

**No significa** que todas las rutas dinámicas cambien instantáneamente ni que un protocolo garantice conectividad. Cada uno tiene sus reglas, métricas y tiempos de convergencia.

## 6. RIP y OSPF (3 minutos)

### 6.1. RIP — Routing Information Protocol

- Es un protocolo de **vector de distancia**.
- Su métrica principal es el **número de saltos**.
- En RIP, 16 saltos representa una ruta inalcanzable; el máximo utilizable es 15.
- Es conceptualmente sencillo, pero su escalabilidad y convergencia son limitadas.

**Ejemplo:** si una ruta pasa por tres routers, RIP evalúa el número de saltos, no necesariamente la capacidad de los enlaces.

### 6.2. OSPF — Open Shortest Path First

- Es un protocolo de **estado de enlace**.
- Los routers intercambian información de estado de enlace y construyen una representación de la topología de su área.
- Calculan rutas de menor costo mediante el algoritmo SPF (Dijkstra).
- Su costo puede configurarse y suele relacionarse con las características de los enlaces.

**Ejemplo:** dos caminos con diferente costo pueden producir una elección distinta de la ruta que elegiría RIP basándose solo en saltos.

| Aspecto | RIP | OSPF |
|---|---|---|
| Familia | Vector de distancia | Estado de enlace |
| Métrica | Saltos | Costo |
| Visión de red | Información de distancia anunciada por vecinos | Base de datos de estado de enlace por área |
| Uso típico | Redes pequeñas y aprendizaje | Redes empresariales y de operadores |

Ambos se utilizan principalmente **dentro de un sistema autónomo**: son ejemplos de IGP (*Interior Gateway Protocol*).

## 7. Comparación de métodos (3 minutos)

| Método | ¿Quién introduce la ruta? | ¿Se adapta automáticamente a cambios? | Uso orientativo |
|---|---|---|---|
| Conectada | Configuración IP de una interfaz activa | Cambia con el estado/configuración de interfaz | Redes locales del router |
| Estática | Administrador | No por sí sola, salvo mecanismos complementarios | Redes simples o rutas controladas |
| Dinámica | Protocolo de enrutamiento | Puede actualizar rutas según eventos y temporizadores | Redes con varios routers |

### 7.1. Transición hacia BGP

RIP y OSPF sirven para introducir cómo los routers comparten información **dentro de una organización o sistema autónomo**. Pero Internet conecta muchas redes administradas por organizaciones diferentes.

**BGP** permite intercambiar información de alcanzabilidad y aplicar políticas entre sistemas autónomos. A diferencia de RIP y OSPF, no busca simplemente minimizar saltos o costos de enlace.

En la Unidad 4 estudiaremos qué es un **sistema autónomo (AS)** y cómo se relacionan ISP, tránsito y peering.

## 8. Preguntas de comprobación

1. ¿Cuál es la diferencia entre una ruta conectada y una estática?
2. ¿Qué significa `via 10.12.0.2` en una ruta?
3. ¿Por qué una ruta estática en R1 no garantiza por sí sola comunicación con PC-C?
4. ¿Qué ventaja principal ofrece el enrutamiento dinámico ante cambios de topología?
5. ¿Qué métrica utiliza RIP?
6. ¿Qué información utiliza OSPF para calcular rutas?
7. ¿Por qué no basta con RIP u OSPF para explicar el intercambio de rutas entre proveedores de Internet?

## 9. Ejercicio de cierre

En la topología R1–R2–R3 de la sección 3, R1 necesita llegar a `10.3.0.0/24`.

1. Escribe una ruta estática apropiada para R1.
2. ¿Qué información debe tener R2 para continuar el envío hacia R3?
3. ¿Qué información necesitan R2 y R3 para que PC-C pueda responder a un equipo de `10.1.0.0/24`?
4. Si falla el enlace R2–R3, ¿qué limitación presenta la ruta estática de R1?
5. Si hubiera un camino alternativo y se ejecutara un protocolo dinámico apropiado, ¿qué podría suceder?

**Conclusión:** las tablas de rutas se alimentan mediante redes conectadas, configuración manual y protocolos dinámicos. Comprender estos mecanismos prepara el estudio de los sistemas autónomos y BGP.

## Referencias técnicas

- RFC 2453 — RIP Version 2.
- RFC 2328 — OSPF Version 2.
- RFC 4271 — A Border Gateway Protocol 4 (BGP-4).
- `man ip-route` — Linux iproute2.
