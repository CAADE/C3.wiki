# ProvisionEngine

The Provision Engine is responsible for making sure the resources have the correct software installed
and configured for the services and applications that are running. It must be able to provision software
based on the Service Templates and the Application Stacks.


## Use Cases

* [Start Service](Scenario-StartService.md)
* [Kill Service](Scenario-KillService.md)
* [Run Command with Service](Scenario-RunCommand.md)

![Image](./Solution/ProvisionEngine/UseCases.png)


## Actors

### Users 

* [Application Orchestrator](SubSystem-ApplicationOrchestrator.md)

### Uses

* [SDI Cloud](SubSystem-SDICloud.md)
* [Identity Manager](SubSystem-IdentityManager.md)

## Interface

* CLI - Command Line Interface
* REST-API - 
* Portal - Web Portal

## Logical Artifacts

*

![Image](./Solution/ProvisionEngine/Logical.png)

## Activities and Flows 

![Image](./Solution/ProvisionEngine/Process.png)

## Deployment Architecture

![Image](./Solution/ProvisionEngine/Deployment.png)

## Physical Architecture

![Image](./Solution/ProvisionEngine/Physical.png)


