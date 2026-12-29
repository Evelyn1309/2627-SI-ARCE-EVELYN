# Graph Report - 2627-SI-ARCE-EVELYN  (2026-12-28)

## Corpus Check
- 7 files · ~8,656 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 21 file(s) not represented in the graph (top: (none) 18, .csv 2, .mmd 1)
- WARNING: 21 of 32 files seen (66%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 64 nodes · 87 edges · 13 communities (8 shown, 5 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 8 edges (avg confidence: 0.92)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `d9934cfe`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Plan de Entregas y Formato UEA
- Guion completo paso a paso
- Fase 8: Propuesta Integral de Seguridad
- presentacion-entrega-1.md
- Seguridad Web y Bases de Datos
- Diapositiva 10 — Cierre y transición a la Entrega 2
- Diapositiva 1 — Portada
- Diapositiva 8 — Enfoque prioritario: Riesgo **`R-02`** y su tratamiento (Act. 3.4)
- Diapositiva 7 — Amenazas, atacantes y matriz de riesgos (Act. 3.1–3.3)
- Diapositiva 3 — Inventario y clasificación de activos CID (Act. 1.3–1.4)
- Diapositiva 5 — Fundamentos de seguridad informática (Act. 2.1)
- Diapositiva 6 — Modelos, estándares y controles (Act. 2.2–2.4)
- Diapositiva 9 — Priorización general y tratamiento escalonado (Act. 3.4)

## God Nodes (most connected - your core abstractions)
1. `Fase 8: Propuesta Integral de Seguridad` - 6 edges
2. `Plan de 4 Entregas Incrementales` - 5 edges
3. `Fase 9: Presentacion Final y Video (10-15 min)` - 4 edges
4. `Fase 7: Trafico, Monitoreo y Evidencias` - 4 edges
5. `Fase 1: Entorno y Activos CID` - 4 edges
6. `Fase 2: Fundamentos, Modelos y Estandares` - 4 edges
7. `Fase 4: Seguridad para Sistemas Web` - 4 edges
8. `Fase 6: Seguridad LAN e Inalambrica` - 3 edges
9. `Principios Eticos y Legales` - 3 edges
10. `Herramientas de Diagramacion` - 3 edges

## Surprising Connections (you probably didn't know these)
- `Guia de Practicas #01 (UEA-L-UFPTI-015)` --references--> `README Principal (Hoja de Ruta)`  [EXTRACTED]
  guia/Guia_Practicas_01_Seguridad_Informatica_UEA.pdf → README.md
- `Guia de Practicas #01 (UEA-L-UFPTI-015)` --references--> `Entrega 1: Fundamentos y Riesgos`  [EXTRACTED]
  guia/Guia_Practicas_01_Seguridad_Informatica_UEA.pdf → entregas/entrega-1-fundamentos-riesgos/README.md
- `Guia de Practicas #01 (UEA-L-UFPTI-015)` --references--> `Entrega 2: Seguridad Web`  [EXTRACTED]
  guia/Guia_Practicas_01_Seguridad_Informatica_UEA.pdf → entregas/entrega-2-seguridad-web/README.md
- `Guia de Practicas #01 (UEA-L-UFPTI-015)` --references--> `Entrega 3: Seguridad en Bases de Datos`  [EXTRACTED]
  guia/Guia_Practicas_01_Seguridad_Informatica_UEA.pdf → entregas/entrega-3-seguridad-bases-datos/README.md
- `Guia de Practicas #01 (UEA-L-UFPTI-015)` --references--> `Entrega 4: Redes LAN/Wi-Fi y Propuesta Final`  [EXTRACTED]
  guia/Guia_Practicas_01_Seguridad_Informatica_UEA.pdf → entregas/entrega-4-redes-propuesta-final/README.md

## Hyperedges (group relationships)
- **Bloque de Laboratorios y Evidencias Tecnicas** — guia_guia_practicas_01_seguridad_informatica_uea_owasp, guia_guia_practicas_01_seguridad_informatica_uea_herramientas_bd, guia_guia_practicas_01_seguridad_informatica_uea_simuladores_red, guia_guia_practicas_01_seguridad_informatica_uea_monitoreo_trafico [EXTRACTED 1.00]
- **Flujo Incremental de 4 Entregas** — entregas_entrega_1_fundamentos_riesgos_readme_doc, entregas_entrega_2_seguridad_web_readme_doc, entregas_entrega_3_seguridad_bases_datos_readme_doc, entregas_entrega_4_redes_propuesta_final_readme_doc [EXTRACTED 1.00]

## Communities (13 total, 5 thin omitted)

### Community 0 - "Plan de Entregas y Formato UEA"
Cohesion: 0.53
Nodes (9): Entrega 1: Fundamentos y Riesgos, Entrega 2: Seguridad Web, Entrega 3: Seguridad en Bases de Datos, Entrega 4: Redes LAN/Wi-Fi y Propuesta Final, Fase 9: Presentacion Final y Video (10-15 min), Guia de Practicas #01 (UEA-L-UFPTI-015), Entrega Final Semana 16 (Moodle), Formato de Informe UEA (APA 7) (+1 more)

### Community 1 - "Guion completo paso a paso"
Cohesion: 0.15
Nodes (12): Guion completo paso a paso, Guion Cronometrado de Video — Entrega 1 (FRANZ DC SCHOOL), Lista de verificación antes de grabar, Resumen de tiempos y pantalla, Tramo 1 · `00:00 – 00:35` (35 s) — Apertura y portada, Tramo 2 · `00:35 – 01:15` (40 s) — Contexto organizacional, Tramo 3 · `01:15 – 02:00` (45 s) — Inventario y clasificación CID, Tramo 4 · `02:00 – 02:55` (55 s) — Diagrama general de arquitectura (+4 more)

### Community 2 - "Fase 8: Propuesta Integral de Seguridad"
Cohesion: 0.22
Nodes (10): Fase 1: Entorno y Activos CID, Fase 2: Fundamentos, Modelos y Estandares, Fase 3: Gestion del Riesgo y Matriz, Fase 6: Seguridad LAN e Inalambrica, Fase 8: Propuesta Integral de Seguridad, Propiedades CID y Seguridad Integral, Estandares ISO 27001/27002 y NIST, Simuladores de Red LAN/WLAN (+2 more)

### Community 3 - "presentacion-entrega-1.md"
Cohesion: 0.40
Nodes (4): Arquitectura lógica simulada y sanitizada en 3 zonas, Diapositiva 2 — Contexto organizacional y alcance (Act. 1.1–1.2), Diapositiva 4 — Diagrama general del entorno tecnológico (Act. 1.5), Unidad Educativa Particular FRANZ DC SCHOOL *(modelo simulado)*

### Community 4 - "Seguridad Web y Bases de Datos"
Cohesion: 0.33
Nodes (6): Fase 4: Seguridad para Sistemas Web, Fase 5: Seguridad en Bases de Datos, Fase 7: Trafico, Monitoreo y Evidencias, Motores BD y Prevencion SQLi, Analisis de Trafico y Monitoreo (Wireshark/Wazuh), OWASP y Laboratorios Web Controlados

### Community 5 - "Diapositiva 10 — Cierre y transición a la Entrega 2"
Cohesion: 0.67
Nodes (3): Diapositiva 10 — Cierre y transición a la Entrega 2, ¡Gracias por su atención!, Resumen del Bloque 1 y próximos pasos

### Community 6 - "Diapositiva 1 — Portada"
Cohesion: 0.67
Nodes (3): Diapositiva 1 — Portada, Entrega 1: Fundamentos y riesgos — Caso **FRANZ DC SCHOOL**, Esquema Integral de Seguridad Informática

### Community 7 - "Diapositiva 8 — Enfoque prioritario: Riesgo **`R-02`** y su tratamiento (Act. 3.4)"
Cohesion: 0.67
Nodes (3): Diapositiva 8 — Enfoque prioritario: Riesgo **`R-02`** y su tratamiento (Act. 3.4), Plan de tratamiento: **Mitigar (Atención inmediata / Preventivo)**, Prioridad 1 — **CRÍTICO (P = 5 · I = 5 · Puntaje = 25 / 25)**

## Knowledge Gaps
- **3 isolated node(s):** `Analisis de Trafico y Monitoreo (Wireshark/Wazuh)`, `Simuladores de Red LAN/WLAN`, `Estandares ISO 27001/27002 y NIST`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 24 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **5 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Entrega 1: Fundamentos y Riesgos` connect `Plan de Entregas y Formato UEA` to `Fase 8: Propuesta Integral de Seguridad`?**
  _High betweenness centrality (0.040) - this node is a cross-community bridge._
- **What connects `Analisis de Trafico y Monitoreo (Wireshark/Wazuh)`, `Simuladores de Red LAN/WLAN`, `Estandares ISO 27001/27002 y NIST` to the rest of the system?**
  _3 weakly-connected nodes found - possible documentation gaps or missing edges._