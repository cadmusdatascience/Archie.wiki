# Webjobs
Webjobs is a method for running a background process within the scope of a web app. Webjobs are based on a script, which can be written in a number of languages (bash, windows cmd, python, java, php, node), and can run either when triggered or it can continuously run in the background.

To start a new webjob, go to the WebJobs item on the app's side panel and follow the instructions.

The scripts are stored in ```D:\home\site\wwwroot\App_Data\jobs``` and the logs for a job are written in ```D:\home\data\jobs```

The script we are using for the training is called ```trainaccounts.sh``` and is stored in OneDrive, ```Technical Notes/Webjobs```.

More information on this topic can be found in the following links:  
[[https://stackoverflow.com/questions/26596968/azure-webjob-timeout-configuration-settings]]  
[[https://buildazure.com/2017/03/08/azure-functions-vs-web-jobs-how-to-choose/]]
[[https://docs.microsoft.com/en-us/azure/app-service/web-sites-create-web-jobs]]
[[https://docs.microsoft.com/en-us/azure/app-service/websites-dotnet-deploy-webjobs]]
[[https://docs.microsoft.com/en-us/azure/app-service/webjobs-sdk-get-started]]