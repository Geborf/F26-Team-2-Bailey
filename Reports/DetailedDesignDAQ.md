# TC-GFI Data Acqusition Unit Detailed Design

This document delineates the objectives of a comprehensive system design. Upon reviewing this design, the reader should have a clear understanding of:

- How the specific subsystem integrates within the broader solution
- The constraints and specifications relevant to the subsystem
- The rationale behind each crucial design decision
- The procedure for constructing the solution


## General Requirements for the Document
The document should include:
- Explanation of the subsystem’s integration within the overall solution
- Detailed specifications and constraints specific to the subsystem
- Synopsis of the suggested solution
- Interfaces to other subsystems
- 3D models of customized mechanical elements*
- A buildable diagram*
- A Printed Circuit Board (PCB) design layout*
- An operational flowchart*
- A comprehensive Bill of Materials (BOM)
- Analysis of crucial design decisions

*Note: These technical documentation elements are mandatory only when relevant to the particular subsystem.

## Function of the Subsystem

This segment should elucidate the role of the subsystem within the entire system, detailing its intended function, aligned with the conceptual design.

The Data Acquisition Unit (DAQ) is a part of the larger Telluric Current Ground Fault Indicator (TC-GFI). First, the overall goal of the TC-GFI is to accurately report when, and maybe where, a line to ground (LG) fault has happened. The data collection is, of course, paramount to the operation of the TC-GFI. Data regarding the changing voltage gradient is the primary subject of the data collection. As discussed by the background, the voltage across two points is directly proportional to the neutral current which is inversley proportional to the health of the three phase distribution system. All that to say the goal of the DAQ is to accurately measure the voltage between multiple points which can be accessed by the Microcontroller Unit (MCU). This requirement of the MCU being persitently capable of accessing the data becomes two very important goals: the output of the DAQ *must* be digital and in a recognizable format (I2C, SPI, UART, etc.) and the signal *must* be protected from substantial over voltage or overcurrents, that is surges. To say this data must be accurate becomes two distinct but related goals: there must be adequate filtering such that there is minimal aliasing when sampling the analog signal and each subsequent stage of the DAQ ought to introduce minimal noise. Two final goals is that the system, since it will be created and deployed, must follow any and all codes which apply directly to the system, and the construction and deployment of the TC-GFI must be under $1000.

**Goals**
- The signal must be protected from surges
- There must be minimal aliasing when sampling
- Each stage ought to introduce minimal noise
- The output must be a common digital signal format
- The TC-GFI must remain within the budget 
- All relevant codes must be followed 

Below in **Specifications and Constraints**, these goals become specifications with testable values and ranges. By the goals, the intended function is that multiple protected voltage signals will be adequately filtered and sampled so that the MCU may process the data which shall be as accurate as the budget allows. This creates a skeleton for different stages designed after the intended function.

**Function**
- Data Retrieval (physically measuring the voltage)
- Surge Protection (protecting downstream circuitry; limiting current and voltage; isolating analog and digital)
- Signal Condition (filtering to prevent aliasing, attenuation/amplification as necessary)
- Analog to Digital Conversion (output in a format accessible to the MCU)


## Specifications and Constraints
Below are the relevant specifications, defined by the customer, and constraints, outlined by modern standards. It will also be so that every electronic purchased will adhrere to RoHS3 compliance [RoHS] responsible for the limiting of hazardous materials.

### Customer's Specifications
Below are the specifications defined by the customer, Dr. Charles Van Neste, which apply to the DAQ.
- **TCS-DS1** The DAQ subsystem must measure the voltage differences between two or more electrodes and input this data into the MCU via an ADC converter. 
    - **TCS-DS1.1** This data must be within 10% of the true RMS voltage of the telluric current waveforms as measured by a commercial multimeter whenever the peak* voltage is above 1 mV and below 10 V.
    - **TCS-DS1.2** This data must be within 20% of the true RMS voltage of the telluric current waveforms as measured by a commercial multimeter whenever the peak* voltage is at or above 10 V and less than 500 V.
- **TCS-DS2** The DAQ subsystem must be compatible with and within the input range of the MCU in every operation case aside from ultra-high voltage surges of 500 V or greater.
- **TCS-MS2.1** The sampling rate of the measured data should be at least five times the twentieth harmonic of 60Hz (i.e >6000 Hz) to mitigate aliasing.
- **TCS-F1** The entire system shall be implemented within the Capstone Design budget of $1000.00.
- **TCS-F2.1** The total power dissipated by the sensor should be minimized such that the total cost per year for power system maintenance does not exceed $85/year.
- **TCS-WS2** All components must be capable of operating under all of Cookeville, TN temperature ranges (−30 to 41°C).
- **TCS-PCB1** Each of the subsystems (excluding any surge protection or distant sensors) must be connected via a printed circuit board.

**changed, by discussion with the entire team, customer, and advisor, from true RMS in conceptual design for the sake of finding adequate parts responsible for the delineation of paths discussed later*

### Standards-based Constraints
- The analog and processing unit must maintain galvanic isolation to prevent high ground potential rise and faults from damaging downstream circuitry or creating ground loops [15], [16].

- Since the DAQ is apart of a larger fault detection apparatus, it is required by the IEEE Guide for Testing Faulted Circuit Indicators (495-2025) in Section 4 to having an operating condition of -40°C to 85°C [10]. This is more specific than **TCS-WS2** which is applicable but will not be referenced due to this.

[15] IEEE, IEEE Guide for Measuring Earth Resistivity, Ground Impedance, and Earth Surface Potentials of a Grounding System, IEEE Std 81-2012, 2012.

[16] IEEE, IEEE Recommended Practice for Grounding of Industrial and Commercial Power Systems, IEEE Std 142-2007, 2007.

[10] "IEEE Standard for Testing Faulted Circuit Indicators," in IEEE Std 495-2025 (Revision of IEEE Std 495-2007) , vol., no., pp.1-26, 27 Feb. 2026, doi: 10.1109/IEEESTD.2026.11415435. keywords: {IEEE Standards;Cables;Fault diagnosis;Circuit stability;Circuit testing;cable fault locator;fault indicators;faulted circuit indicator;FCI;IEEE 495 (TM)},

[RoHS] https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:32015L0863

### Budget
Below is the budget pulled from the Conceptual Design Document.
| DAQ Phase | Allowed Cost ($) | Allowed Wattage (mW) |
| --------- | ---------------- | ------------------- |
| Electrodes | 35.00 | 0 |
| Protection | 10.00 | 1000 |
| Processing | 15.00 | 12000 |
| Conversion | 40.00 | 17000 |
| **Total**	| **100.00** | **20000** |


## Overview of Proposed Solution
[Describe the solution and how it will fulfill the specifications and constraints of this subsystem]

This section is devoted to an in-depth explanation of what the subsystem consists of and how it is constructed in order to show the fulfillment of the requirements aforementioned.

The TC-GFI DAQ will use four E305 stainless steel electrodes implanted each vertically in a wye (Y) formation. Because of the familiarity with the typical three-phase power wye model, the proposed wye formation will carry similar conventions but in lowercase. The line to line voltages ($V_{ab}$, $V_{bc}$, and $V_{ca}$) will be referred to as line voltages, and the phase voltages ($V_{an}$, $V_{bn}$, and $V_{cn}$) will be referred to as measured voltages. Each of these measured voltages have exactly the same downstream electronics so only one voltage ($an$) will be discussed, but the reader ought to note that it is being applied also to the other two  connections ($bn, cn$). E305 stainless steel is selected because of its ability to withstand the weather and humidity of the soil while remaining fairly conductive. Stainles steel is also cheap in comparison to other weather-resistant metals (sterling silver, silver, gold, titanium). The wye formation was selected due to its radially symmetric and effectively populated nature. There are a total of 3 lineary independent data points which contribute to the understanding of six different field vectors. This gives us a cost effective way to gather sufficient data to allow for the triangulation of the ground fault. The distance between the central reference node ($n$) and the external nodes ($a, b, c$) shall each measure one meter for ease of calculation and sufficient distance to gather voltage. Each of these electrodes will be welded to marine grade 18 AWG wire to the weatherproof housing. Marine wire is meant to last through harsh UV and moist, salty environments maing it perfect for this application. The gauge is enough to support $7\,\text{A}$ which gives $6\,\text{A}$ headroom (since the design has a $1\,\text{A}$ fuse to be discussed later). Everything has been selected to adhere to **TCS-WS2**.

The electronic system will have an input of $V_{an}$. The central node will act as a reference ground for the analog side and the external node will be the voltage supply. The marine grade wires will be routed onto a PCB (satisfying **TCS-PCB1**) upon which the rest of what is discussed will take place. Specifically, there will be one circuit board containing all three phases. In series with the input will be a $1\,\text{A}$ fastblow fuse to protect electronics and a $500\,\text{V}$ shunt MOV to clamp and further protect the electronics. These were selected for their reaction time and voltage capacity. In parallel with the MOV is a resistor capable of handling $490\,\text{V}$ (though not continually) and a bidirectional TVS diode rated to clamp at $10\,\text{V}$. The resistor is to dissipate the power and voltage that the TVS cannot handle and the TVS is to enforce a $10\,\text{V}$ drop across its nodes. The TVS diode was selected also for speed so it can protect the downstream electronics from overvoltages. All protection has been selected to adhere to the upper boundary of **TCS-DS2**.

The voltage taken over both the resistor and TVS diode together will be known as the *Surge Path* ($0\text{V}<V_{an}\le500\,\text{V}$) whereas the voltage taken over the TVS will be the *Main Path* ($0\text{V}<V_{an}\le10\,\text{V}$). This separation allows for high resolution in the low voltage end and high bandwidth on the high voltage end. This delineates the boundary between **TCS-DS1.1** and **TCS-DS1.2**. The TVS was selected for its quick response time and accurate clamping limit. The surges that propogate through the soil from ground faults will be largely slow transients ($>10\,\mu\text{s}$) [REF] rather than a continuous voltage because of failsafes in the electrical distribution system. This makes TVS diodes a perfect candidate for fast, accurate low voltage clamping. The surge and main paths will be discussed independently for clarity though it should be noted that they are largely similar just with minor but distinct differences.

The input to the surge path is a protected voltage anywhere from 0-500V. This will be fed to a high impedance differential pi attenuator with a set attenuation of 1000:1 (-60dB) reducing the maximum voltage of 500 volts to 500 millivolts. The pi attenuator is a cheap and effective way of reducing the power that goes into the rest of the system so that it can be processed by more sensitive electronics, and the high impedance causes, by voltage and current divider, a closer representation of the actual voltage seen in the soil. Some of the resistors in the pi pad will be high voltage resistors capable of handling 250 or 500 volts depending on the necessity. The output shunt resistor will be a regular E24 resistor because at that point the power will have been attenuated. This attenuated signal ($0-500\,\text{mV}$) will now be filtered and amplified by a second-order differentail butterworth low pass filter of cutoff frequency $150\,\text{kHz}$ and a fixed gain of $2\,\text{V/V}$. 

The $150\,\text{kHz}$ cutoff is to preserve some of the higher order harmonics which may be found in a slow transient, but still remove the high frequency signals whcih may cause aliasing. As mentioned, the transients expected from LG faults are expected to be in the $100\,\text{kHz}$ range ($10\,\mu\text{s}$). This will allow for capturing of the transient waveform while remaining under the output bandwidth of the amplifier (the AMC3330 has an output bandwidth of $300\,\text{kHz}$ according to [AMC3330]). Of course, the Butterworth coeffcients were selected for their maximally flat characteristic to remain adherent to **TCS-MS1.2**. 

The differential active low pass filter and amplifier has a very simple implementation with minimal cost and very effective filtering which made it an easy choice for the sake of flexibility and prudence. This also combines a filter with the already necessary AMC3330 (responsible for isolation and amplification for the ADC input) which reduces the noise and complexity that may be introduced from other active filters.

This filtered signal is amplified, to $1\,\text{V}$ amplitude with a DC offset (common mode) of $1\,\text{V}$ so as to match the ADC (AD7352). The AMC3330 was selected for its cost effectiveness, common mode output capability, and low noise. The AD7352 has an input that is fully differential but skewed to the positive side. The AMC3330 is also galvanically isolated by reinforced isolation with a built in isolated DC-DC converter for the high side. This greatly reduces the complexity of the power management system. The AD7352 was selected for its bandwidth, sample rate, and low noise all of which contribute heavily to adherance of **TCS-DS1.2**. The ADC will sample at a rate of $350\,\text{kHz}$ (sample waves up to $150\,\text{kHz}$ by the Nyquist criterion and satify **TCS-MS2.1** for the surge path) and export this data through its SPI output to the MCU. The AD7352 also has built-in SPI output making it immediately compatible with the MCU adhering to **TCS-DS2**.

From the positive and negative (ground) side of the TVS diode, there will be two voltage followers for each node. This is because TVS diodes have some capacitance which begins to filter signals in a high pass fashion. The pi attenuator causes a resistance loading of the TVS. This moves the cutoff frequency lower because of the inverse relationship between cutoff frequency and resistance. The voltage followers out of the nodes will prevent this loading and preserve the intended characteristics. Now the input to the main path is a protected voltage anywhere from 0-10V. This will be fed to a differential pi attenuator with a set attenuation of 10:1 (-20dB) reducing the maximum voltage of 10 volts to 1 volt. This followed signal will now be filtered by a fourth-order two-stage Sallen-Key butterworth low pass filter of cutoff frequency $12\,\text{kHz}$. All of the rationale for the pi attenuator and the filter type are the same as for the surge path.

The $12\,\text{kHz}$ cutoff is to cut any of the higher order harmonics and reduce the total harmonic distortion. This filtered signal will now be amplified, using the AMC4330, to $2\,\text{V}$ amplitude with no DC offset (common mode) so as to match the ADC (MCP3460R). The AMC4330 was selected for its cost effectiveness, fully differential output, and low noise. The MCP3460R has an input that is fully differential. The AMC4330 is also galvanically isolated by reinforced isolation with a built in isolated DC-DC converter for the high side. This greatly reduces the complexity of the power management system. The MCP3460R was selected for its low noise, cost-effectiveness, and accuracy assisting in compliance with **TCS-DS1.2**. The ADC will sample at a rate of 25kHz (sample waves up to 12.5 kHz by the Nyquist criterion and satify **TCS-MS2.1** for the main path) and export this data through its SPI output to the MCU. The MCP3460R also has built-in SPI output making it immediately compatible with the MCU adhering to **TCS-DS2**.

[REF] Soil is inductive, slows transients maybe i pray

[AMC3330] datasheet

### Meeting of Specifications and Constraints
The use of four electrodes measuring voltage differences converted by an ADC satisfies **TCS-DS1**. In general, precise components are selected to give the highest accuracy for the price. Most of the power losses along the way are minimal (uW) in simulations which shows great potential for meeting **TCS-DS1.1** and **TCS-DS1.2** when deployed. Currently, the simulation shows that the exported data is within 2% of the true RMS. The MOV and TVS guarantees that the voltage thresholds are met and dilineated properly and it protects from higher voltages thus satisfying **TCS-DS2**. The lowest sampling rate is $30\,\text{kHz}$ satisfying **TCS-MS2.1**. The team budget is met with modifications *see BoM*. The total power consumption and dissipation of all the electronics is well under $1\,\text{W}$ much less $20\,\text{W}$ satisfying **TCS-F2.1**. The use of the PCB for everything except the electrodes, wires and MOVs satisfies **TCS-PCB1** *see Printed Circuit Board Layout*. The reinforced isolation of the ADC drivers maintains isolation between the analog and the digital circuits satisfying IEEE Std 81-2012 and IEEE Std 142-2007. Each of the components (as found in their datasheets) can operate under the constrained range of -40°C to 85°C satisfying both **TCS-WS2** and IEEE Std 495-2025. Each component is also RoHS3 compliant.

The proposed solution meets all of the specifications and constraints.

## Interface with Other Subsystems

Provide detailed information about the inputs, outputs, and data transferred to other subsystems. Ensure specificity and thoroughness, clarifying the method of communication and the nature of the data transmitted.


SPI out
1V 3.3V 5V 12V in


## 3D Model of Custom Mechanical Components

Should there be mechanical elements, display diverse views of the necessary 3D models within the document. Ensure the image's readability and appropriate scaling. Offer explanations as required.

only WYE rods

## Buildable Schematic 

Integrate a buildable electrical schematic directly into the document. If the diagram is unreadable or improperly scaled, the supervisor will deny approval. Divide the diagram into sections if the text and components seem too small.

The schematic should be relevant to the design and provide ample details necessary for constructing the model. It must be comprehensive so that someone, with no prior knowledge of the design, can easily understand it. Each related component's value and measurement should be clearly mentioned.

Full circuit schematic

## Printed Circuit Board Layout

Include a manufacturable printed circuit board layout.

PCB from KiCad

## Flowchart

![TC-GFI DAQ Flowchart Detailed](Images\DAQ_Flowchart_D.png)

## Bill of Materials

![DAQBoM](Images\DAQ_BoM.png)
REPLACE IMAGE

## Analysis

Deliver a full and relevant analysis of the design demonstrating that it should meet the constraints and accomplish the intended function. This analysis should be comprehensive and **well articulated for persuasiveness**.

This section will cover a thorough analysis of the DAQ subsystem. It will begin with an in-depth explanation of the entire subsystem then an analysis comparing its performance and creation to ensure it meets all requirements.

The TC-GFI DAQ shall use four E305 stainless steel rods implanted each vertically in a wye (Y) formation. The distance between the central node ($n$) and the external nodes $a, b, c$ shall each measure one meter. The external nodes shall be placed equidistant from each other such that a triangle joining their points will be equilateral. They shall each measure appromxiately 100mm long and 6.35mm in diameter and be implanted to 90mm. They shall be purchased according to the BoM. Wire shall be spot welded to the exposed end of each stainless steel rod. Upon the central node, there shall be three connections so it may serve as a reference ground for all three external electrodes. The wires used shall be of 18 AWG marine grade so they may sustain the elements, specifically moisture and UV.


Operating Temperatures are all good :D

## References

All sources that have contributed to the detailed design and are not considered common knowledge should be duly cited, incorporating multiple references.

**MCP3460R**

https://ww1.microchip.com/downloads/aemDocuments/documents/MSLD/ProductDocuments/MCP3460R-Data-Sheet-DS20006975.pdf

**AMC4330D** 

https://www.ti.com/lit/ds/symlink/amc4330d.pdf?ts=1795646245775&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FAMC4330D

**opa189**

https://www.ti.com/lit/ds/symlink/opa189.pdf?ts=1795667513390&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FOPA189

**AD7352**

https://www.analog.com/media/en/technical-documentation/data-sheets/ad7352.pdf

**AMC3330**

https://www.ti.com/lit/ds/symlink/amc3330.pdf?ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252Fes-mx%252FAMC3330&ts=1778682328386

[Insert one for Sallen-Key LPFs]

[Insert one for Differential PI Attenuators]

[Insert one for Isolation]

[Insert one for MOVs + datasheet]

[Insert one for TVS + datasheet]