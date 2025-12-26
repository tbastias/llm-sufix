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

# Sufijos más usados para modelos con visión

Esta sección describe los sufijos más comunes utilizados en modelos de lenguaje que pueden procesar imágenes (Vision / Multimodal).

---

## `vision`

Indica explícitamente que el modelo tiene **capacidad visual**, es decir, puede recibir imágenes como entrada además de texto.

### Ejemplos
- `Llama-3.2-Vision`
- `Phi-3-Vision`

---

## `vl` (Vision-Language)

Forma abreviada de *Vision-Language*.  
Muy común en **papers académicos** y modelos **open-source**.

### Ejemplos
- `Qwen-VL`
- `Qwen2.5-VL`

---

## `multimodal`

Menos común como sufijo en el nombre del modelo.  
Se utiliza más en **documentación** y descripciones oficiales.

Indica soporte para:
- Texto + imagen  
- A veces también audio o video

### Ejemplo
- `GPT-4 Multimodal`

---

## `mm` (MultiModal)

Abreviatura menos frecuente de *MultiModal*.

### Ejemplo
- `InternVL-MM`

---

## `v` / `vision-instruct`

Combinación de:
- Capacidades de **visión**
- **Instruction tuning** (seguir instrucciones humanas)

Este tipo de modelos suele ser ideal para chat con imágenes.

### Ejemplos
- `LLaVA-1.6`
- `LLaVA-Instruct`
