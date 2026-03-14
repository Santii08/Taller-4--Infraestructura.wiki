# 🏗️ Infraestructura RedExpress – Documento Técnico
 
*Versión final basada en el diagrama actualizado*
 
---
 
## 1. Conjunto de Recursos Físicos y Virtuales
 
### 🔹 Nube Pública (recursos virtuales)
 
- **API Gateway** — Punto de entrada para App móvil y Web.
- **Load Balancer (L7)** — Distribuye tráfico hacia los módulos centrales.
- **Prometheus** — Servicio de monitoreo de métricas técnicas (CPU, latencia, errores).
- **Grafana** — Dashboards y alertas para operación y observabilidad.
 
---
 
### 🔹 Centro de Operaciones (infraestructura física y lógica)
 
- **Servidor / Máquina virtual principal** que ejecuta:
  - Módulo de Procesamiento de Paquetes
  - Módulo de Rastreo
- **Base de Datos Centralizada** — Repositorio único de estados, rutas, entregas, usuarios y paquetes.
- **VPN Hub** — Punto central que conecta todas las regiones mediante túneles site‑to‑site.
 
---
 
### 🔹 Regiones (infraestructura híbrida local)
 
Cada región posee:
 
- **Servidor Regional** con:
  - Módulo de Rutas Local (pre‑cálculo, optimización local)
  - Módulo de Estados/Paquetes Local (buffer e ingesta local)
- **Centro de Distribución físico** con:
  - Escáneres
  - Equipos locales
  - Reporte de entradas/salidas de paquetes hacia el servidor regional
 
---
 
### 🔹 Clientes (Borde / Edge)
 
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
 
### ✔️ Despliegue Híbrido
 
Incluye:
 
- **Nube pública:** API Gateway, LB, Prometheus, Grafana.
- **Centro de operaciones:** BD, módulos centrales, VPN Hub.
- **Regiones remotas:** servidores regionales + centros de distribución.
 
---
 
## 4. Topología Básica (según tus opciones)
 
### 🎯 Topología correcta: *Cliente + Servidor + Base de Datos*
 
Esto aplica porque:
 
- **Cliente:** App y Web
- **Servidor:** módulos centrales (Paquetes/Rastreo) + servidores regionales
- **Base de Datos:** única BD centralizada
 
Tu infraestructura **no es monolítica**, **no es microservicios puros**, **no es serverless**, y aunque tiene múltiples nodos regionales, la lógica sigue un modelo clásico de:
 
> **Cliente → Servicios (Servidor) → BD Centralizada**
 
Por eso esta es la opción correcta.
 
---
 
## 5. Cómo esta infraestructura gestiona aspectos críticos
 
---
 
### 5.1 Latencia (especialmente para rastreo en tiempo real)
 
**La arquitectura reduce latencia mediante:**
 
- **Procesamiento regional:** los módulos locales reciben escaneos y estados sin esperar la comunicación con el centro.
- **Flujo claro:** App → API → LB → Módulo de Rastreo → BD → App/Web
- **VPN site‑to‑site optimizada:** el servidor regional envía lotes de datos o sincronización periódica.
 
**Monitoreo de latencia:** Prometheus mide latencias **p95/p99** en:
 
- API Gateway
- Load Balancer
- Módulo de Rastreo
- BD Centralizada
 
---
 
### 5.2 Escalabilidad (picos de Navidad)
 
La infraestructura soporta picos gracias a:
 
#### 🟦 Escalamiento horizontal en la nube
 
- API Gateway gestiona grandes volúmenes de solicitudes.
- Load Balancer reparte carga entre instancias escaladas de los módulos centrales.
 
#### 🟩 Distribución geográfica
 
Cada región maneja:
 
- Un servidor local
- Carga operacional cercana
- Eventos de centros de distribución
 
Esto evita saturar el centro operativo.
 
#### 🟧 Separación funcional
 
- **Módulo de Paquetes** (transaccional)
- **Módulo de Rastreo** (alta frecuencia)
 
Permiten escalar cada servicio según su propia demanda.
 
---
 
### 5.3 Redundancia
 
En tu arquitectura, la redundancia se maneja así:
 
- **API Gateway** → redundancia del proveedor cloud.
- **Load Balancer** → siempre HA (alta disponibilidad).
- **Regiones múltiples** → cada región opera de forma independiente.
 
**Puntos a vigilar (pero válidos según el caso):**
 
- BD centralizada = **SPOF lógico** (debe tener replicación interna al motor).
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
 
---
 
## ✔️ Documento final listo para tu wiki
 
Si quieres, también puedo generarte esta página en un **PPT resumen** o una **versión con diagramas Mermaid** para documentación.