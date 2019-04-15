# FHIRFilter

FHIRFilter is a RESTful API service to provide filtering service from data element level to resource level. The API document is available in https://apps.hdap.gatech.edu/fhirfilter 

[Video Tutorial](https://youtu.be/ZF56AXQpgj8)

## JSON Filter Configuration
Filter is defined using JSON. Please see the below for a template.

`{
  "id": "<id in Long>"
  "profileName": "<profile_name">,
  "entryToRemove":[{<fhirResource>}]
}`

<fhirResource> is JSON representation of FHIR resource that user wants to match and redact. resourdeType must be primitive FHIR resource such as Patient, Observation, etc. Bundle, composite, or message like resources are not allowed. 

If <fhirResource> has only "resourceType" key with value set to the name of FHIR resource, then the resource will be redacted. 

### Redacting Data Elements in FHIR Resource
If user wants to remove only elements within FHIR resource, the value can be set to null. Please see below.

`{  
   "profileName":"patient_redaction",
   "entryToRemove":[  
      {  
         "resourceType":"Patient",
         "name":null,
         "gender":null,
         "birthDate":null
      }
   ]
}`

Please note that there is no "id" defined. "id" is only required for UPATE/READ/DELETE. For CRETE, "id" is not required.

The element with null value will make fhirfilter to remove that element from FHIR resource(s).

### Replacing Data Elements in FHIR Resource
To replace the value to some string, "^" needs to be added to the key name and value should be valid format.

`{  
   "profileName":"patient_redaction",
   "entryToRemove":[  
      {  
         "resourceType":"Patient",
         "^name":"NAME_MASKED",
      }
   ]
}`

### Redacting FHIR Resources
To redact entire resource(s), add data elements to be used for matching (null should not be used). All data elements are considered as AND. And, they are all case-sensitive. For example, if user wants to redact Condition with ICD-9 428.0, then filter can be specified as the follow,

`{
    "profileName": "<profile name>",
    "entryToRemove": [
        {
            "resourceType": "Condition",
            "code": {
                "coding": [
                    {
                        "system": "http://hl7.org/fhir/sid/icd-9-cm",
                        "code": "428.0"
                    }
                ]
            }
        }
    ]
}`

"entryToRemove" is a list. Thus, multiple resource definitions can be added to a filter profile. 

## Apply Filter to FHIR resource(s)
POST /apply API is used to submit FHIR resources and apply configured filter(s). Entire filter set can be apply if POST /apply is used. If user wants to hand-pick the filters, then POST /apply/<id>,..,<id> can be used. <id>,<id> is comma separated list of filter ids that user wants to use for filtering process.

POST /apply does not require credential to submit FHIR data.

## Credential to Manage JSON filters
All /manage API requires BASIC AUTH credential in the header. Username and password will be provided upon request for https://apps.hdap.gatech.edu/fhirfilter/manage/
