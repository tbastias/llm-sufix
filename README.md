# Sufijos en LLMs: qué significan y cuándo usarlos

Este documento explica por qué algunos modelos de lenguaje (LLMs) algunas veces usan sufijo y a que se debe.

---

### `instruct`

El modelo fue **ajustado (fine-tuned)** para **seguir instrucciones humanas** de forma explícita.
- Comprende mejor prompts como, “Explícame…”, “Actúa como…”
- Tiene respuestas más directas, estructuradas y alineadas con lo pedido.

**Ejemplos**:
- `Llama-3-Instruct`
- `Mistral-7B-Instruct`
- `Qwen2.5-Instruct`

---

### `chat`
Modelo optimizado para conversación.
- Similar a `instruct`
- En modelos más nuevos suele ser reemplazado por `instruct`

**Ejemplo**:
- `Llama-2-Chat`

---

### `base`
Indica explícitamente que el modelo **no está afinado**.
- Ideal para entrenamiento personalizado

**Ejemplo**:
- `Qwen2.5-Base`

---

### `coder` / `code`
Modelo optimizado para programación.
- Mejor en:
  - Generación de código
  - Autocompletado
  - Debugging
- Existe la combinación `coder-instruct`

**Ejemplos**:
- `DeepSeek-Coder`
- `CodeLlama-Instruct`

---

### `math`
Entrenado con datasets matemáticos.
- Mejor razonamiento paso a paso
- Resolución simbólica

**Ejemplos**:
- `Qwen-Math`
- `DeepSeek-Math`

---

### `vision` / `vl` / `multimodal`
Modelos que aceptan texto + imágenes.
- OCR
- Análisis visual
- Descripción de imágenes

**Ejemplos**:
- `LLaVA`
- `Qwen-VL`

---

### `aligned` / `rlhf`
Modelos con fuerte alineación y seguridad.
- Respuestas más conservadoras
- Menos creatividad extrema

---

### `uncensored`
Modelos con menos filtros de seguridad.
- Uso experimental
- ⚠️ Riesgoso para producción

---

### `gguf` / `gptq` / `awq` / `q4` / `q8`
⚠️ **No indican comportamiento del modelo**  
Son **formatos o métodos de cuantización**.

- Afectan solo la inferencia
- No sirven para entrenamiento

**Ejemplo**:
- `llama-3-instruct-q4_0.gguf`

---

## Resumen rápido

| Sufijo | Uso principal | Recomendado en producción |
|------|---------------|---------------------------|
| `instruct` | Seguir instrucciones | ✅ Sí |
| `chat` | Conversación | ✅ Sí |
| `base` | Entrenamiento | ❌ Directo |
| `coder` | Programación | ✅ |
| `math` | Matemática | Depende |
| `vision` | Multimodal | ✅ |
| `gguf/q4/q8` | Formato | N/A |

---

## Regla práctica para elegir modelos

- **Chat / API / RAG** → `instruct`
- **Fine-tuning propio (LoRA)** → `base`
- **Programación** → `coder-instruct`
- **Ejecución local (Ollama, Cortex)** → `instruct + gguf`

---
