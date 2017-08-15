# Application Manager

Application Manager is the primary interface for the Application Developer for C3. 
It enables the developer to Use Application Stacks to rapidly develop, debug and deploy 
"Cloud Aware" applications.

## Use Cases

* [Deploy and Run Application](Scenario-LaunchApplication.md)
* Select Application Stack
* Select Environment
* Debug Application
* [Create Application Stack](Scenario-CreateApplicationStack.md)
* [Modify Application Stack](Scenario-UpdateApplicationStack.md)
* Remove Application Stack

![Image](./Actors/OperationsManager/UseCases.png)

## Actors

### Users 

* [Application Developer](Actors-ApplicationDeveloper.md)

![Image](./Solution/ApplicationManager/UserInteraction.png)

### Uses

* [Policy Manager](SubSystem-PolicyManager.md)
* [Environment Manager](SubSystem-EnvironmentManager.md)
* [Application Orchestrator](SubSystem-ApplicationOrchestrator.md)
* [Artifact Repository](SubSystem-ArtifactRepository.md)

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

