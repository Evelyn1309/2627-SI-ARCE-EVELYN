# Entrega 4 — Redes LAN/Wi-Fi y propuesta final

> **Estado:** Sin iniciar — entrega integradora final (objetivo: cierre al finalizar la **semana 16** en Moodle). Requiere las **Entregas 1, 2 y 3**.

Entrega final e integradora correspondiente al **Bloque 4** de la [Guía de Prácticas #01](../../guia/Guia_Practicas_01_Seguridad_Informatica_UEA.pdf).

---

## Secciones de la guía que cubre esta entrega

### 6. Seguridad en redes LAN e inalámbricas
- **6.1** Diseño o simulación de red LAN básica (Cisco Packet Tracer, GNS3, EVE-NG, Draw.io o equivalente).
- **6.2** Componentes de la topología (según alcance): router, switch, equipos finales, servidor, punto de acceso inalámbrico, segmentos de red, VLAN (si aplica), firewall o reglas de filtrado y conexión a internet simulada.
- **6.3** Identificación de amenazas y problemáticas LAN: acceso no autorizado, conexiones no controladas, puertos inseguros, falta de segmentación, tráfico no monitoreado, contraseñas débiles, equipos sin actualización, configuraciones por defecto y propagación de malware.
- **6.4** Controles de seguridad en red LAN: segmentación con VLAN, ACL, contraseñas seguras, desactivación de servicios innecesarios, seguridad de puertos, monitoreo de tráfico, registro de eventos y *hardening*.
- **6.5** Diseño o análisis de red inalámbrica segura: SSID, autenticación, cifrado WPA2/WPA3, contraseña robusta, separación de red de invitados, ubicación de AP, control de cobertura, actualización de firmware y desactivación de configuraciones inseguras.
- **6.6** Comparativa de configuraciones inalámbricas inseguras vs. seguras (redes abiertas, cifrado débil, contraseñas compartidas, WPS habilitado y falta de segmentación).

### 7. Análisis de tráfico, monitoreo y evidencias técnicas
- **7.1** Uso de Wireshark, herramientas internas del simulador, registros de sistema o equivalentes en un entorno propio, simulado o autorizado.
- **7.2** Captura o análisis de tráfico básico: ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP, tráfico de autenticación (si aplica) y pruebas internas del simulador.
- **7.3** Interpretación básica: dirección origen, dirección destino, protocolo, tipo de paquete, puerto utilizado, posible riesgo asociado y recomendación de seguridad.
- **7.4** Complemento (cuando sea posible) con monitoreo o revisión de logs: Wazuh, registros del SO, eventos del servidor web, logs de base de datos o equivalentes.
- **7.5** Capturas de pantalla claras y explicación técnica de las evidencias obtenidas.

### 8. Propuesta integral de seguridad informática
- **8.1** Integración de los resultados de todas las fases previas en una propuesta para la organización.
- **8.2** Contenido mínimo: escenario, inventario de activos, matriz de riesgos, controles físicos y lógicos, controles web/BD/LAN/WLAN, políticas básicas, monitoreo, respaldo y recuperación, y plan básico de respuesta ante incidentes.
- **8.3** Diagrama final de la solución de seguridad propuesta indicando los principales controles incorporados.
- **8.4** Justificación de cómo la propuesta contribuye a la confidencialidad, integridad, disponibilidad, trazabilidad y continuidad de los servicios.

### 9. Presentación final del proyecto
- **9.1** Informe final consolidado en el formato oficial de la UEA (citas ≤ 5 años y Norma APA 7.ª edición).
- **9.2** Video o exposición virtual de **10 a 15 minutos** cubriendo: escenario organizacional, activos, matriz de riesgos, seguridad web, seguridad en BD, diseño/simulación LAN e inalámbrica, evidencias de herramientas, propuesta integral y conclusiones generales.
- **9.3** Anexos completos: diagramas, capturas de pantalla, matrices de riesgo, tablas de controles, evidencias de simuladores y herramientas, y **enlace del video con permisos de acceso habilitados**.

---

## Estructura de esta entrega

| Carpeta | Contenido esperado |
| :--- | :--- |
| `documento/` | Informe final consolidado en formato UEA (integra Entregas 1–3 + Fases 6–9). |
| `presentacion/` | Diapositivas finales para la exposición virtual (10–15 minutos). |
| `guion-video/` | Guion cronometrado del video final (10–15 minutos) cubriendo los 9 puntos exigidos por la actividad 9.2. |
| `evidencias/` | Topologías/archivos del simulador, configuraciones/scripts ACL-VLAN, capturas Wireshark/logs, diagrama final de la propuesta integral y enlace al video. |

---

## Criterio incremental y dependencias
- **Depende de:** [Entrega 1](../entrega-1-fundamentos-riesgos/README.md), [Entrega 2](../entrega-2-seguridad-web/README.md) y [Entrega 3](../entrega-3-seguridad-bases-datos/README.md).
- **Entrega oficial:** Subir el Informe de Prácticas #01 y el enlace al Video al Aula Virtual (Moodle) al finalizar la **semana 16**.
