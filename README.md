# Proyecto Final – Análisis Inicial y Selección de Problema

## Descripción

Este proyecto fue desarrollado en el contexto del curso de Machine Learning y tiene como objetivo aplicar metodologías de análisis exploratorio de datos (EDA), limpieza, preprocesamiento, ingeniería de variables y modelamiento predictivo utilizando distintos conjuntos de datos reales.

El trabajo contempla la exploración de múltiples datasets, la identificación de problemas potenciales para aprendizaje automático y la selección de un problema de interés para desarrollar modelos predictivos. Asimismo, busca evidenciar el aprendizaje adquirido durante el curso mediante la aplicación de buenas prácticas en ciencia de datos, validación de modelos, optimización de hiperparámetros e interpretación crítica de resultados.

---

# Conjuntos de Datos Analizados

Durante el desarrollo del proyecto se exploraron cuatro conjuntos de datos con características y objetivos distintos.

## 1. MENOPRED / Core_7 (Problema Seleccionado)

MENOPRED corresponde a una cohorte multicéntrica latinoamericana compuesta por mujeres participantes de distintos países de América Latina. El conjunto de datos incluye información clínica, cognitiva, sociodemográfica, reproductiva, hormonal y biomarcadores relacionados con el envejecimiento cerebral y el riesgo de demencia.

Entre las variables disponibles se incluyen:

* Historia reproductiva (edad de menarquia, menopausia, embarazos, paridad, terapia hormonal, entre otras).
* Biomarcadores hormonales.
* Variables cognitivas y funcionales.
* Factores cardiometabólicos.
* Variables sociodemográficas.
* Diagnóstico clínico (controles cognitivamente sanos y participantes con deterioro cognitivo o demencia).

Este dataset fue seleccionado como problema principal debido a su relevancia biomédica, complejidad analítica y potencial impacto en la investigación sobre salud cerebral de las mujeres en América Latina.

### Restricciones de acceso a los datos

El conjunto de datos Core_7 contiene información sensible de participantes humanos. Debido a restricciones éticas, regulatorias y de confidencialidad establecidas por los comités de ética correspondientes y por el Comité Ejecutivo de la cohorte, los datos originales no pueden ser compartidos públicamente.

Por esta razón, este repositorio no incluye la base de datos original. Sin embargo, se encuentran disponibles todos los notebooks, códigos, procedimientos analíticos, metodologías y documentación desarrollados durante el curso, con el propósito de evidenciar el proceso de aprendizaje y las competencias adquiridas en análisis de datos y Machine Learning.

---

## 2. Retail Sales Dataset

Conjunto de datos de ventas minoristas que contiene información sobre transacciones comerciales, características de clientes, categorías de productos y montos de venta.

Este dataset fue utilizado para desarrollar modelos de regresión orientados a la predicción de ventas, incorporando etapas de limpieza de datos, análisis exploratorio, ingeniería de variables temporales y optimización de modelos mediante GridSearchCV.

---

## 3. Video Game Sales Dataset (vgsales)

Base de datos histórica de ventas de videojuegos que incluye información sobre plataformas, géneros, editoras y ventas globales y regionales.

Fue utilizada para explorar relaciones entre características de los videojuegos y su desempeño comercial, permitiendo aplicar técnicas de análisis exploratorio y modelado predictivo.

---

## 4. Pokémon Dataset

Dataset descriptivo de especies Pokémon que contiene atributos relacionados con estadísticas de combate, tipos, generaciones y características de cada personaje.

Fue utilizado como caso de estudio para análisis exploratorio de datos, visualización y aplicación de algoritmos de clasificación y regresión.

---

# Resumen del EDA Inicial

Para cada uno de los conjuntos de datos se realizaron análisis exploratorios orientados a comprender la estructura y calidad de la información disponible.

Las actividades incluyeron:

* Revisión de dimensiones y tipos de variables.
* Identificación y tratamiento de valores faltantes.
* Detección de registros duplicados.
* Evaluación de distribuciones univariadas.
* Análisis de correlaciones entre variables.
* Identificación de posibles valores atípicos.
* Visualización de patrones y relaciones relevantes.
* Evaluación preliminar de variables predictoras y variables objetivo.

Estos análisis permitieron identificar fortalezas y limitaciones de cada conjunto de datos y apoyar la selección del problema final.

---

# Problema Seleccionado

Tras la evaluación comparativa de los cuatro datasets, se seleccionó el proyecto MENOPRED/Core_7 como caso principal de estudio.

La decisión se fundamentó en:

* Su relevancia científica y biomédica.
* La disponibilidad de variables clínicas, cognitivas, reproductivas y hormonales.
* La posibilidad de aplicar técnicas de Machine Learning para comprender factores asociados al riesgo de deterioro cognitivo y demencia.
* El potencial impacto de los hallazgos en salud cerebral de mujeres latinoamericanas.

### Objetivo General

Explorar la relación entre historia reproductiva, biomarcadores hormonales y factores clínicos asociados al riesgo de deterioro cognitivo y demencia en mujeres pertenecientes a una cohorte multicéntrica latinoamericana.

### Objetivos Específicos

* Realizar análisis exploratorios de las variables clínicas y reproductivas.
* Evaluar asociaciones entre factores hormonales y cognitivos.
* Desarrollar modelos predictivos utilizando variables relevantes.
* Comparar distintos enfoques de Machine Learning.
* Interpretar críticamente los resultados obtenidos.

---

# Instrucciones para Ejecutar

## Requisitos

Instalar las librerías necesarias:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Ejecución

1. Clonar este repositorio.
2. Abrir Jupyter Notebook o Jupyter Lab.
3. Ejecutar los notebooks en orden secuencial.
4. Revisar los resultados generados en cada sección.
5. Para los análisis asociados al dataset MENOPRED/Core_7 se requiere acceso autorizado a los datos originales, los cuales no se encuentran disponibles públicamente.

---

# Reproducibilidad

Los notebooks, scripts y procedimientos metodológicos incluidos en este repositorio permiten reproducir completamente el flujo analítico desarrollado durante el curso.

Debido a restricciones éticas asociadas al uso de datos humanos sensibles, algunos análisis requieren acceso autorizado a bases de datos protegidas. Por esta razón, únicamente se distribuyen los códigos y procedimientos utilizados, sin incluir los datos originales.

---

# Autora

**Nickole Marín-Díaz**

PhD Candidate in Social and Cognitive Neuroscience
Latin American Brain Health Institute (BrainLat)
Universidad Adolfo Ibáñez, Chile

### Rol en el proyecto

* Diseño del análisis.
* Limpieza y preprocesamiento de datos.
* Análisis exploratorio de datos (EDA).
* Ingeniería de variables.
* Desarrollo y evaluación de modelos de Machine Learning.
* Optimización de hiperparámetros.
* Interpretación de resultados.
* Elaboración de documentación técnica.

---

# Licencia

Este repositorio se distribuye exclusivamente con fines académicos y educativos.

Los notebooks, códigos y documentación pueden ser utilizados y adaptados para fines de aprendizaje, investigación y docencia, citando adecuadamente la fuente correspondiente.

Los datos originales asociados a la cohorte MENOPRED/Core_7 no están incluidos ni pueden ser redistribuidos debido a restricciones éticas, regulatorias y de confidencialidad establecidas por los responsables de la cohorte y los comités de ética correspondientes.
