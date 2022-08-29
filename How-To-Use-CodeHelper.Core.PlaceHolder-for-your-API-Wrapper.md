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
```C#
using System.Collections.Generic;
using System.Text.Json;
using System.Threading.Tasks;
**using CodeHelper.Core.PlaceHolder;**
namespace CodeHelper.API.NYTimes
{
    public class NYTimesWrapper
    {
        #region Properties 
        [Placeholder("**{APIKEY}**")] public string ApiKey { get; set; } = "";              
        [Placeholder("**{SOURCE}**")] public string Source { get; set; } = "";
        [Placeholder("**{SECTION}**")] public string Section { get; set; } = "";
        ...
        #endregion

        #region Constructors
        public NYTimesWrapper() { }
        #endregion
}
```


Make sure to give every field you like to use in your email a **Placeholder Attribute**

Next, use the Replace Extension to automatically fill in the placeholders

```C#
    using CodeHelper.Core.PlaceHolder;

    public class Subscriber
    {
        #region Properties
        [Placeholder("{CONTACTNAME}")]
        public string ContactName { get; set; }

   
     [Placeholder("{USERNAME}")]
        public string UserName { get; set; }
        #endregion
    }
    public class EmailTemplate
    {
        #region Properties
        public string Subject {get; set;}
        public string EmailBody{get; set;}
        #endregion

        #region Constructors
        public EmailTemplate (){}
        public EmailTemplate (int templateID)
        {
            //-- Get Template from Resource Files or Database
            //-- In case you want to retrieve the EmailTemplate info from a database, have a look at CodeHelper.Core.SqlServer to make your life much 
                 easier and code much less lines ;)
        }
        #endregion
        #region Public Methods
        public void Send()
        {
             //-- Sending of the email logic
        }
        #endregion
    }
```

### The Code 
```C#
    using CodeHelper.Core.PlaceHolder;

    Subscriber _subscriber = new(){ContactName = "Frederik", UserName  = "FrederikVanLierde"};
    EmailTemplate _email = new(emailTemplateID);

    _email.Subject.Replace(_subscriber);
    _email.Body.Replace(_subscriber);
    _email.Send();
```

## Question?
Frederik van Lierde <https://twitter.com/@frederik_vl/>
