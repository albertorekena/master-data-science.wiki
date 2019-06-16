La mejor predicción para el *producto estrella*, que es 'Product Code' = U en Francia, se ha conseguido con Prophet con un MAPE = 28,26%.

Se ha realizado la misma predicción utilizando una RNN y se ha logrado de un MAPE = 34.25% en la última ejecución del [notebook correspondiente](https://github.com/albertorekena/master-data-science/blob/master/Notebooks/03b.-Implementacion-RNN-a-df_U_FR.ipynb). Este resultado, no sólo es peor, sino que tampoco es fijo. Esto se debe al funcionamiento interno propio de la RNN que ofrece cierta variabilidad en el resultado final cada vez que es ejecutado.

Por tanto, **una vez validado Prophet como sistema apropiado para realizar las predicciones a escala** *(que era el objetivo que se marcó al principio de este proyecto)*, cabría considerar con los profesionales que van a hacer uso de estas predicciones, **si el MAPE obtenido, es aceptable o no**. Si no lo fuera, el objetivo sería trabajar con datos de los que fuera más fácil encontrar patrones de comportamiento, lo cual llevaría a predicciones con un MAPE mucho menor. Así, las futuras líneas de trabajo a proponer, serían:
* Agregar más la información, en lugar de utilizar observaciones diarias, usar semanales.
* Desagregar más la información. Conseguir que para el 'Product Code' la categorización no sea:
['B','U','P','D','W','C','N','T','Q','H','9','7','1','8','X','K','Y','I','V','M','L','E']
Sino, obtener otra de la empresa mucho más amplia, por productos o por familias de productos.