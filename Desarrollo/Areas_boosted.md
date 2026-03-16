¡Sí! Esa es la **forma más orientada a objetos (POO)**:

- Cada submódulo (`areas1D.py`, `areas2D.py`, `areasCustom.py`) define una **clase** que encapsula sus operaciones.
    
- Dentro de cada clase puedes tener un **método `menu()`** que se encarga de mostrar opciones y llamar a otros métodos.
    

Así separas:

- **Control (los menús)** → dentro de cada clase.
    
- **Lógica de operaciones** → métodos de esa misma clase.
    

---

### Ejemplo con POO

#### `areas1D.py`

```python
class Areas1D:
    def menu(self):
        while True:
            print("\n--- Menú Áreas 1D ---")
            print("1. Longitud de un segmento")
            print("2. Perímetro de una línea cerrada")
            print("0. Volver al menú Áreas")

            opcion = input("Seleccione una opción: ")

            if opcion == "1":
                print("Resultado:", self.longitud_segmento())
            elif opcion == "2":
                print("Resultado:", self.perimetro_linea())
            elif opcion == "0":
                break
            else:
                print("Opción no válida.")

    def longitud_segmento(self):
        longitud = float(input("Ingrese la longitud: "))
        return longitud

    def perimetro_linea(self):
        perimetro = float(input("Ingrese el perímetro: "))
        return perimetro
```

---

#### `areas2D.py`

```python
class Areas2D:
    def menu(self):
        while True:
            print("\n--- Menú Áreas 2D ---")
            print("1. Rectángulo")
            print("2. Triángulo")
            print("0. Volver al menú Áreas")

            opcion = input("Seleccione una opción: ")

            if opcion == "1":
                print("Resultado:", self.area_rectangulo())
            elif opcion == "2":
                print("Resultado:", self.area_triangulo())
            elif opcion == "0":
                break
            else:
                print("Opción no válida.")

    def area_rectangulo(self):
        base = float(input("Base: "))
        altura = float(input("Altura: "))
        return base * altura

    def area_triangulo(self):
        base = float(input("Base: "))
        altura = float(input("Altura: "))
        return (base * altura) / 2
```

---

#### `areasCustom.py`

```python
class AreasCustom:
    def menu(self):
        while True:
            print("\n--- Menú Crea tu Figura ---")
            print("1. Definir figura personalizada")
            print("0. Volver al menú Áreas")

            opcion = input("Seleccione una opción: ")

            if opcion == "1":
                print("Resultado:", self.crear_figura())
            elif opcion == "0":
                break
            else:
                print("Opción no válida.")

    def crear_figura(self):
        # Aquí puedes poner cualquier lógica personalizada
        print("Definiendo figura...")
        return 0
```

---

#### `areas.py`

```python
from areas1D import Areas1D
from areas2D import Areas2D
from areasCustom import AreasCustom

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
                Areas1D().menu()
            elif opcion == "2":
                Areas2D().menu()
            elif opcion == "3":
                AreasCustom().menu()
            elif opcion == "0":
                break
            else:
                print("Opción no válida.")
```

---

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
            print("Saliendo...")
            break
        else:
            print("Opción no válida.")

if __name__ == "__main__":
    main()
```

---

### Ventajas de este enfoque en POO

- Cada **módulo** define una **clase responsable** de su área.
    
- Las operaciones son **métodos de instancia**, más limpio y extensible.
    
- Si en el futuro quieren añadir más cálculos (ej. círculos, polígonos), solo añaden un método en la clase correspondiente.
    
- Facilita **tests unitarios**, porque se pueden probar los métodos sin necesidad de ejecutar los menús.
    

---

¿Quieres que lo deje todavía más **“escalable”**, es decir, que los menús se generen automáticamente leyendo los métodos disponibles de cada clase (con reflexión), en lugar de escribir manualmente cada `if`?