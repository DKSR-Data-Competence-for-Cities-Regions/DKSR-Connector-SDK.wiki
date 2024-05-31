## Install required Connector SDK dependencies  

Download the files provided into a folder locally from https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/wiki/Software-Components-Required

Command for installing the _install_dependencies.bat_ file (https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/blob/main/install_dependencies.bat) is provided in the main repository. Open command console and run the _.bat_ file. The provided dependencies would be installed in the local MAVEN repository.

## JAVA project Setup 
For this, users need to correctly set the MAVEN repository with the necessary Environment variables. Once the repository is available, create a new JAVA project in Intellij and include the POM files as provided.

After installing the dependency, create a maven project and add the below dependency to the project,

![image](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102675978/d840d94b-08a2-4654-a679-dc8e45ec4b82)

After adding the dependency add plugins to create a fat jar with vertx launcher and main verticle.

![image](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102675978/f0b7aa20-085f-45df-bd36-406adfb84702)

Vertx launcher and Main verticle configuation.

![image](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102675978/4568f9dd-baf6-4ec0-bc70-c0e5cb335f24)

Sample project structure in the IDE,

![image](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102675978/5c54d40d-0757-4acc-9f84-1d0d9fb45bc6)
