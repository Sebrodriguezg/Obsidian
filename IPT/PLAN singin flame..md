Perfecto, esto **sí encaja exactamente** con el formato de las _battles_ del **IPT (International Physicists’ Tournament)**: problema abierto, demostración física, estimaciones de orden de magnitud y límites experimentales. No necesito buscar la web para estructurarlo: el formato es estándar y lo que piden es **comprensión física + evidencia experimental mínima + discusión crítica**.

Voy directo a lo que necesitas:  
un **plan de 14 horas ultra–optimizado**, realista, para **cubrir TODAS las pruebas clave** del problema _Singing Flame_ en **un solo día**.

---

# OBJETIVO DEL DÍA

Salir con:

1. ✔ Demostración funcional (o al menos video/medición reproducible).
    
2. ✔ Estimaciones teóricas claras (intensidad, frecuencia, límites).
    
3. ✔ Argumento sólido sobre si la llama puede “grabar” sonido.
    
4. ✔ Material suficiente para defender y atacar en batalla IPT.
    

---

# ESTRUCTURA FÍSICA DEL PROBLEMA (para tenerla clara)

**Mecanismo clave:**  
Corriente AC → modulación de ionización / temperatura → oscilaciones de presión → sonido  
(termoacústica + electrohidrodinámica)

No es plasma fuerte: es **plasma débil / gas ionizado caliente**.

---

# PLAN DE TRABAJO (6:00 – 20:00)

## 🕕 6:00 – 7:00 | Arranque teórico rápido (1 h)

**Objetivo:** marco conceptual mínimo.

Checklist:

- Identificar mecanismos:
    
    - Ionización térmica
        
    - Variación de densidad → presión
        
    - Acoplamiento con el aire
        
- Escribir 3 ecuaciones clave (aunque sean heurísticas):
    
    - Continuidad acústica
        
    - Potencia acústica ~ modulación térmica
        
    - Escala de frecuencia
        

📌 Resultado:

- Diagrama causa–efecto (esto es oro en IPT).
    
- Hipótesis clara: _la llama es un transductor no lineal_.
    

---

## 🕖 7:00 – 9:00 | Diseño experimental EXPRESS (2 h)

### Setup mínimo viable:

- Fuente de llama:
    
    - Mechero Bunsen / alcohol / butano
        
- Electrodos:
    
    - Dos agujas metálicas
        
- Excitación:
    
    - Generador de señal + amplificador **o**
        
    - Transformador + dimmer (AC 50–500 Hz)
        
- Medición:
    
    - Micrófono del celular
        
    - App de espectro (Spectroid / Phyphox)
        

📌 Resultado:

- Esquema del montaje
    
- Lista de riesgos (seguridad = puntos IPT)
    

---

## 🕘 9:00 – 11:00 | Prueba 1: “La llama canta” (2 h)

**Objetivo:** demostrar emisión sonora.

Procedimiento:

1. Encender llama estable
    
2. Aplicar AC de baja frecuencia (50–300 Hz)
    
3. Grabar sonido
    
4. Ver FFT → pico en frecuencia aplicada
    

Mediciones mínimas:

- Frecuencia vs frecuencia aplicada
    
- Intensidad sonora relativa
    

📌 Resultado:

- Video corto (evidencia directa)
    
- Gráfica FFT (aunque sea del celular)
    

---

## 🕚 11:00 – 12:30 | Límites de frecuencia e intensidad (1.5 h)

### Frecuencia:

- Subir f gradualmente:
    
    - ¿Cuándo deja de escucharse?
        
    - ¿Cuándo se desacopla la llama?
        

Orden de magnitud:

- Tiempo térmico de la llama  
    [  
    \tau \sim \frac{L^2}{\kappa}  
    \Rightarrow f_{\max} \sim \frac{1}{\tau}  
    ]
    

### Intensidad:

- Subir voltaje
    
- Observar:
    
    - Saturación
        
    - Inestabilidad
        
    - Extinción de la llama
        

📌 Resultado:

- Tabla: f aplicada vs sonido detectado
    
- Argumento físico del límite superior
    

---

## 🕧 12:30 – 13:30 | Almuerzo + discusión estratégica (1 h)

Mientras comen:

- ¿Qué nos atacarían en batalla?
    
    - “No es acústica pura”
        
    - “Es efecto térmico trivial”
        
- Preparar respuestas:
    
    - Comparar con altavoz
        
    - Diferencias de eficiencia
        

---

## 🕜 13:30 – 15:30 | Prueba 2: ¿La llama puede grabar sonido? (2 h)

**Objetivo:** demostrar límite inverso.

Procedimiento:

1. Fuente sonora externa (parlante)
    
2. Llama entre electrodos
    
3. Medir:
    
    - Corriente
        
    - Voltaje
        
4. FFT de la señal eléctrica
    

Resultado típico:

- Señal **débil, ruidosa**
    
- Banda limitada
    

📌 Resultado:

- Conclusión clara: _sí, pero muy mal_ → excelente para discusión IPT.
    

---

## 🕞 15:30 – 17:00 | Modelado rápido (1.5 h)

No PDEs completas. IPT quiere **escala**.

Hacer:

- Modelo de oscilador forzado:  
    [  
    \Delta T(t) \Rightarrow \Delta \rho(t) \Rightarrow p(t)  
    ]
    
- Estimar eficiencia acústica:  
    [  
    \eta \ll 1  
    ]
    

📌 Resultado:

- 2–3 ecuaciones defendibles
    
- Justificación física clara
    

---

## 🕔 17:00 – 18:30 | Preparación para batalla (1.5 h)

### Slides mentales (o reales):

1. Fenómeno
    
2. Setup
    
3. Resultados
    
4. Límites
    
5. Grabación inversa
    
6. Crítica y mejoras
    

Preparar:

- 3 ataques a otros equipos
    
- 3 debilidades propias reconocidas
    

---

## 🕕 18:30 – 20:00 | Simulación de batalla (1.5 h)

Roles:

- Reporter
    
- Opponent
    
- Reviewer
    

Ensayar:

- Preguntas agresivas
    
- Respuestas cortas
    
- Defender supuestos
    

📌 Resultado:

- Equipo sincronizado
    
- Historia clara y coherente
    

---

# LO QUE MÁS VALORA EL IPT (y ustedes cubrirían)

✔ Experimento real  
✔ Escalas físicas  
✔ Límites claros  
✔ Autocrítica  
✔ Capacidad de discusión

No perfección: **comprensión profunda**.

---

Si quieres, en el siguiente mensaje puedo:

- Prepararte **el guion exacto del Reporter (7 min)**
    
- O una **lista de ataques tipo IPT** contra otros equipos
    
- O ayudarte a **simplificar el setup** si no tienen generador de señal
    

Dime qué necesitas primero.