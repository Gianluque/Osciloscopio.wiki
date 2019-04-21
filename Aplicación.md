## Introducción

La aplicación de osciloscopio se realizó mediante la guía de matlab “guide” o G.U.I. (Graphic User Interface) y consta de 2 partes principales que son el código de ejecución de la aplicación (en un archivo de texto con extensión .m) y una figura (en un archivo de extensión .fig).
 
La figura es la imagen que mostrará el osciloscopio al ejecutarse o en otras palabras, la interfaz que será accesible al usuario mientras que el código es el cuerpo de la aplicación que no es accesible al usuario ni se puede cambiar durante la ejecución de la aplicación.
![](https://github.com/Gianluque/Osciloscopio/blob/master/Interfaz.png)
***


El código consta de multiples funciones que se ejecutan de forma automática como interrupciones o al abrir y cerrar la aplicación. Estas funciones se pueden repartir en las siguientes 4 partes principales:
1. Una inicialización del objeto puerto serial de matlab y de las variables globales a usar en la aplicación que se realiza en la función de apertura de la aplicación “Osciloscopio_20_OpeningFcn” que se ejecuta antes del resto del código automaticamente.
2. La interrupción o “callback” de la función graficar “Graficar_Callback” que se ejecuta al pulsar el botón de graficar de la aplicación e inicia un ciclo constante que actualiza los datos leidos y los grafica dependiendo del estado de las otras funciones de la aplicación.
3. Interrupciones o callbacks de creación y cambio de estado para cada una de las otras funciones del código.
4. El llamado o solicitud de cierre de la aplicación o función “Osciloscopio_CloseRequestFcn” que automáticamente elimina el objeto correspondiente al puerto usado para poder tenerlo disponible de nuevo en caso de querer volver a abrir la aplicación.

## Primera Parte: Inicialización de variables
En la función “Osciloscopio_20_OpeningFcn(hObject, ~, handles, varargin)” se declaran las variables a utilizar en la aplicación. Por la estructura predefinida por matlab para GUI el código de la aplicación consta de funciones que son independientes pero pueden interactuar entre si lo que hace necesarias variables globales que puedan ser compartidas por varias funciones.
La declaración de estas variables sigue, en general, la siguiente sintáxis:
```C
%Variables utilizadas en la Aplicacion
 
%Bases de Amplitud
global Amplitud_ch1;
global Amplitud_ch2;
Amplitud_ch1=1;
Amplitud_ch2=1;
```
Es decir, una declaración de la variable como global (global Amplitud_ch1;) seguida de su inicialización de valor (Amplitud_ch1=1). 
Estas variables se deben declarar de nuevo en cada función que deba acceder a ellas o modificarlas como es el caso de la función de callback ejecutada al presionar el boton de graficar de la interfaz.
Como se puede ver en la función “Graficar_Callback(~, ~, handles)” justo después del seteo de parámetros propios de la función, se “declaran” nuevamente las variables globales que la misma necesita para operar. Sin embargo, en este caso no se inicializan de nuevo.
```C
%Variables globales a usar
global puerto;
global Amplitud_ch1;
global Amplitud_ch2;
global dac;
global time;
global ch1_plot;
global ch2_plot;
global digit_1;
global digit_2;

```
Las variables declaradas en “Osciloscopio_20_OpeningFcn(hObject, ~, handles, varargin)” sirven para configurar: La base de tiempo a la que grafica el osciloscopio, la amplitud de cada canal, el número de puntos al mismo tiempo en la gráfica, un factor de conversión digital-analógico y un arreglo de recepción de valores para cada canal a graficar que inicialmente comienza lleno de ceros.
Estas se encuentran agrupadas por propósito y comentadas dentro del código.
Adicionalmente se declara y configura otra variable global u objeto que hace de puente entre el puerto serial de la computadora y la aplicación:
```C
global puerto; %Crea el objeto puerto
puerto=serial('COM8','BaudRate',115200,'Terminator','LF');   %Configuracionde los parametros del puerto
fopen(puerto); %abre el puerto

```
Debe notarse que el nombre del puerto debe ser el mismo al que se conecte el DEMOQE (en nuestro caso 'COM8') o no se recibirán datos. De igual forma el baudrate debe coincidir con el usado en el protocolo de comunicación requerido para el muestreo deseado, es decir, el mismo que en el DEMOQE('BaudRate',115200,).
La función “Osciloscopio_20_OpeningFcn(hObject, ~, handles, varargin)” es una función generada automáticamente por matlab que se ejecuta siempre con la apertura de la aplicación; por ello se escogio para incluir la delaración e inicialización de las variables necesarias para ala operación del código general.
## Parte 2: callback a Graficar:
En el desarrollo de GUI de matlab el equivalente a las interrupciones son los callbacks. Por ello para la ejecución de la aplicación se escogio el callback del boton graficar en la interfaz como cuerpo principal del código.
Esto significa que, al presionar Graficar en la aplicación, se inicia el código escrito en la función “Graficar_Callback(~, ~, handles)”.

Esta función declara las variables globales y auxiliares a usar y luego inicia un ciclo “infinito” que se encarga de recolectar, desentramar y graficar los datos recibidos del microprocesador siguiendo los parámetros que el usuario indique mediante la interfaz gráfica; adicionalmente se encarga de “flushear” o limpiar cada cierto número de repeticiones los datos guardados en el objeto puerto para evitar graficar datos “viejos” y tener una gráfica en tiempo real.

Es importante notar que, por la manera en la que opera matlab, el botón Graficar se configuró en la interfaz “guide” del programa para aceptar callbacks o interrupciones. Esto significa que, si el usuario realiza un cambio en algun control de la GUI, cada vez que el ciclo grafica (cuando se ejecuta el comando drawnow) se interrumpe el ciclo y se ejecutan los callback que esten acumulados.
El efecto obtenido es que al cambiar un parámetro en la interfaz este se ve reflejado rápidamente en la gráfica.
La condición que mantiene el ciclo como “infinito” es la revisión del estado del selector On/Off en la GUI cuyo “handles” tendrá valor 1 para On y 0 para Off. Mientras el selector este en On el ciclo se repetirá indefinidamente.
Al iniciar el ciclo toma datos del objeto puerto y los guarda en un “buffer” auxiliar aux tras lo cual revisa cuantos ciclos van y de ser necesario limpia la memoria del puerto:
```C
    %busqueda de inicio y adquisicion de bytes
    aux=fread(puerto,[1,buffersize],'uint8'); 
        %flush del puerto
    flush=flush+1;
    if flush>2
    flushinput(puerto)
    flush=0;
    end
    i=1;
    while aux(i)>127
        i=i+1;
    end  
```

