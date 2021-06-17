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
| S.No | Name | Description | Return Type |
| ---- | ---- | ----------- | ----------- |

***

### ContactDetail
Contains 

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | CompareTo(ContactDetail other) | Compares two ContactDetail object for sorting | int |
| 2 | Equals(object obj) | Compares the equality of current ContactDetail with another object | bool | 
| 3 | GetHashCode() | Gets the hashcode of current ContactDetail | int |
| 4 | ToString() | Gets the JSON representation of ContactDetail object | string |

#### Properties
| S.No | Name | Description | Return Type |
| ---- | ---- | ----------- | ----------- |

***

### CovidBedDetails

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | CompareTo(CovidBedDetails other) | Compares two CovidBedDetails object for sorting | int |
| 2 | Equals(object obj) | Compares the equality of current CovidBedDetails with another object | bool | 
| 3 | GetHashCode() | Gets the hashcode of current CovidBedDetails | int |
| 4 | ToString() | Gets the JSON representation of CovidBedDetails object | string |

#### Properties
| S.No | Name | Description | Return Type |
| ---- | ---- | ----------- | ----------- |

***

### District

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | CompareTo(District other) | Compares two District object for sorting | int |
| 2 | Equals(object obj) | Compares the equality of current District with another object | bool | 
| 3 | GetHashCode() | Gets the hashcode of current District | int |
| 4 | ToString() | Gets the JSON representation of District object | string |

#### Properties
| S.No | Name | Description | Return Type |
| ---- | ---- | ----------- | ----------- |

***

### Hospital

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | CompareTo(Hospital other) | Compares two Hospital object for sorting | int |
| 2 | Equals(object obj) | Compares the equality of current Hospital with another object | bool | 
| 3 | GetHashCode() | Gets the hashcode of current Hospital | int |
| 4 | ToString() | Gets the JSON representation of Hospital object | string |

#### Properties
| S.No | Name | Description | Return Type |
| ---- | ---- | ----------- | ----------- |

***

### HospitalType

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | CompareTo(HospitalType other) | Compares two HospitalType object for sorting | int |
| 2 | Equals(object obj) | Compares the equality of current HospitalType with another object | bool | 
| 3 | GetHashCode() | Gets the hashcode of current HospitalType | int |
| 4 | ToString() | Gets the JSON representation of HospitalType object | string |

#### Properties
| S.No | Name | Description | Return Type |
| ---- | ---- | ----------- | ----------- |

***

### Pagination

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | CompareTo(HospitalType other) | Compares two HospitalType object for sorting | int |
| 2 | Equals(object obj) | Compares the equality of current HospitalType with another object | bool | 
| 3 | GetHashCode() | Gets the hashcode of current HospitalType | int |
| 4 | ToString() | Gets the JSON representation of HospitalType object | string |

#### Properties
| S.No | Name | Description | Return Type |
| ---- | ---- | ----------- | ----------- |

***

### RootBed

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | CompareTo(RootBed other) | Compares two RootBed object for sorting | int |
| 2 | Equals(object obj) | Compares the equality of current RootBed with another object | bool | 
| 3 | GetHashCode() | Gets the hashcode of current RootBed | int |
| 4 | ToString() | Gets the JSON representation of RootBed object | string |

#### Properties
| S.No | Name | Description | Return Type |
| ---- | ---- | ----------- | ----------- |

***

### RootDistrict

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | CompareTo(RootDistrict other) | Compares two RootDistrict object for sorting | int |
| 2 | Equals(object obj) | Compares the equality of current RootDistrict with another object | bool | 
| 3 | GetHashCode() | Gets the hashcode of current RootDistrict | int |
| 4 | ToString() | Gets the JSON representation of RootDistrict object | string |

#### Properties
| S.No | Name | Description | Return Type |
| ---- | ---- | ----------- | ----------- |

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
| S.No | Name | Description | Return Type |
| ---- | ---- | ----------- | ----------- |

***

## Enums

### BedStatus

***

### DistrictEnum

***

### FacilityType

***

### HospitalSortValue

***


## Interfaces

### IRootResult
Common type for the root results returned by API.

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | ToJSONString() | Converts the current object to its equivalent JSON string | string |
