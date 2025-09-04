# NFL_Visualizacion

Este proyecto explora los factores que influyen en la asistencia a los partidos de la NFL, como el clima, la capacidad del estadio y el rendimiento de los equipos. El objetivo es visualizar la relación entre estas variables y el número de asistentes.

La metodología sigue el modelo de visualización de datos de Ben Fry, que abarca desde la adquisición y el procesamiento de los datos hasta la creación de una visualización estática.

Para poder correr este proyecto de manera local, necesitas las siguientes dependencias:

Python 3.x
Bibliotecas: numpy y pandas, matplotlib, seaborn
pip install pandas matplotlib

Además, este proyecto utiliza datos de la API de Visual Crossing para obtener la información del clima. Para que el código funcione, hace falta una clave de API y guardarla como una variable de entorno o en un archivo de configuración para que el script pueda acceder a ella.

En el archivo nfl_ben_fry.py, modifica la línea que busca la clave para que apunte a tu API Key. Alternativamente, si estás usando un entorno como Google Colab, puedes usar su funcionalidad de secretos para almacenar la clave.
