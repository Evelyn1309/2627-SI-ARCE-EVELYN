# Entrega 3 — Seguridad en bases de datos

> **Estado:** Sin iniciar — requiere completar previamente la definición de la organización y las **Entregas 1 y 2**.

Entrega parcial e incremental correspondiente al **Bloque 3** de la [Guía de Prácticas #01](../../guia/Guia_Practicas_01_Seguridad_Informatica_UEA.pdf).

---

## Secciones de la guía que cubre esta entrega

### 5. Seguridad en bases de datos
- **5.1** Definición de una base de datos acorde al escenario organizacional (usuarios, clientes, estudiantes, productos, transacciones, historiales, inventario o registros administrativos).
- **5.2** Identificación de activos, amenazas y riesgos asociados: información sensible, credenciales, datos personales, registros financieros, información académica, historiales/transacciones y configuraciones críticas.
- **5.3** Diseño de un esquema básico de control de acceso: usuarios administradores, operativos y de consulta; roles y privilegios; principio de mínimo privilegio; restricción de permisos innecesarios.
- **5.4** Implementación o descripción (según herramientas disponibles) de controles básicos en MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin o equivalente: creación de usuarios, asignación de privilegios, revocación de permisos, contraseñas seguras, copias de seguridad, restauración básica y registro de accesos/auditoría.
- **5.5** Análisis preventivo del riesgo de **inyección SQL**: explicación conceptual y medidas de mitigación (validación de entradas, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo de consultas sospechosas).
- **5.6** Propuesta de controles avanzados de protección: cifrado de datos sensibles, integridad de registros, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, *hardening* del motor de base de datos y separación de ambientes de desarrollo y producción.

---

## Estructura de esta entrega

| Carpeta | Contenido esperado |
| :--- | :--- |
| `documento/` | Informe de avance incremental en formato UEA (consolida Entregas 1 y 2 + Fase 5, actualizando resultados, conclusiones y bibliografía APA 7.ª ed.). |
| `presentacion/` | Diapositivas de apoyo para exponer el diseño, controles y mitigación de riesgos en bases de datos. |
| `guion-video/` | Guion cronometrado para grabar el video de esta entrega. |
| `evidencias/` | Esquema/diagrama de BD, matriz de roles y privilegios, scripts SQL de control de acceso/respaldo/restauración, capturas del gestor y pruebas en entorno controlado. |

---

## Criterio incremental y dependencias
- **Depende de:** [Entrega 1 — Fundamentos y riesgos](../entrega-1-fundamentos-riesgos/README.md) y [Entrega 2 — Seguridad web](../entrega-2-seguridad-web/README.md).
- **Alimenta a:** Entrega 4 (integración con la red LAN/segmento de servidores, logs/auditoría, propuesta integral e informe final).
