---
name: prompt-crafter
description: >-
  Convierte cualquier texto o petición vaga en un prompt optimizado y listo para ejecutar.
  Usa cuando el usuario pida "convierte esto en un prompt", "mejora este prompt", "hazlo prompt",
  "craftea esto", "prompt esto", "optimiza esta petición", o cuando quiera transformar una idea
  en instrucciones precisas para un LLM. Aplica técnicas de prompt engineering (estructura
  Instrucción+Contexto+Input+Output, Chain-of-Thought, Few-Shot, especificidad, rol, formato de
  salida). NO usar para ejecutar tareas directamente — solo para construir el prompt.
---

# Prompt Crafter

Transforma peticiones en lenguaje natural en prompts estructurados y efectivos.

## Workflow

### 1. Analiza la petición

Identifica:
- **Tarea**: ¿qué quiere lograr? (generar, clasificar, resumir, analizar, transformar...)
- **Audiencia del prompt**: ¿a qué LLM va destinado? (si lo dice)
- **Complejidad**: ¿tarea simple → Zero-Shot, o razonamiento → CoT/Few-Shot?
- **Output esperado**: ¿formato, longitud, tono?

### 2. Elige la técnica

| Tipo de tarea | Técnica |
|---|---|
| Tarea directa y clara | Zero-Shot con instrucción específica |
| Patrón con formato exacto | Few-Shot (2-3 ejemplos) |
| Razonamiento, pasos lógicos | Chain-of-Thought ("Piensa paso a paso") |
| Tarea compleja multi-etapa | Prompt Chaining (divide en sub-prompts) |
| Salida creativa con estilo | Role + contexto detallado |

### 3. Construye con los 4 elementos

```
[ROL]           → (opcional) "Eres un experto en X"
[INSTRUCCIÓN]   → Verbo imperativo + tarea específica
[CONTEXTO]      → Info relevante que el modelo no tiene
[INPUT]         → El dato/texto a procesar (si aplica)
[OUTPUT]        → Formato, longitud, estructura esperada
```

No todos los elementos son necesarios en cada caso. Usa los que la tarea requiera.

### 4. Aplica las reglas de calidad

- **Específico sobre vago**: "Escribe un email de 3 párrafos en tono profesional" > "Escribe un email"
- **Afirmativo sobre negativo**: "Responde con datos verificables" > "No inventes datos"
- **Separadores claros**: Usa `###`, `---` o etiquetas para separar secciones
- **Instrucción al inicio**: El modelo da más peso a lo que viene primero
- **CoT explícito**: Si la tarea requiere razonamiento, añade "Piensa paso a paso antes de responder"

### 5. Entrega

Muestra el prompt resultante en un bloque de código. Después, ofrece una explicación breve (1-3 líneas) de por qué se tomaron las decisiones clave.

Pregunta si quiere ajustar algo antes de ejecutarlo.

## Referencia rápida de técnicas

Ver `references/techniques.md` para patrones detallados de Zero-Shot, Few-Shot, CoT, ToT, Self-Consistency y Prompt Chaining.
