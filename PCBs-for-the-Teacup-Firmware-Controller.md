Here the PCBs for creating a 3D printer controller with the Teacup Firmware.
this set uses 4 external stepper driver (i.e. TB6600) moduls, the CPU is a ATMEGA644, the display a common LCD with 4bit interface.

you need:
- BUS PCB with 7 slots (BUS7x4E)
- CPU PCB with the ATMEGA644 (ATMEGA 644)
- Power PCB with a switching PS for +5V (SPEISUNG1 with only the components for +5V)
- LCD and serial PCB (LCD-SM-SER)
- Stepper interface PCB for 4 motors (SM-INT)
- Sensor and heater interface PCB (SINT)


![20250123_164047 (Groß)](https://github.com/user-attachments/assets/84a2fc01-4d4e-41c6-a1f7-9ac7e87de668)
The PCBs

![ATMEGA644-LCD (Groß)](https://github.com/user-attachments/assets/44613730-d567-4709-92c3-62bdc2137338)
ATMEGA644 CPU and LCD-SM-SER

The documentation can be found on my homepage -> UMDS (sorry mostly in German)

If you would like to run a small machine, you can realize with two stepper drivers PCBs placed on the Bus (TB6600 or TMC22xy) and a SM-HOME-INT PCB for the reference switches.