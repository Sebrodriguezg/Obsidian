
Este resumen abarca todos los conceptos fundamentales del Capítulo 2, "Leyes de Conservación y Ecuaciones Diferenciales", extrayendo la información clave de las fuentes proporcionadas y complementando la discusión previa sobre las Secciones 2.3 y 2.4.

El Capítulo 2 sienta las bases para el estudio de las ecuaciones diferenciales parciales (PDE) mediante la derivación de modelos a partir de principios físicos, centrándose en la conservación de cantidades.

### I. Fundamentos de las Leyes de Conservación

1. **Forma Integral:** El concepto central es que la masa total de una cantidad $q$ en una sección ($\int q(x,t) dx$) solo puede cambiar debido al flujo ($F$) a través de sus puntos extremos ($F_1 - F_2$).
2. **Forma Diferencial:** Asumiendo que $q$ es una función lo suficientemente suave, la ley de conservación integral se transforma en la **forma diferencial**: $$\mathbf{q_t (x, t) + f(q(x, t))_x = 0}$$ donde $f(q)$ es la **función de flujo** (flux function).
3. **Forma Cuasilineal:** Si $q$ es suave, la ecuación puede reescribirse como $q_t + f'(q)q_x = 0$, donde $f'(q)$ es la matriz Jacobiana. La forma conservativa es la más fundamental y esencial para manejar soluciones discontinuas.

### II. Ecuaciones Fundamentales (Lineales y Parabólicas)

#### 2.1 La Ecuación de Advección

- **Modelo:** Describe el transporte de un trazador o sustancia $q$ en un fluido que fluye a una velocidad constante $\bar{u}$.
- **Forma:** $q_t + \bar{u}q_x = 0$.
- **Solución:** La solución $q(x, t) = \tilde{q}(x - \bar{u}t)$ muestra que la forma de onda $\tilde{q}$ se propaga a velocidad constante $\bar{u}$.
- **Características:** Las curvas a lo largo de las cuales $q$ es constante se llaman **características**.
- **Coeficientes Variables:** Si la velocidad $u(x)$ varía, la ley de conservación es $q_t + (u(x)q)_x = 0$ (forma conservativa) o $q_t + u(x)q_x = 0$ (forma no conservativa o **ecuación de color**).

#### 2.2 Difusión y Advección–Difusión

- **Difusión:** Modelada por la **Ley de Fick**, que establece que el flujo es proporcional al gradiente de $q$: $\text{flujo} = -\beta q_x$.
- **Ecuación de Difusión:** $q_t = \beta q_{xx}$. Esta ecuación es de tipo **parabólico**.
- **Advección–Difusión:** Combina ambos efectos: $q_t + \bar{u}q_x = \beta q_{xx}$.

#### 2.3 La Ecuación del Calor y 2.4 Funciones de Capacidad ($\kappa$)

(Temas discutidos previamente, se resumen los puntos clave)

- **Ecuación del Calor:** Modela la difusión de **energía interna** ($E$) mediante la vibración térmica de las moléculas.
- **Cantidad Conservada:** $E = \kappa(x)q(x, t)$, donde $q$ es la temperatura y $\kappa(x)$ es la **capacidad calorífica**. El flujo de energía se rige por la **Ley de Fourier**: $\text{flujo} = -\beta q_x$.
- **Función de Capacidad:** $\kappa$ se generaliza para otras leyes, donde el flujo depende de $q$, pero la cantidad conservada es $\kappa q$. La ley general es $\mathbf{\kappa q_t + f(q)_x = 0}$.
- **Relevancia Numérica:** Esta forma es crucial para el **Capacity-Form Differencing** (Sección 6.16) y para el trabajo con mallas no uniformes (Sección 6.17).

#### 2.5 Términos Fuente (Source Terms)

- Si la cantidad $q$ se crea o destruye en el medio, se añade un término fuente $\psi(q, x, t)$: $q_t + f(q)_x = \psi(q)$.
- Ejemplos físicos incluyen fuentes externas de calor o reacciones químicas (cinética). Un término fuente no acotado (delta function) en el espacio se llama **término fuente singular** y se relaciona con las **leyes de balance** (balance laws).

### III. Ecuaciones No Lineales y Lineales en Fluidos

#### 2.6 Ecuaciones No Lineales en Dinámica de Fluidos

- Al modelar la densidad ($\rho$) y la velocidad ($u$) del fluido (gas) conjuntamente, las ecuaciones se vuelven no lineales.
- **Conservación de Masa (Ecuación de Continuidad):** $\rho_t + (\rho u)_x = 0$.
- **Conservación de Momento:** $(\rho u)_t + (\rho u^2 + p)_x = 0$. Incluye el flujo advectivo ($\rho u^2$) y el microscópico (presión $p$).
- El sistema se cierra típicamente con una ecuación para la **conservación de energía** y una **ecuación de estado** ($p = P(\rho, E)$).

#### 2.7 Acústica Lineal y 2.8 Ondas Sonoras

- La acústica lineal se obtiene al linealizar las ecuaciones no lineales alrededor de un estado constante.
- Para un gas estacionario, las ecuaciones son $p_t + K_0 u_x = 0$ y $\rho_0 u_t + p_x = 0$.
- La **velocidad de propagación** ($s$) de las ondas es un valor propio ($\lambda$) de la matriz de coeficientes. Para acústica, $s = \pm c_0$, donde $c_0 = \sqrt{K_0/\rho_0}$.
- La solución general es una **superposición de ondas simples** que se propagan sin cambiar de forma.

### IV. Hiperbolicidad y Tipos de Ecuaciones

#### 2.9 Hiperbolicidad de Sistemas Lineales

- **Definición:** Un sistema $q_t + A q_x = 0$ es hiperbólico si la matriz $A$ tiene **valores propios reales** y un conjunto completo de vectores propios linealmente independientes.
- Esto es esencial porque permite la **descomposición** del sistema en $m$ ecuaciones de advección desacopladas para las **variables características** ($w = R^{-1}q$).
- La hiperbolicidad implica que la información se propaga a una velocidad finita, lo que delimita el **dominio de dependencia**.

#### 2.11 Hiperbolicidad de Sistemas No Lineales

- Una ley de conservación no lineal $q_t + f(q)_x = 0$ es hiperbólica si su matriz Jacobiana $f'(q)$ es diagonalizable con valores propios reales en la región de interés.
- El flujo isentrópico de gas, por ejemplo, es **estrictamente hiperbólico** con valores propios $\lambda = u \pm c$.

### V. Ejemplos de Aplicación Adicionales

#### 2.12 Mecánica de Sólidos y Ondas Elásticas

- La teoría de la elasticidad resulta en sistemas hiperbólicos que modelan las **Ondas P** (compresionales, rápidas) y **Ondas S** (cizallamiento/shear, lentas).
- Los sistemas unidimensionales que modelan estas ondas son **estructuralmente idénticos** a las ecuaciones de acústica.

#### 2.13 Gas Dinámico Lagrangiano y el p-System

- Al seguir el movimiento de las partículas de fluido ($\xi$), se obtiene la forma lagrangiana, que para flujo isentrópico se reduce al **p-System**: $v_t - u_x = 0$ y $u_t + p(v)_x = 0$, donde $v$ es el volumen específico. Este sistema es hiperbólico si $p'(v) < 0$.

#### 2.14 Ondas Electromagnéticas

- Las **ecuaciones de Maxwell** (en condiciones ideales) son un sistema hiperbólico de primer orden.
- Para una onda plana unidimensional, se reducen a dos ecuaciones con una velocidad de propagación $c = 1/\sqrt{\epsilon\mu}$.

### VI. Resumen Conceptual Global del Capítulo

El Capítulo 2 establece la base matemática para modelar fenómenos de transporte y propagación de ondas. Los conceptos más importantes son:

1. **La Primacía de la Conservación:** La forma integral de la ley de conservación es la definición física fundamental y la base para los métodos de volumen finito.
2. **Difusión vs. Onda:** El capítulo distingue entre ecuaciones parabólicas (difusión/calor, gobernadas por gradientes, $q_{xx}$) y ecuaciones hiperbólicas (advección/ondas, gobernadas por el flujo, $q_x$).
3. **El Rol de $\kappa$:** La función de capacidad $\kappa$ es crucial para distinguir entre la variable del flujo ($q$) y la cantidad conservada ($\kappa q$) [2.4].
4. **Hiperbolicidad:** Es la condición matemática que garantiza la existencia de soluciones tipo onda que se propagan a velocidad finita (determinada por los valores propios), y permite la descomposición del sistema en variables características.
5. **Relevancia de la Forma de Primer Orden:** El libro se centra en sistemas hiperbólicos de **primer orden** porque esta forma es más adecuada para el desarrollo de **métodos de volumen finito de alta resolución**.

---

_Analogy:_ Chapter 2 functions as the **foundation** of a grand architectural project. It provides the **conservation laws** (the unbreakable engineering principles), distinguishing between materials that diffuse slowly (like **heat**, the parabolic equations) and structures that propagate energy quickly (like **waves**, the hyperbolic equations). Crucially, it defines the necessary structural integrity—**hyperbolicity**—that ensures a reliable wave structure can be built upon later using numerical methods.