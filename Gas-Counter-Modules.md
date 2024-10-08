> [Wiki](Home) > [Measurement Devices](Measurement-devices) > [Gas Counter Modules](Gas-counter-modules)

## Description

The Gas Counter module class is used for the communications devices that are used to transmit the data from the gas counters to the HLM server through the base stations. The modules can be wireless or LAN_based.

| Position type | Display priority |
| ------------- | ------------- |
| 1 | 1 |

| Status | Meaning|
|-|-|
|0|inactive|
|1|new login|
|2|connected|
|3|login confirmed|
|4| |
|5|timeout|

_This is an example of a gas counter module:_

![gas counter module](gas_counter_module.PNG)

### Comments

Helium content is measured based on the corrected volume in liquid litres (meaning amount of Helium gas equivalent to that volume of Helium liquid).

### Measurements

| Measurement number  | Parameter being measured | Unit |
| ------------- | ------------- | ------------- |
| 1 | Counter Value | m³ |
| 2 | Volume | m³ |
| 3 | Pressure | mbar |
| 4 | Temperature | K |
| 5 | Corrected volume | litres (liquid) |
| 6 | Corrected volume | m³ |

## Gas counter module object types

By default, the Gas counter module object class has one object type, called **Gas counter module default**.