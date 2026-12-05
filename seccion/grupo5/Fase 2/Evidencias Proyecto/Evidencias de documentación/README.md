# Evidencias de documentación · RootSmart

Documentos del marco ágil (Scrum) que pide el anexo «Artefactos y documentos solicitados por metodología», más los elementos obligatorios para cualquier metodología. Product Backlog y sprints en [Jira (proyecto BIC, tablero 34)](https://duoc-capstone.atlassian.net/jira/software/projects/BIC/boards/34/backlog).

## Documentos del marco ágil

| N.º | Documento pedido | Archivo |
|---|---|---|
| 1 | Product Vision (problema, usuarios, propuesta de valor) | [RootSmart_01_Product_Vision.docx](RootSmart_01_Product_Vision.docx) |
| 2 | Product Backlog priorizado (historias de usuario) | [RootSmart_02_Product_Backlog.docx](RootSmart_02_Product_Backlog.docx) |
| 3 | Sprint Backlog por sprint (qué se desarrolló) | [RootSmart_03_Sprint_Backlog.docx](RootSmart_03_Sprint_Backlog.docx) |
| 4 | Definition of Done (criterios de aceptación) | [RootSmart_04_Definition_of_Done.docx](RootSmart_04_Definition_of_Done.docx) |
| 5 | Documento de diseño | [RootSmart_05_Documento_de_Diseno.docx](RootSmart_05_Documento_de_Diseno.docx) |
| 6 | Evidencia de retrospectivas (qué mejoró el equipo) | [RootSmart_06_Evidencia_Retrospectivas.docx](RootSmart_06_Evidencia_Retrospectivas.docx) |
| 7 | Plan de pruebas y evidencias (por sprint) | [RootSmart_07_Plan_de_Pruebas.docx](RootSmart_07_Plan_de_Pruebas.docx) |
| 8 | Manual técnico y de despliegue | [RootSmart_08_Manual_Tecnico_y_Despliegue.docx](RootSmart_08_Manual_Tecnico_y_Despliegue.docx) |

## Elementos obligatorios

| Elemento | Dónde está |
|---|---|
| Arquitectura: diagrama, componentes y comunicación entre servicios | Documento de diseño, sección 2 |
| Modelo de datos (entidad-relación, SQL Server) | Documento de diseño, sección 3, y [MODELO_DATOS.md](MODELO_DATOS.md) |
| Diagramas UML: casos de uso, clases, secuencia de la funcionalidad principal y componentes | Documento de diseño, sección 4 |
| Requisitos no funcionales: seguridad, rendimiento, escalabilidad, disponibilidad y portabilidad | Documento de diseño, sección 7 |
| Docker: Dockerfiles, docker-compose, variables de entorno y cómo levantar el sistema | Documento de diseño, sección 6; manual técnico; [README principal](../../../../../README.md); archivos en `Evidencias de sistema/RootSmart` |
| Pruebas unitarias, de integración, de rendimiento y de seguridad | Plan de pruebas; código en `Evidencias de sistema/RootSmart/backend/tests` |
| Innovación: qué problema resuelve, qué la hace diferente y qué valor agrega | [RootSmart_09_Documento_de_Cierre_e_Innovacion.docx](RootSmart_09_Documento_de_Cierre_e_Innovacion.docx), sección 5 |
| README del repositorio | [README.md](../../../../../README.md) en la raíz |

## Otros documentos

- [RootSmart_Especificacion_Funcional.docx](RootSmart_Especificacion_Funcional.docx): los 22 requisitos funcionales (RF-001 a RF-022) vinculados a las historias de Jira.
- [MODELO_DATOS.md](MODELO_DATOS.md): detalle de esquemas, tablas, columnas y reglas de integridad.
- [RootSmart_Documento_Diseno_y_Gestion_Agil.docx](RootSmart_Documento_Diseno_y_Gestion_Agil.docx): versión integrada (v1.1) que reúne los artefactos en un solo archivo.
- [Versiones anteriores](Versiones%20anteriores/README.md): especificación funcional (BI Copilot v0.2) y primer modelo de datos, recuperados de otras ramas.
