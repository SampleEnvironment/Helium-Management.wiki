# Helium Level Monitoring Database

1. [Introduction](#introduction)
2. [Overview of the database](#overview-of-the-database)
3. [Functions](#functions)
4. [Object classes](#object-classes)
5. [Object types](#object-types)
6. [Objects](#objects)
7. [Measurements](#measurements)
8. [Display formats](#display-formats)
9. [Object relationships](#object-relationships)
10. [Networks](#networks)
11. [Images](#images)
12. [Coordinates](#coordinates)
13. [Display groups](#display-groups)
14. [List of devices grouped by function](#list-of-devices-grouped-by-function)

## Introduction

The Helium Level Monitoring project is concerned with developing software for the management of helium for a large scale scientific facility. It is a collaboration of the HZB, ILL and ISIS, under the umbrella of the International Society for Sample Environment.

Helium is becoming increasingly rare and expensive. Therefore, smart management is needed in order to minimise losses, track expenses, and localise and fix leaks. 

The HLM software developed at HZB is responsible for tracking all the inputs and outputs in to the helium supply system, helium usage at individual experiments, helium levels in all types of vessels, and the flow of helium gas in recovery lines. Moreover, it allows for detecting overpressure in vessels and detecting warm/forgotten vessels.

The data is collected from the scales used for weighing incoming and outgoing Helium vessels, the wireless base stations, and the gas counters from the gas recovery lines.

The wireless base stations are wireless devices developed by HZB that use the XBEE protocol to communicated. They gather data from various level meters, cryostats, gas counters, etc., that are in the facility. These devices can be moved, and therefore the HLM software is also used for locating them.

The database stores the information to all of the measurements taken from devices, as well as information about every device, their model, type and display properties. It was developed by the team at HZB and currently runs on MySQL.

## Overview of the database

The main table in the database is the GAM_OBJECT table. This table represents an object, which is an individual piece of equipment used for helium management: an individual level meter, an individual cryostat, and so on.

Objects are classified into object types, which are themselves classified into object classes, which are classified into functions. There are many attributes in the GAM_OBJECT table, and many have their exact meaning determined by the class the object belongs to. 

For each object, the database can store measurements whose meaning is again defined by the object class. Each object can have its own display format, which specifies the levels at which alarms are activated for the values in the measurements.

In addition, the database stores relationships between individual devices, which are used for the graphical representation of the network on the web client.

Finally, the database has the GAM_COORDINATE, GAM_DISPLAYGROUP, GAM_IMAGE and GAM_NETWORK tables, which provide information used for the graphical UI representation of the helium management system.

## Functions

The GAM_FUNCTION table  represents the highest classification of objects, and it is based on the overall function or purpose that they fulfill.

As an example, storage represents a function, and all dewars, cryostats, gas bladders and so on belong to this category, as they all fulfill the same general purpose.

Functions are further divided into classes, so between the GAM_FUNCTION and GAM_OBJECTCLASS tables there is a one to many relationship with total participation, each function has one or more classes.

| Attribute name  | Attribute meaning | Data type | Notes |
| ------------- | ------------- | ------------- | ------------- |
| OF_ID  | ID of function  | Integer | It is the primary key, it cannot be null. | 
| OF_NAME  | Name of the function | String, up to 50 bytes in size | |
| OF_COMMENT | Comments related to this function | String, up to 1000 bytes in size | It is optional. |

## Object classes

While functions represent the overall purpose a device fulfills, the class represents general type of the device, irrespective of the manufacturer of said device. 

Thus, for the storage function, it has the classes: dewar, cryostat, gas bladder, compressed gas storage and gas bundle. For the indicator function, the classes are pressure sensor, thermometer and contamination sensor. Functions describe the overall purpose of the device, while the class describes the type of the device. The class groups all devices of the same type, regardless of the specific model and manufacturer.

Between the GAM_OBJECTCLASS and GAM_FUNCTION tables there is a many to one relationship with total participation, each function has one or more classes and each class must belong to a function. Classes are further divided into object types, and therefore between the GAM_OBJECTCLASS and GAM_OBJECTTYPE there is a one to many relationship with total participation, each class has one or more object types.

### Measurements and classes

The class of an object is important as it defines the meanings of the measurements taken for that device. A measurement can contain up to 5 values, and the meanings of those five values are defined by five attributes in the class table. These attributes describe what the numbers in the measurement mean.

### Icon attributes

The OC_ICONX attributes, where X is 0, 20, 40, 60 or 80, represent icons that are meant to be used for displaying object of this class depending on their current fill level. The current level of the object would be approximated to 0, 20, 40, 60 or 80 per cent, and the corresponding icon would be used. These attributes are not actually used by the web client made by HZB, but have been left it as an option if other facilities want to use it.

### Display Priority

The web client made at the HZB displays floor plans of a facility, with various fixed positions in it. Multiple objects can be located in the same position, and the fixed position itself is also an object. Therefore, the OC_DISPLAYPRIORITY attribute is used to prioritise objects of a certain class so that they are more likely to be displayed on the floor plan.

| Attribute name  | Attribute meaning | Data type | Notes |
| ------------- | ------------- | ------------- | ------------- |
| OC_ID  | ID of class  | Integer | It is the primary key, it cannot be null. | 
| OC_FUNCTION_ID  | ID of the function of this class | Integer | It is a foreign key to the primary key of the GAM_FUNCTION table, it cannot be null. |
| OC_NAME | Name of this class | String, up to 50 bytes in size | It cannot be null. |
| OC_POSITIONTYPE | ? | Integer, with 2 digits at most | It cannot be null. |
| OC_COMMENT | Comments related to this class | String, up to 1000 bytes in size | It is optional. |
| OC_MEASURETYPE1 | What the first value of a measurement represents, and its units of measurement | String, up to 100 bytes in size | It is optional. |
| OC_MEASURETYPE2 | What the second value of a measurement represents, and its units of measurement | String, up to 100 bytes in size | It is optional. |
| OC_MEASURETYPE3 | What the third value of a measurement represents, and its units of measurement | String, up to 100 bytes in size | It is optional. |
| OC_MEASURETYPE4 | What the fourth value of a measurement represents, and its units of measurement | String, up to 100 bytes in size | It is optional. |
| OC_MEASURETYPE5 | What the fifth value of a measurement represents, and its units of measurement | String, up to 100 bytes in size | It is optional. |
| OC_ICON0 | The icon for representing the device when it is at 0% capacity ? | String, up to 500 bytes in size ? | It is optional. |
| OC_ICON20 | The icon for representing the device when it is at 20% capacity ? | String, up to 500 bytes in size ? | It is optional. |
| OC_ICON40 | The icon for representing the device when it is at 40% capacity ? | String, up to 500 bytes in size ? | It is optional. |
| OC_ICON60 | The icon for representing the device when it is at 60% capacity ? | String, up to 500 bytes in size ? | It is optional. |
| OC_ICON80 | The icon for representing the device when it is at 80% capacity ? | String, up to 500 bytes in size ? | It is optional. |
| OC_ICON_ALARM | ? | String, up to 500 bytes in size ? | It is optional. |
| OC_DSPLAYPRIORITY | Determines if objects of this class are prioritised when multiple objects are in the same position on a floor plan in the web client | Number, with at most one digit | It is optional. |
 
## Object types

As mentioned above, the GAM_OBJECTTYPE table represents the specific model of an object from a specific manufacturer. Therefore, an object that is a Helios 100A dewar is of object type Helios 100A, of object class dewar of function storage.

There is a many to one relationship with total participation between the GAM_OBJECTTYPE and GAM_OBJECTCLASS, each class has one or more types, and each type must belong to a class. Between the GAM_OBJECTTYPE and GAM_OBJECT tables there is a one to many relationship with total participation, each object type has one or more objects.

### Calibrations

For objects that store liquids, we want to measure their level. But these objects are not always perfect cylinders, and as a result the function from the level to the current volume of liquid is not a linear one. For example, if a vessel is more narrow in its middle portion, a 1 cm increase in the level will result in a smaller increase in liquid volume compared to if the 1 cm increase occured in the wider base of the object. In order to account for this, we have the optional OT_CALIB_X and OT_CALIB_Y FIELDS, which represent arrays of x and y coordinates, respectively. Each pair of values at the same index represent a breakpoint on the graph of the piecewise linear function between the level and the volume. 

| Attribute name  | Attribute meaning | Data type | Notes |
| ------------- | ------------- | ------------- | ------------- |
| OT_ID  | ID of type | Integer | It is the primary key, it cannot be null. | 
| OT_OBJECTCLASS_ID  | ID of the class of this type | Integer | It is a foreign key to the primary key of the GAM_OBJECTCLASS table, and it cannot be null. |
| OT_NAME | Name of this type | String, up to 50 bytes in size | It is optional. |
| OT_OUTOFOPERATION | ? | Integer with at most one digit| It is optional. |
| OT_VOLUME | ? | Number with a precision of 10 digits at most, and at most 4 decimal places | It is optional. |
| OT_SUBSTANCE | ? | String, up to 20 bytes in size | It is optional. |
| OT_COMMENT | Comment regarding this object type | String, up to 1000 bytes in size | It is optional. |
| OT_PRODUCER | The manufacturer of this type of device | String, up to 200 bytes in size | It is optional. |
| OT_MODEL | The model of this type of device | String, up to 200 bytes in size | It is optional. |
| OT_INTERNAL_TCOMP | ? | Integer from 0 to 9 | It is optional. |
| OT_TEMP_NORM | ? | Number with a precision of 10 digits at most, and at most 4 decimal places | It is optional. |
| OT_INTERNAL_PCOMP | ? | Integer from 0 to 9 | It is optional. |
| OT_STEP | ? | Number with a precision of 6 digits at most, and at most 4 decimal places | It is optional. |
| OT_CALIB_NPOINTS | The number of calibration points on the defining the calibration function | Integer with at most 3 digits | It is optional. |
| OT_CALIB_X | A string representing the array of coordinates on the x axis of each calibration point | String, up to 1000 bytes in size | It is optional. |
| OT_CALIB_Y | A string representing the array of coordinates on the y axis of each calibration point | String, up to 1000 bytes in size | It is optional. |
| OT_CALIB_NAME | ? | String, up to 200 bytes in size | It is optional. |

## Objects

## Measurements

## Display formats

## Object relationships

## Networks

## Images

## Coordinates

## Display groups

## List of devices grouped by function

[Coordinators](Coordinators)

[Balance devices](Balance-devices)

[Storage devices](Storage-devices)

[Gas flow meters](Gas-flow-meters)

[Positions](Positions)

[Measurement devices](Measurement-Devices)

[Indicators](Indicators)

[Valves](Valves)
