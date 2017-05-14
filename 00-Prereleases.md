## v1.0.0-alpha1

### Version 1.0.0 introduces a new response system with four different response types.

- `TraktNoContentResponse` for Trakt responses without content (HTTP Code 204)
- `TraktResponse<TContentType>` for Trakt responses that return only a single object, where `TContentType` is the type of that object
- `TraktListResponse<TContentType>` for Trakt responses that return a list of objects, where `TContentType` is the type of a list item object
- `TraktPagedResponse<TContentType>` for Trakt responses that return a list and pagination headers, where `TContentType` is the type of a list item object

### Each response type has the following properties:
- `bool IsSuccess`, indicating whether a request was successful
- `Exception Exception`, containing the exception which was thrown on failure (only assigned, if `TraktConfiguration.ThrowResponseExceptions` is set to false

`TraktResponse<TContentType>`, `TraktListResponse<TContentType>` and `TraktPagedResponse<TContentType>` also have the following properties:
- `bool HasValue`, indication whether a response contains a value (single object or list of objects)
- `TContentType Value`, the actual response value (single object for `TraktResponse` and `IEnumerable<TContentType>` for `TraktListResponse` and `TraktPagedResponse`)

### There is also a new configuration option:
- `bool TraktConfiguration.ThrowResponseExceptions`, enabled by default.
 - Set this property to false, if requests shouldn't throw exceptions.
 - If disabled, exceptions will be caught and assigned to the `Exception` property in the response and the response's `IsSuccess` will be set to false

### Response Headers

In previous releases, response headers were only returned in paged list responses.
Now, every response type (see above) contains response headers returned by the Trakt API.

Following headers are available in `TraktResponse<TContentType>` and `TraktListResponse<TContentType>`:
- `string SortBy`
- `string SortHow`
- `DateTime? StartDate`
- `DateTime? EndDate`
- `int? TrendingUserCount`
- `int? Page`
- `int? Limit`
- `bool? IsPrivateUser`

Following headers are available in `TraktPagedResponse<TContentType>` additionally:
- `int? PageCount`
- `int? ItemCount`

`TraktNoContentResponse` doesn't contain any headers.

### Example Usage

```csharp
var client = new TraktClient("client-id", "client-secret");

// set this to false, if requests shouldn't throw any exceptions
// enabled by default
// client.Configuration.ThrowResponseExceptions = false;

try
{
    TraktPagedResponse<TraktTrendingShow> trendingShowsResponse = await client.Shows.GetTrendingShowsAsync(new TraktExtendedInfo() { Full = true }, 1, 10);

    // implicit conversion to bool
    if (trendingShowsResponse) // IsSuccess == true && HasValue == true
    {
        // TraktPagedResponse and TraktListResponse implement IEnumerable<TContentType>
        foreach (var trendingShow in trendingShowsResponse)
        {
            var show = trendingShow.Show;
            Console.WriteLine($"Show: {show.Title} / Watchers: {trendingShow.Watchers}");
        }

        List<TraktTrendingShow> trendingShows = trendingShowsResponse; // implicit conversion
    }
}
catch (Exception ex)
{
    // ...
}

// ------------------------------------------------------
// same request with throwing exceptions disabled
client.Configuration.ThrowResponseExceptions = false;

TraktPagedResponse<TraktTrendingShow> trendingShowsResponse = await client.Shows.GetTrendingShowsAsync(new TraktExtendedInfo() { Full = true }, 1, 10);

// implicit conversion to bool
if (trendingShowsResponse) // IsSuccess == true && HasValue == true
{
    // TraktPagedResponse and TraktListResponse implement IEnumerable<TContentType>
    foreach (var trendingShow in trendingShowsResponse)
    {
        var show = trendingShow.Show;
        Console.WriteLine($"Show: {show.Title} / Watchers: {trendingShow.Watchers}");
    }

    List<TraktTrendingShow> trendingShows = trendingShowsResponse; // implicit conversion
}
else
{
    // on failure,
    // get the exception from the response
    Console.WriteLine(trendingShowsResponse.Exception);
}

```
