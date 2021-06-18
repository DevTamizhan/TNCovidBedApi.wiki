# TNCovidBedApi.Models Namespace
Contains all the classes and interfaces to store the data downloaded from API

## Classes
### AddressDetail
Contains the address detail of hospital

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | CompareTo(AddressDetail other) | Compares two AddressDetail object for sorting | int |
| 2 | Equals(object obj) | Compares the equality of current AddressDetail with another object | bool | 
| 3 | GetHashCode() | Gets the hashcode of current AddressDetail | int |
| 4 | ToString() | Gets the JSON representation of AddressDetail object | string |

#### Properties
| S.No | Name | Return Type |
| ---- | ---- | ----------- |
| 1 | ID | string |
| 2 | Line1 | string |
| 3 | Line2 | string |
| 4 | Line3 | string |
| 5 | Taluk | Taluk |


***

### ContactDetail
Contains the contact details and timing to contact the hospital

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | CompareTo(ContactDetail other) | Compares two ContactDetail object for sorting | int |
| 2 | Equals(object obj) | Compares the equality of current ContactDetail with another object | bool | 
| 3 | GetHashCode() | Gets the hashcode of current ContactDetail | int |
| 4 | ToString() | Gets the JSON representation of ContactDetail object | string |

#### Properties
| S.No | Name | Return Type |
| ---- | ---- | ----------- |
| 1 | ContactName | string |
| 2 | ContactNumber | string |
| 3 | ID | string |
| 4 | Timing | string |

***

### CovidBedDetails
The bed details of different category of beds (ICU, Oxygen supported bed, Normal bed) in each hospital.

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | CompareTo(CovidBedDetails other) | Compares two CovidBedDetails object for sorting | int |
| 2 | Equals(object obj) | Compares the equality of current CovidBedDetails with another object | bool | 
| 3 | GetHashCode() | Gets the hashcode of current CovidBedDetails | int |
| 4 | ToString() | Gets the JSON representation of CovidBedDetails object | string |

#### Properties
| S.No | Name | Return Type |
| ---- | ---- | ----------- |
| 1 | AllotedICUBeds | long |
| 2 | AllotedNonO2Beds | long |
| 3 | AllotedO2Beds | long |
| 4 | BedsAllotedForCovidTreatment | long |
| 5 | ID | string |
| 6 | LastUpdatedBy | string |
| 7 | LastUpdatedByUser | string |
| 8 | LastUpdatedTime | long |
| 9 | OccupancyICUBeds | long |
| 10 | OccupancyNonO2Beds | long |
| 11 | OccupancyO2Beds | long |
| 12 | Remarks | string |
| 13 | StatusAsOf | long |
| 14 | TotalBedsInHospital | long |
| 15 | TotalVaccantBeds | long |
| 16 | UpdatedOn | long |
| 17 | UpdateMissedCount | long |
| 18 | VaccantICUBeds | long |
| 19 | VaccantNonO2Beds | long |
| 20 | VaccantO2Beds | long |

***

### District
The district object that is returned by Hospital Details API as well as District API

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | CompareTo(District other) | Compares two District object for sorting | int |
| 2 | Equals(object obj) | Compares the equality of current District with another object | bool | 
| 3 | GetHashCode() | Gets the hashcode of current District | int |
| 4 | ToString() | Gets the JSON representation of District object | string |

#### Properties
| S.No | Name | Return Type |
| ---- | ---- | ----------- |
| 1 | Code | string |
| 2 | ColorCode | string |
| 3 | CreatedAt | DateTime |
| 4 | ID | string |
| 5 | IsDeleted | bool |
| 6 | IsSpecial | Nullable&lt;bool&gt; |
| 7 | Name | string |
| 8 | ShortCode | string |
| 9 | SortOrder | int |
| 10 | State | object |
| 11 | StatusCode | string |
| 12 | SupportNumber | string |
| 13 | TamilName | string |
| 14 | UpdatedAt | DateTime |

***

### Hospital
Details about the hospital

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | CompareTo(Hospital other) | Compares two Hospital object for sorting | int |
| 2 | Equals(object obj) | Compares the equality of current Hospital with another object | bool | 
| 3 | GetHashCode() | Gets the hashcode of current Hospital | int |
| 4 | ToString() | Gets the JSON representation of Hospital object | string |

#### Properties
| S.No | Name | Return Type |
| ---- | ---- | ----------- |
| 1 | AddressDetail | AddressDetail |
| 2 | BedDetailProcessedDate | long |
| 3 | ContactDetails | List&lt;ContactDetail&gt; |
| 4 | District | District |
| 5 | FacilityType | string | 
| 6 | ID | string |
| 7 | LandLine | string |
| 8 | Last6HoursUpdate | long |
| 9 | Latitude | Nullable&lt;float&gt; |
| 10 | Longitude | Nullable&lt;float&gt; |
| 11 | MobileNumber | string |
| 12 | Name | string |
| 13 | PrimaryContactPerson | string |
| 14 | Type | HospitalType |
| 15 | UpdatedDateTime | long |

***

### HospitalType
MetaData about the hospital type regarding government or private

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | CompareTo(HospitalType other) | Compares two HospitalType object for sorting | int |
| 2 | Equals(object obj) | Compares the equality of current HospitalType with another object | bool | 
| 3 | GetHashCode() | Gets the hashcode of current HospitalType | int |
| 4 | ToString() | Gets the JSON representation of HospitalType object | string |

#### Properties
| S.No | Name | Return Type |
| ---- | ---- | ----------- |
| 1 | ID | string |
| 2 | IsDeleted | bool |
| 3 | Name | string |

***

### Pagination
The details about the page number, number of hospitals in each page

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | Equals(object obj) | Compares the equality of current HospitalType with another object | bool | 
| 2 | GetHashCode() | Gets the hashcode of current HospitalType | int |
| 3 | ToString() | Gets the JSON representation of HospitalType object | string |

#### Properties
| S.No | Name | Return Type |
| ---- | ---- | ----------- |
| 1 | PageLimit | ulong |
| 2 | PageNumber | long |
| 3 | SkipCount | long |
| 4 | TotalCount | long |

***

### RootBed
The root object that is returned by the Hospital Details API

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | CompareTo(RootBed other) | Compares two RootBed object for sorting | int |
| 2 | Equals(object obj) | Compares the equality of current RootBed with another object | bool | 
| 3 | GetHashCode() | Gets the hashcode of current RootBed | int |
| 4 | ToJSONString() | Gets the JSON representation of RootBed object | string |
| 5 | ToString() | Gets the JSON representation of RootBed object | string |

#### Properties
| S.No | Name | Return Type |
| ---- | ---- | ----------- |
| 1 | Errors | List&lt;object&gt; |
| 2 | Exception | object |
| 3 | Pagination | Nullable&lt;Pagination&gt; |
| 4 | Result | List&lt;Hospital&gt; |
| 5 | StatusCode | string |
| 6 | Warnings | object |

#### Static Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | ParseJSON(string data) | Parse the given JSON string to RootBed object | RootBed |

***

### RootDistrict
The root object that is returned by District details API

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | CompareTo(RootDistrict other) | Compares two RootDistrict object for sorting | int |
| 2 | Equals(object obj) | Compares the equality of current RootDistrict with another object | bool | 
| 3 | GetHashCode() | Gets the hashcode of current RootDistrict | int |
| 4 | ToJSONString() | Gets the JSON representation of RootDistrict object | string |
| 5 | ToString() | Gets the JSON representation of RootDistrict object | string |

#### Properties
| S.No | Name | Return Type |
| ---- | ---- | ----------- |
| 1 | Errors | List&lt;object&gt; |
| 2 | Exception | object |
| 3 | Pagination | Nullable&lt;Pagination&gt; |
| 4 | Result | List&lt;District&gt; |
| 5 | StatusCode | string |
| 6 | Warnings | object |

#### Static Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | ParseJSON(string data) | Parse the given JSON string to RootDistrict object | RootDistrict |

***

### Taluk

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | CompareTo(Taluk other) | Compares two Taluk object for sorting | int |
| 2 | Equals(object obj) | Compares the equality of current Taluk with another object | bool | 
| 3 | GetHashCode() | Gets the hashcode of current Taluk | int |
| 4 | ToString() | Gets the JSON representation of Taluk object | string |

#### Properties
| S.No | Name | Return Type |
| ---- | ---- | ----------- |
| 1 | Code | string |
| 2 | CreatedAt | DateTime |
| 3 | District | string |
| 4 | ID | string |
| 5 | IsDeleted | bool |
| 6 | Name | string |
| 7 | SortOrder | long |
| 8 | TamilName | string |
| 9 | UpdatedAt | DateTime |

***

## Enums

### BedStatus
Used to specify bed availability when accessing through API

System.Flags not enabled.

| String | Value |
| ------ | ----- |
| Available | 0 |
| NotAvailable | 1 |
| Anything | 2 |

***

### DistrictEnum
To specify the district that need to be downloaded in RequestHeader

System.Flags not enabled.

| String | Value | 
| ------ | ----- |
| Ariyalur | 0 |
| Chengalpattu | 1 |
| Chennai | 2 |
| Coimbatore | 3 |
| Cuddalore | 4 |
| Dharmapuri | 5 |
| Dindigul | 6 |
| Erode | 7 |
| Kallakurichi | 8 |
| Kancheepuram | 9 |
| Kanniyakumari | 10 |
| Karur | 11 |
| Krishnagiri | 12 |
| Madurai | 13 |
| Mayiladuthurai | 14 |
| Nagapattinam | 15 |
| Namakkal | 16 |
| Nilgiris | 17 |
| Perambalur | 18 |
| Pudukkottai | 19 |
| Ramanathapuram | 20 |
| Ranipet | 21 |
| Salem | 22 |
| Sivagangai | 23 |
| Tenkasi | 24 |
| Thanjavur | 25 |
| Theni | 26 |
| Thiruchirappalli | 27 |
| Thirupathur | 28 |
| Thiruvarur | 29 |
| Thoothukudi | 30 |
| Tirunelveli | 31 |
| Tiruppur | 32 |
| Tiruvallur | 33 |
| Tiruvannamalai | 34 |
| Vellore | 35 |
| Villupuram | 36 |
| Virudhunagar | 37 |

***

### FacilityType
To specify severity of cases handled in RequestHeader

System.Flags is enabled

| String | Value | 
| ------ | ----- |
| All | 0 |
| CH0 | 1 |
| CHC | 2 |
| CCC | 4 |
| ICCC | 8 |

***

### HospitalSortValue
To specify how the hospitals need to be sorted in RootBed.Result

System.Flags in not enabled

| String | Value | 
| ------ | ----- |
| Alphabetically | 0 |
| ICU_Availability | 1 | 
| Oxygen_Bed_Availability | 2 |
| Normal_Bed_Availability | 3 |

***


## Interfaces

### IRootResult
Common type for the root results returned by API.

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | ToJSONString() | Converts the current object to its equivalent JSON string | string |
