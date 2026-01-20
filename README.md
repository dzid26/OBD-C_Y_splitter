# OBD-C Y-splitter
- compact size - 2.4x2.5cm
- possibility to add 120ohm CAN termination on CAN1 and CAN3 (note they can flip, so always terminate both)
- for setups without a relay, it can mock up one with a 200ohm resistor - relay resistance is used for the orientation detection
- test points for sbu1 and sbu2

### Arrangement:
- Normal connections is between HarnessBox and Out (for the comma device)
- Third port ("Panda") can be used for CAN monitoring or signal injection with a [Panda](https://github.com/lukasloetkolben/OpenpilotHardware/tree/main/BlackPanda)
    - Sbu lines (relay or ignition) are read-only for the panda. It is blocked with diodes to prevent conflicts with main device on Out port
- Third port has USB 2.0 lines connected, so it can be repurposed for debugging the SOM on comma device (C3X) while connected to the harness box. If you connect this to a PC, make sure harness is powered with 5V supply. 


<img width="1111" alt="image" src="https://github.com/user-attachments/assets/f6014644-4863-4895-b41b-d9557afe8571" />


Schematic:

<img width="1111" alt="image" src="https://github.com/user-attachments/assets/6e2dc277-add7-4128-8096-c739ac7745bf" />
