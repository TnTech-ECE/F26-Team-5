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

**[INSERT FIGURE 1 HERE — Automatic Reclosing Sequence]**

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
