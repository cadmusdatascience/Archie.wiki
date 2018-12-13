This page contains instructions about setting a Continuous Integration / Continuous Delivery (CICD) pipeline in Azure.

# Continuous Integration - TFVC  
1. Go to 'Pipelines > Builds'
2. Click 'New > New build pipeline'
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
13. In Use Python set Version spec to 3.6 and change the name accordingly
14. Disable 'Build sdist'
14. In 'Publish Artifact' insert path to the (top) folder that's being published
15. In 'Triggers', enable continuous integration
16. Press 'Save & queue'
17. Go to 'Pipelines > Builds' and check that the pipeline builds correctly

# Continuous integration - Git
1. Go to 'Pipelines' > 'Builds'
2. Click 'New' > 'New build pipeline'
3. Select 'Azure Repos Git'  
4. Select Team project, repository and branch; Press Continue  
5. From 'Select a template' choose 'Python package'  
6. In 'Pipeline':  
    - Choose name  
    - For 'Agent pool' select 'Hosted VS2017'  
7. In 'Build and Test':  
    - Set 'Multipliers' to 3.6
8. In Use Python $(python.version)  
    - Set 'Version spec' to 3.6
9. In 'Install dependencies':
    - Set 'Script' to python -m pip install --upgrade pip && pip install -r requirements.txt  
    - In 'Advanced' set 'Working Directory' to the directory containing the requirements.txt file  
    - Click 'Fail on Standard Error'
10. Disable 'Flake8'
11. Disable 'pytest'
12. Disable 'Publish Test Results'
13. In 'Use Python >=3.6':  
    - Set 'Version spec' to 3.6  
14. Disable 'Build sdist'
14. In 'Publish Artifact':  
    - Set 'Path to publish' to the (top) folder being published
15. In 'Triggers':  
    - Enable continuous integration
16. Press 'Save & queue'
17. Go to 'Pipelines' > 'Builds' and check that the pipeline builds correctly

# Continuous Delivery
If there is no webapp set up for delivery, set a new one up, following the instructions in the 'Setting up a new webapp' section further down.  
1. Go to 'Releases'
2. 'New' > 'New release pipeline'
3. Select 'Deploy a Python app to Azure App Service and Azure database for MySQL'
4. In 'Pipeline' > 'Add an Artifact'
    * In 'Source (build pipeline)' select the ci pipeline created in the Continuous Integration step. 
    * In 'Default version' choose 'Latest'
    * Press 'Add'
    * On the new artifact box, enable the 'Continuous Deployment Trigger'
6. Edit Stage 1
7. Remove 'Azure MySQL DB Deploy'
8. In Stage 1
    * Choose Azure Subscription
    * Choose the web app service name
    * in 'Python App Framework' Choose Flask
9. In 'Install Python Extension'
    * In 'Install Extensions' select Python 3.6.4 x64
    * Change the 'Display name' accordingly
10. In 'Deploy Azure App Service'
    * In 'Package or folder' choose the folder that's one level up from the project's folder (usually called 'dist')
11. Rename the release, by clicking at its name at the top of the screen
12. Save the release
13. Go to 'Pipelines' > 'Releases' select the new release and press 'Create a release'
14. See that everything is released ok.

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

