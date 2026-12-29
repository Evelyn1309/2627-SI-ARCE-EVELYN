# Guion Cronometrado de Video — Entrega 1 (FRANZ DC SCHOOL)

- **Duración objetivo:** **06:00 minutos** *(dentro del rango solicitado de 5 a 7 minutos)*
- **Ritmo estimado de lectura:** ~130 palabras por minuto (tono claro, pausado y académico)
- **Caso:** Unidad Educativa Particular **FRANZ DC SCHOOL** *(escenario académico simulado y sanitizado — sin contraseñas, datos personales, cédulas, IPs internas, correos ni planos reales)*
- **Material de apoyo:**
  - Presentación: [`../presentacion/presentacion-entrega-1.md`](../presentacion/presentacion-entrega-1.md) (Diapositivas 1–10)
  - Diagrama: [`../evidencias/diagrama-arquitectura.png`](../evidencias/diagrama-arquitectura.png) (fuente editable: [`diagrama-arquitectura.mmd`](../evidencias/diagrama-arquitectura.mmd))
  - Inventario: [`../evidencias/inventario-activos.csv`](../evidencias/inventario-activos.csv)
  - Matriz: [`../evidencias/matriz-riesgos.csv`](../evidencias/matriz-riesgos.csv)

---

## Resumen de tiempos y pantalla

| Tramo | Marca de tiempo | Duración | En pantalla (diapositiva / evidencia) | Tema principal |
| :---: | :---: | :---: | :--- | :--- |
| 1 | `00:00 – 00:35` | 35 s | Diapositiva 1 (Portada) | Presentación, objetivo del Bloque 1 y aviso sanitizado |
| 2 | `00:35 – 01:15` | 40 s | Diapositiva 2 | Contexto organizacional de FRANZ DC SCHOOL y alcance |
| 3 | `01:15 – 02:00` | 45 s | Diapositiva 3 + `inventario-activos.csv` | Inventario y clasificación CID de 14 activos (escala 1–3) |
| 4 | `02:00 – 02:55` | 55 s | Diapositiva 4 + zoom en `diagrama-arquitectura.png` | Arquitectura lógica en 3 zonas y controles |
| 5 | `02:55 – 03:45` | 50 s | Diapositiva 5 y Diapositiva 6 | Fundamentos (8 principios), ISO 27001/27002 y NIST CSF |
| 6 | `03:45 – 04:25` | 40 s | Diapositiva 7 + `matriz-riesgos.csv` | Amenazas, atacantes y matriz de 12 riesgos (P × I) |
| 7 | `04:25 – 05:25` | 60 s | Diapositiva 8, Diapositiva 9 + filas `R-02` y `R-01` en `matriz-riesgos.csv` | Enfoque prioritario **`R-02`**, su tratamiento y vínculo con **`R-01`** |
| 8 | `05:25 – 06:00` | 35 s | Diapositiva 10 | Cierre, logros y transición a la Entrega 2 |

---

## Guion completo paso a paso

### Tramo 1 · `00:00 – 00:35` (35 s) — Apertura y portada
- **En pantalla:** **Diapositiva 1 (Portada)**. Mantener visible la insignia *"Escenario académico simulado y sanitizado"*.
- **Narración:**
  > «Hola, soy `[Nombre del estudiante o integrantes]`, de la asignatura Seguridad Informática de la Universidad Estatal Amazónica. En este video presento el avance de la Entrega 1 de la Guía de Prácticas número 1, correspondiente a fundamentos, estándares y gestión de riesgos. El caso seleccionado es la Unidad Educativa Particular **FRANZ DC SCHOOL**, trabajado como un escenario académico simulado y sanitizado: es decir, sin contraseñas, cédulas, datos personales reales, direcciones IP internas ni planos físicos de la institución.»

---

### Tramo 2 · `00:35 – 01:15` (40 s) — Contexto organizacional
- **En pantalla:** **Diapositiva 2 (Contexto organizacional y alcance)**.
- **Indicaciones visuales:** Señalar con el cursor la tabla de áreas y servicios.
- **Narración:**
  > «Para contextualizar el caso, FRANZ DC SCHOOL es una institución educativa que integra gestión académica y administrativa en cuatro entornos clave: Rectorado y Administración, Secretaría, el área de Docentes junto al Laboratorio de Robótica, y el acceso para Estudiantes y visitantes. Tecnológicamente, su operación simulada combina una aplicación web académica bajo HTTPS, una base de datos de calificaciones y registros, un servidor de archivos con respaldos, servicios en la nube y conectividad segmentada entre red LAN y Wi-Fi. La necesidad principal es proteger la información sensible y garantizar la continuidad del servicio educativo.»

---

### Tramo 3 · `01:15 – 02:00` (45 s) — Inventario y clasificación CID
- **En pantalla:** Iniciar en **Diapositiva 3 (Activos CID)** y en `01:30` cambiar brevemente a [`../evidencias/inventario-activos.csv`](../evidencias/inventario-activos.csv) (con zoom legible mostrando las columnas `ID`, `Activo`, `C_1a3`, `I_1a3`, `D_1a3`, `Suma_CID` y `Criticidad`).
- **Narración:**
  > «A partir de ese contexto levantamos un inventario de **14 activos**, codificados de `A-01` a `A-14`, cubriendo todas las categorías solicitadas por la guía: equipos, servidores, base de datos, aplicación web, autenticación, información sensible, redes LAN e inalámbricas, dispositivos móviles y nube. Cada activo se evaluó con una escala de **1 a 3** en Confidencialidad, Integridad y Disponibilidad. El resultado muestra **8 activos críticos**, **5 medios** y **1 bajo**. Como vemos en la evidencia CSV, cuatro activos alcanzan la calificación máxima de **9 sobre 9**: la base de datos académica, la aplicación web, el sistema de autenticación SSO con MFA y el servidor de archivos y respaldos.»

---

### Tramo 4 · `02:00 – 02:55` (55 s) — Diagrama general de arquitectura
- **En pantalla:** **Diapositiva 4** y abrir a pantalla completa [`../evidencias/diagrama-arquitectura.png`](../evidencias/diagrama-arquitectura.png) (hacer recorrido suave de arriba hacia abajo con el cursor).
- **Narración:**
  > «Esta estructura se visualiza en nuestro diagrama lógico de tres zonas. Arriba tenemos **Internet y Nube**, donde un firewall o gateway simulado filtra el tráfico entre el enlace externo y los servicios académicos en la nube bajo TLS y HTTPS. En el centro está la **Zona Interna o DMZ lógica**: el switch core segmenta el tráfico y conecta la aplicación web académica, la base de datos de calificaciones, el servidor de archivos con estrategia de respaldo 3-2-1 y dos controles propuestos clave: el servicio de identidad **SSO con MFA** y el registro centralizado de eventos o logs. Finalmente, abajo se separan tres redes: la **VLAN administrativa**, la **VLAN de Laboratorio de Robótica y Docentes**, y una **WLAN aislada** para estudiantes y visitantes con WPA2/WPA3 y sin WPS.»

---

### Tramo 5 · `02:55 – 03:45` (50 s) — Fundamentos, estándares y controles
- **En pantalla:** **`02:55 – 03:20`** → **Diapositiva 5 (Fundamentos)** · **`03:20 – 03:45`** → **Diapositiva 6 (Estándares y controles)**.
- **Narración:**
  > «En la Fase 2 conectamos los ocho principios de seguridad directamente al colegio: confidencialidad e integridad para resguardar calificaciones, disponibilidad y continuidad mediante respaldos aislados, autenticación y autorización por mínimo privilegio, además de trazabilidad y no repudio gracias a los logs centralizados. Todo se apoya en tres marcos de referencia: **ISO/IEC 27001** para gestionar el sistema de seguridad y los riesgos, **ISO/IEC 27002** como catálogo de controles físicos y lógicos —como acceso físico al rack, EDR, parches, cifrado y segmentación— y el **Marco de Ciberseguridad NIST** para estructurar la protección, detección, respuesta y recuperación.»

---

### Tramo 6 · `03:45 – 04:25` (40 s) — Amenazas y matriz de riesgos
- **En pantalla:** **Diapositiva 7 (Matriz de riesgos)** y en `04:05` mostrar [`../evidencias/matriz-riesgos.csv`](../evidencias/matriz-riesgos.csv) enfocado en las columnas `ID`, `Prioridad`, `Activo_Afectado`, `Probabilidad_1a5`, `Impacto_1a5`, `Puntaje_PxI` y `Nivel_Riesgo`.
- **Narración:**
  > «En la Fase 3 analizamos amenazas internas y externas —como malware, phishing, fallas de configuración e interceptación inalámbrica— junto con perfiles de atacantes que van desde bots automatizados hasta usuarios negligentes o malintencionados. Así construimos una matriz de **12 riesgos** evaluados con Probabilidad e Impacto de **1 a 5**. Al multiplicar ambos valores obtenemos **2 riesgos críticos**, **7 altos**, **3 medios** y ninguno bajo. Esto nos permite concentrar recursos donde el impacto sobre la institución sería más severo.»

---

### Tramo 7 · `04:25 – 05:25` (60 s) — Riesgo prioritario **`R-02`**, su tratamiento y **`R-01`**
- **En pantalla:**
  - **`04:25 – 05:05`** → **Diapositiva 8 (Enfoque en `R-02`)** con breve inserto de la fila 1 (`R-02`) en `matriz-riesgos.csv`.
  - **`05:05 – 05:25`** → **Diapositiva 9 (Priorización general)** resaltando `R-01` y los horizontes de tratamiento.
- **Narración:**
  > «Nuestro riesgo número uno en prioridad es **`R-02`**, con nivel **Crítico de 25 sobre 25**: probabilidad 5 e impacto 5. Corresponde a un ataque a la aplicación web mediante **inyección SQL**, que afecta simultáneamente a `A-01`, la base de datos académica, y `A-02`, el portal web. Si existen entradas sin validar o falta de consultas preparadas, un atacante externo o bot automatizado podría extraer, alterar o borrar calificaciones. Para **mitigarlo de forma inmediata**, proponemos cinco medidas concretas: consultas preparadas con validación estricta en el servidor, mínimo privilegio en la base de datos, manejo seguro de errores, pruebas bajo referencia OWASP en un laboratorio controlado y un filtrado web tipo WAF apoyado por monitoreo de logs. Como segunda prioridad inmediata aparece **`R-01`**, **Crítico de 20 sobre 25**, asociado a phishing y robo de credenciales, que se trata implementando SSO con MFA obligatorio, filtros anti-phishing y concientización. Los demás riesgos altos y medios se atienden en secuencia con EDR, respaldos 3-2-1, WPA2/WPA3, VLANs y control de cambios.»

---

### Tramo 8 · `05:25 – 06:00` (35 s) — Cierre y siguiente etapa
- **En pantalla:** **Diapositiva 10 (Cierre y transición a Entrega 2)**.
- **Narración:**
  > «En resumen, esta Entrega 1 deja establecida una línea base completa, ética y trazable para FRANZ DC SCHOOL: 14 activos clasificados, diagrama lógico segmentado, alineación con ISO 27001, ISO 27002 y NIST, y 12 riesgos priorizados con foco inmediato en **`R-02`** y **`R-01`**. Estos resultados alimentan directamente la **Entrega 2: Seguridad web**, donde profundizaremos en la arquitectura de la aplicación y en controles de desarrollo seguro bajo OWASP en un entorno controlado. Muchas gracias por su atención.»

---

## Lista de verificación antes de grabar

- [ ] Probar el micrófono en un entorno sin ruido y verificar volumen constante.
- [ ] Configurar grabación en **1080p** para que los textos de `diagrama-arquitectura.png` y las tablas CSV se lean sin esfuerzo.
- [ ] Dejar abiertas en pestañas separadas la presentación y los 3 archivos de `../evidencias/` con zoom adecuado (125%–150% para los CSV).
- [ ] Confirmar que **no aparezca** ninguna pestaña personal, contraseña, correo, cédula ni IP real durante la grabación de pantalla.
- [ ] Cronometrar una lectura de ensayo para validar que el video cierre entre **`05:50` y `06:10`**.
- [ ] Al subir el video (Drive/YouTube no listado/OneDrive), verificar **permisos de acceso habilitados** para el docente.
