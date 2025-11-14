[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/manuelchem/Laboratorio-Pr-ctico-ETL---EDA/blob/main/Laboratorio_1.ipynb)

El dataset contiene información detallada sobre vehículos eléctricos (BEV – Battery Electric Vehicle) e híbridos enchufables (PHEV – Plug-in Hybrid Electric Vehicle) registrados en distintos condados y ciudades del estado de Washington (EE.UU.).
Cada fila representa un vehículo registrado e incluye datos técnicos, geográficos y administrativos.

A. Análisis de datos
1. ETL (Extracción, Transformación y Carga)
Extracción (Extract)
•	Se montó Google Drive en Colab para acceder al archivo CSV:
•	El dataset se descargó desde la página de datos abiertos de EE. UU. (data.gov) con el nombre Electric_Vehicle_Population_Data.csv.
•	Se detectó automáticamente la codificación del archivo y luego se leyó con pandas.read_csv().
Transformación (Transform)
Se realizaron los siguientes pasos principales de limpieza y preparación:
1.	Eliminación de duplicados y valores faltantes
2.	Normalización de nombres de columnas
3.	Corrección de tipos de datos
4.	Creación de nuevas variables derivadas:
5.	Exportación final del dataset limpio

2. EDA (Análisis Exploratorio de Datos)
Se aplicaron métodos descriptivos para entender la estructura y comportamiento de los datos:
Hallazgos principales:
•	El modelo más antiguo registrado es de 1999 y el promedio de año es 2019.
•	Los condados King, Snohomish y Pierce lideran en cantidad de registros.
•	Seattle es la ciudad con mayor concentración de vehículos eléctricos.
•	Tesla es la marca con más unidades registradas, seguida por Chevrolet y Nissan.
B. Preguntas de Negocio
Se formularon tres preguntas clave para obtener información útil y visualizable:
1.	¿Cuál es la autonomía promedio por tipo de vehículo?
→ Los BEV tienen mayor autonomía que los PHEV, evidenciando el avance tecnológico de las baterías.
2.	¿Qué marcas tienen mayor cantidad de vehículos eléctricos registrados?
→ Tesla lidera ampliamente, seguida por Chevrolet y Nissan, reflejando su dominio del mercado eléctrico.
3.	¿Cuáles son las ciudades con más vehículos eléctricos en Washington?
→ Seattle concentra casi cuatro veces más vehículos que Vancouver, mostrando la centralización del mercado en zonas urbanas.
