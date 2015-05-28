Satellite Finder Based on given data about the own position and global orientation calculate the relative position of a geostationary satellite has to be found. Calculate values for x,y,z-axis of a mobile satellite system and send the servo-control signals on 3 pins. While moving the system and changing its orientation the virtual satellite antenna must continuously aim at the satellite.


The components used:
**1- LSM303DLH 3D Compass and Accelerometer Carrier with Voltage Regulators.**
**2- Arduino Due**
**3- Servo Motor.**


**LSM303DLH 3D Compass and Accelerometer Carrier with Voltage Regulators:**
The LSM303DLH combines a digital 3-axis accelerometer and 3-axis magnetometer into a single package that is ideal for making a tilt-compensated compass. The six independent readings, whose sensitivities can be set in the ranges of ±2 to ±8 g and ±1.3 to ±8.1 gauss, are available through an I²C interface. This LSM303 carrier board includes voltage regulators and a level-shifting circuit that allows operation from 2.6 to 5.5 V, and the 0.1" pin spacing makes it easy to use with standard solderless breadboards and 0.1" perfboards.




Specifications
Dimensions: 0.5" × 0.9" × 0.1" (13 × 23 × 3 mm)
Weight without header pins: 0.84 g (0.03 oz)
Operating voltage: 2.6 to 5.5 V
Supply current: 10 mA
Output format (I2C):
Accelerometer: one 12-bit reading (left-justified) per axis
Magnetometer: one 12-bit reading (right-justified) per axis
Sensitivity range (configurable):
Accelerometer: ±2, ±4, or ±8 g
Magnetometer: ±1.3, ±1.9, ±2.5, ±4.0, ±4.7, ±5.6, or ±8.1 gauss



**Using the LSM303DLH**
**Connections**
A minimum of four connections are necessary to use the LSM303DLH: VIN, GND, SCL, and SDA. VIN should be connected to a 2.6 – 5.5 V source, GND to 0 volts, and SCL and SDA should be connected to an I²C bus operating at the same logic level as VIN.


**Pinout**
PIN	Description
VIN	This is the main 2.6 – 5.5 V power supply connection. The SCL and SDA level shifters pull the I²C bus high bits up to this level.
GND	The ground (0 V) connection for your power supply. Your I²C control source must also share a common ground with this board.
1V8	Regulated 1.8 V output. Almost 150 mA is available to power external components.
3V	Regulated 3.0 V output. Almost 300 mA is available to power external components.
SCL	Level-shifted I²C clock line: HIGH is VIN, LOW is 0 V
SDA	Level-shifted I²C data line: HIGH is VIN, LOW is 0 V
DRDY	Magnetometer data ready indicator, a 1.8V-logic-level output. HIGH (1.8 V) indicates magnetometer data can be read. LOW (0 V) indicates the magnetometer is writing new data to the data registers. This output is not level-shifted.
INT1	Inertial interrupt 1, a 1.8V-logic-level output. This output is not level-shifted.
INT2	Inertial interrupt 2, a 1.8V-logic-level output. This output is not level-shifted.

[See full details about Lsm303dlh 3d compass and accelerometer](https://www.pololu.com/product/1250)


**2- Arduino Due**
The Arduino Due is a microcontroller board based on the Atmel SAM3X8E ARM Cortex-M3 CPU. It is the first Arduino board based on a 32-bit ARM core microcontroller. It has 54 digital input/output pins (of which 12 can be used as PWM outputs), 12 analog inputs, 4 UARTs (hardware serial ports), a 84 MHz clock, a USB OTG capable connection, 2 DAC (digital to analog converters), 2 TWI, a power jack, an SPI header, a JTAG header, a reset button and an erase button. The Due is compliant with the Arduino 1.0 pinout; it has SDA and SCL pins near the AREF pin and an IOREF pin, which can be used by shields to detect the microcontroller board voltage.



**Summary**
Microcontroller: AT91SAM3X8E
Operating voltage: 3.3 V
Input voltage (recommended): 7-12 V
Input voltage (limits): 6-20 V
Digital I/O pins	: 54 (of which 12 provide PWM output)
Analog input pins: 12
Analog outputs pins (DAC): 2
Total DC output current on all I/O lines: 130 mA
DC current for 3.3V pin: 800 mA
DC current for 5V pin: 800 mA
Flash memory: 512 KB all available for the user application
SRAM	: 96 KB (two banks: 64 KB and 32 KB)
Clock speed: 84 MHz


**Dimensions**
Size:	4″ × 2.1″
Weight:	36 g
General specifications
Processor:	SAM3X8E @ 84MHz
RAM size:	96 Kbytes1
Program memory size:	512 Kbytes
Motor channels:	0
Minimum operating voltage:	7 V
Maximum operating voltage:	12 V
Reverse voltage protection?:	N
External programmer required?:	N


[see full details about Arduino Due](https://www.pololu.com/product/2193/specs)


[See The Circuit](https://www.dropbox.com/s/9xn38wysgn294pg/The%20Circuit.pdf?dl=0)


[See The Videos](https://www.dropbox.com/sh/htuu1hpfmnk415g/AAD2GUjNECwRT8vkOysh1xl9a?dl=0)


