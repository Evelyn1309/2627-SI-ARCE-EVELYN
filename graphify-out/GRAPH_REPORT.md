# Graph Report - 2627-SI-ARCE-EVELYN  (2026-12-20)

## Corpus Check
- Corpus is ~5,075 words - fits in a single context window. You may not need a graph.

## Summary
- 27 nodes · 51 edges · 5 communities
- Extraction: 84% EXTRACTED · 16% INFERRED · 0% AMBIGUOUS · INFERRED: 8 edges (avg confidence: 0.92)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Plan de Entregas y Formato UEA
- Redes LAN/Wi-Fi, Monitoreo y Propuesta
- Hoja de Ruta y Caracterizacion
- Fundamentos, Estandares y Riesgos
- Seguridad Web y Bases de Datos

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
- `Fase 8: Propuesta Integral de Seguridad` --conceptually_related_to--> `Propiedades CID y Seguridad Integral`  [EXTRACTED]
  entregas/entrega-4-redes-propuesta-final/README.md → guia/Guia_Practicas_01_Seguridad_Informatica_UEA.pdf
- `Principios Eticos y Legales` --references--> `Fase 4: Seguridad para Sistemas Web`  [EXTRACTED]
  guia/Guia_Practicas_01_Seguridad_Informatica_UEA.pdf → entregas/entrega-2-seguridad-web/README.md
- `Fase 1: Entorno y Activos CID` --conceptually_related_to--> `Propiedades CID y Seguridad Integral`  [EXTRACTED]
  entregas/entrega-1-fundamentos-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica_UEA.pdf
- `Guia de Practicas #01 (UEA-L-UFPTI-015)` --references--> `Entrega 1: Fundamentos y Riesgos`  [EXTRACTED]
  guia/Guia_Practicas_01_Seguridad_Informatica_UEA.pdf → entregas/entrega-1-fundamentos-riesgos/README.md

## Hyperedges (group relationships)
- **Bloque de Laboratorios y Evidencias Tecnicas** — guia_guia_practicas_01_seguridad_informatica_uea_owasp, guia_guia_practicas_01_seguridad_informatica_uea_herramientas_bd, guia_guia_practicas_01_seguridad_informatica_uea_simuladores_red, guia_guia_practicas_01_seguridad_informatica_uea_monitoreo_trafico [EXTRACTED 1.00]
- **Flujo Incremental de 4 Entregas** — entregas_entrega_1_fundamentos_riesgos_readme_doc, entregas_entrega_2_seguridad_web_readme_doc, entregas_entrega_3_seguridad_bases_datos_readme_doc, entregas_entrega_4_redes_propuesta_final_readme_doc [EXTRACTED 1.00]

## Communities (5 total, 0 thin omitted)

### Community 0 - "Plan de Entregas y Formato UEA"
Cohesion: 0.53
Nodes (9): Guia de Practicas #01 (UEA-L-UFPTI-015), Fase 9: Presentacion Final y Video (10-15 min), Entrega Final Semana 16 (Moodle), Formato de Informe UEA (APA 7), Plan de 4 Entregas Incrementales, Entrega 1: Fundamentos y Riesgos, Entrega 2: Seguridad Web, Entrega 3: Seguridad en Bases de Datos (+1 more)

### Community 1 - "Redes LAN/Wi-Fi, Monitoreo y Propuesta"
Cohesion: 0.33
Nodes (5): Fase 6: Seguridad LAN e Inalambrica, Fase 7: Trafico, Monitoreo y Evidencias, Fase 8: Propuesta Integral de Seguridad, Analisis de Trafico y Monitoreo (Wireshark/Wazuh), Simuladores de Red LAN/WLAN

### Community 2 - "Hoja de Ruta y Caracterizacion"
Cohesion: 0.67
Nodes (3): Fase 1: Entorno y Activos CID, Herramientas de Diagramacion, README Principal (Hoja de Ruta)

### Community 3 - "Fundamentos, Estandares y Riesgos"
Cohesion: 0.50
Nodes (4): Fase 2: Fundamentos, Modelos y Estandares, Fase 3: Gestion del Riesgo y Matriz, Propiedades CID y Seguridad Integral, Estandares ISO 27001/27002 y NIST

### Community 4 - "Seguridad Web y Bases de Datos"
Cohesion: 0.67
Nodes (4): Fase 4: Seguridad para Sistemas Web, Fase 5: Seguridad en Bases de Datos, Motores BD y Prevencion SQLi, OWASP y Laboratorios Web Controlados

## Knowledge Gaps
- **3 isolated node(s):** `Analisis de Trafico y Monitoreo (Wireshark/Wazuh)`, `Simuladores de Red LAN/WLAN`, `Estandares ISO 27001/27002 y NIST`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 3 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Entrega 1: Fundamentos y Riesgos` connect `Plan de Entregas y Formato UEA` to `Hoja de Ruta y Caracterizacion`, `Fundamentos, Estandares y Riesgos`?**
  _High betweenness centrality (0.242) - this node is a cross-community bridge._
- **What connects `Analisis de Trafico y Monitoreo (Wireshark/Wazuh)`, `Simuladores de Red LAN/WLAN`, `Estandares ISO 27001/27002 y NIST` to the rest of the system?**
  _3 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Entrega 4: Redes LAN/Wi-Fi y Propuesta Final` connect `Plan de Entregas y Formato UEA` to `Redes LAN/Wi-Fi, Monitoreo y Propuesta`?**
  _High betweenness centrality (0.239) - this node is a cross-community bridge._
- **Why does `Guia de Practicas #01 (UEA-L-UFPTI-015)` connect `Plan de Entregas y Formato UEA` to `Redes LAN/Wi-Fi, Monitoreo y Propuesta`, `Hoja de Ruta y Caracterizacion`?**
  _High betweenness centrality (0.187) - this node is a cross-community bridge._