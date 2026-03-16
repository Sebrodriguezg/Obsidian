Te entiendo perfectamente, y sí, **se puede hacer así y de hecho es una muy buena práctica** porque divides el proyecto en módulos y cada uno se encarga de una sola cosa. Eso se llama **modularización**.

Te explico una posible estructura de archivos para tu caso:

```
calculadora/
│
├── main.py          # Punto de entrada, muestra el menú principal
├── areas.py         # Clase Areas, gestiona el submenú de áreas
├── areas1D.py       # Funciones/clase para áreas 1D (longitudes)
├── areas2D.py       # Funciones/clase para áreas 2D (superficies)
└── areasCustom.py   # Funciones/clase para "crea tu figura"
```

---

### Ejemplo de implementación

#### `areas1D.py`

```python
def calcular_area_segmento():
    longitud = float(input("Ingrese la longitud del segmento: "))
    return longitud  # área 1D = longitud
```

#### `areas2D.py`

```python
def calcular_area_rectangulo():
    base = float(input("Base: "))
    altura = float(input("Altura: "))
    return base * altura
```

#### `areasCustom.py`

```python
def calcular_area_personalizada():
    print("Aquí iría la lógica para crear tu propia figura.")
    return 0
```

#### `areas.py`

```python
import areas1D
import areas2D
import areasCustom

class Areas:
    def mostrar_menu(self):
        while True:
            print("\n--- Menú de Áreas ---")
            print("1. Áreas 1D")
            print("2. Áreas 2D")
            print("3. Crea tu figura")
            print("0. Volver al menú principal")
            
            opcion = input("Seleccione una opción: ")

            if opcion == "1":
                print("Resultado:", areas1D.calcular_area_segmento())
            elif opcion == "2":
                print("Resultado:", areas2D.calcular_area_rectangulo())
            elif opcion == "3":
                print("Resultado:", areasCustom.calcular_area_personalizada())
            elif opcion == "0":
                break
            else:
                print("Opción no válida.")
```

#### `main.py`

```python
from areas import Areas

def main():
    while True:
        print("\n=== Calculadora ===")
        print("1. Áreas")
        print("0. Salir")

        opcion = input("Seleccione una opción: ")

        if opcion == "1":
            Areas().mostrar_menu()
        elif opcion == "0":
            break
        else:
            print("Opción no válida.")

if __name__ == "__main__":
    main()
```

---

### Ventajas de hacerlo así

1. **Organización**: cada archivo tiene su responsabilidad (principio de responsabilidad única).
    
2. **Escalabilidad**: si mañana agregan más figuras o métodos, solo modifican el archivo correspondiente.
    
3. **Reutilización**: las funciones de `areas1D`, `areas2D` o `areasCustom` se pueden usar en otros proyectos.
    
4. **Claridad**: el `main.py` queda como el "controlador" que orquesta todo, y no se ensucia con lógica de cálculos.
    

---

¿Quieres que te prepare este mismo esquema pero usando **clases** en lugar de funciones (por ejemplo, una clase `Area1D`, otra `Area2D`, etc.), o prefieren manejarlo con funciones sencillas como en el ejemplo?