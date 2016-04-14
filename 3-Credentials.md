# Credentials

Credentials are used to fetch metadata (form definitions and/or object descriptions) from your applications when creating a job description (JD) and used to perform database actions in your destination application when a receipt is used to generate a submission—or an attempt at a database operation in a destination application. They are a single JSON object, soon to be replaced with a flexible form.

Some systems (Salesforce, OpenMRS, DHIS2) require an instanceUrl, host, or ApiUrl. Leave off the final "/" in these Urls:
`https://login.salesforce.com` or `http://demo.openmrs.org/openmrs` or `https://play.dhis2.org`