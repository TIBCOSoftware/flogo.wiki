The properties are important aspect of any application. They enable configuration reusability across different components like activities/triggers across different flows. e.g. Log level for all LOG Message activities in given app to be set to INFO initially and later change to DEBUG.
Here is proposal to let Flogo developers define application level properties which can be used in:
* Activity Mappings
* Action Mappings
* Activity Configuration
* Trigger Configuration  

# Simple usecases
For simple usecases, following model should be sufficient.
```json
{
  "name": "FlogoApp",
  ....
  "properties": [
     {
       "name": <PROPERTY_NAME>, # Name of property
       "type": <PROPERTY_TYPE>, # Type of property. Supported Types - string, boolean, long, double, integer
       "defaultValue": <PROPERTY_DEFAULT_VALUE>
     }
   ],
 .....
}
```
These properties can be referenced by **$property.<PROPERTY_NAME>**

# Profiles
The profiles are very easy way to switch desired configuration without rebuilding your application. e.g. In dev environment you want to connect to a service running locally whereas in prod environment you want to use cloud service.
 
```json
{
  "name": "FlogoApp",
  ....
  "properties": [
     {
       "name": <PROPERTY_NAME>, # Name of property
       "type": <PROPERTY_TYPE>, # Type of property. Supported Types - String, Boolean, Long, Double, Integer
       "defaultValue": <PROPERTY_DEFAULT_VALUE>,
       "profile": {
          "<PROFILE_NAME1>": <PROPERTY_VALUE>,
          "<PROFILE_NAME2>": <PROPERTY_VALUE>,
          ......
       }
     }
   ],
 .....
}
```
A developer can switch to a certain profile by setting **FLOGO_APP_PROFILE_NAME** environment variable.
e.g. In following example, DB_URL property can use two different values based on profile configuration:
```
     {
       "name": "DB_URL"
       "type": "string"
       "defaultValue": "postges://localhost:5233/mydb", // Used when FLOGO_APP_PROFILE_NAME is not set
       "profile": {
          "prod": "postges://postrges.cloud.com/proddb" // Used when FLOGO_APP_PROFILE_NAME=prod is set
       }
     }
```

# Grouping of properties
Sometimes grouping of properties is desired for convenience and naming consistency. e.g. same DB_URL property name for both Inventory and Approval services instead of INVENTORY_SERVICE_DB_URL and APPROVAL_SERVICE_DB_URL 

```json
{
  "name": "FlogoApp",
  ....
  "properties": [
     {
       "name": <PROPERTY_NAME>, # Name of property
       "type": <PROPERTY_TYPE>, # Type of property. Supported Types - string, boolean, long, double, integer
       "group": <HIERARCHICAL_PATH>,
       "defaultValue": <PROPERTY_DEFAULT_VALUE>
     }
   ],
 .....
}
```
e.g. 
```
   [
     {
       "name": "DB_URL",
       "group": "services/inventory/postgres"
       "type": "string"
       "defaultValue": "postges://localhost:5233/mydb", // Used when FLOGO_APP_PROFILE_NAME is not set
       "profile": {
          "prod": "postges://postrges.cloud.com/proddb" // Used when FLOGO_APP_PROFILE_NAME=prod is set
       }
     },
     {
       "name": "DB_URL",
       "group": "services/approval/postgres"
       "type": "string"
       "defaultValue": "postges://localhost:5233/mydb", // Used when FLOGO_APP_PROFILE_NAME is not set
       "profile": {
          "prod": "postges://postrges.cloud.com/proddb" // Used when FLOGO_APP_PROFILE_NAME=prod is set
       }
     }
   ]
```
These properties can be referenced by **$property.services.approval.postgres.DB_URL** or **$property.services.inventory.postgres.DB_URL**
