Here is an example showing how to update the main server application and the database. This example assumes that the server was installed as described here i.e. from `HeliumManagement_20210420.exe`, created with `gam_create_MySQL_20201126.sql` and `gam_inserts_MySQL_20201126.sql`.

1. Download the latest version of the Helium Management Software from the HZB cloud. The 10th of January 2022, the latest version of the binary is called `HeliumManagement_20210420.exe`. Stop the server and copy this file in place of the previous version.

2. Download the latest version of the MySQL installer. The 10th of January 2022, the latest version is `gam_create_MySQL_20210818.sql`. This file contains the following release notes after the date of the installation:

> * //21.05.2021, KK: added table GAM_VERSION
> * //21.05.2021, KK: added IMG_FILENAME in table GAM_IMAGE
> * //18.08.2021, KK: added MEA_VALUE6 in table GAM_MEASUREMENT

3. 