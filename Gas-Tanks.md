> [Wiki](Home) > [Storage Devices](Storage-Devices) > [Gas Tanks](Gas-Tanks)

Gas tanks are a type of compressed gas storage devices used to store helium gas at a high pressure for longer periods of time. The helium gas comes from the recovery lines through a gas bladder. It is stored in gas tanks for longer periods of time until it can be sent to a liquefier.

The Gas Tank class has a position type of 1 and a display priority of 2.

Here is what a gas tank looks like:


### Comments

The amount of gas in gas bladders is measured in liquid litres. A liquid litre refers to the amount of gas equivalent to one litre of liquid Helium.

### Measurements

| Measurement number  | Parameter being measured | Unit |
| ------------- | ------------- | ------------- |
| 1 | Pressure | mbar |
| 3 | Battery | percentage |
| 4 | Temperature | K |
| 5 | Helium content | litres |


## Gas Tank object types

By default, the Gas Tank object class has one object type, called Gas tank default. Its value of OT_VOLUME is 0. **Note:** In the SQL code for the database and in other places, this object typer might also be called Druckgasspeicher.