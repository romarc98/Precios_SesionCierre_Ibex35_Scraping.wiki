Welcome to the Precios_SesionCierre_Ibex35_Scraping wiki!

Alumno: Marc Román Porras
Enlace: https://github.com/romarc98/Precios_SesionCierre_Ibex35_Scraping

Info de los puntos claves de la etsructura del proyecto:

Readme.txt contiene información en relación a la ejecución del proyecto para obtener los resultados correctamente.
respuestas.pdf contiene las respuestas  de la Práctica tal y como se disponen en las guía de la PEC”.

En general Readme.txt y respuestas.pdf contienen toda la información acerca de cómo se ha estructurado el proyecto de web scraping y como se han obtenido los ficheros .csv de resultado (output).

El proyecto se estructura de la siguiente manera tal y como se detalla en Readme.txt:
Precios_sesion_Ibex35
            Output <contiene los ficheros .csv obtenidos con web sraping>
                PreciosSesionEmpresasIbex35_01/mm/yy.csv
                PreciosSesionEmpresasIbex35_02/mm/yy.csv
                PreciosSesionEmpresasIbex35_03/mm/yy.csv
                (...)
            Src <contiene el fichero con el que se ha hecho el scraping>
                __init__.py
                ibex_scrapping.py 
            venv (library root) <entorno virtual de ejecución del proyecto>
            main_ibex35.py <fichero de ejecución para de scraping>
            plotting_IBEX35.py <fichero de ejecución de los gráficos>
            README.txt <instrucciones generales del proyecto/ejecución>
            requirements.txt <paquetes necesarios (detallado en Readme.txt)>
            License.txt <Licencia bejo la que se construye el proyecto (MIT)>
            respuestas.pdf <respuestas a los apartados de la PEC>
