# FastCGI timeout
When the web service takes a long time to reply, the FastCGI module can stop. To avoid this add the following code to a file named applicationHost.xdt and place it in D:\home\site.

```xml
<?xml version="1.0"?>
<configuration xmlns:xdt="http://schemas.microsoft.com/XML-Document-Transform">
  <system.webServer>
    <fastCgi>
      <application xdt:Locator="Match(fullPath)" xdt:Transform="SetAttributes(activityTimeout)"
            fullPath="D:\home\python364x64\python.exe" activityTimeout="600"/>
    </fastCgi>
  </system.webServer>
</configuration>
```
This will create a timeout of 10 mins (600 seconds) before the web service is stopped.

More information on this topic can be found in the following links:  
[[https://stackoverflow.com/questions/49116933/fastcgi-process-exceeded-configured-request-timeout-azure-app-service]]  
[[http://www.slowtick.com/pages/az-appgw-timeouts]]