# Entrega 2 — Seguridad web

> **Estado:** Sin iniciar — requiere completar previamente la definición de la organización y la **Entrega 1 (Fundamentos y riesgos)**.

Entrega parcial e incremental correspondiente al **Bloque 2** de la [Guía de Prácticas #01](../../guia/Guia_Practicas_01_Seguridad_Informatica_UEA.pdf).

---

## Secciones de la guía que cubre esta entrega

### 4. Seguridad para sistemas web
- **4.1** Definición del escenario de aplicación web vinculado a la organización (portal institucional, sistema de matrículas, tienda en línea, citas, intranet, panel administrativo, API de servicios o sistema de consulta).
- **4.2** Descripción de la arquitectura web propuesta: cliente, servidor web, servidor de aplicaciones, base de datos, autenticación, control de sesiones, API (si aplica), conexión segura HTTPS y roles de usuarios.
- **4.3** Identificación de la superficie de ataque: formularios de inicio de sesión, registro, panel administrativo, parámetros de URL, subida de archivos, API, cookies, sesiones y conexión con base de datos.
- **4.4** Análisis de vulnerabilidades críticas con referencia **OWASP**: inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, Cross-Site Scripting (XSS), componentes vulnerables y fallas de registro y monitoreo.
- **4.5** Uso de un entorno de práctica controlado (OWASP Juice Shop, DVWA, WebGoat u otro laboratorio académico equivalente), si está disponible, con fines estrictamente educativos.
- **4.6** Revisión básica de seguridad utilizando OWASP ZAP, Burp Suite Community, herramientas del navegador o listas de verificación manuales, documentando hallazgos generales con **capturas de pantalla** (sin pruebas sobre sistemas reales no autorizados).
- **4.7** Propuesta de controles de desarrollo seguro: validación de entradas, consultas preparadas, control de autenticación, gestión segura de sesiones, roles y permisos, protección de cookies, HTTPS, manejo seguro de errores, registro/monitoreo de eventos y protección de API.

---

## Estructura de esta entrega

| Carpeta | Contenido esperado |
| :--- | :--- |
| `documento/` | Informe de avance incremental en formato UEA (incorpora lo desarrollado en Entrega 1 + Fase 4, actualizando resultados, conclusiones y bibliografía APA 7.ª ed.). |
| `presentacion/` | Diapositivas de apoyo para exponer el análisis de seguridad web y hallazgos en laboratorio controlado. |
| `guion-video/` | Guion cronometrado para grabar el video de esta entrega. |
| `evidencias/` | Diagramas de arquitectura web, listas de verificación OWASP, scripts/reportes de análisis, capturas de pantalla del laboratorio controlado y herramientas. |

---

## Criterio incremental y dependencias
- **Depende de:** [Entrega 1 — Fundamentos y riesgos](../entrega-1-fundamentos-riesgos/README.md).
- **Consideración ética:** Prohibido escanear o probar aplicaciones reales sin autorización expresa; usar únicamente entornos propios, simulados o autorizados.
- **Alimenta a:** Entregas 3 (interacción web–base de datos) y 4 (análisis de tráfico HTTP/HTTPS, propuesta integral e informe final).
