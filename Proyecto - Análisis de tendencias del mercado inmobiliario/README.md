# HOJA 1

## En los componentes de Tarjeta se muestra:

* El precio promedio de venta
* Precio minimo de venta
* Precio maximo de venta
* Total de viviendas
* Promedio de Area Habitable en Pies Cuadrados

## En el grafico medidor se muestra:

* El minimo de ventas
* El promedio de ventas
* El precio objetivo (se uso la opcion "Nueva Medida" en la columna de Datos en Vista de Informe)
* El maximo de ventas

## El grafico KPI muestra:

* Se evalua el total de ventas de las viviendas anualmente como Valor (suma)
* Se establece un objetivo de venta anual (Se crea Nueva Medida) como Destino
* Se evalua el objetivo con la evolucion anual (Eje de Tendencia)

## El segundo grafico KPI muestrea:

* Las ventas mensuales por cada año contra valor objetivo mensual

## En el grafico de columnas agrupadas se visualiza:

* El promedio de ventas por barrio junto a barras de error para mostrar la variabilidad de los presios mediante la desviacion estandar

## En el grafico de lineas se visualiza:

* La tendencia que relaciona los meses del año que se venden viviendas con aquellas viviendas de mayor tamaño

## En el grafico de areas 100% apiladas se muestra:

* Como contribuye el tipo de vivienda al precio medio de vivienda a lo largo del tiempo

## En el grafico de columnas agrupadas y de lineas se muestra:

* La relación entre el tamaño promedio del lote y el precio promedio de venta en distintos vecindarios a lo largo del tiempo. Su objetivo es identificar si un mayor tamaño de terreno se traduce en un mayor valor de reventa o si el precio está más influenciado por la ubicación y la optimización del espacio.

---

# HOJA 2

## En el grafico circulas se muestra:

* El total de ventas por barrio.

## En el Tree Map se muestra:

* La relacion de ventas totales en relacion a la calidad y condicion de la vivienda.

## En el grafico de embudo se representa:

* El proceso de seleccion de viviendas para que un potencial comprador filtre viviendas progresivamente desde el total disponible hasta un grupo adecuado para el. (Año de construcción mayor que 2000, calidad de vivienda mayor que 7, área habitable mayor que 10000, precio de venta menor que 250000)

## En el primer componente grafico de tabla se muestran las columnas:

* Neighborhood,
* OverallQual (Promedio),
* YearBuilt (Promedio),
* SalePrice (Suma).
* Al campo OverallQual se le aplica un formato condicional para cambiar el Color de Fondo, agregando un color rojo a valores minimos y un color verde a valores maximos.

## En el componente grafico de matriz se muestra:

* El tipo de vivienda residencial que existe por barrio y el precio medio que tiene, tomando en cuenta para cada barrio el OverallQual.
* En el promedio de SalePrice se le aplica un formato condicional de Color de Fuente, aplicando colo rojo para los promedios mas bajos, aplicando color verde a los promedios mas altos y a los promedios medios aplicando un color amarillo.
* Se agrega minigrafico al campo Promedio SalePrice para ver la evolucion del precio a lo largo del tiempo.

## En el grafico de Cascada se muestra como afectan ciertas caracteristicas de la vivienda al total de ventas a lo largo del tiempo:

* Como afecta la tendencia de ventas de viviendas con cierta calidad (OverallQual) con respecto a lo que se facturo en un respectivo año.

---

# HOJA 3

## En el grafico de Cintas se muestra:

* La evolución anual de las ventas totales acumuladas (Suma de SalePrice) clasificadas por el nivel de calidad de las viviendas (OverallQual, del 1 al 10). Muestra qué categoría de calidad aporta más ingresos al mercado en cada año y visualiza el cambio de posiciones (ranking) entre los distintos niveles de calidad a lo largo del tiempo.

## En el grafico de Dispersion se muestra:

* La evaluacion de la relación entre la superficie del lote (LotArea) y el precio de venta (SalePrice) para cada propiedad individual. Incluye una línea de tendencia (regresión lineal) que permite visualizar la correlación general entre ambas variables e identificar valores atípicos (outliers) o patrones por vecindario.

## En el grafico de Mapa se muestra:

* La ubicacion de los vecindarios

## En el grafico de Mapa ArcGIS for Power BI se muestra:

* Todas las viviendas que pertenecen a un vecindario representado por un color. Por temas de funciones basicas y no de paga, solo se pueden representar mediante color 10 vecindarios.
