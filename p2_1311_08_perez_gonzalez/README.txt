Práctica 2: Análisis Exploratorio de Datos y Preprocesamiento
Inteligencia Artificial – Curso 2026-2027

Autores:
- Alejandro González García
- Arturo Pérez Noces
Grupo de laboratorio: 1311
Pareja: 08

Contenido de la entrega:
- notebook.ipynb: Código y memoria completa de la práctica con el análisis exploratorio, estudio individual de variables, preprocesamiento (tratamiento de nulos, outliers, eliminación y recodificación), comprobación de estadísticas, visualizaciones (histogramas y gráficos de donut) y estudio de correlación mediante clustermap.
- data.csv: Conjunto de datos original de viviendas residenciales en Ames (Iowa, USA).
- data-description.txt: Descripción oficial de las variables del conjunto de datos.
- README.txt: Este fichero descriptivo de la entrega y notas de ejecución.

Instrucciones para la ejecución en los ordenadores del laboratorio:
- Ordenadores personales: NO se podrán usar según las normas del examen/entrega.
- En Windows: No existen problemas de permisos ni librerías estándar.
- En Linux (laboratorio):
  1. Al abrir Jupyter Notebook / JupyterLab, seleccionar el kernel llamado 'base' (que utiliza la versión Python 3.13), el cual permite la instalación de paquetes en espacio de usuario.
  2. Si alguna librería no estuviera disponible en el entorno del laboratorio (por ejemplo, 'scipy' para la función sns.clustermap del apartado 7), el propio notebook incluye una celda inicial al comienzo de la Sección 1 que comprueba e instala automáticamente la dependencia, o bien se puede ejecutar manualmente en una celda de código:
     !pip install scipy
