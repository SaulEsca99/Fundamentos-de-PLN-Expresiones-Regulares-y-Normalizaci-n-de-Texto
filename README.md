# Práctica 1: Fundamentos de PLN: Expresiones Regulares y Normalización de Texto

**Autor:** Escamilla Lazcano Saúl
**Grupo:** 5BV1
**Carrera:** Ingeniería en Inteligencia Artificial

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![spaCy](https://img.shields.io/badge/Librería-spaCy-blue.svg)](https://spacy.io/)
[![NLTK](https://img.shields.io/badge/Librería-NLTK-green.svg)](https://www.nltk.org/)
[![Matplotlib](https://img.shields.io/badge/Librería-Matplotlib-orange.svg)](https://matplotlib.org/)

## 🚀 Descripción General del Proyecto

Este repositorio documenta la Práctica 1, un estudio profundo de dos pilares fundamentales del Procesamiento de Lenguaje Natural (PLN), dividido en dos cuadernos de Jupyter:

1.  **`Practica1Parte1_...ipynb`**: Se enfoca en el **emparejamiento de patrones (Pattern Matching)**, la base de la extracción de información, utilizando **Expresiones Regulares (RegEx)** en Python.
2.  **`Practica1Parte2_...ipynb`**: Implementa un **pipeline de normalización de texto** de extremo a extremo, comparando el procesamiento en español e inglés y demostrando el uso de librerías clave de PLN como **`spaCy`** y **`NLTK`**.

---

##  notebooks/Practica1Parte1 - Expresiones Regulares (RegEx)

Esta sección demuestra la habilidad de manipular texto y extraer información estructurada a partir de datos no estructurados usando el módulo `re` de Python.

### Habilidades Demostradas

Se resolvieron 11 ejercicios prácticos que cubren:

* **Filtrado y Búsqueda de Patrones:**
    * Encontrar líneas que cumplen con condiciones de caracteres (ej. "r" seguida de "g").
    * Filtrar registros numéricos basados en un valor (ej. comidas con costo > 100.00).
    * Manejar límites de palabras (`\b`) para búsquedas precisas.

* **Búsqueda Avanzada (Lookaheads):**
    * Uso de *lookaheads* (`?=...`) para encontrar líneas que contengan múltiples patrones en cualquier orden (ej. una "a" y un dígito).

* **Extracción de Datos:**
    * Extraer registros completos que coincidan con un patrón temporal (ej. películas producidas antes de 2002).
    * Manejar patrones multilínea y variaciones de mayúsculas/minúsculas (ej. encontrar "chocolate" en recetas).

* **Transformación y Sustitución (`re.sub`):**
    * **Formateo de Números:** Insertar comas en cifras de población (ej. `1361220000` → `1,361,220,000`).
    * **Compresión de IPv6:** Implementar la lógica de las reglas RFC 5952 para comprimir direcciones IPv6, eliminando ceros iniciales (`:0000:`) y colapsando el bloque más largo de ceros (`::`).

---

## notebooks/Practica1Parte2 - Pipeline de Normalización de Texto (PLN)

Esta es la sección central del proyecto, donde se aplica un pipeline de PLN para transformar texto crudo (no estructurado) en datos limpios, estructurados y listos para el análisis (como el *feature engineering* para modelos de Machine Learning).

### ⚙️ Justificación de Librerías (El Conocimiento NLP)

Una parte clave del proyecto fue la **selección informada de herramientas**. En lugar de usar una sola librería, se adoptó un **enfoque híbrido** para aprovechar las fortalezas de cada una:

* **`spaCy`**: Elegido como la base del pipeline por su **alto rendimiento** y sus modelos preentrenados de última generación. Su fortaleza principal es la **Lematización contextual**, que entiende el papel gramatical de una palabra (ej. si "caminar" es un verbo o un sustantivo) antes de normalizarla.
* **`NLTK` (Natural Language Toolkit)**: Se utilizó de forma complementaria por su robusto módulo de **Stemming**, específicamente el `SnowballStemmer`. `spaCy` intencionalmente no incluye *stemmers*, por lo que `NLTK` fue necesario para implementar y comparar esta técnica.

### 🧬 Pipeline de Normalización Implementado

El cuaderno aplica la siguiente secuencia de pasos tanto al texto en español como en inglés:

1.  **Tokenización:** El proceso de dividir el texto en unidades individuales (palabras o "tokens").
2.  **Limpieza de Texto:**
    * Conversión a minúsculas (para tratar "Hola" y "hola" como el mismo token).
    * Eliminación de signos de puntuación (`,`, `.`, `;`, etc.).
3.  **Eliminación de Stopwords:** Se filtran palabras comunes que no aportan valor semántico (ej. "el", "la", "de", "en", "the", "a", "is") para reducir el ruido.
4.  **Lematización (con `spaCy`):** Se reduce cada palabra a su forma base léxica o "lema" (su forma de diccionario).
    * *Ejemplo: "pensamos" → "pensar" | "running" → "run"*
5.  **Stemming (con `NLTK`):** Se reduce cada palabra a su raíz morfológica o "tallo" (tallo), que puede no ser una palabra real.
    * *Ejemplo: "lenguajes" → "lengu" | "computation" → "comput"*



### 📊 Análisis y Visualización

Para demostrar la efectividad del pipeline, se utilizan `matplotlib` y `Counter` para generar **visualizaciones de frecuencia** de palabras:

* **Antes de la Normalización:** Los gráficos muestran que las palabras más comunes son stopwords y puntuación (ruido).
* **Después de la Normalización:** Los gráficos revelan los términos semánticamente relevantes del texto, mostrando el éxito del proceso de limpieza.

---

## 🚀 Cómo Ejecutar

Este proyecto consiste en Jupyter Notebooks (`.ipynb`) y requiere un entorno compatible.

### Requisitos
* Python 3.x
* Jupyter (Lab o Notebook)
* Las librerías de Python listadas en `requirements.txt`.
* Modelos de lenguaje de `spaCy` para español e inglés.

### Pasos de Instalación

1.  **Clonar el repositorio:**
    ```bash
    git clone [URL-DE-TU-REPOSITORIO]
    cd [NOMBRE-DEL-REPOSITORIO]
    ```

2.  **Instalar dependencias de Python:**
    (Se recomienda crear un entorno virtual primero: `python -m venv venv` y `source venv/bin/activate`)
    ```bash
    pip install -r requirements.txt
    ```

3.  **Descargar los modelos de lenguaje de `spaCy` (¡Importante!):**
    ```bash
    python -m spacy download es_core_news_sm
    python -m spacy download en_core_web_sm
    ```

4.  **Iniciar Jupyter Lab:**
    ```bash
    jupyter lab
    ```

5.  Abre la carpeta `notebooks/` en Jupyter y ejecuta las celdas de `Practica1Parte1...` y `Practica1Parte2...`

---

## 📄 Contenido para `requirements.txt`

(Crea un archivo `requirements.txt` y pega esto para una fácil instalación)
```
jupyterlab
spacy
nltk
matplotlib
scikit-learn
```