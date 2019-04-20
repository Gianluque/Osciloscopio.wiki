###  Introducción al proyecto

El proyecto consiste en el desarrollo básico de un osciloscopio en donde se puedan visualizar cuatro canales, dos analógicos y dos digitales, para ello se utilizó el DEMOQE128 para la etapa de procesamiento y entramado de la data, la cual es enviada mediante un puerto serial a una interfaz desarrollada con MATLAB, en donde se mostrarán las señales adquiridas.

### Circuito de protección

Se implementó un circuito de protección para el microcontrolador el cual consiste de una etapa de regulación a 5V con un LM2940 y otra que se encarga de la adquisición de las señales de entrada. Para la adquisición de las señales analógicas se usó un LM249N y elementos de protección. En la adquisición de los canales digitales se usó un negador integrado ya que el microcontrolador funciona con lógica inversa y sus respectivos elementos de protección.


