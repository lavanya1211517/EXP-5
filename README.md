# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |Lavanya V | **Reg. No.:** |26009527 |
|---|---|---|---|
| **Date:** |02.12.2026 | **Batch / Section:** |26ODJ135 |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation
<img width="1356" height="641" alt="image" src="https://github.com/user-attachments/assets/f11abaec-32b0-4b21-b872-7dbf39c58e06" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1238" height="501" alt="image" src="https://github.com/user-attachments/assets/556f5386-252d-4977-a82c-66ef4645e363" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1107" height="505" alt="image" src="https://github.com/user-attachments/assets/2ddda2fc-bebf-4067-b77a-d9d0c2b50550" />

<img width="825" height="367" alt="image" src="https://github.com/user-attachments/assets/9125788b-4a50-48f1-bd59-4bcf4ed8c910" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="810" height="368" alt="image" src="https://github.com/user-attachments/assets/ae2665a9-4242-4f80-9ba7-e695c947db7b" />

<img width="821" height="361" alt="image" src="https://github.com/user-attachments/assets/1e754a76-0cf7-4cae-a8cf-6bb169cf8752" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = 3kΩ, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |10.0 |9.90 |
| 2 |11.0 |10.1 |
| 3 |12.0 |10.1 |
| 4 |13.0 |10.1 |
| 5 |14.0 |10.1 |
| 6 |15.0 |10.1 |
| 7 |16.0 |10.1 |
| 8 |17.0 |10.1 |

### B. Load regulation (Vin = 10V, constant; VNL = 9.96 V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |3000 |9.90 |
| 2 |4000 |9.93 |
| 3 |5000 |9.94 |
| 4 |6000 |9.95 |
| 5 |7000 |9.96 |
| 6 |8000 |9.96 |
| 7 |9000 |9.96 |

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="838" height="607" alt="image" src="https://github.com/user-attachments/assets/2ae03fbe-a696-4d42-bf80-ad49c8222070" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="730" height="622" alt="image" src="https://github.com/user-attachments/assets/aac5b28d-3f66-41f9-a2f7-5fd090929719" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
