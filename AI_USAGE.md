# Reporte de Uso de Inteligencia Artificial

## Herramienta empleada
- **ChatGPT (OpenAI)** - Soporte durante la estructuración del código y revisión de conceptos.

## Elementos desarrollados con apoyo de IA

### Implementación del Motor
- Consultas a la IA para validar las fórmulas de `tf` y `idf` al programarlas desde cero.
- Refactorización de la función `coseno` para evitar divisiones por cero de manera segura.
- Lluvia de ideas para encontrar casos en los que TF-IDF tradicional se equivoca (ej. "ausencia de lluvias").

### Redacción
- `AI_USAGE.md` - Creación y redacción del uso de IA en este laboratorio .

---

## Contribución del estudiante

### Desarrollo y Ajustes
- Integración de todas las funciones para lograr un índice funcional de TF-IDF.
- Corrección de bugs detectados durante la vectorización de las consultas.
- Elección del estilo de codificación utilizando diccionarios nativos de Python.

### Análisis Crítico
- Formulación de las consultas fallidas ("ausencia de lluvias" y "exportaciones cafeteras").
- Análisis detallado del por qué fallaron las consultas (semántica vs léxica y problemas morfológicos).
- Verificación manual de que los documentos devueltos tengan sentido acorde al score de similitud coseno.
