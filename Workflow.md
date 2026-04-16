# Workflow

El flujo de trabajo con memsys3 tiene 3 fases: **Documentar**, **Compilar** y **Desarrollar**.

---

## Ciclo de trabajo

```
                    ┌─────────────────────────┐
                    │   1. DESARROLLAR         │
                    │   @newSession.md         │
                    │   (cargar contexto)      │
                    │         │                │
                    │    (trabajar)            │
                    │         │                │
                    │   @endSession.md         │
                    │   (documentar sesión)    │
                    └────────┬────────────────┘
                             │
                    ┌────────▼────────────────┐
                    │   2. COMPILAR            │
                    │   @compile-context.md    │
                    │   (instancia nueva)      │
                    │   Sintetiza context.yaml │
                    └────────┬────────────────┘
                             │
                       (siguiente sesión)
                             │
                    ┌────────▼────────────────┐
                    │   1. DESARROLLAR         │
                    │   @newSession.md ...     │
                    └─────────────────────────┘
```

## Reglas importantes

1. **newSession.md** siempre al empezar — carga el contexto completo
2. **endSession.md** siempre al terminar — documenta lo que hiciste
3. **compile-context.md** en instancia nueva — nunca en la misma sesión de trabajo (consume demasiados tokens, ver ADR-008)
4. El Main Agent **nunca** propone compile-context — solo sugiere endSession

## Cuándo compilar

No es necesario compilar después de cada sesión. Compila cuando:
- Han pasado varias sesiones sin compilar
- El context.yaml está desactualizado respecto al proyecto
- Vas a empezar un bloque de trabajo importante y quieres contexto fresco

## Archivos clave

| Archivo | Qué contiene | Quién lo escribe |
|---------|-------------|-----------------|
| `memory/project-status.yaml` | Estado actual del proyecto | Main Agent (endSession) |
| `memory/full/sessions.yaml` | Historial completo de sesiones | Main Agent (endSession) |
| `memory/full/adr.yaml` | Decisiones arquitectónicas | Main Agent (adr.md) |
| `memory/context.yaml` | Síntesis compacta de todo | Context Agent (compile-context) |

## Escalabilidad automática

- **Rotación** (>1800 líneas): sessions.yaml/adr.yaml se rotan automáticamente a sessions_N.yaml/adr_N.yaml
- **Archivado** (>150K tokens): datos antiguos se mueven a memory/history/ (no se leen, ahorro real)
- No se pierde nada — siempre recuperable
