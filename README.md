# Automotive Seat Belt & Occupancy Warning System
> An AVR-based Embedded C implementation using bare-metal register manipulation, hardware interrupts, and hardware timers.

---

## 👥 Student & Course Metadata
* **Developer:** Jayant
* **Roll Number:** 2320027
* **Batch Code:** 2027
* **Module Name:** Embedded C (Attempt 1)
* **Target Hardware:** ATmega328P (Arduino Uno platform)

---

## 🔗 Live Interactive Simulation
The complete circuit layout, firmware, and signal parameters have been modeled and verified on the Autodesk Tinkercad platform.
* **Tinkercad Project Link:** +++++https://www.tinkercad.com/things/aiF3kcD5qtG-seat-belt-warning?sharecode=0h-jRlan-Odeb52-kumE4FpXAxU3edIkdPQLmRyvqA4

---

## 1. Project Overview
This system implements an automotive safety monitoring system designed to detect passenger presence and issue automated warnings if the corresponding seat belt is not securely fastened. 

To maximize execution efficiency and prevent the runtime overhead typical of standard Arduino abstraction frameworks (such as `digitalRead()` or `delay()`), the entire software architecture is engineered using native **AVR toolchain registers**, **hardware-driven interrupts**, and **hardware-timed PWM synthesis**.

---

## 2. System Logic & State Machine
The firmware runs a continuously updated state engine based on inputs captured via hardware pins:

1. **Unoccupied Seat (`seat_occupied == 0`)**
   * The vehicle seat is empty. The system rests in a low-power monitoring state. 
   * All structural warnings, indicators, safety countdown timers, and audible alarms are immediately deactivated and shut down.
2. **Occupied Seat & Belt Fastened (`seat_occupied == 1 && seat_belt == 1`)**
   * Passenger is securely buckled. The state engine flags a safe configuration.
   * Active alerts are immediately suppressed, the driver channel is pulled low, and internal timers are cleared.
3. **Occupied Seat & Belt Unfastened (`seat_occupied == 1 && seat_belt == 0`)**
   * **Safety Violation:** The passenger is present but unbuckled. 
   * Hardware `Timer0` is initiated in the background to implement a precise initial safety delay countdown.
   * Upon reaching the timeout threshold (`req_delay == 1`), the system automatically enables a high-visibility warning LED indicator and initializes `Timer1` to drive a 50% duty cycle PWM square wave into the acoustic piezo buzzer.

---

## 3. Hardware Peripheral Mapping

| Peripheral Component | ATmega328P Register Pin | Arduino Board Label | Configured Functional Role |
| :--- | :--- | :--- | :--- |
| **Seat Occupancy Sensor Switch** | `PD2` | Digital Pin 2 | Input; hardwired to External Interrupt `INT0` |
| **Seat Belt Engagement Switch** | `PD3` | Digital Pin 3 | Input; hardwired to External Interrupt `INT1` |
| **Warning LED Indicator** | `PD7` | Digital Pin 7 | GPIO Digital Output Channel |
| **Acoustic Piezo Sounder** | Connected to Output Pin | Digital Pin 7 | Driven via software-controlled Timer1 PWM ISR |

---

## 4. Microcontroller Register Configuration

### A. External Hardware Interrupts (`EICRA` & `EIMSK`)
Sensor switch state transitions are processed immediately via dedicated hardware vectors. The External Interrupt Control Register A (`EICRA`) is explicitly configured to register a **Logical Change** on both sensing channels:
* `ISC00 = 1`, `ISC01 = 0` $\rightarrow$ Triggers `INT0` vector on any logical change (Seat occupancy state modification).
* `ISC10 = 1`, `ISC11 = 0` $\rightarrow$ Triggers `INT1` vector on any logical change (Seat belt buckle status modification).
* `EIMSK` is masked to enable non-blocking background interrupt catching.

### B. Safety Timeout Generator (`Timer0`)
`Timer0` is initialized in **CTC (Clear Timer on Compare Match) Mode** (`WGM01 = 1`) utilizing a clock prescaler of **1024** (`CS02 = 1`, `CS00 = 1`). 
The compare limit is loaded with `OCR0A = 81`. 

The single tick frequency is derived using:
$$\text{Interrupt Interval} = \frac{(1 + OCR0A) \times \text{Prescaler}}{F_{cpu}} = \frac{82 \times 1024}{16,000,000\,\text{Hz}} \approx 5.248\,\text{ms}$$

The designated Interrupt Service Routine (`ISR(TIMER0_COMPA_vect)`) aggregates these ticks inside a counting index (`Count`). When `Count >= 100`, an overall confirmation safety delay of **$\approx 0.525$ seconds** is reached, instantly flipping the alert authorization token (`req_delay = 1`).

### C. PWM Audible Waveform Synthesizer (`Timer1`)
`Timer1` provides stable acoustic generation using an automated comparative architecture match configuration over an internal prescaler of **64** (`CS11 = 1`, `CS10 = 1`). 
* Top value limit: `OCR1A = 256`
* Duty comparative limit: `OCR1B = 128`

Dual matching vectors (`TIMER1_COMPA_vect` and `TIMER1_COMPB_vect`) manipulate the digital state of the pin registers directly in hardware, outputting a precise, high-efficiency **50% duty cycle square wave** to create a distinct audible alert without utilizing software processing cycles.

---

## 5. Circuit Implementation & Testing
The system wiring framework mapped in your Tinkercad simulation features:
1. **Slide Switches:** Mimic physical automotive sensors (Occupancy sensor pad and seat belt safety latch).
2. **Current-Limiting Protection:** Resistors protect the active notification LED and hardware lines.
3. **Integrated Oscilloscope Tooling:** Connected directly across the signaling buses to observe the frequency, amplitude, and stability of the programmatic PWM wave during safety violations.
