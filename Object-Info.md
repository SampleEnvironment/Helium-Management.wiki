The table GAM_OBJECTINFO was introduced to the GAM database with version 1.3 end of 2023 in order to exchange information on single objects. 
This can be helpful to e.g.
* keep track of defect equipment and the necessary repair
* remind the acting personnel to e.g. control the parameter settings for a specific vessel.

#### Object info table

| Attribute name  | Attribute meaning | Data type | Mandatory | Notes |
| ------------- | ------------- | ------------- | ------------- |------------- |
| OI_ID  | ID of object info  | 24-bit Integer | Yes | It is the primary key. It is automatically incremented, no need to set it manually. | 
| OI_OBJECT_ID  | ID of the object to which the object info is related to | 24-bit Integer | Yes |  
| OI_DATE  | Date and time of the creation of the entry  | String showing date in YYYY-MM-DD hh:mm:ss format | Yes |
| OI_DATE_CHANGED  | Date and time of the installation of the version / update | String showing date in YYYY-MM-DD hh:mm:ss format | Yes |
| OI_USER_ID | Comments related to this version / update | String, up to 1000 bytes in size | No | This field may contain any information about the version / update and possibly who installed the version / update. |
| OI_USER_CHANGED_ID  | Minor version number | 24-bit Integer | Yes |
| OI_INFOTEXT  | Minor version number | 24-bit Integer | Yes |
| OI_INFOTYPE  | Minor version number | 24-bit Integer | Yes |
| OI_HIDE  | Minor version number | 24-bit Integer | Yes |


