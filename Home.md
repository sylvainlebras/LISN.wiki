# Enabling EMC measurement

## What is a LISN ?
The Line impedance stabilisation network is a "special low-pass filter", a tool to power your electronic equipment while assessing EMC compliance.<p>
It provides a reproductible test setup and a known impedance in both common and differential mode.<p>
It enables you to start your own EMC investigation like you would do in an EMC test lab.

![LISN picture](https://raw.githubusercontent.com/sylvainlebras/LISN/master/Lisn-RevA-Medium.JPG)

## Specifications and Usage

Specifications are flexible, By assembling variants you can turn it into a : <p>
CISPR25 150kHz - 30 MHz Line impedance stabilization network<p>

For AC mesaurements the rated voltage is 230 Vrms, but to avoid leakage current this LISN must be used with an insulation transformer.
![Line impédance stabilisation network AC power connection](https://raw.githubusercontent.com/sylvainlebras/LISN/master/pictures/LISN-Power-connection.png)

For DC measurement the Voltage limit is 250 Volts, 
Rated current is 9 Amps.

## Usage of the board

**Measurements past 60 VDC and 48 VAC are dangerous and may require a specific training in your country**

Always terminate the unsused channel with 50 Ohms termination resistor.
Always use transient limiter to protect you device







