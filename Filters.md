# Filters
WIP

Match only receipts `WHERE` "outlet_call" = "TRUE" AND "new_existing" = "Existing" from inside the "data" array:
```json
{"data":[{"outlet_call":"TRUE","new_existing":"Existing"}]}
```

Match only receipts WHERE "@xmlns" = "http://openrosa.org/formdesigner/F3783C32-4296-442F-ABF9-xxx" from inside the "form" object:
```json
{"form":{"@xmlns":"http://openrosa.org/formdesigner/F3783C32-4296-442F-ABF9-xxx"}}
```