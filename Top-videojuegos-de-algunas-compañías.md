# Videojuegos de compañías

Echaremos un vistazo a los mejores juegos de estos editores

## Como visualizar el top de videojuegos de tu compañía favorita

![Nintendo](https://github.com/SebastianMM-96/K-Means-on-VideoGame-Sales/blob/master/img/Nintendo.gif)

Con el siguiente comando, podemos visualizar el top de videojuegos de cada una de las empresas que están almacenadas en el conjunto de datos. 

```
import plotly.offline as py
colorscale = "RdYlBu"

Nintendo_ = FigFact.create_table(df[df.Publisher == 'Nintendo'].sort_values
                                 (by = 'Global_Sales', ascending=False)[['Publisher','Name','Global_Sales']][:5], colorscale)
py.iplot(Nintendo_)
```

Por ejemplo, si deseamos visualizar el top de videojuegos de la empresa 'EA', lo único que debemos de modificar es la variable 'Publisher', de la siguiente forma: 

```
[df.Publisher == 'Electronic Arts']
```

