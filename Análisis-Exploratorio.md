Los datos de partida de este proyecto se encuentran alojados en el directorio [/Data/Original-Data/](https://github.com/albertorekena/master-data-science/tree/master/Data/Original-Data) del repositorio. Su estructura es:
* 23 Archivos tipo csv que contienen cada uno de ellos los datos recogidos en 1 mes, desde 2017.05 hasta 2019.03.
* Cada uno de los 23 archivos ocupan entre 14 y 18 MB en memoria. En total son 349MB.
* Sus variables son:
    * Startclock Day → Fecha del envío
    * Product Code → Tipo de envío
    * Origin Country → País de origen
    * Destination Country → País de destino
    * Weight → Peso del envío
    * Volumetric Weight → Peso volumétrico del envío

Una vez creado un único dataframe a partir de todos estos datos originales, se realizan en él básicamente 2 acciones:
* Sustitución de NaN's de la variable 'Startclock Day', utilizando el método ffill, se rellena con la fecha del registro anterior.
* Eliminamos todos los registros con fecha superior a '2019-03-31' de la variable 'Startclock Day', puesto que son envíos recolocados y distorsionan la información que podamos obtener del dataset.

**Nuestro objetivo en el proyecto será, a partir de este dataframe, realizar predicciones para cualquier país ('Destination Country') y producto ('Product Code') de manera automática.**

