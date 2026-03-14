
![Caso base de la infraestructura de RedExpress](https://github.com/user-attachments/assets/514c2994-f53a-4837-8eeb-da461222bca9)

# Infraestructura RedExpress – Documento Técnico
 
## 1. Conjunto de Recursos Físicos y Virtuales
 
###  Nube Pública (recursos virtuales)
 
- **API Gateway** — Punto de entrada para App móvil y Web.
- **Load Balancer** — Distribuye tráfico hacia los módulos centrales.
- **Prometheus** — Servicio de monitoreo de métricas técnicas (CPU, latencia, errores).
- **Grafana** — Dashboards y alertas para operación y observabilidad.
 
---
 
###  Centro de Operaciones (infraestructura física y lógica)
 
- **Servidor** que ejecuta:
  - Módulo de Procesamiento de Paquetes
  - Módulo de Rastreo
- **Base de Datos Centralizada** — Repositorio único de estados, rutas, entregas, usuarios y paquetes.
- **VPN Hub** — Punto central que conecta todas las regiones mediante túneles site‑to‑site.
 
---
 
###  Regiones (infraestructura híbrida local)
 
Cada región posee:
 
- **Servidor Regional** con:
  - Módulo de Rutas Local (pre‑cálculo, optimización local)
  - Módulo de Estados/Paquetes Local (buffer e ingesta local)
- **Centro de Distribución físico** con:
  - Escáneres
  - Equipos locales
  - Reporte de entradas/salidas de paquetes hacia el servidor regional
 
---
 
###  Clientes (Borde)
 
- **App móvil** de mensajeros (Android/iOS)
- **Aplicación Web** de usuarios/operaciones
 
---
 
## 2. Capas de la Infraestructura
 
| Capa | Componentes incluidos |
|---|---|
| Capa de Acceso / Cliente | App móvil, Web |
| Capa de Ingreso / Red | API Gateway, Load Balancer |
| Capa de Servicios Centrales | Módulo de Paquetes, Módulo de Rastreo |
| Capa de Datos | Base de Datos Centralizada |
| Capa Regional (Edge computing) | Servidores regionales, módulos locales, centros de distribución |
| Capa de Observabilidad | Prometheus, Grafana |
 
---
 
## 3. Tipo de Despliegue
 
### Despliegue Híbrido
 
Incluye:
 
- **Nube pública:** API Gateway, LB, Prometheus, Grafana.
- **Centro de operaciones:** BD, módulos centrales, VPN Hub.
- **Regiones remotas:** servidores regionales + centros de distribución.
 
---
 
## 4. Topología Básica
 
### *Cliente + Servidor + Base de Datos*
 
Esto aplica porque:
 
- **Cliente:** App y Web
- **Servidor:** módulos centrales (Paquetes/Rastreo) + servidores regionales
- **Base de Datos:** única BD centralizada
  
---
 
## 5. Cómo esta infraestructura gestiona aspectos críticos
 
---
 
### 5.1 Latencia (especialmente para rastreo en tiempo real)
 
**La arquitectura reduce latencia mediante:**
 
- **Procesamiento regional:** los módulos locales reciben escaneos y estados sin esperar la comunicación con el centro.
- **Flujo claro:** App → API → LB → Módulo de Rastreo → BD → App/Web
- **VPN site‑to‑site optimizada:** el servidor regional envía lotes de datos o sincronización periódica.
 
**Monitoreo de latencia:** Prometheus mide latencias en:
 
- API Gateway
- Load Balancer
- Módulo de Rastreo
- BD Centralizada
 
---
 
### 5.2 Escalabilidad (picos de Navidad)
 
La infraestructura soporta picos gracias a:
 
####  Escalamiento horizontal en la nube
 
- API Gateway gestiona grandes volúmenes de solicitudes.
- Load Balancer reparte carga entre instancias escaladas de los módulos centrales.
 
####  Distribución geográfica
 
Cada región maneja:
 
- Un servidor local
- Carga operacional cercana
- Eventos de centros de distribución
 
Esto evita saturar el centro operativo.
 
####  Separación funcional
 
- **Módulo de Paquetes** (transaccional)
- **Módulo de Rastreo** (alta frecuencia)
 
Permiten escalar cada servicio según su propia demanda.
 
---
 
### 5.3 Redundancia

 
- **API Gateway** → redundancia del proveedor cloud.
- **Load Balancer** → siempre HA (alta disponibilidad).
- **Regiones múltiples** → cada región opera de forma independiente.
 
**Puntos a vigilar**
 
- BD centralizada = **SPOF lógico** ( no protege contra desastres a nivel de sitio).
- VPN Hub = punto único de conexión hacia regiones.
 
---
 
### 5.4 Disponibilidad
 
La disponibilidad se logra mediante:
 
- **Servicios de entrada administrados** (API GW y LB)
- **Distribución regional del procesamiento**
- **Monitoreo continuo** con alertas en tiempo real
- **Separación de responsabilidades por módulo** (evita falla total si un servicio se degrada)
 
---
 
## 6. Flujo Global Resumido
 
### Clientes → Nube → Centro → Regiones
 
1. **App/Web → API Gateway → Load Balancer**
2. LB distribuye hacia:
   - Módulo de Paquetes
   - Módulo de Rastreo
3. Módulos centrales consultan/actualizan la **BD centralizada**
4. Respuesta vuelve al cliente vía LB → API Gateway
5. Regiones envían datos por **VPN site‑to‑site**
6. Módulos regionales procesan y sincronizan con los módulos centrales
7. Centros de distribución reportan al servidor regional

# 7. Bloque de Monitoring (Prometheus + Grafana)
 
Prometheus y Grafana recopilan métricas clave de rendimiento, disponibilidad, fallos y tráfico, usando líneas punteadas unidireccionales hacia cada recurso crítico.
 
---
 
## 7.1 Componentes monitoreados
 
> Todos aparecen en el diagrama con punta punteada.
 
| Componente | ¿Qué se monitorea? |
|---|---|
| API Gateway | Latencia de entrada, intentos fallidos, throughput, errores 4xx/5xx |
| Load Balancer | Distribución de carga, latencia, saturación, errores de backend |
| Módulo de Paquetes (central) | Latencia por operación, colas, errores lógicos |
| Módulo de Rastreo (central) | Frecuencia de eventos, retrasos de ingesta, fallos |
| BD Centralizada | Tiempo de consulta, locks, IOPS, saturación |
| VPN Hub | Latencia por túnel, pérdida de paquetes, desconexiones |
| Servidores Regionales | CPU/RAM, tiempo de respuesta de módulos locales |
| Centros de Distribución | Frecuencia y retraso de eventos (si exponen métricas) |
 
---
 
## 7.2 Tipos de métricas recolectadas
 
- **Rendimiento:** p95/p99, throughput, tiempo de consulta
- **Disponibilidad:** health checks, tiempo de actividad
- **Errores:** 4xx, 5xx, timeouts
- **Infraestructura:** CPU, RAM,saturación de red
- **VPN:** latencia por túnel, pérdida de paquetes
- **Aplicación:** eventos de rastreo por segundo, cargas por región
 
**Alertas configuradas en Grafana:**
 
- Caída de VPN
- Latencia anormal en BD
- Cola de eventos en rastreo
- Saturación del LB
 
---
 
# 8. ⚠️ Tabla de Problemas y Riesgos Detectados

Estos son los problemas exactos que tu arquitectura —y el caso académico— deben diagnosticar:

| Riesgo / Problema | Descripción | Impacto | Mitigación recomendada |
|---|---|---|---|
| BD centralizada (SPOF lógico / sin protección ante desastres de sitio) | La arquitectura exige una única base de datos centralizada. Aunque puede tener HA dentro del mismo clúster, no protege contra la caída total del centro de operaciones (incendio, corte eléctrico, desastre físico). | Interrupción total del servicio si el sitio físico falla. Pérdida temporal de datos, latencias altas en picos, riesgo operativo crítico en temporadas como Navidad. | Replica síncrona o asíncrona en otro sitio, réplica caliente, DRP, failover cross‑region, lectura regional (read replicas). |
| VPN Hub como cuello de botella | Todo tráfico región↔centro pasa por un único punto | Afecta rastreo, rutas y sincronización | Redundancia del túnel, balanceo múltiple, monitoreo |
| Sobrecarga del Módulo de Rastreo en picos | Rastreo tiene mucha más frecuencia que paquetes | Latencia en actualizaciones en tiempo real | Escalamiento horizontal detrás del LB |
| Saturación en API Gateway o LB | Picos de Navidad pueden sobrecargar entrada | Caída o lentitud general | Autoescalado, pruebas de carga |
| Dependencia fuerte de la BD para cada operación | Todos los módulos requieren lectura/escritura | Tiempos altos en picos | Cacheo, colas, optimización de queries |
| Latencia interregional | VPN afecta sincronización desde regiones lejanas | Desalineación de estados, retraso de eventos | Procesamiento regional (ya implementado), buffers |
| Centros de distribución sin redundancia operativa | Si un CD falla, región opera con retrasos | Operación manual, backlog | Monitoreo CD↔servidor regional |
 