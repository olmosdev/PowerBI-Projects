# Informe avanzado de ventas

En este proyecto se estructuran los datos partiendo de datos que estaban acomodados para tener una buena representacion visual. Se hace union de 2 hojas de excel para unificar datos en la hoja Presupuesto.

Acciones realizadas:

+ Se establecen encabezados

+ Se cambian tipos de los datos acorde a las columnas

+ Se eliminan columnas

+ Se renombran columnas

+ Se eliminan valores duplicados

+ Se eliminan valores nulos

+ Se cambian formato de fechas

+ Se separan los datos de una columna para separar numero y texto mediante un delimitador con el fin de solo conservar los numeros como estandar de ciertas columnas, ya que el texto "euros" era una anomalia en la estandarizacion.

+ Se convierten columnas a filas (Se anula la dinamizacion de las columnas seleccionadas)

+ Se genera una consulta combianda sobre la tabla Presupuesto. En dicha consulta se trabaja con la tabla Presupuesto y Region_Oeste tomando como referencia la columna Fecha. El Tipo de Combinacion es Externa Completa (se toman todas las columnas de ambas tablas). De esta manera se logran unir las columnas trabajadas de la columna Presupuesto y se extiende con la columna Region_Oeste.TotalVentasOeste

Lo anterior nos permite obtener como resultado un informe donde podemos observar las ventas de productos agrupados por categorias y subcategorias (por la naturaleza de los datos originales) con su respectiva fecha, asi como la suma total de las ventas por cada fecha y la cantidad de ventas por cada fecha.


