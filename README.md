# Lab 5 · Búsqueda rápida con índice invertido

Notebook: `05cranfield_search.ipynb`
Autores: Daniel Lagos y Maria Caldart

## Objetivo
Comparar la búsqueda **lenta** con un *forward index* (recorrer todos los documentos) con la búsqueda **rápida** con un *inverted index*, sobre Cranfield, y comprobar que ambas dan exactamente los mismos resultados.

## Contenido
1. **Preprocesamiento sencillo**: tokenización, minúsculas y solo tokens alfabéticos (título + texto).
2. **Forward index**: para cada documento, diccionario término → frecuencia (términos ordenados alfabéticamente).
3. **`slow_search`**: idf suavizado `log((N+1)/(df+1)) + 1`, normas de documento precalculadas y similitud del coseno recorriendo todos los documentos.
4. **Inverted index**: término → lista de `(doc_id, frecuencia)`.
5. **`fast_search`**: acumula la similitud solo sobre los documentos de las listas de los términos de la consulta.
6. **Comparación**:
   - Precarga de normas: algo más rápida con el forward index (≈21 ms vs ≈49 ms).
   - Búsqueda (solo el tramo que difiere): `fast_search` resulta unas **4 veces más rápida** que `slow_search`.
   - Verificación con `assert` de que, para todas las consultas, ambos rankings coinciden en documentos, orden y similitud (tolerancia relativa 1e-9).

## Requisitos
```bash
pip install ir_datasets pandas nltk matplotlib
```
