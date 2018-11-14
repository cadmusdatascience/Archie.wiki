# Webjobs
Webjobs is a method for running a background process within the scope of a web app. Webjobs are based on a script, which can be written in a number of languages (bash, windows cmd, python, java, php, node), and can run either when triggered or it can continuously run in the background.

To start a new webjob, go to the WebJobs item on the app's side panel and follow the instructions.

The scripts are stored in ```D:\home\site\wwwroot\App_Data\jobs``` and the logs for a job are written in ```D:\home\data\jobs```

The script we are using for the training is called ```trainaccounts.sh``` and is stored in OneDrive, ```Technical Notes/Webjobs```.

More information on this topic can be found in the following links:  
[[https://stackoverflow.com/questions/49116933/fastcgi-process-exceeded-configured-request-timeout-azure-app-service]]  
[[http://www.slowtick.com/pages/az-appgw-timeouts]]