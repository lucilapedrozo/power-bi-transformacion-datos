Conectividad y Transformación de Datos en Power BI
Descripción

El objetivo de esta práctica fue preparar una base de datos de ventas para su posterior análisis en Power BI. Para ello, se importó el archivo original y se realizaron diferentes procesos de limpieza y transformación utilizando Power Query.

El proceso permitió obtener información más clara, consistente y organizada, separando finalmente los datos de clientes de los datos correspondientes a las transacciones.

1. Transformaciones realizadas

Las transformaciones se realizaron en el siguiente orden:

Se importó el archivo de ventas en Power BI Desktop.
Se ingresó al Editor de Power Query para realizar la limpieza de los datos.
Se reemplazaron los nombres técnicos de las columnas por nombres descriptivos utilizando el formato snake_case.
Se corrigieron los tipos de datos de fechas, cantidades, precios, descuentos y totales.
Se trataron los valores nulos según el tipo de información.
Se eliminaron las filas duplicadas.
Se separó la información en dos tablas: clientes y transacciones.
Se eliminaron las transacciones que no tenían identificador.
Se recalcularon los totales de venta faltantes cuando existía información suficiente para hacerlo.
Finalmente, se aplicaron los cambios para cargar las tablas limpias en Power BI.

La base original contenía 949 filas. Luego de eliminar 48 registros duplicados, quedaron 901 registros. Posteriormente, se eliminó una transacción que no poseía id_operacion, obteniendo finalmente 900 transacciones válidas.

2. Renombrado de columnas

Los nombres técnicos originales fueron reemplazados por nombres más claros y comprensibles.

Algunos ejemplos son:

COD_OP → id_operacion
COD_CLI → id_cliente
NOM_CLI → nombre_cliente
MAIL_CLI → email_cliente
TEL_CLI → telefono_cliente
F_ALTA_CLI → fecha_alta_cliente
F_VTA → fecha_venta
COD_PROD → id_producto
DESC_PROD → nombre_producto
CANT → cantidad
PU_VTA → precio_unitario
DTO_PCT → descuento_pct
TOT_VTA → total_venta
COD_MON → moneda

Este cambio facilita la interpretación de los datos y el mantenimiento futuro del modelo.

3. Tipos de datos

Los tipos de datos fueron definidos según la información contenida en cada columna.

Las columnas fecha_alta_cliente y fecha_venta se configuraron como Fecha, ya que esto permite posteriormente realizar filtros temporales, agrupaciones por períodos y cálculos relacionados con fechas.

La columna cantidad se configuró como Número entero, debido a que representa unidades vendidas.

Las columnas precio_unitario, descuento_pct y total_venta se configuraron como Número decimal, ya que pueden contener valores con decimales.

Los identificadores y los campos descriptivos se conservaron como texto cuando contenían códigos alfanuméricos.

4. Tratamiento de valores nulos

Los valores nulos fueron tratados de acuerdo con el significado de cada columna y evitando eliminar información útil de forma innecesaria.

En descuento_pct, los valores nulos se reemplazaron por 0, interpretando que una transacción sin descuento informado corresponde a una venta sin descuento.

Los valores faltantes de total_venta no se reemplazaron directamente por cero, ya que hacerlo podría distorsionar los resultados. Cuando se disponía de cantidad, precio_unitario y descuento_pct, el total se reconstruyó mediante el cálculo:

cantidad × precio_unitario × (1 - descuento_pct)

De esta forma fue posible conservar la transacción y recuperar el importe utilizando los datos disponibles.

Los valores nulos en información de contacto, como email o teléfono, se conservaron porque su ausencia no invalida una transacción ni afecta directamente los cálculos de ventas.

En cambio, las transacciones sin id_operacion fueron eliminadas, ya que no podían identificarse correctamente como operaciones válidas.

5. Tratamiento de duplicados

Se eliminaron las filas completamente duplicadas antes de separar las tablas.

La base original tenía 949 registros y, luego de este proceso, quedaron 901, por lo que se eliminaron 48 filas duplicadas.

Esta limpieza evita contabilizar una misma operación más de una vez y, por lo tanto, previene errores en totales, promedios y otros indicadores que posteriormente puedan utilizarse en Power BI.

6. Separación entre clientes y transacciones

Para normalizar la estructura de la información se crearon dos tablas independientes dentro de Power Query.

Tabla clientes

Se conservaron los atributos propios del cliente:

id_cliente
nombre_cliente
email_cliente
telefono_cliente
ciudad_cliente
provincia_cliente
segmento_cliente
cliente_activo
fecha_alta_cliente

Luego se eliminaron los registros duplicados utilizando id_cliente, obteniendo 120 clientes únicos.

Tabla transacciones

Se conservaron los datos relacionados con cada operación:

id_operacion
id_cliente
fecha_venta
id_producto
nombre_producto
categoria_producto
cantidad
precio_unitario
descuento_pct
total_venta
moneda

Se mantuvo id_cliente en esta tabla porque funciona como campo de relación entre las transacciones y la tabla clientes.

Después de la limpieza se obtuvieron 900 transacciones con identificador válido.

Conclusión

El proceso realizado en Power Query permitió transformar una base de ventas desorganizada en un conjunto de datos más limpio, consistente y adecuado para el análisis.

La corrección de nombres y tipos de datos, el tratamiento de nulos y duplicados y la separación de clientes y transacciones permiten reducir errores y facilitan la construcción posterior del modelo de datos y de las visualizaciones en Power BI.

De esta manera, los datos quedan preparados para continuar con las siguientes etapas del proyecto de análisis.
