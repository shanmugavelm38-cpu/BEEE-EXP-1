## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | UMAS KARTHICK S | **Reg. No.:** | 26008603 |
|---|---|---|---|
| **Date:** |2-12-2026 | **Batch / Section:** | 26ODJ153|

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="994" height="1279" alt="WhatsApp Image 2026-12-02 at 6 39 34 PM" src="https://github.com/user-attachments/assets/b4f9cec8-53c8-4981-b411-0a847f932927" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1128" height="1317" alt="WhatsApp Image 2026-12-02 at 6 39 34 PM" src="https://github.com/user-attachments/assets/21d604f2-4d7a-41bf-b4eb-0b8d2998c13c" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1600" height="899" alt="WhatsApp Image 2026-11-29 at 10 41 41 AM" src="https://github.com/user-attachments/assets/0925df12-1f82-46b7-9772-fa8abd5c9034" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1497" height="901" alt="WhatsApp Image 2026-11-29 at 10 41 24 AM" src="https://github.com/user-attachments/assets/ae1664d6-71e7-40f6-86a2-f55905ede59a" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| KVL | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 | 16.68V | 27.8V  | 55.6V |100.05 |
| Practical | 100 | 16.7V | 27.8 | 55.6 | 100.1 |

### B. KCL – Current measurements

| KCL | Branch Current I1(A) | Branch Current I2 (A) | Branch Current I3 (A) | V at node A ||
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | -1.48A | 1.85A | 0.56A  | 52.63V  |
| Practical | 1.58A | 1.05A | 0.53A | 52.6V |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1030" height="1107" alt="WhatsApp Image 2026-12-02 at 6 40 23 PM" src="https://github.com/user-attachments/assets/896fb358-c2e8-4d2c-ac3b-db6076f5cb32" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1080" height="869" alt="WhatsApp Image 2026-12-02 at 6 40 48 PM" src="https://github.com/user-attachments/assets/9f640f60-5c63-4615-bab6-238c90640714" />



<img width="1013" height="1047" alt="WhatsApp Image 2026-12-02 at 6 41 25 PM" src="https://github.com/user-attachments/assets/690f6f81-9a87-44eb-ba0f-2015bf27b562" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
