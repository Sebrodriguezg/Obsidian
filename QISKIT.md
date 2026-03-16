# Computación cuantica

- Conceptos fundamentales (3 min) LISTP
- Qubit (3 min)LISTO
- Esfera de bloch LISTO
- Proceso de medida (3 min)LISTO
- Compuertas cuanticas  (3 min)



# Qiskit(Sobre la libreria)

- Historia y creadores (3 min) LISTO
- Filosofía de diseño 
- instalación y dependencias (2 min)
- Modulos y componentes principales (5 min) 

# Implementaciones preliminares 

- Primeros circuitos simples (3 min)
- Codigo (3 min COMO MINIMO) Codigo en vivo y en difecto............

------------------------------
# Computación Cuantica 
## Conceptos fundamentales 
### Historia de la computación

---

### **Línea de Tiempo de la Computación Cuántica**

---

#### 📜 **Décadas de 1930-1950: Fundamentos de la Mecánica Cuántica y Computación**

- **1935** – _Teorema de incompletitud de Gödel_ y la _máquina de Turing_:
    
    - Alan Turing introduce el concepto de una máquina universal, sentando las bases para la teoría de la computación clásica.
        
- **1935** – _Paradoja EPR_:
    
    - Einstein, Podolsky y Rosen publican un artículo que cuestiona la completitud de la mecánica cuántica, introduciendo la noción de entrelazamiento cuántico.
        
- **1944** – _Teoría de la información cuántica en potencia_:
    
    - John von Neumann desarrolla los fundamentos matemáticos de la mecánica cuántica en su libro _Mathematical Foundations of Quantum Mechanics_.
        

---

#### 💡 **Década de 1960-1970: Origen del Pensamiento Cuántico en Computación**

- **1969** – _Seth Lloyd, Richard Feynman (más adelante)_ comienzan a explorar los límites físicos de la computación.
    
- **1973** – _Stephen Wiesner_ introduce la idea de codificación cuántica con el concepto de "dinero cuántico", uno de los primeros usos teóricos del entrelazamiento en comunicación segura.
    

---

#### 🚀 **Década de 1980: Nacimiento Formal de la Computación Cuántica**

- **1980** – _Yuri Manin_, matemático soviético, propone por primera vez que las computadoras deberían ser capaces de simular sistemas cuánticos eficientemente, algo que las computadoras clásicas no pueden hacer de manera efectiva.
    
- **1981** – _Richard Feynman_, en una conferencia en el MIT, declara:
    
    > “La naturaleza no es clásica, damas y caballeros, y si quieren hacer una simulación de la naturaleza, será mejor que sea cuántica”.
    
    - Propone usar computadoras cuánticas para simular física cuántica.
        
- **1985** – _David Deutsch_ (Universidad de Oxford):
    
    - Publica el primer modelo teórico formal de una **computadora cuántica universal**, generalizando el modelo de Turing a la mecánica cuántica.
        
    - Introduce el concepto de **algoritmo cuántico**.
        

---

### 🧩 **1994 – El Momento Clave: Nacimiento Formal del Qubit**

- **1995** – **El término "qubit" es acuñado formalmente por Benjamin Schumacher**, en el artículo:
    
    > _"Quantum coding"_ (_Phys. Rev. A 51, 2738_).
    
    - Define el **qubit** como la unidad fundamental de información cuántica, análogo cuántico del bit clásico.
        
    - El qubit no es simplemente 0 o 1, sino una **superposición** de ambos:
        
        ∣ψ⟩=α∣0⟩+β∣1⟩con ∣α∣2+∣β∣2=1|\psi\rangle = \alpha |0\rangle + \beta |1\rangle \quad \text{con } |\alpha|^2 + |\beta|^2 = 1
    - Esta formulación es crucial, ya que permite la computación paralela intrínseca de los sistemas cuánticos.
        

---

#### ⚙️ **Década de 1990: Explosión Teórica y Primeras Implementaciones**

- **1994** – _Peter Shor_ desarrolla el **algoritmo de factorización cuántica**, demostrando que una computadora cuántica puede superar a las clásicas en ciertas tareas.
    
- **1996** – _Lov Grover_ presenta un algoritmo cuántico para búsqueda no estructurada, cuadráticamente más rápido que el mejor algoritmo clásico.
    

---

#### 🧪 **Década de 2000: Primeras Demostraciones Experimentales**

- **2001** – IBM y Stanford construyen un procesador cuántico de 7 qubits usando RMN (resonancia magnética nuclear) y ejecutan una versión reducida del algoritmo de Shor.
    
- **2007** – Se alcanzan los primeros entrelazamientos de múltiples qubits en estado sólido y iones atrapados.
    

---

#### 💻 **Década de 2010: Prototipos Comerciales y Simuladores**

- **2011** – D-Wave lanza el primer computador cuántico comercial con tecnología de **annealing cuántico**, aunque limitado en su capacidad general.
    
- **2016** – IBM lanza **IBM Quantum Experience**, permitiendo acceso en la nube a una computadora cuántica de 5 qubits.
    
- **2019** – Google anuncia haber alcanzado la **supremacía cuántica** con su procesador Sycamore de 53 qubits, ejecutando en 200 segundos un cálculo que tomaría 10,000 años en una supercomputadora clásica.
    

---

#### 🌐 **Década de 2020: Hacia la Escalabilidad y la Computación Cuántica Práctica**

- **2021–2024** – IBM, IonQ, Rigetti, y otras empresas compiten por construir sistemas de qubits más estables y escalables.
    
- Se desarrollan **lenguajes de programación cuánticos** como Q#, Qiskit, Cirq, PennyLane y otros.
    
- **Error Correction**: Se introducen códigos topológicos y concatenados para lidiar con la decoherencia y errores cuánticos.
    
- **NISQ** (Noisy Intermediate-Scale Quantum) es el paradigma dominante: computadoras cuánticas con decenas a pocos cientos de qubits útiles, aún sin corrección total de errores.
    

---

### 🧭 **Futuro Próximo (2025–2030): La Era Post-NISQ**

- Se espera que para 2030 se logre:
    
	    - Computación cuántica tolerante a fallos.(Mauricio me va a dar mas detalles|
	    - 3)
        
    - Aplicaciones prácticas en química cuántica, optimización, inteligencia artificial y criptografía post-cuántica.
        
    - Infraestructura híbrida cuántico-clásica integrada con supercomputadores.
        

---

### 📌 Punto Clave – ¿Cuándo se introdujo el concepto de **qubit**?

🔹 **1995 – Benjamin Schumacher**  
🔸 Artículo: _“Quantum coding”_, Physical Review A.  
🔸 Introduce el qubit como una unidad de información cuántica capaz de representar una superposición de 0 y 1.  
🔸 Fundamental para codificación cuántica, algoritmos y teletransportación cuántica.

---
## Conceptos Fundamentales en Computación Cuántica

### Qubit
- **Definición**: La unidad básica de información cuántica.

### Superposición
- **Descripción**: Un qubit puede estar en una combinación lineal de los estados $|0\rangle$ y $|1\rangle$, es decir:
  $$
  |\psi\rangle = \alpha |0\rangle + \beta |1\rangle, \quad \text{donde } |\alpha|^2 + |\beta|^2 = 1
  $$

### Entrelazamiento (Entanglement)
- **Descripción**: Fenómeno donde los estados de dos o más qubits están intrínsecamente vinculados, sin importar la distancia entre ellos.
- **Ejemplo**: El estado de Bell:
  $$
  |\Phi^+\rangle = \frac{1}{\sqrt{2}} (|00\rangle + |11\rangle)
  $$

### Medición
- **Descripción**: Proceso de obtener un resultado clásico de un qubit.
- **Efecto**: Colapsa la superposición a un estado definido ($|0\rangle$ o $|1\rangle$) con ciertas probabilidades.

### Puertas Cuánticas
- **Descripción**: Operaciones unitarias que transforman el estado de los qubits.
- **Análogo**: Similares a las puertas lógicas clásicas, pero aplicadas a vectores de estado en el espacio de Hilbert.
- **Ejemplos**:
  - $X$ (NOT cuántica)
  - $H$ (Hadamard: crea superposición)
  - $CNOT$ (puerta controlada: base del entrelazamiento)

## Qubit definicion fornal 
Si tuviera que redactar una **definición formal de qubit** para una **diapositiva académica**, cuidando la precisión matemática y la claridad conceptual, lo haría así:

---

### **Qubit: Definición Formal**

Un **qubit** (bit cuántico) es la unidad fundamental de información en computación cuántica. Se representa como un vector unitario en un espacio de Hilbert complejo bidimensional $\mathbb{C}^2$ con base ortonormal ${|0\rangle, |1\rangle}$:

∣ψ⟩=α∣0⟩+β∣1⟩,α,β∈C,∣α∣2+∣β∣2=1|\psi\rangle = \alpha |0\rangle + \beta |1\rangle, \quad \alpha, \beta \in \mathbb{C}, \quad |\alpha|^2 + |\beta|^2 = 1

Donde:

- $|0\rangle$ y $|1\rangle$ son los **estados base** (análogos al 0 y 1 clásicos).
    
- $\alpha$ y $\beta$ son **amplitudes complejas** que determinan la probabilidad de medir el qubit en cada estado.
    
- El estado $|\psi\rangle$ se encuentra en **superposición** de los estados base hasta que se realiza una medición.
    

---

### Notas complementarias (pueden ir en una segunda diapositiva o en la parte inferior):

- La **medición** del qubit en la base computacional da como resultado $|0\rangle$ con probabilidad $|\alpha|^2$ o $|1\rangle$ con probabilidad $|\beta|^2$.
    
- A diferencia del bit clásico, un qubit puede codificar múltiples valores simultáneamente gracias al principio de **superposición**.
    
- El qubit puede formar **entrelazamiento** con otros qubits, generando correlaciones no locales exclusivas de sistemas cuánticos.
    

---


## MAS SOBRE LA PARTE DE COMPUTACión CUANTICA


## SOBRE LA LIBRERIA.
### Historia 

Antes de Qiskit, IBM ya había dado un paso significativo en la democratización de la computación cuántica al lanzar el **IBM Quantum Experience** en mayo de 2016, haciendo que un computador cuántico real estuviera disponible a través de internet por primera vez. Sin embargo, utilizarlo no era un proceso sencillo. Los investigadores a menudo tenían que aprender las especificidades del hardware cuántico y el proceso de ejecución de trabajos era iterativo y lento.

Fue en este contexto que un equipo de investigadores y desarrolladores de IBM Quantum Experience, con la visión de simplificar la interacción con los computadores cuánticos, comenzó a trabajar en un kit de desarrollo de software (SDK) completo. Los nombres clave en esta fase inicial incluyen a **Jay Gambetta** (miembro de IBM y vicepresidente de IBM Quantum), **Ismael Faro** (Distinguished Engineer y Tech Lead de IBM Quantum Cloud) y **Andrew Cross** (Research Staff Member y Manager, y "padre" de OpenQASM).

Estos desarrolladores, con un enfoque en la experiencia del programador, se dedicaron a crear Qiskit utilizando Python como lenguaje base y herramientas como Jupyter Notebooks para facilitar el aprendizaje. El 3 de marzo de 2017, Jay Gambetta publicó las primeras líneas de código de Qiskit en GitHub, y el 7 de marzo de 2017, Qiskit v0.1 fue lanzado oficialmente como un marco de código abierto para programar computadores cuánticos.

Desde su lanzamiento, Qiskit ha crecido y evolucionado significativamente, pasando de ser una herramienta de investigación pionera a una pila de software robusta y de alto rendimiento. Ha visto más de 100 lanzamientos y ha sido adoptado por más de 550,000 usuarios, ejecutando billones de circuitos cuánticos en los sistemas de hardware cuántico de IBM.

## SOBRE AER Y LOS SIMULADORES:

## stados Cuánticos y Simulación en Qiskit

En Qiskit, cuando simulamos un circuito cuántico, los resultados se pueden representar de diferentes maneras. Un **Statevector** describe el estado puro de un sistema cuántico, ofreciendo una representación completa de las amplitudes de probabilidad de todos los posibles resultados. Por otro lado, una **Density Matrix** (Matriz de Densidad) es una representación más general que puede describir tanto estados puros como estados mixtos (aquellos que incluyen incertidumbre o ruido), siendo esencial para entender sistemas cuánticos más complejos o realistas. Finalmente, **QASM (Quantum Assembly Language)** es un lenguaje de bajo nivel que se usa para describir los circuitos cuánticos que se ejecutan en hardware real o en simuladores, permitiendo la comunicación entre Qiskit y las máquinas cuánticas subyacentes.