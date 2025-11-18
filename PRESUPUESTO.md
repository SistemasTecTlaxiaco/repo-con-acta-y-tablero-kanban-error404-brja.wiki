#  Presupuesto Financiero – Proyecto Logistech

##  Metodología de Estimación

- Salario ficticio: $20 USD por hora
- Las estimaciones se realizaron mediante debate interno ("tira y afloja") entre los miembros del equipo
- Se consideraron herramientas gratuitas (Figma, Soroban CLI, GitHub)

##  Asignación de Personal

| Tarea                        | Responsable     | Justificación                                         |
|-----------------------------|-----------------|-------------------------------------------------------|
| Bocetar pantallas           | Diseñador UX/UI | Tiene experiencia en Figma y quiere mejorar su portafolio |
| Escribir contrato en Rust   | Dev Backend     | Conoce Rust y ha trabajado con Soroban antes         |
| Integrar SDK JS             | Dev Frontend    | Tiene experiencia en React y Stellar SDK             |
| Crear tablero de seguimiento| Líder Técnico   | Tiene habilidades de gestión y comunicación          |

##  Costo Total del Proyecto

| Tarea                        | Horas | Costo Estimado |
|-----------------------------|-------|----------------|
| Bocetar pantallas           | 6     | $120           |
| Escribir contrato en Rust   | 10    | $200           |
| Integrar SDK JS             | 8     | $160           |
| Crear tablero de seguimiento| 4     | $80            |
| Reuniones y gestión general | 10    | $200           |
| **Total estimado**          | 38    | **$760 USD**   |

##  Conclusión

El presupuesto demuestra que el proyecto Logistech es viable, bien distribuido y gestionado. Las tareas están asignadas estratégicamente y el costo es razonable para un MVP funcional dentro del ecosistema Stellar.




**METADATOS DE GESTIÓN**  
*  **Tiempo Estimado:** 10 horas  
* **Justificación de la Estimación:** [8h base + 2h por integración con librería externa.]  

---

## IV. Fase 2: Desarrollo y Asignación de Recursos (Presupuesto Stellar) 

### Actividad 2.1: Subasta de Responsabilidades

| Descripción de la Actividad | Acción Requerida en GitHub |
|-----------------------------|-----------------------------|
| Asignar Responsable: Cada miembro hace las tareas según su experiencia. | Usar campo `Assignees`  para asignar responsable por tarea. Ej.: Contrato → @Architect, Frontend → @Developer. |

### Actividad 2.2: Cálculo y Asignación del Costo

| Descripción de la Actividad | Acción Requerida en GitHub |
|-----------------------------|-----------------------------|
| Presupuesto Stellar: Multiplicar tiempo estimado por tarifa horaria. | Crear etiquetas en `Labels`:  
1. `costo-$500`, `costo-$175`, etc.  
2. Aplicar etiqueta correspondiente en cada Issue. |

---

## V. Fase 3: Pruebas, Despliegue e Implementación Final 

### Actividad 3.1: Pruebas de Seguridad y QA

| Descripción de la Actividad | Acción Requerida en GitHub |
|-----------------------------|-----------------------------|
| Revisión Crítica: Auditoría de contratos y pruebas de interfaz. | Crear Issues específicos:  
- `3.1. Pruebas de Seguridad en Soroban`. Asignado: @Architect  
- `3.2. Pruebas de Usabilidad del Rastreo`. Asignado: @Developer |

### Actividad 3.2: Despliegue y Cierre (Manifiesto Financiero)

| Descripción de la Actividad | Acción Requerida en GitHub |
|-----------------------------|-----------------------------|
| Despliegue Final: Implementación en testnet/mainnet. | Crear archivo `BUDGET.md` en la raíz del repositorio. Incluir:  
1. Resumen del costo total  
2. Metodología de estimación  
3. Costos indirectos (ej. licencias, gas)  
4. Justificación de roles y asignaciones |

---
