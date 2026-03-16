Se va a realizar la regresión lineal del dataset de iris pero mediante el uso de SKLEARN .
```
#Importar las liberias 
import numpy as np 
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.datasets import load_iris #Cargar el dataset de irirs 
from sklearn.linear_model import LinearRegression #cargar el metodo de Regresion lineal 
from sklearn.model_selection import train_test_split #Cargar el metodo para realizar las particiones

```
Se cargan los datos como:
```
#Cargar kos datos de iris
iris=load_iris()
x=iris.data[:,:1]
y=iris.data[:,1:]
```
Y se Realiza la partición:
```
#Realizar la particion
x_train, x_test_, y_train, y_test_=train_test_split(x,y,test_size=0.2, random_state=42)
```
La semilla mas usada es random state 42
Se siguen los siguientes pasos 
```
#Creacion del modelo 

model=LinearRegression()

#Ajustar el modelo de los datos de entrenamiento

model.fit(x_train,y_train)



#realizar predicciones con lops datos de test.

y_pred = model.predict(x_test)


print(y_test ,y_pred)
#Calcular la diferencia al cuadrado
#Error cuadratico 
error_cuadratico=(y_test - y_pred)**2
print(error_cuadratico.mean())



#Visualizar los datos
plt.scatter(x_test , y_test, color='blue', label='Datos reales')
plt.plot(x_train , y_pred,  color='red', label='Datos Predichos')
plt.xlabel('Longitud del sepalo')
plt.ylabel('Ancho del sepalo')
plt.title('Regresion lineal de datos en IRIS')
plt.legend
plt.show()
```

Tarea:

Realizar, Para Datos.xlxs, Para realizar una Regresión Lineal Realizando diferentes tipos de Partición. Utilizando las métricas de skleran $R^2$