# Jahnavi's ECE 445 Lab Notebook

**Project:** Adaptive Light-Filtering Glasses  
**Team:** 7  
**Author:** Jahnavi Thejo Prakash  
**Semester:** Fall 2026  

---

## August 27
### Objective

Brainstorm project ideas and submit initial Web Board proposals.

### Record

Kewal and I brainstormed in his apartment. I proposed a smart dining system that would measure food and water consumption, while Kewal initially suggested a compass. Our discussion shifted from color blindness to photosensitive epilepsy and the difficulty of watching movies without advance warnings about flashing lights. We came up with glasses that could respond automatically to flicker. I posted the adaptive glasses proposal, while Kewal posted the smart dining proposal. I considered photodiodes, an STM32 or ESP32, signal processing, and PDLC lenses or a mechanical shutter. We also considered an IMU-based emergency alert as a stretch goal. We wanted a proof of concept, not a medical device. :))

<p align="center">
  <img src="images/adaptive_light_fiiltering_glasses_initial_web_post.png" alt="Original Web Board posts or brainstorming sketches — 1" width="480">
  <img src="images/smart_dining_system_intiial_web_post.png" alt="Original Web Board posts or brainstorming sketches — 2" width="480">
</p>

<p align="center"><em>Figure 1. Original Web Board posts for adaptive light-filtering glasses and the smart dining system.</em></p>

**References:**

- [Adaptive glasses Web Board post](https://courses.grainger.illinois.edu/ece445/pace/view-topic.asp?id=79841)

---

## September 3–19
### Objective

Obtain early project approval and develop the project proposal.

### Record

We obtained early project approval on September 3. I was excited about the project because I had previously been interested in accessibility tools for color blindness. While brainstorming names, we discovered the existing EpilepSee paper. We investigated TN LCD light valves as an alternative to its PDLC approach. We worked on the proposal in Grainger Library. Kewal focused on subsystem design and the block diagram, while I worked on the remaining proposal sections, including the problem, solution, requirements, and safety discussion. Our proposed targets were detection of 3–60 Hz flicker with at least 80% accuracy, less than 10% false positives, actuation within 0.5 s, and at least 8 hours of operation. We used hand-drawn illustrations to communicate the physical arrangement.

<p align="center">
  <img src="images/handsketched_top_down.png" alt="INSERT HAND DRAWN IMAGES — top, front, side and power pack views — 1" width="360">
  <img src="images/handsketched_front_facing.png" alt="INSERT HAND DRAWN IMAGES — top, front, side and power pack views — 2" width="360">
  <img src="images/handsketched_side_view.png" alt="INSERT HAND DRAWN IMAGES — top, front, side and power pack views — 3" width="360">
  <img src="images/handsketched_power_bank.png" alt="INSERT HAND DRAWN IMAGES — top, front, side and power pack views — 4" width="360">
</p>

<p align="center"><em>Figure 2. Original hand-drawn top, front, side and power pack views.</em></p>

<p align="center">
  <img src="images/high_level_block_diagram.png" alt="INSERT HIGH LEVEL BLOCK DIAGRAM" width="760">
</p>

<p align="center"><em>Figure 3. High-level subsystem block diagram.</em></p>

<p align="center">
  <img src="images/falstad_tia_simulations.png" alt="Falstad minimum and maximum brightness simulations" width="760">
</p>

<p align="center"><em>Figure 4. Falstad minimum and maximum brightness simulations.</em></p>

**References:**

- [EpilepSee paper](https://doi.org/10.1109/EMBC53108.2024.10781586)
- [BPW34 datasheet](https://www.vishay.com/docs/81521/bpw34.pdf)
- [DAC60502 datasheet](https://www.ti.com/lit/ds/symlink/dac60502.pdf)

---

## September 25–30
### Objective

Complete the team contract, PCB schematic, layout and review.

### Record

I wrote the team contract on September 25 and Kewal signed off on it. We researched light valves from Adafruit, Alibaba and DisplayMan and emailed Lukas about custom lens sizes. He recommended reducing complexity and avoiding delays from custom manufacturing. We ultimately selected Adafruit product 3627. On September 26–27, Kewal helped me work through the schematic at ECEB because I had limited PCB design experience. I implemented the schematic with his guidance. Kewal subsequently handled the layout. On September 29 I attended PCB review while he was at work; the feedback included improving decoupling capacitor placement near the MCU. At our weekly meeting, another TA discussed thermal noise and recommended a low-pass filter. This gave us another design consideration for the sensor front end.

<p align="center">
  <img src="images/original_pcb_schematic.png" alt="PCB schematic" width="760">
</p>

<p align="center"><em>Figure 5. PCB schematic.</em></p>

<p align="center">
  <img src="images/pcb_layout_and_silkscreen.png" alt="PCB layout and silkscreen" width="760">
</p>

<p align="center"><em>Figure 6. PCB layout and silkscreen.</em></p>

**References:**

- [Selected Adafruit light valve](https://www.adafruit.com/product/3627)
- [DisplayMan shutters](https://displayman.com/transparent-lcd-light-shutters/)

---

## October 2–9
### Objective

Complete the design document, design review and parts ordering.

### Record

We worked on the design document under time pressure because I was sick and Kewal had an ECE 310 midterm. I handled the sections outside his subsystem work, and we converted our original hand drawings into AI-assisted illustrations. On October 6 we attended the design review. The professor questioned the STM32 hardware oversampling capability and aspects of the TIA circuit. These were issues to investigate during implementation. I also created the parts spreadsheet on October 6; Kewal ordered parts on October 8. The revised design used an external USB-C power bank, an STM32L412, and two DAC60502 devices. Our software plan included ADC oversampling, digital filtering, frequency-domain analysis, hazard classification and differential LCD drive. We also signed up for the breadboard demonstration.

<p align="center">
  <img src="images/computer_generated_designs.png" alt="Design document illustrations" width="760">
</p>

<p align="center"><em>Figure 7. Design document illustrations.</em></p>

<p align="center">
  <img src="images/october_6_parts_spreadhset.png" alt="October 6 parts spreadsheet" width="760">
</p>

<p align="center"><em>Figure 8. October 6 parts spreadsheet.</em></p>

**References:**

- [STM32L412 datasheet](https://www.st.com/resource/en/datasheet/stm32l412cb.pdf)
- [TLV9064 datasheet](https://www.ti.com/lit/ds/symlink/tlv9064.pdf)
- [TN shutter drive application note](https://cdn.hackaday.io/files/9676413977984/Driving%20TN%20Shutters%20(Rev%203).pdf)

---

## October 12
### Objective

Demonstrate breadboard sensing and frequency detection.

### Record

Our breadboard demonstration was scheduled from 11:30 AM to noon. Over the preceding weekend we checked an old spare photodiode and built an LM358-based TIA with a low-pass filter. We characterized its frequency response and ran an FFT on an STM32 development board. I worked with Kewal on the demonstration of the frequency-detection dashboard, which displayed the five strongest frequency bins and the dominant detected frequency. We drove an LED with a function generator and observed how the reported frequency changed. The dashboard was configured to detect flicker in the 3–60 Hz band. We also observed the delay following frequency changes, although I do not have the numerical breadboard delay recorded here.

<p align="center">
  <img src="images/breadboard_demo_photo.jpeg" alt="BREADBOARD DEMO PHOTO" width="760">
</p>

<p align="center"><em>Figure 9. Breadboard demonstration.</em></p>

<p align="center">
  <img src="images/lm358_tia_and_lpf_circuit.jpeg" alt="LM358 TIA and LPF circuit" width="760">
</p>

<p align="center"><em>Figure 10. LM358 TIA and LPF circuit.</em></p>

<p align="center">
  <img src="images/frequency_response_analysis_graph.jpeg" alt="Frequency response analysis graph" width="760">
</p>

<p align="center"><em>Figure 11. Frequency response analysis graph.</em></p>

<p align="center">
  <img src="images/fft_dashboard_showing_top_five_bins.jpeg" alt="FFT dashboard and function generator setup — 1" width="480">
  <img src="images/led_and_function_generator_test_setup.jpeg" alt="FFT dashboard and function generator setup — 2" width="480">
</p>

<p align="center"><em>Figure 12. FFT dashboard and function generator setup.</em></p>

---

## October 20–29
### Objective

Assemble the PCB and debug individual subsystems and the first end-to-end test.

### Record

We collected the PCB on October 20, applied solder paste, and finished soldering on October 21. I worked on STM32 programming using the ST-LINK and an LED blink test. We discovered a BOOT pin connection issue that required a software workaround. On October 22 we tested LCD valves with a function generator; Kewal measured their capacitance as 29.8 nF. On October 26 the I²C scan initially failed. We identified missing pull-up resistors and added external 4.7 kΩ pull-ups to 3.3 V, after which DAC communication worked. I used diagnostic firmware including adc_benchmark, dac_test, feedback_test, fft_test, i2c_scan, lcd_amplitude, lcd_square_wave and led_blink. We tested variable-amplitude differential square waves and observed changes in LCD darkness. On October 28 I sent Kewal an alternative chassis design while recovering from illness. On October 29 we tested the full photodiode-to-LCD path with a modulated LED, identified a differential-wave timing issue, and measured 108 ms from first flash to LCD actuation in that test.

<p align="center">
  <img src="images/pcb_soldering_photo_1.jpeg" alt="PCB soldering photographs — 1" width="360">
  <img src="images/pcb_soldering_photo_2.jpeg" alt="PCB soldering photographs — 2" width="360">
</p>

<p align="center"><em>Figure 13. PCB soldering photographs.</em></p>

<p align="center">
  <img src="images/lcr_meter.jpeg" alt="LCR METER PHOTO — 29.8 nF" width="760">
</p>

<p align="center"><em>Figure 14. LCR meter measurement — 29.8 nF.</em></p>

<p align="center">
  <img src="images/october_26_dac_test_1.jpeg" alt="OCTOBER 26 DAC TEST PHOTO — 1" width="360">
  <img src="images/october_26_dac_test_2.jpeg" alt="OCTOBER 26 DAC TEST PHOTO — 2" width="360">
</p>

<p align="center"><em>Figure 15. OCTOBER 26 DAC TEST PHOTO.</em></p>

<p align="center">
  <img src="images/differential_square_wave_scope.jpeg" alt="Differential square-wave scope screenshots" width="760">
</p>

<p align="center"><em>Figure 16. Differential square-wave scope screenshots.</em></p>

<p align="center">
  <img src="images/cad_design_1.png" alt="Chassis CAD design iterations — 1" width="360">
  <img src="images/cad_design_2.png" alt="Chassis CAD design iterations — 2" width="360">
  <img src="images/cad_design_3.png" alt="Chassis CAD design iterations — 3" width="360">
  <img src="images/cad_design_4.png" alt="Chassis CAD design iterations — 4" width="360">
  <img src="images/cad_design_5.png" alt="Chassis CAD design iterations — 5" width="360">
</p>

<p align="center"><em>Figure 17. Chassis CAD design iterations.</em></p>

<p align="center">
  <img src="images/108_ms_response_measurement.jpeg" alt="108 ms response measurement" width="760">
</p>

<p align="center"><em>Figure 18. 108 ms response measurement.</em></p>

<p align="center">
  <img src="images/diagnostic_firmware_files.png" alt="Diagnostic firmware files or repository links" width="760">
</p>

<p align="center"><em>Figure 19. Diagnostic firmware files used for subsystem testing.</em></p>

---

## November 2–15
### Objective

Demonstrate the working prototype and integrate the feedback sensor and enclosure.

### Record

On November 1 I suggested a layered mechanical design to make assembly easier. On November 2 from 1:15 to 1:20 PM we demonstrated the first working glasses assembly, without the final headband. I completed my individual progress report on November 4 and team contract assessment on November 13. On November 15 Kewal installed the feedback photodiode and integrated the first PCB enclosure; we soldered the connections. This brought the sensing and optical assemblies closer to a wearable system. The presence of the feedback sensor did not by itself establish that the planned closed-loop controller was fully verified.

<p align="center">
  <img src="images/layered_chassis_CAD_designs.png" alt="Layered chassis CAD" width="760">
</p>

<p align="center"><em>Figure 20. Layered chassis CAD.</em></p>

<p align="center">
  <img src="images/november_2_progress_demo.png" alt="November 2 progress demo" width="760">
</p>

<p align="center"><em>Figure 21. November 2 progress demo.</em></p>

<p align="center">
  <img src="images/first_pcb_enclosure_and_soldered_connections.png" alt="First PCB enclosure and soldered connections" width="760">
</p>

<p align="center"><em>Figure 22. First PCB enclosure and soldered connections.</em></p>

---

## November 17–20
### Objective

Complete wearable assembly and demonstrate the integrated hardware.

### Record

On November 17 I sewed the headband and we connected it to the PCB enclosure. We now had a wearable assembly rather than just the front glasses chassis. On November 20 we attended the mock demonstration and showed the integrated hardware running basic end-to-end firmware that darkened the LCD proportionally. This was a milestone for integration, but we still needed to collect systematic verification data and refine the detection thresholds.

<p align="center">
  <img src="images/november_17_headband_and_enclosure_assembly.png" alt="November 17 headband and enclosure assembly" width="760">
</p>

<p align="center"><em>Figure 23. November 17 headband and enclosure assembly.</em></p>

<p align="center">
  <img src="images/integrated_wearable_prototype.png" alt="Integrated wearable prototype" width="760">
</p>

<p align="center"><em>Figure 24. Integrated wearable prototype.</em></p>

---

## November 29–December 2
### Objective

Collect verification data, prepare the mock presentation and complete the final demonstration.

### Record

On November 29 we began collecting data. Our LED setup became ineffective beyond approximately 60 cm under the conditions we tested, so we switched to a monitor rather than modifying the LED. At Kewal’s apartment we collected data for the real-time flicker attenuation graph and confusion matrices using original and optimized thresholds. We prepared the mock presentation overnight and presented November 30 from 10:00 to 10:30 AM. Lilli Shields recommended clearer visuals, larger text, more photos and better eye contact, and praised our graph explanations and transitions. On December 1 we collected additional R&V data. On December 2 we met in the morning, improved dashboard visibility, prepared color handouts and demonstrated the system to the evaluators. It was satisfying to see the integrated prototype working after all the debugging. :))

<p align="center">
  <img src="images/real_time_flicker_attenuation_graph.png" alt="REAL TIME FLICKER ATTENUATION GRAPH" width="760">
</p>

<p align="center"><em>Figure 25. REAL TIME FLICKER ATTENUATION GRAPH.</em></p>

<p align="center">
  <img src="images/original_thresholds_confusion_matrix.png" alt="ORIGINAL THRESHOLDS CONFUSION MATRIX" width="760">
</p>

<p align="center"><em>Figure 26. ORIGINAL THRESHOLDS CONFUSION MATRIX.</em></p>

<p align="center">
  <img src="images/optimized_thresholds_confusion_matrix.png" alt="OPTIMIZED THRESHOLDS CONFUSION MATRIX" width="760">
</p>

<p align="center"><em>Figure 27. OPTIMIZED THRESHOLDS CONFUSION MATRIX.</em></p>

<p align="center">
  <img src="images/distance_test_data_and_setup.png" alt="Distance test data and setup" width="760">
</p>

<p align="center"><em>Figure 28. Distance test data and setup.</em></p>

<p align="center">
  <img src="images/december_1_rv_data_and_scope_setup_1.jpg" alt="December 1 R&amp;V data and scope screenshots — 1" width="360">
  <img src="images/december_1_rv_data_and_scope_setup_2.jpg" alt="December 1 R&amp;V data and scope screenshots — 2" width="360">
</p>

<p align="center"><em>Figure 29. December 1 R&amp;V data and scope screenshots.</em></p>

<p align="center">
  <img src="images/final_dashboards_and_demo_handouts.png" alt="Final dashboard and demo handouts" width="760">
</p>

<p align="center"><em>Figure 30. Final dashboard and demo handouts.</em></p>

---

## December 7–10
### Objective

Complete the final presentation, report, peer review and lab checkout.

### Record

We revised our slides using the mock presentation feedback and practiced on December 6 and 7. We dressed formally for the December 7 final presentation. On December 8 we attended the peer review of a secure-box project. Kewal and I shared the final report work equally on December 9. On December 10 we completed lab checkout, returned our ST-LINK programmer and attended the awards ceremony. Looking back, I gained experience with schematic implementation, embedded firmware diagnostics, hardware/software integration and presenting experimental results. The project also showed me why subsystem tests and careful documentation matter. Our glasses remain an engineering proof of concept, not clinically validated protection. It was sad to finish the project after spending the semester building it. :))

<p align="center">
  <img src="images/final_presentation_slides.png" alt="Final presentation slides" width="760">
</p>

<p align="center"><em>Figure 31. Final presentation slides.</em></p>

<p align="center">
  <img src="images/awards_ceremony.jpeg" alt="Awards ceremony photo" width="760">
</p>

<p align="center"><em>Figure 32. Awards ceremony photo.</em></p>

---
