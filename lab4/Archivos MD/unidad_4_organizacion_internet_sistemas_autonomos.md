# Unidad 4 — Organización de Internet y sistemas autónomos

**Curso:** Fundamentos de enrutamiento IP y protocolo BGP  
**Duración sugerida:** 20 minutos  
**Nivel:** Introductorio  
**Modalidad:** Exposición con preguntas y ejercicio breve

## Objetivo

Explicar cómo se interconectan redes administradas por organizaciones diferentes, qué es un sistema autónomo (AS), cómo se identifica mediante un ASN y por qué se requiere un protocolo de enrutamiento entre sistemas autónomos.

## 1. Internet: una red de redes (3 min)

Internet no es una única red administrada centralmente. Es un conjunto de redes operadas por proveedores, empresas, universidades, gobiernos y otros actores que acuerdan interconectarse.

- **Red local:** conecta equipos dentro de una organización o sede.
- **ISP:** proveedor que ofrece conectividad a clientes.
- **Operador de tránsito:** ofrece acceso a destinos que no están directamente conectados al cliente.
- **Red de contenidos:** puede operar infraestructura propia y conectarse directamente a otras redes.

**Idea clave:** un paquete puede cruzar redes de varias organizaciones para llegar a su destino.

## 2. ¿Qué es un sistema autónomo? (4 min)

Un **sistema autónomo (AS)** es un conjunto de redes IP y routers que, para fines de enrutamiento entre dominios, se presenta bajo una política de enrutamiento definida. No equivale necesariamente a una empresa ni a un ISP: una organización puede operar varios AS, y universidades o redes de contenido también pueden administrar uno.

Cada AS puede decidir, mediante sus políticas, qué prefijos anunciar, a qué vecinos anunciarlos y qué rutas aceptar o preferir.

### Ejemplo conceptual

```text
Red A (AS 65001) ---- Red B (AS 65002) ---- Red C (AS 65003)
  10.1.0.0/24          tránsito              10.3.0.0/24
```

*Los ASN y prefijos de este esquema son de laboratorio; no representan anuncios públicos reales.*

Si A desea alcanzar un prefijo de C, necesita información de alcanzabilidad que pueda atravesar B, además de conectividad y políticas que lo permitan.

## 3. ASN: identificadores de sistemas autónomos (3 min)

Un **ASN** (Autonomous System Number) identifica un AS en el enrutamiento interdominio. BGP utiliza ASN, entre otras cosas, para identificar vecinos y construir el atributo **AS_PATH**.

- Hay ASN de **16 y 32 bits** en el formato actual de BGP.
- Rangos privados: **64512–65534** y **4200000000–4294967294**.
- Los ASN públicos se asignan mediante el sistema de registros de Internet; en América Latina interviene **LACNIC**.
- Un ASN privado sirve para laboratorios y ciertos escenarios privados; no debe propagarse como si identificara un AS público en Internet.

**Nota:** los ASN 65001, 65002 y 65003 de nuestro laboratorio son privados.

## 4. Tránsito, peering e IXP (4 min)

**Tránsito IP:** una red paga a otra para obtener alcance hacia destinos de Internet, sujeto al servicio contratado.  
**Peering:** dos redes intercambian directamente tráfico hacia sus propias redes y, según el acuerdo, las de sus clientes; no implica ofrecer tránsito completo. Puede ser gratuito o remunerado.  
**IXP (Internet Exchange Point):** infraestructura donde varias redes pueden interconectarse e intercambiar tráfico mediante acuerdos de peering. Un IXP no es, por sí mismo, un proveedor universal de tránsito.

### Ejemplo ilustrativo relacionado con Bolivia

Un ISP boliviano podría contratar tránsito internacional y, al mismo tiempo, intercambiar tráfico local con otras redes mediante acuerdos de peering. Son relaciones distintas y pueden coexistir. No se presupone aquí ninguna relación comercial concreta entre operadores reales.

**Pregunta para pensar:** ¿por qué puede convenir intercambiar tráfico localmente en vez de enviarlo por una ruta internacional?

## 5. Enrutamiento interno y externo (3 min)

- **IGP (Interior Gateway Protocol):** se utiliza dentro de un dominio de enrutamiento; ejemplos: OSPF e IS-IS. Ayuda a calcular caminos internos.
- **EGP (Exterior Gateway Protocol):** categoría de protocolos para intercambio de rutas entre dominios; **BGP** es el protocolo utilizado para el enrutamiento interdominio de Internet. No confundir la categoría EGP con el antiguo protocolo llamado EGP.
- **eBGP:** sesión BGP entre routers de AS diferentes.
- **iBGP:** sesión BGP entre routers del mismo AS. Aunque usa BGP, no reemplaza automáticamente a un IGP para la conectividad interna.

**Distinción:** IGP suele priorizar conectividad y métricas internas; BGP permite aplicar políticas entre dominios administrativos.

## 6. ¿Por qué Internet necesita BGP? (3 min)

Los routers de AS diferentes necesitan intercambiar información sobre **qué prefijos IP son alcanzables** y mediante qué vecinos. No necesitan conocer todos los enlaces internos de las redes remotas.

BGP permite anunciar y retirar prefijos y aplicar políticas a las rutas recibidas y anunciadas. La existencia de una ruta BGP no garantiza por sí sola conectividad: también deben funcionar el siguiente salto, el plano de datos y las políticas aplicables.

### Puente hacia la Unidad 5

¿Cómo acuerdan dos routers de sistemas autónomos distintos intercambiar anuncios de prefijos y cómo saben que la sesión está funcionando? En la siguiente unidad veremos vecinos BGP, TCP 179, establecimiento de sesión y mensajes.

---

## Preguntas de comprobación

1. ¿Por qué decimos que Internet es una «red de redes»?
2. ¿Un AS es siempre equivalente a un ISP? Explica.
3. ¿Qué es un ASN y para qué lo utiliza BGP?
4. ¿Por qué usamos ASN 65001 y 65002 en el laboratorio?
5. ¿Qué diferencia hay entre tránsito IP y peering?
6. ¿Un IXP entrega automáticamente acceso a todo Internet? ¿Por qué?
7. ¿Qué diferencia conceptual existe entre un IGP y BGP?
8. ¿Qué diferencia hay entre eBGP e iBGP?

## Ejercicio de cierre

Considera esta topología conceptual:

```text
AS 65001 (A) -------- AS 65002 (B) -------- AS 65003 (C)
Prefijo A: 10.1.0.0/24                      Prefijo C: 10.3.0.0/24
```

Supón que B acepta y propaga anuncios entre A y C, y que existe conectividad adecuada.

1. ¿Cuántos sistemas autónomos aparecen?
2. ¿Qué AS está directamente conectado con ambos extremos?
3. ¿Necesita A conocer todos los routers internos de C para aprender que 10.3.0.0/24 es alcanzable?
4. ¿Qué tipo de sesiones BGP existirían entre A–B y B–C?
5. Si B deja de anunciar a A el prefijo de C y A no tiene otra ruta, ¿qué efecto esperas en A?

**Cierre:** el siguiente paso será observar en FRRouting cómo dos routers de AS distintos establecen una sesión eBGP e intercambian prefijos.
