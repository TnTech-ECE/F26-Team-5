# <div align="center"> Safety, Enclosure, Main Power Distribution, and AC-to-DC Conversion</h1>
<div align="center"> John Pacek
<div align="center">Department of Electrical and Computer Engineering <br>
Tennessee Technological University
<div align="left">

## 1. Function of Subsystem

The Safety, Enclosure, Main Power Distribution, and AC-to-DC Conversion subsystem provides the electrical power, physical protection, and thermal management required for the Power System Distribution Relay Coordination and Testing (PSDRCT) system [1].

The subsystem shall:

- Convert 120 VAC input power into the DC voltage rails required by the amplifier and control circuitry.
- Distribute electrical power through appropriately rated conductors and distribution blocks.
- Provide overcurrent protection for individual amplifier output branches.
- House, secure, and protect the internal components while maintaining accessibility for maintenance.
- Provide adequate cooling during normal and high-demand operating conditions.
- Provide a manual master shutdown control and maintain protective-earth connections.

## 2. Specifications and Constraints

The subsystem shall satisfy the following specifications and constraints:

| Parameter | Specification |
| --- | --- |
| AC input | 120 VAC, 60 Hz |
| Main DC outputs | +15 VDC, common, −15 VDC |
| Power supplies | Two MEAN WELL LRS-600-15 [2] |
| Individual supply capacity | 15 VDC, 40 A, 600 W [2] |
| Auxiliary DC supply | 5 VDC |
| Main distribution wiring | 8 AWG stranded OFC |
| Amplifier branch wiring | 10 AWG stranded OFC |
| Distribution blocks | 150 A rated |
| Amplifier output fuses | Nine 6 A ceramic cartridge fuses [3] |
| Enclosure material | PETG |
| Enclosure dimensions | Approximately 19 × 10 × 8 inches |
| Cooling | Two 35 CFM, 5 VDC fans [4] |
| Master shutdown switch | NKK S31T, 3PST [5] |
| Sustained phase output | 3.33 A RMS [1] |
| Maximum phase output | 18 A peak [1] |
| Maximum peak current injection duration | Approximately 25 ms |
| Intended service life | 20 years |
| Project budget | $1,000 [1] |

The following additional constraints apply:

- Conductors, terminals, and protective devices shall operate within their applicable electrical and thermal ratings [6], [7].
- Required protective-earth connections shall remain continuously connected [6].
- Hazardous-voltage terminals shall be guarded, and AC cable entries shall provide abrasion protection and strain relief [6].
- The enclosure shall maintain acceptable operating temperatures and allow individual components to be replaced.
- The design shall consider applicable requirements of IEC 61010-1 and relevant conductor ampacity guidance from the NEC [6]-[8].
- Component selection and fabrication shall remain within the allocated subsystem budget.

| Constraint or requirement | Design implication | Planned verification |
| --- | --- | --- |
| AC input is nominal 120 VAC, 60 Hz. | Both supplies and the master switch must be suitable for the available branch circuit. | Measure input voltage and current under the maximum intended test duty cycle; verify branch-circuit and component ratings. |
| DC output must provide nominal +15 V, common, and −15 V. | Two isolated-output supplies are connected in series; each supply is adjusted and checked independently. | Verify output-to-frame isolation and rail voltages before connecting amplifier loads; then test under representative loading. |
| Series-connected supply path is limited to 40 A. | The series connection does not add the current ratings of the two supplies. | Measure supply and rail currents during maximum intended operation. |
| AC wiring must remain mechanically protected and strain-relieved. | Cable entries require smooth protection and secure cord anchorage. | Inspect cable entry and anchorage, then perform the applicable mechanical checks. |
| Accessible conductive parts must remain protectively grounded. | Both power-supply frames and any other accessible conductive parts requiring bonding must have a defined PE connection. | Inspect the PE path and perform a protective continuity test. |
| Total subsystem cost must remain within the approved project budget. | Component substitutions and enclosure choices must be tracked against the $1,000 project limit. | Maintain an itemized BOM with current prices and a running total. |

## 3. Overview of Proposed Solution

### 3.1 AC Input and Power Supply Configuration

Two MEAN WELL LRS-600-15 switching power supplies are used to establish the bipolar DC supply required by the amplifier circuitry. Each supply provides a nominal output of 15 VDC at 40 A, with a rated output power of 600 W [2].

The outputs are connected in series, with the junction between the two supplies establishing the 0 VDC common reference. The remaining terminals provide the +15 VDC and −15 VDC rails.

Following concerns regarding output-to-ground isolation, the datasheet was reviewed, Conard Murray was consulted, and a MEAN WELL technical support engineer confirmed that the outputs are floating and that series operation is theoretically possible. These findings support the proposed configuration. The assembled circuit will be verified before connecting the amplifier loads [2],[9].

Each supply retains its individual 40 A rating. Actual rail loading depends on the amplifier circuitry and current-return paths [2].

Two 16/3 extension cords provide 120 VAC input power. Each line conductor passes through a separate pole of the NKK S31T master switch [5]. Neutral and protective-earth connections remain uninterrupted. Combined AC input loading must remain within the available branch-circuit rating [7].

### 3.2 DC Power Distribution and Wiring

Two 150 A power distribution block kits provide four electrically separate busbars. Three busbars distribute the positive, negative, and common DC connections, while the fourth is retained as a spare [10].

The main power connections utilize 8 AWG stranded oxygen-free copper wire, while individual amplifier connections utilize 10 AWG stranded oxygen-free copper wire. Both wire selections have specified insulation ratings of 600 V and 105°C. Internal wiring lengths are limited to approximately one foot wherever practical to minimize voltage drop and power losses [10].

Nine 6 A Littelfuse 0234006.MXP ceramic cartridge fuses provide individual amplifier output-branch protection. Their installation allows an individual output branch to be interrupted without directly disconnecting the remaining branches [3].

A separate 5 VDC converter supplies the cooling fans and microcontroller circuitry. This converter is being provided by the subsystem lead at no procurement cost to the project. Its suitability will be verified against the combined connected load.

### 3.3 Enclosure Construction

The electrical components are housed within a custom 3D-printed PETG enclosure measuring approximately 19 × 10 × 8 inches.

A commercially manufactured metal enclosure was initially considered but exceeded the available budget for the required dimensions [1]. Following a recommendation from Capstone teaching assistant Owen O'Connor, the team selected a custom 3D-printed enclosure.

SUNLU High Speed PETG was selected following consultation with the university's iMaker Space facilitator based on its durability, heat resistance, dimensional stability, and ease of fabrication. The referenced PETG technical data reports a heat-deflection temperature of approximately 70°C. Ordinary PETG is combustible and is not assumed to provide flame-retardant protection.

The enclosure incorporates mounting provisions, ventilation openings, cable-entry protection, and access for component maintenance and replacement. Thermal performance and applicable electrical-enclosure safety requirements will be evaluated before operation.

### 3.4 Cooling and Thermal Management

Two Orion OD8025-05HB axial cooling fans are mounted on the same enclosure panel and configured as exhaust fans [4]. Ventilation openings on the opposite side provide an intake path.

Each fan operates at 5 VDC, draws a nominal current of 0.28 A, and provides a nominal free-air airflow of 35 CFM. The combined nominal airflow is 70 CFM, and the combined rated fan current is 0.56 A [4].

Two Gardtec SC80-W2 fan guards prevent accidental contact with the fan blades [12].

A single fan may have provided sufficient cooling during normal operation; however, both fans are anticipated to be necessary during high-demand operation. These operating conditions will be verified through thermal testing.

### 3.5 Master Shutdown Switch

The NKK S31T is a three-pole, single-throw maintained toggle switch used to disconnect AC input power from both main DC power supplies simultaneously. Two poles independently interrupt the respective AC line conductors, while the third pole remains unused [5].

The switch is rated for 20 A resistive loads and 10 A inductive loads at 125 VAC. The manufacturer specifies a mechanical endurance of 50,000 operations [5].

Since each switch pole carries the current of only one power supply instead of adding together on one pole, the switch will operate within its rated limits.

The switch is mounted externally for convenient operator access, while its electrical terminals remain guarded inside the enclosure.

## 4. Interface with Other Subsystems

This subsystem provides the electrical and mechanical infrastructure required by the other project subsystems.

**Voltage and Current Amplification - Alexander Bussell**

The power distribution system provides the +15 VDC, 0 VDC, and −15 VDC rails required by the nine OPA541AP amplifier circuits. The 8 AWG conductors connect the power supplies to the distribution buses, and the 10 AWG conductors provide individual amplifier branch connections. The amplifier output branches pass through individual 6 A fuses before connecting to their respective loads [1], [13].

**Signal Filtering and Component Wiring - Hadyn Simmons**

The enclosure and DC distribution system provide the physical space and power infrastructure needed for the conditioning circuitry and downstream interconnections. Wiring routes and component placement must accommodate the signal-conditioning circuitry while maintaining separation and organization between power and signal connections [1].

**STM32 Control and DAC - Travis Mehaffey**

The enclosure provides mounting space and cable routing for the control and digital-to-analog conversion circuitry. The power distribution subsystem establishes the physical infrastructure needed to integrate the control subsystem with the amplifier and signal-conditioning stages. The 5 VDC required for operating this system will be provided by the AC-to-DC converter. Any additional low-voltage power requirements for the control electronics must be accommodated by their designated supply circuitry [1].

**SEL-351S Programming and Testing - Maddux Stone**

The power subsystem supports the amplifier hardware used to generate the current-injection signals required for relay testing. The enclosure and protection arrangements help provide a stable and organized platform for integrating the test equipment with the SEL-351S relay [1], [14].

## 5. 3D Model of Custom Mechanical Components

The custom PETG enclosure measures approximately 19 × 10 × 8 inches and incorporates mounting provisions for the power supplies, distribution blocks, cooling fans, master shutdown switch, and associated components.

The enclosure is designed to provide organized component placement, directed airflow, short wiring distances, and accessibility for maintenance.

![Enclosure assembly.](../Documentation/Inserts/figure-1-enclosure-assembly.jpg)

*Figure 1: Enclosure assembly.*

![Enclosure box.](../Documentation/Inserts/figure-2-enclosure-box.jpg)

*Figure 2: Enclosure box.*

![Enclosure lid.](../Documentation/Inserts/figure-3-enclosure-lid.jpg)

*Figure 3: Enclosure lid.*

## 6. Buildable Schematic

The subsystem electrical schematic illustrates the AC input connections, master shutdown switch, bipolar power supply configuration, DC distribution blocks, auxiliary 5 VDC supply, protective-earth connections, and amplifier interfaces.

![Electrical schematic for power distribution subsystem.](../Documentation/Inserts/figure-4-electrical-schematic.jpg)

*Figure 4: Electrical schematic for power distribution subsystem.*

## 7. PCB Layout

No custom printed circuit board is required for this subsystem. Power distribution is implemented using commercial distribution blocks, conductors, and fuse holders. Any custom PCB developed by another subsystem for amplifier interconnections is outside the scope of this subsystem and will be documented by its responsible subsystem lead.

## 8. Bill of Materials

The following table identifies the components required for the construction of the subsystem. Pricing and quantities are based on the updated subsystem budget spreadsheet [10].

| Component | Manufacturer | Part number | Distributor | Qty. | Unit cost | Total |
| --- | --- | --- | --- | --- | --- | --- |
| 150 A busbar kit | Unspecified | B0FX9LFDT9 | Amazon | 2 | $11.98 | $23.96 |
| 8 AWG OFC wire | Unspecified | B0GW2X39BH | Amazon | 1 | $17.59 | $17.59 |
| 10 AWG OFC wire | Unspecified | B0GW2W1B6F | Amazon | 1 | $20.59 | $20.59 |
| 15 V, 40 A power supply | MEAN WELL | LRS-600-15 | Mouser | 2 | $61.60 | $123.20 |
| Fuse holder | Schurter | 0031.8201.G [15] | Mouser | 10 | $1.09 | $10.90 |
| 6 A ceramic fuse | Littelfuse | 0234006.MXP | DigiKey | 20 | $1.19 | $23.80 |
| PETG filament, 5 kg | SUNLU | B0FGPBSS1N | Amazon | 2 | $55.99 | $111.98 |
| 16/3 extension cord, 6 ft | Unspecified | B0F3D7VT7N | Amazon | 2 | $5.99 | $11.98 |
| M4 hardware assortment | Glarks | B0B29227VQ | Amazon | 1 | $16.98 | $16.98 |
| 80 mm cooling fan | Orion Fans | OD8025-05HB | DigiKey | 2 | $13.75 | $27.50 |
| Fan guard | Gardtec | SC80-W2 | DigiKey | 2 | $0.60 | $1.20 |
| Master toggle switch | NKK Switches | S31T | DigiKey | 1 | $25.64 | $25.64 |
| 8-inch zip ties | Unspecified | B09PJ8L58G | Amazon | 1 | $3.99 | $3.99 |
| 5 VDC converter | TBD | TBD | Team-provided | 1 | $0.00 | $0.00 |
|  |  |  |  |  | Total | $419.31 |

Subsystem minimum budget previously allocated: **$492.54** [1]

Current estimated cost: **$419.31**

Remaining: **$73.23**

**85.13% of allocated budget committed.**

The estimated procurement cost is $419.31, leaving $73.23 available within the allocated subsystem budget. The custom PETG enclosure and team-provided 5 VDC converter contribute to maintaining the subsystem within budget. Replacement fuses and an additional fuse holder are included to support future testing and maintenance.

## 9. Analysis

### 9.1 DC Supply Configuration

Each MEAN WELL LRS-600-15 power supply provides a rated output power of [2]:

$$
P=VI=(15)(40)=600\ W
$$

For balanced three-phase current injection, the instantaneous phase currents are:

$$
i_A=I_{pk}\cos(\theta)
$$

$$
i_B=I_{pk}\cos(\theta-120^\circ)
$$

$$
i_C=I_{pk}\cos(\theta+120^\circ)
$$

The combined absolute phase current is:

$$
i_{total}=|i_A|+|i_B|+|i_C|
$$

![Theoretical three-phase current waveforms and combined absolute current.](../Documentation/Inserts/figure-5-current-waveforms.png)

*Figure 5: Theoretical three-phase current waveforms and combined absolute current.*

The minimum, maximum, and average combined currents are: 31.2A, 36.1A, and 34.4A respectively. The percent utilization of rated current that minimum, maximum, and average combined currents are: 78.00%, 90.25%, and 86.00% respectively. Thus at maximum operation, the draw on the power supplies will not exceed current ratings [2].

The selected power supplies provide the required nominal ±15 VDC rails. The balanced three-phase analysis establishes the aggregate amplifier output current. Actual loading of each supply will depend on the amplifier configuration, phase relationships, current-return paths, and internal losses. Individual rail currents will be verified experimentally.

### 9.2 DC Wiring Voltage Drop

The resistance of a copper conductor can be used to estimate voltage drop over the short internal wiring distances.

The voltage drop is calculated using:

$$
V_{drop}=I(2LR\prime)
$$

$$
P_{loss}=I^2(2LR\prime)
$$

Where L is the one-way conductor length and R’ is the conductor resistance per unit length.

Assuming a one-foot conductor length and standard copper resistance values at 20°C [16]:

| Parameter | Main wiring | Branch wiring |
| --- | --- | --- |
| Wire gauge | 8 AWG | 10 AWG |
| Analysis current | 40 A | 6 A |
| Resistance per foot | 0.628 mΩ | 0.999 mΩ |
| Voltage drop | 0.0502 V | 0.0120 V |
| Power loss | 2.01 W | 0.072 W |

Copper conductor ampacity reference values from NEC Table 310.15(B)(16) are below [7]:

| Wire gauge | 60°C | 75°C | 90°C |
| --- | --- | --- | --- |
| 8 AWG | 40 A | 50 A | 55 A |
| 10 AWG | 30 A | 35 A | 40 A |

The selected wire gauges provide low calculated voltage drops over the intended wiring distances. Final current-carrying suitability depends on installation conditions, terminal ratings, temperature, applicable correction factors, and the actual branch currents. The NEC values are used as an engineering reference for conductor selection [7].

### 9.3 Fuse and Output-Branch Protection

Nine Littelfuse 0234006.MXP 6 A ceramic cartridge fuses provide individual amplifier output-branch protection [3].

With three parallel amplifiers per phase, as established in the Conceptual Design [1], [13], ideal current sharing at maximum output requires:

$$
I_{amplifier,pk}=\frac{18}{3}=6\ A
$$

The selected fuses correspond to the nominal peak output current of each amplifier. These fuses protect the individual output branches and do not directly provide overcurrent protection for the upstream DC distribution wiring as the power supplies have native internal overcurrent protection [2].

### 9.4 Thermal Management Analysis

The theoretical heat-removal capacity of forced airflow is calculated using the sensible heat-transfer relationship [17]:

$$
P_{air}=\rho C_p V_{dot}\Delta T
$$

Where:

- Air density: $\rho=1.2\ kg/m^3$
- Specific heat: $C_p=1005\ J/(kg\cdot{}^\circ C)$
- Airflow: $V_{dot}$
- Air temperature rise: $\Delta T=10^\circ C$

| Cooling configuration | Nominal airflow [4] | Ideal heat removal |
| --- | --- | --- |
| Single fan | 35 CFM | 199 W |
| Dual fans | 70 CFM | 398 W |

These values represent idealized heat-removal estimates using nominal free-air airflow. Actual performance will depend on enclosure restrictions, internal component placement, and fan operating conditions.

Two fans were selected to provide additional cooling capacity during high-demand operation and potential cooling redundancy during normal operation.

### 9.5 Master Shutdown Switch Analysis

The NKK S31T master shutdown switch has the following manufacturer specifications [5]:

| Parameter | Rating |
| --- | --- |
| Resistive load at 125 VAC | 20 A |
| Inductive load at 125 VAC | 10 A |
| Mechanical endurance | 50,000 operations |
| Resistive electrical endurance | 25,000 operations |
| Inductive electrical endurance | 6,000 operations |

The MEAN WELL power supplies have a typical input current of 12 A at 115 VAC. Each switch pole independently controls one power supply [2].

For an anticipated service life of 20 years, 200 operating days per year, and two complete ON/OFF cycles per day:

$$
N=20(200)(2)(2)=16,000
$$

Assuming each switching transition constitutes one operation, the anticipated usage is below the mechanical endurance rating. Actual electrical endurance remains dependent on the load characteristics.

### 9.6 Statistical Analysis Plan

Statistical analysis will be conducted during experimental testing to evaluate the performance, repeatability, and safety of the power distribution and enclosure subsystem [18]. Measurements will be collected under representative operating conditions to verify DC voltage regulation, power supply loading, thermal performance, and shutdown response.

The following operating conditions will be evaluated:

| Operating condition | Phase output current | Duration |
| --- | --- | --- |
| Idle | 0 A | Steady state |
| Normal operation | 3.33 A RMS per phase | Continuous |
| High-demand operation | Up to 18 A peak per phase | Approximately 25 ms |

Balanced three-phase, phase-to-phase, and phase-to-ground configurations will be evaluated where applicable [1]. The maximum allowable repetition rate of high-current injections will be established through electrical and thermal testing.

#### 9.6.1 Statistical Methods

Experimental measurements will be collected during Capstone II to evaluate voltage regulation, current capacity, thermal performance, and shutdown response.

The sample mean, standard deviation, and 95% confidence interval will be calculated using established statistical methods [19]:

$$
x_{bar}=\frac{\sum x_i}{n}
$$

$$
s=\sqrt{\frac{\sum(x_i-x_{bar})^2}{n-1}}
$$

$$
CI_{95\%}=x_{bar}\pm t_{0.975,n-1}\frac{s}{\sqrt{n}}
$$

Sample sizes are estimated using the normal approximation for a specified confidence interval and margin of error [19]:

$$
n\approx\left(\frac{1.96\sigma}{E}\right)^2
$$

Where $\sigma$ is the estimated standard deviation and E is the desired margin of error.

| Measurement | Preliminary acceptance criterion | Instrument | Sample size and justification |
| --- | --- | --- | --- |
| DC rail voltage | ±15 V within ±1% at steady state [2] | DMM and oscilloscope | 20 trials; estimated σ = 50 mV, E = 25 mV |
| DC supply current | Within applicable 40 A supply rating [2] | DMM and oscilloscope | 20 trials; estimated σ = 1 A, E = 0.5 A |
| Thermal performance | PETG ≤ 50°C; fan environment target ≤ 40°C [4]; components within applicable thermal limits | Thermometer | 10 trials; estimated σ = 2°C, E = 1.5°C |
| Commanded shutdown | Current injection disabled within 100 ms [1] | Oscilloscope | 60 trials; zero failures gives a one-sided 95% upper failure probability bound of 4.87% [19] |

Voltage and current measurements will be conducted under idle, normal, and high-demand conditions, including applicable phase configurations. Thermal measurements will evaluate both dual-fan and individual single-fan operation at normal load, and dual-fan operation at high demand. If performed, single-fan tests will be monitored and stopped before applicable thermal limits are exceeded.

Minimum and maximum measurements, statistical variability, and instrument uncertainty will be reported. The assumed standard deviations are preliminary planning estimates and will be refined using pilot measurements before formal verification.

The results will determine whether the selected power supplies, cooling system, and protection arrangements satisfy the applicable design requirements.s

### 9.7 Component Reliability Analysis

The subsystem is designed for an anticipated service life of 20 years, with individual component replacement permitted.

| Operating assumption | Value |
| --- | --- |
| Service life | 20 years |
| Operating hours per day | 5 |
| Operating days per year | 200 |
| Lifetime operating hours | 20,000 |
| Ambient temperature | 25°C |
| Target reliability | 95% |

Manufacturer reliability specifications for the selected components are:

| Component | Reliability specification |
| --- | --- |
| MEAN WELL LRS-600-15 | MTBF: 1,533,400 hours (Telcordia SR-332) [2] |
| MEAN WELL LRS-600-15 | MTBF: 301,700 hours (MIL-HDBK-217F) [2] |
| Orion OD8025-05HB | L10 life: 60,000 hours at 40°C [4] |

Assuming independent failures and an exponential lifetime distribution, component reliability is calculated using the constant failure-rate model [19]:

$$
R(t)=e^{-\lambda t}
$$

For the power supplies:

$$
\lambda_{PSU}=\frac{1}{MTBF}
$$

For the cooling fans:

$$
\lambda_{fan}=\frac{-ln(0.90)}{60,000}
$$

Both power supplies are required during operation. A single cooling fan is anticipated to be sufficient during normal operation, while both fans are anticipated to be required during high-demand operation.

$$
R_{PSU}=e^{-2\lambda_{PSU}t}
$$

$$
R_{normal}=R_{PSU}\left[1-\left(1-R_{fan}\right)^2\right]
$$

$$
R_{high}=R_{PSU}R_{fan}^2
$$

The calculated reliability values after 20,000 operating hours are:

| Configuration | Predicted reliability |
| --- | --- |
| Both power supplies — Telcordia | 97.43% |
| Both power supplies — MIL-HDBK | 87.58% |
| Individual cooling fan | 96.55% |
| Cooling — normal operation | 99.88% |
| Cooling — high demand | 93.22% |
| Combined normal — Telcordia | 97.31% |
| Combined high demand — Telcordia | 90.82% |
| Combined normal — MIL-HDBK | 87.48% |
| Combined high demand — MIL-HDBK | 81.64% |

The probability analysis supports retaining two cooling fans, increasing predicted normal-operation cooling reliability from 96.55% to 99.88%, provided single-fan cooling is verified.

Because several configurations fall below the 95% reliability objective, the enclosure will permit individual replacement of the power supplies, fans, and master switch to support long-term serviceability.

Components without available failure-rate information are excluded from the numerical model, including the shared 5 VDC converter. The calculated results therefore represent partial subsystem reliability without component replacement, rather than complete system reliability or repairable-system availability.

## 10. References

[1] Tennessee Technological University ECE Capstone Team 5, “Power System Distribution Relay Coordination and Testing—Conceptual Design,” midterm design report, Tennessee Technological University, Cookeville, TN, USA, Fall 2026.

[2] MEAN WELL Enterprises Co., Ltd., “LRS-600 series: 600 W single output switching power supply,” technical datasheet, Sep. 12, 2025. Accessed: Nov. 27, 2026. [Online]. Available: https://www.meanwell.com/Upload/PDF/LRS-600/LRS-600-SPEC.PDF

[3] Littelfuse, Inc., “234 series: 5 × 20 mm medium-acting axial lead and cartridge fuses,” technical datasheet. Accessed: Nov. 27, 2026. [Online]. Available: https://www.digikey.com/en/products/detail/littelfuse-inc/0234006-MXP/778084

[4] Orion Fans, “OD8025 series: 80 × 25 mm DC fans,” technical datasheet. Accessed: Nov. 27, 2026. [Online]. Available: https://media.digikey.com/pdf/Data%20Sheets/Orion%20Fans%20PDFs/OD8025_Rev_Dec_2007.pdf

[5] NKK Switches, “Series S: Medium capacity standard size toggles,” technical datasheet, pp. A111–A114. Accessed: Nov. 27, 2026. [Online]. Available: https://www.nkkswitches.com/pdf/stoggleslowcap.pdf

[6] International Electrotechnical Commission, Safety Requirements for Electrical Equipment for Measurement, Control, and Laboratory Use—Part 1: General Requirements, IEC 61010-1:2010+AMD1:2016, ed. 3.1, 2017. [Online]. Available: https://webstore.iec.ch/en/publication/59769

[7] National Fire Protection Association, National Electrical Code, NFPA 70, 2017 ed., Quincy, MA, USA, 2017, Table 310.15(B)(16) and Sec. 110.14(C).

[8] Occupational Safety and Health Administration, “General,” 29 CFR 1910.303, U.S. Department of Labor. Accessed: Nov. 27, 2026. [Online]. Available: https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.303

[9] MEAN WELL Technical Support, correspondence regarding LRS-600-15 floating outputs and series-connected operation, private communication, Nov. 19, 2026.

[10] J. Pacek, “John-Subsystem-Budget.xlsx,” Power System Distribution Relay Coordination and Testing, Team 5, Tennessee Technological University, unpublished project budget spreadsheet, Nov. 2026.

[11] SUNLU, “High Speed Matte PETG,” technical data sheet, document SL-TE-WI-062, ver. A/1. Accessed: Nov. 27, 2026. [Online]. Available: https://media.sunlu.com/prod/20260330/ccf53a55-5b58-49fa-b1d9-08f94c0a4b28.pdf

[12] Gardtec, Inc., “SC80-W2: 80 mm fan finger guard,” product specifications, DigiKey. Accessed: Nov. 27, 2026. [Online]. Available: https://www.digikey.com/en/products/detail/gardtec-incorporated/SC80-W2/9654030

[13] Texas Instruments, “OPA541 high power monolithic operational amplifier,” technical datasheet, rev. B. Accessed: Nov. 27, 2026. [Online]. Available: https://www.ti.com/lit/ds/symlink/opa541.pdf

[14] Schweitzer Engineering Laboratories, Inc., “SEL-351S protection system,” product documentation. Accessed: Nov. 27, 2026. [Online]. Available: https://selinc.com/products/351S/

[15] SCHURTER, Inc., “OGN: Fuseholder blocks and clips for 5 × 20 mm fuses,” technical datasheet. Accessed: Nov. 27, 2026. [Online]. Available: https://www.schurter.com/en/datasheet/typ_ogn.pdf

[16] National Bureau of Standards, Copper Wire Tables, NBS Handbook 100. Washington, DC, USA: U.S. Government Printing Office, 1966. [Online]. Available: https://nvlpubs.nist.gov/nistpubs/Legacy/HB/nbshandbook100.pdf

[17] The Engineering ToolBox, “Sensible heat flow.” Accessed: Nov. 27, 2026. [Online]. Available: https://www.engineeringtoolbox.com/sensible-heat-flow-d_702.html

[18] Tennessee Technological University, Department of Electrical and Computer Engineering, Capstone Design Handbook 2026, Cookeville, TN, USA, 2026, pp. 22–23, 29.

[19] National Institute of Standards and Technology and SEMATECH, NIST/SEMATECH e-Handbook of Statistical Methods, NIST Handbook 151, 2002, updated Apr. 2012, doi: 10.18434/M32189. Accessed: Nov. 27, 2026. [Online]. Available: https://www.itl.nist.gov/div898/handbook/

**AI Use Statement:** AI was used for flow, formatting, research, and verification in the creation of this document.
