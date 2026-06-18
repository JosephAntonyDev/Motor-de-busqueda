# Motor de Búsqueda TF-IDF

Este proyecto implementa un motor de búsqueda desde cero basado en el modelo TF-IDF (Term Frequency - Inverse Document Frequency) y similitud coseno. Todo el núcleo del algoritmo (cálculo de TF, IDF, TF-IDF y coseno) se realizó utilizando estructuras nativas de Python (diccionarios y listas) sin recurrir a bibliotecas de Machine Learning como `scikit-learn` para el cálculo primario.

## Entregables
- Implementación original de las funciones `tf`, `idf`, `tfidf`, `coseno`, `vectorizar_consulta` y `buscar`.
- Demostración de casos donde TF-IDF falla ("ausencia de lluvias" y "exportaciones cafeteras") con sus causas detalladas (semántica, sinonimia y lematización).
- Evaluación del modelo con consultas esperadas y explicaciones documentadas.
- Documento `AI_USAGE.md` con los detalles de la asistencia por IA en este laboratorio.

## Requisitos previos
Para poder correr este proyecto, es necesario tener `Python 3.8+` instalado en su sistema.

## Configuración y Ejecución

Siga los siguientes pasos para configurar su entorno virtual y ejecutar el notebook:

1. **Crear el entorno virtual**
   Abra una terminal en la raíz del proyecto y ejecute:
   ```bash
   python -m venv venv
   ```

2. **Activar el entorno virtual**
   - En Windows (Command Prompt o PowerShell):
     ```bash
     .\venv\Scripts\activate
     ```
   - En macOS / Linux:
     ```bash
     source venv/bin/activate
     ```

3. **Instalar dependencias necesarias**
   Las librerías requeridas son `jupyter` (para ejecutar el notebook) y `spacy` con su modelo en español (para el preprocesamiento del texto).
   ```bash
   pip install jupyter spacy
   python -m spacy download es_core_news_sm
   ```

4. **Ejecutar el Notebook**
   Puede abrir el entorno Jupyter localmente:
   ```bash
   jupyter notebook
   ```
   Luego abra el archivo `Lab2_Motor_de_busqueda.ipynb` en su navegador y ejecute todas las celdas secuencialmente. 
   
   *(El notebook ya se encuentra ejecutado de forma local, por lo que podrá visualizar todos los resultados de forma inmediata).*
