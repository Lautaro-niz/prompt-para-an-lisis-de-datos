# prompt-para-an-lisis-de-datos
Plantilla de prompt reutilizable y blindada bajo el modelo R-I-T-A para generar scripts de Data Science en Python libres de errores de entorno y dialectos regionales.
# 🛠️ Toolkit de Ingeniería de Prompts: Generador de Scripts de Data Science (Anti-Errores)

Este repositorio contiene una guía metodológica y una **plantilla de prompt reutilizable** diseñada para estudiantes y profesionales de Ciencia de Datos e Inteligencia Artificial. 

El objetivo de este toolkit es permitir que cualquier usuario copie nuestro prompt validado, lo pegue en una IA generativa (como ChatGPT, Claude o Gemini) junto con la descripción de su propio archivo de datos, y obtenga un script de Python nativo listo para correr en VSCode sin fallos de entorno ni errores regionales.

---

## 🔬 El Origen: Aprendizaje por Ensayo y Error

Durante el desarrollo de pipelines de datos locales en entornos Windows y Office, identificamos que las IA suelen "alucinar" o generar código idealizado que no contempla las configuraciones regionales del software común. Esta plantilla fue blindada tras solucionar los siguientes errores críticos:

1. **El Dialecto del CSV en Español (Separadores cambiados):** Excel en sistemas en español no separa las columnas por comas (`,`), sino por puntos y comas (`;`) para resguardar los decimales. Esto produce fallos masivos de tipo `KeyError` en scripts comunes.
2. **Mutación de Codificación (Tildes rotas):** Las columnas con acentos (ej: *Día*, *Categoría*) cambian su mapa de bits según el editor (UTF-8 vs Latin-1/ANSI), haciendo que Python no encuentre las variables.
3. **Conversión de Decimales de Texto:** Las hojas de cálculo locales guardan los decimales con comas (ej: `16,3`), lo que colapsa las funciones matemáticas de Python que exigen puntos (`16.3`).
4. **Hilos de Renderizado Gráfico Vacíos:** Llamar al despliegue en pantalla (`plt.show()`) antes de guardar un gráfico (`plt.savefig()`) limpia el búfer de memoria de VSCode, exportando imágenes completamente en blanco.

---

## 🚀 Plantilla de Prompt Reutilizable (Modelo R-I-T-A Optimizado)

**¿Cómo usarla?** Copia el bloque de texto de abajo, reemplaza las etiquetas entre corchetes `[...]` con los datos de **tu propio archivo**, y pégalo en tu IA de preferencia.

```text
# ROLE: Actúa como un Senior Data Scientist experto en desarrollo de código local sobre entornos de VSCode. Tu meta es construir un script limpio, modular y estructurado en funciones independientes.

# CONTEXTO: Trabajaré con un archivo de datos local en formato [COLOCA AQUÍ EL FORMATO, EJ: .CSV] que registra información sobre [COLOCA AQUÍ DE QUÉ SE TRATA TU ARCHIVO]. 

Las variables clave que contiene mi archivo son: [LISTA AQUÍ LAS COLUMNAS DE TU ARCHIVO].

# INSTRUCCIONES DE DISEÑO DEFENSIVO (ANTI-ERRORES DE ENTORNO):
Para asegurar que el script se ejecute correctamente a la primera en cualquier computadora sin lanzar KeyErrors ni excepciones de tipo de dato, debes forzar de manera estricta las siguientes reglas en el código de Python:

1. DIALECTO REGIONAL (SEPARADORES): Configura la lectura del set de datos (ej: pd.read_csv) de forma híbrida para que soporte separadores por punto y coma (sep=';') y comas ordinarias de manera tolerante, contemplando las alteraciones que produce Excel en español.
2. CONTROL DE TEXTO CON ACENTOS (TILDES): Aplica una limpieza inmediata a los nombres de las columnas (.columns.str.strip()) para eliminar espacios ocultos, o implementa un mapeo aproximado que busque fragmentos de palabras. Esto evitará que el script se rompa si el archivo cambia su codificación (UTF-8 vs Latin-1).
3. SANITIZACIÓN DE DECIMALES: Si existen variables numéricas, asume que el software local pudo haber usado comas para los decimales (ej: 15,2). Programa un reemplazo automático de comas por puntos (.str.replace(',', '.')) antes de forzar la transformación a tipo numérico (pd.to_numeric).
4. SECUENCIA DEL CANVAS GRÁFICO: En las funciones de visualización (Matplotlib/Seaborn), posiciona la instrucción de guardado físico (plt.savefig) estrictamente ANTES de la instrucción de despliegue en pantalla (plt.show), evitando que el búfer de memoria se vacíe y genere archivos en blanco.

# TAREA:
Genera un script modular en Python usando funciones independientes para resolver:
1. Control de calidad de datos (conteo de registros, nulos y duplicados).
2. Reporte estadístico descriptivo impreso en la terminal (media, mediana, desvío estándar, máximos y mínimos).
3. Análisis de patrones y tendencias mediante un gráfico visual de barras o líneas bien formateado utilizando la librería Seaborn.
