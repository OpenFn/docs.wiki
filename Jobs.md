# Writing Jobs for OpenFn

A job defines the specific tasks or database actions to be performed on a matching receipt. In most cases, a job is a series of `create` or `upsert` actions that are run after a matching receipt arrives. The actions that can be performed for a given destination system are determined by that system's adaptor. Salesforce's adaptor, for example, has `create`, `upsert`, and `lookup`, actions.

Other than the expression tree, JDs have certain attributes that must be set:

1. "Inbox" - The inbox that a JD applies to.
2. "Trigger" - The receipt filter that triggers a JD.
3. "Destination App" -
4. "Destination Credential" - The credential that will be used to gain access to a destination system, both for finding destination object and field definitions and for performing the actions specified in the expression tree.
5. "Source App" -
5. "Source Credential" - The credential that will be used to fetch form definitions or object descriptions from your source application.
6. "Expression" - See below...
7. "Autoprocess?" - Receipts matching the trigger criteria will always be queued against this job description, but they will not be submitted to destination systems automatically unless this is set to 'true'.

#### Expressions (Visit the [Jobs](https://github.com/OpenFn/core/wiki/Jobs) page for full documentation.)

The following job expression will take a matching receipt and use data from that receipt to upsert a "Patient__c" record in Salesforce and create multiple new "Patient_Visit__c" (child to patient) records:

```js
upsert("Patient__c", "Patient_Id__c", fields(
  field("Patient_Id__c", dataValue("form.patient_ID")),
  lookup("Nurse__r", "Nurse_ID_code__c", dataValue("form.staff_id")),
  field("Phone_Number__c", dataValue("form.mobile_phone"))
)),
each(
  join("$.data.form.visits[*]", "$.references[0].id", "Id"),
  create("Visit__c", fields(
    field("Patient__c", dataValue("Id")),
    field("Date__c", dataValue("date")),
    field("Reason__c", dataValue("why_did_they_see_doctor"))
  ))
)
```


## Basics
Here we'll document how to write job expressions in detail.

### Functions(arguments)
- `each(JSON_path, operation(...))`
- `create(object__c, fields(...))`
- `upsert(object__c, external_id__c, fields(...))`
- `fields(...)`
- `field(destination_field_name__c, value)`
- `relationship(destination_relationship_name__r, external_id__c, sourceData)`
- `dataValue(JSON_path)` (you don't need `$.data.` anymore)
- `sourceValue(JSON_path)` (here you still need `$.data.`)
- `merge(JSON_path, fields(...)`

## language-common
The expressions that (almost) every adaptor uses: `dataValue/1`, `merge/3`, etc...


### Accessing the "data array" from Open Data Kit
Notice how we use "each" to get data from each item inside the "data array" in ODK.
```
each(
    "$.data.data[*]",
    create("ODK_Submission__c", fields(
        field("Site_School_ID_Number__c", dataValue("school")),
        field("Date_Completed__c", dataValue("date")),
        field("comments__c", dataValue("comments")),
        field("ODK_Key__c", dataValue("*meta-instance-id*"))
    ))
)
```

## language-salesforce
`create/2`, `upsert/3` and `relationship/3`

### sample ODK to Salesforce job: create parent `transaction` and multiple child `line items`, bringing `time_end` and `parentId` onto the line items.
```js
 each(
    dataPath("data[*]"),
    combine(
        create("transaction__c", fields(
            field("Transaction_Date__c", dataValue("today")),
            relationship("Person_Responsible__r", "Staff_ID_Code__c", dataValue("person_code")),
            field("metainstanceid__c", dataValue("*meta-instance-id*"))
        )),
        each(
            merge(dataPath("line_items[*]"), fields(
                field("end", dataValue("$.data.time_end")),
                field("parentId", lastReferenceValue("id"))
            )),
            create("line_item__c", fields(
                field("transaction__c", dataValue("parentId")),
                field("Barcode__c", dataValue("product_barcode")),
                field("ODK_Form_Completed__c", dataValue("end"))
            ))
        )
    )
)
```

### Create many child records WITHOUT a repeat group in ODK
```js
each(
  "$.data.data[*]",
  combine(
    upsert("Outlet__c", "Outlet_Code__c", fields(
      field("Outlet_Code__c", dataValue("outlet_code")),
      field("Location__Latitude__s", dataValue("gps:Latitude")),
      field("Location__Longitude__s", dataValue("gps:Longitude"))
    )),
    create("Outlet_Call__c", fields(
      relationship("Outlet__r", "Outlet_Code__c", dataValue("outlet_code")),
      field("Trip__c", "a0FN0000008jPue"),
      field("Cash_Collection_Date__c", dataValue("due_date")),
      field("Customer_Signature__c", dataValue("customer_sig.url")),
      field("Invoice_Number__c", dataValue("invoiceno"))
      // etc.
    )),
    create("Line_Item__c", fields(
      relationship("Outlet_Call__r", "Invoice_Number__c", dataValue("invoiceno")),
      field("Stock_Balance__c", dataValue("stock_balance_del")),
      relationship("Product__r", "Unique_Product_Name__c", dataValue("del"))
    )),
    create("Line_Item__c", fields(
        relationship("Outlet_Call__r", "Invoice_Number__c", dataValue("invoiceno")),
        field("Stock_Balance__c", dataValue("stock_balance_str")),
        relationship("Product__r", "Unique_Product_Name__c", dataValue("str"))
    )),
    create("Line_Item__c", fields(
        relationship("Outlet_Call__r", "Invoice_Number__c", dataValue("invoiceno")),
        field("Stock_Balance__c", dataValue("stock_balance_ban")),
        relationship("Product__r", "Unique_Product_Name__c", dataValue("ban"))
    )),
    create("Line_Item__c", fields(
        // moar mappin' in here!
    ))
  )
)
```

## language-dhis2
`event/1`, `dataSet/1`

### Sample DHIS2 events API job:
```js
event(
  fields(
    field("program", "eBAyeGv0exc"),
    field("orgUnit", "DiszpKrYNg8"),
    field("eventDate", dataValue("properties.date")),
    field("status", "COMPLETED"),
    field("storedBy", "admin"),
    field("coordinate", {
      "latitude": "59.8",
      "longitude": "10.9"
    }),
    field("dataValues", function(state) {
      return [
        { "dataElement": "qrur9Dvnyt5", "value": dataValue("properties.prop_a")(state) },
        { "dataElement": "oZg33kd9taw", "value": dataValue("properties.prop_b")(state) },
        { "dataElement": "msodh3rEMJa", "value": dataValue("properties.prop_c")(state) }
      ]
    })
  )
)
```

### Sample DHIS2 data value sets API job:
```js
dataValueSet(
  fields(
    field("dataSet", "pBOMPrpg1QX"),
    field("orgUnit", "DiszpKrYNg8"),
    field("period", "201401"),
    field("completeData", dataValue("date")),
    field("dataValues", function(state) {
      return [
        { "dataElement": "f7n9E0hX8qk", "value": dataValue("prop_a")(state) },
        { "dataElement": "Ix2HsbDMLea", "value": dataValue("prop_b")(state) },
        { "dataElement": "eY5ehpbEsB7", "value": dataValue("prop_c")(state) }
      ]
    })
  )
)
```

## language-openmrs
`person/1`, `patient/1`

### sample openMRS expression, creates a person and then a patient
```
person(
  fields(
    field("gender", "F"),
    field("names", function(state) {
      return [{
        "givenName": dataValue("form.first_name")(state),
        "familyName": dataValue("form.last_name")(state)
      }]
    })
  )
),
patient(
  fields(
    field("person", lastReferenceValue("uuid")),
    field("identifiers", function(state) {
      return [{
        "identifier": "1234",
        "identifierType": "8d79403a-c2cc-11de-8d13-0010c6dffd0f",
        "location": "8d6c993e-c2cc-11de-8d13-0010c6dffd0f",
        "preferred": true
      }]
    })
  )
)
```

### Custom Javascript
You can write anything you want. Like this:
#### arrayToString
```js
      field("target_specie_list__c", function(state) {
        return Array.apply(
          null, sourceValue("$.data.target_specie_list")(state)
        ).join(', ')
      }),
```
It will take an array, and concatenate each item into a string with a ", " separator.

#### concatenation
```js
        field("ODK_Key__c", function (state) {
          return (
            dataValue("metaId")(state).concat(
              "(", dataValue("index")(state), ")"
            )
          )
        })
```
This will concatenate two values.

#### Nth reference ID
```js
field("parent__c", function(state) {
    return state.references[state.references.length-1].id
  })
```
If you ever want to get at the FIRST object you created, or the SECOND, or the Nth, for that matter, a function like this will do the trick. See how instead of taking the id of the "last" thing that was created in Salesforce, you're taking the id of the 1st thing, or 2nd thing if you replace "length-1" with "length-2".