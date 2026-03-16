
---

# Protocolo imprimible (checklist) — Medición y optimización de alcance del **teléfono de latas**

**Objetivo:** medir y comparar la **amplitud** y **espectro** antes y después de la transmisión para estudiar atenuación y máxima distancia inteligible.

---

## Equipo y materiales (marcar ✔ al llevar)

-  2 latas/vasos idénticos (metal/plástico/cartón) — anotar tipo.
    
-  Hilos (3 tipos sugeridos: nylon/monofilamento, algodón, alambre fino). Anotar diámetro.
    
-  Dinamómetro o tensiómetro (o pesos para tensado por masa).
    
-  2 micrófonos (lavaliere o medición) + interfaz de audio (WAV, 48 kHz, 16+ bits).
    
-  Altavoz pequeño o archivo de prueba (chirp, ruido blanco, lista de palabras).
    
-  Ordenador con Python (numpy/scipy) o grabadora que guarde WAV.
    
-  Cinta métrica, soportes, arandelas/pastillas para anclaje.
    
-  Bloc de notas/CSV para registrar parámetros y condiciones ambientales.
    
-  Cronómetro, marcador, cámara (opcional).
    

---

## Parámetros por defecto recomendados (usar salvo indicación)

- Frecuencia de muestreo: **48 kHz**, 16 bits.
    
- Señales de prueba: **chirp log (50–8000 Hz, 10 s)**; **ruido blanco (10 s)**; **grabación de voz / lista de palabras** (30 s).
    
- FFT: ventana Hanning, **N = 8192**, solapamiento 50%.
    
- Bandas de interés: **300–3400 Hz** (voz telefónica).
    

---

## Plantilla de nomenclatura de archivos

`YYYYMMDD_L{L}m_M{material}_T{tension}_rep{n}_{tipo}.wav`  
Ej.: `20250928_L20m_Mnylon_Talta_rep1_chirp.wav`

---

## Checklist de montaje (por cada toma)

1. Preparación del tramo
    
    -  Medir y registrar longitud del hilo $L$ (m).
        
    -  Seleccionar material y diámetro; anotar.
        
    -  Colocar anclajes con arandela o nudo rígido; documentar tipo de anclaje.
        
2. Tensado
    
    -  Ajustar tensión al nivel deseado (baja / media / alta). Registrar lectura del dinamómetro o la masa usada.
        
    -  Verificar hilo estirado sin curvas ni rozamiento en puntos intermedios.
        
3. Posición de micrófonos
    
    -  Micrófono de entrada: fijar **2 cm** del fondo interior de la lata emisora (misma posición en todas las tomas).
        
    -  Micrófono de salida: fijar **1–2 cm** de la apertura de la lata receptora (misma posición en todas las tomas).
        
    -  Registrar orientación y altura.
        
4. Condiciones ambientales
    
    -  Anotar temperatura (°C) y humedad (%), si es posible.
        
    -  Registrar presencia de ruido ambiente (puntuación 0–5).
        

---

## Procedimiento de grabación (por cada repetición)

1. Sincronización
    
    -  Generar y grabar un **click** corto (0.1 s) al inicio para facilitar alineado temporal.
        
2. Grabar señales (orden recomendado)
    
    -  Chirp log 50–8000 Hz (10 s) — archivo `..._chirp.wav`
        
    -  Ruido blanco 10 s — `..._noise.wav`
        
    -  Lista de palabras / frase hablada (30 s) — `..._speech.wav`
        
    -  Repetir cada grabación $N=3$ repeticiones por combinación experimental.
        
3. Guardado
    
    -  Guardar en WAV sin compresión y nombrar según plantilla.
        
    -  Anotar en el CSV: fecha, hora, $L$, material, tensión (N o masa), tipo de lata, anclaje, rep, observaciones.
        

---

## Procesamiento mínimo posterior (pipeline rápido)

-  Alinear entrada/salida por click o cross-correlation.
    
-  Calcular $RMS_{in}$ y $RMS_{out}$ →  
    $$AR = \frac{RMS_{out}}{RMS_{in}} \quad \Rightarrow \quad AR_{dB} = 20\log_{10}(AR)$$
    
-  Calcular FFT (misma $N$ y ventana) → obtener $|FFT_{in}(f)|$, $|FFT_{out}(f)|$.
    
-  Calcular  
    $$G(f) = 20 \log_{10}!\left(\frac{|FFT_{out}(f)|}{|FFT_{in}(f)|}\right)$$
    
-  Calcular $\alpha(f)$ por:  
    $$\alpha(f) = -\frac{1}{L}\ln!\left(\frac{|FFT_{out}(f)|}{|FFT_{in}(f)|}\right)$$
    
-  Estimar $SNR_{out}$ (usar segmentos sin señal para ruido).
    
-  Calcular coherencia (magnitude-squared coherence) entre señales.
    

---

## Criterios para “distancia máxima usable”

- Definir inteligibilidad mínima: ej. **$\geq 80%$ palabras entendidas** o **$SNR_{out} \geq 10$ dB** y **$G_{tot} \geq -30$ dB**.
    
- Registrar la mayor $L$ que cumple el criterio para cada combinación material–tensión–anclaje.
    

---

## Control de calidad y problemas frecuentes

-  Micrófonos mal colocados → usar plantilla de montaje.
    
-  Tensión variable → usar contrapeso o dinamómetro.
    
-  Rozamientos intermedios → usar poleas o anclajes lisos.
    
-  Ruido de fondo alto → medir ruido y restarlo / realizar en horario más silencioso.
    

---

## Informe rápido (al final de la sesión)

-  Generar tabla resumen (CSV) con columnas: Fecha, $L$, material, tensión, lata, anclaje, rep, $RMS_{in}$, $RMS_{out}$, $G_{tot}$(dB), $SNR_{out}$(dB), $\Delta t$(ms), inteligibilidad(%).
    
-  Graficar $G(f)$ y $G_{tot}$ vs $L$ para bandas 300–3400 Hz.
    
-  Anotar recomendaciones prácticas probadas (p.ej. material que mejor resultó, tensión óptima).
    

---

## Seguridad y buenas prácticas

-  Evitar tensión excesiva que pueda romper hilo y lastimar.
    
-  Usar guantes si manipulas alambres metálicos.
    
-  Proteger o marcar el área si extiendes hilos largos (riesgo de tropiezo).
    

---

¿Quieres que también te lo deje en **formato LaTeX completo (documento compilable con `article` o `report`)**, o lo mantengo así en Markdown con ecuaciones LaTeX embebidas?