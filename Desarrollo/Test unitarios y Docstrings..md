#### *Sebastian Rodriguez Garcia* 
#### *20212107046*

## Pruebas unitarias con asserts. 

El archivo `calculadora.py` con la clase calculadora es:

``` python
"""

Módulo: calculadora_poo.py

Descripción:

Implementación de una calculadora básica usando Programación Orientada a Objetos (POO).

Incluye operaciones básicas (suma, resta, multiplicación y división).
Las pruebas unitarias se realizan mediante el uso de `assert`.

Ejecución de pruebas:
Desde la terminal, ejecuta:
python calculadora_poo.py

"""  
class Calculadora:

"""
Clase que implementa una calculadora básica.

Métodos disponibles:

- sumar(a, b)
- restar(a, b)
- multiplicar(a, b)
- dividir(a, b)

"""

def __init__(self):

"""Constructor de la clase Calculadora."""

pass

 
def sumar(self, a: float, b: float) -> float:

"""Devuelve la suma de dos números."""

return a + b
  
def restar(self, a: float, b: float) -> float:

"""Devuelve la resta de dos números."""

return a - b

def multiplicar(self, a: float, b: float) -> float:

"""Devuelve el producto de dos números."""

return a * b

  
def dividir(self, a: float, b: float) -> float:

"""

Devuelve el cociente de la división entre dos números.
Lanza una excepción si b es cero.

"""

if b == 0:

raise ZeroDivisionError("No se puede dividir entre cero.")

return a / b

  

if __name__ == "__main__":

# =====================================================

# PRUEBAS UNITARIAS CON ASSERT

# =====================================================

calc = Calculadora()


# ---- Pruebas del constructor ----

assert isinstance(calc, Calculadora), "Error: el objeto no es instancia de Calculadora"


# ---- Pruebas de sumar ----

assert calc.sumar(3, 5) == 8, "Error en sumar: 3 + 5 debería ser 8"

assert calc.sumar(-2, 7) == 5, "Error en sumar: -2 + 7 debería ser 5"


# ---- Pruebas de restar ----

assert calc.restar(10, 4) == 6, "Error en restar: 10 - 4 debería ser 6"

assert calc.restar(5, 10) == -5, "Error en restar: 5 - 10 debería ser -5"


# ---- Pruebas de multiplicar ----

assert calc.multiplicar(3, 4) == 12, "Error en multiplicar: 3 * 4 debería ser 12"

assert calc.multiplicar(-2, 6) == -12, "Error en multiplicar: -2 * 6 debería ser -12"


# ---- Pruebas de dividir ----

assert calc.dividir(10, 2) == 5.0, "Error en dividir: 10 / 2 debería ser 5.0"

assert calc.dividir(9, 3) == 3.0, "Error en dividir: 9 / 3 debería ser 3.0"


try:

calc.dividir(5, 0)

except ZeroDivisionError:

pass # Esperado

else:

raise AssertionError("Error: no se lanzó ZeroDivisionError al dividir entre cero")

print("Todas las pruebas unitarias con assert pasaron correctamente.\n")
  
# =====================================================
# MODO INTERACTIVO (opcional)
# =====================================================

calc = Calculadora()

print("Calculadora básica con POO\n")

a = float(input("Ingrese el primer número: "))
b = float(input("Ingrese el segundo número: ")) 

print("\nOperaciones disponibles:")
print("1. Suma")
print("2. Resta")
print("3. Multiplicación")
print("4. División")

opcion = input("\nSeleccione una opción (1-4): ")
 

if opcion == "1":
print(f"Resultado: {calc.sumar(a, b)}")

elif opcion == "2":
print(f"Resultado: {calc.restar(a, b)}")

elif opcion == "3":
print(f"Resultado: {calc.multiplicar(a, b)}")

elif opcion == "4":

try:
print(f"Resultado: {calc.dividir(a, b)}")

except ZeroDivisionError as e:
print(e)

else:
print("Opción no válida.")
```

Donde al ejecutarse con `python3 calculadora.py`

```bash
python3 calculadora.py 
Todas las pruebas unitarias con assert pasaron correctamente.

Calculadora básica con POO

Ingrese el primer número: 2
Ingrese el segundo número: 3

Operaciones disponibles:
1. Suma
2. Resta
3. Multiplicación
4. División

Seleccione una opción (1-4): 4
Resultado: 0.6666666666666666
```

Se puede evidenciar el funcionamiento correcto del código donde al inicio se ve Todas las pruebas unitaria con assert pasaron correctamente. lo que indica que las pruebas con asserts funcionan, si en las lineas de asserts se cambian:

```python
assert calc.sumar(3, 5) == 7, "Error en sumar: 3 + 5 debería ser 8"

assert calc.sumar(-2, 7) == 2, "Error en sumar: -2 + 7 debería ser 5"

```

la salida obtenida es:

```bash 
n3 calculadora.py 
Traceback (most recent call last):
  File "/home/sebastian/Documents/Desarrollo/Desarrollo/SD/UNITTEST/calculadora.py", line 60, in <module>
    assert calc.sumar(3, 5) == 7, "Error en sumar: 3 + 5 debería ser 8"
           ^^^^^^^^^^^^^^^^^^^^^
AssertionError: Error en sumar: 3 + 5 debería ser 8
```

## Documentación:

Para hacer el uso de la clase `__doc__` de pyhton se usa el siguiente archivo` verificar_docstrings.py`  situado en la misma carpeta de `calculadora.py`:

```python
"""
Módulo: verificar_docstrings_poo.py
-----------------------------------
Este script importa el módulo `calculadora_poo` y muestra sus docstrings:
- El del módulo
- El de la clase Calculadora
- Los de cada método implementado
"""  

import calculadora

# Imprime el docstring del módulo

print("══════════════════════════════════════════════════════════")
print(" Docstring del MÓDULO calculadora_poo:\n")
print(calculadora.__doc__)

# Imprime el docstring de la clase Calculadora

print("══════════════════════════════════════════════════════════")
print(" Docstring de la CLASE Calculadora:\n")
print(calculadora.Calculadora.__doc__)
  

# Imprime los docstrings de cada método
print("══════════════════════════════════════════════════════════")
print(" Docstring del MÉTODO sumar:\n")
print(calculadora.Calculadora.sumar.__doc__)
print("══════════════════════════════════════════════════════════")
print(" Docstring del MÉTODO restar:\n")
print(calculadora.Calculadora.restar.__doc__)
print("══════════════════════════════════════════════════════════")
print(" Docstring del MÉTODO multiplicar:\n")
print(calculadora.Calculadora.multiplicar.__doc__) 
print("══════════════════════════════════════════════════════════")
print(" Docstring del MÉTODO dividir:\n")
print(calculadora.Calculadora.dividir.__doc__)
```

Donde la salida correspondiente es:
```bash
(Desarrollo) sebastian@Sebastian-VivoBook:~/Documents/Desarrollo/Desarrollo/SD/UNITTEST$ python verificar_docstrings.py
══════════════════════════════════════════════════════════
 Docstring del MÓDULO calculadora_poo:


Módulo: calculadora_poo.py
Descripción:
    Implementación de una calculadora básica usando Programación Orientada a Objetos (POO).
    Incluye operaciones básicas (suma, resta, multiplicación y división).
    Las pruebas unitarias se realizan mediante el uso de `assert`.

Ejecución de pruebas:
    Desde la terminal, ejecuta:
        python calculadora_poo.py

══════════════════════════════════════════════════════════
  Docstring de la CLASE Calculadora:


Clase que implementa una calculadora básica.

Métodos disponibles:
    - sumar(a, b)
    - restar(a, b)
    - multiplicar(a, b)
    - dividir(a, b)

══════════════════════════════════════════════════════════
  Docstring del MÉTODO sumar:

Devuelve la suma de dos números.
══════════════════════════════════════════════════════════
  Docstring del MÉTODO restar:

Devuelve la resta de dos números.
══════════════════════════════════════════════════════════
  Docstring del MÉTODO multiplicar:

Devuelve el producto de dos números.
══════════════════════════════════════════════════════════
  Docstring del MÉTODO dividir:


Devuelve el cociente de la división entre dos números.
Lanza una excepción si b es cero.

```

Observando toda la documentación hecha anteriormente en el archivo original. 