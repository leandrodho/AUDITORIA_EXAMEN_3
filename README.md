# INFORME FINAL DE AUDITORÍA DE SISTEMAS

**Entidad Auditada:** Corporate EPIS – Plataforma de Mesa de Ayuda con IA  
**Ubicación:** Tacna, Tacna, Tacna, Perú  
**Período auditado:** 17/11/2025 – 18/11/2025  
**Equipo Auditor:** Hurtado Ortiz, Leandro  
**Fecha del informe:** 18/11/2025  

---

## Resumen Ejecutivo

La presente auditoría evaluó el Sistema de Mesa de Ayuda con IA, implementado localmente mediante Ollama y usando el modelo smollm:360m, verificando su correcto funcionamiento, seguridad básica, disponibilidad operativa y cumplimiento de las prácticas mínimas de calidad en TI.  

Durante la evaluación se levantó el entorno completo mediante Docker y Docker Compose, incluyendo backend, frontend y base de datos SQLite, validando además la creación efectiva de tickets.  

Se identificaron 4 hallazgos principales relacionados con seguridad, documentación, gestión de logs y controles de acceso. Todos cuentan con evidencias incluidas en la carpeta `/evidencias/`.  

Se concluye que el sistema es funcional al 100%, permitiendo interacción conversacional, enrutamiento por intención, generación de soluciones, feedback loop y registro de tickets en la base de datos.

---

## Antecedentes

El sistema forma parte del proyecto Corporate EPIS Pilot, cuyo objetivo es proporcionar un asistente conversacional con IA que facilite la atención de incidencias técnicas.  

El sistema integra:  
- Frontend React + Material UI  
- Backend FastAPI  
- Arquitectura RAG  
- Embeddings multilingual-e5  
- ChromaDB como vector store  
- Ollama para modelos LLM locales  
- Base de datos SQLite para almacenamiento de tickets  

No existían auditorías previas formales del sistema, por lo que esta evaluación constituye la primera revisión técnica y documental.

---

## Objetivos de la Auditoría

### Objetivo General
Evaluar el funcionamiento, seguridad, confiabilidad y documentación del Sistema de Mesa de Ayuda con IA mediante una auditoría técnica integral basada en buenas prácticas.

### Objetivos Específicos
- Verificar el correcto despliegue y funcionamiento del backend, frontend, Ollama y la interacción completa del flujo conversacional.  
- Evaluar el registro y almacenamiento de tickets en la base de datos SQLite.  
- Identificar riesgos computacionales, operativos y de seguridad en el entorno local de ejecución.  
- Validar el cumplimiento de estándares de buenas prácticas relacionados con documentación, manejo de logs y estructura de código.

---

## Alcance de la Auditoría

La auditoría comprendió la revisión integral del sistema “Corporate EPIS Pilot”, evaluando sus componentes tecnológicos, operativos y de seguridad, incluyendo el backend en FastAPI, el frontend en React, la integración con Ollama utilizando el modelo smollm:360m, la base de datos SQLite y el flujo completo de gestión de tickets.  

El alcance abarcó la verificación del despliegue en contenedores Docker, la correcta ejecución de los servicios, la efectividad del flujo conversacional basado en RAG y el cumplimiento de políticas internas de TI durante el periodo auditado.

---

## Normativa y Criterios de Evaluación

- COBIT 2019 (gestión de TI)  
- ISO/IEC 27001:2022 (controles de seguridad)  
- OWASP ASVS – Nivel 1 (seguridad de aplicaciones)  
- Prácticas DevOps y CI/CD básicas  
- Políticas internas de desarrollo del proyecto  

---

## Metodología y Enfoque

**Enfoque aplicado:** Basado en Riesgos  

La auditoría evaluó el sistema de extremo a extremo mediante:  
- Revisión técnica del código  
- Ejecución real del sistema en entorno local  
- Validación del modelo smollm:360m en Ollama  
- Análisis de logs del backend  
- Exploración de la base de datos SQLite  
- Listas de verificación de seguridad  
- Validación del flujo completo RAG + creación de tickets  

Todas las pruebas fueron documentadas con capturas guardadas en `/evidencias/`.

---

## Hallazgos y Observaciones

### Hallazgo 1: Falta de controles de acceso en backend (Criticidad: Alta)
- **Descripción:** El backend no implementa autenticación ni autorización.  
- **Evidencia:** Acceso directo a endpoint `/api/ask` sin token.  
- **Criterio vulnerado:** ISO 27001 – Control A.9 (Control de acceso)  
- **Causa:** Desarrollo orientado a entorno local.  
- **Efecto:** Riesgo de exposición del servicio si se publica.

### Hallazgo 2: Ausencia de gestión de logs estructurados (Criticidad: Media)
- **Descripción:** El backend registra en consola, pero no en archivos ni logs persistentes.  
- **Evidencia:** Capturas de backend en ejecución.  
- **Criterio vulnerado:** COBIT – MEA03  
- **Causa:** Configuración por defecto.  
- **Efecto:** Dificultad para auditorías futuras.

### Hallazgo 3: Vector store sin cifrado local (Criticidad: Media)
- **Descripción:** ChromaDB almacena embeddings sin cifrado.  
- **Criterio vulnerado:** ISO 27001 – A.8.12  
- **Efecto:** Riesgo de exposición si el dispositivo es comprometido.

### Hallazgo 4: Documentación incompleta del flujo de despliegue (Criticidad: Baja)
- **Descripción:** El repositorio original no incluía guía detallada para smollm:360m.  
- **Efecto:** Riesgo moderado de errores en despliegue.

---

## Análisis de Riesgos

| Hallazgo | Riesgo Asociado | Impacto | Probabilidad | Nivel de Riesgo |
|----------|----------------|--------|-------------|----------------|
| H1       | Exposición del backend | Alto  | Alta  | Alto  |
| H2       | Pérdida de trazabilidad | Medio | Media | Medio |
| H3       | Acceso indebido a embeddings | Medio | Media | Medio |
| H4       | Errores en despliegue | Bajo  | Media | Bajo  |

---

## Recomendaciones

- **H1:** Implementar autenticación básica o por token.  
- **H2:** Habilitar logs persistentes con rotación.  
- **H3:** Incorporar cifrado del vector store o ejecutar en contenedores cifrados.  
- **H4:** Añadir guía completa de despliegue (agregado ya en README).

---

## Conclusiones

El sistema de Mesa de Ayuda con IA cumple plenamente su funcionalidad, opera correctamente con el modelo smollm:360m y permite registrar tickets de forma satisfactoria.  

Aunque se identificaron mejoras necesarias en seguridad y documentación, no afectan la operación del sistema para el examen y su uso local.  

El sistema es funcional al 100%, condición indispensable para validar el informe de auditoría.

---

## Plan de Acción y Seguimiento

| Hallazgo | Recomendación | Responsable | Fecha Comprometida |
|----------|---------------|------------|------------------|
| H1       | Implementar autenticación | Leandro Hurtado | 30/11/2025 |
| H2       | Configurar logs persistentes | Leandro Hurtado | 25/11/2025 |
| H3       | Revisar cifrado de embedding store | Leandro Hurtado | 30/11/2025 |
| H4       | Completar documentación de despliegue | Leandro Hurtado | 18/11/2025 |

---

## Anexos

**Enlace del repositorio:**  
[https://github.com/leandrodho/AUDITORIA_EXAMEN_3](https://github.com/leandrodho/AUDITORIA_EXAMEN_3)  

**Capturas de pantallas:**  
Se incluyen en la carpeta `/evidencias/`.
