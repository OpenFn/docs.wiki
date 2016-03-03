# Filters
Filters work as big `INCLUDES()` functions. If the json you write in your filter is *included* in the body of the message sent to OpenFn, any job using that filter as a trigger will prepare a submission. (It will only be sent to your destination system if you've set the job to "autoprocess", of course.)

## Sample Filters

#### Simple Filter, match receipts `WHERE` "formId" = "Robot_Photo_21.04.2015"
```json
{"formId":"Robot_Photo_21.04.2015"}
```

#### This AND that:
```json
{"formId":"Robot_Photo_21.04.2015", "secret_number":8}
```

#### Inside data[] array: Match only receipts `WHERE` "outlet_call" = "TRUE" AND "new_existing" = "Existing" from inside the "data" array
```json
{"data":[{"outlet_call":"TRUE","new_existing":"Existing"}]}
```

#### Inside form{} object: Match only receipts WHERE "@xmlns" = "http://openrosa.org/formdesigner/F3783C32-4296-442F-ABF9-xxx" from inside the "form" object:
```json
{"form":{"@xmlns":"http://openrosa.org/formdesigner/F3783C32-4296-442F-ABF9-xxx"}}
```