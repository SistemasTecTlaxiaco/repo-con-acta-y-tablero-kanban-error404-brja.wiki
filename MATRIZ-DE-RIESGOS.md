# Matriz de Riesgos – Proyecto Logistech

---

## Propósito del Documento

Este archivo documenta los riesgos potenciales del proyecto Logistech, su evaluación en términos de impacto y probabilidad, y las estrategias de respuesta diseñadas por el equipo para proteger la viabilidad del desarrollo sobre Stellar.

---

## Lista de Riesgos Identificados

| ID  | Riesgo                                 | Tipo      | Descripción Breve                                                   |
|-----|----------------------------------------|-----------|----------------------------------------------------------------------|
| R1  | Bug en el contrato inteligente         | Técnico   | Error crítico en el código de Soroban que afecta la lógica de rastreo |
| R2  | Falta de tiempo para terminar el MVP   | Operativo | Retrasos por carga académica o falta de coordinación                 |
| R3  | Cambios en la API de Soroban           | Técnico   | Actualización inesperada que rompe compatibilidad                    |
| R4  | Baja adopción por parte de usuarios    | Económico | Poca demanda o interés en la solución propuesta                      |
| R5  | Cambios en políticas del ecosistema Stellar | Externo | Restricciones nuevas que afectan el despliegue                       |

---

## Clasificación: Matriz de Impacto vs. Probabilidad

| Riesgo | Impacto | Probabilidad | Nivel de Amenaza |
|--------|---------|--------------|------------------|
| R1     | Alto    | Medio        | 🔴 Crítico        |
| R2     | Alto    | Alto         | 🔴 Crítico        |
| R3     | Alto    | Bajo         | 🟠 Moderado       |
| R4     | Medio   | Medio        | 🟠 Moderado       |
| R5     | Alto    | Bajo         | 🟡 Bajo           |

---

## Estrategias de Respuesta

| Riesgo | Estrategia | Acciones Concretas                                                                 |
|--------|------------|-------------------------------------------------------------------------------------|
| R1     | Mitigar    | Implementar pruebas unitarias, revisión por pares, simulaciones con Soroban CLI    |
| R2     | Evitar     | Reorganizar tareas, priorizar entregables clave, reuniones semanales de seguimiento |
| R3     | Transferir | Usar librerías mantenidas por terceros, seguir canales oficiales de Soroban         |
| R4     | Mitigar    | Realizar encuestas a usuarios, mejorar UX, ofrecer incentivos de adopción          |
| R5     | Aceptar    | Mantener flexibilidad en el diseño, documentar dependencias externas para ajustes  |

---

## Conclusión

La matriz de riesgos permite al equipo anticipar amenazas y actuar de forma proactiva. Las estrategias definidas aseguran que Logistech se mantenga viable y resiliente ante posibles desafíos técnicos, operativos y externos.

---

# Escudo Anti-Riesgo – Proyecto Logistech

## Propósito Educativo

Identificar, analizar y planificar la respuesta a los riesgos del proyecto Logistech, desarrollando pensamiento proactivo y estrategias de defensa para proteger la viabilidad del desarrollo en Stellar.

---

## Fase 1: Caza de los "Villanos" – Identificación de Riesgos

| ID  | Riesgo Identificado                    | Tipo      | Descripción Breve                                                   |
|-----|----------------------------------------|-----------|----------------------------------------------------------------------|
| R1  | Bug en el contrato inteligente         | Técnico   | Error crítico en el código de Soroban que afecta la lógica de rastreo |
| R2  | Falta de tiempo para terminar el MVP   | Operativo | Retrasos por carga académica o falta de coordinación                 |
| R3  | Cambios en la API de Soroban           | Técnico   | Actualización inesperada que rompe compatibilidad                    |
| R4  | Baja adopción por parte de usuarios    | Económico | Poca demanda o interés en la solución propuesta                      |
| R5  | Cambios en políticas del ecosistema Stellar | Externo | Restricciones nuevas que afectan el despliegue                       |

---

## Fase 2: Ranking de Villanos – Matriz de Amenaza

| Riesgo | Impacto | Probabilidad | Nivel de Amenaza |
|--------|---------|--------------|------------------|
| R1     | Alto    | Medio        | 🔴 Crítico        |
| R2     | Alto    | Alto         | 🔴 Crítico        |
| R3     | Alto    | Bajo         | 🟠 Moderado       |
| R4     | Medio   | Medio        | 🟠 Moderado       |
| R5     | Alto    | Bajo         | 🟡 Bajo           |

---

## Fase 3: Escenario de Batalla – Estrategias de Defensa

### R1 – Bug en el contrato inteligente
**Estrategia:** Mitigar  
**Acciones:**
- Implementar pruebas unitarias y de integración desde el inicio.
- Revisiones de código por pares.
- Usar simuladores de Soroban para validar lógica antes del despliegue.

### R2 – Falta de tiempo para terminar el MVP
**Estrategia:** Evitar  
**Acciones:**
- Reorganizar tareas para priorizar entregables clave.
- Establecer reuniones semanales de seguimiento.
- Usar herramientas de gestión como Trello y GitHub Projects para mantener control.

### R3 – Cambios en la API de Soroban
**Estrategia:** Transferir  
**Acciones:**
- Usar wrappers o librerías mantenidas por la comunidad.
- Estar suscritos a los canales oficiales de Soroban para actualizaciones.

### R4 – Baja adopción por parte de usuarios
**Estrategia:** Mitigar  
**Acciones:**
- Realizar encuestas previas a la comunidad Stellar.
- Diseñar una interfaz amigable y clara.
- Ofrecer incentivos para primeros usuarios.

### R5 – Cambios en políticas del ecosistema Stellar
**Estrategia:** Aceptar  
**Acciones:**
- Mantener flexibilidad en el diseño del proyecto.
- Documentar dependencias externas para facilitar ajustes futuros.
