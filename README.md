# Probabilistic-Inference-Pacman

Implementación de un motor de razonamiento probabilístico para agentes inteligentes en entornos de incertidumbre. El proyecto desarrolla los mecanismos de inferencia necesarios para localizar objetivos invisibles (fantasmas) mediante el procesamiento de señales de sensores ruidosas y parciales.

### Contribuciones y Evolución:

El desarrollo se centró en la implementación de la lógica de razonamiento estadístico del agente a través de los siguientes hitos técnicos:

- **Operaciones en Redes Bayesianas**: Implementación en `factorOperations.py` de los algoritmos fundamentales para el manejo de factores, incluyendo la Unión de Factores (Join) y la Eliminación de Variables (Elimination) mediante técnicas de marginación.
- **Inferencia Exacta (HMM)**: Programación en `inference.py` de la actualización de creencias (Belief Update) basada en Modelos Ocultos de Márkov. El sistema gestiona el paso de observación mediante el Teorema de Bayes y el paso de tiempo a través de la Ecuación de Chapman-Kolmogorov para predecir el movimiento de los objetivos.
- **Inferencia Aproximada (Filtro de Partículas)**: Desarrollo de algoritmos de muestreo y mecanismos de remuestreo (Resampling) para mantener una representación fiel de la distribución de probabilidad en entornos donde la inferencia exacta resulta computacionalmente costosa.
- **Integración Sensorial**: Implementación de modelos de observación que traducen lecturas de distancias de Manhattan ruidosas en distribuciones de probabilidad sobre el espacio de estados del agente.

### Donde se analiza:

- **Razonamiento bajo Incertidumbre**: El sistema demuestra la capacidad del agente para actuar con eficacia basándose en información incompleta, manteniendo un estado de creencia actualizado de forma iterativa.
- **Eficiencia de la Inferencia**: Evaluación de la precisión de la inferencia exacta frente a la escalabilidad de los métodos de aproximación por partículas en mapas de gran escala.
- **Validación Matemática**: Uso del framework de pruebas `autograder.py` para garantizar la integridad de las operaciones de álgebra de factores y la correcta transición de estados del modelo probabilístico.

### Uso de tecnologías:

Python y Numpy (Álgebra de factores y gestión de matrices de probabilidad).
