# ApiExecutedEventArgs
Event argument when API is executed. Contains result of API and type of root API result that is being returned.

### Constructor
#### ApiExecutedEventArgs(TNCovidBedApi.Models.IRootResult result, System.Type resultType)

Creates the instance of ApiExecutedEventArgs

* result can be RootBed or RootDistrict
* resultType specifies whether the returned object is RootBed or RootDistrict


### Properties
#### APIResult
Contains the result object of the API(Either District API or Hospital Bed Details API)

    public TNCovidBedApi.Models.IRootResult APIResult{get; }

#### APIResultType
Contains the type of APIResult property.

    public System.Type APIResultType{get; }


### Example of handling event
    
```dotnetcli
    using System;
    using System.Collections.Generic;
    using System.Threading.Tasks;
    using TNCovidBedApi;
    using TNCovidBedApi.Models;

    class Program
    {
        public async Task ServiceRunner()
        {
            ApiService service = new ApiService();
            service.APIExecuted+= OnApiExecuted;
            RequestHeader header = RequestHeader.CreateRequestHeader(new List<DistrictEnum>(){DistrictEnum.Ariyalur});
            var rootDistrict = await service.GetAllDistrictsAsync();
            var rootBed = await service.GetBedDetailsAsync(header);
        }
        static async Task Main(string[] args)
        {
            await (new Program()).ServiceRunner();
        }
    
        private void OnApiExecuted(object sender, ApiExecutedEventArgs args)
        {
            if(args.APIResultType == typeof(RootBed))
            {
                RootBed bed = (RootBed)args.APIResult;
                Console.WriteLine($"Number of hospitals returned is {bed.Result.Count}");
            }
            else if(args.APIResultType == typeof(RootDistrict))
            {
                RootDistrict bed = (RootDistrict)args.APIResult;
                Console.WriteLine($"Number of districts returned is {bed.Result.Count}");
            }
            else
            {
                Console.WriteLine("Invalid data");
            }
        }
    }

```

The output of above code is 

    Number of districts returned is 38
    Number of hospitals returned is 25

   