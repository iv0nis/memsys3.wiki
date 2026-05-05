# memsys3 - Sistema de Memoria para AI Agents

> Sistema replicable de gestión de contexto para optimizar el trabajo con AI Agents

**memsys3** es una sola carpeta que se añade a tu proyecto y gestiona la memoria de tus AI agents entre sesiones.

## Por qué memsys3

- **Una sola carpeta** — sin base de datos, sin servidor, sin dependencias. Copias `memsys3/` y funciona
- **Agnóstico** — funciona con cualquier modelo de IA (Claude, Gemini, Codex, etc.)
- **Workflow sencillo pero flexible** — 3 prompts para el día a día (empezar, trabajar, acabar)
- **Basado en @ mentions** — ejecutas prompts directamente con `@memsys3/prompts/...`, sin CLIs ni herramientas externas
- **Deploy y actualización triviales** — un comando para instalar, un comando para actualizar
- **Human in the loop** — tú decides cuándo empezar y acabar sesión, cuándo compilar contexto, cuándo actualizar. El sistema no hace nada sin ti
- **Límites de contexto configurables** — diseñado respetando los límites reales de las herramientas (2K líneas, 25K tokens por lectura), con rotación y archivado automático cuando crece

## Quick Start

```bash
# 1. Despliega memsys3 en tu proyecto
@memsys3/prompts/deploy.md

# 2. Compila el contexto inicial
@memsys3/prompts/compile-context.md

# 3. Empieza a trabajar
@memsys3/prompts/newSession.md
```

## Navegación

- **[[Prompts Reference]]** - Todos los prompts disponibles y cuándo usarlos
- **[[Workflow]]** - Cómo es el flujo de trabajo día a día
- **[[Agents]]** - Los agentes del sistema (Main Agent, Context Agent)

## Links

- [Web oficial](https://memsys3.org)
- [Repositorio GitHub](https://github.com/iv0nis/memsys3)
- [Releases](https://github.com/iv0nis/memsys3/releases)
- [Documentación detallada](https://github.com/iv0nis/memsys3/blob/master/memsys3_templates/memory/README.md)
