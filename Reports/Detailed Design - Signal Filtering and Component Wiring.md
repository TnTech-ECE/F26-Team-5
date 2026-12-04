# <div align="center"> Detailed Design: Signal Filtering and Component Wiring Subsystem</h1>
<div align="center"> Hadyn Simmons
<div align="center"> Department of Electrical and Computer Engineering <br>
Tennessee Technological University
<div align="left">

# Function of the Subsystem

The Signal Filtering and Component Wiring subsystem connects the STM32 Control and DAC subsystem to the Voltage and Current Amplification subsystem. It receives three analog waveforms from the DAC, one for each phase, and filters, shifts, and scales them to produce the voltage references used by the amplifiers. The subsystem preserves the intended 60 Hz amplitudes and relative phase relationships while reducing unwanted high-frequency components. It also supports calibration so that each waveform command produces the intended reference at the loaded amplifier input.

The subsystem documents and assembles the DAC-to-amplifier connections, the assigned amplifier interconnections, and the leads that carry (I_A), (I_B), and (I_C) and their associated returns to the SEL-351S. It also wires the relay’s TRIP and CLOSE outputs and the 52A breaker-position feedback used in simulated breaker operation. The subsystem coordinates terminal assignments, signal returns, and wiring routes with the Control, Amplification, Power/Safety, and Relay Testing subsystem owners.

# Specifications and Constraints

## Specifications

1.  The subsystem shall provide three independent analog conditioning paths, one for each phase-current reference: (I_A), (I_B), and (I_C).

2.  Each path shall accept a commanded DAC output range of 0.5–4.5 V, centered at 2.5 V. The DAC update rate is 12,000 samples per second per channel, equivalent to 200 samples per cycle at 60 Hz.

3.  Each path shall pass the 60 Hz waveform, translate the DAC’s 2.5 V midpoint to nominal 0 V, and scale the ±2.0 V DAC swing to a nominal ±180 mV peak at the amplifier input under its nominal 10 kΩ load. This requires a nominal conditioning gain magnitude of 0.090 V/V. At the amplifier’s nominal gain of 100 A/V, ±180 mV is the command for 18 A peak per phase.

4.  After calibration, each path’s measured 60 Hz amplitude gain shall remain within ±1% of its nominal gain over the approved command-amplitude range under the nominal amplifier input load. This is a proposed subsystem target.

5.  The difference in phase shift introduced by any two paths shall not exceed 1° at 60 Hz under the nominal amplifier input load. This is a proposed subsystem target.

6.  Each path shall provide at least 40 dB of attenuation from 11.94 to 12.06 kHz, relative to its gain at 60 Hz, under the nominal amplifier input load. These frequencies bracket the first sampling images of the 60 Hz waveform at the 12 kHz update rate. This is a proposed subsystem target.

7.  The subsystem shall measure and document each channel’s gain, phase shift, and residual DC offset at the loaded amplifier input. At the zero-current command, the residual offset shall remain within the limit agreed with the Amplification subsystem owner. Any correction factors used by the Control and DAC subsystem shall be documented.

8.  Within 16.67 ms of a commanded current step, the measured injected-current amplitude at the relay shall enter the ±2% band around the commanded amplitude. Once in band, the amplitude shall remain there for at least one additional 60 Hz cycle (16.67 ms), or longer if required by the test procedure. The ±2% criterion applies to the complete current-injection path.

9.  The assigned phase-current leads, returns, connectors, and terminations shall support 18 A peak per phase for short-duration tests and 10.5 A RMS per phase for sustained tests. For design and verification planning, a provisional 1.0 s hold at 10.5 A RMS will be used, which is based on the nominal 51P1 U3 operating time. Verification shall also account for longer holds at lower test currents and repeated injections.

10. The subsystem shall provide a point-to-point wiring diagram for the DAC-to-amplifier paths, assigned amplifier interconnections, amplifier-to-relay phase-current leads and returns, and the TRIP, CLOSE, and 52A breaker-simulation circuits. The diagram shall identify endpoints, pin or terminal assignments, signal names, polarity, voltage and current requirements, and return connections.

11. Before energization, each assigned connection shall be checked against the wiring diagram for continuity, correct terminal assignment and polarity, and unintended connections. The verification results shall be recorded.

## Constraints

1.  The conditioning circuitry shall operate within the DAC80504RTER’s documented output-voltage, output-current, and capacitive-loading limits \[1\]. Excessive loading can alter the waveform or affect output stability.

2.  Filter and scaling component values shall be selected using the stated DAC range and midpoint, update rate, amplifier input impedance, and nominal reference swing. Changes to those interface values shall be reviewed with the affected subsystem owners because they can change the gain, filter response, or calibration. ±180 mV is the nominal full-scale command; any higher command shall require verification of the amplifier’s output capability.

3.  Active conditioning circuitry shall use a supply approved by the Power/Safety subsystem owner and remain within its allocated current capacity. The power design identifies nominal ±15 V amplifier rails and an auxiliary 5 V supply.

4.  Assigned conductors, connectors, and terminations shall be rated for the expected voltage, current, temperature, and installation conditions. Ratings shall be evaluated separately for the low-level analog paths, amplifier and relay current paths, and breaker-simulation circuits, using the confirmed interfaces for each.

5.  Signal returns shall follow the grounding plan agreed with the Power/Safety and Amplification subsystem owners. The wiring diagram shall show the intended relationship between the analog reference, amplifier supply common, current returns, and protective earth.

6.  The LTspice schematic made by the Amplification subsystem shall be used as a connection-topology reference. The buildable schematic shall use the amplifier component values and terminal assignments that have already been confirmed.

7.  Assigned wiring and interfaces shall undergo a documented review against the provisions of IEC 61010-1 identified as applicable by the team, in coordination with the Power/Safety subsystem owner \[2\]. The review shall record the provisions considered and any resulting changes.

8.  Procurement charged to the Signal Filtering and Component Wiring subsystem shall remain within \$105. The bill of materials shall distinguish items purchased under this allocation from items supplied by other subsystems.

9.  The subsystem shall retain calibration corrections, measurement uncertainty, and failed verification results. Test records shall distinguish commanded values from measured values.

# Overview of Proposed Solution

The Signal Filtering and Component Wiring subsystem uses three analog conditioning channels between the Texas Instruments DAC80504RTER and the Voltage and Current Amplification subsystem. The STM32 NUCLEO-G474RE generates the phase commands, and the DAC converts them to analog waveforms at 12,000 samples per second per channel. Each conditioning channel filters and scales one DAC waveform to produce a voltage command centered at 0 V for the corresponding phase-current amplifier.

The conditioning circuit uses one Texas Instruments OPA4197 quad operational amplifier \[3\] and one REF5025 precision voltage reference \[4\]. Three sections of the OPA4197 serve phases A, B, and C, and the REF5025 provides a shared 2.5 V reference. Each channel subtracts that reference from its DAC signal and scales the remaining waveform. The commanded DAC range of 0.5–4.5 V provides a ±2.0 V swing around the midpoint. With the nominal 10 kΩ amplifier input load connected, the conditioning circuit is designed for a gain magnitude of 0.090 V/V at 60 Hz, producing a nominal ±180 mV command. At the amplifier’s stated gain of 100 A/V, this corresponds to 18 A peak per phase.

Each channel uses a two-pole low-pass filter to attenuate the DAC sampling images near 12 kHz while preserving the commanded 60 Hz waveform. The same circuit and matched component values are used across all three channels to limit gain and phase differences. A nominal single-channel LTspice model was used to check the frequency response and the transient response to a change in commanded amplitude \[5\]. Bench testing will evaluate the assembled channels against the proposed targets of ±1% calibrated gain error, no more than 1° of channel-to-channel phase mismatch at 60 Hz, and at least 40 dB of attenuation from 11.94 to 12.06 kHz relative to 60 Hz.

Verification will proceed in two stages. First, each conditioning channel will be measured under the nominal amplifier input load to determine gain, phase shift, residual DC offset, and settling behavior. Any calibration corrections will be shared with the Control and DAC subsystem owner. Second, an integrated test will verify that the measured amplitude of the current injected into the relay enters the ±2% band within 16.67 ms of a command change and remains in band for at least one full 60 Hz cycle after settling, or longer if required by the test procedure. This measurement captures the combined effects of the DAC, conditioning circuit, amplifiers, and wiring.

The wiring drawings will document the three DAC-to-amplifier signal paths, the assigned amplifier interconnections, the (I_A), (I_B), and (I_C) leads and their returns, and the relay’s TRIP, CLOSE, and 52A breaker-simulation circuits. The existing amplifier LTspice schematic will serve as a topology reference; the buildable drawing will use the updated component values and terminal assignments confirmed by the Amplification subsystem owner. Low-level analog wiring will be routed away from mains, switching supply, and high-current conductors to reduce coupling. The phase-current leads and terminations will be selected for the intended test duty: 18 A peak for short tests and a provisional 1.0 s hold at 10.5 A RMS. The completed wiring will be checked for continuity, polarity, and unintended connections before energization.

The bill of materials will track the conditioning components and assigned wiring materials against the \$105 subsystem budget. Parts supplied by the Amplification and Power/Safety subsystems will be listed separately so that the assembly requirements are documented without double-counting costs.

# Interface with Other Subsystems

The Signal Filtering and Component Wiring subsystem provides the analog signal path from the DAC to the current amplifiers and the assigned wiring from the amplifiers to the SEL-351S relay. It also provides the wiring for the relay’s TRIP, CLOSE, and 52A breaker-simulation signals. These interfaces carry analog voltage references, injected phase currents, or discrete breaker signals. Calibration results and test requirements are shared between subsystem owners as design and test records.

## STM32 Control and DAC — Travis Mehaffey

The conditioning circuit receives three analog voltage references from the DAC80504RTER, one for each phase, along with the associated signal reference connection. The commanded DAC output range is 0.5–4.5 V, with 2.5 V representing zero commanded current. Each channel is updated at 12,000 samples per second, equivalent to 200 samples per cycle at 60 Hz.

The STM32-to-DAC digital interface remains within the Control and DAC subsystem. Phase assignments and connector pins will be recorded in the interconnection diagram. The Signal Filtering and Component Wiring subsystem will provide measured gain and residual offset values for each channel, along with any agreed calibration corrections for the waveform commands.

## Voltage and Current Amplification — Alexander Bussell

Each conditioning output connects to its corresponding amplifier input and signal return. Each phase amplifier presents a nominal 10 kΩ input impedance and has a nominal current gain magnitude of 100 A/V. The conditioning stage maps the DAC’s 2.5 V midpoint to nominal 0 V and scales the ±2.0 V swing to ±180 mV peak at the loaded amplifier input. The resulting nominal conditioning gain magnitude is 0.090 V/V at 60 Hz. The ±180 mV reference is the nominal full-scale command for 18 A peak per phase.

At the nominal amplifier gain, the following secondary current commands or settings correspond to these amplifier input values:

- Zero-current command: 0 A corresponds to 0 V.

- 51P1P pickup setting: 3.33 A RMS corresponds to 33.3 mV RMS.

- Sustained test design level: 10.5 A RMS corresponds to 105 mV RMS.

- Short-duration peak design level: 18 A peak corresponds to 180 mV peak.

These voltages will be verified at the loaded amplifier input and checked against the measured injected current. The Signal Filtering and Component Wiring subsystem will also document and assemble the assigned amplifier interconnections. An LTspice schematic provides the connection topology; the buildable wiring diagram will use the updated component values and terminal assignments from the Amplification subsystem.

## Safety, Enclosure, Main Power Distribution, and AC-to-DC Conversion — John Pacek

The power design provides nominal +15 V, 0 V, and −15 V connections for the amplifier stages and identifies an auxiliary 5 V supply for the control circuitry and fans. The Power/Safety subsystem also provides the mounting and routing provisions for the conditioning circuit and wiring.

The Power/Safety, Amplification, and Signal Filtering and Component Wiring owners will coordinate where the DAC reference, amplifier input reference, current returns, and protective earth connect. The interconnection diagram will document those relationships explicitly. The teams will also coordinate conductor and connector ratings, routing between low-level and power wiring, and which wiring materials each subsystem supplies.

## Relay Programming and Testing — Maddux Stone

The amplifier outputs and their associated returns carry the three injected phase currents to the SEL-351S (I_A), (I_B), and (I_C) inputs. The wiring diagram will identify the source and destination terminals and polarity for each phase and return. For residual ground tests, the 51G1P setting of 0.75 A RMS applies to the residual formed from the three phase currents. The Relay Programming and Testing subsystem will therefore specify the required three-phase current pattern for each residual test.

The Signal Filtering and Component Wiring subsystem will document and assemble three discrete breaker-simulation connections:

- **TRIP:** The SEL-351S sends a command to the breaker simulation interface to open the simulated breaker.

- **CLOSE:** The SEL-351S sends a command to the breaker simulation interface to close the simulated breaker.

- **52A:** The breaker simulation interface sends breaker-position feedback to the SEL-351S. The current relay settings assign this feedback to IN101.

The physical TRIP and CLOSE output assignments, interface voltage levels, terminal numbers, and return connections will be recorded after confirmation with the Relay Programming and Testing subsystem. Relay programming, test sequencing, and collection of relay records are handled outside the conditioning circuit.

# Buildable Schematic

The signal conditioning, filtering, and wiring schematics were drawn in KiCad \[6\].

![Signal conditioning schematic](assets/media/image1.png)

The buildable schematic for the circuit breaker wiring and the amplifier wiring still need to be made.

# BOM

<table style="width:100%;">
<colgroup>
<col style="width: 13%" />
<col style="width: 16%" />
<col style="width: 27%" />
<col style="width: 13%" />
<col style="width: 11%" />
<col style="width: 8%" />
<col style="width: 8%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Component</strong></th>
<th><strong>Manufacturer</strong></th>
<th><strong>Part Number</strong></th>
<th><strong>Distributor</strong></th>
<th><strong>Quantity</strong></th>
<th><strong>Unit Cost</strong></th>
<th><strong>Total</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>U1, Quad precision operational amplifier, SOIC-14</td>
<td>Texas Instruments</td>
<td>OPA4197IDR</td>
<td>DigiKey</td>
<td>1</td>
<td>$5.01</td>
<td>$5.01</td>
</tr>
<tr class="even">
<td>U3, 2.5 V reference, SOIC-8</td>
<td>Texas Instruments</td>
<td>REF5025IDR</td>
<td>DigiKey</td>
<td>1</td>
<td>$4.40</td>
<td>$4.40</td>
</tr>
<tr class="odd">
<td>R1-R3, R10-R12, 100 kΩ, ±1%, axial</td>
<td>YAGEO</td>
<td>MFP25SBBD52-100K</td>
<td>DigiKey</td>
<td>6</td>
<td>$0.65</td>
<td>$3.90</td>
</tr>
<tr class="even">
<td>R4-R9, 9.10 kΩ, ±0.1%, axial; proposed substitute for 9.15 kΩ</td>
<td>YAGEO</td>
<td>MFP-25BRD52-9K1</td>
<td>DigiKey</td>
<td>6</td>
<td>$0.63</td>
<td>$3.78</td>
</tr>
<tr class="odd">
<td>R13-R15, 100 Ω, ±1%, axial</td>
<td>YAGEO</td>
<td>MFR-25FBF52-100R</td>
<td>DigiKey</td>
<td>3</td>
<td>$0.10</td>
<td>$0.30</td>
</tr>
<tr class="even">
<td>C1-C6, 22 nF radial film, filter capacitors</td>
<td>WIMA</td>
<td><h1 id="mks2c022201a00jc00">MKS2C022201A00JC00</h1></td>
<td>DigiKey</td>
<td>6</td>
<td>$0.75</td>
<td>$4.50</td>
</tr>
<tr class="odd">
<td>C7-C9, 2.2 µF radial film, nonpolar output filter capacitors</td>
<td>WIMA</td>
<td>MKS2C042201K00MO00</td>
<td></td>
<td>3</td>
<td>≈$0.54</td>
<td>≈$1.62</td>
</tr>
<tr class="even">
<td>C10-C13, 1 µF radial X7R; candidate for REF5025 output and input</td>
<td>KEMET</td>
<td>C315C105K5R5TA</td>
<td></td>
<td>2</td>
<td>≈$0.39</td>
<td>≈$0.78</td>
</tr>
<tr class="odd">
<td>C11-C12, 100 nF, 50 V radial X7R, rail bypass</td>
<td>KEMET</td>
<td>C315C104K5R5TA</td>
<td>DigiKey</td>
<td>2</td>
<td>$0.84</td>
<td>$1.68</td>
</tr>
<tr class="even">
<td>U1 adapter, SOIC-14 breakout, six-pack</td>
<td>Adafruit</td>
<td>1210</td>
<td>DigiKey</td>
<td>1 Pack</td>
<td>$4.95</td>
<td>$4.95</td>
</tr>
<tr class="odd">
<td>U3 adapter, SOIC-8 breakout, six-pack</td>
<td>Adafruit</td>
<td>1212</td>
<td>DigiKey</td>
<td>1 Pack</td>
<td>$2.95</td>
<td>$2.95</td>
</tr>
<tr class="even">
<td>Assembly, 3 × 2 in perfboard</td>
<td>Vector Electronics</td>
<td>8029</td>
<td>DigiKey</td>
<td>3</td>
<td>$9.38</td>
<td>$28.14</td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td><strong>Total</strong></td>
<td>$62.01</td>
</tr>
</tbody>
</table>

# Analysis

The Signal Filtering and Component Wiring subsystem converts the three DAC outputs into low-level voltage commands for the phase-current amplifiers and provides the interconnections needed to deliver the resulting currents to the SEL-351S. The design was evaluated for voltage scaling, filter response, channel matching, transient behavior, wiring losses, and cost. Calculations and one-channel LTspice simulations support the nominal conditioning design. The assembled board and integrated relay test set will be used to verify component variation, injected-current accuracy, and the current harness under load.

## 1. Voltage Scaling and Zero-Current Reference

Each DAC channel produces a 60 Hz waveform centered at 2.5 V, with a commanded range of 0.5–4.5 V. The conditioning circuit must remove the 2.5 V offset and scale the remaining ±2.0 V swing to approximately ±180 mV at the amplifier input. The required loaded gain at 60 Hz is therefore

$\left| H(60Hz) \right| = \frac{0.180\ V}{2.0\ V} = 0.0900\ V/V$.

Three sections of the OPA4197 implement the difference amplifiers \[3\]. Each channel uses two 100 kΩ resistors and two 9.15 kΩ resistors with matched ratios. The REF5025 supplies the shared 2.5 V subtraction reference \[4\]. Before accounting for output loading and filtering, the nominal relationship is

$V_{OPA} = 0.0915(V_{DAC} - V_{REF})$.

The resistor ratio of 0.0915 is slightly higher than the required 0.0900 overall gain because the circuit must deliver the correct amplitude after the output filter and with the amplifier connected. The 100 Ω output resistor and nominal 10 kΩ amplifier input form a divider with a gain of 10,000/(10,000+100) = 0.9901. The two filter poles introduce a small additional reduction at 60 Hz. Together, these effects bring the calculated loaded gain to approximately 0.0900 V/V.

The 2.5 V reference sets the zero-current command, so the difference between the REF5025 output and the DAC’s actual midpoint appears as a residual output offset. Resistor-ratio mismatch and op-amp input offset also contribute. For example, a 1 mV DC error at the amplifier input corresponds to a nominal 0.10 A DC current command at the stated 100 A/V amplifier gain. Accordingly, the output of each assembled channel will be measured with its DAC commanded to midpoint and its nominal load connected. The allowable residual offset will be agreed with the Amplification subsystem owner, and any correction needed in the controller will be documented.

## 2. Frequency Response and Channel Matching

Each channel uses two low-pass poles. The first is formed by placing a 22 nF capacitor in parallel with each 9.15 kΩ resistor. These two capacitors create one pole in the nominal difference-amplifier transfer function while maintaining matched impedance ratios on the two input paths. The second pole is formed by the 100 Ω series output resistor and the 2.2 µF capacitor at the conditioned output. With the nominal 10 kΩ amplifier input connected, the calculated pole frequencies are

$f_{p1} = \frac{1}{2\pi(9.15\ k\Omega)(22\ nF)} \approx 791\ Hz$,

$f_{p2} = \frac{1}{2\pi(100\ \Omega||10\ k\Omega)(2.2\ \mu F)} \approx 731\ Hz$.

Both poles are above 60 Hz and below the first DAC sampling-image frequencies. At a 12 kHz update rate, the first images of a steady 60 Hz waveform occur at 11.94 kHz and 12.06 kHz. The nominal loaded response is:

| Frequency | Calculated Voltage Gain | Attenuation relative to 60 Hz |
|-----------|-------------------------|-------------------------------|
| 60 Hz     | -20.91 dB               | 0 dB                          |
| 11.94 kHz | -68.74 dB               | 47.83 dB                      |
| 12.06 kHz | -68.91 dB               | 48.00 dB                      |

The nominal response falls across this band, so the lower edge has the least attenuation. At that point, the calculation gives about 7.8 dB of margin over the proposed 40 dB target. The one-channel LTspice AC sweep was consistent with this response. The sweep was evaluated at the conditioned output after the 100 Ω resistor, with the nominal amplifier input load connected. This is the point where the power amplifier receives its command.

The nominal circuit also introduces approximately 9° of phase lag at 60 Hz. The proposed 1° phase requirement applies to the difference between channels, so a common lag on all three channels does not by itself violate that target. However, capacitor and resistor variation can shift the poles by different amounts on each channel. The final component tolerances will therefore be evaluated against both the ±1% calibrated gain target and the 1° channel-to-channel phase target. Bench measurements will compare all three loaded outputs against a common input reference.

![First frequency-response figure](assets/media/image2.png)

![Second frequency-response figure](assets/media/image3.png)

## 3. Transient Response and Injection Accuracy

The one-channel transient simulations evaluated a change in commanded amplitude using both a continuous sine wave and a sampled DAC waveform. The sampled source updated at 12,000 samples per second, holding each value for 83.33 µs. At 50 ms, a 60 Hz zero crossing, the commanded DAC amplitude increased from 0.5 V peak to 2.0 V peak about the 2.5 V midpoint. The filtered output transitioned from approximately ±45 mV to ±180 mV without visible ringing in the plotted response. This supports the nominal design’s ability to smooth the DAC steps while responding to an amplitude change.

The simulation checks the conditioning voltage into a nominal load. The integrated test must verify the actual current delivered to the relay, including the effects of amplifier gain, load, wiring, and measurement uncertainty. For a nonzero current command, the measured waveform amplitude must enter the ±2% band within 16.67 ms of the command change and remain there for at least one full 60 Hz cycle after entering the band. Verification will use a defined amplitude measurement method and a recorded command timestamp. The tolerance applies to the waveform amplitude, not to individual instantaneous samples of the sine wave.

The 18 A peak command is equivalent to approximately 12.73 A RMS for a sinusoidal current. This is only about 1% above the nominal 12.6 A RMS 50P1P pickup setting. At the low end of the ±2% current band, the actual current could be about 12.47 A RMS. The integrated test procedure must establish the needed pickup margin and confirm that the amplifier can deliver it within the approved operating limits.

![First transient-response plot](assets/media/image4.png)

![Second transient-response plot](assets/media/image5.png)

## 4. Power, Reference, and Load Effects

The OPA4197 uses the ±15 V rails to produce a conditioned voltage that swings above and below analog 0 V. A preliminary allocation of 10 mA per rail covers the quad op-amp stage, including all four powered channels. The REF5025 uses the auxiliary +5 V rail, with a separate 2 mA design allowance. The reference directly supplies the three reference-side resistor networks. Local bypass capacitors are included at the OPA4197 supply pins and at the REF5025 input, and the reference output has its own capacitor for stability \[3\], \[4\].

The analog return provides the common reference for the DAC, the REF5025, the conditioning outputs, and the amplifier command inputs. The relay injection current will have a designated return path so it does not flow through the low-level conditioning harness. This separation matters because voltage developed across a shared return impedance can appear at the amplifier input as an error in the command. The wiring drawing will identify where the returns connect under the approved grounding plan. During integration, the conditioned output will be checked with the amplifier operating to determine whether supply switching or current injection adds measurable noise or offset. The team will also verify that injection is inhibited until the DAC midpoint, reference, and amplifier supplies are established.

## 5. Amplifier-to-Relay and Breaker-Simulation Wiring

The three phase currents will be carried by a direct harness from the combined amplifier phase outputs to the SEL-351S current inputs, with the designated return paths shown explicitly. The harness eliminates an intermediate terminal strip and keeps relay injection current off the conditioning perfboard. The wiring and terminations will be evaluated for 18 A peak short-duration tests and the provisional 10.5 A RMS, 1.0 s test point. The final evaluation will incorporate the actual current profile, including longer holds at lower current and repeated injections.

The relevant conductor resistance is the resistance of the complete current loop, including the outgoing conductor, return path, and terminations. For a loop resistance $R_{loop}$,

$V_{drop,peak} = I_{peak}R_{loop}$, $P_{loss} = I_{RMS}^{2}R_{loop}$.

The breaker-simulation wiring will be documented separately from the current harness. TRIP and CLOSE carry commands from the SEL-351S to the breaker simulator, and 52A returns breaker-position feedback to the input assigned to IN101. Correct operation depends on the confirmed physical terminals, contact configuration, interface supply, and return paths. Verification will first check continuity, polarity, and unintended connections against the wiring drawings. A functional check will then confirm that TRIP and CLOSE produce the intended simulated breaker state and that the relay sees the corresponding 52A feedback. The wiring and interfaces will be reviewed with the Power/Safety subsystem against the applicable provisions of IEC 61010-1 identified by the team \[2\].

## 6. Construction Method and Cost

The conditioning circuit will use the Vector 8029 perfboard with SOIC-to-DIP adapters for the OPA4197 and REF5025. One quad op-amp package and one shared reference serve all three channels, reducing part count. The build separates the low-level conditioning assembly from the power amplifier wiring and uses a direct relay-current harness to reduce material costs and the number of terminations.

The calculations and LTspice results support proceeding with the nominal conditioning design: it provides approximately 0.090 V/V loaded gain at 60 Hz, has about 7.8 dB of nominal margin against the proposed sampling-image attenuation target, and responds to the simulated DAC amplitude step without visible ringing. Final acceptance depends on measurements of the three assembled channels, the actual relay current and settling time, and the assembled harness and breaker-simulation interfaces.

# References

\[1\] Texas Instruments, “DACx0504 Quad, 16-, 14-, 12-bit, SPI voltage output DACs with internal reference,” datasheet. \[Online\]. Available: <https://www.ti.com/lit/ds/symlink/dac80504.pdf>.

\[2\] International Electrotechnical Commission, “IEC 61010-1:2010—Safety requirements for electrical equipment for measurement, control, and laboratory use—Part 1: General requirements.” \[Online\]. Available: [IEC 61010-1:2010 \| IEC](https://webstore.iec.ch/en/publication/4279).

\[3\] Texas Instruments, “OPAx197 36-V, Precision, Rail-to-Rail Input/Output, Low Offset Voltage, Operational Amplifiers,” datasheet, rev. C. \[Online\]. Available: [OPA4197 datasheet](https://www.ti.com/lit/ds/symlink/opa4197.pdf).

\[4\] Texas Instruments, “REF50xx Low-Noise, Very Low Drift, Wide VIN Precision Voltage Reference,” datasheet, rev. O. \[Online\]. Available: [REF50xx datasheet](https://www.ti.com/lit/ds/symlink/ref50e.pdf).

\[5\] Analog Devices, *LTspice*, ver. \[version used\], circuit simulation software. \[Online\]. Available: [LTspice \| Analog Devices](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html)

\[6\] KiCad Project, *KiCad*, ver. \[version used\], electronic design automation software. \[Online\]. Available: [KiCad - Schematic Capture & PCB Design Software](https://www.kicad.org/)

### AI Use Statement

AI was used for research, document flow, document review, and references formatting.
