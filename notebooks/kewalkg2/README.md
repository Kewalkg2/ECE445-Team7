# Kewal's ECE 445 Lab Notebook

Project: Adaptive Light-Filtering Glasses
Team: 7
Author: Kewal Ghosalkar
Semester: Fall 2026

---

## August 27
### Objective

Brainstorm project ideas and submit initial Web Board proposals.

### Record

Jahnavi and I brainstormed at my apartment. I initially suggested a compass, and she suggested a smart dining system. I posted the dining system proposal, which included three load-cell zones, a water-level sensor, IMUs in utensils, and a wireless charging mat. We recognized that integrating all these components could be ambitious. During our discussion about color blindness and photosensitive epilepsy, we arrived at adaptive glasses that could detect flicker and change optical attenuation. Jahnavi posted that proposal. I was interested in the physical implementation because I had previously made 3D-printed glasses.

![Image description](images/janviPost.png)
![Image description](images/kewalPost.png)

*Figure 1. Original Web Board posts or brainstorming sketches.*

**References:**

- [Adaptive glasses Web Board post](https://courses.grainger.illinois.edu/ece445/pace/view-topic.asp?id=79841)

---

## September 3–19
### Objective

Obtain early project approval and develop the project proposal.

### Record

We obtained early approval on September 3. After discovering the EpilepSee paper, we researched TN LCD shutters as an alternative to PDLC. At Grainger Library I developed the four subsystem descriptions and high-level block diagram: power, sensing, processing, and optical attenuation. We proposed three photodiodes for ambient, directional, and transmitted-light measurements. The initial power concept used a single-cell LiPo, 3.3 V LDO, 5 V boost converter and charger. The proposal used the STM32L432KC and a DAC60502. For the BPW34, we estimated 0.7–70 µA over 10–1000 lux. Using the ideal TIA voltage span, the maximum feedback resistance was 3.3 V / 70 µA = 47.14 kΩ. A 47 kΩ resistor gives approximately 0.0329–3.29 V in the idealized calculation. We checked this using Falstad. These were proposal-stage estimates, not measured hardware results.

![Image description](images/hd1.png)
![Image description](images/hd2.png)
![Image description](images/hd3.png)
![Image description](images/hd4.png)
*Figure 2. top, front, side and power pack views.*

![Image description](images/HBL.png)

*Figure 3. High-level system block diagram.*

![Image description](images/TIA1.png)
![Image description](images/TIA2.png)

*Figure 4. Falstad minimum and maximum brightness simulations.*

**References:**

- [EpilepSee paper](https://doi.org/10.1109/EMBC53108.2024.10781586)
- [BPW34 datasheet](https://www.vishay.com/docs/81521/bpw34.pdf)
- [DAC60502 datasheet](https://www.ti.com/lit/ds/symlink/dac60502.pdf)

---

## September 25–30
### Objective

Complete the team contract, PCB schematic, layout and review.

### Record

Jahnavi prepared the team contract on September 25. I researched components and datasheets and guided her through schematic implementation at ECEB over the weekend of September 26–27. I then worked on the PCB layout, silkscreen and final preparation for the Round 1 order. We researched commercially available LCD shutters and asked Lukas about custom manufacturing; his feedback encouraged us to use an available part first. We selected Adafruit 3627. Jahnavi attended the September 29 PCB review and relayed feedback about MCU decoupling placement. During our Tuesday meeting, another TA discussed thermal noise and suggested adding a low-pass filter. I particularly enjoyed this discussion because it connected the analog circuit design to signal quality.

![Image description](images/V1sch.png)
*Figure 5. PCB schematic.*

![Image description](images/V1lay.png)

*Figure 6. PCB layout and silkscreen.*

![Image description](images/LVE.png)

*Figure 7. Email exchange with Lukas.*

**References:**

- [Selected Adafruit light valve](https://www.adafruit.com/product/3627)
- [DisplayMan shutters](https://displayman.com/transparent-lcd-light-shutters/)

---

## October 2–9
### Objective

Complete the design document, design review and parts ordering.

### Record

I worked primarily on subsystem design for the design document. The revised power architecture used an external 5 V power bank and TLV73333 LDO. We documented a 10 kΩ TIA feedback resistor and 0.1 nF capacitor, and proposed a second-order analog filter using 16 kΩ resistors and 10 nF capacitors. Its nominal characteristic frequency was 1/(2πRC) ≈ 995 Hz; the estimated tolerance range was 938–1058 Hz. The approximate asymptotic attenuation at 10 kHz was 40 dB. Although the analog low-pass filter was designed and analyzed, it was not implemented on the final PCB. Instead, digital filtering and ADC oversampling were used for signal conditioning. At the October 6 design review, the professor raised concerns about ADC oversampling and the TIA. Jahnavi prepared the parts sheet and I ordered components October 8.

![Image description](images/LPF1.png)
![Image description](images/LPF2.png)
![Image description](images/LPF3.png)
![Image description](images/LPF4.png)

*Figure 8. Analog filter calculations or simulation.*

![Image description](images/PL.png)

*Figure 9. October 6 parts spreadsheet.*

**References:**

- [STM32L412 datasheet](https://www.st.com/resource/en/datasheet/stm32l412cb.pdf)
- [TLV9064 datasheet](https://www.ti.com/lit/ds/symlink/tlv9064.pdf)
- [TN shutter drive application note](https://cdn.hackaday.io/files/9676413977984/Driving%20TN%20Shutters%20(Rev%203).pdf)

---

## October 12
### Objective

Demonstrate breadboard sensing and frequency detection.

### Record

Before our October 12 demonstration, I checked an old spare photodiode to establish whether it still worked. We built an LM358 transimpedance amplifier and low-pass filter and performed a frequency-response analysis. We used a function generator to modulate an LED and tested the sensor and STM32 FFT together. The dashboard displayed the five strongest bins and the dominant frequency within the configured 3–60 Hz range. We observed its response to changing the LED frequency. This demonstrated the sensing concept before custom PCB integration; the breadboard filter was separate from the final PCB implementation.

![Image description](images/BD6.jpg)

*Figure 10. Breadboard demonstration setup.*

![Image description](images/BD2.jpg)

*Figure 11. LM358 TIA and LPF circuit.*

![Image description](images/BD1.jpg)
*Figure 12. Frequency response analysis graph.*

![Image description](images/BD5.jpg)
![Image description](images/BD7.jpg)
![Image description](images/BD8.jpg)

*Figure 13. FFT dashboard and function generator setup.*

---

## October 20–29
### Objective

Assemble the PCB and debug individual subsystems and the first end-to-end test.

### Record

We collected the PCB October 20 and finished soldering October 21. We verified basic MCU operation with an LED test and identified a BOOT pin issue. On October 22 I individually characterized the LCD valves using an LCR meter, measuring 29.8 nF, and later we tested them with a function generator. On October 26 I added external I²C pull-ups after the bus failed to detect the DACs. With 4.7 kΩ pull-ups to 3.3 V, communication succeeded. We tested differential square-wave excitation and observed variable optical attenuation. On October 27 I worked on four chassis CAD concepts. On October 28 one light valve broke while I was fitting it into the frame, highlighting the need for a less stressful mounting arrangement. On October 29 we performed the first complete optical-input-to-LCD test, identified a differential timing problem and measured 108 ms from first flash to actuation in that setup. The result was an initial test, not a complete response-time verification.

![Image description](images/S1.jpg)
![Image description](images/S2.jpg)

*Figure 14. PCB soldering photographs.*

![Image description](images/LCR1.jpg)
![Image description](images/LCR2.jpg)
![Image description](images/LCR3.jpg)

*Figure 15. LCD capacitance measurement of 29.8 nF*

![Image description](images/DAC2.jpg)
![Image description](images/DAC1.jpg)

*Figure 16. OCTOBER 26 DAC TEST PHOTO.*

![Image description](images/DIFF.jpg)

*Figure 17. Differential square-wave scope screenshots.*

![Image description](images/C1.jpg)
![Image description](images/C2.jpg)
![Image description](images/C3.jpg)
![Image description](images/C5.jpg)

*Figure 18. Four chassis CAD designs.*

![Image description](images/RT.jpg)

*Figure 19. 108 ms response measurement.*

---

## November 2–15
### Objective

Demonstrate the working prototype and integrate the feedback sensor and enclosure.

### Record

After the initial chassis experiments, Jahnavi suggested a layered design on November 1. We demonstrated the first working glasses on November 2 from 1:15 to 1:20 PM, although the headband was not yet installed. I completed my individual progress report November 4 and team contract assessment November 13. On November 15 I installed the feedback photodiode and integrated the first PCB enclosure. We soldered the external connections. This was an important mechanical and electrical integration step because the feedback channel could now measure transmitted light behind the valve.

![Image description](images/C6.png)
![Image description](images/C7.jpg)

*Figure 20. Layered chassis.*

![Image description](images/PD1.jpeg)

*Figure 21. November 15 feedback photodiode installation.*

![Image description](images/PD.jpg)
![Image description](images/PBox.jpg)
![Image description](images/PBox2.jpg)

*Figure 22. First PCB enclosure and soldered connections.*

---

## November 17–20
### Objective

Complete wearable assembly and demonstrate the integrated hardware.

### Record

On November 17 Jahnavi sewed the headband and we attached it to the PCB enclosure. We integrated the glasses, sensors, wiring and rear electronics into a wearable prototype. At the November 20 mock demonstration we showed the fully integrated hardware with basic firmware providing proportional darkening in response to the optical input. The next step was to characterize the integrated system under repeatable conditions rather than rely solely on a working demonstration.

![Image description](images/CA.jpeg)

*Figure 23. November 17 headband and enclosure assembly.*

---

## November 29–December 2
### Objective

Collect verification data, prepare the mock presentation and complete the final demonstration.

### Record

On November 29 we started verification with distance measurements. The LED setup did not provide useful detection beyond about 60 cm under our test conditions, so we changed to a monitor. We collected further data at my apartment, including real-time attenuation and confusion matrices for the original and optimized detection thresholds. We prepared the mock presentation overnight and delivered it November 30. The communications TA praised our block diagram, graph explanations and transitions, and suggested improvements to visuals and delivery. We collected additional requirements and verification data December 1. On December 2 we updated the dashboard for visibility, prepared printed handouts and demonstrated the integrated system.
![Image description](images/RTFA.png)

*Figure 24. 	Real-time flicker attenuation measurements.*

![Image description](images/CM1.png)

*Figure 25. Confusion matrix before threshold optimization.*

![Image description](images/CM2.png)

*Figure 26. OPTIMIZED THRESHOLDS CONFUSION MATRIX.*

![Image description](images/DT1.jpg)
![Image description](images/DT2.jpg)
![Image description](images/DT3.png)

*Figure 27. Distance test data and setup.*

---

## December 7–10
### Objective

Complete the final presentation, report, peer review and lab checkout.

### Record

We revised the final presentation based on feedback and rehearsed December 6 and 7. We presented on December 7, attended the secure-box peer review December 8 and divided the final report work equally December 9. On December 10 we returned the ST-LINK programmer during lab checkout and attended the awards ceremony. This project gave me experience in component selection, PCB layout, analog characterization, mechanical design and integrated hardware debugging. The broken valve, I²C pull-up issue and limitations of the original optical test setup were useful reminders to account for mechanical tolerances, electrical interfaces and test conditions. The final device is a proof of concept rather than a medically validated product.

---
