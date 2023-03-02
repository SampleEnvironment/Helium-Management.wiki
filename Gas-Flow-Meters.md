> [Wiki](Home) > [Gas Flow Meters](Gas-Flow-Meters)

## Description

Gas flow meters are devices used to measure the flow of gas. 

## Gas counter object class

By default, there is only one object class for the Gas flow meter function in the database. That is the Gas counter class.

The Gas counter class has a **position type** of 1.

_Image of a gas counter:_

![gas counter](gas_counter.PNG)

### Comments

Gas counters measure the volume of gas in liquid litres, and the flow in liquid litres/hour.

## Gas counter object type

Each gas counter type needs its own object type in the data base. 

As example the settings for the default object type for gas counters "Gas counter default" is given below.
The attribute values specific to this object type are:

| Attribute name | Value |
| ------------- | ------------- |
| OT_INTERNAL_TCMOP | 0 |
| OT_TEMP_NORM | 288.15 |
| OT_INTERNAL_PCOMP | 0 |
| OT_PRESS_NORM | 1013 |
| OT_STEP | 1 |