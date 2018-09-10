# Publishing instructions

Below are the instructions for publishing the application to Azure


* In Visual Studio:
* * Right click on project, press Publish
* * Delete any profile if present
* * Press start
* * Go to advanced, select debug, press save
* * Create new, press publish
* * Choose a name
* * Press Create

* Go to Azure Portal and log in, refresh to see the application

* From Azure Portal select the application then 
* * from Extensions select python version that you need  (Python 3.6.4 x64)
* * from Application settings make PHP = off ,python=3.4

* From Advanced Tools select debuging - cmd :
* * go to home/site/wwwroot/  then upload the following files :  
	 web.config  
	 runtime.txt  
         ptvs_virtualenv_proxy.py
* * These files can be found in TestDataSets>Publishing

* Go to D:/home/python364x64/ then do :
* * `python -m pip install --upgrade pip`
* * ` FOR /F "delims=~" %f in (D:\home\site\wwwroot\requirements.txt) DO python -m pip install "%f"`

* Set the application timeout according to the instructions found on the [FastCGI timeout](https://github.com/cadmusdatascience/Archie/wiki/FastCGI_timeout) page.
