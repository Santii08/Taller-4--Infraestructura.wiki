### Contexto
Este documento registra el desarrollo del Taller 6 de la asignatura, cuyo objetivo es verificar los aspectos legales, normativos y de cumplimiento aplicables al sistema GobData, un portal estatal de trámites ciudadanos en línea. La evaluación se realiza mediante checklists basadas en marcos normativos reconocidos, identificando brechas y formulando recomendaciones priorizadas.

### Descripción del Sistema

| Atributo               | Detalle                                                                 |
|------------------------|-------------------------------------------------------------------------|
| Sistema                | GobData — Portal de Trámites Ciudadanos                                |
| Tipo                   | Plataforma digital gubernamental                                       |
| Servicios              | Gestión de documentos, certificados, peticiones, notificaciones        |
| Entidades vinculadas   | Múltiples entidades públicas (salud, impuestos, registro civil)        |
| Volumen                | Alto volumen de transacciones con datos sensibles                      |


### Tipos de datos procesados

* Datos de identidad: número de identificación, nombre, dirección, datos de contacto
* Datos de salud: historial clínico, diagnósticos, registros médicos
* Datos tributarios: declaraciones, estados de cuenta, obligaciones fiscales
* Datos civiles: antecedentes, registros de nacimiento, matrimonio, defunción
* Datos de autenticación: credenciales, tokens, certificados digitales
* Trazabilidad: logs de acceso, historial de trámites, registros de auditoría

### Normativas Evaluadas

| Normativa / Estándar                     | Alcance                                                                                                  |
|------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Ley 1581 de 2012 — Habeas Data (Colombia) | Protección de datos personales, consentimiento, derechos del titular, responsabilidad del tratante      |
| Decreto 1377 de 2013                     | Reglamentación de la Ley 1581; políticas de tratamiento, aviso de privacidad                            |
| ISO/IEC 27001                            | Gestión de seguridad de la información; controles de acceso, auditoría, cifrado, gestión de incidentes |
| Protección contra fugas de datos         | Controles técnicos y organizativos para prevenir exfiltración de datos personales                       |

### Plantilla de checklist de cumplimiento Y Análisis por brechas
[GobData_Checklist_Cumplimiento.xlsx](https://github.com/user-attachments/files/26638551/GobData_Checklist_Cumplimiento.xlsx)

### Resumen Ejecutivo

**Evaluación basada en Ley 1581 de 2012 (Habeas Data) e ISO/IEC 27001**

| Categoría                          | Cumple | Parcial | No Cumple |
|-----------------------------------|--------|---------|-----------|
| Consentimiento Informado          | 1      | 2       | 0         |
| Control de Acceso y Roles         | 2      | 0       | 1         |
| Seguridad de la Información       | 1      | 2       | 0         |
| Auditoría y Trazabilidad          | 1      | 1       | 1         |
| Retención y Eliminación           | 0      | 1       | 1         |
| Protección de Datos Sensibles     | 0      | 1       | 1         |
| Gestión de Incidentes             | 1      | 1       | 0         |
| Derechos del Titular              | 1      | 0       | 0         |
| Transferencia Internacional       | 0      | 1       | 0         |
| **TOTAL**                         | **7**  | **9**   | **4**     |

### Referencias

Anthropic. (2025). *Claude* (Claude Sonnet 4.6) [Modelo de lenguaje de gran escala]. https://claude.ai

Anthropic. (2025). *About Claude*. https://www.anthropic.com

Cancillería de Colombia. (2013). *Decreto 1377 de 2013 — Por el cual se reglamenta parcialmente la Ley 1581 de 2012*. https://www.cancilleria.gov.co/normograma/compilacion/docs/decreto_1377_2013.htm

Congreso de la República de Colombia. (2012). *Ley 1581 de 2012: Por la cual se dictan disposiciones generales para la protección de datos personales*. Diario Oficial 48587. http://www.secretariasenado.gov.co/senado/basedoc/ley_1581_2012.html

Departamento Administrativo de la Función Pública. (2012). *Ley 1581 de 2012 — Gestor Normativo*. https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981

Departamento Administrativo de la Función Pública. (2013). *Decreto 1377 de 2013 — Gestor Normativo*. https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=53646

International Electrotechnical Commission. (2022). *ISO/IEC 27001:2022 — Information security, cybersecurity and privacy protection: Information security management systems — Requirements*. https://webstore.iec.ch/en/publication/79694

International Organization for Standardization. (2022). *ISO/IEC 27001:2022 — Information security management systems*. https://www.iso.org/standard/27001


Secretaría Jurídica Distrital. (2012). *Ley 1581 de 2012 — Nivel nacional*. Alcaldía Mayor de Bogotá. https://www.alcaldiabogota.gov.co/sisjur/normas/Norma1.jsp?i=49981

Sistema Único de Información Normativa. (2012). *Ley 1581 de 2012*. Ministerio de Justicia y del Derecho. https:/

