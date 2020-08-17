# K-Means on VideoGame Sales

## Sobre el conjunto de datos

Este conjunto de datos contiene una lista de videojuegos con ventas superiores a 100,000 copias. Fue generado a partir de la página https://www.vgchartz.com/.

El archivo incluye lo siguiente:

- Rango - Clasificación de las ventas totales
- Nombre - El nombre de los juegos
- Plataforma - Plataforma del lanzamiento de juegos (es decir, PC, PS4, etc.)
- Año - Año del lanzamiento del juego
- Género - Género del juego
- Editor - Editor del juego
- NA_Sales - Ventas en América del Norte (en millones)
- EU_Sales - Ventas en Europa (en millones)
- JP_Sales - Ventas en Japón (en millones)
- Other_Sales - Ventas en el resto del mundo (en millones)
- Global_Sales - Total de ventas en todo el mundo.

El conjunto de datos puede ser recuperado desde el siguiente enlace: [VideoGame Sales Data](https://www.kaggle.com/gregorut/videogamesales)

![Kaggle](https://github.com/SebastianMM-96/K-Means-on-VideoGame-Sales/blob/master/img/Kaggle.png)

***

## Mostrando el Top 100 Videojuegos
```
import plotly.graph_objs as go

trace1 = go.Scatter(
                    x = df.Rank,
                    y = df.NA_Sales,
                    mode = "markers",
                    name = "Estados Unidos",
                    marker = dict(color = 'rgba(28, 149, 249, 0.8)',size=8),
                    text= df.Name)

trace2 = go.Scatter(
                    x = df.Rank,
                    y = df.EU_Sales,
                    mode = "markers",
                    name = "Europa",
                    marker = dict(color = 'rgba(249, 94, 28, 0.8)',size=8),
                    text= df.Name)
trace3 = go.Scatter(
                    x = df.Rank,
                    y = df.JP_Sales,
                    mode = "markers",
                    name = "Japon",
                    marker = dict(color = 'rgba(150, 26, 80, 0.8)',size=8),
                    text= df.Name)
trace4 = go.Scatter(
                    x = df.Rank,
                    y = df.Other_Sales,
                    mode = "markers",
                    name = "Otros",
                    marker = dict(color = 'lime',size=8),
                    text= df.Name)
                    

data = [trace1, trace2,trace3,trace4]
layout = dict(title = 'Estados Unidos, Europa, Japon y otras ventas del Top 100 de VideoJuegos',
              xaxis= dict(title= 'Rank',ticklen= 5,zeroline= False,zerolinewidth=1,gridcolor="white"),
              yaxis= dict(title= 'Sales(In Millions)',ticklen= 5,zeroline= False,zerolinewidth=1,gridcolor="white",),
              paper_bgcolor='rgb(243, 243, 243)',
              plot_bgcolor='rgb(243, 243, 243)' )
fig = dict(data = data, layout = layout)
iplot(fig)
```

Del código anterior, sabemos que  el videojuego de Wii Sports ocupa el primer lugar y especialmente las ventas en Estados Unidos. Wii Sports es un videojuego deportivo desarrollado y publicado por Nintendo para la consola de videojuegos Wii. El juego fue lanzado en Estados Unidos junto con la Wii el 19 de noviembre de 2006, y fue lanzado en Japón, Australia y Europa al mes siguiente. El juego es una colección de cinco simulaciones deportivas, diseñadas para demostrar las capacidades de detección de movimiento del Wii Remote.

En segundo lugar tenemos al famoso Super Mario Bros. Es un videojuego de plataformas desarrollado y publicado por Nintendo. El sucesor del juego arcade de 1983, Mario Bros., fue lanzado en Japón en 1985 para la Famicom, y en Estados Unidos y Europa para Nintendo Entertainment System (NES) en 1985 y 1987 respectivamente. Los jugadores controlan a Mario, o a su hermano Luigi en el modo multijugador, mientras viajan por el Reino Champiñón para rescatar a la princesa Toadstool del antagonista, Bowser.


![MarioBros](https://github.com/SebastianMM-96/K-Means-on-VideoGame-Sales/blob/master/img/MarioBros.gif)

En el ranking tambien le siguen juegos como:

- Mario Kart Wii,
- Wii Sports Resort,
- Pokemon Red / Pokemon Blue,
- Tetris,
- New Super Mario Bros,
- Wii Play,
- New Super Mario Bros Wii,
- Duck Hunt


