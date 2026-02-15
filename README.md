# CANBoard-Automotive Carrier

An automotive-grade carrier board for the [CANBoard-HW](https://github.com/corygrant/CANBoard_HW). This board adapts the system for reliable use in vehicles and motorcycles.

![PCB Render](images/pcb_render.png)
![PCB Render](images/pcb_render2.png)


## Main Features

* **Connector:** Uses **AMPSEAL 776228-1** (23-pin) for waterproof and vibration-resistant wiring.
* **Opto-Isolated Digital Inputs:** High-level protection with jumpers to select between **Positive (+12V)** or **Negative (GND)** activation.
* **Case:** Includes a 3D-printable enclosure designed for this specific hardware.

![3D Enclosure](images/case_render.png)

## AMPSEAL 23-Pinout (CN1)

| Pin | Label | Function |
| :--- | :--- | :--- |
| **1** | **+12V** | Main Power Input (via Schottky D2) |
| **2** | **GND** | System Ground |
| **3** | **CANL** | CAN Bus Low |
| **4** | **CANH** | CAN Bus High |
| **5** | **+5VP** | Protected 5V Output / Sensor Power |
| **6** | **GND** | System Ground |
| **7** | **DO1** | Digital Output 1 |
| **8** | **DO2** | Digital Output 2 |
| **9** | **AI5_RAW** | Analog Input 5 |
| **10** | **AI1_RAW** | Analog Input 1 |
| **11** | **DI1_RAW** | Digital Input 1 (Opto-isolated) |
| **12** | **DI3_RAW** | Digital Input 3 (Opto-isolated) |
| **13** | **DI5_RAW** | Digital Input 5 (Opto-isolated) |
| **14** | **DI7_RAW** | Digital Input 7 (Opto-isolated) |
| **15** | **DO3** | Digital Output 3 |
| **16** | **AI4_RAW** | Analog Input 4 |
| **17** | **AI3_RAW** | Analog Input 3 |
| **18** | **AI2_RAW** | Analog Input 2 |
| **19** | **DI2_RAW** | Digital Input 2 (Opto-isolated) |
| **20** | **DI4_RAW** | Digital Input 4 (Opto-isolated) |
| **21** | **DI6_RAW** | Digital Input 6 (Opto-isolated) |
| **22** | **DI8_RAW** | Digital Input 8 (Opto-isolated) |
| **23** | **DO4** | Digital Output 4 |

## Credits
This project is based on [CANBoard-Base](https://github.com/corygrant/CANBoard-Base) for use with **Cory Grant's** [CANBoard-HW](https://github.com/corygrant/CANBoard_HW).