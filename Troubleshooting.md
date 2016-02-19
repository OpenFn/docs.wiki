# Troubleshooting

> What happens if my survey data from ODK needs to link to existing records in my Salesforce system but a respondent enters or selects an invalid `external ID`?

Great question, and don't worry, it happens all the time. Assuming you've already taken all possible measures to either pre-load external IDs in your ODK form or use more human-proof IDs (like barcodes and fingerprints) here's the flow of work:

1. Read the email, and inspect the reason for failure:
![email](https://raw.githubusercontent.com/wiki/OpenFn/core-docs/images/email.png)

2. 99% of failed submissions on OpenFn are due to `value mismatches`. The *collected* `id` in ODK doesn't match the *expected* `id` in Salesforce. You must now chose to either:

      A. Edit the source `id` in your `receipt` & retry the attempt.

      B. Edit the related `id` in your destination system & retry the attempt.

      C. Ignore the attempt—this source data will never reach your destination system.

Editing data in your destination system can be done through that system's interface. Many tools that act as `sources` (like ODK) do not allow for easy editing and re-submission of data. You can use OpenFn to edit the source data before retrying the attempt. See images below for the current error handling flow and a new form-based source data editor we've released in BETA.

![history](https://github.com/OpenFn/core-docs/blob/master/images/History.png)
![inspector_coll](https://github.com/OpenFn/core-docs/blob/master/images/Inspector_Collapsed.png)
![inspector_jobs](https://github.com/OpenFn/core-docs/blob/master/images/Inspector_Many_Jobs.png)
![inspector_exp](https://github.com/OpenFn/core-docs/blob/master/images/Inspector_Expanded.png)
![logs](https://github.com/OpenFn/core-docs/blob/master/images/Inspector_Logs.png)
![inspector](https://github.com/OpenFn/core-docs/blob/master/images/Inspector_Source.png)


## Common Error Messages
The most common error messages with English explanations are:
+ `DUPLICATE_VALUE: duplicate value found: ODK_uuid__c duplicates value on record with id: a0524000005wNw0` - The insert is blocked because you are attempting to create a new record with a unique field with the same value as an existing record.
+ `Required value missing`
+ `ExternalId not found`