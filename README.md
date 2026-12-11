# Adaptive Street Light Control Using Time and Environmental Illumination

## 1. Project Overview

The **Adaptive Street Light Control System** is an embedded systems project developed to improve energy efficiency through intelligent street lighting automation.

The system uses the **LPC2148 (ARM7) microcontroller**, Real-Time Clock (RTC), and Light Dependent Resistor (LDR) to manage street light operation based on predefined time schedules and surrounding environmental illumination.

A keypad-based configuration menu allows users to customize street light ON/OFF timings. An LCD provides real-time information about system operation and configured settings.

The primary objective is to minimize unnecessary electricity consumption while maintaining reliable and automated street lighting.

## 2. Project Objectives

- Develop an automated street lighting control system.
- Optimize electricity consumption.
- Implement time-based lighting schedules using RTC.
- Monitor environmental illumination using an LDR sensor.
- Provide user-configurable settings through a keypad.
- Display system information through an LCD.
- Implement interrupt-driven menu operations.

## 3. Hardware Requirements

| Component               | Purpose                       |
| ----------------------- | ----------------------------- |
| LPC2148 Microcontroller | Main control unit             |
| RTC Module              | Real-time clock management    |
| LDR Sensor              | Environmental light detection |
| LCD Display             | System status and information |
| Keypad                  | User input and configuration  |
| LEDs                    | Street light representation   |
| Buzzer                  | Audio indication              |

## 4. Software Requirements

- Programming Language: Embedded C
- Microcontroller: LPC2148 (ARM7)
- IDE: Keil µVision
- Flashing Tool: Flash Magic

## 5. Working Principle

The system works based on real-time information and environmental illumination. The RTC module continuously provides the current time, while the LDR sensor detects the surrounding light intensity. The LPC2148 microcontroller processes both the time information and sensor input to control the street lights automatically. Users can configure the street light ON/OFF timings through the keypad-based menu. Based on the configured schedule and environmental light conditions, the controller decides when to switch the street lights ON or OFF. The LCD displays the current time, configured timings, and system operating status. This process helps reduce unnecessary electricity consumption and improves the efficiency of street lighting.

## 6. Seasonal Time Configuration

The system supports different operating schedules according to seasonal requirements.

| Season | ON Time | OFF Time |
| ------ | ------- | -------- |
| Summer | 7:00 PM | 5:30 AM  |
| Rainy  | 6:00 PM | 6:00 AM  |
| Winter | 5:30 PM | 6:30 AM  |

*Note: The above timings are configurable project settings.*

## 7. System Features

- Automatic street light control.
- RTC-based scheduling.
- Environmental illumination monitoring.
- User-configurable timing settings.
- LCD-based status monitoring.
- Interrupt-driven menu interface.
- Energy-efficient lighting management.

## 8. Applications

- Smart city infrastructure.
- Residential street lighting.
- Public road lighting systems.
- Campus and institutional lighting.
- Automated outdoor lighting.

## 9. Future Enhancements

- IoT-based remote monitoring.
- Wireless control and communication.
- Energy consumption measurement.
- Centralized street light monitoring.
- Fault detection and reporting.

## 10. Conclusion

The Adaptive Street Light Control System demonstrates the application of embedded systems in intelligent lighting automation. By combining real-time scheduling with environmental illumination sensing, the system provides a flexible approach to reducing unnecessary power consumption and improving street lighting efficiency.

## 11. System Block Diagram

The following block diagram represents the overall architecture of the Adaptive Street Light Control System, showing the input devices, LPC2148 microcontroller, and output devices.

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/47f28d21-ce8f-4ff7-8997-7e517aa91a38" />



## 12. Author

**B. Thrinadh**

Project Domain: Embedded Systems

Microcontroller: LPC2148 (ARM7)

Programming Language: Embedded C.
