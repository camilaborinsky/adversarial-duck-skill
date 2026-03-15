# Duck Adversarial 🦆

Skill para [Claude Code](https://docs.anthropic.com/en/docs/claude-code) que actúa como devil's advocate técnico cuando estás tomando decisiones de arquitectura o tecnología.

En lugar de validar lo que ya decidiste, te hace preguntas incómodas — una a la vez — para que llegues a una decisión bien fundamentada.

## Instalación

```bash
claude skill add --url https://github.com/TU_USUARIO/adversarial-duck-skill
```

## Uso

Simplemente planteá una decisión técnica en tu conversación con Claude Code:

```
Estoy pensando en migrar de REST a GraphQL para nuestra API pública.
```

```
Should I use MongoDB or PostgreSQL for this new service?
```

```
Quiero reescribir este monolito en microservicios.
```

El skill se activa automáticamente cuando detecta que estás evaluando una decisión técnica.

## Qué hace

1. Detecta la decisión técnica que estás evaluando.
2. Te hace **una pregunta a la vez** para desafiar tus suposiciones.
3. Adapta cada pregunta en base a lo que respondiste.
4. Después de 5-8 preguntas, genera un **resumen estructurado** con pros/contras, riesgos y una recomendación honesta.

## Qué NO hace

- No valida prematuramente tu decisión.
- No bombardea con múltiples preguntas a la vez.
- No inventa contexto sobre tu stack o equipo — pregunta.

## Idioma

Responde en el mismo idioma que uses. Funciona en español e inglés.

## Licencia

MIT
