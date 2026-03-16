
---

# Guía de Exposición – _Arquitectura y Patrones de Diseño de `dirac_solver`_

---

## **Introducción (Sebastián, 2 min)**

- **Frase inicial:**  
    _“Hoy vamos a presentar la arquitectura de `dirac_solver`, una librería científica para resolver la ecuación de Dirac. Lo importante es cómo su diseño aprovecha patrones de software para lograr modularidad, extensibilidad y mantenibilidad.”_
    
- Explicar el objetivo: separación de conceptos → problema físico vs. algoritmos numéricos.
    
- _“Cada patrón responde a un problema real de diseño, no son solo teoría.”_
    

---

## **Parte de Julián (≈11 min)**

### 1. Tabla Comparativa (2 min)

- Presentar el panorama general de los patrones y qué problema resuelven.
    
- _“Esta tabla es como nuestro mapa: cada patrón ataca una dificultad distinta en el diseño del solver.”_
    

### 2. Builder (2 min)

- Explicar problema de constructores con demasiados parámetros.
    
- Mostrar el ejemplo con `DiracProblemBuilder`.
    
- _“Así el usuario construye la simulación paso a paso, de manera fluida y legible.”_
    

### 3. Strategy (2 min)

- Explicar flexibilidad de cambiar algoritmos sin tocar el núcleo.
    
- Ejemplo: Crank-Nicolson ↔ Split Operator.
    
- _“Esto da libertad al científico: probar métodos distintos sin reescribir nada.”_
    

### 4. Template + Factory Method (2–3 min)

- Explicar Template como “esqueleto” y Factory como “creador centralizado”.
    
- Ejemplo: `BasePotential` + `create_potential()`.
    
- _“Garantizamos consistencia: cada potencial se crea con la misma interfaz, sin importar el detalle interno.”_
    

### Transición hacia Camilo:

_“Hasta aquí vimos cómo se definen y ensamblan los problemas y algoritmos. Ahora Camilo nos mostrará cómo se visualizan, registran y simplifican los procesos en `dirac_solver`.”_

---

## **Parte de Camilo (≈11 min)**

### 5. Observer (2 min)

- Explicar independencia simulación ↔ visualización.
    
- Ejemplo: `WavefunctionPlotter`, `EnergyLogger`.
    
- _“La simulación solo notifica, los observadores hacen el resto.”_
    

### 6. Facade (2 min)

- Explicar interfaz simplificada para I/O.
    
- Ejemplo: `IOManager.save()` y `IOManager.load()`.
    
- _“El usuario no necesita pelear con HDF5 ni npz: el Facade se encarga de todo.”_
    

### 7. Decorator (2–3 min)

- Explicar cómo añadir funcionalidades dinámicas.
    
- Ejemplo: logging, validaciones, medir tiempos.
    
- _“Es como ponerle un traje nuevo a un solver: sigue siendo el mismo, pero ahora tiene superpoderes.”_
    

### 8. Adapter (2–3 min)

- Explicar interoperabilidad con librerías externas.
    
- Ejemplo: `PETScAdapter`.
    
- _“El usuario no nota si corre en NumPy, PETSc o GPU: el Adapter traduce todo.”_
    

### Transición hacia Sebastián:

_“Ya vimos los patrones en acción. Sebastián nos contará cómo se relacionan, qué alternativas se descartaron y por qué.”_

---

## **Parte de Sebastián (≈11 min)**

### 9. Relaciones entre Patrones (2–3 min)

- Explicar cómo los patrones se conectan:
    
    - Builder → Strategy/Factory.
        
    - Strategy ↔ Observer.
        
    - Facade ↔ Adapter.
        
- _“El valor real está en la sinergia: no son piezas aisladas, sino engranajes de un mismo motor.”_
    

### 10. Alternativas Descartadas (3–4 min)

- Explicar qué opciones se consideraron y por qué se descartaron.
    
- Ejemplo:
    
    - Builder vs. constructores telescópicos.
        
    - Strategy vs. if/else.
        
    - Decorator vs. herencia múltiple.
        
- _“Cada patrón ganó porque hacía el diseño más claro, extensible y mantenible.”_
    

### 11. Conclusión (2–3 min)

- Recapitular: modularidad, extensibilidad, mantenibilidad, flexibilidad.
    
- **Frase final:**  
    _“`dirac_solver` no es solo un solver de la ecuación de Dirac, es una arquitectura sólida que permite crecer de manera ordenada, lista para investigación y aplicaciones de alto rendimiento.”_
    
