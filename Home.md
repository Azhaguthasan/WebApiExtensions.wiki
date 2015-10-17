Welcome to the WebApiExtensions wiki!

This Web Api Extension helps to simplify the ApiDescription structure enabling to expose all the Web Api end points information as a yet another Web Api. This information can be utilized in the client projects to obtain the api information and generate the types using an automation tool. 

The library is available in Nuget: https://www.nuget.org/packages/WebApiExplorerExtensions/

In case of Api's that return IHttpActionResult, an additional attribute is required.


Sample Apis:

       [Route("api/Person/{id}")]
       public IEnumerable<Person> GetPerson(int id)
       {
            .....
       }


       [Route("api/Login")]
       [ReturnType(typeof(AuthenticationToken)]
       public IHttpActionResult Login(string username, string password)
       {
            ....
            return OK(token);
       }

Additional Api required:

       [Route("api/WebApiMetadata")]
       public IEnumerable<WebApiDescription> GetWebApi()
       {
            var apiDescriptions = Configuration.Services.GetApiExplorer().ApiDescriptions;
            return apiDescriptions.ToExternalDescriptions();
       }


This library is used in conjunction with npm 'ts-webapi-ref' module that can be used in a gulp task to generate typescript code. 





