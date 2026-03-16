
# **División del trabajo en 3 personas**

---

# **Persona 1: Fundamentos y construcción del operador de momento angular**

**(Bases conceptuales + definiciones + representaciones + rotaciones)**

Esta persona prepara **todo el andamiaje matemático inicial**, necesario para que las otras dos puedan resolver el problema de autovalores y luego aplicar la ECS.

### **A. Resultados que debe recopilar y presentar (1–1.4)**

No debe demostrar nada nuevo, solo sintetizar lo que el curso ya dio:

- Representación de la partícula libre en x, p y E.
    
- Transformadas entre representaciones.
    
- Estados propios y productos internos.
    
- Operadores de simetría conocidos: traslación y evolución temporal.  
    Esto sirve como “kit matemático” para el resto del trabajo.
    

### **B. Operador momento angular (Sección 2)**

- Definir **L̂ = r̂ × p̂**.
    
- Explicar la analogía con la expresión clásica y el rol de la no conmutatividad.
    

### **C. Representación en posición (Sección 3)**

1. **Cartesianas:**
    
    - Derivar L̂ = −iħ r×∇.
        
    - Escribir L̂x, L̂y, L̂z.
        
2. **Esféricas:**
    
    - Derivar L̂z = −iħ ∂/∂ϕ.
        
    - Derivar L̂² en coordenadas esféricas.
        

### **D. L̂ como generador de rotaciones (Sección 4)**

- Construir R̂(θ) = exp(−i θ·L̂/ħ).
    
- Mostrar su acción sobre kets y funciones.
    
- Relacionar con la conservación del momento angular.
    

---

## **Resultado esperado de Persona 1:**

Un bloque sólido y coherente que deje listo:

- Las expresiones explícitas de L̂, L̂z, L̂².
    
- La interpretación geométrica (rotaciones).
    
- Las herramientas necesarias para calcular conmutadores y resolver autovalores.
    

Este trabajo alimenta directamente a la Persona 2.

---

# **Persona 2: Álgebra, valores propios y armónicos esféricos**

**(Conmutadores → espectro → Yℓm → estructura de la base |ℓ,m⟩)**

Esta persona usa todo lo construido por Persona 1 (expresiones en coordenadas y propiedades de L̂) para desarrollar el corazón matemático del problema: el álgebra del momento angular y la solución espectral.

### **A. Álgebra de conmutadores (Sección 5)**

- Demostrar:  
    [L̂x, L̂y] = iħ L̂z, etc.
    
- Demostrar:  
    [L̂², L̂i] = 0.
    
- Interpretación física: conjunto completo de observables compatibles.
    

### **B. Problema de valores propios (Sección 6)**

1. **Autovalores de L̂z**
    
    - Resolver L̂z Y = λY
        
    - Mostrar que Y = f(θ) e^{i m ϕ}, con m ∈ Z.
        
2. **Autovalores de L̂²**
    
    - Sustituir Y = f(θ)e^{i mϕ}.
        
    - Obtener la ecuación diferencial para f(θ).
        
3. **Aparición de ℓ y m**
    
    - Explicar por qué λ = ħ² ℓ(ℓ+1).
        
    - Introducir los **armónicos esféricos Yℓm(θ,ϕ)**.
        
    - Explicar normalización, dominio de ℓ y m, significado físico.
        
4. **Estados propios |ℓ,m⟩**
    
    - Escribir:  
        L̂² |ℓ,m⟩ = ħ² ℓ(ℓ+1)|ℓ,m⟩  
        L̂z |ℓ,m⟩ = ħ m |ℓ,m⟩
        

---

## **Resultado esperado de Persona 2:**

Entrega todo el marco espectral necesario para expandir la ECS en la base |k,ℓ,m⟩.  
Persona 3 comienza **exactamente** desde los resultados de esta persona.

---

# **Persona 3: Schrödinger en la representación de momento angular + síntesis final**

**(Solución temporal → transformaciones → reconstrucción de MQ)**

Esta persona toma la base |k,ℓ,m⟩ construida por Persona 2 y la usa para resolver la ecuación de Schrödinger y construir la versión completa del formalismo.

### **A. Ecuación de Schrödinger en la base |k,ℓ,m⟩ (Sección 7)**

- Expansión de |ψ(t)⟩ en esa base.
    
- Proyección para obtener la ecuación para ψ_{kℓm}(t).
    
- Mostrar que satisface:  
    iħ ∂ψ/∂t = (ħ²k²/2m) ψ.
    

### **B. Solución de la ECS (Sección 8)**

- Resolver: ψ(t) = ψ(0) e^{−i ħk² t / (2m)}.
    
- Reconstruir |ψ(t)⟩ como suma e integral.
    

### **C. Transformación a otras representaciones (Sección 9)**

1. A posición: usar  
    ⟨r|k,ℓ,m⟩ = jℓ(kr) Yℓm(r̂)
    
2. A momento lineal: usar delta deformada.
    
3. A energía: relación E = ħ²k²/(2m).
    
4. Diagrama de transformaciones completo.
    

### **D. Síntesis del formalismo cuántico (Sección 10)**

Usando todo el trabajo previo, redactar:

- Postulados.
    
- Operadores y observables.
    
- Teoremas de conservación.
    
- Correspondencia con la mecánica clásica.
    
- Motivación hacia la ecuación de Dirac y el espín.
    

---

## **Resultado esperado de Persona 3:**

El cierre conceptual del informe, mostrando cómo toda la estructura cuántica emerge naturalmente de la simetría rotacional y del análisis espectral.

---

# **Resumen visual: flujo entre las personas**

```
PERSONA 1
  ↓ (expresiones de L̂, L̂², rotaciones)
PERSONA 2
  ↓ (autovalores, Yℓm, base |ℓ,m⟩)
PERSONA 3
  ↓ (ECS, soluciones, transformaciones, síntesis)
```
