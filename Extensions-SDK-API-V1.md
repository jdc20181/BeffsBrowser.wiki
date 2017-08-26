**NOT completed documentation. Just an overview is available for now - This documentation is Version 1, and doesn't include much information. The system is still in development.**

**A Actual Set of SDK Tools, including samples will be developed and released later on**

**The API Code you have to submit with your extention needs to be in VB.NET or it will not be accepted**

**Any questions during the beta period should be asked immediately**

**Term API is a broad term used, and is meant to be the snippet required for the backend work of your Extension to launch from BeffsBrowser**


Extensions SDK & API 

V. 1.0 Beta

**Overview**

The Software Development Kit, and API, is a small complex set of details to adding your extension to BeffsBrowser. Because everything is “Localized” there is a few more steps to insuring your application/extension will work properly. In addition there is some standard rules, and general “guidelines” which aren’t necessary written rules, but recommendations. Outlined is also the adoption process, and approval process. 

Localized, means your extension is going to be downloaded either WITH BeffsBrowser or as a separate application which can be downloaded and launched from BeffsBrowser. This is quite simply because BeffsBrowser is still small, so we must utilize what resources are available. An Extensions “Wiki” will be set up until a website, more professional/permanent can be created.  In addition to the term Localized, you will need to make sure your application/extension is an executable file.  

You will need to set up a bit of code using some Documentation from Microsoft to complete the initializing and setup the connection between your application and BeffsBrowser. This is really simple, however, to save resources we will only want this performed during certain scenarios. The Extensions page, will be viewed from BeffsBrowser, so upon completing the installation you will need to check for the file existence, and add the button to launch the application. 

Formatting your Deployment for BeffsBrowser is very specific. It needs to have the BeffsBrowser Icon  OR Name displayed when viewed from the task manager. Please understand that your extension is meant to ONLY launch from BeffsBrowser. Not as a stand alone application. To prevent launching outside of BeffsBrowser, you will need to make sure no shortcuts are created. 

Designing a decent UI is important for approval of your extension – Upon approval you will be requested to submit your code for the initializing process upon installing your extension. Make sure to follow all windows standards, when installing including prompts, warnings etc. 

Error Handling and feedback registering is not required but recommended, as BeffsBrowser is not liable for bugs, issues, or anything that goes wrong with your extension it is you the author’s responsibility to ensure the quality of your extension. 
















Documentation related to completing tasks mentioned:

Checking for file existence – https://msdn.microsoft.com/en-us/library/y1036s54(v=vs.100).aspx

Process.Start (Launching the app) -

https://msdn.microsoft.com/en-us/library/e8zac0ca.aspx 

**Understand this is version 1, a better system is still in development**