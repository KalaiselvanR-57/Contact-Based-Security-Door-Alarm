# Contact-Based-Security-Door-Alarm
A simple, cost-effective, and reliable security alarm system that triggers when a door or window is opened, using a magnetic reed switch without the need for a microcontroller.

🚀 Project Overview
This project focuses on the fundamentals of electronic circuit design to create a functional security device with minimal components. It's an excellent example of solving a practical problem with efficient, low-power electronics.

🛠️ Hardware Components
Core IC: 555 Timer

Sensor: Magnetic Reed Switch

Alert: Buzzer (Piezo)

Power: 9V Battery

Other: Resistors, Capacitors, Breadboard/PCB

⚙️ Design & Simulation
Design Tool: Proteus Design Suite

Simulation: Circuit was simulated before physical prototyping to verify functionality.

Key Concept: Using the 555 Timer in Monostable mode to create a timed alarm pulse.

🔧 How It Works
Standby State: The circuit consumes minimal power while the reed switch is closed (magnet near).

Trigger Event: When the door/window opens, the reed switch opens, triggering the 555 timer.

Alarm Activation: The 555 timer output goes high for a set duration, activating the buzzer and creating an audible alarm.

💡 Design Highlights
Low Power Consumption: Ideal for battery-operated applications.

Cost-Effective: Uses inexpensive, readily available components.

No Programming Required: A pure hardware solution, making it robust and simple
