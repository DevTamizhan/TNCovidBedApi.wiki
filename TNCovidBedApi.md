# TNCovidBedApi Namespace

The root namespace that enables to the access of API calls. This allows you to fetch data either by direct download or the data which is stored at cache.

## Classes

### ApiService
The service class to access all the operations both on District API and Bed Detail API of TN government.

#### Event
| S.No | Name | Description |
| ---- | ---- | ----------- |
| 1 | APIExecuted | Event triggered when an API completed its download operation and successfully parsed. |

#### Field
| S.No | Name | Description | Return Type |
| ---- | ---- | ----------- | ----------- |
| 1 | AllFacilityType | The enum flag of all the facility type (CHO, CHC, CCC, ICCC) | TNCovidBedApi.Models.FacilityType |

#### Methods
| S.No | Name | Description | Return Type |
| ---- | ---- | -------------- | ----------- |
| 1 | GetAllDistrictsAsync() | Downloads the contents from District API asynchronously | System.Threading.Tasks.Task&lt;RootDistrict&gt; |
| 2 | GetBedDetailsAsync(RequestHeader header) | Downloads the contents from Hospital Bed details API asynchronously with the filters in RequestHeader | System.Threading.Tasks.Task&lt;RootBed&gt; |
| 3 | GetBedDetailsAsync(RequestHeader header, BedStatus oxygenBedAvailable, BedStatus ICUAvailable, BedStatus normalBedAvailable) | Downloads the contents from Hospital Bed details API asynchronously with the filters in RequestHeader and also filters hospitals based on bed availability | System.Threading.Tasks.Task&lt;RootBed&gt; |
| 4 | GetAllDistrictsCache() | Gets all the district objects from the cached data | System.Collection.ObjectModel.ReadOnlyCollection&lt;District&gt; |
| 5 | GetBedDetailsCache() | Gets all the bed detail of each hospital from the cached data. May or may not contain all hospitals | System.Collection.ObjectModel.ReadOnlyCollection&lt;Hospital&gt; |
| 6 | GetBedDetailsCache(RequestHeader header) | Gets all the bed detail of each hospital from the cached data that matches the Request header. May or may not contain all possible hospitals | System.Collection.ObjectModel.ReadOnlyCollection&lt;Hospital&gt; |
| 7 | GetBedDetailsCache(RequestHeader header, BedStatus o2Availability, BedStatus icuAvailability, BedStatus normalBedAvailability) | Gets all the bed detail of each hospital from the cached data that matches the Request header as well as with the bed status. May or may not contain all possible hospitals | System.Collection.ObjectModel.ReadOnlyCollection&lt;Hospital&gt; |
| 8 | FindHospitalsNearby(PointF location, float distance) | Gets all the district objects from the cached data that are nearby a location. May or may not contain all possible hospitals | System.Collection.ObjectModel.ReadOnlyCollection&lt;Hospital&gt; |
| 9 | GetLogData() | Returns the read only file stream of the log data | System.IO.FileStream |

#### Property


### ApiExecutedEventArgs

### RequestHeader

## Exception

### DataDownloadException

### NoCacheException