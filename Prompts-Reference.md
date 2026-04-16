# Prompts Reference

Todos los prompts de memsys3 se ejecutan con `@memsys3/prompts/<nombre>.md` desde tu AI agent.

---

## Sesión de trabajo

Los 3 prompts fundamentales del día a día:

| Prompt | Comando | Descripción |
|--------|---------|-------------|
| **New Session** | `@memsys3/prompts/newSession.md` | Carga el contexto del proyecto al iniciar sesión. Lee README, project-status y context.yaml |
| **End Session** | `@memsys3/prompts/endSession.md` | Documenta lo realizado en la sesión (sessions.yaml, project-status, ADRs si aplica) |
| **Compile Context** | `@memsys3/prompts/compile-context.md` | Sintetiza toda la memoria en context.yaml compacto. Ejecutar en instancia nueva, no en sesión de trabajo |

### Cuándo usar cada uno

```
Inicio sesión  ──►  newSession.md
                        │
                    (trabajas)
                        │
Fin sesión     ──►  endSession.md
                        │
Ocasionalmente ──►  compile-context.md  (instancia nueva, sin tokens acumulados)
```

---

## Setup y mantenimiento

| Prompt | Comando | Descripción |
|--------|---------|-------------|
| **Deploy** | `@memsys3/prompts/deploy.md` | Primera instalación de memsys3 en un proyecto nuevo. Clona, copia estructura, hace briefing y personaliza |
| **Actualizar** | `@memsys3/prompts/actualizar.md` | Actualiza memsys3 a la última versión sin perder datos. Bootstrap automático, backups, merge inteligente |
| **Commands** | `@memsys3/prompts/commands.md` | Instala comandos globales (`/deploy-memsys3`, `/actualizar-memsys3`) accesibles desde cualquier proyecto. Solo Claude Code |
| **Migrate** | `@memsys3/prompts/migrate.md` | Migra un proyecto preservando historial de sesiones y memoria |

---

## Gestión del proyecto

| Prompt | Comando | Descripción |
|--------|---------|-------------|
| **ADR** | `@memsys3/prompts/adr.md` | Gestiona Architecture Decision Records: consultar, crear o actualizar decisiones arquitectónicas |
| **Backlog** | `@memsys3/prompts/backlog.md` | Gestiona el backlog: consultar, crear o actualizar items (ISSUE, FEATURE, IMPROVEMENT, SPEC, BLUEPRINT, EXPLORATION) |

---

## Git y GitHub

| Prompt | Comando | Descripción |
|--------|---------|-------------|
| **GitHub** | `@memsys3/prompts/github.md` | Push a GitHub: commits atómicos, propuesta de tags con justificación, metadata rica |
| **Git** | `@memsys3/prompts/git.md` | Tracking local: commits en español, sin emojis ni firmas, versionado en tags |

---

## Multi-agente

| Prompt | Comando | Descripción |
|--------|---------|-------------|
| **Meet** | `@memsys3/prompts/meet.md` | Reuniones entre agentes: modo coordinación (repartir tareas, resolver conflictos) o modo investigación. Protocolo formal con polling |
| **Agent Identity** | `@memsys3/prompts/agent-identity.md` | Asigna un ID único al agente para identificarse en reuniones y documentación |

---

## Resumen rápido

```
DIARIO:        newSession → (trabajar) → endSession
SETUP:         deploy → compile-context
MANTENER:      actualizar, commands, migrate
DOCUMENTAR:    adr, backlog
GIT:           git, github
COLABORAR:     meet, agent-identity
```
