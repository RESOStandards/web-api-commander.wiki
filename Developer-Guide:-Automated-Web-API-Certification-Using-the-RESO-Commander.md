# Web API Certification Using the RESO Commander
## Getting Started
### Configuring the RESOScript File
### Testing Your RESOScript Configuration
### Automated Acceptance Testing
#### Running Automated Tests
##### Metadata Validation
###### Scenario: [REQ-WA103-END3 - Request and Validate Server Metadata](https://github.com/RESOStandards/web-api-commander/blob/e80d1fc17230ac65c297a36a1143d5e24c98c9c1/src/main/java/org/reso/certification/features/web-api/web-api-server-1.0.2.feature#L17-L31)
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
###### Scenario: [REQ-WA103-END2 - Data System Endpoint test](https://github.com/RESOStandards/web-api-commander/blob/e80d1fc17230ac65c297a36a1143d5e24c98c9c1/src/main/java/org/reso/certification/features/web-api/web-api-server-1.0.2.feature#L33-L41)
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
##### Response Validation
###### Scenario: [REQ-WA103-QR1 - Search Parameters: Select KeyOrKeyNumeric Field](https://github.com/RESOStandards/web-api-commander/blob/e80d1fc17230ac65c297a36a1143d5e24c98c9c1/src/main/java/org/reso/certification/features/web-api/web-api-server-1.0.2.feature#L43-L51)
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
###### Scenario: [REQ-WA103-QR3 - Query Support: $select](https://github.com/RESOStandards/web-api-commander/blob/e80d1fc17230ac65c297a36a1143d5e24c98c9c1/src/main/java/org/reso/certification/features/web-api/web-api-server-1.0.2.feature#L53-L62)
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
### Self-Assessment and Certification
### Automated Regression Testing and CI/CD Pipelines
#### Automated Regression Testing
#### Continuous Integration and Deployment (CI/CD)