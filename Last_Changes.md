
# Análisis del archivo `CMakeLists.txt`

Este archivo es la "receta" que le dice al sistema de compilación **CMake** cómo construir tu proyecto de C++. Su objetivo principal es tomar tu código C++ y convertirlo en un módulo que Python pueda importar y usar. Es el puente entre los dos lenguajes.

CMake

```
cmake_minimum_required(VERSION 3.12)
project(dirac_solver_core)

# Add pybind11
# You can install this system-wide or add it as a submodule.
# For this example, we assume it's findable by CMake.
find_package(pybind11 REQUIRED)

# Python Extension Module
# This command creates a Python module named "_core" from the source file "bindings.cpp".
# The "MODULE" keyword is crucial for building a loadable Python module.
pybind11_add_module(_core
    bindings.cpp
)

# Add include directories to the module target
target_include_directories(_core PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/potentials
    ${CMAKE_CURRENT_SOURCE_DIR}/boundaries
)

# Install the created module into the dirac_solver package directory
install(TARGETS _core DESTINATION dirac_solver)
```

---

## Desglose del Código

### 1. Configuración Inicial del Proyecto

CMake

```
cmake_minimum_required(VERSION 3.12)
project(dirac_solver_core)
```

- `cmake_minimum_required(VERSION 3.12)`: Esta línea establece la **versión mínima de CMake** que se necesita para procesar este archivo. Si alguien intenta compilar el proyecto con una versión más antigua, CMake mostrará un error.
    
- `project(dirac_solver_core)`: Aquí se le da un **nombre al proyecto**. En este caso, el proyecto se llama `dirac_solver_core`. Este nombre se usará internamente en variables de CMake.
    

---

### 2. Búsqueda de `pybind11`

CMake

```
find_package(pybind11 REQUIRED)
```

- `find_package(pybind11 REQUIRED)`: Esta es una instrucción clave. Le ordena a CMake que **busque la librería `pybind11`** en el sistema. `pybind11` es la herramienta mágica que permite exponer funciones de C++ a Python. La palabra `REQUIRED` significa que si CMake no encuentra `pybind11`, el proceso de configuración fallará inmediatamente. Es una dependencia obligatoria.
    

---

### 3. Creación del Módulo de Python

CMake

```
pybind11_add_module(_core
    bindings.cpp
)
```

- `pybind11_add_module(...)`: Esta es una función especial que provee `pybind11`. Su propósito es simplificar enormemente la creación de un módulo de extensión de Python.
    
- `_core`: Es el **nombre que tendrá el módulo de Python compilado**. Una vez construido, se generará un archivo llamado `_core.so` (en Linux/macOS) o `_core.pyd` (en Windows). Desde Python, podrás hacer `import _core`. El guion bajo `_` es una convención para indicar que es un módulo interno de bajo nivel.
    
- `bindings.cpp`: Este es el **archivo fuente de C++** que contiene el código que se va a compilar. Específicamente, este archivo (`bindings.cpp`) contendrá las "traducciones" o "enlaces" (bindings) para que Python sepa cómo llamar a las funciones de C++.
    

---

### 4. Configuración de Directorios de Inclusión

CMake

```
target_include_directories(_core PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/potentials
    ${CMAKE_CURRENT_SOURCE_DIR}/boundaries
)
```

- `target_include_directories(_core PRIVATE ...)`: Esta instrucción le dice al compilador **dónde buscar archivos de cabecera (`.h`, `.hpp`)** cuando esté compilando el módulo `_core`.
    
- `${CMAKE_CURRENT_SOURCE_DIR}`: Es una variable de CMake que representa la carpeta actual (es decir, `cpp_src/`). Esto permite que el compilador encuentre cualquier archivo de cabecera que esté en la raíz de `cpp_src`.
    
- `${CMAKE_CURRENT_SOURCE_DIR}/potentials`: Añade la subcarpeta `potentials` a la ruta de búsqueda. El compilador buscará aquí los archivos de cabecera relacionados con los potenciales (ej. `Coulomb.h`).
    
- `${CMAKE_CURRENT_SOURCE_DIR}/boundaries`: Similarmente, añade la subcarpeta `boundaries` para los archivos de cabecera de las condiciones de contorno.
    

---

### 5. Instalación del Módulo

CMake

```
install(TARGETS _core DESTINATION dirac_solver)
```

- `install(...)`: Esta regla define qué hacer cuando se ejecuta el comando de instalación (por ejemplo, `make install`). Es crucial para empaquetar la librería correctamente.
    
- `TARGETS _core`: Especifica **qué** se va a instalar. En este caso, es nuestro módulo compilado `_core`.
    
- `DESTINATION dirac_solver`: Especifica **dónde** se va a instalar. El archivo `_core.so` o `_core.pyd` se copiará dentro de una carpeta llamada `dirac_solver`. Esto es para que la estructura final del paquete de Python sea correcta y se pueda importar el módulo desde el paquete principal (ej. `from dirac_solver._core import ...`).
    

### En Resumen

Este archivo `CMakeLists.txt` es el **director de orquesta** de la parte C++ del proyecto. Su misión es:

1. Verificar que tienes las herramientas necesarias (`CMake` y `pybind11`).
    
2. Tomar el código C++ de `bindings.cpp` (y los headers que este use).
    
3. Compilarlo y crear un archivo de módulo (`_core`) que Python pueda entender.
    
4. Preparar el módulo para que se instale en el lugar correcto dentro del paquete final de Python.
------------------------


---

# Análisis del archivo `DiracMatrices.h`

Este archivo de cabecera (`.h`) es la **base matemática** del núcleo en C++. Su función es definir las estructuras de datos fundamentales para la ecuación de Dirac: los **espinores** y las **matrices 4x4**. También define las operaciones aritméticas básicas que se pueden realizar con ellos. Piensa en este archivo como la "caja de herramientas de álgebra lineal" del proyecto.

C++

```
#pragma once

#include <complex>
#include <array>
#include <vector>

namespace Dirac {

using complex = std::complex<double>;

// Una estructura envolvente para el espinor para asegurar que ADL funcione para sobrecargas de operadores.
struct Spinor {
    std::array<complex, 4> components;

    Spinor() : components({complex(0,0), complex(0,0), complex(0,0), complex(0,0)}) {}
    Spinor(const std::array<complex, 4>& comps) : components(comps) {}

    complex& operator[](size_t i) { return components[i]; }
    const complex& operator[](size_t i) const { return components[i]; }
};

using Matrix4x4 = std::array<std::array<complex, 4>, 4>;

// ... (definición de matrices) ...

// ... (definición de funciones y operadores) ...

} // namespace Dirac
```

---

## Desglose del Código

### 1. Preliminares y Directivas

C++

```
#pragma once

#include <complex>
#include <array>
#include <vector>
```

- `#pragma once`: Una directiva que le indica al compilador que **incluya este archivo solo una vez**, sin importar cuántos otros archivos lo llamen. Evita errores de "definición duplicada".
    
- `#include <complex>`: Incluye la librería estándar de C++ para trabajar con **números complejos**. Es la base para casi todo en este archivo.
    
- `#include <array>`: Incluye la librería para usar `std::array`, que son arreglos de tamaño fijo. Se usan para los espinores (4 componentes) y las matrices (4x4), ya que sus dimensiones no cambian.
    
- `#include <vector>`: Incluye la librería para vectores dinámicos. Aunque no se usa directamente en este archivo, es probable que se necesite en otros archivos que incluyan este.
    

### 2. Espacio de Nombres (`namespace`)

C++

```
namespace Dirac {
// ... todo el código del archivo ...
} // namespace Dirac
```

- `namespace Dirac { ... }`: Crea un "espacio" o "contenedor" llamado `Dirac` para todo el código. Esto es una buena práctica para **evitar conflictos de nombres** con otras librerías. Por ejemplo, si otra librería tuviera su propia `struct Spinor`, no habría problema, ya que esta sería `Dirac::Spinor`.
    

### 3. Definiciones de Tipos (`using` y `struct`)

C++

```
using complex = std::complex<double>;

struct Spinor {
    std::array<complex, 4> components;

    Spinor() : components({complex(0,0), complex(0,0), complex(0,0), complex(0,0)}) {}
    Spinor(const std::array<complex, 4>& comps) : components(comps) {}

    complex& operator[](size_t i) { return components[i]; }
    const complex& operator[](size_t i) const { return components[i]; }
};

using Matrix4x4 = std::array<std::array<complex, 4>, 4>;
```

- `using complex = std::complex<double>;`: Crea un **alias**. En lugar de escribir el largo `std::complex<double>` cada vez, ahora podemos simplemente escribir `complex`.
    
- `struct Spinor { ... }`: Define una **estructura de datos personalizada** para representar un espinor.
    
    - `std::array<complex, 4> components;`: El corazón del espinor. Es un arreglo de tamaño fijo que contiene sus 4 componentes de números complejos.
        
    - `Spinor() : ...`: Es el **constructor por defecto**. Crea un espinor con todos sus componentes inicializados a cero `(0+0i)`.
        
    - `Spinor(const std::array<complex, 4>& comps) : ...`: Es un **constructor parametrizado**. Permite crear un espinor a partir de un arreglo de 4 componentes que le pases.
        
    - `operator[]`: Esto es una **sobrecarga del operador de corchetes `[]`**. Permite acceder a los componentes del espinor como si fuera un arreglo normal (ej. `mi_espinor[0]`, `mi_espinor[1]`, etc.).
        
- `using Matrix4x4 = ...`: Otro alias para hacer el código más legible. `Matrix4x4` es mucho más claro que `std::array<std::array<complex, 4>, 4>`. Define el tipo para una matriz de 4x4 con componentes complejos.
    

### 4. Constantes: Las Matrices de Dirac

C++

```
const Matrix4x4 I4 = {{ ... }};
const Matrix4x4 beta = {{ ... }};
const Matrix4x4 alpha_x = {{ ... }};
const Matrix4x4 alpha_y = {{ ... }};
const Matrix4x4 alpha_z = {{ ... }};
```

- Estas líneas definen las **matrices físicas** necesarias para construir el Hamiltoniano de Dirac.
    
- `const`: La palabra clave `const` significa que estas matrices son **constantes inmutables**. Su valor se define aquí y no puede ser modificado en ninguna otra parte del programa.
    
- La inicialización `{{{1, 0}, {0, 0}, ...}}` define cada elemento de la matriz. Cada `{real, imag}` crea un número complejo. Por ejemplo, `{1, 0}` es el número `1+0i`.
    

### 5. Funciones y Operadores Aritméticos

C++

```
// Función auxiliar para la multiplicación matriz-espinor
inline Spinor multiply(const Matrix4x4& M, const Spinor& s) { ... }

// Sobrecargas de operadores para la aritmética de espinores
inline Spinor operator+(const Spinor& a, const Spinor& b) { ... }
inline Spinor operator-(const Spinor& a, const Spinor& b) { ... }
inline Spinor operator*(const complex& c, const Spinor& s) { ... }
```

- `inline`: Es una sugerencia para el compilador. Le dice que intente "pegar" el código de estas funciones directamente en el lugar donde se llaman, lo que puede mejorar el rendimiento al evitar el costo de una llamada a función. Es ideal para funciones pequeñas y de uso frecuente como estas.
    
- `multiply(...)`: Una función que implementa la **multiplicación de una matriz 4x4 por un espinor**. Sigue el algoritmo estándar de multiplicación de matriz por vector.
    
- `operator+` y `operator-`: **Sobrecargan los operadores `+` y `-`**. Esto permite sumar y restar dos espinores de forma natural y legible, como `Spinor c = a + b;`. La operación se realiza componente a componente.
    
- `operator*`: **Sobrecarga el operador `*`**. Permite la **multiplicación de un escalar (un número complejo) por un espinor**, como `Spinor c = 0.5 * b;`. También se realiza componente a componente.
    

### En Resumen

Este archivo es el **diccionario fundamental** para el código C++. Define qué "son" un espinor y una matriz, y establece las reglas básicas de cómo interactúan entre ellos (sumarse, restarse, multiplicarse). Es un código limpio, eficiente y bien encapsulado que servirá como pilar para los cálculos más complejos del solver. 👍




--------------


---

# Análisis del archivo `Grid.h`

Este archivo de cabecera define la clase `Grid`. Su propósito es **representar la malla o rejilla espacial** sobre la cual se resolverá la Ecuación de Dirac. Esencialmente, digitaliza el espacio, dividiéndolo en un número finito de puntos. Esta clase se encarga de toda la "contabilidad" geométrica: cuántos puntos hay, qué tan separados están y cómo encontrar las coordenadas de cada uno.

C++

```
#pragma once

#include <vector>
#include <numeric>
#include <stdexcept>
#include <cmath>

class Grid {
public:
    // ... Constructor y métodos públicos ...

private:
    std::vector<size_t> shape_;     // Número de puntos en cada dimensión
    std::vector<double> spacing_;   // Espaciado de celda en cada dimensión
    std::vector<double> origin_;    // La coordenada mínima en cada dimensión
    size_t dim_;                    // Número de dimensiones
};
```

---

## Desglose del Código

### 1. Inclusiones de Librerías

C++

```
#include <vector>
#include <numeric>
#include <stdexcept>
#include <cmath>
```

- `#include <vector>`: Permite usar `std::vector`, que son arreglos de tamaño dinámico. Se usa para almacenar las propiedades de la malla como su forma (`shape`) y espaciado (`spacing`).
    
- `#include <numeric>`: Proporciona funciones para operaciones numéricas. Aunque no se usa explícitamente en el código visible, es una buena práctica incluirlo si se planean operaciones como sumas o productos sobre rangos.
    
- `#include <stdexcept>`: Incluye clases de excepciones estándar como `std::invalid_argument` y `std::out_of_range`. Se usan para **manejar errores** de forma controlada.
    
- `#include <cmath>`: Proporciona funciones matemáticas como `sqrt`, `sin`, `cos`, etc. No se usa directamente aquí, pero es fundamental en cualquier código científico.
    

### 2. Constructor de la Clase `Grid`

C++

```
Grid(std::vector<size_t> shape, std::vector<double> spacing)
    : shape_(shape), spacing_(spacing), dim_(shape.size()) {
    if (shape.size() != spacing.size()) {
        throw std::invalid_argument("Shape y spacing deben tener el mismo número de dimensiones.");
    }
    if (dim_ < 1 || dim_ > 3) {
        throw std::invalid_argument("La malla debe ser 1D, 2D o 3D.");
    }
    // Calcula el origen para que coincida con la implementación de Python (malla centrada)
    origin_.resize(dim_);
    for (size_t i = 0; i < dim_; ++i) {
        origin_[i] = -0.5 * (static_cast<double>(shape_[i] - 1)) * spacing_[i];
    }
}
```

- `Grid(...)`: Este es el **constructor**, la función que se llama para crear un nuevo objeto `Grid`.
    
- `: shape_(shape), spacing_(spacing), dim_(shape.size())`: Esta es una **lista de inicialización**. Es una forma eficiente en C++ de asignar los valores de entrada a las variables miembro de la clase (`shape_`, `spacing_`, etc.) directamente.
    
- `if (shape.size() != spacing.size())`: **Primera validación**. Comprueba que la forma y el espaciado tengan el mismo número de dimensiones. Si no, lanza un error con `throw`.
    
- `if (dim_ < 1 || dim_ > 3)`: **Segunda validación**. Se asegura de que la malla sea de 1, 2 o 3 dimensiones, que son los casos que el código sabe manejar.
    
- **Cálculo del Origen**: Esta es una parte muy importante.
    
    - `origin_[i] = -0.5 * (static_cast<double>(shape_[i] - 1)) * spacing_[i];`
        
    - Esta fórmula calcula la coordenada del "primer" punto de la malla de tal forma que el **centro de la malla quede en la coordenada cero (0, 0, 0)**. Es una convención común en física para mantener la simetría.
        
    - `static_cast<double>(...)`: Convierte un número entero a uno de punto flotante (`double`) para asegurar que la multiplicación sea precisa.
        

### 3. Métodos "Getters"

C++

```
size_t get_dim() const { return dim_; }
const std::vector<size_t>& get_shape() const { return shape_; }
const std::vector<double>& get_spacing() const { return spacing_; }
```

- Estos son métodos simples para **obtener las propiedades** de la malla desde fuera de la clase.
    
- `const`: La palabra `const` al final significa que estos métodos **no modifican el estado** del objeto `Grid`. Son de solo lectura.
    
- `&`: Devuelven una **referencia** constante a los vectores, lo cual es más eficiente que hacer una copia completa de ellos.
    

### 4. Método `get_total_points()`

C++

```
size_t get_total_points() const {
    size_t total = 1;
    for (size_t n : shape_) {
        total *= n;
    }
    return total;
}
```

- Calcula el **número total de puntos** en la malla.
    
- Lo hace multiplicando el número de puntos de cada dimensión. Por ejemplo, para una malla 2D de 100x50 puntos, el total es `100 * 50 = 5000`.
    

### 5. Método `get_coords()`

C++

```
std::vector<double> get_coords(size_t index) const {
    // ...
}
```

- Esta es la función más compleja y útil de la clase. Su misión es **traducir un índice "plano" a coordenadas espaciales (x, y, z)**.
    
- Imagina que todos los puntos de la malla están en una sola fila larga, numerados del 0 al `total_points - 1`. Este `index` es la posición en esa fila. La función te dice cuáles son sus coordenadas reales.
    
- `if (index >= get_total_points())`: Comprueba que el índice solicitado sea válido.
    
- **Lógica de "desenrollado"**:
    
    - **1D**: El caso más simple. La coordenada `x` es solo `origen + index * espaciado`.
        
    - **2D y 3D**: Usa operaciones de **módulo (`%`) y división entera (`/`)** para "desenrollar" el índice plano.
        
        - Para 2D (con `nx` puntos en la dirección x):
            
            - `ix = index % nx;` (el resto de la división te da la columna)
                
            - `iy = index / nx;` (la división entera te da la fila)
                
        - La lógica para 3D es una extensión de esto.
            

### En Resumen

La clase `Grid` es una **abstracción fundamental** que maneja toda la geometría del problema. Proporciona una interfaz limpia y segura para:

1. **Definir el espacio** de simulación (dimensiones, resolución).
    
2. **Validar** que la definición sea coherente.
    
3. **Traducir** entre la representación de datos (un arreglo lineal) y el espacio físico (coordenadas x, y, z), lo cual es crucial para calcular el potencial en cada punto.
------------

---

# Análisis del archivo `TimeIntegrator.h`

Este archivo es el **corazón dinámico** del solver. Define cómo evoluciona el sistema en el tiempo. Utiliza un patrón de diseño de software muy elegante llamado **Patrón Estrategia (Strategy Pattern)** para lograrlo. La idea es definir una "interfaz" general para cualquier método de integración temporal (`TimeIntegrator`) y luego crear implementaciones concretas (`FDTDLeapfrogIntegrator`) que se pueden intercambiar fácilmente.

---

## Desglose del Código

### 1. Inclusiones

C++

```
#include <iostream>
// ...otras inclusiones estándar...
#include <memory>
#include <pybind11/pybind11.h>
#include <pybind11/numpy.h>

#include "Grid.h"
#include "potentials/Potential.h"
#include "boundaries/BoundaryCondition.h"
#include "DiracMatrices.h"
```

- `#include <memory>`: Se incluye para usar `std::shared_ptr`, un puntero inteligente que gestiona la memoria automáticamente. Es crucial para manejar los objetos de Potencial y Condición de Contorno.
    
- `#include <pybind11/pybind11.h>` y `#include <pybind11/numpy.h>`: Son las inclusiones clave de `pybind11`. Permiten que el código C++ **entienda y manipule objetos de Python**, específicamente los arrays de NumPy.
    
- `#include "..."`: Incluye los otros archivos de cabecera del proyecto que ya hemos visto (`Grid.h`, `DiracMatrices.h`) y los nuevos que definen interfaces para el potencial y las condiciones de contorno.
    

### 2. Clase Base: `TimeIntegrator` (La Estrategia)

C++

```
class TimeIntegrator {
public:
    virtual ~TimeIntegrator() = default;
    virtual void step() = 0;
    virtual std::string get_name() const = 0;
};
```

- Esta es una **clase base abstracta**. Actúa como un "contrato" o una "plantilla". No se puede crear un objeto de tipo `TimeIntegrator` directamente.
    
- `virtual ~TimeIntegrator() = default;`: Un destructor virtual. Es una regla de oro en C++: si una clase tiene al menos una función virtual, su destructor también debe serlo. Esto asegura que la memoria se libere correctamente.
    
- `virtual void step() = 0;`: Esta es una **función virtual pura**. El `= 0` significa que la clase `TimeIntegrator` no proporciona una implementación. **Obliga** a cualquier clase que herede de ella a que escriba su propia versión de la función `step()`. Este es el método que avanzará la simulación un paso en el tiempo.
    
- `virtual std::string get_name() const = 0;`: Otra función virtual pura que obliga a las clases hijas a identificarse con un nombre.
    

### 3. Clase Concreta: `FDTDLeapfrogIntegrator` (La Implementación)

Esta clase **implementa** el contrato definido por `TimeIntegrator` usando el método numérico **FDTD Leapfrog** (Diferencias Finitas en el Dominio del Tiempo, Salto de Rana).

#### **Constructor**

C++

```
FDTDLeapfrogIntegrator(...) : grid_(grid), /*...*/ {
    // ...
}
```

- **Parámetros de entrada**:
    
    - `py::array_t<...> initial_psi`: Recibe el estado inicial de la función de onda **directamente desde un array de NumPy** en Python.
        
    - `const Grid& grid`: La rejilla espacial.
        
    - `std::shared_ptr<Potential> potential`: Un puntero al objeto que calcula el potencial.
        
    - `std::shared_ptr<BoundaryCondition> boundary_condition`: Un puntero al objeto que maneja las condiciones de contorno.
        
    - `double dt`, `double mass`: El paso de tiempo y la masa de la partícula.
        
- **Cuerpo del constructor**: Su misión es preparar todo para la simulación.
    
    1. **Validación**: Comprueba que el array de NumPy recibido tenga la forma correcta (N puntos, 4 componentes por punto).
        
    2. **Asignación de memoria**: Crea los vectores `psi_prev_`, `psi_curr_`, y `psi_next_`. Se necesitan tres "fotogramas" de tiempo para el algoritmo leapfrog: el pasado, el presente y el futuro.
        
    3. **Copia de datos**: Transfiere la función de onda inicial desde la memoria de Python (el array de NumPy) a la memoria de C++ (el vector `psi_curr_`).
        
    4. **Inicialización del Leapfrog**: El método leapfrog necesita dos puntos de tiempo iniciales para arrancar. Una forma simple (aunque no la más precisa) es asumir que el estado en el tiempo `t = -dt` era igual al estado en `t = 0`. Por eso se hace `psi_prev_ = psi_curr_`.
        

#### **Método `step()`**

C++

```
void step() override {
    // ...
}
```

- `override`: Esta palabra clave le indica explícitamente al compilador que esta función está implementando una función virtual de la clase base.
    
- Este es el **algoritmo de FDTD en acción**. Para cada punto `i` de la malla:
    
    1. **Calcula la parte espacial del Hamiltoniano (`h_spatial_psi`)**:
        
        - Usa una **diferencia central** (ej. `psi_curr_[i_next] - psi_curr_[i_prev]`) para aproximar la derivada espacial (∂x∂ψ​). Esta es la esencia del método de "Diferencias Finitas".
            
        - Multiplica por la matriz alfa correspondiente (`alpha_x`, `alpha_y`, `alpha_z`) y el factor `-i / (2 * dx)`.
            
    2. **Calcula la parte local del Hamiltoniano (`h_local_psi`)**:
        
        - Esta parte no involucra a los vecinos. Es simplemente la aplicación de los términos de masa (`m * beta`) y potencial (`V(r) * I`) al espinor en el punto actual `i`.
            
    3. **Aplica la regla de actualización Leapfrog**:
        
        - `psi_next_[i] = psi_prev_[i] - (Dirac::complex(0, 2.0) * dt_) * h_psi;`
            
        - Esta es la discretización de la Ecuación de Dirac ∂t​ψ=−iHψ. La forma ψn+1=ψn−1−2iΔtHψn es la característica del algoritmo "salto de rana". El estado futuro (`n+1`) se calcula usando el estado pasado (`n-1`) y el presente (`n`).
            
    4. **Aplica condiciones de contorno**: Llama al método `apply` del objeto de condición de contorno sobre el espinor `psi_next_` recién calculado.
        
    5. **Avanza el tiempo**: Actualiza los "fotogramas": el presente se convierte en el pasado (`psi_prev_ = psi_curr_`) y el futuro calculado se convierte en el nuevo presente (`psi_curr_ = psi_next_`).
        

#### **Método `get_psi()`**

C++

```
py::array_t<std::complex<double>> get_psi() const {
    // ...
}
```

- Esta función hace lo contrario al constructor: **devuelve el estado actual** de la simulación (`psi_curr_`) a Python.
    
- Crea un nuevo array de NumPy vacío.
    
- Copia los datos desde el vector C++ (`psi_curr_`) al buffer del array de NumPy.
    
- Devuelve el array, que puede ser usado en Python para visualizar, analizar o guardar los resultados.
    

### En Resumen

Este archivo es una obra de ingeniería de software muy bien estructurada:

1. **Define una interfaz (`TimeIntegrator`)** que desacopla la lógica principal del método numérico específico. Podrías añadir un `RK4Integrator` mañana sin cambiar el resto del código.
    
2. **Implementa un algoritmo FDTD (`FDTDLeapfrogIntegrator`)** que es el motor físico de la simulación.
    
3. **Actúa como un puente perfecto entre C++ y Python**, aceptando arrays de NumPy como entrada y devolviéndolos como salida, permitiendo que el C++ de alto rendimiento se encargue de los cálculos pesados mientras Python se encarga de la orquestación y la visualización.
---

---

# Análisis del archivo `bindings.cpp`

Este archivo es el **traductor universal** del proyecto. Su única misión es utilizar la librería `pybind11` para **exponer las clases y funciones de C++ a Python**. Todo lo que se define aquí se convierte en un módulo de Python (`_core`) que puedes importar y usar como si fuera código nativo de Python. Es el puente que permite que la velocidad de C++ y la flexibilidad de Python trabajen juntas.

C++

```
#include <pybind11/pybind11.h>
#include <pybind11/stl.h>
#include <pybind11/functional.h>
// ... (inclusiones de los headers del proyecto)

namespace py = pybind11;

PYBIND11_MODULE(_core, m) {
    // ... Todo el código de los "bindings" (enlaces) va aquí ...
}
```

---

## Desglose del Código

### 1. Inclusiones Clave

C++

```
#include <pybind11/pybind11.h>
#include <pybind11/stl.h>
#include <pybind11/functional.h>
```

- `#include <pybind11/pybind11.h>`: La cabecera principal de `pybind11`. Es obligatoria.
    
- `#include <pybind11/stl.h>`: Una extensión mágica. Le enseña a `pybind11` a **convertir automáticamente los contenedores de la Librería Estándar de C++ (STL) a sus equivalentes en Python** y viceversa. Por ejemplo, un `std::vector<double>` en C++ se convierte en una `list` de Python sin que tengas que hacer nada.
    
- `#include <pybind11/functional.h>`: Otra extensión muy potente. Permite que `pybind11` maneje objetos "llamables" como `std::function`, lo que te permite pasar funciones de Python directamente a tu código C++.
    

### 2. El Punto de Entrada: `PYBIND11_MODULE`

C++

```
PYBIND11_MODULE(_core, m) {
    m.doc() = "Plugin de pybind11 para dirac_solver_core";
    // ...
}
```

- `PYBIND11_MODULE(_core, m)`: Esta es la macro que **crea el módulo de Python**.
    
    - `_core`: Es el **nombre del módulo**. Debe coincidir exactamente con el nombre que le dimos en `CMakeLists.txt` (`pybind11_add_module(_core ...)`). Cuando termines de compilar, podrás hacer `import _core` en Python.
        
    - `m`: Es una variable de tipo `py::module_`. Piensa en ella como el **objeto principal del módulo** al cual le "adjuntarás" todas las clases y funciones que quieras exponer.
        
- `m.doc() = "..."`: Establece el `docstring` (la documentación) del módulo. Si en Python escribes `help(_core)`, verás este texto.
    

### 3. Enlazando (Binding) una Clase: `py::class_`

La sintaxis general para exponer una clase es `py::class_<ClaseCpp>(modulo, "NombreEnPython")`.

#### **Enlace de `Grid`**

C++

```
py::class_<Grid>(m, "Grid")
    .def(py::init<std::vector<size_t>, std::vector<double>>(),
         py::arg("shape"), py::arg("spacing"))
    .def("get_dim", &Grid::get_dim)
    // ... y otros .def ...
```

- `py::class_<Grid>(m, "Grid")`: Le dice a `pybind11`: "Quiero exponer la clase C++ `Grid` al módulo `m` y quiero que en Python se llame `Grid`".
    
- `.def(py::init<...>)`: Expone el **constructor** de la clase. Permite crear objetos en Python con `mi_grid = _core.Grid(...)`.
    
- `py::arg("shape"), py::arg("spacing")`: Esto es un detalle de calidad de vida. Crea **argumentos nombrados** en Python. En lugar de tener que recordar el orden, puedes escribir `_core.Grid(shape=[100], spacing=[0.1])`, lo que es mucho más claro.
    
- `.def("get_dim", &Grid::get_dim)`: Expone un **método público**. Enlaza el método `get_dim` de la clase C++ para que se pueda llamar en Python como `mi_grid.get_dim()`.
    

### 4. Clases Abstractas y "Trampolines"

Cuando una clase C++ tiene funciones virtuales puras (como `TimeIntegrator` o `Potential`), `pybind11` necesita una ayuda especial para permitir que clases de Python hereden de ellas. Para esto se usa una **clase trampolín**.

C++

```
class PyPotential : public Potential {
public:
    using Potential::Potential;
    double evaluate(const std::vector<double>& r) const override {
        PYBIND11_OVERRIDE_PURE(double, Potential, evaluate, r);
    }
    // ...
};

py::class_<Potential, PyPotential, std::shared_ptr<Potential>>(m, "Potential")
    // ...
```

- `class PyPotential : public Potential`: Se crea una clase C++ auxiliar que hereda de la clase base abstracta (`Potential`).
    
- `PYBIND11_OVERRIDE_PURE(...)`: Esta macro es el corazón del trampolín. Si un usuario crea una clase en Python que hereda de `Potential` y define su propio método `evaluate`, esta macro **redirige la llamada** desde el código C++ de vuelta al método definido en Python.
    
- `py::class_<Potential, PyPotential, ...>`: Al enlazar la clase, le pasamos `PyPotential` como segundo argumento para decirle a `pybind11` que use este trampolín.
    
- `std::shared_ptr<Potential>`: Este tercer argumento es el **tipo de contenedor**. Le dice a `pybind11` que la vida de estos objetos se gestiona a través de punteros inteligentes `shared_ptr`, lo cual es crucial para evitar fugas de memoria cuando se pasan estos objetos entre C++ y Python.
    

### 5. Enlaces de Clases Concretas

C++

```
// Enlazar la estrategia concreta FDTDLeapfrogIntegrator
py::class_<FDTDLeapfrogIntegrator, TimeIntegrator, std::shared_ptr<FDTDLeapfrogIntegrator>>(m, "FDTDLeapfrogIntegrator")
    .def(py::init<...>)
    // ...

// Enlazar el potencial concreto CoulombPotential
py::class_<CoulombPotential, Potential, std::shared_ptr<CoulombPotential>>(m, "CoulombPotential")
    .def(py::init<double, double>(),
         py::arg("Z"), py::arg("epsilon") = 1e-6)
    // ...
```

- Para las clases concretas, la sintaxis incluye la clase base de la que heredan (ej. `FDTDLeapfrogIntegrator` hereda de `TimeIntegrator`). Esto permite que `pybind11` entienda la jerarquía de clases.
    
- En `CoulombPotential`, vemos cómo se pueden definir **valores por defecto** para los argumentos: `py::arg("epsilon") = 1e-6`. Si el usuario no proporciona un valor para `epsilon` en Python, se usará `1e-6`.
    

### 6. El Caso Especial: `ScalarPotential`

C++

```
py::class_<ScalarPotential, Potential, std::shared_ptr<ScalarPotential>>(m, "ScalarPotential")
    .def(py::init<std::function<double(const std::vector<double>&)>>(),
         py::arg("func"))
```

- Este es uno de los enlaces más potentes. El constructor de `ScalarPotential` en C++ acepta un `std::function`.
    
- Gracias a `#include <pybind11/functional.h>`, `pybind11` sabe cómo tomar una **función o lambda de Python** y convertirla en un objeto `std::function` de C++.
    
- Esto permite una flexibilidad increíble. Desde Python, puedes crear un potencial personalizado al vuelo: `pot = _core.ScalarPotential(lambda r: r[0]**2)` y pasarlo directamente al motor de C++.
    

### En Resumen

El archivo `bindings.cpp` es el **manifiesto de la API** que expone el núcleo de C++ a Python. Para cada clase o funcionalidad que quieres usar desde Python, necesitas una entrada correspondiente en este archivo. Utiliza `pybind11` para:

1. **Definir un módulo** (`_core`).
    
2. **Exponer clases C++** con sus constructores y métodos.
    
3. **Manejar jerarquías de herencia**, incluyendo clases abstractas.
    
4. **Traducir automáticamente tipos de datos** entre los dos lenguajes (vectores, NumPy arrays, funciones, etc.).
    
5. Crear una **interfaz de Python amigable** con argumentos nombrados y valores por defecto.
----------

---

# Análisis de los archivos de `boundaries`

Estos tres archivos definen un sistema flexible para aplicar **condiciones de contorno** a la simulación. El archivo `BoundaryCondition.h` establece el "contrato" (la interfaz abstracta), mientras que `PeriodicBoundary.h` y `AbsorbingBoundary.h` proporcionan dos implementaciones concretas y distintas de ese contrato.

---

## 1. `cpp_src/boundaries/BoundaryCondition.h` (La Interfaz)

Este archivo es la **plantilla abstracta** para cualquier tipo de condición de contorno. No hace nada por sí mismo, pero obliga a todas las clases que hereden de él a tener una estructura y funcionalidad específicas.

C++

```
#pragma once

#include <vector>
#include <string>
#include <memory>
#include "../DiracMatrices.h" // Para Dirac::Spinor
#include "../Grid.h"

class BoundaryCondition {
public:
    virtual ~BoundaryCondition() = default;

    virtual void apply(std::vector<Dirac::Spinor>& psi, const Grid& grid) const = 0;

    virtual std::string get_name() const = 0;
};
```

### **Desglose del Código**

- `#pragma once`: Asegura que el archivo se incluya solo una vez durante la compilación.
    
- `#include "..."`: Importa las definiciones necesarias para `vector`, `string`, `Spinor` y `Grid`.
    
- `class BoundaryCondition`: Define la clase base abstracta.
    
- `virtual ~BoundaryCondition() = default;`: Declara un destructor virtual, una práctica esencial en C++ para clases base con funciones virtuales, garantizando una correcta liberación de memoria.
    
- `virtual void apply(...) const = 0;`: Esta es una **función virtual pura**.
    
    - `virtual`: Permite que las clases hijas la sobrescriban (`override`).
        
    - `= 0`: La convierte en "pura", lo que significa que **no tiene implementación** en esta clase. Esto obliga a cualquier clase hija a proporcionar su propia lógica para el método `apply`.
        
    - **Propósito**: Este será el método que modifique el campo `psi` en los bordes de la `grid` según la regla específica de la condición de contorno.
        
- `virtual std::string get_name() const = 0;`: Otra función virtual pura que obliga a las clases hijas a devolver su nombre como una cadena de texto.
    

---

## 2. `cpp_src/boundaries/PeriodicBoundary.h` (Estrategia Concreta 1)

Esta clase implementa la condición de contorno **periódica**. Trata el espacio como si estuviera "enrollado" sobre sí mismo, como la superficie de una dona (un toro). El final de la malla se conecta con el principio. 🍩

C++

```
#pragma once

#include "BoundaryCondition.h"

class PeriodicBoundary : public BoundaryCondition {
public:
    void apply(std::vector<Dirac::Spinor>& psi, const Grid& grid) const override {
        // ... (cuerpo vacío con comentarios)
    }

    std::string get_name() const override {
        return "PeriodicBoundary";
    }
};
```

### **Desglose del Código**

- `class PeriodicBoundary : public BoundaryCondition`: Declara que `PeriodicBoundary` es una "hija" de `BoundaryCondition`, por lo que **hereda** su contrato.
    
- `void apply(...) const override`:
    
    - **Implementación**: Esta función está intencionadamente **vacía**.
        
    - **La Razón (explicada en el comentario)**: Para el método numérico FDTD, es mucho más eficiente manejar la periodicidad **directamente dentro del bucle de cálculo principal** (`TimeIntegrator::step`). En lugar de calcular y luego corregir los bordes, el bucle simplemente considera que el "vecino" del último punto es el primero, y viceversa.
        
    - **Función en el Diseño**: Aunque vacía, la existencia de esta función cumple con el contrato de la clase base, permitiendo que el código sea modular y coherente.
        
- `std::string get_name() const override`: Cumple con la segunda parte del contrato, devolviendo el nombre `"PeriodicBoundary"`.
    

---

## 3. `cpp_src/boundaries/AbsorbingBoundary.h` (Estrategia Concreta 2)

Esta clase implementa una condición de contorno **absorbente** (a veces llamada "capa perfectamente adaptada" o PML en casos más complejos). Su objetivo es **evitar que las ondas que llegan a los bordes de la simulación se reflejen**. Lo logra "amortiguando" o atenuando la función de onda en los límites. 🌊

C++

```
#pragma once

#include "BoundaryCondition.h"
#include <vector>
#include "../DiracMatrices.h"

class AbsorbingBoundary : public BoundaryCondition {
public:
    AbsorbingBoundary(double strength) : strength_(strength) {}

    void apply(std::vector<Dirac::Spinor>& psi, const Grid& grid) const override {
        // ... (lógica de amortiguación)
    }

    std::string get_name() const override {
        return "AbsorbingBoundary";
    }

private:
    double strength_;
};
```

### **Desglose del Código**

- `AbsorbingBoundary(double strength) : strength_(strength) {}`:
    
    - Este es el **constructor**. Toma un parámetro `strength` (fuerza o intensidad) que determinará qué tan rápido se atenúa la onda en el borde.
        
    - `strength_` es una variable miembro privada que almacena este valor.
        
- `void apply(...) const override`:
    
    - **Validación**: Primero comprueba que la malla sea 1D, ya que es el único caso implementado por ahora.
        
    - **Lógica de Amortiguación**:
        
        - `psi[0] = Dirac::complex(1.0 - strength_, 0.0) * psi[0];`
            
        - Toma el primer espinor de la malla (`psi[0]`) y lo multiplica por un número real `(1.0 - strength)`. Si `strength` es, por ejemplo, `0.1`, el valor del espinor se reduce a un 90% de su valor original en cada paso de tiempo.
            
        - `psi[n_points - 1] = ...`: Hace exactamente lo mismo con el último punto de la malla.
            
    - Este proceso reduce gradualmente la amplitud de la onda en los bordes, simulando que ha "salido" del área de simulación.
        
- `std::string get_name() const override`: Devuelve el nombre `"AbsorbingBoundary"`.
  
  -----
Claro, aquí está el análisis del siguiente archivo. Este define la interfaz para todos los potenciales.

---

# Análisis del archivo `potentials/Potential.h`

Este archivo de cabecera es otro ejemplo excelente de un **patrón de diseño de software**, en este caso, el **Patrón Estrategia** (o Patrón Plantilla). Su función es establecer un "contrato" o una **interfaz abstracta** para cualquier tipo de potencial V(r) que se quiera usar en la simulación. No implementa ningún potencial específico, sino que define cómo deben verse y comportarse _todos_ los potenciales para que el `TimeIntegrator` pueda trabajar con ellos sin conocer sus detalles internos.

C++

```
#pragma once

#include <vector>
#include <string>
#include <memory>

class Potential {
public:
    virtual ~Potential() = default;

    virtual double evaluate(const std::vector<double>& r) const = 0;

    virtual std::string get_name() const = 0;
};
```

---

## Desglose del Código

### 1. Preliminares

- `#pragma once`: Una directiva estándar para evitar que el contenido de este archivo se incluya múltiples veces durante el proceso de compilación, lo que previene errores de redefinición.
    
- `#include <vector>`, `#include <string>`, `#include <memory>`: Incluye las librerías estándar de C++ para usar vectores dinámicos (para las coordenadas), cadenas de texto (para el nombre) y punteros inteligentes (para la gestión de memoria), respectivamente.
    

---

### 2. Definición de la Clase `Potential`

- `class Potential { ... };`: Declara la clase `Potential`. Como contiene funciones virtuales puras (ver más abajo), esta es una **clase base abstracta**. Esto significa que no puedes crear un objeto directamente de `Potential` (ej. `Potential p;` daría un error), solo puedes crear objetos de clases que hereden de ella y cumplan su contrato.
    

---

### 3. Miembros Públicos

- `virtual ~Potential() = default;`: Declara un **destructor virtual**. Esta es una regla de oro en C++ para las clases base. Asegura que si tienes un puntero a `Potential` que en realidad apunta a un objeto de una clase hija (como `CoulombPotential`), al borrar el puntero se llame al destructor correcto, evitando fugas de memoria.
    
- `virtual double evaluate(const std::vector<double>& r) const = 0;`: Esta es la **función clave** de la interfaz. Es una **función virtual pura**.
    
    - `virtual`: Indica que las clases que hereden de `Potential` pueden (y deben) proporcionar su propia implementación de esta función.
        
    - `double evaluate(...)`: Define la firma de la función. Debe aceptar un vector de `double` (la coordenada r![](data:image/svg+xml;utf8,<svg%20xmlns="http://www.w3.org/2000/svg"%20width="0.471em"%20height="0.714em"%20style="width:0.471em"%20viewBox="0%200%20471%20714"%20preserveAspectRatio="xMinYMin"><path%20d="M377%2020c0-5.333%201.833-10%205.5-14S391%200%20397%200c4.667%200%208.667%201.667%2012%205
        3.333%202.667%206.667%209%2010%2019%206.667%2024.667%2020.333%2043.667%2041%2057%207.333%204.667%2011
        10.667%2011%2018%200%206-1%2010-3%2012s-6.667%205-14%209c-28.667%2014.667-53.667%2035.667-75%2063
        -1.333%201.333-3.167%203.5-5.5%206.5s-4%204.833-5%205.5c-1%20.667-2.5%201.333-4.5%202s-4.333%201
        -7%201c-4.667%200-9.167-1.833-13.5-5.5S337%20184%20337%20178c0-12.667%2015.667-32.333%2047-59
        H213l-171-1c-8.667-6-13-12.333-13-19%200-4.667%204.333-11.333%2013-20h359
        c-16-25.333-24-45-24-59z"></path></svg>)=[x,y,z]) y devolver un `double` (el valor del potencial V en ese punto).
        
    - `const std::vector<double>& r`: El argumento se pasa como una **referencia constante**. `&` (referencia) evita hacer una copia innecesaria del vector de coordenadas, lo cual es eficiente. `const` garantiza que la función no modificará las coordenadas que recibe.
        
    - `const` (al final): Declara que este método no modifica ningún estado interno del objeto `Potential`.
        
    - `= 0`: Esto es lo que la convierte en "pura". **No hay una implementación** para `evaluate` en la clase `Potential`. Esto obliga a cualquier clase "hija" a escribir su propia versión de esta función para ser válida.
        
- `virtual std::string get_name() const = 0;`: Es otra función virtual pura. Obliga a cada clase de potencial concreta a tener un método que devuelva su nombre identificativo (ej. "CoulombPotential").
    

### En Resumen

La clase `Potential` actúa como un **molde universal**. Define las reglas del juego para cualquier función de potencial: "Si quieres ser un potencial en mi simulación, debes ser capaz de ser evaluado en un punto `r` y debes tener un nombre".

Este diseño desacopla brillantemente la lógica del solver del potencial específico. El `TimeIntegrator` simplemente recibe un `std::shared_ptr<Potential>` y lo usa llamando a su método `evaluate()`, sin necesidad de saber ni preocuparse si es un potencial de Coulomb, de partícula libre o uno personalizado definido por el usuario. Esto hace que el código sea increíblemente **modular, flexible y extensible**. ✨

-----

---

## Desglose del Código `__init__.py

### Constantes Físicas y Matemáticas

Python

```
import numpy as np

## Constante de Planck reducida (ħ) en unidades naturales
hbar = 1.0

## Velocidad de la luz (c) en unidades naturales
c = 1.0

## Masa del electrón en unidades naturales
electron_mass = 1.0

## Carga del electrón en unidades naturales
electron_charge = 1.0

## Matriz de Pauli sigma_x
sigma_1 = np.array([[0, 1],
                    [1, 0]], dtype=np.complex128)

## Matriz de Pauli sigma_y
sigma_2 = np.array([[0, -1j],
                    [1j, 0]], dtype=np.complex128)

## Matriz de Pauli sigma_z
sigma_3 = np.array([[1, 0],
                    [0, -1]], dtype=np.complex128)
```

- `import numpy as np`: Importa la librería **NumPy**, fundamental para todos los cálculos numéricos y matriciales.
    
- **Unidades Naturales**: Las constantes físicas clave (`hbar`, `c`, `electron_mass`, `electron_charge`) se establecen todas en `1.0`. Esto simplifica enormemente las ecuaciones de la física teórica, asumiendo un sistema de unidades donde estos valores son la unidad.
    
- **Matrices de Pauli**: Se definen las tres matrices de Pauli (`sigma_1`, `sigma_2`, `sigma_3`). Estas matrices 2x2 son esenciales en mecánica cuántica para describir el espín de las partículas y son los "bloques de construcción" para las matrices de Dirac de 4x4. Se definen con `dtype=np.complex128` para asegurar que puedan operar con números complejos sin problemas.
    

### Importaciones del Paquete

Python

```
# Importar clases principales del paquete
from .geometry import Grid
from .initial_state import ConstantSpinor, GaussianPacket
from .core import DiracSolver, DiracProblemBuilder, SimulationProblem
```

- Esta sección es crucial para la **organización del paquete**. En lugar de forzar al usuario a importar cada componente desde su archivo específico (ej. `from dirac_solver.geometry import Grid`), este archivo las **re-exporta** desde el nivel superior.
    
- Gracias a esto, un usuario puede acceder a todas las clases importantes de una manera mucho más limpia y directa: `from dirac_solver import Grid, DiracSolver`.
    

### Control de Exportación (`__all__`)

Python

```
## Lista de símbolos exportados al usar: from dirac_solver import *
__all__ = [
    "hbar", "c", "electron_mass", "electron_charge",
    "sigma_1", "sigma_2", "sigma_3",
    "Grid", "ConstantSpinor", "GaussianPacket", "DiracSolver",
    "DiracProblemBuilder", "SimulationProblem"
]
```

- La variable especial `__all__` define la **API pública** del paquete.
    
- Cuando un usuario escribe `from dirac_solver import *`, Python busca esta lista y solo importa los nombres que aparecen en ella. Esto evita que se importen elementos no deseados (como `np` en este caso) y mantiene el espacio de nombres del usuario limpio.
    

### En Resumen

Este archivo `__init__.py` transforma una colección de archivos de Python en un **paquete cohesivo y profesional**. Su función es triple:

1. **Proveer constantes** físicas y matemáticas de uso común en todo el paquete.
    
2. **Simplificar el acceso** a las clases principales, reuniéndolas en un único lugar.
    
3. **Definir una interfaz pública clara** mediante `__all__`, controlando qué se considera parte de la librería para el usuario final.