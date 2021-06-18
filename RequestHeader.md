# RequestHeader

The Request header to filter the hospitals fetched from the hospital API

### Properties
#### DistrictsIDs
Contains the List of district IDs whose hospital details are need to be fetched

    public System.Collections.Generic.List<string> DistrictsIDs{get; }

#### FacilityTypes
List of Corona hospital facility type (ICCC, CCC, CHO, CHC) that need to be searched

    public System.Collections.Generic.List<string> FacilityTypes{get; }

#### IsGovernmentHospital
The request need to fetch government hospitals or not. Set true to fetch while creating RequestHeader

    public bool IsGovernmentHospital{get; }

#### IsPrivateHospital
The request need to fetch private hospitals or not. Set true to fetch while creating RequestHeader
    
    public bool IsPrivateHospital{get; }

#### PageLimit
The maximum number of hospitals that need to be fetched. This value is set automatically. See the [Default RequestHeader values](https://github.com/DevTamizhan/TNCovidBedApi/wiki/RequestHeader#default-values).

    public ulong PageLimit{get; }

#### SearchString
The string to search any particular hospital or hospitals that contains the searching value. This is not the regular expression
    
    public string SearchString{get; }

#### SortValue
Specifies how the values were sorted in the RootBedObj.Result that is recieved.

    public string SortValue{get; }

### Default values
Each property has its own default value and that is used when we don't specify at the time of creation of RequestHeader

| Property | Default Value |
|--------- | ------------- |
| DistrictsIDs | null |
| FacilityTypes | {"CHO", "CHC", "CCC", "ICCC" }; |
| IsGovernmentHospital | true |
| IsPrivateHospital | true |
| PageLimit | 18446744073709541615 |
| SearchString | "" |
| SortValue | Alphabetically |


### Static Methods
#### CreateRequestHeader(List&lt;DistrictEnum&gt; districts)
Creates the RequestHeader that fetches all the hospitals with the specified districts and marks others with their default values.

    public static RequestHeader CreateRequestHeader(List<DistrictEnum> districts)

NOTE
The district IDs were fetched from the cache data and it is not mandatory to update cache separately. If the cache is empty, it will be updated first and then the request header is created.

**Return Type**

TNCovidBedService.RequestHeader

**Exceptions Thrown**
1. [System.Text.Json.JsonException](https://docs.microsoft.com/en-us/dotnet/api/system.text.json.jsonexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.
2. [System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/system.notsupportedexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.


**Example**

    List<DistrictEnum> districts = new List<DistrictEnum>(){DistrictEnum.Ariyalur, DistrictEnum.Chengalpattu};
    RequestHeader header = RequestHeader.CreateRequestHeader(districts);

#### CreateRequestHeader(string searchString, List&lt;DistrictEnum&gt; districts)	
Creates the RequestHeader that fetches all the hospitals with the specified districts and the search string to match hospital
    
    public static RequestHeader CreateRequestHeader(string searchString, List<DistrictEnum> districts)	

NOTE
The district IDs were fetched from the cache data and it is not mandatory to update cache separately. If the cache is empty, it will be updated first and then the request header is created.

**Return Type**

TNCovidBedService.RequestHeader

**Exceptions Thrown**
1. [System.Text.Json.JsonException](https://docs.microsoft.com/en-us/dotnet/api/system.text.json.jsonexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.
2. [System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/system.notsupportedexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.


**Example**

    List<DistrictEnum> districts = new List<DistrictEnum>(){DistrictEnum.Ariyalur, DistrictEnum.Chengalpattu};
    RequestHeader header = RequestHeader.CreateRequestHeader("Stanley",districts);

#### CreateRequestHeader(List&lt;DistrictEnum&gt; districts, FacilityType type, bool isGovernmentHospital, bool isPrivateHospital)
Creates the RequestHeader that fetches all the hospitals with the specified districts and the specific facility type (CHC, CHO, CCC, ICCC) with the filter of government and private hospital

    public static RequestHeader CreateRequestHeader(List<DistrictEnum> districts, FacilityType type, bool isGovernmentHospital = true, bool isPrivateHospital = true)

NOTE
The district IDs were fetched from the cache data and it is not mandatory to update cache separately. If the cache is empty, it will be updated first and then the request header is created.

**Return Type**

TNCovidBedService.RequestHeader

**Exceptions Thrown**
1. [System.Text.Json.JsonException](https://docs.microsoft.com/en-us/dotnet/api/system.text.json.jsonexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.
2. [System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/system.notsupportedexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.


**Example**

    List<DistrictEnum> districts = new List<DistrictEnum>(){DistrictEnum.Ariyalur, DistrictEnum.Chengalpattu};
    RequestHeader header = RequestHeader.CreateRequestHeader(districts,FacilityType.All,true,false);
    /*
        Creates the RequestHeader that fetches the specified hospital in 2 districts and that hospital need to be government owned as well as it can be either of CHC, CHO, CCC or ICCC type
    */

#### CreateRequestHeader(List&lt;DistrictEnum&gt; districts, FacilityType type, HospitalSortValue sortValue, bool isGovernmentHospital, bool isPrivateHospital)
Creates the RequestHeader that fetches all the hospitals with the specified districts and the specific facility type (CHC, CHO, CCC, ICCC) with the filter of government and private hospital and sortring order of the result received

    public static RequestHeader CreateRequestHeader(List<DistrictEnum> districts, FacilityType type, HospitalSortValue sortValue = HospitalSortValue.Alphabetically, bool isGovernmentHospital = true, bool isPrivateHospital = true)

NOTE
The district IDs were fetched from the cache data and it is not mandatory to update cache separately. If the cache is empty, it will be updated first and then the request header is created.

**Return Type**

TNCovidBedService.RequestHeader

**Exceptions Thrown**
1. [System.Text.Json.JsonException](https://docs.microsoft.com/en-us/dotnet/api/system.text.json.jsonexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.
2. [System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/system.notsupportedexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.


**Example**

    List<DistrictEnum> districts = new List<DistrictEnum>(){DistrictEnum.Ariyalur, DistrictEnum.Chengalpattu};
    RequestHeader header = RequestHeader.CreateRequestHeader(districts,FacilityType.All,HospitalSortValue.ICU_Availability,true,false);
    /*
        Creates the RequestHeader that fetches the specified hospital in 2 districts and that hospital need to be government owned as well as it can be either of CHC, CHO, CCC or ICCC type.
        Then this sorts the hospitals based on ICU beds availability.
    */

#### CreateRequestHeader(string searchString, List&lt;DistrictEnum&gt; districts, FacilityType type, HospitalSortValue sortValue, bool isGovernmentHospital, bool isPrivateHospital)
Creates the RequestHeader that fetches all the hospitals with the specified districts, with matching the search string and the specific facility type (CHC, CHO, CCC, ICCC) with the filter of government and private hospital and sortring order of the result received	

public static RequestHeader CreateRequestHeader(string searchString, List<DistrictEnum> districts, FacilityType type, HospitalSortValue sortValue = HospitalSortValue.Alphabetically, bool isGovernmentHospital = true, bool isPrivateHospital = true)

NOTE
The district IDs were fetched from the cache data and it is not mandatory to update cache separately. If the cache is empty, it will be updated first and then the request header is created.

**Return Type**

TNCovidBedService.RequestHeader

**Exceptions Thrown**
1. [System.Text.Json.JsonException](https://docs.microsoft.com/en-us/dotnet/api/system.text.json.jsonexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.
2. [System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/system.notsupportedexception?view=netcore-3.1) - Thrown when downloaded data cannot be parsed.


**Example**

    List<DistrictEnum> districts = new List<DistrictEnum>(){DistrictEnum.Ariyalur, DistrictEnum.Chengalpattu};
    RequestHeader header = RequestHeader.CreateRequestHeader("Stanley",districts,FacilityType.All,HospitalSortValue.ICU_Availability,true,false);
    /*
        Creates the RequestHeader that fetches the specified hospital in 2 districts and that hospital need to be government owned as well as it can be either of CHC, CHO, CCC or ICCC type. And also verifies the hospital has the word Stanley in it
        Then this sorts the hospitals based on ICU beds availability.
    */

