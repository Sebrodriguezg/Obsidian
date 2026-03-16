
---

### **IPT Presentation: Tin Can Telephone**

Time: 10 Minutes

Speaker: One or two presenters.

---

#### **Introduction (0:00 - 1:30)**

[Slide 1: Title Slide]

"Good morning, everyone. We are students from Universidad Distrital in Colombia. Today, we are going to present our solution to the 'Tin Can Telephone' problem. Our goal was to build a string telephone, analyze its properties, and maximize the transmission distance."

[Slide 2: Introduction]

"The idea is simple: two cans connected by a string. But from a physics perspective, it’s a complex system of wave propagation and energy loss."

[Slide 3: Problem & Objectives] (PASAR DIAPOSITIVA)

"The challenge was: can we speak over a long distance without electronics? We focused on three objectives:

1. Finding the best parameters for wave transmission.
    
2. Creating a code to analyze spectrograms.
    
3. Maximizing the distance . "
    

---

#### **Methodology & Theory (1:30 - 3:30)**

[Slide 4 & 5: Methodology & Workflow] (PASAR DIAPOSITIVA)

"Our workflow followed a scientific approach. First, we built an experimental setup. Then, we reviewed the theory of mechanical waves and created an experiment matrix to test different variables, like tension and material type."

[Slide 6: Theoretical Framework] (PASAR DIAPOSITIVA)

"Wait, how does it work? When we speak into the can, the air pressure makes the bottom of the can vibrate. This vibration travels as a longitudinal wave through the string. To minimize energy loss, we need a string that balances mass, elasticity, and tension."

---

#### **Experimental Setup (3:30 - 5:30)**

[Slide 7 to 12: Experimental Setup Photos] (PASAR DIAPOSITIVA)

"Here you can see our setup. We used different types of strings: cotton, nylon, and others. We also used a controlled environment to measure the input and output signals. We wanted to see how much of the original sound actually reaches the other side."

[Slide 13: Analysis Tools] (PASAR DIAPOSITIVA)

"To be precise, we didn't just 'listen'. We used software to analyze the spectrograms. This allowed us to calculate the signal-to-noise ratio (SNR) and the bandwidth of our device. This is crucial because it tells us about the quality of the voice transmission."

---

#### **Results & Data Analysis (5:30 - 8:00)**

[Slide 16 to 20: Data & Graphs] (PASAR DIAPOSITIVA)

"Let’s look at the data. In these graphs, you can see the frequency response. You will notice that some strings lose high frequencies very quickly.

We found that String 1 was our best performer. It wasn't the stiffest or the lightest, but it had the best balance. This balance allowed it to maintain 'spectral fidelity'—meaning the voice still sounded like a voice at the end of the line."

[Slide 21: Transmission Loss] (PASAR DIAPOSITIVA)

"As you can see in this Bode plot, there is a transmission loss of about 20 to 30 decibels. This is expected in a mechanical system, but we managed to keep the signal clear enough to be distinguishable."

[Slide 22: Preliminary Results] (PASAR DIAPOSITIVA)

"Our code validated that tension is key. However, more tension isn't always better. There is an 'optimal tension'. If the string is too loose, the wave dies. If it's too tight, the material starts to deform and changes its properties."

---

#### **The Long Distance Test & Conclusion (8:00 - 10:00)**

[Slide 23: Final Test] (PASAR DIAPOSITIVA)

"Now, the final challenge: Distance. We started with a 50-meter test using nylon. It worked perfectly. So, we pushed the limits."

[Slide 24: Final Results] (PASAR DIAPOSITIVA)

"Using our best-performing string, we reached a distance of 113 meters. At this point, the signal was weak but still understandable. We found that at this extreme distance, the tension was so high that our springs began to deform. This confirms that every configuration has a physical limit."

[Slide 25 & 26: Conclusion & References] (PASAR DIAPOSITIVA)

"In conclusion:

1. We successfully built a non-electronic telephone.
    
2. We reached 113 meters by optimizing string tension and material.
    
3. Our software proved that String 1 balanced mass and elasticity perfectly for voice frequencies.
    

Thank you very much for your attention. We are now open for your questions."

---
Aquí tienes la lista de las 20 preguntas más difíciles y técnicas (estilo jurado de IPT) basadas en tu investigación sobre el "Tin Can Telephone":

1. ¿Cuál es el modo de propagación predominante en la cuerda (longitudinal o transversal) y qué evidencia experimental tienen para sostener esto?
    
2. ¿Cómo afecta el módulo de Young del material de la cuerda a la dispersión de la señal y a la velocidad de fase a largas distancias?
    
3. ¿Cómo cuantificaron el acoplamiento de impedancia acústica entre el aire, la base de la lata (membrana) y la cuerda?
    
4. ¿Cuál es la causa física exacta de la pérdida de 20-30 dB observada y cómo varía esta atenuación en función de la frecuencia (perfil de absorción)?
    
5. ¿Qué criterio matemático utilizaron para definir el umbral del Signal-to-Noise Ratio (SNR) mínimo para garantizar la inteligibilidad de la voz?
    
6. ¿Por qué utilizaron una ventana específica (como Hann o Hamming) para su FFT y cómo afectó esto a la fuga espectral (spectral leakage) en sus gráficas?
    
7. ¿Existe dispersión de frecuencia en su sistema? Es decir, ¿viajan las altas frecuencias más rápido que las bajas debido a la rigidez a la flexión de la cuerda?
    
8. ¿Cómo definen físicamente la "tensión óptima" y por qué el rendimiento decae al superarla, incluso antes de que el material falle mecánicamente?
    
9. ¿Cómo separaron analíticamente el ruido transmitido por la cuerda del ruido ambiental captado directamente por el receptor en la prueba de 113 metros?
    
10. ¿Cómo afecta la catenaria (la curva física de la cuerda por gravedad) a la tensión efectiva y a la propagación de la onda en distancias superiores a 100 metros?
    
11. En el modelo de "Llamada Grupal", ¿cómo calcularon los coeficientes de reflexión y transmisión de energía en el nodo central?
    
12. ¿Cómo afecta una asimetría en los ángulos de la conexión en "Y" a la estabilidad del nodo y a la pérdida de amplitud por desajuste de vectores de fuerza?
    
13. ¿Cómo caracterizaron las frecuencias de resonancia propias de la lata (modos propios) para asegurarse de que no estaban sesgando los resultados de la cuerda?
    
14. ¿Cuál es la función mecánica exacta de los resortes en los extremos y cómo afectan estos al filtrado de bajas frecuencias (corte de frecuencia)?
    
15. ¿Por qué un material con menor densidad lineal es superior a uno de mayor rigidez, como el acero, para la transferencia de energía de la voz humana?
    
16. ¿Cómo validaron mediante el tiempo de vuelo (Time of Flight) que la señal a 113m viajó por la cuerda y no por el aire?
    
17. ¿El sistema presenta un comportamiento no lineal cuando se aumenta la amplitud de la entrada (volumen de la voz)?
    
18. ¿Cómo influye la relación entre el diámetro de la lata y la longitud de onda de la voz en la eficiencia de la transducción acústica?
    
19. ¿Consideraron el efecto del amortiguamiento interno (internal damping) de los polímeros de la cuerda como una función de las condiciones climáticas (humedad y temperatura)?
    
20. ¿Qué modificaciones estructurales requiere su modelo matemático para predecir el comportamiento del sistema si la distancia se duplicara a 200 metros?