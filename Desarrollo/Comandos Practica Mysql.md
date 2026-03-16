# Sebastian Rodriguez Garcia -20212107046

## Diapositiva 1 "La Declaración"

1)
```sql
-- Seleccionamos la base de datos que vamos a usar
USE db_inmobiliaria;
```

![[Pasted image 20250910223552.png]]2)  selecciona todos los registros de Ventas
```sql
   SELECT * 
FROM Ventas;
```
![[Pasted image 20250910224153.png]]
3)Usa SELECT para traer las columnas de ID_zona, venta y ID_cliente
```sql
-- Seleccionamos columnas específicas de la tabla ventas
SELECT ID_zona, Venta, ID_Cliente
FROM ventas;
```
![[Pasted image 20250910224436.png]]
4)Con SELECT trae ahora solo venta y dale otro nombre con AS a la
```sql
-- Seleccionamos la columna Venta y la renombramos como Monto_Venta
SELECT Venta AS Monto_Venta
FROM ventas;
```
![[Pasted image 20250910225636.png]]
5) Obtén una columna que te muestre la venta + IVA (16%) y nómbrala diferente 
```sql
-- Seleccionamos la columna Venta y le sumamos el 16% de IVA, renombrando el resultado como Venta_con_IVA
SELECT Venta * 1.16 AS Venta_con_IVA
FROM Ventas;
```
![[Pasted image 20250910225758.png]]
## Diapositiva 2 "La Clausula"
1) Traer todas las ventas de la zona 2
   ```sql
   -- Seleccionamos todas las columnas de las ventas que pertenecen a la zona 2
SELECT *
FROM Ventas
WHERE ID_zona = 2;
```
![[Pasted image 20250910230050.png]]
2) Todos las ventas mayores a 2,000,000
   ```sql 
   -- Seleccionamos todas las columnas de las ventas cuyo monto es mayor a 2,000,000
SELECT *
FROM Ventas
WHERE Venta > 2000000;
```
![[Pasted image 20250910230200.png]]
3) Todos los productos que sean del cliente 7
```sql 
-- Seleccionamos todas las columnas de las ventas realizadas por el cliente con ID 7
SELECT *
FROM Ventas
WHERE ID_Cliente = 7;
```
![[Pasted image 20250910230445.png]]
4) Trae toda la venta que sean menores a 1,000,000
```sql
-- Seleccionamos todas las columnas de las ventas cuyo monto es menor a 1,000,000
SELECT *
FROM Ventas
WHERE Venta < 1000000;
```
![[Pasted image 20250910230604.png]]
## Diapositiva 3 "Operadores AND"
1) Traer todas las ventas mayores o iguales a 1,500,000 en zona 2
```sql
-- Seleccionamos todas las columnas de las ventas mayores o iguales a 1,500,000 en la zona 2
SELECT *
FROM Ventas
WHERE Venta >= 1500000
  AND ID_zona = 2;
```
![[Pasted image 20250910231025.png]]
2) odos las ventas menores a 500,000 en la zona 2 que sean del vendedor 2
```sql
-- Seleccionamos todas las columnas de las ventas menores a 500,000 en la zona 2 y del vendedor 2
SELECT *
FROM Ventas
WHERE Venta < 500000
  AND ID_zona = 2
  AND ID_Vendedor = 2;
```
![[Pasted image 20250910231118.png]]
3) Todas las ventas mayores a 999,999 o que sean del vendedor 13
   ```sql
   -- Seleccionamos todas las columnas de las ventas mayores a 999,999 o que sean del vendedor 13
SELECT *
FROM Ventas
WHERE Venta > 999999
   OR ID_Vendedor = 13;
```
![[Pasted image 20250910231227.png]]
4) Trae toda la venta que NO sea del cliente 10
```sql
-- Seleccionamos todas las columnas de las ventas que no sean del cliente 10
SELECT *
FROM Ventas
WHERE NOT ID_Cliente = 10;
```
![[Pasted image 20250910231348.png]]
## Diapositiva 4 "Operador IN"
1) Obtén las ventas de la zona del 1 al 4
```sql
-- Seleccionamos todas las columnas de las ventas que pertenezcan a las zonas del 1 al 4
SELECT *
FROM Ventas
WHERE ID_zona BETWEEN 1 AND 4;
```
![[Pasted image 20250910231539.png]]
2) Obtén las ventas que haya realizado el consumidor 6,7, 8 y 9
```sql
-- Seleccionamos todas las columnas de las ventas realizadas por los clientes 6, 7, 8 y 9
SELECT *
FROM Ventas
WHERE ID_Cliente IN (6, 7, 8, 9);
```
![[Pasted image 20250910231717.png]]
3) Obtén las ventas que NO sean del vendedor 15, 21 y 35.
```sql
-- Seleccionamos todas las columnas de las ventas que no sean de los vendedores 15, 21 y 35
SELECT *
FROM Ventas
WHERE ID_Vendedor NOT IN (15, 21, 35);
```
![[Pasted image 20250910231842.png]]

## Diapositiva 5 "REGEXP (regular expression)"
1) Obtén los apellidos del personal de ventas que termine en “ez”
```sql
-- Seleccionamos los apellidos de los vendedores que terminan en "ez"
SELECT Apellido
FROM Vendedor
WHERE Apellido LIKE '%ez';
```
![[Pasted image 20250910232238.png]]
2) Agrega la columna de nombre para tener las 2 columnas, nombre y apellidos
```sql
-- Seleccionamos el nombre y apellido de los vendedores que terminan en "ez"
SELECT Nombre, Apellido
FROM Vendedor
WHERE Apellido LIKE '%ez';
```
![[Pasted image 20250910232357.png]]
3) Crea una consulta para tener los apellidos que terminen en “ez” o inicien en “sa”
```sql
-- Seleccionamos los apellidos que terminan en "ez" o que comienzan en "sa"
SELECT Apellido
FROM Vendedor
WHERE Apellido LIKE '%ez'
   OR Apellido LIKE 'sa%';
```
![[Pasted image 20250910232637.png]]
## Diapositiva 6 "ISNULL"
1) Tenemos un cliente que no tiene teléfono, necesitamos identificarlo para poder actualizar la base de datos, qué cliente es?
```sql
-- Seleccionamos todos los datos de los clientes que no tienen teléfono registrado
SELECT *
FROM Cliente
WHERE Telefono IS NULL
   OR Telefono = '';
```
![[Pasted image 20250910232844.png]]
## Diapositiva 7 "ORDER BY"
   1) Ordena la información de los vendedores por nombre en forma descendiente.
   ```sql
   -- Seleccionamos todas las columnas de los vendedores y los ordenamos por nombre de forma descendente
SELECT *
FROM Vendedor
ORDER BY Nombre DESC;
```
![[Pasted image 20250910233147.png]]
2)Ordena ahora los datos de los vendedores por nombre y después por apellido.
```sql
-- Seleccionamos todas las columnas de los vendedores y los ordenamos primero por nombre y luego por apellido
SELECT *
FROM Vendedor
ORDER BY Nombre ASC, Apellido ASC;
```
![[Pasted image 20250910233250.png]]
## Diapositiva 8 "Limit"
1) Limita las ventas a los primeros 10 registros. 
```sql
-- Seleccionamos todas las columnas de las ventas, limitando los resultados a los primeros 10 registros
SELECT *
FROM Ventas
LIMIT 10;
```
![[Pasted image 20250910233517.png]]
2)Limita la venta a los registros entre el 50 y el 100.
```sql
-- Seleccionamos todas las columnas de las ventas, mostrando los registros del 50 al 100
SELECT *
FROM Ventas
LIMIT 50, 51;
```
   ![[Pasted image 20250910233620.png]]
