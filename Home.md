Este proyecto ha sido realizado por Carlos Díez Domínguez (cdiezdo) y Jacobo Osorio Ríos (josorio1) para la Práctica 2 de la asignatura "Tipología y ciclo de vida de los datos" del Máster en Ciencia de Datos de la UOC. A continuación presentamos la estructura del repositorio:

El dataset está compuesto de dos carpetas:

**data**: aquí se encuentran los dos CSV originales, así como el csv final, que se llama *winequality_combinado.csv*

**src**: aquí se puede encontrar el código realizado para la práctica. Hemos dividido cada una de las tareas realizadas
en su propio archivo .py, por lo que en total hay 5 archivos:

    - limpieza.py: limpieza de datos
    - normalidad_homogeneidad.py: estudio de la normalidad y varianza
    - correlacion.py: estudio de la correlación de las variables.
    - ttest.py: estudio mediante t-test de las variables y grupos del conjunto
    - logreg: entrenamiento y evaluación de un modelo para predecir si un vino es tinto o blanco.

Asimismo, adjuntamos también la memoria de la práctica en *memoria.pdf* y los paquetes a descargar en caso de querer usar el repositorio en *requirements.txt*.
 