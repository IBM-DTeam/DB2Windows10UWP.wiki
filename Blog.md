# Easily Use DB2 to Drive a Windows 10 Universal App

Hello, my name is James and I am going to be showing you how to connect a Windows 10 Universal App through a NodeJS server to a DB2 database. Below you will find a step by step guide, with code examples, to help you connect a DB2 Database to a Windows 10 Universal App (UWP App).

## NodeJS
I am using ES6 Javascript standards. To enable this in legacy NodeJS we need to make an index.js file like this to execute our main app.js file.
```
require('babel/register');
require('./app.js');
```
The Windows 10 Universal API does not have the .NET ODBC Driver. To solve this, we use a NodeJS server to act as an intermediary ODBC client. We then pass the results via HTTP to our Windows 10 App as an Array of JSON Objects. First we need to import the IBMDB package in node. 
<code>
I have written the following connection and query functions to abstract the query process. 
<code>
I use Express for HTTP. Here is the HTTP Get function. 
<code>
On request we make a query to the database like this and take the resulting array of rows and map it onto our container object.
<code>
Our container object is defined like so.
<code>
We then serialize and return the resulting array of objects like this. <start the server up>
<code>
 
<Visual Studio Project>
Now let’s open up Visual Studio 2015 Community Edition. I am using a C# Windows 10 App project. You can create an empty Windows 10 Universal project by going to File -> New -> Project
<screencap>
and from the templates Select Visual C# -> Windows -> Universal. Select Blank App and give it a name and select where to save it.
<screencap>
<Setup a project>

<HTTP Connection Code and JSON>
When the app starts it goes to this Test Selection page. I use this HTTP Wrapper Class to make an HTTP Get call. Then I process the result with the Windows.Data.Json library. I have made two classes, Test which stores the list of Questions and some state information and Question which stores a Question, its Options and Answers as well as more state information. Each question was a row in a Table from our database. I setup each classes constructor to take the JsonValue objects and unwrap them. Each view gets a reference to a Test or Question to render its content.

<Running the App>
Now let’s run the App. I can launch the App on my local machine which is the default or I can use the mobile emulator for Windows 10.

First the Local Machine. This will install the app with a temporary developer certificate on your computer. You will need to enable developer mode in Windows 10 by going to Settings -> Updates and Security -> Developer Options and turning on Developer mode. Now you can run your self-signed apps.

This is what our App looks like on Desktop. We can go into the Fundamentals Quiz select which categories we want and then try and answer some questions.

Now let’s run the mobile emulator. You will need to have your computer setup to use Hyper-V which should have been configured by Visual Studio and is part of Windows. If it was not configured, you can enable it by right clicking start, opening the control panel and going to Programs and Features - > Turn Windows Features On or Off and Turning it on. Some older computers cannot use HyperV due to hardware limitations.

Here we see Windows Phone booting up and then our app will side load and run. The app is running with the exact same code on Windows Phone and can access the same database through the NodeJS Server.

<Comments>
Windows 10 Universal Apps have a large potential since they can run on both Desktop and Mobile with the exact same code. Pairing this with the Power of DB2 allows for a rich and powerful experience. As you have just seen, it is very easy to use your current DB2 Database or a new one to drive a Windows 10 App. For code examples please take a look in the description for a link to my blog on this video. Thanks for watching this demo. Please like and subscribe if you enjoyed this video and leave a comment below. Also, don’t forget to check out some of our other videos about DB2.
