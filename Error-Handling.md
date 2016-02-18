# Error Handling

> What happens if my survey data from [ODK](www.opendatakit.org) needs to link to existing records in my [Salesforce](www.salesforce.com) system but a respondent enters or selects an invalid `external ID`?

Great question, and don't worry, it happens all the time. Assuming you've already taken all possible measures to either pre-load external IDs in your ODK form or use more human-proof IDs (like barcodes and fingerprints) here's the flow of work:

1. You'll get an email that looks like this:
![email](http://s21.postimg.org/o2n2ak5ye/email.jpg)