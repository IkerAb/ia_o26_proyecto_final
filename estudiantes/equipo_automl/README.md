# AutoML Harness: redes neuronales sin data leakage

Una aplicación web para que cualquier persona lleve un archivo de datos hasta una red neuronal
evaluada de forma honesta y lista para usar, sin escribir código.

## Qué hace

1. **Datos.** Recibe CSV, Excel, JSON, ZIP de UCI o imágenes, o busca datasets públicos en la
   web. Un asistente revisa la tabla (IDs, valores centinela, atípicos, posibles fugas) y propone
   cambios que el usuario confirma.
2. **Partición 80/10/10 sin fuga.** Parte antes de calcular cualquier estadística; escalas,
   rellenos y recortes se ajustan solo con Train.
3. **Entrenamiento.** Redes PyTorch (MLP para tablas, CNN para imágenes), en modo manual o con
   **Auto-Train** (Successive Halving o búsqueda aleatoria) y early stopping con Validación.
4. **Test sellado.** El 10 % de prueba se evalúa una sola vez al final.
5. **Usar la red.** Cada modelo se guarda en una biblioteca: predicción de casos, «¿qué pasaría
   si…?», barridos, lotes en CSV y preguntas en español.

Un LLM local (Qwen vía Ollama) ayuda a leer archivos raros, revisar los datos y entender
preguntas, siempre con salidas JSON cerradas y verificadas por código; si no está, todo funciona
con reglas deterministas.

**Partes del curso:** aprendizaje de máquina (partición, métricas, sobreajuste, búsqueda de
hiperparámetros) y aprendizaje profundo (redes MLP y CNN en PyTorch).

## Cómo correrlo

```bash
docker compose up --build
```

En esta propuesta la carpeta todavía trae el ejemplo de la plantilla (<http://localhost:8000>).
Con la entrega, el mismo comando levanta la aplicación en <http://localhost:7860>.

## Datos y modelos

Datasets públicos y pequeños del UCI Machine Learning Repository (CC BY 4.0) y un subconjunto
de MNIST. No se suben modelos: cada red entrenada se guarda en la computadora de quien la corre.

## Cómo funciona

Interfaz en Gradio con cuatro pasos (Datos → Entrenar → Test → Usar red), un núcleo
determinista en Python (preparación, entrenamiento, métricas, predicción) y una capa opcional
con Qwen local que solo propone; el código verifica cada propuesta.

## Equipo

`IkerAb`, `ptMocte` y `reginacortes`. El desarrollo está en
[IkerAb/Proyecto_final_IA](https://github.com/IkerAb/Proyecto_final_IA).
