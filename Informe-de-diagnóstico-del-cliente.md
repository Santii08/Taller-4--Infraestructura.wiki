# Mapa de Infraestructura y Diagnóstico Técnico
## Sistema de Gestión de Encuestas Académicas
 
**Curso:** AREM — Arquitectura Empresarial  
**Universidad:** Universidad de La Sabana  
**Año:** 2025
 
---
 
## 1. Introducción
 
El presente informe documenta el mapa de infraestructura tecnológica del sistema actual de gestión de encuestas académicas, e identifica las debilidades, cuellos de botella y oportunidades de mejora desde una perspectiva técnica. El análisis toma como base el proceso real levantado con la Directiva (Johana), el modelado ERD y los diagramas de flujo construidos en etapas anteriores del proyecto.
 
El sistema analizado no es un sistema tecnológico centralizado, sino un **proceso híbrido** que combina una plataforma de encuestas (gestionada por el Proveedor), herramientas de ofimática (Excel), canales de comunicación institucionales (Microsoft Teams y correo electrónico) y trabajo manual intensivo por parte de la Directiva.
 
---
 
## 2. Mapa de Infraestructura Tecnológica

 
![Airbrush-IMAGE-ENHANCER-1773464188069-1773464188069](https://github.com/user-attachments/assets/98361e6e-5350-4f66-bdce-df4450fd3e56)

anexo del link: https://miro.com/app/board/uXjVGxmCZCk=/?share_link_id=314256743289

### 2.1 Componentes identificados
 
El sistema se compone de cuatro zonas funcionales con los siguientes componentes tecnológicos:
 
**Zona 1 — Proveedor (Sistema Externo)**
 
El Proveedor opera una plataforma de encuestas de tipo SaaS o sistema institucional que centraliza las respuestas de los profesores. Esta plataforma cuenta con una base de datos que almacena el estado de respuesta, los datos de los profesores y las carreras. Un módulo de reportes permite exportar los resultados en formato Excel. Sin embargo, este módulo genera únicamente un **reporte consolidado** que agrupa todos los programas sin segmentación por carrera.
 
**Zona 2 — Directiva**
 
La Directiva opera desde un equipo personal (PC o laptop) con sistema operativo Windows, utilizando Microsoft Excel como herramienta principal de procesamiento y Microsoft Teams u Outlook como canales de comunicación. No existe ningún software especializado ni automatización en este nivel: el procesamiento es completamente manual.
 
**Zona 3 — Canal de Distribución**
 
El canal de distribución está compuesto por correo electrónico institucional, Microsoft Teams y carpetas organizadas manualmente en OneDrive o SharePoint por facultad. Los archivos Excel individuales creados por la Directiva se depositan en estas carpetas y se comparten con cada Director de Programa mediante un enlace o adjunto. Microsoft Teams también se utiliza para enviar recordatorios a los profesores con el enlace de la encuesta, aunque este envío no está completamente automatizado.
 
**Zona 4 — Receptores**
 
Los receptores finales son los Directores de Programa (que reciben el Excel filtrado por carrera) y los Profesores de planta y cátedra (que reciben recordatorios por Teams con el enlace para completar la encuesta). Ninguno de estos actores tiene acceso directo a la plataforma del Proveedor ni a un panel de consulta en tiempo real sobre el estado de las encuestas de su programa.
 
### 2.2 Flujos de datos identificados
 
| Flujo | Origen | Destino | Medio | Tipo |
|---|---|---|---|---|
| Reporte consolidado | Plataforma Proveedor | Directiva | Excel .xlsx por correo | Manual |
| Filtrado por carrera | Directiva | Archivo Excel individual | Excel (copiar/filtrar) | Manual |
| Envío a Director | Directiva | Director de Programa | Email / Teams | Manual |
| Recordatorio encuesta | Directiva / Teams | Profesor planta y cátedra | Teams (link) | Semi-manual |
| Respuesta encuesta | Profesor | Plataforma Proveedor | Web (navegador) | Automático |
 
---
 
## 3. Diagnóstico Técnico
 
### 3.1 Cuellos de Botella
 
**CB-01 · Reporte no segmentado en el origen**
El cuello de botella más crítico del sistema ocurre en el módulo de reportes del Proveedor. El sistema genera un único archivo consolidado con la información de todos los programas, sin ofrecer la posibilidad de filtrar o exportar por carrera. Esto obliga a la Directiva a asumir esa responsabilidad de forma manual, multiplicando el tiempo de procesamiento por el número de carreras.
 
**CB-02 · Ciclo manual repetido N veces**
El proceso de filtrado, creación del Excel y envío se repite una vez por cada programa académico. Si la institución tiene 15 carreras, la Directiva debe ejecutar este ciclo 15 veces de forma secuencial. Este proceso escala de forma lineal con el número de programas, sin ningún mecanismo de paralelización o automatización.
 
**CB-03 · Punto único de falla humano**
Todo el procesamiento y distribución depende exclusivamente de la disponibilidad y capacidad de la Directiva. Si ella no está disponible (enfermedad, vacaciones, sobrecarga), el proceso se detiene completamente. No existe un proceso de respaldo ni documentación que permita a otro actor asumir la tarea.
 
**CB-04 · Ausencia de integración entre sistemas**
La plataforma del Proveedor, Microsoft Teams y el correo institucional no tienen ninguna integración técnica. No existe una API, webhook ni conector que permita que el reporte generado por el Proveedor fluya automáticamente hacia los canales de distribución. Cada transferencia de información entre sistemas requiere intervención manual de la Directiva.
 
**CB-05 · Recordatorios semi-manuales**
El envío de recordatorios por Teams a los profesores que no han respondido la encuesta no está completamente automatizado. En algunos casos, la Directiva debe identificar manualmente quiénes no han respondido y enviar el mensaje con el enlace, proceso que debería ejecutarse de forma automática por el sistema.
 
### 3.2 Debilidades Técnicas
 
**DT-01 · Excel como único medio de entrega**
El archivo Excel no es un canal de distribución robusto. No tiene control de versiones, puede modificarse accidentalmente, no garantiza que el receptor lo haya abierto y no registra ningún tipo de confirmación de lectura. Su uso como medio principal de entrega de información crítica es una debilidad técnica significativa.
 
**DT-02 · Sin trazabilidad de entregas**
No existe ningún registro técnico que confirme que todos los directores recibieron su reporte. Si un email no llega o un archivo se pierde, no hay mecanismo que detecte el problema. La trazabilidad es completamente dependiente de la memoria y el seguimiento manual de la Directiva.
 
**DT-03 · Datos duplicados manualmente**
Los datos que existen en la base de datos del Proveedor son copiados manualmente al Excel individual de cada director. Esta duplicación introduce el riesgo de errores tipográficos, datos desactualizados y pérdida de integridad referencial entre la fuente original y el archivo distribuido.
 
**DT-04 · Sin portal de consulta en tiempo real**
Los Directores de Programa no tienen acceso a ninguna interfaz que les permita consultar el estado de las encuestas de su programa en tiempo real. Dependen exclusivamente del Excel que reciben, que puede estar desactualizado desde el momento de su envío.
 
**DT-05 · Sin control de versiones**
Los archivos Excel que se crean y envían no tienen control de versiones. Si se generan múltiples versiones del mismo reporte (por correcciones o actualizaciones), es difícil garantizar que el Director tenga la versión más reciente.
 
**DT-06 · Proceso no documentado ni replicable**
El proceso de distribución no está documentado de forma técnica. El conocimiento del procedimiento reside exclusivamente en la Directiva, lo que crea una dependencia de conocimiento tácito que es un riesgo institucional.
 
### 3.3 Oportunidades de Mejora Técnica
 
**OM-01 · Segmentación automática en el Proveedor**
La mejora de mayor impacto es configurar o solicitar al Proveedor que el módulo de reportes permita exportar archivos segmentados por carrera de forma automática. Esto elimina los pasos CB-01 y CB-02 de raíz, reduciendo el rol de la Directiva a supervisión.
 
**OM-02 · API o Webhook Proveedor → Teams / Email**
Implementar una integración técnica entre la plataforma del Proveedor y los canales de distribución (Teams y correo) mediante una API REST o webhook. Cuando el Proveedor genere el reporte, este podría enviarse automáticamente al Director correspondiente sin intervención manual.
 
**OM-03 · Automatización completa de recordatorios**
Configurar una regla automática en Teams o en la plataforma del Proveedor que envíe el recordatorio con el enlace de la encuesta a todos los profesores que no hayan respondido, en horarios predefinidos, sin requerir acción de la Directiva.
 
**OM-04 · Portal de consulta para Directores**
Desarrollar o habilitar un portal web (o vista en SharePoint/Teams) donde cada Director pueda consultar en tiempo real el estado de respuesta de los profesores de su programa, eliminando la dependencia del archivo Excel periódico.
 
**OM-05 · Registro de confirmaciones (log de entregas)**
Implementar un sistema de registro automático que confirme que cada Director recibió y abrió su reporte. Esto puede hacerse mediante notificaciones de lectura en Teams, confirmaciones de descarga en SharePoint o registros en la base de datos del Proveedor.
 
**OM-06 · Dashboard de estado centralizado**
Crear un dashboard centralizado (Power BI, SharePoint o similar) que muestre a la Directiva el estado consolidado de todas las carreras: cuántos directores recibieron su reporte, cuántos profesores respondieron la encuesta y cuáles programas tienen pendientes.
 
---
 
## 4. Matriz de Priorización
 
| ID | Problema / Oportunidad | Impacto | Esfuerzo | Prioridad |
|---|---|---|---|---|
| CB-01 + OM-01 | Segmentación automática en Proveedor | Alto | Medio | 🔴 Alta |
| CB-03 + OM-03 | Automatización de recordatorios | Alto | Bajo | 🔴 Alta |
| CB-04 + OM-02 | API Proveedor → Teams/Email | Alto | Alto | 🟡 Media |
| DT-02 + OM-05 | Registro de confirmaciones | Medio | Bajo | 🟡 Media |
| DT-04 + OM-04 | Portal de consulta para Directores | Medio | Alto | 🟢 Baja |
| DT-06 | Documentar el proceso técnico | Medio | Bajo | 🟡 Media |
| OM-06 | Dashboard de estado centralizado | Medio | Alto | 🟢 Baja |
 
---
 
## 5. Conclusión del Diagnóstico
 
El análisis de infraestructura revela que el sistema actual no es técnicamente deficiente por falta de herramientas, sino por **ausencia de integración y automatización** entre los componentes existentes. La plataforma del Proveedor, Microsoft Teams, el correo institucional y SharePoint son herramientas adecuadas para el proceso; el problema es que no están conectadas entre sí, lo que fuerza a la Directiva a operar como un integrador humano manual.
 
La transformación hacia el TO-BE no requiere reemplazar las herramientas existentes, sino **conectarlas** mediante automatizaciones, APIs y configuraciones que ya son técnicamente viables en el ecosistema institucional. La inversión de menor esfuerzo y mayor impacto inmediato es la segmentación automática en el Proveedor y la automatización de recordatorios, ambas abordables sin grandes desarrollos tecnológicos.
 
---
 
## Referencias
 
Chen, P. P.-S. (1976). The entity-relationship model — Toward a unified view of data. *ACM Transactions on Database Systems, 1*(1), 9–36. https://doi.org/10.1145/320434.320440
 
The Open Group. (2022). *TOGAF Standard, Version 10*. https://www.opengroup.org/togaf
 
Microsoft. (2025). *Microsoft Teams — Automatización y Power Automate*. https://learn.microsoft.com/microsoft-teams
 
Anthropic. (2025). *Claude* (claude-sonnet-4-6) [Large language model]. https://claude.ai
 
---
 
*Este documento hace parte de la entrega del curso AREM (Arquitectura Empresarial) — Universidad de La Sabana.*