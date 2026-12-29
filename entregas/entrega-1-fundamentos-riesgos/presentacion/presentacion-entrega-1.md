---
marp: true
paginate: true
title: "Entrega 1 — Fundamentos y Riesgos | FRANZ DC SCHOOL"
description: "Esquema base de 10 diapositivas para la exposición de la Entrega 1 (UEA-L-UFPTI-015)"
---

<!--
  ARCHIVO BASE DE PRESENTACIÓN — ENTREGA 1 (10 DIAPOSITIVAS)
  Caso: Unidad Educativa Particular FRANZ DC SCHOOL (escenario académico simulado y sanitizado)
  Uso: Compatible con Marp (exportar a PPTX/PDF) o como guía directa para PowerPoint / Canva / Google Slides.
  Nota ética: Sin contraseñas, datos personales, cédulas, IPs internas, correos ni planos reales.
-->

# Diapositiva 1 — Portada

## Esquema Integral de Seguridad Informática
### Entrega 1: Fundamentos y riesgos — Caso **FRANZ DC SCHOOL**

- **Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`) — Universidad Estatal Amazónica (UEA)
- **Práctica:** Guía de Prácticas #01 — Bloque 1 (Fases 1, 2 y 3)
- **Institución del caso:** Unidad Educativa Particular **FRANZ DC SCHOOL** *(escenario académico simulado y sanitizado)*
- **Expositor(a) / Grupo:** `[Nombre del estudiante o integrantes — máx. 3]`
- **Periodo / Fecha:** `[Periodo académico · Fecha]`

> **Recurso visual sugerido:** Fondo sobrio azul oscuro (`#0F172A`), logotipo UEA, insignia en ámbar: *"Escenario simulado y sanitizado — sin datos reales"*.
>
> **Notas del expositor (~45 s):** Saludar, indicar el objetivo del Bloque 1 (caracterizar el entorno, fundamentar en estándares y priorizar riesgos) y aclarar que todos los activos, redes y riesgos representan un modelo académico sanitizado.

---

# Diapositiva 2 — Contexto organizacional y alcance (Act. 1.1–1.2)

### Unidad Educativa Particular FRANZ DC SCHOOL *(modelo simulado)*

| Elemento | Descripción sanitizada |
| :--- | :--- |
| **Actividad principal** | Servicios de educación particular y gestión académica/administrativa |
| **Áreas principales** | Rectorado / Administración, Secretaría, Docentes / Lab de Robótica, Estudiantes / Visitas |
| **Usuarios estimados** | `[Definir rango aproximado referencial, sin listas ni nombres reales]` |
| **Servicios y sistemas** | App web académica (HTTPS), BD de calificaciones/registros, archivos y respaldos, servicios en la nube |
| **Conectividad** | Enlace a Internet (ISP simulado), Firewall perimetral, Switch Core con VLANs y WLAN aislada |
| **Necesidad clave** | Proteger información académica sensible y sostener la continuidad de los servicios |

**Delimitación ética y sanitaria:**
- Sin contraseñas, cédulas, datos personales, correos reales, IPs internas ni planos físicos reales.
- Enfoque estrictamente académico y defensivo dentro de entornos controlados.

> **Recurso visual sugerido:** Iconos por área (Administración, Secretaría, Docencia/Robótica, Estudiantes) + franja amarilla de aviso ético.
>
> **Notas del expositor (~1 min):** Explicar brevemente cómo opera el colegio y por qué su ecosistema combina sistemas web, datos sensibles y red segmentada (LAN/WLAN).

---

# Diapositiva 3 — Inventario y clasificación de activos CID (Act. 1.3–1.4)

### 14 activos inventariados (`A-01`–`A-14`) · Escala **1–3** (1 = Bajo, 2 = Medio, 3 = Alto)

- **Distribución por criticidad (`Suma_CID`):**
  - **Alta (Crítica) — 8 activos (suma 8–9):** `A-01` BD académica (3/3/3), `A-02` App web académica (3/3/3), `A-03` Auth / SSO + MFA (3/3/3), `A-05` Servidor Archivos & Backup (3/3/3), `A-04` Info. sensible (3/3/2), `A-06` Firewall/Gateway (2/3/3), `A-07` Switch Core + VLANs (2/3/3), `A-09` Servicios en la nube (3/2/3).
  - **Media — 5 activos (suma 5–7):** `A-10` PCs administrativos (3/2/2), `A-13` Logs/Auditoría (2/3/2), `A-14` APs y cableado lógico (2/2/3), `A-08` WLAN Estudiantes/Visitas (2/2/2), `A-11` PCs Lab Robótica/Docentes (1/2/2).
  - **Baja — 1 activo (suma ≤ 4):** `A-12` Móviles / BYOD de aula (2/1/1).

- **Cobertura de la guía (Act. 1.3):** Equipos informáticos, servidores, BD, app web, autenticación, información sensible, redes LAN/WLAN, dispositivos móviles y servicios en la nube.

> **Recurso visual sugerido:** Gráfico circular o barras horizontales (8 Críticos / 5 Medios / 1 Bajo) + tabla compacta de los 4 activos con puntaje perfecto **9/9** (`A-01`, `A-02`, `A-03`, `A-05`).
>
> **Fuente:** [`../evidencias/inventario-activos.csv`](../evidencias/inventario-activos.csv)
>
> **Notas del expositor (~1 min):** Resaltar que los 4 activos con puntuación **3/3/3** concentran la operación académica y sirven de base para priorizar los riesgos.

---

# Diapositiva 4 — Diagrama general del entorno tecnológico (Act. 1.5)

### Arquitectura lógica simulada y sanitizada en 3 zonas

![Arquitectura Lógica de Seguridad — FRANZ DC SCHOOL](../evidencias/diagrama-arquitectura.png)

- **Zona 1 — Internet / Nube:** Enlace ISP simulado, `Firewall / Gateway` (`A-06`) y `Servicios Académicos / Nube` (`A-09`) con TLS/HTTPS.
- **Zona 2 — Interna / DMZ lógica:** `Switch Core + VLANs` (`A-07`), `App Web` (`A-02`), `BD` (`A-01`), `Archivos & Backup` (`A-05`), `SSO + MFA` (`A-03`) y `Logs` (`A-13`).
- **Zona 3 — Redes segmentadas:** `VLAN Admin / Secretaría`, `VLAN Lab Robótica & Docentes` y `WLAN Estudiantes / Visitas (aislada)`.

> **Fuentes:** [`../evidencias/diagrama-arquitectura.png`](../evidencias/diagrama-arquitectura.png) y [`../evidencias/diagrama-arquitectura.mmd`](../evidencias/diagrama-arquitectura.mmd)
>
> **Notas del expositor (~1 min 15 s):** Recorrer el diagrama de arriba abajo: cómo el firewall filtra el borde, cómo el switch core segmenta servidores/controles y por qué la WLAN de estudiantes queda aislada de BD y administración.

---

# Diapositiva 5 — Fundamentos de seguridad informática (Act. 2.1)

### Los 8 conceptos aplicados al escenario FRANZ DC SCHOOL

| Principio | Aplicación concreta en el caso simulado |
| :--- | :--- |
| **Confidencialidad** | Restringir acceso a calificaciones y registros (`A-01`, `A-04`) solo a roles autorizados; cifrado TLS/reposo |
| **Integridad** | Prevenir alteración indebida de notas o configuraciones mediante validación, RBAC y control de cambios |
| **Disponibilidad** | Mantener operativos portal web (`A-02`), nube (`A-09`) y respaldos 3-2-1 (`A-05`) |
| **Autenticación** | Verificar identidad con `Auth / SSO + MFA` (`A-03`) y contraseñas robustas |
| **Autorización** | Aplicar mínimo privilegio en BD, app web y VLANs (Admin vs. Lab vs. Estudiantes) |
| **Trazabilidad** | Bitácoras centralizadas (`A-13`) con reloj sincronizado (NTP) |
| **No repudio** | Registro auditable de cambios académicos y acciones administrativas por usuario |
| **Continuidad** | Copias offline/inmutables, pruebas de restauración y plan de contingencia ante fallas |

> **Recurso visual sugerido:** Cuadrícula 2×4 con iconos minimalistas diferenciando la tríada **CID** en verde y las propiedades extendidas en azul/ámbar.
>
> **Notas del expositor (~1 min):** Conectar la teoría directamente con ejemplos escolares (ej. evitar que un estudiante altere notas o que un ransomware detenga secretaría).

---

# Diapositiva 6 — Modelos, estándares y controles (Act. 2.2–2.4)

### Marco normativo integrado para gestión y controles

| Estándar / Marco | Aporte al esquema de seguridad de FRANZ DC SCHOOL |
| :--- | :--- |
| **ISO/IEC 27001** | Enfoque de SGSI: contexto, alcance, valoración de riesgos, tratamiento y mejora continua |
| **ISO/IEC 27002** | Selección de controles organizacionales, físicos y tecnológicos (acceso, cifrado, respaldos, logs, redes) |
| **NIST CSF** | Funciones operativas de ciclo completo: **Gobernar / Identificar, Proteger, Detectar, Responder y Recuperar** |
| **Políticas internas** | Uso aceptable BYOD, contraseñas, respaldo, escritorio limpio y gestión de cambios |

**Controles físicos y lógicos base (Act. 2.3–2.4):**
- **Físicos:** Control de acceso a secretaría/rack cerrado con llave, registro de visitas y bloqueo automático de pantalla.
- **Lógicos:** EDR/antivirus, parches automáticos, `SSO + MFA`, segmentación VLAN/ACL, cifrado, respaldo 3-2-1 y logs.

> **Nota de avance:** La tabla detallada `activo–amenaza–vulnerabilidad–impacto–control` (Act. 2.4) se consolida en el informe de la carpeta `documento/` alineada con el inventario y la matriz.
>
> **Notas del expositor (~1 min 15 s):** Enfatizar que ISO 27001 aporta el *qué gestionar*, ISO 27002 el *catálogo de controles* y NIST CSF la *estructura operativa ante incidentes*.

---

# Diapositiva 7 — Amenazas, atacantes y matriz de riesgos (Act. 3.1–3.3)

### 12 riesgos evaluados (`R-01`–`R-12`) · Escala **P (1–5) × I (1–5)**

- **Distribución por nivel (`Puntaje_PxI`):**
  - **Crítico (20–25) — 2 riesgos:** `R-02` (**25**, P=5 × I=5) · `R-01` (**20**, P=4 × I=5)
  - **Alto (12–19) — 7 riesgos:** `R-03` (16), `R-04` (16), `R-05` (15), `R-06` (12), `R-07` (12), `R-08` (12), `R-09` (12)
  - **Medio (6–11) — 3 riesgos:** `R-10` (9), `R-11` (8), `R-12` (8)
  - **Bajo (1–5) — 0 riesgos**

| Nivel | Riesgos clave y perfiles de atacante representados |
| :--- | :--- |
| **Crítico** | `R-02` Ataque web / SQLi (externo, bot) · `R-01` Phishing / robo de credenciales (ciberdelincuente, oportunista) |
| **Alto** | `R-03` Ransomware · `R-04` Wi-Fi inseguro · `R-05` Movimiento lateral LAN · `R-06` Auth/RBAC web · `R-07` Error humano · `R-08` Fallas config. · `R-09` Logs insuficientes |
| **Medio** | `R-10` Móviles/BYOD · `R-11` Indisponibilidad nube/enlace · `R-12` Acceso físico |

> **Recurso visual sugerido:** Mapa de calor 5×5 (`Probabilidad` vs. `Impacto`) ubicando `R-02` en la celda (5,5) y `R-01` en (4,5) en rojo intenso.
>
> **Fuente:** [`../evidencias/matriz-riesgos.csv`](../evidencias/matriz-riesgos.csv)
>
> **Notas del expositor (~1 min):** Mostrar que los riesgos más altos convergen en la exposición web/BD y en la identidad de usuarios, justificando la priorización de la siguiente diapositiva.

---

# Diapositiva 8 — Enfoque prioritario: Riesgo **`R-02`** y su tratamiento (Act. 3.4)

### Prioridad 1 — **CRÍTICO (P = 5 · I = 5 · Puntaje = 25 / 25)**

- **Amenaza:** Ataque a aplicación web / **inyección SQL**
- **Activos afectados:** `A-01` (BD calificaciones/registros) y `A-02` (App web académica)
- **Perfil de atacante:** Atacante externo / bot automatizado
- **Vulnerabilidad simulada:** Validación insuficiente de entradas y ausencia de consultas preparadas o filtrado web
- **Impacto potencial:** Exfiltración, modificación o borrado de registros académicos y pérdida de confianza/continuidad

#### Plan de tratamiento: **Mitigar (Atención inmediata / Preventivo)**
1. **Consultas preparadas / parametrizadas** y validación estricta de entradas en el servidor.
2. **Principio de mínimo privilegio en BD** (la app nunca usa cuentas administradoras).
3. **Manejo seguro de errores** (no exponer trazas SQL al usuario).
4. **Revisión OWASP en laboratorio controlado** (nunca en sistemas reales sin autorización) — base de la **Entrega 2**.
5. **Filtrado web (WAF propuesto)** + monitoreo de consultas sospechosas en logs (`A-13`).

> **Recurso visual sugerido:** Diagrama de flujo *Entrada no validada → App Web → BD* con escudos marcando los 5 controles de mitigación sobre la flecha.
>
> **Notas del expositor (~1 min 30 s):** Explicar *por qué* `R-02` ocupa la Prioridad 1: combina máxima probabilidad de ataques automatizados con máximo impacto sobre el núcleo académico (`A-01` y `A-02`).

---

# Diapositiva 9 — Priorización general y tratamiento escalonado (Act. 3.4)

### Hoja de acción por horizonte de atención

| Horizonte / Tipo | Riesgos | Acciones principales |
| :--- | :--- | :--- |
| **1. Atención inmediata (Crítico)** | `R-02` *(25)* · `R-01` *(20)* | Controles SQLi/OWASP en web-BD + **SSO con MFA obligatorio**, anti-phishing y concientización continua |
| **2. Preventivo / Correctivo (Alto)** | `R-03`, `R-04`, `R-05`, `R-06`, `R-07`, `R-08` | EDR y parches, respaldo **3-2-1** offline, **WPA2/WPA3 sin WPS**, VLAN/ACL/port security, RBAC/HTTPS y control de cambios |
| **3. Monitoreo y detección (Alto)** | `R-09` *(12)* | Centralización de logs (`A-13`), NTP, alertas y plan básico de respuesta ante incidentes |
| **4. Seguimiento y continuidad (Medio)** | `R-10`, `R-11`, `R-12` | Política BYOD, acuerdos SLA / contingencia externa (aceptar/transferir) y acceso físico con registro |

**Criterio de gestión:** Mitigar riesgos críticos y altos en orden de puntaje; aceptar/transferir únicamente `R-11` con contingencia documentada.

> **Recurso visual sugerido:** Línea de tiempo o escalera de 4 peldaños (Inmediato → Preventivo → Monitoreo → Continuidad) destacando `R-02` y `R-01` arriba.
>
> **Notas del expositor (~1 min):** Resaltar `R-01` como segundo riesgo crítico complementario: de nada sirve blindar el código si una credencial robada por phishing abre la puerta.

---

# Diapositiva 10 — Cierre y transición a la Entrega 2

### Resumen del Bloque 1 y próximos pasos

- **Logros de la Entrega 1:**
  - Escenario **FRANZ DC SCHOOL** caracterizado de forma simulada y sanitizada.
  - **14 activos** clasificados con escala CID (`1–3`) y diagrama lógico de 3 zonas.
  - Alineación conceptual con **ISO/IEC 27001, ISO/IEC 27002 y NIST CSF**.
  - **12 riesgos** valorados y priorizados, con foco inmediato en **`R-02`** (25) y **`R-01`** (20).

- **Siguiente etapa — Entrega 2 (Seguridad web · Fase 4):**
  - Arquitectura web propuesta, superficie de ataque y revisión **OWASP** en laboratorio controlado (OWASP ZAP / Burp Suite Community / Juice Shop o DVWA).
  - Controles de desarrollo seguro directamente ligados al tratamiento de **`R-02`**.

- **Referencias base (formato APA 7.ª ed., priorizar ediciones ≤ 5 años):**
  - `[Incorporar referencias vigentes: ISO/IEC 27001:2022, ISO/IEC 27002:2022, NIST CSF 2.0 (2024), OWASP Top 10]`

### ¡Gracias por su atención!
**¿Preguntas u observaciones?**

> **Notas del expositor (~45 s):** Cerrar agradeciendo, recordar que el trabajo continúa de forma incremental hacia la Entrega 2 y abrir espacio a preguntas.
