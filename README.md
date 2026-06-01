# elevatorfpga
The objective of te project is t design an FPGA model implementing an Elevator Control System that handles multiple floor requests, displaying level, request, door status through binary on the LED's.
# Modelsim Waveform via quartus prime
This is the waveform generated to verify the status and working of our verilog code, it displays various floor levels, status of the door, clock as well as a reset.
![Uploading image.png…]()

# FPGA output:
![Uploading image.png…]()
![Uploading image.png…]()


Through this project we've implemented a digital logic and Finite State Mchine design by using Verilog HDL, this system simulates real world elevator logic. It is a 3 state FSM- IDLE, MOVE, DOOR, ensuring that the elevator only moves when necessary and stops at requested floors. The requst register- req_reg, allows the system to latch and store multiple floor calls. It includes automated directional control by incorporating edge case handling(for bottom most and topmost floors) to prevent boundary errors. 

The modelsim simulation and testbench results confirm current_floor changes in response to the requests wuth the door_open triggering only upon reaching the destination.
 
