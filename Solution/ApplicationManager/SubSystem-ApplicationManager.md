# Application Manager

Application Manager is the primary interface for the Application Developer for C3. 
It enables the developer to Use Application Stacks to rapidly develop, debug and deploy 
"Cloud Aware" applications.

## Use Cases

* [Deploy and Run Application](Scenario-LaunchApplication)
* Select Application Stack
* Select Environment
* Debug Application
* [Create Application Stack](Scenario-CreateApplicationStack)
* [Modify Application Stack](Scenario-UpdateApplicationStack)
* Remove Application Stack

![Image](./Actors/OperationsManager/UseCases.png)

## Actors

### Users 

* [Application Developer](Actors-ApplicationDeveloper)

![Image](./Solution/ApplicationManager/UserInteraction.png)

### Uses

* [Policy Manager](SubSystem-PolicyManager)
* [Environment Manager](SubSystem-EnvironmentManager)
* [Application Orchestrator](SubSystem-ApplicationOrchestrator)
* [Artifact Repository](SubSystem-ArtifactRepository)

## Interface

* CLI - Command Line Interface
* REST-API - 
* Portal - Web Portal

## Artifacts

* Application
* Application Stack
* Service

![Image](./Solution/ApplicationManager/Logical.png)

## Services

