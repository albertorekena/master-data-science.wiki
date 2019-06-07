## 1. Por qué surje
[Prophet](https://facebook.github.io/prophet/) es un modelo para realizar series temporales que se encuentra entre los ARIMA y los del tipo Random Forest o redes neuronales tipo RNN, los cuales sin ser propios de este campo ofrecen resultados más que aceptables. Por un lado, no es inmediato configurar un modelo ARIMA para obtener unos resultados razonables, previamente se deben conocer características intrísecas de la serie temporal que se estudia. Por otro lado, los modelos más generalistas son inflexibles a la hora de incorporar patrones de comportamiento propios de las series temporales.

Por tanto, realizar una predicción temporal no es inmediato y es difícil de escalar, y es por ese motivo por el que aparece Prophet.

## 2. Funcionamiento interno
Prophet realiza las predicciones como si simplemente estuviera realizando el ajuste a una curva. Lo que lo aleja de los modelos típicos de las series temporales pero que le concede las siguientes ventajas respecto a estos:
* Las observaciones no tienen por qué estar espaciadas regularmente. Se puede trabajar con NaN's.
* No es necesario eliminar los outliers.
* Su implementación es extremadamente rápida

Al mismo tiempo, el core de Prophet:
* Detecta automáticamente cambios en la tendencia (trend) sea ésta lineal o logística.
* Determina la estacionalidad anual utilizando Seriers de Fourier.
* Trabaja la estacionalidad semanal con variables dummy.
* Tiene en cuenta las vacaciones propias del país del que se está realizando la predicción.

## 3. Metodología Analyst-in-the-Loop
Sean J. Taylor y Benjamin Letham crean un modelo que es muy fácil de implementar (Prophet). Pero no se limitan únicamente a ello pues su objetivo va más allá. Ellos quieren escalar las predicciones, pues en compañías como Facebook se necesitan un gran número de éstas. Por tanto, no sólo explican el funcionamiento de Prophet en el paper [https://peerj.com/preprints/3190.pdf](https://peerj.com/preprints/3190.pdf), sino que también explican la metodología Analyst-in-the-Loop que consiste en, utilizando Prophet, realizar la mejora de sus predicciones de manera ágil.

<img src="https://github.com/albertorekena/master-data-science/blob/master/images/Analyst-in-the-Loop.png" width="386" height="312"/>

Sus etapas son:
1. Modelling → Creación de la predicción.
2. Forecast Evaluation → La cual se puede realizar con herramientas del propio paquete.
3. Surface Problems → Analizando los resultados del paso anterior.
4. Visually Inspect Forecastas → Que también se pueden realizar con herramientas del propio Prophet.

Llegaríamos a una predicción óptima, realizando este proceso de manera iterativa y ajustando:
* Linear or Logistic Trend
* Saturating Growth → Límite de Crecimiento 
* Changepoints → Que podría indicar el lanzamiento de un nuevo producto o servicio al mercado, en el caso de una empresa.
* Holidays
* Seasonalities