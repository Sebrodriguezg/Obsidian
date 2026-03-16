# 1 
Análisis del archivo `app.py`:

**Función Principal:**

Este archivo, `app.py`, es la **interfaz de usuario (frontend)** de tu aplicación. Utiliza la biblioteca **Streamlit** para crear una aplicación web interactiva que permite a los usuarios configurar y visualizar la solución de la ecuación de Laplace. Esencialmente, es el "panel de control" que el usuario ve y con el que interactúa.

**Explicación Detallada:**

1. **Importaciones:**
    
    - `streamlit as st`: Importa la biblioteca principal para crear la aplicación web.
        
    - `numpy as np`: Importa NumPy, que probablemente sea utilizado por el _solver_ y aquí se usa para crear las coordenadas para el gráfico del campo.
        
    - `matplotlib.pyplot as plt`: Importa Matplotlib, la biblioteca usada para crear las visualizaciones (el mapa de calor y el gráfico de vectores).
        
    - `from campo_estatico_mdf.solver import LaplaceSolver2D`: Esta es la importación **clave**. Trae la clase `LaplaceSolver2D` desde tu módulo `solver.py` (que está dentro del paquete `campo_estatico_mdf`). Este es el _backend_ que hace el trabajo pesado.
        
2. **Configuración de la Página:**
    
    - `st.set_page_config(layout="wide")`: Configura la página de Streamlit para que use un diseño ancho, aprovechando mejor el espacio de la pantalla.
        
3. **Título y Descripción:**
    
    - `st.title(...)` y `st.write(...)`: Muestran un título y una breve descripción de lo que hace la aplicación en la página web.
        
4. **Configuración de la Simulación (Entradas de Usuario):**
    
    - `col1, col2 = st.columns(2)`: Divide la interfaz en dos columnas para organizar las opciones de entrada.
        
    - **Columna 1 (Configuración de la Simulación):**
        
        - `N = st.slider(...)`: Crea un control deslizante (slider) para que el usuario elija el tamaño de la malla (cuadrícula).
            
        - `tolerancia = st.number_input(...)`: Crea un campo de entrada numérico para definir la tolerancia (precisión) deseada para la convergencia del método numérico.
            
    - **Columna 2 (Condiciones de Contorno):**
        
        - `V_izq`, `V_der`, `V_sup`, `V_inf = st.number_input(...)`: Crea cuatro campos de entrada numéricos para que el usuario defina los voltajes (potenciales) fijos en las cuatro fronteras de la región 2D.
            
5. **Ejecución del Cálculo:**
    
    - `if st.button("Resolver y Visualizar"):`: Este bloque de código solo se ejecuta cuando el usuario hace clic en el botón "Resolver y Visualizar".
        
    - `with st.spinner(...)`: Muestra un mensaje de "Calculando..." mientras el código dentro de este bloque se ejecuta.
        
    - **Llamada al Backend:**
        
        - `solver = LaplaceSolver2D(...)`: Crea una instancia de tu clase `LaplaceSolver2D`, pasándole todos los parámetros que el usuario acaba de ingresar (tamaño de malla, tolerancia y voltajes de frontera).
            
        - `solver.aplicar_condiciones_contorno()`: Llama a un método del _solver_ para inicializar la malla con los voltajes de frontera.
            
        - `V, iteraciones = solver.resolver_gauss_seidel()`: Llama al método principal del _solver_ (el método de Gauss-Seidel) para que resuelva la ecuación. Este método devuelve la matriz de potencial `V` y el número de `iteraciones` que tomó.
            
        - `Ex, Ey = solver.calcular_campo_e()`: Una vez resuelto el potencial, llama a otro método del _solver_ para calcular las componentes X e Y del campo eléctrico (`Ex`, `Ey`).
            
    - `st.success(...)`: Muestra un mensaje de éxito indicando cuántas iteraciones fueron necesarias.
        
6. **Visualización de Resultados:**
    
    - `st.header("Resultados de la Simulación")`: Muestra un encabezado para la sección de resultados.
        
    - `fig, (ax1, ax2) = plt.subplots(...)`: Crea una figura de Matplotlib con dos sub-gráficos (uno al lado del otro) para mostrar los resultados.
        
    - **Gráfico 1 (Potencial):**
        
        - `ax1.imshow(V, ...)`: Dibuja un mapa de calor (heatmap) de la matriz de potencial `V`.
            
        - `fig.colorbar(im, ...)`: Añade una barra de color para mostrar la escala del potencial.
            
        - `ax1.set_title(...)`: Pone título y etiquetas a los ejes.
            
    - **Gráfico 2 (Campo Eléctrico):**
        
        - `skip = max(1, N // 15)`: Calcula un factor de "salto" para no dibujar _todas_ las flechas del campo (serían demasiadas y se vería mal). Dibuja aproximadamente 15 flechas por eje.
            
        - `ax2.quiver(...)`: Dibuja un gráfico de vectores (quiver plot) usando las componentes `Ex` y `Ey`. Esto muestra la dirección e intensidad del campo eléctrico.
            
        - `ax2.set_title(...)`: Pone título y etiquetas a los ejes.
            
    - `st.pyplot(fig)`: Finalmente, muestra la figura de Matplotlib completa (con los dos gráficos) en la aplicación web de Streamlit.
        

**En Resumen:**

`app.py` es el "panel de control" de tu proyecto. No realiza los cálculos matemáticos complejos, sino que:

1. Recoge los parámetros de entrada del usuario a través de una interfaz web amigable.
    
2. Le pasa esos parámetros a tu módulo `solver.py` (el _backend_).
    
3. Recibe los resultados (Potencial `V`, Campo `Ex`, `Ey`).
    
4. Genera y muestra gráficos bonitos de esos resultados al usuario.
   
   # 2
Este archivo, `__init__.py`, cumple dos funciones principales:

1. **Declara el Directorio como un Paquete de Python:** La simple presencia de un archivo `__init__.py` (incluso si está vacío) le dice a Python que el directorio `campo_estatico_mdf` no es solo una carpeta común, sino un **paquete** del cual se pueden importar módulos.
    
2. **Facilita las Importaciones y Define Metadatos:**
    
    - `"""..."""` (Docstring): Es la documentación oficial del paquete. Describe lo que hace el paquete en su conjunto.
        
    - `from .solver import LaplaceSolver2D`: Esta línea es muy importante. "Promueve" la clase `LaplaceSolver2D` (que vive en `solver.py`) al nivel superior del paquete. Gracias a esto, otros archivos (como `app.py`) pueden importar la clase directamente desde el paquete, así: `from campo_estatico_mdf import LaplaceSolver2D` (aunque en tu `app.py` usaste la ruta completa, esta línea lo hace más conveniente).
        
    - `__version__ = "0.1.0"`: Define un número de versión para tu paquete. Esto es una práctica estándar en el desarrollo de software para llevar un control de los cambios.
        

**En resumen:** `__init__.py` es el "archivo de entrada" de tu paquete. Inicializa el paquete, define su documentación, controla qué se importa y establece su versión.

# 3 
Este archivo, `solver.py`, es el **cerebro** o **"backend"** de tu proyecto.

Mientras que `app.py` es la cara bonita (la interfaz de usuario), este archivo contiene toda la lógica, la física y las matemáticas para _realmente_ resolver el problema. Define la clase `LaplaceSolver2D`, que es una "máquina" diseñada para hacer todo el trabajo pesado.

Aquí está el desglose de lo que hace cada parte de la clase:

### Clase: `LaplaceSolver2D`

Es el plano para construir un objeto "solucionador".

---

#### 1. Método `__init__(...)` (El Constructor)

- **Función:** Este es el método de "configuración" o "inicialización". Se llama automáticamente cuando creas una nueva instancia del _solver_ en `app.py` (con `solver = LaplaceSolver2D(...)`).
    
- **Qué hace:**
    
    - Toma todos los parámetros que el usuario ingresó en la interfaz (N, V_izq, V_der, etc.) y los almacena dentro del objeto (usando `self.N`, `self.V_izq`, etc.) para poder usarlos más tarde.
        
    - **Lo más importante:** Crea la malla de potencial, `self.V = np.zeros((N, N))`. Es una cuadrícula 2D (una matriz de NumPy) de tamaño NxN, llena de ceros. Esta es la "pizarra" donde se calculará el potencial.
        
    - Inicializa un contador de iteraciones.
        

---

#### 2. Método `aplicar_condiciones_contorno()`

- **Función:** Prepara la "pizarra" (`self.V`) para la simulación.
    
- **Qué hace:**
    
    - "Pinta" los bordes de la matriz `self.V` con los voltajes fijos que el usuario especificó.
        
    - `self.V[0, :] = self.V_inf`: Pone el voltaje `V_inf` en toda la fila inferior.
        
    - `self.V[-1, :] = self.V_sup`: Pone el voltaje `V_sup` en toda la fila superior.
        
    - `self.V[:, 0] = self.V_izq`: Pone el voltaje `V_izq` en toda la columna izquierda.
        
    - `self.V[:, -1] = self.V_der`: Pone el voltaje `V_der` en toda la columna derecha.
        
    - Después de llamar a este método, la matriz `V` tiene los bordes fijos y el interior sigue lleno de ceros, lista para ser resuelta.
        

---

#### 3. Método `resolver_gauss_seidel()`

- **Función:** Este es el **corazón absoluto del programa**. Implementa el algoritmo numérico (Método de Gauss-Seidel) para resolver la ecuación de Laplace.
    
- **Qué hace:**
    
    - La ecuación de Laplace, en forma discreta (Método de Diferencias Finitas), dice que el potencial en cualquier punto es **el promedio del potencial de sus cuatro vecinos más cercanos**.
        
    - **El Proceso:**
        
        1. Inicia un bucle `while` que se repite hasta que la solución sea "lo suficientemente buena" (es decir, `error <= self.tolerancia`).
            
        2. En cada repetición (iteración), recorre **cada punto _interior_** de la malla (por eso los bucles `for` van de `1` a `self.N - 1`, ignorando los bordes).
            
        3. Para cada punto `(i, j)`, aplica la regla: `V[i, j] = 0.25 * (V[vecino_arriba] + V[vecino_abajo] + V[vecino_izq] + V[vecino_der])`.
            
        4. Después de actualizar todos los puntos, calcula el `error`: compara la nueva matriz `V` con la `V_anterior` (de la iteración pasada) y encuentra la diferencia más grande en cualquier punto.
            
        5. Si esta diferencia máxima es más pequeña que la `tolerancia`, significa que la solución ha "convergido" (ya no cambia significativamente) y el bucle se detiene.
            
        6. Tiene un límite de seguridad (`5000` iteraciones) para evitar bucles infinitos.
            
    - **Retorna:** Devuelve la matriz `V` final (la solución del potencial) y el número total de `iteraciones` que tomó.
        

---

#### 4. Método `calcular_campo_e()`

- **Función:** Realiza un cálculo de "post-procesamiento". Una vez que tienes el potencial (`V`), puedes usarlo para encontrar el campo eléctrico (`E`).
    
- **Qué hace:**
    
    - Aplica la relación fundamental de la electrostática: el campo eléctrico es el **gradiente negativo del potencial** ($E = -\nabla V$).
        
    - `np.gradient(-self.V)`: Usa una función muy potente de NumPy para calcular el gradiente (la derivada en cada dirección) de la matriz `-V`.
        
    - `np.gradient` devuelve las componentes `Ey` (derivada en y) y `Ex` (derivada en x), en ese orden.
        
    - **Retorna:** Devuelve las dos matrices, `Ex` y `Ey`, que representan las componentes X e Y del campo eléctrico en cada punto de la malla.

# 4
Este archivo, `docs/Makefile`, es un **script de automatización** para **generar la documentación** de tu proyecto.

No es un script de Python, sino un archivo de configuración para la herramienta `make` (común en sistemas Linux/macOS).

**Función Principal:**

Funciona en conjunto con **Sphinx**, un generador de documentación muy popular en el mundo de Python. La idea es que tú escribes la documentación en archivos de texto plano (como `index.rst`), y Sphinx (dirigido por este `Makefile`) la convierte en un formato profesional, como un sitio web HTML, un PDF, etc.

En lugar de que tengas que escribir comandos largos y complicados de Sphinx, este archivo te permite usar comandos simples (atajos).

**Explicación Detallada:**

1. **Variables:**
    
    - `SPHINXBUILD = sphinx-build`: Define que el comando para ejecutar Sphinx es `sphinx-build`.
        
    - `SOURCEDIR = .`: Le dice a Sphinx que los archivos fuente de la documentación (tus archivos `.rst` y `conf.py`) están en el directorio actual (`docs`).
        
    - `BUILDDIR = _build`: Define que la documentación generada (el sitio web HTML, por ejemplo) se guardará en una nueva carpeta llamada `_build` dentro de `docs`.
        
2. **Comandos (Targets):**
    
    - `help:`: Este es el comando por defecto. Si estás en la carpeta `docs` y simplemente escribes `make` (sin argumentos), se ejecutará este comando. Te mostrará un mensaje de ayuda listando todos los formatos que puedes construir.
        
    - `%:`: Esta es una regla "comodín" o "atrapa-todo". Es la parte más importante.
        
        - Cuando escribes un comando como `make html`, la palabra `html` es capturada por el `%` (que se convierte en `$@`).
            
        - Entonces, el Makefile ejecuta el comando:
            
            sphinx-build -M html "." "_build"
            
        - Esto le ordena a Sphinx: "Oye, construye el formato `html` (`-M html`), usando los archivos fuente de este directorio (`.`) y pon el resultado en la carpeta `_build`."
            

**En Resumen:**

Este archivo es el **"constructor" de tu documentación**. Su función es automatizar la conversión de tus archivos de documentación en bruto (como `index.rst`) a un formato legible y bien presentado, como un sitio web HTML que luego podrías subir a internet.

# 5
Este archivo, `conf.py`, es el **centro de control de configuración** para tu documentación de Sphinx.

Mientras que el `Makefile` es la herramienta que _ejecuta_ la construcción, `conf.py` es el archivo que le _dice_ a Sphinx **qué, dónde y cómo** construir.

**Función Principal:**

Configurar todos los parámetros de tu proyecto de documentación, desde el título y el autor hasta las extensiones (plugins) que debe usar y el aspecto visual que tendrá el sitio web final.

**Explicación Detallada:**

### 1. Conexión con tu Código Fuente

Python

```
import os
import sys
sys.path.insert(0, os.path.abspath('..'))
```

- **Función:** Esta es la parte más importante para la **auto-documentación**.
    
- **Qué hace:** Le dice a Sphinx: "Oye, para encontrar el código fuente que quieres documentar, mira en el directorio padre (la carpeta `laplace` que contiene `campo_estatico_mdf`)".
    
- **¿Por qué?** Para que la extensión `autodoc` (que vemos más abajo) pueda importar tu módulo `solver.py` y **leer automáticamente los `"""docstrings"""`** (la documentación dentro de las triples comillas) que escribiste en tu código.
    

---

### 2. Metadatos del Proyecto

Python

```
project = 'Campo Estatico MDF'
copyright = '2024, Jules'
author = 'Jules'
release = '0.1'
```

- **Función:** Define la información básica que aparecerá en la portada y en los pies de página de tu documentación (el título del proyecto, el autor, etc.).
    

---

### 3. Extensiones (Plugins)

Python

```
extensions = [
    'sphinx.ext.autodoc',
    'sphinx.ext.napoleon', # Soporte para docstrings de Google y NumPy
]
```

- **Función:** Activa "plugins" para Sphinx que le dan superpoderes.
    
- **`'sphinx.ext.autodoc'`:** Esta es la extensión clave. Te permite usar comandos en tus archivos `.rst` para decirle a Sphinx "Ve a `solver.py`, encuentra la clase `LaplaceSolver2D` e inserta toda su documentación aquí".
    
- **`'sphinx.ext.napoleon'`:** Esta extensión es un "traductor". Le enseña a `autodoc` a entender formatos de _docstrings_ específicos, como el que usaste en `solver.py` con las secciones `Args:` y `Returns:`.
    

---

### 4. Configuración de Salida

Python

```
language = 'es'
html_theme = 'alabaster'
html_static_path = ['_static']
```

- **Función:** Define el aspecto del sitio web HTML final.
    
- **`language = 'es'`:** Hace que Sphinx genere el texto de la interfaz en español (por ejemplo, "Buscar" en lugar de "Search", "Tabla de contenidos" en lugar de "Table of Contents").
    
- **`html_theme = 'alabaster'`:** Elige el tema visual (la plantilla de diseño) para el sitio web. `alabaster` es un tema limpio y popular.
    

---

### 5. Rutas y Exclusiones

Python

```
templates_path = ['_templates']
exclude_patterns = ['_build', 'Thumbs.db', '.DS_Store']
```

- **Función:** Le dice a Sphinx dónde encontrar plantillas personalizadas (si las tuvieras) y qué archivos o carpetas debe ignorar al construir la documentación (como la propia carpeta `_build`, que es donde se guarda el resultado).
    

**En Resumen:**

`conf.py` es el "cerebro" de la documentación. Le dice a Sphinx:

1. **Cómo encontrar tu código** (`sys.path.insert`).
    
2. **Cómo leer tu código** (`autodoc` y `napoleon`).
    
3. **Qué título y autor** poner.
    
4. **En qué idioma** y **con qué diseño** (`es` y `alabaster`) debe construir el sitio web final.
   
# 6
Este archivo, `index.rst`, es la **página principal** y el **plano maestro** de tu sitio web de documentación de Sphinx.

Es el archivo de "punto de entrada" que Sphinx lee para saber qué contenido mostrar en la página de inicio (`index.html`) y cómo estructurar todo el sitio. Está escrito en formato reStructuredText (RST), que es un lenguaje de marcado similar a Markdown.

**Función Principal:**

Su función es doble:

1. Servir como la **portada (homepage)** de tu documentación, con una introducción y la explicación teórica.
    
2. **Darle órdenes a Sphinx** para que _automáticamente_ genere documentación a partir de tu código fuente y cree las páginas de navegación.
    

**Explicación Detallada:**

### 1. Contenido Estático (La Teoría)

Esta parte la escribes tú manualmente:

- **Título:** `¡Bienvenido a la documentación de Campo Estatico MDF!`
    
- **Introducción Teórica:** Creaste secciones para explicar la física y las matemáticas detrás de tu _solver_:
    
    - `Ecuación de Laplace`: Explica la ecuación fundamental $\nabla^2 V = 0$.
        
    - `Método de Diferencias Finitas (MDF)`: Explica cómo se discretiza la ecuación.
        
    - `Algoritmo de Gauss-Seidel`: Explica el método numérico utilizado.
        
- Directivas .. math::: Le indican a Sphinx que el texto que sigue es una ecuación en formato LaTeX, para que la renderice de forma matemática elegante. Por ejemplo, la fórmula clave:
    
    $$V_{i,j} = \frac{1}{4} (V_{i+1,j} + V_{i-1,j} + V_{i,j+1} + V_{i,j-1})$$
    

### 2. Contenido Dinámico (La Referencia de API)

Esta es la parte más potente y automatizada:

- **`.. automodule:: campo_estatico_mdf.solver`**: Esta directiva es la magia de Sphinx. Le ordena:
    
    1. Ve al módulo `campo_estatico_mdf.solver` (que puede encontrar gracias a la configuración en `conf.py`).
        
    2. Lee todos sus "miembros" (`:members:`), es decir, clases, métodos y funciones.
        
    3. Extrae todos sus `"""docstrings"""` (los comentarios de documentación que escribiste en `solver.py`).
        
    4. Formatea todo eso y lo inserta automáticamente en esta parte de la página web.
        

Esto significa que si mañana actualizas la documentación (el _docstring_) del método `resolver_gauss_seidel` en tu archivo `solver.py`, solo necesitas correr `make html` de nuevo y la página web de documentación se actualizará sola, sin que tengas que tocar el `index.rst`.

### 3. Navegación y Estructura

- **`.. toctree::`**: Esta es la directiva para el "Árbol de la Tabla de Contenidos" (Table of Contents Tree). Es el menú de navegación principal del sitio.
    
- **`Índices y tablas`**: Los enlaces `:ref:`genindex`,` :ref:`modindex` y `:ref:`search` le dicen a Sphinx que genere automáticamente tres páginas útiles:
    
    - Un índice general de todas las funciones y clases.
        
    - Un índice de todos los módulos.
        
    - Una página de búsqueda para tu documentación.
        

**En Resumen:**

`index.rst` es el esqueleto de tu documentación. Combina el **contenido estático** que escribiste (la teoría) con el **contenido dinámico** generado automáticamente desde tu código (`solver.py`) para crear una página web de documentación completa y profesional.

# 7 

Este archivo, `docs/make.bat`, es la **versión para Windows** del `docs/Makefile` que vimos antes.

**Función Principal:**

Dado que la herramienta `make` no viene instalada por defecto en Windows, este script de _batch_ (`.bat`) proporciona **exactamente la misma funcionalidad** que el `Makefile`, pero usando la sintimaxis del Símbolo del sistema (Command Prompt) de Windows.

Su función es ser un **script de atajos** para que los usuarios de Windows puedan construir la documentación de Sphinx fácilmente.

**Explicación Detallada:**

1. **Configuración del Entorno:**
    
    - `@ECHO OFF`: Evita que la terminal imprima cada comando que ejecuta, limpiando la salida.
        
    - `pushd %~dp0`: Se asegura de que el script se ejecute en el directorio correcto (la carpeta `docs`).
        
2. **Definición de Variables:**
    
    - `set SPHINXBUILD=sphinx-build`: Define el comando de Sphinx.
        
    - `set SOURCEDIR=.`: Define el directorio fuente (el actual).
        
    - `set BUILDDIR=_build`: Define el directorio de salida.
        
    - _Nota: Son las mismas variables que en el `Makefile`._
        
3. **Comprobación de Sphinx:**
    
    - `if errorlevel 9009 (...)`: Esta es una parte importante. Intenta ejecutar `sphinx-build` silenciosamente. Si devuelve el código de error `9009` (que significa "comando no encontrado"), imprime un mensaje de error útil indicando al usuario que **Sphinx no está instalado** o no está en su `PATH`.
        
4. **Lógica de Comandos:**
    
    - `if "%1" == "" goto help`: `%1` es el primer argumento que pasas al script. Si ejecutas `make.bat` sin ningún argumento, te envía a la sección de ayuda (`:help`).
        
    - %SPHINXBUILD% -M %1 %SOURCEDIR% %BUILDDIR% ...: Esta es la lógica principal. Si escribes make.bat html, la palabra html se almacena en %1. El script entonces ejecuta el comando:
        
        sphinx-build -M html . _build
        
    - `:help`: Si se llega aquí, se ejecuta el comando de ayuda de Sphinx.
        

**En Resumen:**

|**Archivo**|**Sistema Operativo**|**Comando de Ejemplo**|
|---|---|---|
|`Makefile`|Linux / macOS|`make html`|
|`make.bat`|Windows|`make.bat html`|

Ambos archivos logran **exactamente el mismo resultado**: le dicen a Sphinx que construya la documentación en formato HTML.

# 8
