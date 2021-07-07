# TNCovidBedApi Namespace

The root namespace that enables to the access of API calls. This allows you to fetch data either by direct download or the data which is stored at cache.

## Classes

### ApiService
The service class to access all the operations both on District API and Bed Detail API of TN government.

#### Constructor
| S.No | Signature |
| ---- | --------- |
| 1 | [ApiService(bool writeToFile)](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#apiservicebool-writetofile) |

#### Events
| S.No | Name | Description |
| ---- | ---- | ----------- |
| 1 | [APIExecuted](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#apiexecuted) | Event triggered when an API completed its download operation and successfully parsed. |

#### Fields
| S.No | Name | Description | Return Type |
| ---- | ---- | ----------- | ----------- |
| 1 | [AllFacilityType](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#allfacilitytype) | The enum flag of all the facility type (CHO, CHC, CCC, ICCC) | TNCovidBedApi.Models.FacilityType |

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | [GetAllDistrictsAsync()](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#getalldistrictsasync) | Downloads the contents from District API asynchronously | Task&lt;RootDistrict&gt; |
| 2 | [GetBedDetailsAsync(RequestHeader header)](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#getbeddetailsasyncrequestheader-header) | Downloads the contents from Hospital Bed details API asynchronously with the filters in RequestHeader | Task&lt;RootBed&gt; |
| 3 | [GetBedDetailsAsync(RequestHeader header, BedStatus oxygenBedAvailable, BedStatus ICUAvailable, BedStatus normalBedAvailable)](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#getbeddetailsasyncrequestheader-header-bedstatus-oxygenbedavailable-bedstatus-icuavailable-bedstatus-normalbedavailable) | Downloads the contents from Hospital Bed details API asynchronously with the filters in RequestHeader and also filters hospitals based on bed availability | Task&lt;RootBed&gt; |
| 4 | [GetAllDistrictsCache()](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#getalldistrictscache) | Gets all the district objects from the cached data | ReadOnlyCollection&lt;District&gt; |
| 5 | [GetBedDetailsCache()](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#getbeddetailscache) | Gets all the bed detail of each hospital from the cached data. May or may not contain all hospitals | ReadOnlyCollection&lt;Hospital&gt; |
| 6 | [GetBedDetailsCache(RequestHeader header)](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#getbeddetailscacherequestheader-header) | Gets all the bed detail of each hospital from the cached data that matches the Request header. May or may not contain all possible hospitals | ReadOnlyCollection&lt;Hospital&gt; |
| 7 | [GetBedDetailsCache(RequestHeader header, BedStatus o2Availability, BedStatus icuAvailability, BedStatus normalBedAvailability)](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#getbeddetailscacherequestheader-header-bedstatus-o2availability-bedstatus-icuavailability-bedstatus-normalbedavailability) | Gets all the bed detail of each hospital from the cached data that matches the Request header as well as with the bed status. May or may not contain all possible hospitals | ReadOnlyCollection&lt;Hospital&gt; |
| 8 | [FindHospitalsNearby(PointF location, float distance)](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#findhospitalsnearbypointf-location-float-distance) | Gets all the district objects from the cached data that are nearby a location. May or may not contain all possible hospitals | ReadOnlyCollection&lt;Hospital&gt; |
| 9 | [GetLogData()](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#getlogdata) | Returns the read only file stream of the log data | FileStream |
| 10 | [DeleteHospitalCacheFile()](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#deletehospitalcachefile) | Deletes the hospital cache file | bool |
| 11 | [DeleteDistrictCacheFile()](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#deletedistrictcachefile) | Deletes the district cache file | bool |
| 12 | [GetAllDistrictsCacheFromFile()](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#getalldistrictscachefromfile) | Reads the district cache file and returns the districts | ReadOnlyCollection&lt;District&gt; |
| 13 | [GetBedDetailsCacheFromFile()](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#getbeddetailscachefromfile) | Reads the hospitalCache file and return the hospitals from it | ReadOnlyCollection&lt;Hospital&gt; |

#### Properties
| S.No | Name | Description | Return Type |
| ---- | ---- | ----------- | ----------- |
| 1 | [AllDistricts](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#alldistricts) | List of all districts as DistrictEnum | List&lt;DistrictEnum&gt; |
| 2 | [IsDistrictCacheFileAvailable](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#isdistrictcachefileavailable) | Returns whether district cache file is available or not | bool |
| 3 | [IsHospitalCacheFileAvailable](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiService#ishospitalcachefileavailable) | Returns whether hospital cache file is available or not | bool |

***

### ApiExecutedEventArgs
Event argument when API is executed. Contains result of API and type of root API result that is being returned.

#### Constructor
| S.No | Signature |
| ---- | --------- |
| 1 | [ApiExecutedEventArgs(IRootResult result, System.Type resultType)](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiExecutedEventArgs#apiexecutedeventargstncovidbedapimodelsirootresult-result-systemtype-resulttype) |

#### Properties
| S.No | Name | Description | Return Type |
| ---- | ---- | ----------- | ----------- |
| 1 | [APIResult](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiExecutedEventArgs#apiresult) | The recieved object after parsing the downloaded data from API | IRootResult |
| 2 | [APIResultType](https://github.com/DevTamizhan/TNCovidBedApi/wiki/ApiExecutedEventArgs#apiresulttype) | The type of API that is downloaded | Type |

*** 

### RequestHeader
The Request header to filter the hospitals fetched from the hospital API

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | Equals(object obj) | Compares the equality of current RequestHeader with another object | bool |
| 2 | GetHashCode() | Gets the hashcode of current RequestHeader | int |
| 3 | ToJSONString() | Gets the JSON representation of RequestHeader object | string | 
| 4 | ToString() | Gets the JSON representation of RequestHeader object | string | 

#### Properties
| S.No | Name | Description | Return Type |
| ---- | ---- | ----------- | ----------- |
| 1 | [DistrictsIDs](https://github.com/DevTamizhan/TNCovidBedApi/wiki/RequestHeader#districtsids) | List of district ids on which the hospital need to be searched | List&lt;string&gt; |
| 2 | [FacilityTypes](https://github.com/DevTamizhan/TNCovidBedApi/wiki/RequestHeader#facilitytypes) | Corona hospital facility type that need to be searched | List&lt;string&gt; |
| 3 | [IsGovernmentHospital](https://github.com/DevTamizhan/TNCovidBedApi/wiki/RequestHeader#isgovernmenthospital) | Set true to fetch government hospitals or else false | bool |
| 4 | [IsPrivateHospital](https://github.com/DevTamizhan/TNCovidBedApi/wiki/RequestHeader#isprivatehospital) | Set true to fetch private hospitals or else false | bool |
| 5 | [PageLimit](https://github.com/DevTamizhan/TNCovidBedApi/wiki/RequestHeader#pagelimit) | Number of items in a page | ulong |
| 6 | [SearchString](https://github.com/DevTamizhan/TNCovidBedApi/wiki/RequestHeader#searchstring) | The search string to search for any hospital | string |
| 7 | [SortValue](https://github.com/DevTamizhan/TNCovidBedApi/wiki/RequestHeader#sortvalue) | Sort Value to sort the result.Use HospitalSortValue to set sort value | string |

#### Static Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | [CreateRequestHeader(List&lt;DistrictEnum&gt; districts)](https://github.com/DevTamizhan/TNCovidBedApi/wiki/RequestHeader#createrequestheaderlistdistrictenum-districts) | Creates the RequestHeader that fetches all the hospitals with the specified districts | RequestHeader |
| 2 | [CreateRequestHeader(string searchString, List&lt;DistrictEnum&gt; districts)](https://github.com/DevTamizhan/TNCovidBedApi/wiki/RequestHeader#createrequestheaderstring-searchstring-listdistrictenum-districts) | Creates the RequestHeader that fetches all the hospitals with the specified districts and the search string to match hospital | RequestHeader |
| 3 | [CreateRequestHeader(List&lt;DistrictEnum&gt; districts, FacilityType type, bool isGovernmentHospital, bool isPrivateHospital)](https://github.com/DevTamizhan/TNCovidBedApi/wiki/RequestHeader#createrequestheaderlistdistrictenum-districts-facilitytype-type-bool-isgovernmenthospital-bool-isprivatehospital) | Creates the RequestHeader that fetches all the hospitals with the specified districts and the specific facility type (CHC, CHO, CCC, ICCC) with the filter of government and private hospital | RequestHeader |
| 4 | [CreateRequestHeader(List&lt;DistrictEnum&gt; districts, FacilityType type, HospitalSortValue sortValue, bool isGovernmentHospital, bool isPrivateHospital)](https://github.com/DevTamizhan/TNCovidBedApi/wiki/RequestHeader#createrequestheaderlistdistrictenum-districts-facilitytype-type-hospitalsortvalue-sortvalue-bool-isgovernmenthospital-bool-isprivatehospital) | Creates the RequestHeader that fetches all the hospitals with the specified districts and the specific facility type (CHC, CHO, CCC, ICCC) with the filter of government and private hospital and sortring order of the result received | RequestHeader |
| 5 | [CreateRequestHeader(string searchString, List&lt;DistrictEnum&gt; districts, FacilityType type, HospitalSortValue sortValue, bool isGovernmentHospital, bool isPrivateHospital)](https://github.com/DevTamizhan/TNCovidBedApi/wiki/RequestHeader#createrequestheaderstring-searchstring-listdistrictenum-districts-facilitytype-type-hospitalsortvalue-sortvalue-bool-isgovernmenthospital-bool-isprivatehospital) | Creates the RequestHeader that fetches all the hospitals with the specified districts, with matching the search string and the specific facility type (CHC, CHO, CCC, ICCC) with the filter of government and private hospital and sortring order of the result received | RequestHeader |

***

## Exceptions

### DataDownloadException
Common exception for all network related exceptions while interacting with API

#### Constructor
| S.No | Signature |
| ---- | --------- |
| 1 | DataDownloadException() |
| 2 | DataDownloadException(string message) |
| 3 | DataDownloadException(string message, Exception e) |

***

### NoCacheException
Exception thrown when cache is empty or null
#### Constructor
| S.No | Signature |
| ---- | --------- |
| 1 | NoCacheException() |
| 2 | NoCacheException(string message) |
| 3 | NoCacheException(string message, Exception innerException) |

***

### FileCacheException
Exception thrown when cache file cannot be processed or no valid permission to open file.
#### Constructor
| S.No | Signature |
| ---- | --------- |
| 1 | FileCacheException() |
| 2 | FileCacheException(string message) |
| 3 | FileCacheException(string message, Exception innerException) |