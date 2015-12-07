# Easily Use DB2 to Drive a Windows 10 Universal App
I am going to be showing you how to connect a Windows 10 Universal App through a NodeJS server to a DB2 database. Below you will find a step by step guide, with code examples, to help you connect a DB2 Database to a Windows 10 Universal App (UWP App).

To watch the video associated with this blog [watch here](https://www.youtube.com/watch?v=an7SiJJ2VRo).

## NodeJS ODBC Gateway Server
The Windows 10 Universal API does not have the .NET ODBC Driver. To solve this, we use a NodeJS server to act as an intermediary ODBC client. We then pass the results via HTTP to our Windows 10 App as an Array of JSON Objects.

I am using ES6 Javascript standards. To enable this in legacy NodeJS we need to make an index.js file like this to execute our main app.js file. This is our index.js
```javascript
require('babel/register');
require('./app.js');
```

Please note that you may need different versions of the following packages depending on which version of node you intend to use. This is our package.json file:
```json
{
  "name": "gateway",
  "version": "0.0.1",
  "description": "An gateway ODBC Server",
  "scripts": {
    "start": "node .",
    "mac-fix": "echo \"export DYLD_LIBRARY_PATH=$(pwd)/node_modules/ibm_db/installer/clidriver/lib:$(pwd)/node_modules/ibm_db/installer/clidriver/lib/icc\""
  },
  "dependencies": {
    "babel": "^5.8.3",
    "babel-core": "^5.8.3",
    "express": "4.12.x",
    "ibm_db": "0.0.15",
    "body-parser": "^1.14.1",
  },
  "repository": {}
}
```

 First we need to import the IBMDB package in node as well as our other packages. 
```javascript
import { Router } from 'express';
import express from 'express';
import http from "http";
import ibmdb from "ibm_db";
import bodyParser from "body-parser";
```
I have written the following connection and query functions to abstract the query process. They take callbacks in the normal format `cb(err, data)` and handle errors for the connection itself.
```javascript
function openConn(cb){
  ibmdb.open("_________<Your_ODBC_Connection_String>__________", (err, conn)=> {
    if(err)
      log.error("Failed to Establish Database Connection: " + err);
    else{
      cb(err, conn);
      if(conn)
        conn.close();
    }
  });
}

function query(query, cb){
   openConn((err, conn) => {
       if(err)
         console.log("Error Making Query: " + err)
       else{
         if(cb)
           conn.query(query, cb);
         else
           conn.query(query, (err) => {if(err) console.log("Query Error: " + err);});
       }
   });
}
```
I use Express for HTTP. Here is the HTTP Get function with a query inside it and the Express Setup. On request we make a query to the database like this and take the resulting array of rows and map it onto our container object.
Below is an example Express server with a Get function calling the database:
```javascript
//Express Server
const app = express();
const server = http.Server(app);

//Express Routes
const router = new Router();
router.use(bodyParser.json());
router.use(bodyParser.urlencoded({
  extended: true
}));

//Get Function
router.get('/getQuestionBank610', async (req, res) =>{
    query("select * from test610", (err, rows)=>{
    if(err)
      log.error(err);
    else
      var questionBank = {};
      questionBank['test610'] = questionMap(rows);
      res.end(JSON.stringify(questionBank));
  });
});

server.listen(3000, "0.0.0.0", () => {
  console.log(`ODBC Gateway http server starting on http:\/\/0.0.0.0:3000`);
});

```

Our container object is defined like so.
```javascript
class Question{
  constructor(category, question, options, answers, explainations){
    this.category      = category;
    this.question      = question;
    this.options       = options;
    this.answers       = answers;
    this.explain       = explainations
  }
  getDBAnswer(idx){
    if(this.answers[idx] == true)
      return "1";
    else
      return "0";
  }
}
```
We then serialize and return the resulting array of objects in the get function shown above.
 
## Visual Studio Project
Now let’s open up Visual Studio 2015 Community Edition. I am using a C# Windows 10 App project. You can create an empty Windows 10 Universal project by going to `File -> New -> Project` and from the templates Select `Visual C# -> Windows -> Universal`. Select Blank App and give it a name and select where to save it.
[![New Project](https://raw.githubusercontent.com/IBM-DTeam/DB2Windows10UWP/master/screencaps/new_project.png)](https://raw.githubusercontent.com/IBM-DTeam/DB2Windows10UWP/master/screencaps/new_project.png)


## Setting up your Visual Studio Project
When you create a new Universal App you will have a blank XAML view and corresponding C# files. I am not going to go into detail about how to make a Universal App. For more information on Universal Apps please visit Microsoft's Universal App Dev site [here](https://msdn.microsoft.com/library/windows/apps/dn894631.aspx). For API references go [here](https://dev.windows.com/en-us/develop).

For the rest of this blog I am going to show you what I have done making the quiz app. I will cover all the important parts pertaining to the HTTP connection to our NodeJS ODBC Gateway and decoding our data etc. 


## HTTP Connection Code and JSON
We will use a HTTP Wrapper class to abstract HTTP Get like this:
```c#
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Net;
using System.Text;
using System.Threading.Tasks;

namespace App.Classes
{
    /// <summary>
    /// HTTP Wrapper Class
    /// </summary>
    class Http
    {
        /// <summary>
        /// Async HTTP Get Function
        /// </summary>
        /// <param name="target">The Target Address</param>
        /// <returns>The Response</returns>
        async public static Task<String> Get(String target)
        {
            // Request GET
            WebRequest request = WebRequest.Create(target);
            request.Credentials = CredentialCache.DefaultCredentials;
            WebResponse response = await request.GetResponseAsync();
            
            // Handle the Stream
            Stream dataStream = response.GetResponseStream();
            StreamReader reader = new StreamReader(dataStream);

            // Return
            return reader.ReadToEnd();
        }
    }
}
```

I can then process the result with the Windows.Data.Json library. I have split this up by making two container classes, Test which stores the list of Questions and some state information and Question which stores a Question, its Options and Answers as well as more state information. Each question was a row in a Table from our database. I setup each classes constructor to take JsonValue objects and unwrap them. Each view gets a reference to a Test or Question to render its content. 

First we make the Get call:
```c#
try
{
    json = await Http.Get("url_to_server_get");
} catch
{
    //Handle HTTP Error here
} 
```

Next I decode the string into a JsonValue and convert it into a JsonObject like this:
```c#
JsonValue value = JsonValue.Parse(json);
JsonObject jObj = value.GetObject();
```

Then A sample constructor from our Test class:
```c#
/// <summary>
/// Json Constructor
/// </summary>
/// <param name="json">JsonValue to Construct this Object with</param>
public Test(JsonObject json)
    {
        Questions = new List<Question>();
        Categories = new List<String>();

        ICollection<String> keys = json.Keys;

        String[] keysArray = keys.ToArray<String>();

        IEnumerator<String> keyEnum = keys.GetEnumerator();

        for(int i=0; i<keysArray.Length; i++)
        {
            JsonArray category = json.GetNamedArray(keysArray[i]);
            Categories.Add(keysArray[i]);

        for(int j=0; j<category.Count; j++)
        {
            Questions.Add(new Question(category[j].GetObject()));
        }
    }

    setDefaultInitial();
}
```
As you can see I pass the JsonObject directly into the constructor and it decodes the expected objects. I would recommend more error handling in a production app.


## Running the App
Now let’s run the App. I can launch the App on my local machine which is the default or I can use the mobile emulator for Windows 10.

### Local Machine
First the Local Machine. This will install the app with a temporary developer certificate on your computer. You will need to enable developer mode in Windows 10 by going to `Start -> Settings -> Updates and Security -> Developer Options` and turning on Developer mode. Now you can run your self-signed apps.
[![DeveloperMode](https://raw.githubusercontent.com/IBM-DTeam/DB2Windows10UWP/master/screencaps/developer_mode.png)](https://raw.githubusercontent.com/IBM-DTeam/DB2Windows10UWP/master/screencaps/developer_mode.png)

This is what our App looks like on Desktop.
[![Desktop](https://raw.githubusercontent.com/IBM-DTeam/DB2Windows10UWP/master/screencaps/desktop.png)](https://raw.githubusercontent.com/IBM-DTeam/DB2Windows10UWP/master/screencaps/desktop.png)


### Windows 10 Mobile Emulator
Now let’s run the mobile emulator. You will need to have your computer setup to use Hyper-V which should have been configured by Visual Studio and is part of Windows. If it was not configured, you can enable it by right clicking start, opening the control panel and going to `Programs and Features -> Turn Windows` Features On or Off and Turning it on. Some older computers cannot use HyperV due to hardware limitations.
![HyperV](https://raw.githubusercontent.com/IBM-DTeam/DB2Windows10UWP/master/screencaps/hyperv.png)

This is what the App looks like on Windows Mobile:
[![Mobile](https://raw.githubusercontent.com/IBM-DTeam/DB2Windows10UWP/master/screencaps/mobile.png)](https://raw.githubusercontent.com/IBM-DTeam/DB2Windows10UWP/master/screencaps/mobile.png)

The app is running with the exact same code on Windows Phone and can access the same database through the NodeJS Server.

## Comments
Windows 10 Universal Apps have a large potential since they can run on both Desktop and Mobile with the exact same code. Pairing this with the Power of DB2 allows for a rich and powerful experience. As you have just seen, it is very easy to use your current DB2 Database or a new one to drive a Windows 10 App. Thanks for reading my blog. If you have not seen my video version of this blog you can check it out [here](https://www.youtube.com/watch?v=an7SiJJ2VRo)