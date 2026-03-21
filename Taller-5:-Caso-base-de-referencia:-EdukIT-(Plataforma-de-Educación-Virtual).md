 
##  Contexto del Sistema
 
**EdukIT** es una plataforma de educación en línea que permite a estudiantes de América Latina acceder a cursos certificados, realizar evaluaciones, interactuar con docentes y gestionar pagos por suscripción.
 
| Atributo | Detalle |
|---|---|
| **Tipo de sistema** | Plataforma SaaS de educación virtual |
| **Usuarios** | Estudiantes, Docentes, Administradores |
| **Datos sensibles** | Historial académico, datos personales, medios de pago, calificaciones |
| **Flujo crítico analizado** | Autenticación de usuarios y acceso a cursos, calificaciones y panel de administración |
 
---
 
##  Flujo Crítico Seleccionado
 
**Autenticación de Usuarios → Acceso a Cursos → Gestión de Calificaciones → Panel de Administración**
 
Este flujo fue seleccionado porque concentra la mayor superficie de ataque del sistema: es el punto de entrada de todos los actores, el nodo de control de la información académica y financiera, y el componente donde un fallo tiene consecuencias en cascada sobre toda la plataforma.
 
[Caso .xlsx](https://github.com/user-attachments/files/26153760/Caso.xlsx)

---
 
##  Resumen de Amenazas Identificadas
 
| ID | Componente | Tipo STRIDE | Probabilidad | Nivel de Riesgo | Estado |
|:---:|---|:---:|:---:|:---:|:---:|
| E1 | Sistema de Autenticación | Spoofing |  Alta |  Alto | Pendiente |
| E2 | Módulo de Calificaciones | Tampering |  Alta |  Alto | Pendiente |
| E3 | Registro de Actividad (Logs) | Repudiation |  Media |  Medio | En análisis |
| E4 | API de Datos Personales y Pagos | Information Disclosure |  Alta |  Alto | En análisis |
| E5 | Servidor de Aplicaciones | Denial of Service |  Alta |  Alto | Pendiente |
| E6 | Panel de Administración | Elevation of Privilege |  Media |  Crítico | Pendiente |
 
---
 
##  Análisis Detallado por Amenaza
 
### E1 — Spoofing: Sistema de Autenticación
 
| Campo | Descripción |
|---|---|
| **Componente / Activo** | Sistema de Autenticación |
| **Tipo STRIDE** | Spoofing |
| **Descripción** | Un atacante suplanta la identidad de un estudiante o docente mediante credenciales robadas para acceder a la plataforma sin autorización. |
| **Escenario de ataque** | Phishing dirigido a estudiantes o ataque de fuerza bruta contra el formulario de login sin bloqueo de intentos ni segundo factor de autenticación. |
| **Impacto** | Acceso no autorizado a cursos de pago, historial académico y funciones de evaluación de otros usuarios. |
| **Probabilidad** |  Alta |
| **Nivel de riesgo** |  Alto |
| **Controles existentes** | Autenticación con usuario y contraseña. Sin MFA activo. Sin CAPTCHA. |
| **Mitigación recomendada** | Implementar MFA obligatorio (TOTP/SMS). Bloqueo tras 5 intentos fallidos. CAPTCHA en login. Monitoreo de IPs anómalas con alertas automáticas. |
| **Responsable** | Equipo de Seguridad |
| **Estado** | Pendiente |
 
---
 
### E2 — Tampering: Módulo de Calificaciones
 
| Campo | Descripción |
|---|---|
| **Componente / Activo** | Módulo de Calificaciones |
| **Tipo STRIDE** | Tampering |
| **Descripción** | Un estudiante manipula parámetros de la petición HTTP para modificar sus propias notas o las de compañeros directamente en la base de datos. |
| **Escenario de ataque** | Explotación de vulnerabilidad IDOR (Insecure Direct Object Reference) en el endpoint de actualización de calificaciones; el parámetro `studentId` no es validado contra el usuario en sesión. |
| **Impacto** | Integridad académica comprometida. Emisión de certificados fraudulentos. Sanciones legales para la plataforma. |
| **Probabilidad** |  Alta |
| **Nivel de riesgo** |  Alto |
| **Controles existentes** | Validación básica de entrada de datos en formularios front-end. |
| **Mitigación recomendada** | Implementar RBAC estricto. Validar autorización server-side en cada operación. Logs de auditoría inmutables con firma digital para todos los cambios de calificaciones. |
| **Responsable** | Equipo Backend |
| **Estado** | Pendiente |
 
---
 
### E3 — Repudiation: Registro de Actividad (Logs)
 
| Campo | Descripción |
|---|---|
| **Componente / Activo** | Registro de Actividad (Logs) |
| **Tipo STRIDE** | Repudiation |
| **Descripción** | Un docente niega haber publicado contenido inapropiado o modificado evaluaciones al no existir registros de auditoría confiables y verificables. |
| **Escenario de ataque** | El sistema guarda logs básicos sin firma digital; el docente puede argumentar que los registros fueron alterados o que no reflejan sus acciones reales. |
| **Impacto** | Disputas académicas irresolubles. Imposibilidad de realizar análisis forense ante incidentes. Riesgo legal para EdukIT. |
| **Probabilidad** |  Media |
| **Nivel de riesgo** |  Medio |
| **Controles existentes** | Logs básicos en servidor sin firma digital ni centralización. |
| **Mitigación recomendada** | Logs firmados digitalmente con timestamps certificados (RFC 3161). Auditoría centralizada en SIEM. Notificaciones automáticas por acciones clave (publicación de contenido, modificación de notas). |
| **Responsable** | DevOps |
| **Estado** | En análisis |
 
---
 
### E4 — Information Disclosure: API de Datos Personales y Pagos
 
| Campo | Descripción |
|---|---|
| **Componente / Activo** | API de Datos Personales y Pagos |
| **Tipo STRIDE** | Information Disclosure |
| **Descripción** | Exposición de datos personales, historial académico y tokens de pago por APIs sin filtrado adecuado o cifrado insuficiente. |
| **Escenario de ataque** | El endpoint devuelve el objeto completo del usuario incluyendo campos sensibles. Datos en reposo sin cifrado. Tráfico sin TLS en algunos endpoints internos. |
| **Impacto** | Filtración de datos personales. Fraude financiero. Multas por incumplimiento de la Ley 1581 de 2012 (Habeas Data Colombia). Daño reputacional severo. |
| **Probabilidad** |  Alta |
| **Nivel de riesgo** |  Alto |
| **Controles existentes** | Control básico de acceso. HTTPS parcialmente habilitado. |
| **Mitigación recomendada** | HTTPS/TLS obligatorio en todos los endpoints. Cifrado AES-256 en reposo. Tokenización de datos de pago (PCI-DSS). Principio de mínimo privilegio en acceso a base de datos. |
| **Responsable** | Arquitectura |
| **Estado** | En análisis |
 
---
 
### E5 — Denial of Service: Servidor de Aplicaciones
 
| Campo | Descripción |
|---|---|
| **Componente / Activo** | Servidor de Aplicaciones |
| **Tipo STRIDE** | Denial of Service |
| **Descripción** | Un atacante satura el servidor de EdukIT durante períodos de evaluaciones masivas, dejando la plataforma completamente inaccesible. |
| **Escenario de ataque** | Ataque DDoS o flooding HTTP contra los endpoints de login y carga de cursos en horario pico de exámenes, cuando la concurrencia es máxima. |
| **Impacto** | Plataforma inaccesible durante exámenes con límite de tiempo. Pérdida económica por suscripciones. Daño reputacional severo ante estudiantes y docentes. |
| **Probabilidad** |  Alta |
| **Nivel de riesgo** | Alto |
| **Controles existentes** | Firewall básico. Rate limiting sin configuración robusta. |
| **Mitigación recomendada** | CDN y balanceo de carga. Rate limiting granular por IP/usuario. WAF (Web Application Firewall). Autoscaling en nube. Plan de continuidad de negocio (BCP) y SLA definidos. |
| **Responsable** | Infraestructura |
| **Estado** | Pendiente |
 
---
 
### E6 — Elevation of Privilege: Panel de Administración
 
| Campo | Descripción |
|---|---|
| **Componente / Activo** | Panel de Administración |
| **Tipo STRIDE** | Elevation of Privilege |
| **Descripción** | Un estudiante o docente explota una falla en la lógica de control de acceso para obtener permisos de administrador sobre toda la plataforma. |
| **Escenario de ataque** | Manipulación del JWT (JSON Web Token) eliminando la verificación de firma o alterando el claim de rol; el servidor no re-valida el token en cada petición protegida. |
| **Impacto** | Compromiso total del sistema. Acceso a pagos, certificados y datos de todos los usuarios. Posibilidad de borrado masivo de registros académicos. |
| **Probabilidad** |  Media |
| **Nivel de riesgo** |  Crítico |
| **Controles existentes** | Roles básicos asignados sin validación robusta del token en cada petición. |
| **Mitigación recomendada** | Validar firma JWT en servidor en cada request. Implementar RBAC con mínimo privilegio. Pruebas de penetración periódicas. Revisión exhaustiva del código de control de acceso. |
| **Responsable** | Seguridad |
| **Estado** | Pendiente |
 
---
 
##  Matriz de Priorización
 
> Ordenada por nivel de riesgo de mayor a menor.
 
| Prioridad | ID | Componente | Amenaza | Riesgo | Acción | Plazo sugerido |
|:---:|:---:|---|:---:|:---:|---|:---:|
| **P1** | E6 | Panel de Administración | Elevation of Privilege |  Crítico | Validación JWT + RBAC en cada petición | < 1 semana |
| **P1** | E1 | Sistema de Autenticación | Spoofing |  Alto | Implementar MFA + bloqueo de cuentas | < 2 semanas |
| **P1** | E2 | Módulo de Calificaciones | Tampering |  Alto | Validación server-side + RBAC estricto | < 2 semanas |
| **P1** | E4 | API de Datos y Pagos | Information Disclosure |  Alto | TLS + AES-256 + tokenización PCI-DSS | < 2 semanas |
| **P1** | E5 | Servidor de Aplicaciones | Denial of Service |  Alto | CDN + WAF + autoscaling | < 2 semanas |
| **P3** | E3 | Registro de Actividad | Repudiation |  Medio | Logs firmados + auditoría centralizada | 3 meses |
 
---
 
##  Análisis Crítico e Interpretación
 
El análisis revela que EdukIT presenta una **superficie de ataque amplia y mal protegida** en sus componentes más críticos.
 
La amenaza **E6 (Crítico)** — escalada de privilegios al panel de administración — es la más grave del sistema. La ausencia de validación de JWT en servidor significa que cualquier usuario con conocimientos básicos podría comprometer la totalidad de la plataforma. Debe resolverse de forma inmediata antes que cualquier otra medida, ya que su explotación haría inútiles todos los demás controles.
 
La combinación de **autenticación débil (E1)** con la falta de cifrado adecuado en la API de datos y pagos **(E4)** representa el mayor riesgo regulatorio: una brecha de este tipo puede derivar en sanciones bajo la **Ley 1581 de 2012** de Colombia y bajo estándares internacionales como **PCI-DSS**, además de pérdida irreparable de confianza de los usuarios. La manipulación de calificaciones **(E2)** tiene impacto directo sobre la integridad académica del negocio, lo que puede suponer pérdida de acreditaciones institucionales para los programas que usen la plataforma.
 
La amenaza de repudio **(E3)** tiene la menor prioridad operativa inmediata, sin embargo su ausencia hace imposible responder correctamente ante cualquier otro incidente de seguridad. Los **logs firmados** actúan como habilitador transversal: sin ellos, ningún análisis forense posterior es confiable.
 
### Patrón estructural identificado
 
Todas las amenazas detectadas comparten una causa raíz común: **ausencia de controles básicos de seguridad**, no deficiencias arquitectónicas complejas. Esto significa que la mayoría de los riesgos pueden mitigarse con configuraciones estándar de la industria (MFA, TLS, JWT con validación server-side, RBAC) sin necesidad de rediseñar el sistema. El costo de implementación es bajo comparado con el impacto potencial de una brecha.
 
---
 
##  Buenas Prácticas Aplicadas al Sector
 
| Área | Práctica recomendada |
|---|---|
| **Gestión de identidad** | SSO centralizado + MFA obligatorio para roles con acceso a datos sensibles |
| **Control de acceso** | RBAC estricto con principio de mínimo privilegio. Revisión periódica de permisos |
| **Cifrado** | TLS en tránsito + AES-256 en reposo. Tokenización PCI-DSS para medios de pago |
| **Auditoría** | Logs firmados digitalmente, no repudiables, con retención mínima de 1 año |
| **Disponibilidad** | CDN + autoscaling + WAF + BCP documentado con SLA definidos |
| **Pruebas** | Pentesting periódico + revisión de código de control de acceso en cada release |
| **Cumplimiento** | Alinear tratamiento de datos con Ley 1581/2012 y estándares PCI-DSS / ISO 27001 |
 
---
---
 
## Referencias
 
Función Pública de Colombia. (2012). *Ley 1581 de 2012 — Protección de Datos Personales*. https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981
 
International Organization for Standardization. (2022). *ISO/IEC 27001:2022 — Information security management systems*. https://www.iso.org/es/norma/27001
 
Microsoft. (2025). *Microsoft Purview — Auditoría y cumplimiento en M365*. https://learn.microsoft.com/microsoft-365/compliance/microsoft-365-compliance-center
 
Superintendencia de Industria y Comercio. (2025). *ABC del Proyecto de Ley de Protección de Datos Personales en Colombia*. https://sedeelectronica.sic.gov.co/noticias/abc-del-proyecto-de-ley-de-proteccion-de-datos-personales-en-colombia
 
Superintendencia de Industria y Comercio. (2025). *Gobierno nacional impulsa reforma clave de la Ley 1581 de 2012*. https://sedeelectronica.sic.gov.co/noticias/gobierno-nacional-impulsa-reforma-clave-de-la-ley-de-proteccion-de-datos-personales-en-colombia
 
ImpactoTIC. (2025). *Protección de datos en Colombia: Leyes y Tendencias*. https://impactotic.co/ciber-seguridad/proteccion-de-datos-en-colombia/
 
InvGate. (2024). *ISO 27001: cómo implementar la norma de seguridad de la información*. https://blog.invgate.com/es/iso-27001
 
Revista Simón Rodríguez. (2025). *Educación segura en la era digital: aprendizajes desde la ISO 27002:2022*. https://revistasimonrodriguez.org/index.php/simonrodriguez/article/view/219
 
IDTY — Trust as a Service. (2025). *Mejores prácticas de seguridad de la información basado en la ISO 27001*. https://www.idty.com/es-la/mejores-practicas-de-seguridad-de-la-informacion-basado-en-la-iso-27001
 
Anthropic. (2025). *Claude* (claude-sonnet-4-6) [Large language model]. https://claude.ai


<img width="1621" height="640" alt="image" src="https://github.com/user-attachments/assets/d8151ecc-74c8-4d7d-ae0e-0be3caa8ace7" />
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/JUANPA~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/JUANPA~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:1.0in .75in 1.0in .75in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:white;
	font-weight:700;
	font-family:Calibri;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid white;
	background:#2E75B6;
	mso-pattern:black none;
	white-space:normal;}
.xl66
	{color:windowtext;
	font-size:10.0pt;
	font-family:Calibri;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid #AAAAAA;
	background:#DDEEFF;
	mso-pattern:black none;
	white-space:normal;}
.xl67
	{color:white;
	font-size:10.0pt;
	font-weight:700;
	font-family:Calibri;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid #AAAAAA;
	background:#C00000;
	mso-pattern:black none;}
.xl68
	{color:black;
	font-size:10.0pt;
	font-weight:700;
	font-family:Calibri;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid #AAAAAA;
	background:#FFF2CC;
	mso-pattern:black none;}
.xl69
	{color:windowtext;
	font-size:10.0pt;
	font-family:Calibri;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid #AAAAAA;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
.xl70
	{color:black;
	font-size:10.0pt;
	font-weight:700;
	font-family:Calibri;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid #AAAAAA;
	background:#FFD966;
	mso-pattern:black none;}
.xl71
	{color:black;
	font-size:10.0pt;
	font-weight:700;
	font-family:Calibri;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid #AAAAAA;
	background:#DDEBF7;
	mso-pattern:black none;}
.xl72
	{color:white;
	font-size:10.0pt;
	font-weight:700;
	font-family:Calibri;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid #AAAAAA;
	background:#7B0000;
	mso-pattern:black none;}
.xl73
	{color:#444444;
	font-size:10.0pt;
	font-style:italic;
	font-family:Calibri;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	background:#F2F2F2;
	mso-pattern:black none;
	white-space:normal;}
.xl74
	{color:white;
	font-size:14.0pt;
	font-weight:700;
	font-family:Calibri;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	background:#2E75B6;
	mso-pattern:black none;}
-->
</style>
</head>

<body link=blue vlink=purple>


ANÁLISIS STRIDE — EdukIT \| Plataforma de Educación Virtual
--
Flujo crítico analizado: Autenticación de Usuarios, Acceso a   Cursos, Gestión de Calificaciones y Pagos
ID | Componente /   Activo | Tipo STRIDE | Descripción de   la Amenaza | Escenario de   Ataque | Impacto | Probabilidad | Nivel de Riesgo | Controles de   Seguridad Existentes | Mitigación   Recomendada | Responsable | Estado
E1 | Sistema de   Autenticación | Spoofing | Un atacante   suplanta la identidad de un estudiante o docente para acceder a la plataforma   sin autorización. | Uso de   credenciales robadas mediante phishing o fuerza bruta contra el formulario de   login sin bloqueo de intentos. | Acceso no   autorizado a cursos de pago, historial académico y funciones de evaluación. | Alta | Alto | Autenticación   con usuario y contraseña. Sin MFA activo. | Implementar MFA   obligatorio. Bloqueo tras 5 intentos fallidos. Detección de IPs sospechosas.   CAPTCHA. | Equipo Seguridad | Pendiente
E2 | Módulo   de Calificaciones | Tampering | Un   estudiante manipula parámetros de la petición HTTP para modificar sus notas o   las de otros en la base de datos. | Explotación   de vulnerabilidad IDOR (Insecure Direct Object Reference) en el endpoint de   actualización de notas. | Integridad   académica comprometida. Certificados fraudulentos. Sanciones legales para la   plataforma. | Alta | Alto | Validación   básica de entrada de datos en formularios. | Implementar   RBAC estricto. Validar autorización server-side en cada operación. Logs de   auditoría inmutables sobre cambios de notas. | Equipo   Backend | Pendiente
E3 | Registro   de Actividad (Logs) | Repudiation | Un   docente niega haber publicado contenido inapropiado o modificado evaluaciones   al no existir registros de auditoría confiables. | El   sistema solo guarda logs básicos sin firma digital, permitiendo que el   docente desconozca las acciones registradas. | Disputas   académicas irresolubles. Imposibilidad de auditar incidentes. Riesgo legal   para EdukIT. | Media | Medio | Logs   básicos en servidor sin firma ni centralización. | Implementar   logs firmados digitalmente con timestamps certificados. Auditoría   centralizada. Notificaciones automáticas por acción clave. | DevOps | En análisis
E4 | API   de Datos Personales y Pagos | Information   Disclosure | Exposición   de datos personales, historial académico y tokens de pago por APIs sin   filtrado adecuado o cifrado insuficiente. | Endpoint   devuelve el objeto completo del usuario incluyendo campos sensibles. Datos en   reposo sin cifrado. Tráfico HTTP sin TLS. | Filtración   de datos personales. Fraude financiero. Multas por incumplimiento Ley 1581.   Pérdida de reputación. | Alta | Alto | Control   básico de acceso. HTTPS parcialmente habilitado. | HTTPS/TLS   en todos los endpoints. Cifrado AES-256 en reposo. Tokenización de datos de   pago (PCI-DSS). Principio de mínimo privilegio en BD. | Arquitectura | En análisis
E5 | Servidor   de Aplicaciones | Denial   of Service | Un   atacante satura el servidor de EdukIT durante períodos de evaluaciones   masivas, dejando la plataforma inaccesible. | Ataque   DDoS o flooding HTTP contra el endpoint de inicio de sesión y carga de cursos   en horario pico. | Plataforma   inaccesible en exámenes con límite de tiempo. Pérdida económica por   suscripciones. Daño reputacional. | Alta | Alto | Firewall   básico. Rate limiting sin configuración robusta. | Implementar   CDN y balanceo de carga. Rate limiting por IP/usuario. WAF. Autoscaling en   nube. Plan de continuidad (BCP). | Infraestructura | Pendiente
E6 | Panel   de Administración | Elevation   of Privilege | Un   estudiante o docente explota una falla en la lógica de control de acceso para   obtener permisos de administrador. | Manipulación   del JWT (JSON Web Token) eliminando la verificación de firma o alterando el   claim de rol en la sesión. | Compromiso   total del sistema. Acceso a pagos, certificados y datos de todos los   usuarios. Borrado de registros académicos. | Media | Crítico | Roles   básicos asignados sin validación robusta del token en cada petición. | Validar   firma de JWT en servidor en cada request. Implementar RBAC con mínimo   privilegio. Pruebas de penetración periódicas. Revisión de código de control   de acceso. | Seguridad | Pendiente



</body>

</html>



 
