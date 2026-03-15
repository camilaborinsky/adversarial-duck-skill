# Duck Adversarial 🦆

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that acts as a technical devil's advocate when you're making architecture or technology decisions.

Instead of validating what you've already decided, it asks tough questions — one at a time — so you arrive at a well-reasoned decision.

## Installation

```bash
claude skill add --url https://github.com/camilaborinsky/adversarial-duck-skill
```

## Usage

Simply bring up a technical decision in your conversation with Claude Code:

```
I'm thinking about migrating from REST to GraphQL for our public API.
```

```
Should I use MongoDB or PostgreSQL for this new service?
```

```
I want to rewrite this monolith into microservices.
```

The skill activates automatically when it detects you're evaluating a technical decision.

## What it does

1. Identifies the technical decision you're evaluating.
2. Asks you **one question at a time** to challenge your assumptions.
3. Adapts each question based on your answers.
4. After 5-8 questions, generates a **structured summary** with pros/cons, risks, and an honest recommendation.

## What it does NOT do

- Does not prematurely validate your decision.
- Does not bombard you with multiple questions at once.
- Does not invent context about your stack or team — it asks.

## Language

Responds in the same language you use.

## License

MIT
