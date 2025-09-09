Demostrar comprensión y uso de las técnicas de Fast Prompting para resolver las tareas listadas (clasificación de prioridad, estimación de tiempo, generación de mensajes).

Experimentar y comparar configuraciones de prompts que reduzcan latencia y costo (menos llamadas, menos tokens) manteniendo o mejorando calidad.

Entregar un Jupyter Notebook demostrable que pueda correr localmente y servir como material para la presentación.

Metodología (resumen)

Definir subtareas: dividir el problema en unidades pequeñas (ej. clasificación de prioridad, cálculo de ETA por item, respuesta al cliente).

Diseñar prompts base: crear plantillas claras y compactas (system + user) usando técnicas de prompt compression y de few-shot reducido.

Implementar optimizaciones Fast Prompting:

Prompt templates compactos y reutilizables.

Dynamic few-shot selection (seleccionar 1–2 ejemplos más relevantes por consulta, no 10).

Caching de respuestas determinísticas (por tipo de producto) y embeddings para búsqueda de ejemplos.

Batching de consultas (procesar N pedidos en una sola llamada si la API lo permite).

Token budgeting: truncado y compresión del contexto.

Medir y comparar: precisión/recall en clasificación, MAE en ETA, número de llamadas API y tokens consumidos.

Iterar sobre prompts y parámetros.

Herramientas y tecnologías

Python 3.10+

Jupyter Notebook (.ipynb)

Biblioteca cliente de OpenAI (o el SDK que uses) — llamadas a la API de chat/completions.

tiktoken (o equivalente) para conteo de tokens y control de presupuesto.

faiss o annoy (opcional) para vector search cuando se use selección dinámica de ejemplos.

Técnicas de prompting a usar (justificación)

Template prompts: más rápidos que prompts construidos ad-hoc, fáciles de recortar y cachear.

Few-shot dinámico: en vez de enviar 8–10 ejemplos, buscar 1–2 ejemplos más parecidos por embedding; reduce tokens y mejora relevancia.

Chain-of-Thought corto (CoT truncado): cuando necesitemos razonamiento, usar pasos cortos y dirigidos para no inflar tokens.

Self-consistency / temperature low: para respuestas deterministas (estimas), usar temperatura baja y cachear.

Batching: agrupar solicitudes (por ejemplo, clasificar 10 pedidos en 1–2 llamadas) cuando sea posible para reducir overhead.
