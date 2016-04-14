# Filters
Filters work as big `INCLUDES()` functions. If the json you write in your filter is *included* in the body of the message sent to OpenFn, any job using that filter as a trigger will prepare a submission. (It will only be sent to your destination system if you've set the job to "autoprocess", of course.)

### Filters

Receipt Filters are used to determine which receipts are matched against which JDs for processing. A receipt filter, in it's most basic form, is a string of JSON that is `inlcuded` in the receipt payload. If a JD uses the following receipt as it's `trigger`, receipt "A" will be processed by that JD, but receipt "B" will not:
#### Example Filter:
```json
{"formID":"patient_registration_v7"}
```

#### Receipt A:
```json
{"submissionDate":"2016-01-15", "formID":"patient_registration_v7", "name":"Michael Jordan", "dob":"1986-05-16", "medications": ["anaphlene","zaradood","morphofast"]}
```

#### Receipt B
```json
{"submissionDate":"2016-01-16", "formID":"patient_registration_v8", "name":"Larry Bird", "dob":"1982-03-21", "medications": ["anaphlene","zaradood","morphofast"]}
```

Since Receipt A `INCLUDES` `"formID":"patient_registration_v8"` it will be processed by our fictional job description.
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