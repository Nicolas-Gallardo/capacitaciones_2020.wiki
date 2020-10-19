## Desafío semanal:
El desafío de esta semana trataba sobre crear un freno de emergencia para al duckie-bot al encontrarse cerca de un patito para que no lo atropelle.

## Como enfrenté el desafío:
Para resolver el desafío, vi algunos fragmentos importantes de la capacitación correspondientes (tal como la relación de las medidas para obtener la distancia del patito al duckiebot) mientras desarrollaba la actividad. Para desarrollar el código fue necesario 'copypastear' el detector de patitos realizado en la misión anterior, utilizar las funciones escritas en el archivo README de la carpeta cap4 y calcular la distancia focal utilizando los datos entregados por el simulador, como la altura del panto en pantalla, su altura real y la distancia real.

Los conceptos vistos en clases fueron útiles para lograr el objetivo de la misión, ya que sin ellos no habría podido calcular las distancias.

Lo más complejo fue que durante el desarrollo cometí algunos errores en las funciones que me costó darme cuenta en un principio. Por ejemplo, cuando me acercaba al patito, el simulador se cerraba, y esto fue porque usé algunas funciones mal, y lo resolví en base a prueba y error.

## Aprendizaje:
Aprendí a como hacer que el duckiebot se detenga al encontrarse cerca de un pato con la visión computacional del desafío anterior. 
(El problema es que esto solo funciona cuando el patito se encuentra en el rango de visión de la cámara, por lo que el duckiebot podría atropellar al patito al momento de retroceder)