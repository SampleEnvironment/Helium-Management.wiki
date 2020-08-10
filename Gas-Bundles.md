> [Wiki](Home) > [Storage Devices](Storage-Devices) > [Gas Bundles](Gas-Bundles)

Gas bundles, also called gas bottles, are a type of container used to store pressurised gas. Its shape is a rounded cylinder. Gas bundles are used for Helium gas supply and for the transportation of the Helium gas to the liquefaction plant.

The Gas Tank class has a position type of 2 and a display priority of 2.

Here is what a gas bundle looks like:

![gas bundle](gas_bundle.PNG)

### Comments

The amount of gas in gas tanks is measured in litres.

### Measurements

| Measurement number  | Parameter being measured | Unit |
| ------------- | ------------- | ------------- |
| 1 | Pressure | mbar |
| 3 | Battery | percentage |
| 4 | Temperature | K |
| 5 | Helium content | litres |


## Gas Tank object types

By default, the Gas Tank object class has one object type, called Gas Tank Default. Its value of OT_VOLUME is 0. **Note:** In the SQL code for the database and in other places, this object typer might also be called Druckgasspeicher.