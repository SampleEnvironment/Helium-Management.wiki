> [Wiki](Home) > [Measurement devices](Measurement-devices) > [Level meters](Level-meters)

The Gas Counter module class is used for the communications devices that are used to transmit the data from the gas counters to the HLM server through the base stations. The modules can be wireless or LAN_based.

The Gas Counter module class has a position type of 1.

This is an example of a gas counter module:

![gas counter module](gas_counter_module.PNG)

### Comments

Helium content is measured in liquid litres (meaning amount of Helium gas equivalent to that volume of Helium liquid).

### Measurements

| Measurement number  | Parameter being measured | Unit |
| ------------- | ------------- | ------------- |
| 1 | Level | percentage |
| 2 | Pressure | mbar |
| 3 | Battery | percentage |
| 4 | Battery Temperature | K |
| 5 | Helium content | litres |


## Level Meter object types

By default, the Level Meter object class has one object type, called Level meter default.