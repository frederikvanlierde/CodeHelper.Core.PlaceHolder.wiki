The following code will show how you can use the **CodeHelper.Core.PlaceHolder .Net package** to offer a wrapper to developers.
We will use a simplified version of the code for the NYTimes Wrapper of CodeHelper.API-.NYTimes

NuGet Package: https://www.nuget.org/packages/CodeHelper.Core.PlaceHolder

## Use the plugin as follows:

### 1. The API URLs Class
As you can see, we added placeholders in the URLs like {SECTION}, {SOURCE}, {APIKEY}
```C#
namespace CodeHelper.API.NYTimes
{
    public static class Constants
    {
        public const string API_URL_SECTIONLISTS = "http://api.nytimes.com/svc/news/v3/content/section-list.json?api-key={APIKEY}";
        public const string API_URL_ARTICLES_GETLATEST = "https://api.nytimes.com/svc/news/v3/content/{SOURCE}/{SECTION}.json?api-key={APIKEY}";
        public const string API_URL_ARTICLES_TOPSTORIES = "https://api.nytimes.com/svc/topstories/v2/{SECTION}.json?api-key={APIKEY}";  
        ...
    }
}
```

### 2. The Wrapper Class
You will recognize the placeholders above as attributes of the Wrapper Class **{SECTION}, {SOURCE}, {APIKEY}**
The next important part is the **JSON Methdso**  where we call the Replace Extension and give the instance of the class containing the values.  IN this case, we use simply **this**

The other API methods have the same structure, and you will have reduced a lot of code.

```C#
using System.Collections.Generic;
using System.Text.Json;
using System.Threading.Tasks;
using CodeHelper.Core.PlaceHolder;
namespace CodeHelper.API.NYTimes
{
    public class NYTimesWrapper
    {
        #region Properties 
        private readonly HttpClient _httpClient = new();
        [Placeholder("{APIKEY}")] public string ApiKey { get; set; } = "";              
        [Placeholder("{SOURCE}")] public string Source { get; set; } = "";
        [Placeholder("{SECTION}")] public string Section { get; set; } = "";
        ...
        #endregion

        #region Constructors
        public NYTimesWrapper() { }
        #endregion

        #region Public Methods
        public async Task<List<Article>> GetLatestArticles(string source = SourceTypes.All, string section = "all")
        {
            this.Source = source.ToLower();
            this.Section = section.ToLower();
            return (JsonSerializer.Deserialize<ResultArticles>(await GetJson(Constants.API_URL_ARTICLES_GETLATEST)) ?? new()).Articles;
        }

        public async Task<List<SectionDetail>> GetSections()
        {
            return (JsonSerializer.Deserialize<Result>(await GetJson(Constants.API_URL_SECTIONLISTS)) ?? new()).Sections;
        }

        public async Task<List<Article>> GetTopStories(string section = "home")
        {
            this.Section = section;
            return (JsonSerializer.Deserialize<ResultArticles>(await GetJson(Constants.API_URL_ARTICLES_TOPSTORIES)) ?? new()).Articles;
        }


        #endregion

       #region Private Methods
       private async Task<string> GetJson(string apiURL)
        {
            //-- By adding using CodeHelper.Core.PlaceHolder, the extension is available --
            //-- this is the current instance of the class, and the placeholders of the apiUrl will be replaced with the values.
            apiURL = apiURL.Replace(this);
            var _task = await _httpClient.GetAsync(apiURL);
            return await _task.Content.ReadAsStringAsync();
        }
       #endregion
}
```

## Question?
Frederik van Lierde <https://twitter.com/@frederik_vl/>

Full code for NYTimes with the placeholder package: <https://www.nuget.org/packages/CodeHelper.API.NYTimes>