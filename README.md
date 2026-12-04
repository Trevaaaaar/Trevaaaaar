# Hi, I'm Trevor Cheng

Electrical engineering student at Cal Poly Pomona (B.S. EE, expected 2028) focused on embedded firmware, mixed-signal PCB design, and real-time signal processing. Electrical Subteam Lead on a biomedical device project.

[LinkedIn](https://www.linkedin.com/in/trevor--cheng/) | [Email](mailto:thcheng375@gmail.com)

---

## Featured Projects

### Power Quality Monitor PCB
Isolated single-phase power quality monitor built on a dsPIC33CK. I wrote the system requirements, designed the analog front end, fabricated a custom 4-layer KiCad PCB, and wrote the firmware.

- **Hardware:** voltage-divider biasing, RC anti-alias filtering, op-amp buffering, precision voltage reference
- **Firmware:** real-time RMS, power, power factor, and crest factor in C
- **Debugging:** resolved CT-clamp sensor-resolution mismatches and crystal-oscillator noise coupling using oscilloscope testing
- **Tools:** KiCad, MPLAB X, JLCPCB, oscilloscope

[Project docs](https://sable-macrame-1f7.notion.site/Power-Quality-Monitor-PCB-dsPIC33CK-Summer-2026-Project-366e40c695a18097bd14d3b15c753510)

### Embedded Digital Synthesizer
Portable real-time audio synthesizer on a PIC18F46K22, co-designed with a partner.

- Direct digital synthesis with a 32-bit phase accumulator and 256-sample lookup table (sine, square, sawtooth, triangle)
- ADSR envelope and tremolo driven by timer interrupts, with audio-critical code separated from UI and LCD logic
- SPI output to an MCP4822 DAC, ADC controls, EEPROM preset storage, 16x2 LCD menu

[View repo]((https://github.com/Trevaaaaar/Embedded-Digital-Synthesizer-on-PIC18F46K22))

### LVAD Driveline Anchor and Monitor (In Progress)
Non-adhesive, wearable LVAD driveline anchor with moisture, temperature, and tug/twist sensing and phone alerts, developed with the Cal Poly Pomona Biomedical Design Club. I lead the 7-member electrical subteam.

- Wrote electrical requirements and system block diagram
- Trade studies: moisture sensing approach, nRF52840 Sense vs. ESP32-C3
- Re-scoped to a non-diagnostic monitoring device to keep an undergraduate proof of concept feasible

[Project docs](https://lead-circle-5c1.notion.site/TEAM-DASHBOARD-41380665bb3f80fbb2dfd9c4453a2c3a) | Status: requirements and component selection

---

## Skills

**Languages:** C, C++, Python, MicroPython, Java, Verilog
**Embedded:** PIC18F46K22, dsPIC33CK, Raspberry Pi Pico, interrupts, ADC/DAC, SPI, I2C, UART
**Hardware and Tools:** KiCad, PSPICE, MPLAB X, Vivado, MATLAB, Simulink, oscilloscope debugging

## Currently
Finishing the power quality monitor and building out the LVAD project's electrical design.
