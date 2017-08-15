# Application Orchestrator

Application Orchestrator is responsible for taking the Application Stack 
definition and coordinating the provisioning of resources in the Cloud
through the Cloud Broker. And then installing and configuring software 
stacks on the resources in a coordinated manner.

## Use Cases

## Actors

### Users 

* [Cloud Broker](SubSystem-CloudBroker.md)
* [Provision Engine](SubSystem-ProvisionEngine.md)
* [Data Coordinator](SubSystem-DataCoordinator.md)
* [Identity Manager](SubSystem-IdentityManager.md)
* Telemetry Bus SNAP
* [Application Manager](SubSystem-ApplicationManager.md)
* [Application Analyzer](SubSystem-ApplicationAnalyzer.md)

### Uses

* [Launch Application](Scenario-LaunchApplication.md)
* [Rebalance Application]
* [Get Application Analyzer]
* [Check Health of Application]
* [Coordinate Application StartUp]

![Image](./Solution/ApplicationOrchestrator/UseCases.png)

## Interface

* Rest API

## Artifacts

* ApplicationInstance
* ServiceInstance

![Image](./Solution/ApplicationOrchestrator/Logical.png)

## Deployment

![Image](./Solution/ApplicationOrchestrator/Deployment.png)

## Physical

![Image](./Solution/ApplicationOrchestrator/Physical.png)

## Services

TBD
