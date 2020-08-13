> [Wiki](Home) > [Valves](Valves)

Valves are devices used to block or unblock the flow of liquids or gases, which is usually liquid or gas Helium for the HLM system. 

## Valve object class

By default, there is only one object class for the Valve function in the database. That is the Valve class.

The Gas counter class has a position type of 1.

## Comments

The measurements taken from valves indicate their status. The value is 1 if the valve is opened, 0 if the valve is closed, and -1 or -2 if the valve is in error.

### Measurements

| Measurement number  | Parameter being measured | Unit |
| ------------- | ------------- | ------------- |
| 1 | Valve open | none |

## Gas counter object type

By default, the Gas counter object class only has one object type in the database. It is called Gas counter default.
The attribute values specific to this object type are:

| Attribute name | Value |
| ------------- | ------------- |
| OT_INTERNAL_TCMOP | 0 |
| OT_TEMP_NORM | 288.15 |
| OT_INTERNAL_PCOMP | 0 |
| OT_PRESS_NORM | 1013 |
| OT_STEP | 1 |