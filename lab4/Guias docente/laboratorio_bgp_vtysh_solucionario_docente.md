# Solucionario docente — Laboratorio BGP con `vtysh`

**Versión:** configuración IP y BGP desde la consola interactiva de cada router; Linux solo para infraestructura inicial.  
**Correspondencia:** `laboratorio_bgp_vtysh_estudiantes.md`.

## Verificación previa de la Parte I y II

1. Confirmar que cada `vtysh` se conecta a **su** `zebra` y `bgpd` (namespace y pathspace correctos).
2. Confirmar que `interface veth-r1` / `interface veth-r2` aplican direcciones al kernel, y que `no shutdown` activa el enlace en la versión de FRR del aula.
3. Confirmar `show ip route` y conectividad desde la CLI; algunas versiones no incluyen `ping` en `vtysh`.
4. Confirmar `show bgp summary` con `Established` y los `/32` remotos.
5. Confirmar que los archivos `bgpd.conf` y `zebra.conf` y los sockets no colisionan entre routers.
6. Si el laboratorio no funciona con la versión instalada, adaptar el *setup* **antes de la clase**; no exigir a los alumnos comandos que la compilación no soporte.

## Respuestas de los diez ejercicios

### 1. Direccionamiento y máscara
Red `10.0.12.0/30`; máscara `255.255.255.252`; hosts `10.0.12.1` y `10.0.12.2`; broadcast `10.0.12.3`. Los dos extremos están en la misma red directamente conectada.

### 2. Rutas conectadas
Cada router debe tener la ruta conectada `10.0.12.0/30` y su loopback `/32`. La comunicación al vecino se produce mediante la interfaz directamente conectada; no depende de BGP.

### 3. Vecindad eBGP
R1 usa AS 65001, vecino `10.0.12.2` AS 65002. R2 usa AS 65002, vecino `10.0.12.1` AS 65001. `Established` indica sesión negociada y capaz de intercambiar UPDATE, pero no garantiza que haya rutas útiles.

### 4. Anuncios
R1 origina `192.0.2.1/32` y aprende `198.51.100.1/32`; R2 origina `198.51.100.1/32` y aprende `192.0.2.1/32`. Una sesión puede existir sin anuncios.

### 5. Atributos
R2 recibe `192.0.2.1/32` con `AS_PATH` que incluye `65001` y `NEXT_HOP` esperado `10.0.12.1`. R1 recibe `198.51.100.1/32` con `AS_PATH` que incluye `65002` y `NEXT_HOP` esperado `10.0.12.2`. AS_PATH describe AS atravesados, no routers físicos.

### 6. Tabla BGP y tabla de reenvío
Si el anuncio es válido y `zebra` opera correctamente, R2 debería instalar `192.0.2.1/32` vía `10.0.12.1`. Una ruta puede no instalarse por políticas, siguiente salto no resoluble o alternativa preferida. El ping debe funcionar con ruta de ida y vuelta.

### 7. Retiro y restauración
`no network` hace que R1 deje de originar el prefijo; R2 debe procesar el retiro. La sesión normalmente sigue `Established`. Al restaurar `network`, reaparece el prefijo.

### 8. Segundo prefijo
R2 debería conocer dos prefijos de R1: `192.0.2.1/32` y `192.0.2.2/32`. Con `bgp network import-check` habilitado, `network` exige que exista una ruta exacta en la tabla de rutas.

### 9. Filtro inbound
R2 acepta `192.0.2.1/32` y rechaza `192.0.2.2/32`. La sesión puede seguir establecida; el filtro afecta a prefijos, no a TCP. Tras retirar el filtro y actualizar rutas, deben reaparecer los dos anuncios.

### 10. Error de configuración BGP
Al borrar la definición del vecino en R2, se interrumpe la sesión y se pierden las rutas aprendidas de ese vecino tras el procesamiento correspondiente. La red `10.0.12.0/30` puede seguir funcionando, pues no se tocó el enlace ni su direccionamiento. Restaurar el vecino y verificar activación IPv4 y sesión `Established`. El resultado exacto depende de la versión y de si se preservan ajustes del vecino.

## Rúbrica sugerida

| Área | Puntos |
|---|---:|
| Topología y direccionamiento | 20 |
| Configuración interactiva de BGP | 20 |
| Interpretación de tablas y atributos | 25 |
| Retiro, filtro y diagnóstico | 25 |
| Evidencias y conclusiones | 10 |
| **Total** | **100** |

## Criterios didácticos

- El alumno debe **entrar al router y usar `configure terminal`**, no ejecutar todas las configuraciones con `sudo vtysh -c ...` desde Linux.
- Distinguir entre creación de infraestructura Linux (namespaces y `veth`) y configuración de routers (interfaces IP, vecinos y anuncios desde `vtysh`).
- No atribuir fallas de enlace a BGP ni confundir sesión establecida con instalación de rutas.
- Una topología de solo dos routers no demuestra comparación entre rutas alternativas; para eso haría falta ampliar el laboratorio.

## Advertencia técnica

Esta versión no está validada mediante ejecución real en WSL2. En particular, verificar en el entorno de clase la disponibilidad de `interface`, `no shutdown`, `ping`, `vtysh -N`, sockets por pathspace y aplicación de direcciones por `zebra`. Corregir las instrucciones según la versión instalada antes de distribuir.
