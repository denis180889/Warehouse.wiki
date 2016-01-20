| URL | Method | Description | Input JSON | Output JSON (success) | Output JSON (failure) |
| --- |--------|-------------|------------|-----------------------|-----------------------|
|**/warehouse**| **POST** | Creates warehouse | {“name” : “name here”,“description” : “description here”,“longitude” : “value here”,“latitude” : “value here”,“capacity” : “value here”} | {“id” : “id here”}|{“code” : “WAREHOUSE_NAME_EXISTS”,“description” : “some more details here”}|
|**/warehouse**|**GET**|Returns lists of warehouses||{warehouses: {[{“id” : “id here”“name” : “name here”,“description” : “description here”,“longitude” : “value here”,“latitude” : “value here”,“capacity” : “value here”,“created” : “creation date”,“last activity” : “activity date”},{…},{…}]}}||
