> [Wiki](Home) > [Storage Devices](Storage-Devices) > [Vessels](Vessels)

## Description

The Vessel object class is for vessels, also called _dewars_, which mobile tanks specially made for storing liquid helium or nitrogen. They are insulated and therefore they keep the Helium at a low temperature.

The vessel class has a **position type** of 2 and no display priority.

_Example of a vessel:_

![vessel](dewar.PNG)

picture rights [Cryotherm](https://www.cryotherm-group.com/de/produkte/transport/produktinformation/stratos-sl)

### Comments

The amount of gas in vessels is measured in liquid litres. 

## Vessel object types

The Vessel object class has two object types by default: **Helium Vessel default** and **Nitrogen Vessel default**. These are default types for vessels storing liquid helium and nitrogen, respectively. Both object types have the value of `OT_VOLUME` at 100.

## Vessel object attributes

| Attribute | Type | Note|
|-|-|-|
| OB_ID | integer
| OB_OBJECTTYPE_ID | integer 
| OB_NAME | string
|OB_COMMENT|string
|OB_POSINFORMATION | string | name of the section the vessel is reserved for (see [Sections](https://github.com/SampleEnvironment/Helium-Management/wiki/Sections))
|OB_ACTIVE| boolean | 1 = is on campus (changed by balance program)
|OB_MINVALUE| double | Resistance in Ohm
|OB_MAXVALUE| double | Resistance in Ohm
|OB_CRITVALUE| double| minimum level for autofill in %
|OB_TARE|double|Tare in kg
|OB_SPAN1|double|analog pressure sensor
|OB_ZERO1|double|analog pressure sensor
|OB_ENABLED1|boolean|reservation active (see [Sections](https://github.com/SampleEnvironment/Helium-Management/wiki/Sections))
|OB_ENABLED2|boolean|parameters valid
|OB_ENABLED3|boolean|display reversed
|OB_SHORTINTERVAL|integer|short measurement interval in s (filling)
|OB_LONGINTERVAL|integer|long measurement interval in minutes (normal)
|OB_QUENCHTIME|integer|in ms
|OB_QUENCHCURRENT|integer|in mA
|OB_WAITTIME|integer|in ms
|OB_MEASCURRENT|integer|in mA
|OB_ADCLOOP|integer|number of cycles for integrations (40 is o.k.)
|OB_FILLTIMEOUT|integer|timeout for autofill in minutes
|OB_INSTALLED|TDateTime
|OB_SERNO|String