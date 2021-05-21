The latest version of the GAM database is available in versions for Oracle and MySQL. It runs under Oracle version 12 and newer and MySQL version 8.0.19 .

The main table in the database is the `GAM_OBJECT` table. This table represents an object, which is an individual piece of equipment used for helium management: an individual level meter, an individual cryostat, and so on.

Objects are classified into **object types**, which are themselves classified into **object classes**, which are classified into **functions**. There are many attributes in the `GAM_OBJECT` table, and many have their exact meaning determined by the class the object belongs to. 

For each object, the database can store measurements whose meaning is again defined by the object class. Each object can have its own display format, which specifies the levels at which alarms are activated for the values in the measurements.

In addition, the database stores relationships between individual devices, which are used for the graphical representation of the network on the web client.

Finally, the database has the `GAM_COORDINATE`, `GAM_DISPLAYGROUP`, `GAM_IMAGE` and `GAM_NETWORK` tables, which provide information used for the graphical UI representation of the helium management system.

Below you can see the Entity Relationship Diagram of the database:

![ERD](ERD.PNG)
