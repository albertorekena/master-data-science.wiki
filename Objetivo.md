
Realizar predicciones (forecasting) es una actividad central en muchas empresas. Saber cuál debería ser el precio futuro de un producto, o cuáles deberían ser los recursos destinados para conseguir un objetivo que se repite a lo largo del tiempo, ayuda a que éstas no sólo sean más eficientes sino también a evitar posibles cuellos de botella.

En este proyecto, se van a realizar predicciones de envíos para una **empresa de logística** utilizando el paquete [Prophet](https://facebook.github.io/prophet/), desarrollado por Sean J. Taylor y Benjamin Letham de Facebook. Son varios los motivos por los que se ha elegido este modelo:
* Es fácil realizar una primera predicción con resultados válidos.
* Fue diseñado para trabajar con datos parecidos a los que disponemos: de frecuencia diaria, en los que influyen los días laborables y determina un límite para el crecimiento de la predicción (saturating growth), lo que encaja muy bien en nuestro caso y hace que las predicciones sean más precisas.
* Es fácil de tunear. Después de una primera predicción y obtención de visualizaciones, se pueden realizar ajustes y obtener los siguientes resultados en un espacio corto de tiempo.

Una vez realizada la predicción con Prophet, también se hará con una **red neuronal tipo RNN** para comparar resultados.

Por tanto, **el objetivo de este proyecto es obtener predicciones de envíos de 2 meses para las distintas categorías de productos y los distintos países de manera ágil** y, que desde un primer momento, se puedan considerar como válidas en la mayoría de los casos.