Buena pregunta — importante para decidir si la aproximación unidimensional (onda plana) es válida.

### Regla básica

La aproximación 1D (ondas planas) suele ser válida cuando el **diámetro $D$ del cilindro es mucho menor que la longitud de onda $\lambda$** en el material. Una regla práctica conservadora es exigir  
$$  
D \ll \lambda \quad\text{o}\quad \lambda \gtrsim 10D.  
$$  
La longitud de onda viene dada por  
$$  
\lambda=\frac{c}{f},  
$$  
con $c$ la velocidad de la onda longitudinal en el sólido y $f$ la frecuencia. Para un sólido homogéneo y lineal,  
$$  
c_L=\sqrt{\frac{E}{\rho}}.  
$$

### Valores tipo (cálculos)

Para materiales típicos:

- Aluminio: $E\approx 69\ \text{GPa}$, $\rho\approx 2700\ \text{kg/m}^3 ;\Rightarrow; c\approx 5055\ \text{m/s}$.
    
- Acero: $E\approx 210\ \text{GPa}$, $\rho\approx 7850\ \text{kg/m}^3 ;\Rightarrow; c\approx 5172\ \text{m/s}$.
    

Si $D=1\ \text{mm}=10^{-3}\ \text{m}$ y usamos la regla $\lambda \gtrsim 10D$ (es decir $\lambda\gtrsim 0.01\ \text{m}$), las frecuencias límite serían aproximadamente

- Aluminio: $f \ll c/\lambda \approx 5.05\times 10^{5}\ \text{Hz}$ (≈ 505 kHz).
    
- Acero: $f \ll 5.17\times 10^{5}\ \text{Hz}$ (≈ 517 kHz).
    

Eso implica que **para frecuencias habituales de audio y ultrasonido razonable** (por ejemplo hasta decenas/hasta centenares de kHz) la aproximación 1D resulta perfectamente adecuada para un cilindro de 1 mm de diámetro.

### ¿Qué pasa si subes la frecuencia o aumentas el diámetro?

Cuando $\lambda$ se aproxima al orden de $D$ aparecen efectos transversales y dispersión: modos radiales y modos de corte empiezan a ser excitable, y la relación simple $c=\sqrt{E/\rho}$ ya no describe completamente la propagación axial. El problema exacto se rige por la **relación de dispersión Pochhammer–Chree** para ondas en una barra/cilindro: muestra que la velocidad efectiva depende de $kR$ (con $R$ radio) y aparecen modos con diferentes velocidades y perfiles radiales.

### Cómo incorporar el calibre ($D$) en el modelo si lo necesitas

Tienes varias opciones prácticas, ordenadas por complejidad:

1. **1D mejorado (con área):** conserva la ecuación 1D pero usa la sección transversal $A=\pi R^2$ para relacionar fuerzas / desplazamientos (útil si sólo te interesan desplazamientos axiales promedio). No modela modos radiales.
    
2. **Teorías de viga/varilla (Saint-Venant, rod theory):** para vibraciones axiales simples, la teoría de varilla lineal es la que hemos usado; incluye $A$ y masa por longitud $\rho A$. No captura modos radiales.
    
3. **Relación de dispersión Pochhammer–Chree (analítica):** si necesitas precisión cuando $R\sim\lambda$ puedes usar esa teoría para calcular las velocidades de las distintas ramas (longitudinal fundamental y modos secundarios). Es más laboriosa (ecuaciones trascendentes).
    
4. **Modelo axisimétrico 2D (r–x) con elementos finitos o diferencias finitas:** resuelve la ecuación elástica en coordenadas axiales y radiales; captura perfectamente efectos del radio, modos transversales y el acoplamiento entre ellos. Es la opción que recomiendo si vas a frecuencias altas o quieres estudiar modos radiales.
    
5. **Simulación 3D:** necesaria sólo si hay geometría compleja o condiciones no axisimétricas; costosa computacionalmente.
    

### Recomendación práctica

- Si trabajarás con frecuencias $f \lesssim 100\ \text{kHz}$ y $D\approx 1\ \text{mm}$, la aproximación 1D (onda plana) **es totalmente razonable** y mucho más simple de implementar.
    
- Si planeas estudiar **ultrasonidos por encima de ~200–500 kHz** o buscas resonancias radiales/multimodo, entonces deberías usar un **modelo axisimétrico (2D)** o consultar la **relación de dispersión Pochhammer–Chree**.
    

### ¿Quieres que haga algo ahora?

Puedo, sin pedir más datos:

- calcular la frecuencia límite exacta para otro material si me das $E$ y $\rho$ (o puedo usar valores típicos);
    
- escribir la versión 1D que incluya la sección $A$ y la relación fuerza–desplazamiento;
    
- o preparar un esbozo de la implementación axisimétrica (ecuaciones y esquema numérico) si planeas frecuencias altas.
    

Dime cuál de las tres opciones prefieres y lo preparo.