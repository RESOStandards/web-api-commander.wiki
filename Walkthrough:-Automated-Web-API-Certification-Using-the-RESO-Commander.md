# Getting Started
This guide assumes you were able to successfully set up your local environment to run automated tests.

[See here](https://github.com/RESOStandards/web-api-commander/blob/master/README.md#automated-web-api-testing-beta) for more information. 

While a bit technical in places, it's not required that you understand how to code to understand how automated testing works. The intended audience is business and QA analysts, and tests should be clear at that level. 

For developers, [take a look at the underlying code if you would like to further understand the mechanics.](https://github.com/RESOStandards/web-api-commander/blob/e80d1fc17230ac65c297a36a1143d5e24c98c9c1/src/main/java/org/reso/certification/stepdefs/WebAPIServer_1_0_2.java). 


## Configuring the RESOScript File
In order to perform automated testing, a valid RESOScript file is required. 

A RESOScript file is an XML document that contains Client Settings, Parameters, and Requests. There are sample RESOScript files for both [Gold](https://github.com/RESOStandards/web-api-commander/blob/master/generic.gold.resoscript) and [Platinum](https://github.com/RESOStandards/web-api-commander/blob/master/generic.resoscript) Web API 1.0.2 certification. In order to use them, you need to provide a few values for your server. Eventually this step will be automated as well.

### Client Settings

[Client Settings](https://github.com/RESOStandards/web-api-commander/blob/26e2a3d915561d81283abfbffa367b083e3da355/generic.resoscript#L55-L85) define the following parameters:

| ClientSetting        | Sample Value(s)                        | Description                 |
|:---------------------|:---------------------------------------|:----------------------------|
| WebAPIURI            | https://api.server.com/OData           | OData Service Root          |
| AuthenticationType   | authorization_code, client_credentials | OAuth2 Auth Type            |
| BearerToken          | e340eu0onoethuu                        | OAuth2 `authorization_code` |
| ClientIdentification | yourUserName                           | OAuth2 `client_id`          |
| ClientSecret         | yourSecret                             | OAuth2 `client_secret`      |
| TokenURI             | https://api.server.com/token           | OAuth2 `token_uri`          |
| ClientScope          | read, write                            | Optional OAuth2 `scope`     |

As a side note, client settings will be converted to parameters in the near future. Keep an eye out for changes by watching the [repository](https://github.com/RESOStandards/web-api-commander). 

### Parameters
In the [parameters section](https://github.com/RESOStandards/web-api-commander/blob/master/generic.resoscript#L93-L256), you will fill some additional information regarding your URIs, resources, and fields to be used for testing. You don't have to fill in all of the parameters. There are many that are computed based on the values you provide in the items marked `REQUIRED`.

| Parameter            | Sample Value(s)                        | Description                 |
|:---------------------|:---------------------------------------|:----------------------------|
| EndpointResource     | Property, Member, Office, Member       | DD 1.7 Resource             |
| EndpointDataSystem   | https://api.server.com/OData/DataSystem| OAuth2 Auth Type            |
| KeyOrKeyNumericField | ListingKey, ListingKeyNumeric          | Resource Key Field Name     |
| KeyOrKeyNumericValue | 'abc123', 42                           | Key value for testing       |
| IntegerField         | BedroomsTotal                          | Integer field for testing   |
| SingleValueLookupField| PropertyType                          | Single Enumerated Field     |
| SingleValueLookupNamespace| PropertyEnums.PropertyType        | Local namespace for EnumType|
| SingleLookupValue    | Residential                            | Sample value for EnumType   |
| MultipleValueLookupField| Appliances                          | Multiple Enumeration field  |
| MultipleValueLookupNamespace| PropertyEnums.Appliances        | Local namespace for EnumType|
| MultipleLookupValue1| Refrigerator                            | Sample value for EnumType   |
| MultipleLookupValue2| Stacked                                 | Sample value for EnumType   |
| DateField           | ListingContractDate                     | Date type field name        |
| TimestampField      | ModificationTimestamp                   | Date time type field name   |
| StringField         | StreetName                              | String type field name      |
| ExpandField         | ListAgent                               | `$expand` field name        |
| GeoSpatialLatitudeField| Latitude                             | Decimal type field name     | | GeoSpatialLongitudeField| Longitude                           | Decimal Longitude field     | 
| GeoSpatialField| Coordinates                                  | Coordinates type if relevant| | GeoSpatialValue| 23.23432 12.23434                            | Longitude Latitude          | 

### Requests

[Requests are predefined queries](https://github.com/RESOStandards/web-api-commander/blob/26e2a3d915561d81283abfbffa367b083e3da355/generic.resoscript#L259-L616) that run for the purposes of testing. You will see the requests with the client settings and parameter substitutions made during automated testing. This will be discussed in a later section. 

Requests are fixed and don't change format, only parameters change. The `RequestId` field is the RESO test requirement ID. We are working to make these more user-friendly.



## Testing Your RESOScript Configuration
## Automated Acceptance Testing

### Metadata Validation
#### Scenario: [REQ-WA103-END3 - Request and Validate Server Metadata](https://github.com/RESOStandards/web-api-commander/blob/e80d1fc17230ac65c297a36a1143d5e24c98c9c1/src/main/java/org/reso/certification/features/web-api/web-api-server-1.0.2.feature#L17-L31)
```gherkin
  @REQ-WA103-END3 @core @2.4.1 @core-endorsement @metadata
  Scenario: REQ-WA103-END3 - Request and Validate Server Metadata
    When XML Metadata are requested from the service root in "ClientSettings_WebAPIURI"
    Then the server responds with a status code of 200
    And the server has an OData-Version header value of "4.0" or "4.01"
    And the XML Metadata response is valid XML
    And the XML Metadata returned by the server are valid
    And Edm metadata are requested from the service root in "ClientSettings_WebAPIURI"
    Then the server responds with a status code of 200
    And the server has an OData-Version header value of "4.0" or "4.01"
    And the Edm metadata returned by the server are valid
    And the metadata contains a valid service document
    And the given "Parameter_EndpointResource" resource exists within "Parameter_DD17_WellKnownResourceList"
    And the metadata contains the "Parameter_EndpointResource" resource
    And the metadata contains at least one resource from "Parameter_WebAPI102_RequiredResourceList"
```
#### Scenario: [REQ-WA103-END2 - Data System Endpoint test](https://github.com/RESOStandards/web-api-commander/blob/e80d1fc17230ac65c297a36a1143d5e24c98c9c1/src/main/java/org/reso/certification/features/web-api/web-api-server-1.0.2.feature#L33-L41)
```gherkin
  @REQ-WA103-END2 @core @2.4.1 @core-endorsement @datasystem
  Scenario: REQ-WA103-END2 - Data System Endpoint test
    Given valid metadata have been retrieved    
    When a GET request is made to the resolved Url in "REQ-WA103-END2"
    Then the server responds with a status code of 200
    And the server has an OData-Version header value of "4.0" or "4.01"
    And the response is valid JSON
    And the response has results
    And the results match the expected DataSystem JSON schema
```
### Response Validation
##### Scenario: [REQ-WA103-QR1 - Search Parameters: Select KeyOrKeyNumeric Field](https://github.com/RESOStandards/web-api-commander/blob/e80d1fc17230ac65c297a36a1143d5e24c98c9c1/src/main/java/org/reso/certification/features/web-api/web-api-server-1.0.2.feature#L43-L51)
```gherkin
  @REQ-WA103-QR1 @core @2.4.1 @query-functions-endorsement
  Scenario: REQ-WA103-QR1 - Search Parameters: Select KeyOrKeyNumeric Field
    Given valid metadata have been retrieved    
    When a GET request is made to the resolved Url in "REQ-WA103-QR1"
    Then the server responds with a status code of 200
    And the server has an OData-Version header value of "4.0" or "4.01"
    And the response is valid JSON
    And the response has singleton results in "Parameter_KeyOrKeyNumericField"
    And the provided "Parameter_KeyOrKeyNumericValue" is returned in "Parameter_KeyOrKeyNumericField"
```
#### Scenario: [REQ-WA103-QR3 - Query Support: $select](https://github.com/RESOStandards/web-api-commander/blob/e80d1fc17230ac65c297a36a1143d5e24c98c9c1/src/main/java/org/reso/certification/features/web-api/web-api-server-1.0.2.feature#L53-L62)
```
 @REQ-WA103-QR3 @core @2.4.2 @query-functions-endorsement
  Scenario: REQ-WA103-QR3 - Query Support: $select
    Given valid metadata have been retrieved    
    When a GET request is made to the resolved Url in "REQ-WA103-QR3"
    Then the server responds with a status code of 200
    And the server has an OData-Version header value of "4.0" or "4.01"
    And the response is valid JSON
    And the response has results
    And resource metadata for "Parameter_EndpointResource" contains the fields in the given select list
    And data are present for fields contained within the given select list
```
# Self-Assessment and Certification
# Automated Regression Testing and CI/CD Pipelines
## Automated Regression Testing
## Continuous Integration and Deployment (CI/CD)
## Tools That Provide a GUI for Automated Testing
### Intellij
### Eclipse
### Other Tools