Los datos utilizados en este proyecto tienen su origen en una empresa real, sin embargo **han sido transformados para mantener la privacidad**.

En cuanto a los datos originales, sólo están disponibles para ciertos usuarios internos. La descarga de los mismos se consigue realizando peticiones desde una web interna a una base de datos tipo MongoDB, especificando el país y el rango de fechas. El resultado final de las peticiones genera ficheros de tipo csv.

Las variables que finalmente se seleccionaron para la realizar este proyecto son:

* Startclock Day → Fecha del envío
* Product Code → Tipo de envío
* Origin Country → País de origen
* Destination Country → País de destino
* Weight → Peso del envío
* Volumetric Weight → Peso volumétrico del envío

En este repositorio, los datos con los que se ha trabajado, se encuentran en los directorios [/Data/](https://github.com/albertorekena/master-data-science/tree/master/Data) y [/Data/Original-Data/](https://github.com/albertorekena/master-data-science/tree/master/Data/Original-Data).