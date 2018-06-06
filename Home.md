Esta es la aplicación de la cámara aérea para rastrear pelotas de colores para el Laboratorio de Proyectos 3 de Abril-Julio 2018.

![Aplicación de Detección de Pelotas](https://github.com/SaidAlvarado/EC3883-ColorBallTracker/blob/master/figures/wiki/wiki_figure_1.png)

Esta aplicación recibe el video de una cámara, ubica una marcador AR en la imagen, y procede a usarlo para proporcionar una de vista aérea de la imagen mediante una corrección de perspectiva. En esa imagen se ubica la presencia de un Marcador de Realidad Aumentada para que marque el origen **(0,0)** de la cancha en la **esquina inferior izquierda**. 
El marcador usado es el siguiente:

<p align="center">
  <img width="200" height="200" src="https://github.com/SaidAlvarado/EC3883-ColorBallTracker/blob/master/figures/marker_27.jpg">
</p>


# Opciones del GUI:

La interfaz gráfica consiste de 2 partes. Una te muestra la imagen que está viendo la cámara, y otra que muestra la imagen corregida. Esta segunda tiene las siguientes opciones:


<p align="center">
  <img src="https://github.com/SaidAlvarado/EC3883-ColorBallTracker/blob/master/figures/wiki/wiki_figure_2.png">
</p>

1. **Track AR Marker:**  
    - **1**: El programa activamente busca el marcador AR para recuadrar la pista en la vista aérea.
    - **0**: El programa recuerda la última corrección que hizo y la sigue usando en vez de intentar conseguir el marcador nuevamente (Bueno para evitar vibraciones en la imagen).
2. **Field Length \[cm\]**: 
El tamaño de la cancha en pantalla es modificable. Este es el largo de la cancha en centímetros, como está definido en la figura.
3. **Field Width \[cm\]**: 
El tamaño de la cancha en pantalla es modificable. Este es el ancho de la cancha en centímetros, como está definido en la figura.
4. **Reset Tracked Colors**:
Presiona este slider para resetear las pelotas que están siendo rastreadas en la pantalla. Con moverlo de posición basta, no importa en qué posición quede.


# Instrucciones de Uso:

Estas instrucciones asumen que se tiene el programa instalado en la carpeta portátil  de **WinPython**.

1. Iniciar el command prompt de powershell incluido en la carpeta "WinPython Powershell Prompt.exe", como se ve en la figura.
<p align="center">
  <img width="70%" height="70%" src="https://github.com/SaidAlvarado/EC3883-ColorBallTracker/blob/master/figures/wiki/wiki_figure_9.png">
</p>
El terminal de comandos debería verse como alguno de los siguientes 2:
<p align="center">
  <img width="70%" height="70%" src="https://github.com/SaidAlvarado/EC3883-ColorBallTracker/blob/master/figures/wiki/wiki_figure_9.png">
</p>

2. Usar siguiente comando para moverte desde la carpeta predeterminada de inicio a la carpeta donde está la aplicación: 
```bash
cd ..\Ball_Locating_Server
```

3. Iniciar la aplicación con el siguiente comando. Donde el número **1** es el número de la cámara que se quiere usar. Puede ser 0, 1, 2, depende de cuántas cámaras tengas conectadas a tu computadora.
```bash
python main.py -c 1
```
4. hola 