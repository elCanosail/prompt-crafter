# Técnicas de Prompt Engineering — Referencia

## Zero-Shot

Sin ejemplos. Solo instrucción + contexto. Para tareas directas que el modelo ya conoce bien.

```
Clasifica el sentimiento del siguiente texto como Positivo, Negativo o Neutro.

Texto: "El servicio fue lento pero la comida estaba buena."
Sentimiento:
```

**Cuándo**: Clasificación, resumen, traducción, extracción simple.

---

## Few-Shot

Incluye 2-5 ejemplos del patrón entrada→salida antes del input real. Enseña el formato esperado.

```
Convierte la frase a tono formal.

Informal: "Oye, necesito ese informe ya."
Formal: "Le solicito amablemente que me haga llegar el informe a la mayor brevedad posible."

Informal: "No tengo ni idea de lo que pasa."
Formal: "Desconozco la situación actual al respecto."

Informal: "{{INPUT_DEL_USUARIO}}"
Formal:
```

**Cuándo**: Transformaciones de formato/tono, extracción estructurada, cualquier tarea donde el modelo necesite aprender el patrón exacto.

---

## Chain-of-Thought (CoT)

Añade "Piensa paso a paso" o muestra el razonamiento en los ejemplos. Mejora dramáticamente tareas de lógica, matemáticas y análisis.

```
Analiza si esta startup tiene product-market fit. Piensa paso a paso antes de dar tu conclusión.

Contexto: [descripción de la startup]
```

**Variante Zero-Shot**: Añadir al final → `"Razona tu respuesta antes de concluir."`
**Variante Few-Shot**: Mostrar ejemplos con el razonamiento explícito incluido.

**Cuándo**: Diagnóstico, evaluación, razonamiento multi-paso, decisiones con trade-offs.

---

## Self-Consistency

Pide múltiples razonamientos independientes y luego la respuesta más consistente. Útil para reducir alucinaciones.

```
Responde a esta pregunta tres veces de forma independiente, con razonamientos distintos.
Al final, indica cuál es la respuesta más sólida y por qué.

Pregunta: [...]
```

**Cuándo**: Alta importancia, riesgo de error, preguntas con respuesta única objetiva.

---

## Tree of Thoughts (ToT)

Explora múltiples caminos de solución antes de decidir. Para problemas de planificación o creatividad.

```
Genera 3 enfoques distintos para resolver [problema].
Para cada uno, evalúa pros y contras.
Luego elige el más adecuado y desarróllalo completamente.
```

**Cuándo**: Problemas de diseño, estrategia, arquitectura de sistemas.

---

## Role Prompting

Define una persona o experto con credenciales específicas. Mejora el tono y la profundidad.

```
Eres un abogado mercantil español con 15 años de experiencia en contratos SaaS.
Revisa el siguiente clausulado e identifica riesgos para el proveedor.

Clausulado:
###
[TEXTO]
###
```

**Cuándo**: Revisiones técnicas, asesoramiento especializado, escritura con voz específica.

---

## Prompt Chaining

Divide una tarea compleja en prompts secuenciales. La salida de uno es el input del siguiente.

```
PROMPT 1: "Extrae los puntos clave de este texto. Devuelve una lista numerada."
→ [OUTPUT: lista]

PROMPT 2: "Basándote en esta lista: [OUTPUT_ANTERIOR], redacta un resumen ejecutivo de 150 palabras."
```

**Cuándo**: Tareas multi-etapa, pipelines de contenido, transformaciones complejas donde el error en un paso bloquea el siguiente.

---

## Estructura de Output

Para outputs estructurados, especifica el formato explícitamente:

```
Devuelve la respuesta en JSON con este schema exacto:
{
  "titulo": string,
  "resumen": string (máx 100 palabras),
  "tags": array de strings,
  "prioridad": "alta" | "media" | "baja"
}
```

O en tabla markdown, o en XML, o con cabeceras H2, etc. Sé específico.

---

## Anti-patrones comunes

| ❌ Evitar | ✅ Hacer |
|---|---|
| "Hazme un buen resumen" | "Resume en 3 bullets los puntos de acción de este texto" |
| "No seas vago" | "Incluye datos concretos y ejemplos" |
| Instrucciones al final | Instrucción al inicio, datos al final |
| Prompt de 500 palabras con padding | Solo lo necesario: específico y directo |
| Dejar el formato al azar | Especificar formato de salida siempre que importe |
