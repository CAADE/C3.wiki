# Operations Manager
Operations Manager is responsible for giving the operator the ability to create 
Service Templates, Application Stacks, Evnrionments and policies reguarding those elements. 
This is the main interface for the C3 Operator.

## Use Cases
* [Create Environment](Scenario-CreateEnvrinonment)
* [Create Application Stack](Scenario-CreateApplicationStack/README)
* Create Service Template
* Modify Service Template
* [Modify Application Stack](Scenario-UpdateApplicationStack/README)
* Test Service Template
* Test Application Stack
* Manage Artifact Repository
* Manage Policies for Environment
* Manage Policies for Application Stack
* Modify Environment

![Image](./Solution/OperationsManager/UseCases.png)

## Actors
Users 
* [Operations Manager](Actor-OperationsManager)

Uses
* [Policy Manager](SubSystem-PolicyManager)
* [Environment Manager](SubSystem-EnvironmentManager)
* [Provision Engine](SubSystem-ProvisionEngine)
* [Artifact Repository](SubSystem-ArtifactRepository)

## Interface
* CLI
* REST-API
* Portal

## Logical Artifacts

*

![Image](./Solution/OperationsManager/Logical.png)

## Activities and Flows 

![Image](./Solution/OperationsManager/Process.png)

## Deployment Architecture

![Image](./Solution/OperationsManager/Deployment.png)

## Physical Architecture

![Image](./Solution/OperationsManager/Physical.png)


## Example Application Stack

```name: NodeJS
version: 3

Services:
  web:
    ports: 1337
    expose: 1337
    parameters:
      - name: MyName
      - location: MyLocation
  redis:
    ports: 6379
  mongo:
    ports: 27017
 ```  
