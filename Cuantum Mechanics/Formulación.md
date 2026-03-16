La dinamica de las Onda-particulas esta descrita por una funcion de onda. dad por:

$$\psi_{0}(x,t)$$

Y las particulas estan caracterizadas por paquetes de ondas, dadas por $$\psi(x,t)=\frac{1}{\sqrt{ 2 \pi  }}\int_{-\infty}^{\infty} \phi(k)e^{kx-\omega t} \, dk $$
que es  una superposicion de ondas al rededor de 0

# Herramientas matematicas para la mecanica cuantica.



### Espacio vectorial lineal 

 compuesto por Vectores y escalares de la forma $\phi$ $\psi$ $\chi$ .. y escalares a,b,c, con multiplicación por escalar y suma. 
 
## Espacios de Hilbert 
Un espacio de Hilbert denotado por $\mathcal{H}$ esta compuesto por los mismos Vectores y escalares de la forma $\phi$ $\psi$ $\chi$ .. y escalares a,b,c,, pero que cumplen 4 condiciones.

1. Es un espacio vectorial lineal 
2. La base de este espacio es la de los numeros complejos $\mathcal{C}$, Donde el producto interno entre 2 Vectores se denota como $\braket{\psi|\phi}$

Sí, el **espacio dual** $\mathcal{H}^*$ es el conjunto de **funcionales lineales** que actúan sobre los elementos del espacio original $\mathcal{H}$.

---

### 💬 Dicho de otra forma:

- Cada elemento del espacio dual $\mathcal{H}^*$ es una **función lineal** que toma un vector $\ket{\psi} \in \mathcal{H}$ y lo transforma en un número complejo, es decir, un **escalar** en $\mathbb{C}$.
    
- Así, los elementos de $\mathcal{H}^*$ son como **medidores** o **lectores** de los vectores en $\mathcal{H}$.
    

---

### 🔁 Relación entre los espacios:

En notación de Dirac:

- $\ket{\psi} \in \mathcal{H}$: es un **estado** (vector).
    
- $\bra{\phi} \in \mathcal{H}^*$: es un **funcional** que actúa sobre $\ket{\psi}$.
    
- El producto escalar se escribe como:
    

$$⟨ϕ∣ψ⟩=⟨ϕ∣(∣ψ⟩)∈C\langle \phi | \psi \rangle = \bra{\phi}(\ket{\psi}) \in \mathbb{C}$$

---

### 🎯 Gracias al Teorema de Riesz:

En espacios de Hilbert, a cada $\bra{\phi} \in \mathcal{H}^*$ le corresponde **de manera única** un $\ket{\phi} \in \mathcal{H}$, de modo que:

$$⟨ϕ∣(∣ψ⟩)=⟨ϕ∣ψ⟩\bra{\phi}(\ket{\psi}) = \langle \phi | \psi \rangle$$

---

### 🧠 Imagen mental:

Piensa en $\mathcal{H}$ como un espacio donde "viven" los vectores (estados cuánticos), y en $\mathcal{H}^*$ como un conjunto de **herramientas matemáticas** que te permiten hacer **mediciones** o **proyecciones** sobre ellos.

---

## Los operadores viven en el espacio dual ?

### ✅ ¿Los operadores viven en el espacio dual?

**No**, los operadores **no viven en el espacio dual** $\mathcal{H}^*$;  
más bien, **actúan sobre** el espacio de Hilbert $\mathcal{H}$ (y también pueden relacionarse con $\mathcal{H}^*$ dependiendo del caso).

---

### 🧠 ¿Dónde viven los operadores?

Los operadores **lineales** (como los observables en mecánica cuántica) viven en el **espacio de endomorfismos** del espacio de Hilbert:

$$L(H)={A:H→H}\mathcal{L}(\mathcal{H}) = \{ A : \mathcal{H} \to \mathcal{H} \}$$

Es decir, transforman vectores en otros vectores dentro del mismo espacio.

---

### 🔁 ¿Y cómo se relacionan con el espacio dual?

A todo operador $A : \mathcal{H} \to \mathcal{H}$ le corresponde un **operador adjunto** $A^\dagger$ que actúa sobre los elementos de $\mathcal{H}^*$:

$$⟨ϕ∣A=⟨A†ϕ∣\langle \phi | A = \langle A^\dagger \phi |$$

Esto indica que los operadores **no viven en** $\mathcal{H}^*$, pero **pueden inducir acciones** sobre este mediante su adjunto.

---

### ✴️ En notación de Dirac:

- Los kets viven en $\mathcal{H}$:
    

$$∣ψ⟩∈H_{0}$$

- Los bras viven en $\mathcal{H}^*$:
    

$$\bra{\phi} \in \mathcal{H}^*$$

- Un operador $A$ actúa sobre kets:
    

$$A \ket{\psi} \in \mathcal{H}$$

- Su adjunto actúa sobre bras:
    

$$\bra{\phi} A = \bra{A^\dagger \phi}$$

---

### 🧩 Conclusión:

|Objeto|Vive en...|Acción|
|---|---|---|
|$\ket{\psi}$|$\mathcal{H}$|Vectores (estados)|
|$\bra{\phi}$|$\mathcal{H}^*$|Funcionales lineales (bras)|
|$A$ operador|$\mathcal{L}(\mathcal{H})$|Transformación lineal sobre $\mathcal{H}$|
|$A^\dagger$|$\mathcal{L}(\mathcal{H})$|Relacionado con acción en $\mathcal{H}^*$|

---

Si quieres también te lo puedo dejar como archivo `.md` listo para importar en Obsidian o con encabezados personalizados si tienes una plantilla específica.