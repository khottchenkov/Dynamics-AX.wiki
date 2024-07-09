For the DMF export (not OData services), it is technically possible to generate data into a temporary table before the DMF service will export it via the Data entity.

For this purpose a Data entity should be build based on a temporary table and a new static method should be created to populate data.

An extension to the DMF should also be added to trigger that static method before the DMF reads the data from the Data entity.

**Important note:** such data entity line in the DMF project should NOT have active "Skip staging". Staging table is a must for this processing method.

Code for the DMF event handler class to trigger method preDMFExportToStaging on any data entity if it exists.

[Code example class](https://github.com/khottchenkov/Dynamics-AX/blob/main/AxClass_DREDMFEntityWriterClsHandler.xpp)

