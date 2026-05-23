# Taller 7: Integración de Vistas de Arquitectura
## FarmApp
 
**Curso:** AREM — Arquitectura Empresarial  
**Universidad:** Universidad de La Sabana  
**Año:** 2026
 
## 1. Introducción
 
El presente documento integra todas las vistas arquitectónicas desarrolladas a lo largo del curso.
 
Las cinco vistas integradas son: **Negocio, Información, Aplicaciones, Infraestructura y Seguridad**. Se identifican las vistas, se analizan y se clarifica su relación.
 
## 2. Caso Base de Referencia: FarmApp
 
### 2.1 Descripción del sistema
 
FarmApp es una cadena nacional de farmacias con e-commerce integrado a su red de puntos físicos. La plataforma permite a los clientes realizar pedidos de medicamentos, consultar disponibilidad, recibir recomendaciones personalizadas y hacer pagos digitales. Internamente se sincronizan sistemas como el POS, el CRM, el inventario y el sistema de logística de entrega.
 
### 2.2 Vistas integradas de FarmApp

<img width="1677" height="931" alt="Diagrama de arquitectura de OutSystems (1)" src="https://github.com/user-attachments/assets/7e9905cc-c9d3-4319-b660-d3cb60f9132b" />

### 2.3 Cómo se conectan las vistas en FarmApp
#### tabla 1 (Contenido de cada capa)
| Capa | Contiene |
|---|---|
| **V1 · Negocio** | Contiene los procesos y capacidades que FarmApp ofrece al cliente y al negocio: Compra en línea, Prescripción médica, Despacho y entrega, Promociones personalizadas y Pago digital. Representa el QUÉ hace el negocio. |
| **V2 · Información** | Contiene las entidades de datos que el negocio manipula: Cliente, Producto/Medicamento, Pedido, Descuento/Promoción, Historial de compra e Inventario. Representa el CON QUÉ datos opera el sistema. |
| **V3 · Aplicaciones** | Contiene los sistemas de software que ejecutan los procesos: App móvil, Plataforma e-commerce (web), Sistema POS(point of sale), CRM(gestor de relaciones con el cliente) de clientes, Sistema de logística y Motor de recomendaciones. Representa el CÓMO se ejecutan los procesos. |
| **V4 · Infraestructura** | Contiene los componentes físicos y cloud que soportan las aplicaciones: Servidores regionales, Nube híbrida (AWS/Azure), BD replicada multi-región, CDN(content delivery network) para app/web y Red de entrega logística. Representa el DÓNDE corren las aplicaciones. |
| **V5 · Seguridad** | Contiene los controles y marcos normativos que protegen el sistema: Control de acceso por rol, Cifrado de datos personales, Monitoreo de fraude, PCI-DSS(Estándar de Seguridad de Datos para la Industria de Tarjetas de Pago), Ley 1581(Ley colombiana de Protección de Datos Personales) y Habeas Data( garantiza a cada persona el control sobre su información personal) histórico de compra. Representa el BAJO QUÉ restricciones opera todo el sistema. |

#### tabla 2 ( Relaciones entre capas)
| Relación | Justificación |
|---|---|
| **V1 → V2** | Los procesos de negocio generan y consumen entidades de datos. La compra en línea crea un Pedido; el despacho descuenta Inventario; las promociones leen el Historial de compra del Cliente. Sin las entidades de V2, los procesos de V1 no tienen materia prima sobre qué operar. |
| **V2 → V1** | Las entidades de datos retroalimentan al negocio. El estado de un Pedido determina si el proceso de Despacho puede continuar; la disponibilidad en Inventario habilita o bloquea una Compra en línea; el Historial de compra activa el proceso de Promociones personalizadas. |
| **V2 → V3** | Las aplicaciones son las responsables de persistir, consultar y transformar las entidades. El CRM es dueño de la entidad Cliente; el POS escribe en Inventario y Pedido; el Motor de recomendaciones lee Historial de compra para generar Descuentos. Sin las aplicaciones de V3, los datos de V2 no tienen sistema que los gestione. |
| **V3 → V2** | Las aplicaciones escriben y actualizan las entidades de datos en tiempo real. La App móvil crea Pedidos; el POS actualiza Inventario tras cada venta física; el Motor de recomendaciones genera nuevas entidades de Descuento/Promoción. Las aplicaciones son la fuente de cambio sobre los datos. |
| **V3 → V4** | Las aplicaciones requieren infraestructura para desplegarse y ejecutarse. La App móvil y el e-commerce se sirven desde el CDN y corren en la Nube híbrida; el POS opera en Servidores regionales; el CRM y el Motor de recomendaciones consumen la BD replicada multi-región. Sin V4, las aplicaciones de V3 no tienen dónde correr. |
| **V4 → V3** | La infraestructura condiciona el comportamiento de las aplicaciones. La latencia de los Servidores regionales afecta la velocidad del POS; la disponibilidad de la BD replicada determina si el CRM puede consultar datos en tiempo real; el CDN define la experiencia de carga de la App móvil y el e-commerce. |
| **V4 → V5** | La infraestructura expone superficies de ataque que deben ser cubiertas por controles de seguridad. La BD replicada multi-región expone datos personales que requieren cifrado; la Nube híbrida expone accesos que requieren control por rol; el CDN expone tráfico que debe ser monitoreado para detectar fraude. |
| **V5 → V4** | Los controles de seguridad imponen configuraciones obligatorias sobre la infraestructura. PCI-DSS exige segmentación de red y logs de auditoría en servidores y nube; la Ley 1581 obliga a configurar políticas de retención y eliminación en la BD replicada; el Monitoreo de fraude despliega agentes WAF/SIEM dentro de la Nube híbrida y el CDN; el Cifrado de datos personales determina qué algoritmos y certificados se instalan en la infraestructura. |
 