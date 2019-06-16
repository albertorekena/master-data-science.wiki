Análisis de los envíos con destino a la unión Europea para el producto ('Product Code') "U".

## 1. Visualizaciones

Se encuentran disponibles para ser consultadas públicamente, a través de los siguientes enlaces:

* [Tableu - "Predicción de Envíos para Empresa de Logística"](https://public.tableau.com/profile/francisco8127#!/vizhome/TFM_15596026390350/Historia1)
* [Altair - "Predicción de Envíos para Empresa de Logística"](https://frmujica.github.io/analisis/)

## 2. Comprensión del Pasado

El histórico de datos abarca el periodo del “2017.05.01” al “2019.03.01”.
<br>
<br>
<img src="https://github.com/frmujica/TFM/raw/master/images/grafica1.png" width="auto">
<br>
<br>
Podemos ver en la gráfica, que a excepción de un bache para los meses de Noviembre de 2018, Diciembre 2018 y Febrero de 2019, el resto del los meses es bastante estable con tendencia al crecimiento.

Estas bajadas pueden ser debidas a decisiones empresariales, que se podrían analizar con el equipo financiero y de dirección de la compañía. En este caso, ya es sabido que estas caídas son debidas a separaciones dentro del grupo empresarial.

También observamos que los destinos con mayores envíos a los largo de las fechas son los países de Francia, Italia y Alemania.

Si tuviésemos acceso a los datos de los clientes, podríamos analizar cuales son los clientes top en estos destinos, los sectores en los que se mueven, qué tipo de mercancía transporta y otras variables. Esto abriría la posibilidad a otro tipo de clientes del mismo sector aplicando recursos comerciales tales como mejora de precios o campañas específicas, por nombrar algunos.

## 3. Situación Actual
<br>
<img src="https://github.com/frmujica/TFM/raw/master/images/grafica2.png" width="auto">
<br>
<br>
Si entendemos la situación actual como la fecha “2019.03.01”, podemos ver como en Marzo de 2019 se recuperan por completo. Recuperando la tendencia del resto del año, al igual que su media tanto de envíos por mes como envíos por destino.
<br>
<br>
***La empresa está obteniendo resultados positivos, resultado de una elaborada estrategia.***

## 4. Predicción

El modelo generado con **Prophet**, se ha entrenado con el 80% de los datos y se ha testeado con el 20% restante, el cual nos ha ofrecido una métrica bastante alentadora con un margen de error aceptable inicialmente.
<br>
<br>
<img src="https://github.com/frmujica/TFM/raw/master/images/grafica3.png" width="auto">
<br>
<br>
Y, se puede apreciar una tendencia de crecimiento lenta y constante.
<br>
<br>
<img src="https://github.com/frmujica/TFM/raw/master/images/grafica4.png" width="auto">
<br>
<br>
Para la previsión a dos meses vista, a partir de los datos disponibles, vemos esta mejora que ya nos indicaba la tendencia, con un crecimiento lento, pero constante para los siguiente meses, igualando o incluso mejorando los envíos para los mismos meses de años previos.
<br>
<br>
<img src="https://github.com/frmujica/TFM/raw/master/images/grafica5.png" width="auto">

||2017|2018|2019|
|:---:|:---:|:---:|:---:|
|Abril|NA|208379|**219.770**|
|Mayo|226713|222930|**222.930**|

Podemos ver en la comparativa una ligera mejora en las predicciones que se extraen del modelo. Lo cual no hace pensar que su media y varianza serán constantes con una tendencia de crecimiento lenta y constante.