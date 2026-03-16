
# QUÉ SIGNIFICA QUE LA SIMULACIÓN SE FRENE EN EL RÉGIMEN NO LINEAL

Cuando dices _“se frena”_, normalmente ocurre una de estas cosas:

- El paso de tiempo CFL cae bruscamente a valores casi cero
    
- El integrador rechaza repetidamente el paso de tiempo
    
- Aparecen variables no físicas:
    
    - densidad negativa
        
    - presión negativa
        
    - $v^2 \ge 1$
        
- Falla la recuperación de variables primitivas
    
- Aparecen `NaN` o `Inf`
    
- El código entra en un bucle de reducción infinita de `dt`
    

Esto sucede **justo cuando aparecen**:

- vorticidad intensa
    
- corrientes fuertes
    
- capas delgadas
    
- reconexión magnética
    

Es decir, **cuando la dinámica se vuelve no lineal y físicamente interesante**.

---

# CAUSAS MÁS PROBABLES (ORDENADAS POR FRECUENCIA REAL)

## 🔴 CAUSA #1 — Fallo en la recuperación de variables primitivas

En RMHD resistivo, la inversión de conservadas a primitivas se vuelve **no convexa** en el régimen no lineal, especialmente cuando hay:

- corrientes grandes
    
- regiones con $E \sim B$
    
- magnetización local alta
    

El solver de primitivas (Newton–Raphson, cúbico, etc.) **falla justo ahí**.

**Síntomas típicos**:

- La simulación corre bien hasta cierto tiempo
    
- De repente el `dt` colapsa
    
- Aparece una celda con presión o densidad negativa
    

---

## 🔴 CAUSA #2 — CFL hiperrestrictivo por ondas resistivas

En RMHD resistivo, la velocidad característica máxima incluye un término resistivo:

$\lambda_{\max} \sim \max(c,\sqrt{\eta / \Delta x})$

Cuando el régimen no lineal genera escalas pequeñas:

- $\Delta x_{\text{efectiva}}$ disminuye
    
- El CFL se vuelve extremadamente pequeño
    

Esto **no ocurre en régimen lineal**, solo cuando aparecen capas finas.

---

## 🔴 CAUSA #3 — Corrientes y campos eléctricos no acotados

En el régimen no lineal:

$\mathbf{J} = \nabla \times \mathbf{B}$

- La corriente crece fuertemente
    
- El campo eléctrico resistivo es  $\mathbf{E} = \eta \mathbf{J}$
    
- Puede ocurrir $|E| \gtrsim |B|$
    

Esto rompe:

- la hiperbicidad del sistema
    
- la estabilidad del solver RMHD
    

---

## 🔴 CAUSA #4 — Limpieza de $\nabla \cdot B$ demasiado agresiva

Durante la no linealidad:

- $\nabla \cdot B$ aumenta
    
- El esquema de limpieza reacciona con ondas rígidas
    
- Se introducen escalas artificiales muy rápidas
    
- El `dt` colapsa
    

Este problema **no aparece en régimen lineal**.

---

## 🔴 CAUSA #5 — Reconexión mal resuelta

Cuando aparecen:

- X-points
    
- current sheets
    

y se combinan:

- $\eta$ pequeña
    
- resolución insuficiente
    

el sistema entra en una región **numéricamente singular**.

---

# QUÉ REVISAR EXACTAMENTE EN EL CÓDIGO

Esto no es conceptual, es **línea por línea**.

---

## 3.1 Recuperación de variables primitivas (CRÍTICO)

Busca en tu código:

- Método usado (Newton–Raphson, cúbico, híbrido)
    
- Qué ocurre si el solver no converge
    

**Checklist obligatorio**:

- ¿Hay límites explícitos en:
    
    - densidad mínima
        
    - presión mínima
        
    - condición $v^2 < 1$?
        
- ¿Se reduce `dt` y se reintenta?
    
- ¿O se aborta directamente?
    

Solución típica:  
Agregar _floors_ **solo cuando el solver falla**, no globalmente.

---

## 3.2 Paso de tiempo resistivo

Verifica que el paso de tiempo incluya el término difusivo:

$dt_\eta = C \frac{\Delta x^2}{\eta}$

Muchos códigos tipo Cueva/Miranda **no incluyen este término**, y el colapso es inevitable.

---

## 3.3 Campo eléctrico

Revisa si el código:

- Limita explícitamente $|E| \le |B|$
    
- Impone causalidad relativista
    

Si no, el régimen no lineal rompe el sistema.

---

## 3.4 Limpieza de $\nabla \cdot B$

Revisa los parámetros:

- $c_h$
    
- $c_p$
    

Regla práctica:

- $c_h \sim c$
    
- $c_p$ no demasiado pequeño
    

Prueba reducir la intensidad del cleaning **solo después de que empieza la no linealidad**.

---

## 3.5 Diagnóstico local del colapso

Antes de abortar la simulación, imprime:

- índice de la celda problemática
    
- valores locales de:
    
    - $\rho$
        
    - $p$
        
    - $\mathbf{v}$
        
    - $\mathbf{B}$
        
    - $\mathbf{E}$
        
    - $\mathbf{J}$
        

Si no sabes **qué celda muere**, no puedes diagnosticar el problema.

---

# PLAN PASO A PASO PARA AISLAR EL MECANISMO

## PASO 1 — Hidrodinámica relativista pura

- $B = 0$
    
- $\eta = 0$
    

Si también se frena, el problema es **numérico general**.


---

## PASO 2 — RMHD ideal

- $B \neq 0$
    
- $\eta = 0$
    

Si aquí no se frena, el problema es **100% resistivo**.

---

## PASO 3 — Barrido en resistividad

Corre simulaciones con:

- $\eta$
    
- $\eta/10$
    
- $\eta/100$
    

Observa en qué punto colapsa.

---

## PASO 4 — Aumentar _floors_ temporalmente

Solo para diagnóstico:

- $\rho_{\min}$
    
- $p_{\min}$
    

Si ahora sobrevive, el fallo está en la inversión a primitivas.

---

## PASO 5 — Congelar un `dt` mínimo

Impide que:

$dt < 10^{-10}$

Si entra en loop infinito, el problema son ondas rígidas (resistivas o de cleaning).

---

# INTERPRETACIÓN FINAL (IMPORTANTE)

Lo que te ocurre **no es un error conceptual**.  
Es **exactamente el punto más difícil de RMHD resistivo**.

De hecho:

- Muchos papers evitan esta fase
    
- Otros introducen:
    
    - regularización
        
    - floors controlados
        
    - limitadores especiales
        

Llegar al régimen no lineal y que el código explote **significa que estás cerca del objetivo**, no lejos.

---

# SIGUIENTE PASO

Cuando quieras, pásame:

1. La rutina de **conserved → primitive**
    
2. Cómo calculas el `dt`
    
3. El valor y forma de $\eta$
    
4. El mensaje exacto que imprime el código cuando se frena
    

Con eso puedo decirte **exactamente**:

- qué lo está rompiendo
    
- cómo arreglarlo sin destruir la física
    
- qué es aceptable desde el punto de vista publicable
    

Esto ya es _debug serio de RMHD resistivo_.