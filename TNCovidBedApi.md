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
| ---- | ---- | ----------- | ----------- |
| 1 | GetAllDistrictsAsync() | Downloads the contents from District API asynchronously | System.Threading.Tasks.Task&lt;RootBed&gt; |

#### Property


### ApiExecutedEventArgs

### RequestHeader

## Exception

### DataDownloadException

### NoCacheException