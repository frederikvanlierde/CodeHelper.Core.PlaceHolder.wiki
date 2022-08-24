
Replace the placeholders in a email templates with the values of the object


NuGet Package: https://www.nuget.org/packages/CodeHelper.Core.PlaceHolder

## Use the plugin as follows:

### The Classes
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
