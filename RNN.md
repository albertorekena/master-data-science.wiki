Una **RNN o Recurrent Neural Network** es un tipo de red neuronal donde los outputs de las neuronas también pueden ser inputs de las mismas, haciendo que éstas se retroalimenten y que, por tanto, exista la posibilidad de que la información persista. Esta propiedad es muy adecuada en series temporales, donde las predicciones se hacen en base a un histórico.
<br>
<br>
<img src="https://github.com/albertorekena/master-data-science/blob/master/images/rnn-arquitecture.png"/>
<br>
<br>
En nuestro caso, utilizaremos a través de Keras, una RNN con un sistema **LSTM (Long Short Term Memory)**, que es el más utilizado actualmente.
<br>
<img src="https://github.com/albertorekena/master-data-science/blob/master/images/lstm-arquitecture.png"/>
<br>
<br>
En este proyecto se creará una red neuronal con la arquitectura comentada anteriormente, y que consistirá en *1 capa de 150 neuronas*. Para el aprendizaje de la red, **se tendrá en cuenta como input los 7 días previos al output**, que será la predicción final y que será de un día. Esto es así, porque la estacionalidad de la serie que se está trabajando es semanal, como se comprobó con Propet. Este proceso comentado se repetirá a lo largo de todo el histórico de datos disponibles. Una vez entrenada la red se realizará una predicción de 2 meses, de la misma forma que se hizo con Prophet, para poder comparar resultados.