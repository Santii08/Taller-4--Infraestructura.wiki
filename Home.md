# Infraestructura RedExpress

 AREM — Arquitectura Empresarial ·  Universidad de La Sabana ·  2025

**Autores:**
- Daniel Santiago Ramírez Chinchilla
- Julian Andrés Pedraza Padilla
- Juan Pablo Aponte Veloza

---

## Introducción

Este documento describe la infraestructura tecnológica del sistema RedExpress, una plataforma logística de gestión y rastreo de paquetes. La arquitectura adopta un modelo de despliegue híbrido que combina nube pública, un centro de operaciones físico y servidores regionales distribuidos, conectados mediante VPN site-to-site. El diseño busca garantizar disponibilidad, escalabilidad y rastreo en tiempo real para operaciones de alta demanda.

## Recursos físicos y virtuales

Describe el inventario completo de componentes del sistema, organizados en cuatro niveles: nube pública (API Gateway, Load Balancer, Prometheus, Grafana), centro de operaciones (módulos centrales y base de datos), regiones (servidores locales y centros de distribución) y clientes de borde (app móvil y web).

## Capas de la infraestructura

Presenta la arquitectura en seis capas funcionales: acceso, ingreso/red, servicios centrales, datos, cómputo regional (edge) y observabilidad. Cada capa agrupa los componentes según su rol dentro del sistema y su posición en el flujo de datos.

## Tipo de despliegue y topología

El sistema sigue un modelo híbrido cliente-servidor con base de datos centralizada. La nube pública gestiona el ingreso y la observabilidad, el centro de operaciones aloja la lógica de negocio y los datos, y las regiones remotas ejecutan procesamiento local para reducir latencia y dependencia del centro.

## Gestión de aspectos críticos

Analiza cómo la infraestructura aborda cuatro dimensiones clave:

- **Latencia**: procesamiento regional y monitoreo por componente reducen tiempos de respuesta en rastreo en tiempo real.
- **Escalabilidad**: escalamiento horizontal en nube y distribución geográfica permiten absorber picos como temporada navideña.
- **Redundancia**: alta disponibilidad en servicios de entrada y operación regional independiente, con puntos de atención en la BD centralizada y el VPN Hub.
- **Disponibilidad**: servicios administrados, distribución regional y monitoreo continuo sostienen la operación sin interrupciones.

## Monitoreo con Prometheus y Grafana

Documenta el bloque de observabilidad del sistema. Prometheus recolecta métricas de rendimiento, disponibilidad, errores e infraestructura desde ocho componentes críticos. Grafana expone dashboards y alertas configuradas para eventos como caída de VPN, latencia anormal en BD, saturación del Load Balancer y colas en el módulo de rastreo.

## Problemas y riesgos detectados

Tabla de siete riesgos identificados en la arquitectura, con descripción, nivel de impacto y mitigación recomendada. Los riesgos más críticos son la base de datos centralizada como punto único de falla ante desastres de sitio y el VPN Hub como cuello de botella único para todo el tráfico interregional.

---

## Referencias

- The Open Group. (2022). *TOGAF Standard, Version 10*. https://www.opengroup.org/togaf
- Microsoft. (2025). *Azure API Gateway documentation*. https://learn.microsoft.com/azure/api-management
- Prometheus Authors. (2025). *Prometheus documentation*. https://prometheus.io/docs
- Grafana Labs. (2025). *Grafana documentation*. https://grafana.com/docs
- Anthropic. (2025). *Claude* (claude-sonnet-4-6) [Large language model]. https://claude.ai