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

## Automated Acceptance Testing
The following sample requests are used during Web API Core 1.0.2 Certification. These were generated using a sample RESOScript and the [`--generateQueries`](https://github.com/RESOStandards/web-api-commander/tree/issue-34-web-api-core-tests#displaying-queries-for-resoscript-files) option in the RESO Commander.

Sample responses coming soon.

### [metadata-validation](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.jo7d70kfyoed)
URL: https://api.reso.org/OData/$metadata
  

### [service-document](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.iqxcll3pmjzf)
URL: https://api.reso.org/OData/
  

### [fetch-by-id](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.l07suj5yhbu8)
URL: https://api.reso.org/OData/Property('12345')?$select=ListingKey
  

### [select](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.sm4qb1duzzdk)
URL: https://api.reso.org/OData/Property?$select=ListingKey,BedroomsTotal
  

### [top](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.dg94p873gku8)
URL: https://api.reso.org/OData/Property?$top=5
  

### [skip](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.yazzz3z603vj)
URL: https://api.reso.org/OData/Property?
  

### [orderby-timestamp-asc](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.yazzz3z603vj)
URL: https://api.reso.org/OData/Property?$top=20&$select=ListingKey,BedroomsTotal,ModificationTimestamp&$orderby=ModificationTimestamp asc
  

### [orderby-timestamp-desc](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.vgwze1sidbix)
URL: https://api.reso.org/OData/Property?$top=20&$select=ListingKey,BedroomsTotal,ModificationTimestamp&$orderby=ModificationTimestamp desc
  

### [orderby-timestamp-asc-filter-int-gt](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.22gogwhvifij)
URL: https://api.reso.org/OData/Property?$top=20&$select=ListingKey,BedroomsTotal,ModificationTimestamp&$orderby=ModificationTimestamp asc&$filter=BedroomsTotal gt 3
  

### [orderby-timestamp-desc-filter-int-gt](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.gw2zp2j0ag55)
URL: https://api.reso.org/OData/Property?$top=20&$select=ListingKey,BedroomsTotal,ModificationTimestamp&$orderby=ModificationTimestamp desc&$filter=BedroomsTotal gt 3
  

### [filter-int-and](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.nuamqi6q65au)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,BedroomsTotal&$filter=BedroomsTotal gt 3 and BedroomsTotal lt 10
  

### [filter-int-or](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.vxfyykvyp7xz)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,BedroomsTotal&$filter=BedroomsTotal lt 10 or BedroomsTotal gt 3
  

### [filter-int-not](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.1w6dhoifo1ez)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,BedroomsTotal&$filter=not (BedroomsTotal le -1)
  

### [filter-int-eq](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.fk2iwo7syrgp)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,BedroomsTotal&$filter=BedroomsTotal eq 3
  

### [filter-int-ne](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.u20hu9rwt65n)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,BedroomsTotal&$filter=BedroomsTotal ne 3
  

### [filter-int-gt](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.1ru9cseylfql)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,BedroomsTotal&$filter=BedroomsTotal gt 3
  

### [filter-int-ge](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.mbdvk6jbrabm)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,BedroomsTotal&$filter=BedroomsTotal ge 3
  

### [filter-int-lt](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.10q3n1i8qlhs)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,BedroomsTotal&$filter=BedroomsTotal lt 3
  

### [filter-int-le](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.pq0yrgu7z4bo)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,BedroomsTotal&$filter=BedroomsTotal le 3
  

### [filter-decimal-eq](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.x93wb26ke2w7)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ListPrice&$filter=ListPrice eq 0.00
  

### [filter-decimal-ne](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.fzsho2iff947)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ListPrice&$filter=ListPrice ne 0.00
  

### [filter-decimal-gt](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.1xs4l73x7gyx)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ListPrice&$filter=ListPrice gt 0.00
  

### [filter-decimal-ge](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.rwfh21srbyua)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ListPrice&$filter=ListPrice ge 0.00
  

### [filter-decimal-lt](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.8udypkz8omk6)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ListPrice&$filter=ListPrice lt 1234567.89
  

### [filter-decimal-le](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.kstzmdcs83da)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ListPrice&$filter=ListPrice le 1234567.89
  

### [filter-date-eq](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.cnosb7c5smzu)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ModificationTimestamp&$filter=ModificationTimestamp eq 2019-12-31
  

### [filter-date-ne](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.a49eh1drg01y)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ModificationTimestamp&$filter=ModificationTimestamp ne 2019-12-31
  

### [filter-date-gt](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.4lr0sryuq6wy)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ModificationTimestamp&$filter=ModificationTimestamp gt 2019-12-31
  

### [filter-date-ge](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.vl7cagixzxyg)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ModificationTimestamp&$filter=ModificationTimestamp ge 2019-12-31
  

### [filter-date-lt](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.f1x77qv3ro6)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ModificationTimestamp&$filter=ModificationTimestamp lt 2019-12-31
  

### [filter-date-le](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.f1x77qv3ro6)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ModificationTimestamp&$filter=ModificationTimestamp le 2019-12-31
  
### [filter-datetime-eq](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.rymdqheys2og)
Resolved URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ModificationTimestamp&$filter=ModificationTimestamp eq 2019-12-31T23:55:55-09:00

  
### [filter-datetime-ne](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.87jbrsczx9ve)
Resolved URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ModificationTimestamp&$filter=ModificationTimestamp ne 2019-12-31T23:55:55-09:00


### [filter-datetime-gt](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.444p16foyyo6)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ModificationTimestamp&$filter=ModificationTimestamp gt 2019-12-31T23:55:55-09:00
  

### [filter-datetime-ge](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.3npz93m9lfgv)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ModificationTimestamp&$filter=ModificationTimestamp ge 2019-12-31T23:55:55-09:00
  

### [filter-datetime-lt](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.dgprf6vw28t4)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ModificationTimestamp&$filter=ModificationTimestamp lt now()
  

### [filter-datetime-le](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.h8u88pbduygq)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,ModificationTimestamp&$filter=ModificationTimestamp le now()
  

### [filter-enum-single-has](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.p5mef4xhibfv)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,PropertyType&$filter=PropertyType has PropertyEnums.PropertyType'Residential'
 

### [filter-enum-single-eq](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.8319ryx8k97z)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,PropertyType&$filter=PropertyType eq PropertyEnums.PropertyType'Residential'
  

### [filter-enum-single-ne](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.6ojysrq5in6)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,PropertyType&$filter=PropertyType ne PropertyEnums.PropertyType'Residential'


### [filter-enum-multi-has](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.k4h6l3jvlqan)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,Appliances&$filter=Appliances has PropertyEnums.Appliances'Refrigerator'


### [filter-enum-multi-has-and](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.jmpdg3mx1nab)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,Appliances&$filter=Appliances has PropertyEnums.Appliances'Refrigerator' and Appliances has PropertyEnums.Appliances'Stacked'

  
### [filter-coll-enum-any](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.bk35bwoaq93x)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,Appliances&$filter=Appliances/any(enum:enum eq PropertyEnums.Appliances'Refrigerator')


### [filter-coll-enum-all](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.kwc6nfl4yky9)
URL: https://api.reso.org/OData/Property?$top=5&$select=ListingKey,Appliances&$filter=Appliances/all(enum:enum eq PropertyEnums.Appliances'Refrigerator')


### [response-code-400](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.7xbhshm2ixkx)
URL: https://api.reso.org/OData/Property?$filter=BadField eq 'SoBad'


### [response-code-404](https://docs.google.com/document/d/1btCduOpWWzeadeMcSviA8M9dclIz23P-bPUGKwcD0NY/edit#heading=h.fsy9efbzkqbf)
URL: https://api.reso.org/OData/ResourceNotFound

# Self-Assessment and Certification
# Tools That Provide a GUI for Automated Testing
## Intellij
## Eclipse
## Other Tools