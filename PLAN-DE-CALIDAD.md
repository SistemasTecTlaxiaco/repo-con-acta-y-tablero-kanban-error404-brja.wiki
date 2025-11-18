#  Plan de Calidad - Proyecto LOGISTECH

Este documento presenta un plan de calidad integral para LOGINTECH, alineado con los modelos MoProSoft y CMMI-DEV. Integra prácticas de Aseguramiento de la Calidad (QA) y Control de Calidad (QC) en cada fase del ciclo de vida del desarrollo de software (SDLC).

## 1. Introducción y Alcance del Plan

Este plan establece los objetivos, responsabilidades, procesos, procedimientos y métricas para garantizar la calidad del software desarrollado en LOGINTECH. Se basa en:

- **CMMI-DEV** (Capability Maturity Model Integration for Development)
- **MoProSoft** (Modelo de Procesos para la Industria del Software)

El alcance cubre todo el ciclo de vida del proyecto, desde la gestión de requisitos hasta la liberación y mantenimiento, involucrando a todos los roles del equipo.

---

## 2. Estructura Organizacional y Roles de Calidad

La calidad es responsabilidad compartida, con roles definidos:

- **Gerente de Proyecto**: Responsable final del plan de calidad y asignación de recursos.
- **Ingeniero de Calidad (QA Lead)**: Lidera actividades de calidad, crea y automatiza casos de prueba, analiza defectos.
- **Desarrolladores**: Responsables de la calidad del código, pruebas unitarias y revisiones.
- **Analista de Negocios**: Garantiza claridad y viabilidad de requisitos, conecta cliente y equipo técnico.

---

## 3. Procesos de Gestión de la Calidad

### 3.1 Proceso de Gestión de Requisitos (REQ)

Asegura requisitos claros, completos y consistentes:

- **Captura y Análisis**: Reuniones con el cliente para documentar requisitos funcionales y no funcionales.
- **Revisión y Validación**: Identificación de ambigüedades mediante revisiones por pares y talleres.
- **Trazabilidad**: Matriz que vincula requisitos con diseño, código y pruebas.

### 3.2 Proceso de Ingeniería del Software (IS)

Aplicación de buenas prácticas de desarrollo:

- **Diseño de Arquitectura**: Documento con componentes, interfaces y tecnologías, revisado por arquitecto sénior.
- **Codificación y Revisiones**: Uso de estándares LOGINTECH y análisis estático en todos los pull requests.
- **Pruebas**:
  - Unitarias
  - Integración
  - Sistema
  - Aceptación del Usuario (UAT)
  - No funcionales (rendimiento, seguridad)

---

## 4. Control de Calidad y Aseguramiento de la Calidad (QC/QA)

### QC: Detección de defectos  
### QA: Prevención de defectos

- **Gestión de Defectos**: Registro, priorización y seguimiento en herramienta de gestión.
- **Auditorías y Revisiones**: Internas y periódicas para verificar cumplimiento.
- **Métricas de Calidad**:
  - Cobertura de Código
  - Densidad de Defectos
  - Índice de Retrabajo
  - Satisfacción del Cliente

---

## 5. Gestión de la Configuración y Liberación

Asegura control y confiabilidad en entregas:

- **Control de Versiones**: Git con modelo GitFlow y revisiones formales.
- **Gestión de Entregables**: Código, documentación, scripts y manuales revisados y aprobados.
- **Plan de Liberación**:
  - Lista de funcionalidades y correcciones
  - Procedimientos de despliegue y rollback
  - Comunicación a stakeholders

---
> Este plan busca garantizar la calidad desde la concepción hasta la entrega del software, promoviendo la mejora continua y la satisfacción del cliente.
