# ApiService

The service class to access all the operations both on District API and Bed Detail API of TN government.

This also allows to access data from cache storage and generates a log file about the operations.

### Constructor
#### ApiService(bool writeToFile)
Creates the instance of ApiService. If writeToFile is true, cache file will be created or updated if old one exists. 

If writeTofile is false, cache file is not created if not exists, or updated if exists 

    public ApiService(bool writeToFile = true)

***

### Events
#### APIExecuted
Event is triggered when an API data is downloaded, parsed and successfully updated cache data

**Event Handler method signature**

    private void OnAPIExecuted(object sender, TNCovidBedApi.ApiExecutedEventArgs e)

### Fields
#### AllFacilityType
Returns all the [FacilityType](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi.Models#facilitytype) that need to be downloaded from Hospital API. This is used while specifying in RequestHeader.

    public readonly FacilityType AllFacilityType;

**Return Value**

    FacilityType.CHO | FacilityType.CHC | FacilityType.CCC | FacilityType.ICCC

***

### Properties
#### AllDistricts
Gets the List of DistrictEnum that contains all the possible values of DistrictEnum

    public List<DistrictEnum> AllDistricts {get; }

**Return Type**

System.Collections.Generic.List&lt;[DistrictEnum](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi.Models#districtenum)&gt;

**Example**

var districtEnums = service.AllDistricts;


#### IsDistrictCacheFileAvailable
Returns whether district cache file is available or not

    public bool IsDistrictCacheFileAvailable{ get; }

**Return Type**

bool

**Example**

bool isdistrictCacheAvailable = service.IsDistrictCacheFileAvailable;


#### IsHospitalCacheFileAvailable
Returns whether hospital cache file is available or not

    public bool IsHospitalCacheFileAvailable{ get; }

**Return Type**

bool

**Example**

bool isHospitalCacheFileAvailable = service.IsHospitalCacheFileAvailable;

***

### Methods
#### GetAllDistrictsAsync()
Downloads the contents from District API asynchronously

    public Task<RootDistrict> GetAllDistrictsAsync()

**Return Type**

Task&lt;[TNCovidBedApi.Models.RootDistrict](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi.Models#rootdistrict)&gt;

**Exceptions Thrown**

1. [TNCovidBedApi.DataDownloadException](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi#datadownloadexception) - Thrown when any kind of network issues or API issues
2. [System.Text.Json.JsonException](https://docs.microsoft.com/en-us/dotnet/api/system.text.json.jsonexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.
3. [System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/system.notsupportedexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.


**Example**

Downloading all district details

    var rootDistrict = await service.GetAllDistrictsAsync();




#### GetBedDetailsAsync(RequestHeader header)
Downloads the contents from Hospital Bed details API asynchronously with the filters in [RequestHeader]()

    public Task<RootBed> GetBedDetailsAsync(RequestHeader header)

**Return Type**

Task&lt;[TNCovidBedApi.Models.RootBed](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi.Models#rootbed)&gt;

**Exceptions Thrown**

1. [TNCovidBedApi.DataDownloadException](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi#datadownloadexception) - Thrown when any kind of network issues or API issues
2. [System.Text.Json.JsonException](https://docs.microsoft.com/en-us/dotnet/api/system.text.json.jsonexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.
3. [System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/system.notsupportedexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.

**Example**

Download the data based on RequestHeader object

    var rootBed = await service.GetBedDetailsAsync(header);




#### GetBedDetailsAsync(RequestHeader header, BedStatus oxygenBedAvailable, BedStatus ICUAvailable, BedStatus normalBedAvailable)
Downloads the contents from Hospital Bed details API asynchronously with the filters in RequestHeader and also filters hospitals based on bed availability

    public Task<RootBed> GetBedDetailsAsync(RequestHeader header, BedStatus oxygenBedAvailable, BedStatus ICUAvailable, BedStatus normalBedAvailable)

To filter only available beds use BedStatus.Availabe.

To filter out the hospitals where specific kind of bed is not available, use BedStatus.NotAvailable

If you don't want to consider the bed availability use BedStatus.Anything

**Return Type**

Task&lt;[TNCovidBedApi.Models.RootBed](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi.Models#rootbed)&gt;

**Exceptions Thrown**

1. [TNCovidBedApi.DataDownloadException](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi#datadownloadexception) - Thrown when any kind of network issues or API issues
2. [System.Text.Json.JsonException](https://docs.microsoft.com/en-us/dotnet/api/system.text.json.jsonexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.
3. [System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/system.notsupportedexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.

**Example**

* Filter out hospitals only containing Oxygen beds but not ICU wards and normal beds

        var rootBed = await service.GetBedDetailsAsync(header,BedStatus.Available, BedStatus.NotAvailable, BedStatus.NotAvailable);

* Filter out hospitals tha contains ICU wards
        
        var rootBed = await service.GetBedDetailsAsync(header, BedStatus.Anything, BedStatus.Available, BedStatus.Anything);

**NOTE**

Try to avoid usage of BedStatus.NotAvailable when you are just needed hospitals of a specific type like all hospitals where ICU ward is available. Use BedStatus.Anything for other two type of beds




#### GetAllDistrictsCache()
Gets all the district objects from the cached data

    public ReadOnlyCollection<District> GetAllDistrictsCache()

**Return Type**

System.Collections.Generic.ReadOnlyCollection&lt;District&gt;

**Exceptions Thrown**

1. [TNCovidBedApi.NoCacheException](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi#nocacheexception) - Thrown when cache is empty or null

**Example**

    var districtCache = service.GetAllDistrictsCache();




#### GetBedDetailsCache()
Gets all the bed detail of each hospital from the cached data. May or may not contain all hospitals

    public ReadOnlyCollection<Hospital> GetBedDetailsCache()

**Return Type**

System.Collections.Generic.ReadOnlyCollection&lt;Hospital&gt;

**Exceptions Thrown**

1. [TNCovidBedApi.NoCacheException](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi#nocacheexception) - Thrown when cache is empty or null

**Example**

    var hospitalCache = service.GetBedDetailsCache();





#### GetBedDetailsCache(RequestHeader header)
Gets all the bed detail of each hospital from the cached data that matches the Request header. May or may not contain all possible hospitals

    public ReadOnlyCollection<Hospital> GetBedDetailsCache(RequestHeader header)

NOTE
This considers the RequestHeader object with the following values
* DistrictIDs
* FacilityTypes
* SearchString

**Return Type**

System.Collections.Generic.ReadOnlyCollection&lt;Hospital&gt;

**Exceptions Thrown**

1. [TNCovidBedApi.NoCacheException](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi#nocacheexception) - Thrown when cache is empty or null

**Example**

    var hospitalCache = service.GetBedDetailsCache(header);





#### GetBedDetailsCache(RequestHeader header, BedStatus o2Availability, BedStatus icuAvailability, BedStatus normalBedAvailability)
Gets all the bed detail of each hospital from the cached data that matches the Request header as well as with the bed status. May or may not contain all possible hospitals

    public ReadOnlyCollection<Hospital> GetBedDetailsCache(RequestHeader header, BedStatus o2Availability, BedStatus icuAvailability, BedStatus normalBedAvailability)

NOTE
This considers the RequestHeader object with the following values
* DistrictIDs
* FacilityTypes
* SearchString

**Return Type**

System.Collections.Generic.ReadOnlyCollection&lt;Hospital&gt;

**Exceptions Thrown**

1. [TNCovidBedApi.NoCacheException](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi#nocacheexception) - Thrown when cache is empty or null

**Example**

    var hospitalCache = service.GetBedDetailsCache(header, BedStatus.Anything, BedStatus.Anything, BedStatus.Anything);





#### FindHospitalsNearby(PointF location, float distance)
Gets all the district objects from the cached data that are nearby a location. May or may not contain all possible hospitals

    public ReadOnlyCollection<Hospital> FindHospitalsNearby(System.Drawaing.PointF location, float distance)

Distance is considered as kilometers

**Return Type**

System.Collections.Generic.ReadOnlyCollection&lt;Hospital&gt;

**Exceptions Thrown**

1. [TNCovidBedApi.DataDownloadException](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi#datadownloadexception) - Thrown when any kind of network issues or API issues
2. [System.Text.Json.JsonException](https://docs.microsoft.com/en-us/dotnet/api/system.text.json.jsonexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.
3. [System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/system.notsupportedexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.
4. [TNCovidBedApi.NoCacheException](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi#nocacheexception) - Thrown when cache is empty or null


**Example**

    var filteredData = service.FindHospitalsNearby(new PointF(9.5346733f,78.2002505f), 12f);




#### GetLogData()
Returns the read only file stream of the log data

    public FileStream GetLogData()

**Return Type**

System.IO.FileStream

**Return Value**

Returns the FileStream as 
    
    FileStream($"{Directory.GetCurrentDirectory()}/api-log.txt", FileMode.Open, FileAccess.Read, FileShare.Read);

Can be used outside with System.IO.StreamReader or any other classes to reterive data

**Example**

    string fileContent = new StreamReader(service.GetLogData).ReadToEnd();



#### DeleteHospitalCacheFile()
Deletes the hospital cache file

    public bool DeleteHospitalCacheFile()

**Return Type**

bool

If File is deleted, returns true or else false

**Example**

service.DeleteHospitalCacheFile()



#### DeleteDistrictCacheFile()
Deletes the district cache file

    public bool DeleteDistrictCacheFile()

**Return Type**

bool

If File is deleted, returns true or else false

**Example**

service.DeleteDistrictCacheFile()



#### GetAllDistrictsCacheFromFile()
Reads the district cache file and returns the districts from it

    public ReadOnlyCollection<District> GetAllDistrictsCacheFromFile()

**Return Type**

System.Collections.Generic.ReadOnlyCollection&lt;District&gt;

**Exceptions Thrown**

1. [TNCovidBedApi.NoCacheException](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi#nocacheexception) - Thrown when cache is empty or null

2. [TNCovidBedApi.FileCacheException](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi#filecacheexception) - Thrown when cache file cannot be processed or no valid permission to open file.

**Example**

    var districtCache = service.GetAllDistrictsCacheFromFile();



#### GetBedDetailsCacheFromFile()
Reads the hospital cache file and returns hospital details from it

    public ReadOnlyCollection<Hospital> GetBedDetailsCacheFromFile()

**Return Type**

System.Collections.Generic.ReadOnlyCollection&lt;Hospital&gt;

**Exceptions Thrown**

1. [TNCovidBedApi.NoCacheException](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi#nocacheexception) - Thrown when cache is empty or null

2. [TNCovidBedApi.FileCacheException](https://github.com/DevTamizhan/TNCovidBedApi/wiki/TNCovidBedApi#filecacheexception) - Thrown when cache file cannot be processed or no valid permission to open file.

**Example**

    var hospitals = service.GetBedDetailsCacheFromFile();

