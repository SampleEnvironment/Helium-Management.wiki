> [Wiki](Home) > [Measurement devices](Measurement-devices) > [Helium Level module](Helium-Level-module)

The Helium Level module class is a generic class for all readout modules used for any third party level meter. These modules are the communications devices that are used to transmit the data from the devices such as the cryostats to the HLM server through the base stations.

The ILM module class is used for the communications devices that are used to transmit the data from the cryostats to the HLM server through the base stations. The modules are connected to the cryostat through a wired connection and communicate with the base stations wirelessly.

The ILM module class has a position type of 2.

This is an example of an ILM module:

![ilm](ilm.PNG)

### Comments

Helium content is measured in liquid litres (meaning amount of Helium gas equivalent to that volume of Helium liquid).

### Measurements

| Measurement number  | Parameter being measured | Unit |
| ------------- | ------------- | ------------- |
| 1 | CH1 Level | % |
| 2 | CH2 Level | % |
| 3 | Ch3 Level | % |
| 4 | not used |  |
| 5 | Helium content | litres |

## ILM module object types

By default, the ILM module object class has one object type, called ILM module default.