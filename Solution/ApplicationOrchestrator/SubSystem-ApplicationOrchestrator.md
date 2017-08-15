# Application Orchestrator

Application Orchestrator is responsible for taking the Application Stack 
definition and coordinating the provisioning of resources in the Cloud
through the Cloud Broker. And then installing and configuring software 
stacks on the resources in a coordinated manner.

## Use Cases

## Actors

### Users 

* [Cloud Broker](SubSystem-CloudBroker)
* [Provision Engine](SubSystem-ProvisionEngine)
* [Data Coordinator](SubSystem-DataCoordinator)
* [Identity Manager](SubSystem-IdentityManager)
* Telemetry Bus SNAP
* [Application Manager](SubSystem-ApplicationManager)
* [Application Analyzer](SubSystem-ApplicationAnalyzer)

### Uses

* [Launch Application](Scenario-LaunchApplication)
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
