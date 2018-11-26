This page contains instructions about setting a Continuous Integration / Continuous Delivery (CICD) pipeline in Azure.

# Continuous Integration   
1. Go to Pipelines > Builds
2. New > New build pipeline
3. Select the folders to include (map) and those to exclude (cloak) 
4. From 'Select a template' choose 'Python package'.
5. Choose name
6. In 'Agent pool' choose 'Hosted VS2017'
7. In 'Build and Test' > 'Multipliers' enter 3.6
8. In 'Use Python' > Version spec enter 3.6
9. In 'Install dependencies' > Script enter:  
        `python -m pip install --upgrade pip && pip install -r requirements.txt`
10. Disable 'Flake8'
11. Disable 'pytest'
12. Disable 'Publish Test Results'
13. Disable 'Build sdist'
14. In 'Publish Artifact' insert path to the (top) folder that's being published
15. Press 'Save & queue'
16. Go to 'Pipelines > Builds' and check that the pipeline builds correctly

# Continuous Delivery
If there is no webapp set up for delivery, set a new one up, following the instructions at the end of the page  
1. lskdjflskjd

# Setting up a new webapp  
1. In the Azure portal, go to 'App Services'
2. Press 'Add'
3. Choose 'Web App'
4. Press Create
5. Enter Name, Subscription and Resource Group
6. In 'OS' select Windows and in 'Publish' select Code
7. Press Create
8. Go to the Created App service, and from 'Application settings' set 'PHP version' to Off and 'Python Version' to 3.4
9. Press Save
6. Enter Subscription
7. Select Res
Below are the instructions for publishing the application to Azure

1. In Visual Studio:
   - Right click on project, press Publish
   - Delete any profile if present
   - Press start
   - Go to advanced, select debug, press save
   - Create new, press publish
   - Choose a name
   - Press Create

2. Go to Azure Portal and log in, refresh to see the application

3. From Azure Portal select the application then
   - from Extensions select python version that you need  (Python 3.6.4 x64)
   - from Application settings make PHP = off ,python=3.4

4. From Advanced Tools select debugging - cmd :
   - go to home/site/wwwroot/  then upload the following files :  
	 web.config  
 	 runtime.txt  
         ptvs_virtualenv_proxy.py
   - These files can be found in TechnicalNotes>Publishing

5. Go to D:/home/python364x64/ then do :
   - `python -m pip install --upgrade pip`
   - ` FOR /F "delims=~" %f in (D:\home\site\wwwroot\requirements.txt) DO python -m pip install "%f"`

6. Set the application timeout according to the instructions found on the [FastCGI timeout](https://github.com/cadmusdatascience/Archie/wiki/FastCGI_timeout) page.

7. Edit the database connection details in the configurations.py file (D:\home\site\wwwroot\OutlookRecommenderService\configurations.py)