> [Wiki](Home) > [Measurement devices](Measurement-devices) > [ILM modules](ILM-modules)

The ILM module class is used for the communications devices that are used to transmit the data from the cryostats to the HLM server through the base stations. The modules are connected to the cryostat through a wired connection and communicate with the base stations wirelessly.

The ILM module class has a position type of 2.

This is an example of an ILM module:

![gas counter module](gas_counter_module.PNG)

### Comments

Helium content is measured based on corrected volume in liquid litres (meaning amount of Helium gas equivalent to that volume of Helium liquid).

### Measurements

| Measurement number  | Parameter being measured | Unit |
| ------------- | ------------- | ------------- |
| 1 | Counter Value | m³ |
| 2 | Volume | m³ |
| 3 | Pressure | mbar |
| 4 | Temperature | K |
| 5 | Corrected volume | litres |

## Level Meter object types

By default, the Gas counter module object class has one object type, called Gas counter module default.