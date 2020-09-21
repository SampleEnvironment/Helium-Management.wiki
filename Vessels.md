> [Wiki](Home) > [Storage Devices](Storage-Devices) > [Vessels](Vessels)

## Description

The Vessel object class is for vessels, also called _dewars_, which mobile tanks specially made for storing liquid helium or nitrogen. They are insulated and therefore they keep the Helium at a low temperature passively.

The vessel class has a **position type** of 2 and no display priority.

_Example of a vessel:_

![vessel](dewar.PNG)

### Comments

The amount of gas in vessels is measured in liquid litres. 

## Vessel object types

The Vessel object class has two object types by default: **Helium Vessel default** and **Nitrogen Vessel default**. These are default types for vessels storing liquid helium and nitrogen, respectively. Both object types have the value of `OT_VOLUME` at 100.