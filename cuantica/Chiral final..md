

# What is Chirality?
Chirality is a fundamental, Lorentz-invariant property of a **spinor** that
classifies how it transforms under the **irreducible representations
of the Lorentz group**. 

$$
\psi = 
\begin{pmatrix}
\chi_L \\[4pt]
\chi_R
\end{pmatrix},
\quad
\Lambda = 
\begin{pmatrix}
\Lambda_L & 0 \\[4pt]
0 & \Lambda_R
\end{pmatrix}
=
\begin{pmatrix}
\exp\!\left[\dfrac{i}{2}\,\boldsymbol{\sigma}\!\cdot\!(\boldsymbol{\theta} - i\boldsymbol{\phi})\right] & 0 \\[6pt]
0 & \exp\!\left[\dfrac{i}{2}\,\boldsymbol{\sigma}\!\cdot\!(\boldsymbol{\theta} + i\boldsymbol{\phi})\right]
\end{pmatrix},
\quad
\psi' = \Lambda \psi.
$$


$$


$$
# Chiral Dirac Equation
In the theory of irreducible representations of the Poincaré group (Wigner), 
each irreducible representation is defined by how the objects it describes 
transform under space-time translations. 

The conserved quantity associated with the generators of the translational subgroup 
$T(3+1)$ is the square of the four-momentum, $P^{\mu} P_{\mu}$, 
indicating that a fundamental property used to classify a particle is its **mass**. 

When this operator acts on an individual state, defined as $P_{\mu} \equiv i\,\partial_{\mu}$,
the following eigenvalue equation is obtained:

$$
i\,\partial_{\mu} \phi = k_{\mu} \phi
$$

Multiplying both sides by an arbitrary matrix $A^{\mu}$ and rearranging terms, 
we obtain the following equation, where $X^{\mu} = -i A^{\mu}$ 
is the matrix that guarantees the four-vector (first-rank tensor) behavior 
of the part of the equation describing the motion and energy of the spinor field 
($\phi \rightarrow \boldsymbol{\psi}$), 
and $Y = A^{\mu} k_{\mu}$ carries the information about the mass of the system.

$$
\left( X^{\mu}\partial_{\mu} + Y \right)\psi = 0
$$

To determine the explicit forms of $X^{\mu}$ and $Y$, 
Lorentz invariance of the system is imposed. 
Given the tensorial nature of these quantities, they transform as 
$\hat{\Lambda}^{\nu}_{\ \mu} X^{\mu} = \Lambda X^{\nu} \Lambda^{-1}$, 
and $Y = \Lambda Y \Lambda^{-1}$.

The requirement that $Y$ behaves as a Lorentz scalar 
(block-diagonal form), and that $X^{\mu}$ does not transform 
simultaneously as a scalar and as a four-vector, 
implies that $X^{\mu}$ must be block anti-diagonal. 
Using the Pauli matrices $\boldsymbol{\sigma}$, 
the Dirac matrices $\gamma^{\mu}$, and the chiral projection operators 
$P_L$ and $P_R$, we define:

$$
\boldsymbol{\sigma} = (\sigma^0, \vec{\sigma}),
\quad
\gamma^0 =
\begin{pmatrix}
0 & \sigma^0 \\[4pt]
\sigma^0 & 0
\end{pmatrix},
\quad
\gamma^k =
\begin{pmatrix}
0 & \sigma^k \\[4pt]
-\sigma^k & 0
\end{pmatrix},
\quad 
P_L =
\begin{pmatrix}
\sigma^0 & 0 \\[4pt]
0 & 0
\end{pmatrix},
\quad
P_R =
\begin{pmatrix}
0 & 0 \\[4pt]
0 & \sigma^0
\end{pmatrix}.
$$

Combining the definitions of the Lorentz transformation properties of 
$X^{\mu}$ and $Y$ with the Weyl representation of the Dirac matrices, 
one obtains the following general relation:

$$
\Big[
i\gamma^{\mu}\partial_{\mu}
+ i\!\left(
\dfrac{y_L}{x_R}P_L
+ \dfrac{y_R}{x_L}P_R
\right)
\Big]\psi = 0
$$

which shows that there are only two independent degrees of freedom 
in the derived equation.  
The squared Hamiltonian derived from this expression reads:

$$
H^2\psi =
\left(
\partial_k\partial^k -
\dfrac{y_L y_R}{x_L x_R}
\right)\psi
$$

so that the propagation mass term naturally emerges, 
and the remaining degree of freedom is identified with the choice 
of chiral basis, introducing the chiral angle $\alpha$ defined by

$$
m \equiv \pm i
\sqrt{\dfrac{y_L y_R}{x_L x_R}},
\qquad
\alpha \equiv -\dfrac{i}{2}
\ln\!\left(
\mp\sqrt{\dfrac{x_L y_L}{x_R y_R}}
\right)
$$

The final compact form of our Dirac equation with chiral symmetry is:

$$


$$
## Chiral Symmetric Dirac Equation}

$$
\left( i \gamma^\mu \partial_\mu - m e^{- i 2 \alpha \gamma^5} \right)\psi = 0
$$


--------------

Excelente, este comentario es muy pertinente —y viene de alguien que claramente entiende el contexto del póster. Vamos a desglosarlo en **tres partes** y luego te propongo una **versión revisada** que mantiene la estructura visual de tu póster pero evita la sobrecarga teórica.

---

### 1. Qué te están diciendo realmente

El comentario critica el **bloque “What is Chirality?”**, específicamente **la Ecuación (1)** de tu póster:

# [  
\psi =  
\begin{pmatrix}  
\chi_L \  
\chi_R  
\end{pmatrix},  
\quad  
\Lambda =  
\begin{pmatrix}  
\Lambda_L & 0 \ 0 & \Lambda_R  
\end{pmatrix}

\begin{pmatrix}  
\exp!\left[\frac{i}{2}\sigma\cdot(\theta - i\phi)\right] & 0\  
0 & \exp!\left[\frac{i}{2}\sigma\cdot(\theta + i\phi)\right]  
\end{pmatrix},  
\quad \psi' = \Lambda \psi  
]

#### En esencia:

- Dicen que **mostrar toda la matriz Λ** (con exponenciales, σ, θ, φ, etc.) **es demasiado** para el espacio y el nivel de detalle del póster.
    
- Esa matriz solo tiene sentido si **vas a explicar la transformación de Lorentz de forma explícita**, cosa que no parece posible por tiempo ni espacio visual.
    
- También, la expresión **ψ′ = Λψ** y la forma explícita de Λ son **redundantes**: ya se entiende que las componentes izquierda y derecha transforman con representaciones distintas.
    

Por eso te recomiendan **simplificar**, mostrando solo lo esencial: la separación en componentes quirales **y** cómo transforman cada una bajo rotaciones y boosts.

---

### 2. Qué implica físicamente (según el paper)

En el paper original de Watson y Musielak (ver pág. 3–4 del PDF), esta ecuación solo sirve para **mostrar cómo los espinores izquierdos y derechos se transforman bajo el grupo de Lorentz**:

[  
\chi_L \to \Lambda_L \chi_L, \quad  
\chi_R \to \Lambda_R \chi_R,  
]  
donde  
[  
\Lambda_L = e^{i\sigma\cdot(\theta - i\phi)/2}, \quad  
\Lambda_R = e^{i\sigma\cdot(\theta + i\phi)/2}.  
]

Pero ese nivel de detalle matemático tiene sentido **dentro del paper**, no necesariamente en un póster o presentación de 5–10 minutos.  
En tu caso, basta con enunciar el hecho físico:

> “Las componentes izquierda y derecha del espinor se transforman de manera distinta bajo boosts y rotaciones.”

---

### 3. Recomendación concreta (cómo mantener la estética visual del póster)

Tu bloque actual tiene buena estructura (título + texto + ecuación centrada).  
Podemos **mantener el mismo espacio** pero con una ecuación más limpia y un texto más conceptual.

#### Versión revisada sugerida:

---

**What is Chirality?**

Chirality is a Lorentz-invariant property of spinor fields that distinguishes how their left- and right-handed components transform under Lorentz transformations.

[  
\psi =  
\begin{pmatrix}  
\chi_L \  
\chi_R  
\end{pmatrix},  
\qquad  
\chi_L \to \Lambda_L \chi_L, \quad  
\chi_R \to \Lambda_R \chi_R  
]

The two chiral components transform with inequivalent representations of the Lorentz group:  
left-handed spinors with ((\tfrac{1}{2}, 0)), and right-handed spinors with ((0, \tfrac{1}{2})).

---

### Ventajas de esta versión

- **Visualmente sigue siendo una ecuación** (mantiene equilibrio gráfico).
    
- **Elimina la matriz exponencial** y el ψ′ = Λψ redundante.
    
- **Refuerza el contenido conceptual**, que es lo más relevante en un póster.
    
- **Reduce carga cognitiva:** no obliga al lector a recordar la estructura del grupo de Lorentz.
    

---

¿Quieres que te prepare la **versión en español** (para tu presentación o defensa oral), o prefieres dejar esta sección del póster en inglés técnico como está el resto?