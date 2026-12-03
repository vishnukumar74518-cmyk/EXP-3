## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** | Vishnu Kumar V | **Reg. No.:** | 26017231 |
|---|---|---|---|
| **Date:** | 20-11-2026 | **Batch / Section:** | 26ODJ153 |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram

![image](https://github.com/vishnukumar74518-cmyk/EXP-3/blob/fd760b3f901935a7412647c200b78dbb0d1a1453/WhatsApp%20Image%202026-12-03%20at%205.47.37%20PM%20(1).jpeg)

**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 |OFF |OFF |ON |
| 2 |ON |ON |ON |
| 3 |OFF |ON |OFF |
| 4 |ON |OFF |OFF |

## B. CROSS CONNECTION

### Circuit diagram

![image](https://github.com/vishnukumar74518-cmyk/EXP-3/blob/5a82aeeb305cafd9b6e5d4df253ee9b3741ed753/WhatsApp%20Image%202026-12-03%20at%205.47.37%20PM.jpeg)

**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 |OFF |OFF |OFF |
| 2 |ON |ON |OFF |
| 3 |OFF |ON |ON |
| 4 |ON |OFF |ON |

## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

![image](https://github.com/vishnukumar74518-cmyk/EXP-3/blob/5ad1ed4b6261b256a21b7f71e6e3ffc16b708ab0/Screenshot%202026-12-03%20173543.png)

**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

![image](https://github.com/vishnukumar74518-cmyk/EXP-3/blob/255aa1e2522152fe8349a7888c55cb0d1aa0a9b2/Screenshot%202026-11-20%20153113.png)

**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
