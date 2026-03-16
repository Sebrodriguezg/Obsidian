# Plan experimental para teléfono de latas (tincan telephone)

## 1. Objetivo experimental
Maximizar la distancia efectiva a la que se puede entender claramente la voz transmitida por un teléfono de latas, y caracterizar cómo cada variable controlable afecta la **amplitud** y el **espectro de frecuencias** transmitidos.

---

## 2. Variables (definiciones y tipo)

**Variables independientes (a variar):**
- Longitud del hilo $L$ (m). Ej.: 1, 5, 10, 20, 40, 80 m.
- Tensión del hilo $T$ (N).
- Material del hilo (algodón, nylon, hilo de pesca, alambre de acero).
- Diámetro del hilo $d$.
- Tipo de lata/vaso (metal, plástico, cartón).
- Diámetro y profundidad de la lata.
- Anclaje en la lata (nudo flojo, nudo apretado, arandela rígida).
- Rozamiento en puntos intermedios.
- Temperatura y humedad.
- Acoplamiento boca–lata (distancia entre boca y fondo).

**Variables dependientes (a medir):**
- Amplitud de la señal (RMS, pico) **antes** y **después**.
- Espectro (FFT) de entrada y salida: $A_{in}(f)$, $A_{out}(f)$.
- Relación de transmisión por frecuencia:

$$
G(f)=20\log_{10}\frac{A_{out}(f)}{A_{in}(f)}
$$

- Relación de amplitud global:

$$
AR = \frac{\mathrm{RMS}_{out}}{\mathrm{RMS}_{in}}
$$

- Retardo temporal $\Delta t$.
- SNR en salida.
- Distancia máxima con inteligibilidad ≥ criterio.

**Controles / constantes:**
- Fuente sonora (altavoz o hablante calibrado).
- Posición de micrófonos fija.
- Frecuencia de muestreo.
- Repeticiones.

---

## 3. Criterio cuantitativo de evaluación

1. **Relación global de amplitud (AR):**

$$
AR = \frac{\text{RMS}_{out}}{\text{RMS}_{in}}
$$

En dB:

$$
G_{tot} = 20\log_{10}(AR)
$$

2. **Respuesta en frecuencia (G(f)):**

$$
G(f)=20\log_{10}\left(\frac{A_{out}(f)}{A_{in}(f)}\right)
$$

3. **Inteligibilidad (criterio práctico):**
- Usar **STOI** o similar.  
- Alternativa: $SNR_{out} \geq 10$ dB y $G_{tot} \geq -30$ dB.  
- Empírico: ≥ 80 % de palabras entendidas.

4. **Atenuación por metro:**

$$
A_{out}(f) = A_{in}(f) \cdot e^{-\alpha(f) L}
$$

$$
\alpha(f)= -\frac{1}{L}\ln\frac{A_{out}(f)}{A_{in}(f)}
$$

---

## 4. Equipo necesario y parámetros de adquisición

- 2 micrófonos pequeños (entrada y salida).
- Interfaz de audio o grabadora (≥ 44.1 kHz, 16 bits).
- Fuente sonora calibrada (chirp, ruido blanco, frases).
- Generador de señales (Audacity, Python, MATLAB).
- Dinamómetro para medir tensión.
- Cinta métrica y soportes.
- Software para FFT (Python, scipy).
- Opcional: registrador de temperatura/humedad.

**FFT recomendada:**
- $f_s = 48$ kHz  
- Ventana Hanning, tamaño 4096–8192, solapamiento 50 %  
- Banda de voz: 300–3400 Hz  

---

## 5. Diseño experimental (matriz básica)

**Ejemplo de factores:**
- $L$: 1, 5, 10, 20, 40 m  
- Material: algodón, nylon, acero  
- Tensión: baja, media, alta  

**Combinaciones:** 5 × 3 × 3 = 45 (×3 repeticiones = 135 tomas)

---

## 6. Procedimiento experimental

1. Montar latas e hilo para la combinación deseada.  
2. Registrar: $L$, material, tensión, condiciones ambientales.  
3. Colocar micrófonos (entrada a 2 cm de la lata transmisora, salida en receptora).  
4. Grabar señales:  
   - Chirp 50–8000 Hz  
   - Ruido blanco (10 s)  
   - Señal de voz (lista de palabras o frase estándar)  
5. Guardar grabaciones en WAV.  
6. Repetir 3 veces por combinación.  
7. Medir retardo con un pulso corto (click).  

---

## 7. Procesamiento de señales

**A) Preprocesado**
- Alinear señales (cross-correlation).  
- Eliminar DC.  

**B) Amplitud**
- Calcular RMS_in y RMS_out.  
- Calcular AR y $G_{tot}$.  

**C) Espectro**
- FFT en ambas señales.  
- Calcular $G(f)$.  

**D) Atenuación**
- Calcular $\alpha(f)$ vs L.  

**E) SNR y coherencia**
- Estimar ruido de fondo y coherencia espectral.  

**F) Retardo**
- $\Delta t = L / v$.  
- Comparar con $v = \sqrt{T/\mu}$.  

---

## 8. Visualizaciones

- $G(f)$ vs frecuencia para distintas $L$.  
- Mapa de calor $G(f)$ vs $L$.  
- Curva $G_{tot}$ vs $L$.  
- $\alpha(f)$ vs frecuencia.  
- $SNR_{out}$ vs $L$.  
- Boxplots por material/tensión.  

---

## 9. Modelos y ajustes

- Atenuación lineal en dB:

$$
G_{tot}(L) \approx G_0 - \beta L
$$

- Atenuación exponencial:

$$
A_{out} = A_{in} e^{-\alpha L}
$$

- Velocidad en el hilo:

$$
v=\sqrt{\frac{T}{\mu}}
$$

---

## 10. Rondas de optimización

1. Aumentar tensión (sin deformación plástica).  
2. Usar hilo de baja densidad lineal y alta rigidez.  
3. Reducir rozamiento intermedio.  
4. Anclaje rígido al fondo de la lata.  
5. Latas con diámetro/fondo adecuados.  
6. Minimizar curvas del hilo.  
7. Evitar materiales amortiguantes.  
8. Usar tensado con poleas para longitudes largas.  

---

## 11. Plan reducido (ronda inicial)

- Latas metálicas iguales.  
- Materiales: nylon, algodón, acero.  
- Longitudes: 5 m, 20 m, 40 m.  
- Tensiones: baja, alta.  

**Total:** 3 × 3 × 2 = 18 combinaciones × 3 repeticiones = 54 mediciones.  

---

## 12. Problemas y mitigación

- Inconsistencia de micrófonos → usar plantillas.  
- Ruido ambiente → medir en interior y grabar ruido de fondo.  
- Variación de tensión → usar peso estándar.  
- Desalineación temporal → usar pulso de sincronización.  
- Nudos flojos → usar arandelas rígidas.  

---

## 13. Hipótesis esperada

- Atenuación aumenta con $L$.  
- Frecuencias altas atenuadas más (filtro paso-bajo).  
- Materiales de baja $\mu$ y alta tensión transmiten mejor.  
- Anclajes rígidos mejoran transmisión.  
- Distancias grandes posibles con hilo adecuado (monofilamento, acero fino).  

---

## 14. Informe final

- Tabla por combinación: $L$, material, tensión, $G_{tot}$, $SNR_{out}$, $\Delta t$, inteligibilidad.  
- Gráficas: $G(f)$, $G_{tot}$ vs $L$, $\alpha(f)$ vs f, SNR vs L.  
- Recomendaciones prácticas.  
- Código Python para procesar WAV y calcular RMS, FFT, $G(f)$, $\alpha(f)$.  

---

## 15. Extensiones posibles

- (A) Protocolo imprimible (checklist).  
- (B) Script en Python para procesar WAV.  
- (C) Matriz en CSV/Excel para registrar mediciones.  
