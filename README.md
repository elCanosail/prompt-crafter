# 🧠 Prompt Crafter

> Convert any vague text or request into a structured, effective prompt — ready to execute.

An [OpenClaw](https://github.com/openclaw/openclaw) skill that applies prompt engineering best practices automatically, based on the [DAIR.AI Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide).

---

## What it does

You write something like this:

> *"hazlo prompt"* / *"craftea esto"* / *"convierte esto en un prompt"* / *"optimiza esta petición"*

And get back a structured, ready-to-run prompt using the right technique for the task.

### Example

**Input** (vague request):
```
quiero que me ayude con los emails de ventas
```

**Output** (crafted prompt):
```
Eres un copywriter B2B especializado en SaaS con experiencia en ciclos de venta de 30-90 días.

Escribe un email de ventas en frío para [EMPRESA_OBJETIVO], con estas características:
- Asunto: directo, sin clickbait, máx 8 palabras
- Cuerpo: 3 párrafos (problema → solución → CTA)
- Tono: profesional pero cercano, sin jerga corporativa
- CTA: una sola acción clara (llamada de 20 min)

Contexto del producto: [DESCRIPCIÓN_PRODUCTO]
Perfil del destinatario: [CARGO, SECTOR, PAIN_POINT]
```

*Decisión: Role prompting + estructura explícita de output porque la tarea requiere un tono específico y formato repetible.*

---

## Techniques covered

| Technique | When to use |
|---|---|
| **Zero-Shot** | Direct, clear tasks the model already knows |
| **Few-Shot** | Exact format patterns (2-5 examples teach the shape) |
| **Chain-of-Thought** | Reasoning, analysis, multi-step logic |
| **Self-Consistency** | High-stakes answers, reduce hallucination |
| **Tree of Thoughts** | Design, strategy, planning problems |
| **Role Prompting** | Specialized voice, technical reviews |
| **Prompt Chaining** | Complex multi-stage pipelines |

---

## The 4 elements of a prompt

Every prompt is built from (some of) these:

```
[ROLE]        → "You are an expert in X with Y years of experience"
[INSTRUCTION] → Imperative verb + specific task
[CONTEXT]     → Info the model doesn't have
[INPUT]       → The data/text to process
[OUTPUT]      → Format, length, structure expected
```

Not all elements are needed every time. Use what the task requires.

---

## Quality rules

- ✅ **Specific over vague** — "Write a 3-paragraph email in professional tone" beats "Write an email"
- ✅ **Affirmative over negative** — "Include verified data" beats "Don't make things up"
- ✅ **Instruction first** — Models weight the beginning more
- ✅ **Clear separators** — Use `###`, `---`, or XML-style tags to separate sections
- ✅ **Explicit CoT** — Add "Think step by step before answering" when reasoning matters
- ✅ **Specify output format** — Always when format matters (JSON, bullets, table, N words)

---

## Files

```
prompt-crafter/
├── SKILL.md                      # OpenClaw skill definition + workflow
└── references/
    └── techniques.md             # Detailed patterns: Zero-Shot, Few-Shot, CoT, ToT, Self-Consistency, Chaining
```

---

## How to use (OpenClaw)

Install the skill in your OpenClaw workspace:

```bash
# Clone into your skills directory
git clone https://github.com/elCanosail/prompt-crafter \
  ~/.openclaw/workspace/skills/prompt-crafter
```

Then trigger it in chat:
- *"craftea esto: [tu petición]"*
- *"convierte esto en un prompt"*
- *"mejora este prompt: ..."*
- *"hazlo prompt"*

The skill analyzes the request, picks the right technique, builds the prompt, and explains its decisions.

---

## Contributing

This is a living skill — prompt engineering evolves fast. PRs welcome for:
- New technique patterns
- Real-world examples (with before/after)
- Translations (skill currently Spanish-first, English-friendly)
- Anti-patterns from the wild

---

## Credits

Based on the excellent [DAIR.AI Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) by Elvis Saravia.

Built as an [OpenClaw](https://github.com/openclaw/openclaw) agent skill.

---

## License

MIT
