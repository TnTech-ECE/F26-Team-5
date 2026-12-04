# <div align="center"> Detailed Design: STM Microcontroller and DAC</h1>
<div align="center"> Travis Mehaffy
<div align="center"> Department of Electrical and Computer Engineering <br>
Tennessee Technological University
<div align="left">

## Function of the Subsystem

The STM32 microcontroller and digital-to-analog converter (DAC) subsystem is responsible for generating three programmable, synchronized reference signals for the protective relay testing system. These signals are passed through downstream filtering and current amplification stages to produce three-phase current waveforms capable of reaching a peak current of 18 A. The resulting current waveforms are used to simulate electrical fault conditions and evaluate the SEL-351S protective relay's ANSI 50 instantaneous overcurrent, ANSI 51 time-overcurrent, ANSI 79 automatic reclosing, and Hot Line Tag (HLT) functions. The primary purpose of this subsystem is to generate accurate, synchronized, and configurable reference signals that enable the downstream circuitry to perform the required protective relay tests [6], [7].

## Specifications and Constraints

### Specifications

- The STM32 microcontroller and DAC shall generate three separate sinusoidal waveforms at a nominal frequency of 60 Hz and a phase separation of approximately 120 degrees between each phase.

- The STM32 microcontroller shall maintain synchronized waveform generation across all three phases to preserve the required phase relationships.

- The DAC80504 shall convert the digital waveform samples into three analog voltage signals corresponding to phases A, B, and C [4].

- The HMI shall provide Start and Stop controls along with the current status of the system displayed on the LCD [5].

- The HMI shall allow the user to configure testing parameters such as current amplitude, phase angle, test duration, and test type, including ANSI 50 instantaneous overcurrent, ANSI 51 time-overcurrent, ANSI 79 automatic reclosing, and Hot Line Tag (HLT) testing.

- The STM32 shall validate all HMI commands and test parameters against the system's configured operating limits before enabling waveform output [7], [8].

- The STM32 shall control waveform generation and test duration to support a target peak output current of 18 A per phase for 24 ms through the downstream signal-filtering and current amplification subsystem.

- The STM32 firmware shall support adjustable waveform amplitude and test duration without requiring changes to the underlying waveform-generation code.

- The subsystem shall operate within the electrical ratings of the STM32, DAC80504, HMI, and associated interface circuitry.

- The STM32 shall detect TRIP and CLOSE commands from the SEL-351S through electrically compatible, appropriately isolated input connections.

- The SEL-351S shall use internally configured SELogic equations to simulate ANSI 52a breaker-status feedback.

- Upon detecting a TRIP command, the STM32 shall disable current-injection reference signals. Upon detecting an accepted CLOSE command, the STM32 shall restore the programmed reference signals according to the selected test conditions.

- The HMI shall display the simulated breaker’s current state and if the breaker is open or closed.

- The STM32 microcontroller and DAC subsystem shall incorporate electrical isolation, voltage protection, and a hardware-based output-disable mechanism to support safe operation and align with the general safety principles of IEC 61010-1 [8].

### Constraints

#### STM32 NUCLEO-G474RE

- The STM32G474RE uses the regulated 5 V power, while the STM32 GPIO operates at 3.3 V. Any connected peripheral operating at a higher logic voltage must use a compatible interface or appropriate level shifting [2], [3].

- The STM32 must generate three synchronized 60 Hz sinusoidal waveforms with 120° phase separation.

- The STM32 must maintain a DAC update rate of 12 kS/s per channel to provide 200 samples per 60 Hz cycle. SPI communication and waveform calculations must be completed without interrupting the required update schedule [1], [4].

- The STM32 will use UART communication with the HMI while maintaining uninterrupted waveform generation and communication between components.

- The STM32 must validate user-selected current amplitudes and test durations before enabling output to prevent outputs beyond the rated values of components in the testing system.

- The STM32 must initialize with waveform output disabled and return to a safe state when a test ends or a shutdown condition is detected.

- The STM32 must process breaker trip and close commands without interfering with the timing of the three-phase waveform generation.

- The STM32's 3.3V GPIO connections shall interface with the SEL-351S TRIP and CLOSE outputs through verified electrically isolated, voltage-free contacts or appropriately rated isolation circuitry to prevent hazardous voltages from reaching the microcontroller.

- The SEL-351S shall simulate the ANSI 52a auxiliary breaker contact internally through configured SELogic equations, eliminating the need for an external 52a feedback circuit [6], [7].

- The internal breaker simulation shall initialize to a defined state and maintain consistent breaker-status transitions in response to relay TRIP and CLOSE commands.

- The STM32 shall use electrically compatible and appropriately isolated connections when interfacing with the SEL-351S to prevent hazardous voltages from reaching the microcontroller and reduce the risk of electrical shock or equipment damage, consistent with the safety principles of IEC 61010-1 [8].

#### DAC80504

- The DAC80504 provides four 16-bit output channels, with only three channels being used for the three-phase testing system [4].

- The DAC80504 produces unipolar analog voltage outputs. A nominal 0–5 V output configuration requires a suitable supply voltage and sufficient output headroom.

- The DAC output waveforms require a 2.5 V DC offset when using a nominal 0–5 V sinusoidal range. The downstream signal-conditioning circuitry must remove or compensate for this offset before generating bipolar AC current signals [4].

- The DAC80504 communicates with the STM32 through SPI. The SPI clock rate and transaction timing must support updates to all three active channels within the 83.3 µs sampling interval [4].

- The DAC output voltage and current capabilities are limited and cannot directly drive the SEL-351S current inputs. Separate current amplification circuitry is required.

- The DAC80504 subsystem shall incorporate appropriate output protection and a hardware-based method of disabling waveform injection to prevent unintended current output during startup, shutdown, or fault conditions, consistent with the safety principles of IEC 61010-1 [8].

#### 4D Systems GEN4-ESP32-35CT HMI

- The HMI requires a regulated power supply compatible with the manufacturer's specified operating voltage and current requirements [5].

- The HMI communicates with the STM32 through UART. Both devices must use compatible logic levels, baud rates, and communication settings [5].

- The HMI must transmit valid test parameters and Start/Stop commands using a defined communication protocol that the STM32 firmware can interpret.

- The HMI operates independently of the STM32 waveform-generation process. A communication interruption must not cause uncontrolled waveform output or prevent the STM32 from completing its configured test duration.

- The HMI must provide sufficient interface space for users to configure test parameters and identify whether the system is idle, running, completed, or experiencing a fault.

- The HMI shall not serve as the system's sole emergency shutdown mechanism. A separate hardware-based output-disable method shall be provided to protect personnel and equipment if the HMI or its communication with the STM32 fails, consistent with the safety principles of IEC 61010-1 [8].

## Overview of Proposed Solution

The proposed solution uses an STM32 microcontroller, a digital-to-analog converter (DAC), and 3.5-inch touchscreen Human-Machine Interface (HMI) to generate a synchronized three-phase waveform for a prospective relay testing system. The subsystem will produce three 60 Hz sinusoidal reference signals that are separated by 120 degrees that then go through to signal-filtering and current-amplification to be used for testing of the SEL-351s protective relay.

This system includes the following components:

- STM32 NUCLEO-G474RE: Microcontroller responsible for waveform generation, timing synchronization, and test control. It generates three synchronized 60 Hz sinusoidal waveforms with approximately 120° phase separation. It transmits digital samples to the DAC80504 through SPI communication at a proposed update rate of 12 kS/s per channel. To maintain accurate waveform timing, the STM32 will use a timer-controlled DAC update process that allows HMI communication and relay-status monitoring without interrupting waveform generation [1], [4]. The microcontroller also processes commands from an HMI that controls test duration, validates operating parameters, and disables waveform output when required. The SEL-351S will use internally configured SELogic equations to simulate the open and closed states of a circuit breaker without requiring an external 52a feedback circuit. The STM32 will monitor TRIP and CLOSE commands from the SEL-351S and disable or restore waveform generation according to the simulated breaker state. The breaker status will also be displayed on the HMI, allowing users to monitor breaker operation during ANSI 79 automatic reclosing tests.

- Texas Instruments DAC80504: Four-channel, 16-bit digital-to-analog converter used to produce three analog voltage reference signals. It converts the digital waveform samples received from the STM32 into three analog voltage signals. The DAC is proposed to operate with a nominal 0–5 V output range and a 2.5 V DC offset to accommodate sinusoidal waveform generation. The outputs will then supply the signal-filtering subsystem before current amplification [4]. The DAC outputs will be filtered to reduce sampling-related high-frequency components, and the downstream signal-conditioning circuitry will remove or compensate for the DC offset before current amplification. This allows the subsystem to provide suitable reference signals for the targeted three-phase current waveforms [4].

- 4D Systems GEN4-ESP32-35CT HMI: 3.5-inch touchscreen interface for configuring test parameters and monitoring system state and operation. It provides the user interface for selecting test parameters such as current amplitude, test duration, and test type. It communicates with the STM32 through UART and provides Start/Stop controls and system status information [5].

The proposed design will address electrical and safety constraints by using compatible logic levels, appropriate isolation between the STM32 and SEL-351S relay outputs, and a hardware-based output-disable mechanism. The STM32 will also validate user-selected parameters before enabling waveform generation to prevent operation outside established system limits. These measures support the general safety principles of IEC 61010-1 [8].

## Interfaces Within the Subsystem

The STM32, DAC, and HMI subsystem uses SPI and UART communication to coordinate waveform generation, user commands, and system operation.

- STM32 to DAC80504 (SPI): The STM32 transmits digital waveform samples to the DAC80504 using SPI connections consisting of SCLK, SDI, and CS. Each SPI transaction contains the command, channel selection, and digital waveform value required to update a DAC output. Three DAC channels represent phases A, B, and C, with each channel updated at a proposed rate of 12 kS/s, providing 200 samples per 60 Hz cycle. The STM32 coordinates the updates to maintain approximately 120° phase separation between the three waveforms [1], [4].

- STM32 to HMI (UART): The GEN4-ESP32-35CT HMI communicates with the STM32 through UART using transmit (TX), receive (RX), and a common signal-ground reference where electrically appropriate. The HMI sends Start/Stop commands and user-selected parameters, including current amplitude, phase angle, test duration, and test type. The STM32 returns operating status, test completion or fault information, and the mirrored breaker OPEN/CLOSED state for display on the touchscreen [1], [5].

- STM32 to Breaker Simulation Interface: The STM32 monitors the SEL-351S TRIP and CLOSE output contacts through GPIO inputs using electrically isolated, voltage-free connections. The TRIP and CLOSE signals are interpreted as active-low digital inputs. The SEL-351S independently maintains its simulated ANSI 52a breaker state through internal SELogic equations. The STM32 uses the received commands to disable or restore waveform generation and transmits the mirrored breaker state to the HMI through UART [6], [7].

- DAC80504 to Analog Outputs: Three DAC80504 output channels provide analog voltage reference signals corresponding to phases A, B, and C. The proposed signals are 60 Hz sinusoids with approximately 120° phase separation, using a nominal 0–5 V range centered around a 2.5 V DC offset. These voltage signals are transferred through separate analog connections to the downstream signal-filtering subsystem before current amplification [4].

- Power and Ground: Regulated power supplies provide the required operating voltages. Common low-voltage ground connections and decoupling capacitors support reliable communication and signal quality.

- Control and Safety: The STM32 validates commands, controls test duration, and disables waveform output when required. A separate hardware shutdown mechanism provides additional protection [8].

## Interfaces With Other Subsystems

The STM32 and DAC subsystem interfaces with the signal-filtering, current-amplification, and power-supply, SEL subsystems to generate the three-phase currents required for protective relay testing.

- Signal-Filtering Subsystem: The DAC80504 provides three analog voltage signals representing phases A, B, and C. The low-pass filters reduce high-frequency components and prepare the signals for current amplification. The filters must preserve the amplitude and relative phase relationships of the 60 Hz reference signals while attenuating unwanted high-frequency components.

- Current-Amplification Subsystem: The filtered signals are references for the current amplifiers, which generate the three-phase AC currents required to test the SEL-351S protective relay. The system targets a peak current of 18 A per phase for 24 ms [7].

- Power-Supply Subsystem: The power supply provides regulated voltages for the STM32, DAC80504, and HMI.

- Protective Relay Testing Subsystem: The generated three-phase currents are applied to the SEL-351S current inputs to evaluate ANSI 50 instantaneous overcurrent, ANSI 51 time-overcurrent, ANSI 79 automatic reclosing, and Hot Line Tag (HLT) functions. The SEL-351S will simulate the ANSI 52a breaker status internally using SELogic, while the STM32 monitors TRIP and CLOSE commands to control waveform generation during automatic reclosing tests [6], [7].

*Table 1: Subsystem Interfaces, Communication Methods, and Transferred Data*

| Interface | Communication or Signal | Data Transferred |
| --- | --- | --- |
| HMI → STM32 | UART | Start/Stop commands; current amplitude, phase angle, test duration, and test type |
| STM32 → HMI | UART | Test status, fault/completion information, and mirrored breaker OPEN/CLOSED state |
| STM32 → DAC80504 | SPI | Digital waveform samples, DAC channel selection, and control commands |
| DAC80504 → Signal Filtering | Analog voltage | Three 60 Hz voltage reference waveforms (phases A, B, and C) |
| SEL-351S → STM32 | Isolated dry-contact signals to GPIO | TRIP and CLOSE indications |
| Power Supply → Components | Regulated DC power | Required operating supply voltages |

## 3D Model of Custom Mechanical Components


<img src= "/Documentation/Inserts/DD2 - Figure 1.png" width="3200" height="1200">

*Figure 1: STM32 NUCLEO-G474RE Development Board*


<img src= "/Documentation/Inserts/DD2 - Figure 2.png" width="3200" height="1200">

*Figure 2: DAC80504 Digital-to-Analog Converter*


<img src= "/Documentation/Inserts/DD2 - Figure 3.png" width="3200" height="1200">

*Figure 3: 4D Systems GEN4-ESP32-35CT Touchscreen HMI*

## Buildable Schematic


<img src= "/Documentation/Inserts/DD2 - Figure 4.png" width="3200" height="900">

*Figure 4: Electrical Schematic of the STM32 Microcontroller, DAC80504, HMI, and SEL-351S Interfaces*

## Flowcharts


<img src= "/Documentation/Inserts/DD2 - Figure 5.png" width="3200" height="900">

*Figure 5: STM32 and DAC Subsystem Block Diagram Showing Power Distribution, Communication Interfaces, and Three-Phase Analog Outputs*


<img src= "/Documentation/Inserts/DD2 - Figure 6.png" width="3200" height="1800">

*Figure 6: STM32 Microcontroller Decision-Making Flowchart for Waveform Generation, Relay TRIP/CLOSE Monitoring, and Safe Shutdown*

## Bill of Materials (BOM)

*Table 2: Bill of Materials for the STM32 Microcontroller, DAC80504, and HMI Subsystem*

| Item | Quantity | Part Number | Description | Store Link | Unit Price (USD) |
| --- | ---: | --- | --- | --- | ---: |
| STM32 | 1 | NUCLEO-G474RE | STM32 development board for three-phase waveform generation and SPI/UART control. | [DigiKey](https://www.digikey.com/en/products/detail/stmicroelectronics/NUCLEO-G474RE/10231585) | $20.13 |
| DAC | 1 | DAC80504RTET | 16-bit, four-channel DAC; three analog reference outputs. Surface-mount IC. | [DigiKey](https://www.digikey.com/en/products/detail/texas-instruments/DAC80504RTET/9692594) | $30.85 |
| HMI | 1 | GEN4-ESP32-35CT | 3.5-inch capacitive touchscreen for test settings, Start/Stop, and status. | [DigiKey](https://www.digikey.com/en/products/detail/4d-systems-pty-ltd/GEN4-ESP32-35CT/21762957) | $98.31 |
| **Total cost (USD)** | | | | | **$149.29** |

## Analysis

### STM32 NUCLEO-G474RE Microcontroller

The STM32 NUCLEO-G474RE development board was selected for its processing capability, hardware timers, and communication interfaces. Its STM32G474RE microcontroller can run at up to 170 MHz which will provide more than sufficient processing capability to generate three 60 Hz sinusoidal waveforms separated by approximately 120 electrical degrees. The proposed sampling rate of 12 kS/s per channel provides 200 samples per cycle, supporting accurate waveform generation [1]. Hardware timers will maintain consistent sampling intervals and minimize timing variations [1]. Additionally, the STM32 supports SPI communication with the DAC80504 and UART communication with the HMI, allowing waveform generation and user interaction to operate independently. Using a development board also simplifies programming, debugging, and hardware integration. At an update rate of 12 kS/s per channel, the STM32 must update each DAC channel every 83.3 µs. This provides approximately 14,167 processor clock cycles per sampling interval at a 170 MHz clock frequency. The proposed firmware will use hardware-timer-controlled updates to maintain consistent waveform timing while processing HMI commands and relay-status inputs. SPI communication and waveform calculations must be completed within the available sampling interval to avoid disrupting the three-phase output signals [1], [4].

### Texas Instruments DAC80504

The DAC80504 was selected for its 16-bit resolution and four analog output channels, with the system using three channels to generate voltage references for phases A, B, and C. With a nominal 0–5 V output range, its voltage resolution is approximately 76.3 µV per step, allowing precise waveform amplitude adjustments. The proposed firmware will operate between 0.5 V and 4.5 V, centered at 2.5 V, providing a maximum sinusoidal amplitude of 2.0 V while maintaining voltage 0.5V of room to operate. This operating range will be verified against the DAC's supply and output limitations. The generated signals will pass through low-pass filters to reduce high-frequency components before entering the current amplifiers. Since the DAC provides voltage references rather than high-current outputs, it can perform its intended function without directly supplying the required relay test currents.

### 4D Systems GEN4-ESP32-35CT HMI

The GEN4-ESP32-35CT HMI was selected to provide a compact and easy to use control interface for the relay testing system. Its 3.5-inch touchscreen will allow users to select test functions, adjust current amplitude and duration, and initiate or stop testing in an intuitive manner [5]. The HMI will communicate with the STM32 through UART to read in user commands and receive system status information. Its processor allows operations to occur without interfering with the STM32's waveform generation.

### Current Reference Scaling and Test Duration

The complete system is designed to generate up to 18 A peak per phase for 24 ms. The DAC will provide voltage references, while the current-amplification subsystem will generate the required currents [7].

The DAC will generate sinusoidal voltage references ranging from 0.5 V to 4.5 V, centered at 2.5 V. The signal filtering and amplification subsystems will be designed to remove the DC offset and convert the resulting 2.0 V peak reference into the required 18 A peak output current, corresponding to a proposed conversion factor of 9 A/V.

### ANSI 52a Circuit Breaker Simulation

The SEL-351S protective relay will implement an internal ANSI 52a circuit breaker simulation using SELogic equations to support testing of the automatic reclosing function (ANSI 79). The internal logic will represent the open and closed states of a circuit breaker without requiring a physical breaker or external 52a feedback circuitry. The STM32 NUCLEO-G474RE will monitor TRIP and CLOSE commands from the protective relay through electrically compatible, isolated connections and control waveform generation according to the simulated breaker state. When a TRIP command is detected, the STM32 will disable waveform output, and when an accepted CLOSE command is detected, waveform generation will resume. The HMI will display the simulated breaker state during testing [6], [7]. Using internal SEL-351S breaker simulation reduces cost and hardware complexity while allowing the system to evaluate automatic reclosing sequences. The STM32 will process TRIP and CLOSE commands independently of the time-sensitive waveform-generation process to maintain consistent DAC updates. The internal SELogic equations, breaker-state transitions, and coordination between the relay and STM32 will be verified during integration to ensure proper ANSI 79 operation [6], [7].

### System Integration, Constraints, and Safety

The selected components support the project's $1,000 budget by using an existing STM32 development board, a multichannel DAC, and a touchscreen HMI instead of requiring additional control hardware. Final cost compliance will be confirmed using the complete bill of materials.

Electrical and operational safety will be addressed through parameter validation, controlled test durations, appropriate isolation between the SEL-351S and STM32, regulated power supplies, and a hardware-based output-disable mechanism. The hardware shutdown method will provide a means of disabling current injection independently of the HMI touchscreen. These design measures are informed by the general safety principles of IEC 61010-1 [8].

During subsystem integration, the team will verify waveform frequency, phase separation, DAC output voltage, sampling timing, relay TRIP/CLOSE responses, and safe shutdown behavior. The downstream current-amplification circuitry will also be evaluated to confirm that the targeted 18 A peak output can be achieved for the specified 24 ms operating interval without exceeding component limits [7].

## References

[1] STMicroelectronics, STM32G474RE: Mainstream Arm Cortex-M4 MCU, 170 MHz, Product Documentation. [Online]. Available: <https://www.st.com/en/microcontrollers-microprocessors/stm32g474re.html>

[2] STMicroelectronics, NUCLEO-G474RE: STM32 Nucleo-64 Development Board, Product Documentation. [Online]. Available: <https://www.st.com/en/evaluation-tools/nucleo-g474re.html>

[3] STMicroelectronics, STM32G4 Nucleo-64 Boards (MB1367), User Manual UM2505. [Online]. Available: <https://www.st.com/resource/en/user_manual/um2505-stm32g4-nucleo64-boards-mb1367-stmicroelectronics.pdf>

[4] Texas Instruments, DAC80504, DAC70504, DAC60504: Quad, 16-, 14-, 12-Bit, SPI Voltage-Output DACs With Internal Reference, Datasheet SBAS871C, revised January 2019. [Online]. Available: <https://www.ti.com/lit/ds/symlink/dac80504.pdf>

[5] 4D Systems, gen4-ESP32-35CT: Product Datasheet and Technical Resources. [Online]. Available: <https://resources.4dsystems.com.au/downloads/esp32/gen4-ESP32-35CT/>

[6] Schweitzer Engineering Laboratories, Inc., ·SEL-351S Protection System,· product documentation and technical resources. [Online]. Available: <https://selinc.com/products/351S/>

[7] J. Pacek, A. Bussell, H. Simmons, T. Mehaffy, and M. Stone, SEL-351S Protective Relay Training Midterm Design Document, Department of Electrical and Computer Engineering, Tennessee Technological University, 2026, unpublished project report.

[8] International Electrotechnical Commission, Safety Requirements for Electrical Equipment for Measurement, Control, and Laboratory Use·Part 1: General Requirements, IEC 61010-1:2010+AMD1:2016, 2016. [Online]. Available: <https://webstore.iec.ch/en/publication/59769>

## AI Use Statement

AI was used for flow, formatting, research, and verification in the creation of this document.
