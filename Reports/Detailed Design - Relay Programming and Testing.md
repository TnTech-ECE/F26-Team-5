# <div align="center"> SEL 351S Protective Relay Training Midterm Design Document
#### <div align="center"> John Pacek, Alexander Bussell, Hadyn Simmons, Travis Mehaffy, Maddux Stone
<div align="center"> Department of Electrical and Computer Engineering <br>
Tennessee Technological University
<div align="left">

<h1 style="font-size:40px;">Relay Programming and Testing Subsystem Detailed Design</h1>

# Function of the Subsystem

The Relay Programming and Testing subsystem is responsible for configuring the SEL-351S protective relay, determining the appropriate test parameters from its programmed settings, and evaluating its response to simulated electrical fault conditions. This subsystem establishes the testing procedures necessary to verify the relay's protection and control functions while providing a reference for validating the performance of the custom current-injection test set. [1], [9]

The subsystem evaluates two relay settings groups and their associated protection functions, including instantaneous phase overcurrent (ANSI 50), phase and residual-ground time overcurrent (ANSI 51), automatic reclosing (ANSI 79), and Hot Line Tag (HLT) operation. The relay settings are analyzed to determine the required current magnitudes, phase relationships, injection durations, and expected operating times for each test. These parameters are used to develop repeatable testing procedures that verify whether the relay operates according to its programmed protection settings and control logic. [1], [3], [9]

The OMICRON CMC 256-3 serves as the reference testing equipment for the subsystem. Test conditions developed from the SEL-351S settings will first be applied using the OMICRON to establish reference measurements of relay operation. These measurements will include overcurrent pickup behavior, trip operating times, and applicable reclosing sequences. The same test conditions will then be reproduced using the custom current-injection test set, allowing the resulting relay responses to be compared against the OMICRON reference measurements. This comparison will be used to evaluate the accuracy and reliability of the custom test set within its intended operating range. [9]

The subsystem interfaces with the STM32 Microcontroller Control and DAC subsystem by providing the parameters required to generate the appropriate test waveforms and operating sequences. These parameters include the selected test function, current magnitudes, phase angles, test durations, and expected relay responses. The Relay Programming and Testing subsystem is also responsible for organizing the resulting measurements and determining whether the observed relay behavior satisfies the established testing criteria. Through this process, the subsystem supports the overall project objective of developing a cost-effective and repeatable method for testing selected SEL-351S protective relay functions.

# Specifications and Constraints

The Relay Programming and Testing subsystem is responsible for determining the appropriate test conditions for the SEL-351S protective relay, establishing reference results using the OMICRON CMC 256-3, and validating the custom current-injection test set. The following specifications and constraints define the required testing capabilities, operating limitations, and procedures necessary to ensure accurate, repeatable, and safe relay testing. [9]

## Specifications

### Relay Settings Group Specification

**Specification:** The subsystem shall support testing of both SEL-351S settings groups, Normal Group 1 and Alternative Group 2. Test parameters shall be determined using the protection settings and control logic associated with the selected group. [1], [9]

**Rationale:** The SEL-351S can operate with different protection settings depending on the active settings group. Testing both groups ensures that the custom test set can reproduce the required operating conditions and that the relay responds according to the settings associated with each configuration. [1]

### Test Parameter Determination Specification

**Specification:** The subsystem shall determine the current magnitudes, phase angles, injection durations, and expected relay responses required for each test by analyzing the programmed SEL-351S settings. Calculations shall account for the configured pickup thresholds, time-overcurrent curves, time dials, and applicable control logic. [1], [4]

**Rationale:** Protective relay operation depends on the relationship between the applied electrical quantities and the programmed protection settings. Deriving test parameters from these settings ensures that the selected test conditions are appropriate for evaluating the intended protection elements and provides a consistent basis for comparing measured results. [1], [5]

### Instantaneous Overcurrent Testing Specification

**Specification:** The subsystem shall develop test procedures for evaluating the SEL-351S instantaneous phase-overcurrent function (ANSI 50). Each tested pickup shall include at least one current level below the configured pickup threshold and one above it, subject to the verified output capability of the test equipment. [1], [9]

**Rationale:** Testing current levels on both sides of the pickup threshold establishes whether the relay correctly distinguishes between normal and fault conditions. This is necessary to verify the operation of instantaneous overcurrent protection and determine whether the custom test set can reproduce the expected relay response. [1], [5]

### Time-Overcurrent Testing Specification

**Specification:** The subsystem shall evaluate the applicable phase and residual-ground time-overcurrent functions (ANSI 51). Each tested inverse-time characteristic shall include at least four distinct current levels above the configured pickup threshold. Expected operating times shall be calculated using the selected curve, time dial, and applicable timing settings. [1], [4], [9]

**Rationale:** Inverse-time overcurrent protection operates more quickly as the applied current increases. Testing multiple current levels allows the subsystem to verify the relay's time-current relationship and evaluate whether the custom test set produces results consistent with those obtained using the OMICRON CMC 256-3. [4], [5]

### Automatic Reclosing Testing Specification

**Specification:** The subsystem shall develop test procedures for verifying the SEL-351S automatic reclosing function (ANSI 79) in both settings groups. Testing shall include reclosing-enabled and reclosing-disabled conditions, the programmed reclosing intervals, and final lockout following a persistent fault. [1], [9]

**Rationale:** Automatic reclosing requires coordination between relay trip commands, simulated circuit-breaker operation, and breaker-status feedback. Evaluating the complete operating sequence ensures that the relay responds correctly to repeated fault conditions and that the custom test set can reproduce the necessary current-injection conditions. [1]

### Hot Line Tag Testing Specification

**Specification:** The subsystem shall verify the SEL-351S Hot Line Tag function in both settings groups. Testing shall evaluate the required high-speed tripping behavior, prevention of closing and automatic reclosing while Hot Line Tag is active, and restoration of normal operation when the function is disabled. [3], [9]

**Rationale:** Hot Line Tag is intended to prevent automatic restoration of an energized circuit during designated operating conditions. Verifying this behavior is necessary to demonstrate that the relay's modified protection logic functions as intended and that the test system can evaluate the required safety-related control operations. [3]

### OMICRON Reference Testing Specification

**Specification:** The subsystem shall use the OMICRON CMC 256-3 to establish reference results for the selected SEL-351S protection functions. Reference testing shall record the applied test conditions and the relay's corresponding operating behavior. [9]

**Rationale:** The OMICRON provides an established commercial testing platform against which the custom test set can be evaluated. Applying equivalent test conditions provides a consistent reference for assessing the custom system's ability to reproduce the selected relay operations. [9]

### Custom Test Set Validation Specification

**Specification:** The subsystem shall compare the results obtained using the custom current-injection test set with the corresponding OMICRON CMC 256-3 reference results. Comparisons shall include applicable pickup behavior, operating times, and protection-control sequences. Results shall be evaluated against documented acceptance criteria that account for relay tolerances and measurement uncertainty. [5], [9]

**Rationale:** Demonstrating that the custom test set produces comparable relay responses is necessary to establish its suitability for the intended testing applications. Quantitative comparisons allow differences in current injection, timing, and relay operation to be identified rather than relying solely on whether the relay trips. [5]

### Test Parameter Interface Specification

**Specification:** The subsystem shall provide the STM32 Microcontroller Control and DAC subsystem with the parameters necessary to perform each selected test. These parameters shall identify the test function, settings group, required current magnitudes, phase relationships, test durations, and applicable operating sequence. [9]

**Rationale:** The control subsystem requires defined operating parameters to generate the current waveforms and coordinate the selected test. Providing these parameters ensures that the generated test conditions correspond to the SEL-351S settings and the intended verification procedure. [9]

### Test Documentation Specification

**Specification:** The subsystem shall document the test conditions, expected relay behavior, measured results, timing deviations, and pass/fail assessments for each completed test. Measurements obtained from the SEL-351S, OMICRON, and custom test set shall be identified according to their sources. [9]

**Rationale:** Consistent documentation supports repeatability, troubleshooting, and comparison of test results. Identifying the source of each measurement prevents unsupported conclusions and allows future users to understand how the relay and custom test set were evaluated. [9]

## Constraints

### Current Output Capability Constraint

**Constraint:** Test parameters shall remain within the verified operating capabilities of the custom current-injection test set. The proposed system has a sustained output target of 3.33 A RMS per phase and a short-duration target of 18 A peak per phase. Test durations and repetition rates shall be limited by verified electrical and thermal performance. [9]

**Rationale:** The current-injection hardware cannot be assumed to maintain its maximum output indefinitely. Restricting tests to the verified operating envelope prevents excessive component heating, inaccurate waveforms, and potential damage to the equipment. The intended 12.6 A RMS instantaneous pickup also requires particular consideration because it is close to the maximum sinusoidal RMS current corresponding to the 18 A peak target. [9], [10]

### Relay Input Rating Constraint

**Constraint:** All applied currents and control signals shall remain within the electrical and thermal ratings of the installed SEL-351S relay. The subsystem shall not require voltage injection or independent neutral-current injection, as these capabilities are outside the initial hardware scope. [1], [2]

**Rationale:** Exceeding relay input ratings can damage the protective relay or create unsafe testing conditions. Limiting testing to supported phase-current inputs ensures compatibility with the proposed hardware while allowing applicable residual-ground functions to be evaluated through the three phase currents. [1], [10]

### Electrical Safety Standards Constraint

**Constraint:** Testing procedures shall use IEC 61010-1 as a safety design reference and comply with applicable Tennessee Technological University laboratory safety requirements. Testing shall be performed using properly rated equipment, guarded connections, and appropriate isolation and grounding practices. [10]

**Rationale:** Protective relay testing involves energized equipment and potentially hazardous electrical conditions. Following recognized laboratory safety practices reduces the risk of electric shock, equipment damage, and injury to students or faculty. This constraint reflects the ethical responsibility of engineers to prioritize public and operator safety. [10]

### Measurement Accuracy Constraint

**Constraint:** Test results shall not be considered valid unless the applied current conditions and measured relay responses can be evaluated with sufficient accuracy. Measurement uncertainty, relay operating tolerances, and timing delays shall be considered when establishing acceptance limits. [5]

**Rationale:** Differences between expected and measured relay behavior may result from current-source accuracy, relay tolerances, signal transitions, or measurement delays. Accounting for these effects prevents inaccurate pass/fail determinations and supports meaningful comparisons between the OMICRON and custom test set. [5]

### Economic Constraint

**Constraint:** The subsystem shall prioritize the use of existing university equipment and available software to support the overall project's $1,000 budget. Additional testing equipment or software purchases shall be evaluated against the available project resources. [9]

**Rationale:** Commercial protective relay-testing equipment is expensive, and the project is intended to demonstrate a lower-cost alternative. Using the university's existing OMICRON CMC 256-3 and available SEL configuration tools reduces development costs while preserving access to established reference-testing capabilities. [9]

# Overview of Proposed Solution

The Relay Programming and Testing subsystem establishes repeatable procedures for evaluating the SEL-351S protective relay and validating the custom current-injection test set. The solution consists of reviewing the programmed relay settings, calculating test conditions, establishing reference measurements with the OMICRON CMC 256-3, and comparing those measurements with results from the custom system. Both Normal Group 1 and Alternative Group 2 will be evaluated. [9]

The planned tests address instantaneous phase overcurrent (ANSI 50), phase and residual-ground time overcurrent (ANSI 51), automatic reclosing (ANSI 79), and Hot Line Tag (HLT). The subsystem determines test parameters and expected relay responses; the STM32 Microcontroller Control and DAC subsystem and current-injection hardware implement the commanded waveforms. [1], [3]

## Relay Configuration and Settings Groups

SEL acSELerator QuickSet is used to review the relay configuration and verify the active settings group before each test. The groups share the same selected inverse-time curve types but differ in pickup thresholds and the phase time dial. Table 1 summarizes the primary settings. [7]

**Table 1. SEL-351S overcurrent protection settings**

| Setting | Description | Group 1 | Group 2 |
|---|---|---|---|
| 50P1P | Instantaneous phase pickup | 12.6 A RMS | 12.6 A RMS |
| E51P | Phase TOC enable | 1 | 1 |
| 51P1P | Phase TOC pickup | 3.33 A RMS | 3.50 A RMS |
| 51P1C | Phase curve | U3 | U3 |
| 51P1TD | Phase time dial | 1.50 | 1.00 |
| E51G | Residual-ground TOC enable | 1 | 1 |
| 51G1P | Residual-ground pickup | 0.75 A RMS | 1.00 A RMS |
| 51G1C | Residual-ground curve | U2 | U2 |
| 51G1TD | Residual-ground time dial | 1.40 | 1.40 |

At equivalent multiples of pickup, Group 2 is expected to have shorter phase time-overcurrent operating times because its phase time dial is lower. The residual-ground operating times at equivalent pickup multiples are the same in both groups, although the required injection currents differ. [1]

## Determination of Test Parameters

The relay operates at a nominal 60 Hz with a specified current-transformer ratio of 1200:5 (240:1). The custom test set injects secondary current directly into the relay inputs. For inverse-time tests, the current multiple is calculated as: [1], [9]

$$
M = \frac{I_{\text{test}}}{I_{\text{pickup}}}
$$

The manufacturer’s equations for the selected U2 inverse and U3 very-inverse curves are: [1], [4]

**U2 Inverse Curve:**

$$
t_p = TD \left[0.1800 + \frac{5.95}{M^2 - 1}\right]
$$

**U3 Very-Inverse Curve:**

$$
t_p = TD \left[0.0963 + \frac{3.88}{M^2 - 1}\right]
$$

Here, t_p is the theoretical operating time in seconds, TD is the programmed time dial, and M is the applied current divided by the pickup current. At least four current levels above pickup will be calculated for each applicable curve in each group. Full calculations, test-point tables, and time-current graphs will appear in the Analysis section. Applicable timing modifiers and other enabled trip elements must be checked before interpreting measured trip times. [1], [4]

## Instantaneous Overcurrent Testing

The ANSI 50 test procedure will apply currents below and above the intended 12.6 A RMS phase pickup and observe element assertion and any associated trip response. The OMICRON will establish reference behavior, after which the custom test set will reproduce supported conditions. Neither settings group’s supplied TR equation explicitly contains 50P1; therefore, the instantaneous trip path must be verified before reporting the test as a validated ANSI 50 trip-function test. This is distinct from the HLT high-speed trip path described below. [1], [9]

## Phase and Residual-Ground Time-Overcurrent Testing

For phase overcurrent, four current levels above the applicable 51P1P pickup will be injected and the relay operating time measured. Both groups use U3; the different phase time dials are expected to produce different trip times. For residual-ground overcurrent, the three phase-current channels will create a controlled current imbalance rather than using an independent neutral-current output. Residual current is the phasor sum: [1], [9]

$$
I_G = I_A + I_B + I_C
$$

Both groups use U2 for residual-ground protection, with pickups of 0.75 A RMS and 1.00 A RMS, respectively. Each test will be conducted first with the OMICRON and then with the custom test set where its verified current and duration limits permit. Competing protection elements will be reviewed to ensure that the recorded trip is attributable to the intended element. [1]

## Automatic Reclosing Testing

Both groups are configured for three automatic reclosing attempts. Table 2 summarizes the common settings. Reclosing tests will coordinate fault injection with simulated breaker opening and closing, allowing temporary-fault and persistent-fault sequences to be evaluated. [1], [9]

<!-- ================================================ -->
<!-- FIGURE 1 — INSERT IMAGE HERE                     -->
<!-- Automatic Reclosing Sequence                     -->
<!-- ================================================ -->

<img src= "/Documentation/Inserts/DD5 - Figure 1.png" width="3200" height="900">

**Figure 1.** Automatic reclosing sequence for the SEL-351S protective relay, showing the programmed 2-second, 5-second, and 10-second reclosing intervals and final lockout following a persistent fault.

**Table 2. Automatic reclosing settings (both groups)**

| Setting | Description | Value |
|---|---|---|
| E79 | Reclosing configuration | 3 |
| 79OI1 | First open interval | 120 cycles (2 s) |
| 79OI2 | Second open interval | 300 cycles (5 s) |
| 79OI3 | Third open interval | 600 cycles (10 s) |
| 79RSD | Reclose reset delay | 900 cycles (15 s) |
| 79RSLD | Additional reclose delay setting | 300 cycles (5 s) |

The shared breaker-status and reclose-initiate equations are:

```text
52A = IN101

79RI = TRIP
```

The breaker simulator must present the appropriate open/closed status on IN101. For a persistent fault, current will be reapplied after each permitted closure so that the relay can progress through the configured sequence to lockout. Measurements will include trip and close commands, interval timing, and final lockout. Timing will be evaluated relative to the actual programmed relay logic and breaker-status transitions. [1], [9]

## Hot Line Tag and Shared SELogic Control

QuickSet shows that Group 1 and Group 2 have identical TR, CL, and 79DTL equations. The common trip equation is: [7], [9]

```text
TR = 51P1T+51G1T+67P1+OC*LT3+(51P1+51P2)*!LT5+PB10
```

The closing and drive-to-lockout equations are:

```text
CL = CC*LT5*LT3+LT4*PB9*LT5

79DTL = (!LT2+!LT5)*(TRIP+!52A)+OC
```

In the documented operator-control arrangement, LT5 is associated with Hot Line Tag and is deasserted when HLT is active. Both paths in CL require LT5, so HLT blocks these programmed closing conditions. The 79DTL equation also includes !LT5, allowing HLT to drive the recloser to lockout when the accompanying trip or breaker-open condition occurs. The term (51P1+51P2)*!LT5 provides a direct phase-overcurrent pickup trip path under HLT, distinct from the timed 51P1T element. [3], [9]

Testing will compare operation with HLT disabled and enabled, including the trip response, closing inhibition, and automatic-reclosing lockout. LT2 is associated with the Reclose Enabled state; the supplied Group 2 latch equations show that its enabling paths require LT5. Final latch states and operating behavior will be verified on the physical relay. [3]

## OMICRON Reference Testing

The OMICRON CMC 256-3 will be used to establish a repeatable reference dataset. Before each test, the active settings group and relevant protection elements will be verified. The OMICRON will apply the selected currents and phase relationships, while the relay response, operating time, trip/close signals, and applicable event records are documented. Table 3 summarizes the measurements. [9]

**Table 3. Reference measurements by test function**

| Function | Applied condition | Measurements |
|---|---|---|
| ANSI 50 | Below/above pickup | Element assertion and applicable trip |
| ANSI 51 phase | Four currents above pickup | Operating time at each current |
| ANSI 51 ground | Four residual-current conditions | Operating time at each current |
| ANSI 79 | Temporary/persistent faults | Trip, close, intervals, lockout |
| Hot Line Tag | HLT off/on with faults | Trip, close inhibition, lockout |

The OMICRON results will be checked against the programmed settings and manufacturer characteristics; they will not be treated as proof of correct relay operation solely because they were produced by a commercial instrument. [1], [5]

## Custom Test Set Validation

After reference testing, the Relay Programming and Testing subsystem will supply the selected test function, settings group, current magnitude, phase angle, injection duration, and operating sequence to the STM32 control subsystem. The STM32 and associated conversion and amplification stages will produce the requested secondary currents. The SEL-351S response will be measured and compared with the corresponding OMICRON test. [9]

For time-overcurrent tests, the signed and absolute timing differences will be calculated as:

$$
\Delta t = t_{\text{custom}} - t_{\text{OMICRON}}
$$

$$
|\Delta t| = |t_{\text{custom}} - t_{\text{OMICRON}}|
$$

The comparison will also consider current magnitude, pickup behavior, trip/close sequences, and final relay state. Acceptance criteria will account for relay tolerances, measurement uncertainty, and the verified capabilities of the custom current source. Tests outside those limits will be documented as unsupported rather than passed. [5]

A verification spreadsheet will record the settings group, test function, relevant relay settings, commanded current and phase angle, theoretical response, OMICRON measurement, custom test set measurement, deviation, and pass/fail assessment. Each measurement will be identified by source to maintain traceability. This procedure provides a consistent basis for validating the selected SEL-351S protection functions and evaluating the custom test set as an educational relay-testing platform. [9]

# Interface with Other Subsystems

The Relay Programming and Testing subsystem interfaces with the four other subsystems. Its responsibility is to establish relay settings, define current-injection test conditions, calculate expected operating times, and evaluate measured protection responses. The other subsystems supply the power, waveform generation, signal conditioning, interconnections, and amplification needed to carry out those tests. [9]

Table 4 identifies the four project interfaces and their respective responsibilities. The SEL-351S protective relay and OMICRON CMC 256-3 are equipment used for testing and validation, rather than separate project subsystems. [9]

**Table 4. Interfaces with Other Project Subsystems**

| Project subsystem | Responsibility | Interface with relay testing |
|---|---|---|
| Safety, Enclosure, Main Power, and AC-to-DC Conversion | Power supplies, protection, grounding, enclosure, and cooling | Defines safe operating limits and supports test-set operation |
| Signal Filtering and Component Wiring | Analog signal filtering and hardware interconnections | Preserves waveform quality and routes test signals |
| STM Microcontroller Control and DAC | Waveform generation, test selection, and breaker-status simulation | Implements specified currents, timing, and 52A feedback |
| Voltage/Current Amplification | Amplification of conditioned waveforms | Produces secondary currents applied to the relay |

## Interface with the Safety, Enclosure, Main Power, and AC-to-DC Conversion Subsystem

This subsystem provides the electrical infrastructure and physical protection required for safe operation. It distributes power to the controller, DAC, filtering, and amplification circuits and provides the enclosure, protective grounding, insulation, and cooling arrangements. The Relay Programming and Testing subsystem relies on these provisions when performing sustained and short-duration current-injection tests. [9], [10]

The custom test set targets 3.33 A RMS sustained per phase and 18 A peak for short-duration operation. These are design targets, not independently verified capabilities. Test procedures must be limited to current magnitudes and durations that the completed power and amplification hardware can safely support. Extended injection intervals can impose significant thermal loading; consequently, test duration, cooling, and safe shutdown requirements must be coordinated with this subsystem. [9]

Before testing, the operator must verify the condition of the enclosure, protective connections, power supplies, and output wiring. Any abnormal operating condition or test request beyond verified electrical and thermal limits must cause the test to be stopped or withheld. Final fuse ratings, grounding details, and protection implementation remain subject to hardware verification. [10]

**Table 5. Safety and Power Interface Requirements**

| Requirement | Effect on relay testing |
|---|---|
| Electrical power and distribution | Enables the controller and current-injection hardware to operate |
| Grounding, insulation, and enclosure | Protects operators and limits exposure to energized components |
| Cooling and thermal limits | Constrains allowable current and injection duration |
| Output and supply protection | Supports safe termination of abnormal test conditions |

## Interface with the Signal Filtering and Component Wiring Subsystem

This subsystem conditions the DAC-generated analog waveforms before amplification and coordinates the wiring between the hardware stages. The Relay Programming and Testing subsystem specifies the desired current magnitude, frequency, and phase relationship; the filtering and wiring subsystem must preserve these characteristics sufficiently for accurate relay testing. [9]

The intended test frequency is 60 Hz. Balanced three-phase tests require nominal phase separation of 120 electrical degrees, while residual-ground tests require selected unbalanced phase currents. For the latter, the relay responds to the phasor sum of the three phase currents: [9]

$$
I_G = I_A + I_B + I_C
$$

Here, IA, IB, and IC are phase-current phasors, and IG is residual current. Unwanted harmonics, amplitude attenuation, or unequal phase shifts introduced by filtering or wiring could change the current measured by the SEL-351S and affect the recorded operating time. [1]

The wiring interface also includes routing the amplified outputs to the correct relay current terminals and coordinating connections needed for trip, close, and breaker-status observations. Final connector types, pin assignments, wire sizes, and isolation arrangements must match the completed hardware drawings. [10]

**Table 6. Filtering and Wiring Interface Requirements**

| Requirement | Effect on relay testing |
|---|---|
| Waveform filtering | Reduces unwanted frequency components |
| Amplitude and phase preservation | Maintains intended balanced and unbalanced test conditions |
| Signal routing | Connects DAC, filter, amplifier, and relay stages |
| Rated and documented connections | Reduces setup errors and supports safe operation |

## Interface with the STM Microcontroller Control and DAC Subsystem

This subsystem generates synchronized digital waveform data, converts it to analog signals through the DAC, and coordinates the selected test sequence. The Relay Programming and Testing subsystem determines the required relay settings group, protection function, current magnitude, phase relationships, frequency, and injection duration. The microcontroller subsystem must implement those requirements through the available test-selection and waveform-generation controls. [9]

For inverse-time overcurrent testing, the required secondary-current magnitude is determined by:

$$
I_{\text{test}} = M \times I_{\text{pickup}}
$$

where Itest is the injected RMS current, M is the selected multiple of pickup, and Ipickup is the programmed pickup current. For example, a Group 1 phase overcurrent test at twice the 3.33 A pickup requires 6.66 A RMS. This value is a requested test condition; whether the custom hardware can reproduce it must be verified independently. [9]

The microcontroller subsystem also includes the project’s breaker-status interface. The SEL-351S configuration uses the SELogic assignment: [7], [9]

```text
52A = IN101
```

The controller-based interface must supply a compatible breaker-open or breaker-closed status to relay input IN101 and coordinate that state with observed relay trip and close commands. During persistent-fault reclosing tests, current injection must stop after a simulated breaker opening and resume when an authorized closing event occurs. Both settings groups specify reclose intervals of 120, 300, and 600 cycles, equivalent to 2, 5, and 10 seconds at 60 Hz. [1], [9]

Hot Line Tag testing also requires coordination of current injection, breaker-status feedback, and the relay’s closing restrictions. The voltage and isolation used for IN101 must match the installed relay input rating; the exact signal-conditioning implementation and controller interface will be finalized during integration. [3], [9]

**Table 7. Controller and DAC Interface Requirements**

| Requirement | Effect on relay testing |
|---|---|
| Test selection and settings group | Identifies the protection function and programmed configuration |
| Current magnitude, phase, and 60 Hz frequency | Defines the required injection waveform |
| Injection start, stop, and duration | Supports pickup, timing, and reclosing tests |
| Trip/close monitoring and 52A feedback | Coordinates simulated breaker operation |
| Controller-to-relay electrical isolation | Protects low-voltage control electronics |

## Interface with the Voltage/Current Amplification Subsystem

The Voltage/Current Amplification subsystem raises the filtered analog signals to the current levels required at the SEL-351S secondary-current inputs. The Relay Programming and Testing subsystem specifies the target injection currents; the amplifier subsystem is responsible for producing those currents with acceptable magnitude, waveform quality, and phase consistency. [9]

The programmed current-transformer ratio is 1200:5, or 240:1. The equivalent simulated primary current is: [9]

$$
I_{\text{primary,RMS}} = 240 \times I_{\text{secondary,RMS}}
$$

Thus, an injected secondary current of 3.33 A RMS represents 799.2 A RMS on the simulated primary side. The custom test set physically applies only the secondary current to the relay. [9]

For accurate inverse-time testing, the output must remain sufficiently stable throughout the injection interval. Distortion, clipping, current limiting, thermal effects, or unequal channel gain could alter the relay response. Actual current magnitude should be measured where instrumentation permits and documented alongside the commanded value. The amplifier’s verified sustained-current and short-duration capabilities determine which planned test points are supported. [5], [9]

**Table 8. Amplification Interface Requirements**

| Requirement | Effect on relay testing |
|---|---|
| Three-phase secondary-current output | Applies phase and residual-ground test conditions |
| Current magnitude and stability | Supports repeatable pickup and operating-time measurements |
| Waveform and phase fidelity | Maintains intended relay input conditions |
| Thermal and electrical operating limits | Determines permissible current levels and durations |
| Measured output verification | Separates requested current from actual applied current |

## Subsystem Integration and Verification

The Relay Programming and Testing subsystem evaluates the combined performance of the four interfacing subsystems. The safety and power subsystem establishes the operating environment; the STM controller and DAC generate the waveform references and breaker-status control; the filtering and wiring subsystem conditions and routes the signals; and the amplification subsystem produces the relay injection currents. [9]

Integrated tests will verify applied current magnitude, 60 Hz waveform behavior, phase relationships, protection-element operation, trip timing, breaker-status feedback, automatic reclosing, and Hot Line Tag behavior. The resulting SEL-351S responses will be compared with calculated expectations and, where applicable, reference measurements from the OMICRON CMC 256-3. Differences will be investigated in relation to relay settings, control timing, filtering, amplification, wiring, and breaker-status simulation. [9]

# Flowchart

<!-- ================================================ -->
<!-- FIGURE 2 — INSERT IMAGE HERE                     -->
<!-- Relay Programming and Testing Flowchart          -->
<!-- ================================================ -->
<img src= "/Documentation/Inserts/Operational Flowchart.png" width="3200" height="900">

**Figure 2.** Operational flowchart of the Relay Programming and Testing subsystem, illustrating test selection, relay configuration, current injection, safety monitoring, trip detection, and test result evaluation.


# BOM

The Relay Programming and Testing subsystem primarily uses existing laboratory equipment and software to configure the SEL-351S protective relay, develop test procedures, and verify relay performance. Unlike the hardware-focused project subsystems, this subsystem does not require a dedicated circuit board or major electrical assembly. [9]

The SEL-351S relay, OMICRON CMC 256-3, computer, and necessary software are resources already available to the team. Accordingly, these items have no anticipated new-purchase cost. Additional test leads or adapters may be required if suitable laboratory accessories are not available. [9]

**Table 9. Relay Programming and Testing Subsystem Bill of Materials**

| Item | Manufacturer / provider | Model / description | Quantity | New-purchase cost |
|---|---|---|---|---|
| Protective relay | Schweitzer Engineering Laboratories | SEL-351S | 1 | $0.00 (existing) |
| Reference relay test set | OMICRON | CMC 256-3 | 1 | $0.00 (existing) |
| Computer | Existing laboratory equipment | Relay configuration and documentation workstation | 1 | $0.00 (existing) |
| Relay configuration software | Schweitzer Engineering Laboratories | SEL acSELerator QuickSet | 1 installation | $0.00 (existing) |
| Spreadsheet software | Existing software | Calculations and results documentation | 1 installation | $0.00 (existing) |

**Estimated new-purchase subtotal: $0.00**, excluding any accessories later determined to be necessary.

The SEL-351S is the device under test. It will be configured for selected phase and residual-ground overcurrent, automatic reclosing, and Hot Line Tag functions. The OMICRON CMC 256-3 provides an established reference test platform for comparing operating times and control sequences with results from the custom current-injection test set. [1], [9]

SEL acSELerator QuickSet is used to review and modify pickup values, inverse-time characteristics, time-dial settings, reclosing parameters, and SELogic equations. Spreadsheet software supports theoretical operating-time calculations, measurement records, and comparison of the custom test set with reference results. [7]

The preliminary $0.00 estimate assumes continued access to the listed laboratory resources. Before finalizing the bill of materials, the team must confirm the availability of compatible test leads, connection accessories, and software installations.

# Analysis

This analysis establishes the predicted electrical and timing behavior of the SEL-351S Relay Programming and Testing subsystem and defines how those predictions will be verified with the OMICRON CMC 256-3 and the custom three-phase current-injection test set. The values below are calculated expectations, not measured test results. Actual acceptance requires verification of the installed relay configuration, current-source output, event timestamps, and applicable relay tolerances. [9]

## Relay Configuration and Analytical Basis

The test system applies 60 Hz secondary current directly to the SEL-351S. The configured current-transformer ratio is 1200:5, or 240:1. Group 1 and Group 2 use different phase and residual-ground pickup settings; both use U3 for phase time overcurrent and U2 for residual-ground time overcurrent. The settings summarized in Table 10 form the basis for the calculations. [1], [9]

**Table 10. Relay settings used in the analysis**

| Parameter | Group 1 | Group 2 |
|---|---|---|
| Phase instantaneous pickup (50P1P) | 12.6 A RMS | 12.6 A RMS |
| Phase time-overcurrent pickup (51P1P) | 3.33 A RMS | 3.50 A RMS |
| Phase curve / time dial (51P1C / 51P1TD) | U3 / 1.50 | U3 / 1.00 |
| Residual-ground pickup (51G1P) | 0.75 A RMS | 1.00 A RMS |
| Ground curve / time dial (51G1C / 51G1TD) | U2 / 1.40 | U2 / 1.40 |
| Automatic reclosing (E79) | 3 attempts | 3 attempts |
| Reclose open intervals (79OI1/2/3) | 120 / 300 / 600 cycles | 120 / 300 / 600 cycles |
| Breaker-status assignment | 52A = IN101 | 52A = IN101 |

## Current, Peak, and Primary-Equivalent Calculations

$$
M = \frac{I_{\text{test,RMS}}}{I_{\text{pickup,RMS}}}
$$

$$
I_{\text{peak}} = \sqrt{2} \times I_{\text{RMS}}
$$

$$
I_{\text{primary,RMS}} = 240 \times I_{\text{secondary,RMS}}
$$

For example, Group 2 phase testing at three times pickup requires I_test = 3 × 3.50 = 10.50 A RMS, or 14.85 A peak. The simulated primary equivalent is 240 × 10.50 = 2,520 A RMS. These quantities must not be confused: the relay is physically supplied with 10.50 A RMS secondary current, not 2,520 A. [9]

The documented hardware targets are 3.33 A RMS sustained per phase and 18 A peak per phase for short-duration operation. For a sinusoidal waveform, 18 A peak corresponds to 12.73 A RMS. A test point below this peak ceiling is not automatically feasible: its actual allowable duration and repetition rate must also be verified electrically and thermally. The 3.33 A RMS sustained rating does not establish that higher current can be maintained for the time required for the relay to trip. [9]

## Inverse-Time Overcurrent Characteristic Equations

The selected U3 very-inverse and U2 inverse characteristics are evaluated using the equations below. Here t is the theoretical curve operating time, TD is the programmed time dial, and M is the applied current multiple above pickup (M > 1). These values represent the curve contribution; any configured minimum response, constant-time addition, relay processing delay, output-contact delay, or competing trip path must be considered before using them as final contact-operation acceptance limits. [1], [4]

**U3 Very-Inverse Characteristic:**

$$
t = TD \times \left[0.0963 + \frac{3.88}{M^2 - 1}\right]
$$

**U2 Inverse Characteristic:**

$$
t = TD \times \left[0.1800 + \frac{5.95}{M^2 - 1}\right]
$$

<!-- ============================================================ -->
<!-- FIGURE 3 — INSERT IMAGE HERE                                 -->
<!-- Calculated Residual-Ground Time-Overcurrent Curves           -->
<!-- for Groups 1 and 2                                           -->
<!-- ============================================================ -->
<img src= "/Documentation/Inserts/DD5 - Figure 3.png" width="3200" height="900">

**Figure 3.** Calculated U3 phase time-overcurrent characteristics for SEL-351S Settings Groups 1 and 2 at 1.5, 2.0, 2.5, and 3.0 times the programmed pickup current.

<!-- ============================================================ -->
<!-- FIGURE 4 — INSERT IMAGE HERE                                 -->
<!-- Calculated Phase Time-Overcurrent Curves                     -->
<!-- for Groups 1 and 2                                           -->
<!-- ============================================================ -->

<img src= "/Documentation/Inserts/DD5 - Figure 4.png" width="3200" height="900">

**Figure 4.** Calculated U2 residual-ground time-overcurrent characteristics for SEL-351S Settings Groups 1 and 2 at 1.5, 2.0, 2.5, and 3.0 times the programmed pickup current.

For a Group 1 phase-overcurrent test at twice pickup, M = 2, TD = 1.50, and the U3 calculation is: [1], [4]

$$
t = 1.50 \times \left[0.0963 + \frac{3.88}{2^2 - 1}\right] = 2.084 \text{ s}
$$

For a Group 1 residual-ground test at twice pickup, M = 2, TD = 1.40, and the U2 calculation is: [1], [4]

$$
t = 1.40 \times \left[0.1800 + \frac{5.95}{2^2 - 1}\right] = 3.029 \text{ s}
$$

## Proposed Four-Point Time-Overcurrent Test Matrix

The test cases require at least four distinct current levels above pickup for each applicable inverse-time curve. Although a three-point approach was discussed, it would require approval and a change to that requirement. To avoid the previously proposed four-times-pickup points that exceed the 18 A peak ceiling, the following revised four-point matrix uses 1.5×, 2.0×, 2.5×, and 3.0× pickup. All phase-current points remain below 18 A peak; each still requires a verified short-duration operating envelope. [9]

**Table 11. Group 1 phase time-overcurrent (U3; pickup 3.33 A; TD 1.50)**

| Multiple | Test current (A RMS) | Peak (A) | Curve time (s) |
|---|---|---|---|
| 1.5× | 4.995 | 7.06 | 4.800 |
| 2.0× | 6.660 | 9.42 | 2.084 |
| 2.5× | 8.325 | 11.77 | 1.253 |
| 3.0× | 9.990 | 14.13 | 0.872 |

**Table 12. Group 2 phase time-overcurrent (U3; pickup 3.50 A; TD 1.00)**

| Multiple | Test current (A RMS) | Peak (A) | Curve time (s) |
|---|---|---|---|
| 1.5× | 5.250 | 7.42 | 3.200 |
| 2.0× | 7.000 | 9.90 | 1.390 |
| 2.5× | 8.750 | 12.37 | 0.835 |
| 3.0× | 10.500 | 14.85 | 0.581 |

**Table 13. Group 1 residual-ground time-overcurrent (U2; pickup 0.75 A; TD 1.40)**

| Multiple | Residual current (A RMS) | Peak (A) | Curve time (s) |
|---|---|---|---|
| 1.5× | 1.125 | 1.59 | 6.916 |
| 2.0× | 1.500 | 2.12 | 3.029 |
| 2.5× | 1.875 | 2.65 | 1.839 |
| 3.0× | 2.250 | 3.18 | 1.293 |

**Table 14. Group 2 residual-ground time-overcurrent (U2; pickup 1.00 A; TD 1.40)**

| Multiple | Residual current (A RMS) | Peak (A) | Curve time (s) |
|---|---|---|---|
| 1.5× | 1.500 | 2.12 | 6.916 |
| 2.0× | 2.000 | 2.83 | 3.029 |
| 2.5× | 2.500 | 3.54 | 1.839 |
| 3.0× | 3.000 | 4.24 | 1.293 |

The highest phase-current test in this revised matrix is 10.50 A RMS (14.85 A peak) in Group 2, with a predicted U3 curve time of 0.581 s. The longest predicted phase-current injection is 4.800 s at Group 1, 1.5× pickup (4.995 A RMS). The longest predicted residual-ground curve time is 6.916 s at 1.5× pickup in either group. Test injection must allow for the applicable relay and measurement delays, and these durations must be checked against the amplifier’s verified thermal limits. [9]

The ground-current tables specify residual current, not necessarily the current in each of three channels. With no separately driven neutral output in the initial design, an unbalanced phase-current pattern must produce the required phasor residual: I_G = I_A + I_B + I_C. For a simple single-phase injection with the other two phase currents zero, the injected phase current equals the residual magnitude; other patterns must be calculated using phasor addition. Phase-overcurrent elements and other trip paths must be controlled or documented so they do not invalidate the ground-element timing result. [1], [9]

## Pickup and Nonoperating Tests

For each enabled phase and ground overcurrent element, testing must include a point below pickup that should not assert the selected element and a point above pickup that should assert it. Near-threshold tests should use a margin consistent with the SEL-351S element tolerance and verified source accuracy rather than assume that an arbitrarily small change across the nominal setting guarantees a particular result. The active settings group, actual injected current, element assertion, TRIP output, and observation period will be recorded. [1], [5]

The instantaneous phase-overcurrent pickup is intended to be 12.6 A RMS, corresponding to 17.82 A peak. That threshold is very close to the 18 A peak output target. The configured SELogic TR equation includes 51P1T and 51G1T but does not explicitly include 50P1; therefore, an assertion of 50P1 must not be described as a guaranteed trip without verifying the complete relay logic and actual settings. The source’s available current margin above 12.6 A RMS is also narrow, so successful above-pickup verification cannot be assumed before output calibration. [1], [9]

## Automatic Reclosing and Breaker-State Timing

Both settings groups are configured for three automatic reclose attempts. At 60 Hz, the open intervals convert to 120/60 = 2.0 s, 300/60 = 5.0 s, and 600/60 = 10.0 s. The nominal sum of these intervals is 17.0 s; this is not the complete fault-to-lockout duration because it excludes relay trip times, simulated breaker movement, any programmed processing delays, and measurement offsets. [1], [9]

**Table 15. Reclosing timing and expected test observations**

| Stage | Configured interval | Expected observation |
|---|---|---|
| Initial fault / trip | Dependent on enabled protection | TRIP asserts; injected current removed; simulated 52A opens |
| First reclose | 120 cycles = 2.0 s | Authorized CLOSE; 52A closes; persistent fault reapplied |
| Second reclose | 300 cycles = 5.0 s | Next authorized CLOSE and subsequent trip if fault persists |
| Third reclose | 600 cycles = 10.0 s | Final authorized CLOSE and subsequent trip if fault persists |
| Lockout | After configured sequence | No further automatic close while lockout persists |
| Reclosing disabled | Observation window to be defined | No automatic CLOSE during the defined window |

The relay breaker-status equation is 52A = IN101. The microcontroller-based breaker-status interface must coordinate TRIP/CLOSE monitoring, current removal/reapplication, and the IN101 state. For each operation, record the commanded waveform event, relay TRIP/CLOSE event, simulated breaker status transition, and any injected-current transition. The 79RSD setting of 900 cycles (15 s), 79RSLD of 300 cycles (5 s), TDURD of 9 cycles (0.15 s), CFD of 60 cycles (1 s), and 3POD of 1.5 cycles (0.025 s) must be considered according to their actual functions and applicability; these values should not be added indiscriminately to the three reclose intervals. [1], [9]

## Hot Line Tag and SELogic Verification

Hot Line Tag (HLT) is associated with the LT5 state in the supplied logic, with HLT active when LT5 = 0. The common closing and drive-to-lockout expressions are: [3], [9]

```text
CL = CC*LT5*LT3 + LT4*PB9*LT5

79DTL = (!LT2 + !LT5)*(TRIP + !52A) + OC
```

Both terms that can issue a close command through CL require LT5 = 1. Thus, when HLT is active (LT5 = 0), these programmed close paths are inhibited. The 79DTL equation also permits the HLT state to contribute to drive-to-lockout under the indicated trip or breaker-open conditions. Testing must compare HLT disabled and enabled in both settings groups, verify the intended trip response, confirm that prohibited closing and reclosing do not occur, and verify restoration of normal behavior after HLT is cleared. [3], [9]

The common trip expression is TR = 51P1T + 51G1T + 67P1 + OC*LT3 + (51P1 + 51P2)*!LT5 + PB10. Its HLT-dependent branch should be tested using the actual element states and verified relay settings. The logic does not justify claiming that HLT causes a high-speed trip under every possible fault condition. The observed trip path and element assertion must be documented. [3], [9]

## Measurement Method and Uncertainty

The operating-time reference event is the actual onset of the applied fault current, and the endpoint is the assertion of the assigned relay TRIP output. The time between a software command and the physical current transition must be measured or characterized, not silently included as relay operating time. Likewise, breaker-simulation delays and binary-input detection delays must be recorded separately where practicable. [5]

**Measured Operating Time:**

$$
t_{\text{measured}} = t_{\text{TRIP assertion}} - t_{\text{actual fault-current onset}}
$$

**Curve Timing Deviation:**

$$
\Delta t_{\text{curve}} = t_{\text{measured}} - t_{\text{expected}}
$$

**Reference Timing Deviation:**

$$
\Delta t_{\text{reference}} = t_{\text{custom}} - t_{\text{OMICRON}}
$$

**Percent Deviation:**

$$
\text{Percent deviation} = 100 \times \frac{\Delta t_{\text{reference}}}{t_{\text{OMICRON}}}
$$

The comparison should use matched settings group, current RMS magnitude, frequency, phase configuration, breaker state, and timing definitions. If current amplitude differs between the OMICRON and custom test, the expected inverse-time curve should be recalculated using the actual measured current rather than attributing all timing differences to the relay or controller. Repeated measurements are needed to estimate variation and identify unstable or inconsistent results. [5]

A preliminary engineering target of a 16.67 ms current-step duration, no more than 16.67 ms to settle, and ±2% settled RMS amplitude error was discussed during design coordination. These figures are proposed, not approved team requirements and not demonstrated performance. The actual required step duration and acceptable settling/amplitude error must be established from the shortest intended test, relay tolerance, available sensing resolution, and amplifier verification. The separate project requirement to disable injection within 100 ms of a stop command is a safety-related stop-response limit and should not be confused with normal waveform settling time. [9]

## Acceptance Criteria and Reporting

A test passes only when the selected protection function and control sequence behave as expected within approved limits supported by the installed SEL-351S documentation and measured test-system uncertainty. No unverified timing or amplitude tolerance is presented here as a final acceptance threshold. [1], [5]

**Table 16. Required verification and reporting fields**


| Category | Required recorded information |
|---|---|
| Identification | Test ID, date, operator, active settings group, relay configuration revision |
| Injection | Commanded and measured RMS current, peak current if relevant, frequency, phase angles, duration |
| Protection | Element under test, pickup, curve, time dial, expected response, asserted elements |
| Timing | Actual fault-current onset, TRIP/CLOSE timestamps, theoretical time, OMICRON time, custom time |
| Breaker/reclose | 52A transitions, open/close delays, reclose attempt count, final lockout state |
| HLT | LT5 state, close inhibition, trip response, restoration after HLT is removed |
| Assessment | Deviation, applicable tolerance/uncertainty, pass/fail/incomplete/not evaluated, comments |

The recommended verification order is to confirm relay settings and wiring; calibrate and measure each current channel; establish OMICRON reference results; repeat supported test points using the custom test set; validate breaker and HLT sequences; and then review all calculated deviations and final outcomes. Tests that exceed the verified current/thermal envelope, require unavailable relay logic, or lack valid measurement data must be marked incomplete or not evaluated rather than passed. [9]

## Design Limitations and Required Follow-Up

The principal unresolved issue is the mismatch between the 3.33 A RMS continuous-current design target and the higher currents needed for the proposed phase inverse-time tests. Even the smallest proposed phase test point, 4.995 A RMS in Group 1, exceeds the continuous rating and must be treated as a qualified time-limited operating condition. The four-point test matrix is therefore conditional on thermal and electrical verification. If any point cannot be supported for its required duration, the team must revise the test points, improve the hardware capability, or document the use of the OMICRON reference unit for that point. [9]

Other open verification items include the actual loaded 50P1 setting, whether the instantaneous element is mapped into a trip path, final controller/breaker interface timing, the measured amplifier current-regulation accuracy, the relay manufacturer’s applicable operating-time tolerance, and the approved acceptance thresholds. These items must be resolved before final compliance claims are made. [1], [9]

## Analysis Summary

The calculated results demonstrate the expected inverse-time relationship between current multiple and relay operating time in both settings groups. Group 2 has a lower phase time dial and therefore shorter predicted phase operating times at the same pickup multiple. Both groups use the same U2 ground curve and time dial, so their calculated residual-ground operating times are equal at the same multiple, although the absolute injected currents differ. The revised four-point matrix keeps the highest proposed sinusoidal phase current at 10.50 A RMS (14.85 A peak), below the 18 A peak ceiling, but it does not establish that the hardware can sustain that current for the required duration. Final validation depends on current-source calibration, thermal qualification, correct SEL-351S logic, and comparison with the OMICRON reference results. [1], [4], [9]

# References

[1] Schweitzer Engineering Laboratories, Inc., *SEL-351S Relay Instruction Manual*, Date Code 20190809, 2019.

[2] Schweitzer Engineering Laboratories, Inc., *SEL-351S Protection System, Data Sheet*. Pullman, WA, USA. [Online]. Available: [https://selinc.com/api/download/5514/?lang=en](https://selinc.com/api/download/5514/?lang=en)

[3] D. Costello, K. Behrendt, and A. Amberg, "Enabling Instantaneous Tripping During a Hot Line Tag Condition With the SEL-351S, SEL-351R, and SEL-651R Relays," Schweitzer Engineering Laboratories, Application Guide AG2009-12, rev. Jan. 15, 2014. [Online]. Available: [https://selinc.com/products/351s/docs/](https://selinc.com/products/351s/docs/)

[4] Institute of Electrical and Electronics Engineers, *IEEE Standard for Inverse-Time Characteristics Equations for Overcurrent Relays*, IEEE Std C37.112-2018, 2019. [Online]. Available: [https://standards.ieee.org/ieee/C37.112/7036/](https://standards.ieee.org/ieee/C37.112/7036/)

[5] International Electrotechnical Commission, *Measuring Relays and Protection Equipment—Part 151: Functional Requirements for Over/Under Current Protection*, IEC 60255-151:2009, 2009. [Online]. Available: [https://webstore.iec.ch/en/publication/1166](https://webstore.iec.ch/en/publication/1166)

[6] Schweitzer Engineering Laboratories, Inc., "SEL-351S Protection System—Documentation." [Online]. Available: [https://selinc.com/products/351s/docs/](https://selinc.com/products/351s/docs/)

[7] Schweitzer Engineering Laboratories, Inc., *acSELerator QuickSet SEL-5030 Software*, relay configuration and settings software. [Online]. Available: [https://selinc.com/products/5030/](https://selinc.com/products/5030/)

[8] D. E. Wray, "Capstone SEL Relay Project Current Specs," email correspondence to Tennessee Technological University Capstone Team 5, Nov. 2, 2026.

[9] J. Pacek, A. Bussell, H. Simmons, T. Mehaffy, and M. Stone, *SEL-351S Protective Relay Training Midterm Design Document*, Department of Electrical and Computer Engineering, Tennessee Technological University, 2026, unpublished project report.

[10] International Electrotechnical Commission, *Safety Requirements for Electrical Equipment for Measurement, Control, and Laboratory Use—Part 1: General Requirements*, IEC 61010-1:2010+AMD1:2016, 2016. [Online]. Available: [https://webstore.iec.ch/en/publication/59769](https://webstore.iec.ch/en/publication/59769)

---

## AI Use Statement

AI was used for flow, formatting, research, and verification in the creation of this document.


