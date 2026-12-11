# Unidad 3 — Solucionario del docente

**Curso:** Fundamentos de enrutamiento IP y protocolo BGP  
**Uso:** Respuestas a las preguntas del material del estudiante, con notas didácticas.

## Pregunta de la sección 3

**¿Cómo puede aprender R1 una ruta hacia la red de PC-C?**

Puede recibir una ruta estática configurada por el administrador, por ejemplo `10.3.0.0/24 via 10.12.0.2`, o aprender una ruta mediante un protocolo dinámico que opere entre los routers. La ruta conectada a R3 no aparece automáticamente en R1 por el solo hecho de existir en otra parte de la topología.

## Sección 8 — Preguntas de comprobación

### 1. ¿Cuál es la diferencia entre una ruta conectada y una estática?
Una ruta conectada se deriva de la configuración IP y estado de una interfaz local. Una ruta estática la introduce explícitamente el administrador para indicar un destino y su salida o siguiente salto. Ambas pueden estar presentes en la tabla de enrutamiento, pero tienen orígenes distintos.

### 2. ¿Qué significa `via 10.12.0.2` en una ruta?
Que `10.12.0.2` es la dirección IP del **siguiente salto**, normalmente un router vecino alcanzable. No significa que sea el destino final del paquete.

### 3. ¿Por qué una ruta estática en R1 no garantiza por sí sola comunicación con PC-C?
Porque R2 debe poder continuar hacia R3, R3 debe alcanzar PC-C, y debe existir una ruta de retorno hacia la red de origen. También deben funcionar los enlaces, las interfaces y las políticas de filtrado.

### 4. ¿Qué ventaja principal ofrece el enrutamiento dinámico ante cambios de topología?
Puede actualizar información de rutas y seleccionar nuevos caminos según el protocolo, si existen alternativas y las condiciones de convergencia se cumplen. No garantiza una recuperación instantánea.

### 5. ¿Qué métrica utiliza RIP?
El número de **saltos**. RIP admite hasta 15 saltos como ruta alcanzable; 16 significa inalcanzable.

### 6. ¿Qué información utiliza OSPF para calcular rutas?
La información de **estado de enlace** intercambiada entre routers, que forma una base de datos de topología por área. Aplica SPF (Dijkstra) para calcular caminos de menor costo.

### 7. ¿Por qué no basta con RIP u OSPF para explicar el intercambio de rutas entre proveedores de Internet?
Porque son IGP orientados al enrutamiento dentro de un sistema autónomo. Entre organizaciones independientes se necesitan políticas de intercambio de alcanzabilidad y control de rutas; BGP es el protocolo estándar utilizado para ese propósito.

## Sección 9 — Ejercicio de cierre

### 1. Escribe una ruta estática apropiada para R1
```bash
sudo ip route add 10.3.0.0/24 via 10.12.0.2
```
Se supone que R1 tiene `10.12.0.1/30` en el enlace hacia R2 y que el siguiente salto es alcanzable. En FRRouting, la sintaxis y el contexto de configuración son distintos.

### 2. ¿Qué información debe tener R2 para continuar el envío hacia R3?
Una ruta hacia `10.3.0.0/24`, por ejemplo mediante `10.23.0.2` como siguiente salto, además de la conectividad del enlace `10.23.0.0/30`. R3 tiene `10.3.0.0/24` directamente conectada.

### 3. ¿Qué información necesitan R2 y R3 para que PC-C pueda responder?
R3 debe conocer una ruta hacia `10.1.0.0/24` a través de R2 (`10.23.0.1`), y R2 una ruta hacia `10.1.0.0/24` a través de R1 (`10.12.0.1`). PC-C debe usar el gateway `10.3.0.1`. También deben existir rutas de ida y condiciones operativas de enlace.

### 4. Si falla R2–R3, ¿qué limitación presenta la ruta estática de R1?
La ruta configurada manualmente en R1 no conoce por sí sola el fallo remoto. Puede seguir enviando tráfico a R2 aunque R2 ya no pueda alcanzar R3. La detección y retirada de la ruta puede requerir intervención o mecanismos adicionales.

### 5. Si hubiera un camino alternativo y un protocolo dinámico apropiado, ¿qué podría suceder?
Los routers podrían detectar el cambio, recalcular la ruta y utilizar el camino alternativo. El resultado depende del protocolo, la topología, sus temporizadores y la existencia de una ruta válida.

## Observaciones didácticas

- **Conectada no equivale a dinámica:** el estado de una interfaz puede hacer que aparezca o desaparezca una ruta conectada, pero no la convierte en un protocolo de intercambio de rutas.
- **Estática no equivale a permanente:** puede dejar de instalarse si su siguiente salto deja de ser resoluble; aun así, no detecta necesariamente fallos remotos.
- **OSPF no es BGP:** OSPF optimiza costos internos; BGP se orienta al intercambio de prefijos y políticas entre sistemas autónomos, aunque también existe iBGP dentro de un AS.
- **RIP:** usarlo como referencia conceptual, no como recomendación para redes modernas extensas.
- **No confundir** el protocolo que aprende rutas con el mecanismo que reenvía cada paquete.

## Pregunta puente a la Unidad 4

**Si dos proveedores independientes quieren intercambiar rutas, ¿cómo identifican sus respectivas redes administrativas y acuerdan qué anunciar?**

**Respuesta orientativa:** Internet se organiza en sistemas autónomos, identificados mediante ASN. El intercambio de rutas entre ellos utiliza principalmente BGP y políticas de enrutamiento. Esto conduce a la Unidad 4: Organización de Internet.
