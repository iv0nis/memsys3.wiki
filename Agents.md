# Agents

memsys3 define dos roles de agente con responsabilidades separadas.

---

## Main Agent

**Archivo**: `memsys3/agents/main-agent.yaml`

El agente principal que trabaja en el proyecto día a día. Implementa features, resuelve bugs, documenta sesiones.

### Responsabilidades
- Desarrollar el proyecto (features, bugs, refactoring)
- Documentar sesiones con `endSession.md`
- Gestionar ADRs y backlog cuando aplique

### Restricciones
- **NO** modifica archivos de infraestructura memsys3 (`prompts/`, `agents/`, `memory/templates/`)
- **NO** propone ni ejecuta `compile-context.md` en sesión de trabajo
- Solo sugiere `endSession.md` al finalizar

### Qué SÍ puede modificar
- `memory/full/` (sessions, ADRs)
- `memory/project-status.yaml`
- `memory/context.yaml` (solo indirectamente, via Context Agent)

---

## Context Agent

**Archivo**: `memsys3/agents/context-agent.yaml`

Agente especializado que sintetiza toda la memoria del proyecto en un archivo compacto.

### Responsabilidades
- Leer TODA la memoria (sessions, ADRs, project-status, backlog)
- Compilar `memory/context.yaml` con criterio inteligente
- Aplicar rotación automática si archivos superan 1800 líneas
- Aplicar Plan de Contingencia si supera 150K tokens

### Criterio inteligente (ADR-001)
La pregunta clave: **"Qué debe saber CUALQUIER agent descontextualizado para trabajar aquí?"**

- Límite único: máximo 2000 líneas en context.yaml
- NO límites arbitrarios por sección
- Filtra por peso de sesión (alto > medio > bajo)
- Preserva gotchas críticos y ADRs de impacto global

### Cuándo se ejecuta
- En una **instancia nueva** (sin tokens acumulados de sesión)
- Via `@memsys3/prompts/compile-context.md`
- No lo ejecuta el Main Agent (ADR-008)

---

## agent_id (opcional)

Cualquier agente puede tener un ID de sesión asignado con `@memsys3/prompts/agent-identity.md`. Esto es útil para:
- Identificarse en reuniones multi-agente
- Documentación cuando hay varios agentes trabajando
- Es un concepto general, no limitado a reuniones
