# Architectural Overview

The Common Cloud Core has 4 categories of services: Portal, Registry, Control and Orchestrator.


## [Users](Actors)

 * [Application Developer](Actor-ApplicationDeveloper)
 * [Stack Developer](Actor-OperationsManager)
 * [Operations Engineer](Actor-StackDeveloper)

## High level Use Cases

* [Create Application](UseCases-CreateApplication) - from application stack.
* [Run Application](UseCases-RunApplication) - on multiple environments, includes debug and execute
* [Deploy Application](UseCases-DeployApplication) - on multiple environments (Production, Test, etc...)
* [Manage Application Stack](UseCases-ManageApplicationStack) - includes creation, modification and version control for multiple environments.
* [Manage Service Template](UseCases-ManageServiceTemplate) - includes creation, modification and version control.
* [Test Application Stack](UseCases-TestApplicationStack) - make sure the application stack is good in all environments
* [Manage Infrastructure](UseCases-ManageInfrastructure) - connectivity to multiple clouds and single pane of glass for management.
* [Create Policies](UseCases-CreatePolicies) - for Infrastructure and Applications running in the system
* [Create Environments](UseCases-CreateEnvironments) - applications run in different environments including: Production, Test, Dev, etc...

![Image](UseCases/UseCases.png)

## Logical Architecture

The C3 Architecture contains several subsystems and components. The following is a diagram on
how these components work together to fulfill the high level use cases.

* [Application Analyzer](SubSystem-ApplicationAnalyzer) - Deep learning analytics for application optimization
* [Application Manager](SubSystem-ApplicationManager) - Manage Applications (Creation, Launch, Destroy, etc...)
* [Application Orchestrator](SubSystem-ApplicationOrchestrator) - Orchestrate services to serve up an application
* [Artifact Repository](SubSystem-ArtifactRepository) - Store images, Service Templates, Application Stacks, etc...
* [Cloud Broker](SubSystem-CloudBroker) - Distribute and manage requests to multiple clouds
* [Data Coordinator](SubSystem-DataCoordinator) - Coordinate images, and data between clouds
* [Environment Manager](SubSystem-EnvironmentManager) - Manage Envinronments for the system (Dev, Test, Production, etc...)
* [Identity Manager](SubSystem-IdentityManager) - Manage identity of the user across multiple clouds
* [Operations Manager](SubSystem-OperationsManager) - Operations Portal for managing Operations and Stack development. 
* [Policy Manager](SubSystem-PolicyManager) - Manage Policies for execution of services and applications in the system
* [Provision Engine](SubSystem-ProvisionEngine) - Provision services and application on resources from the cloud
* [SDI Cloud](SubSystem-SDICloud) - Any Private SDI Cloud including VMWare, OpenStack, Nutantix, Containers, etc...
* [Public Cloud](SubSystem-PublicCloud) - Public Clouds including AWS, IBM Cloud, Google Cloud Engine, etc...
* [Telemetry SNAP](SubSystem-TelemetrySNAP) - Telemety Bus from multiple clouds, services and application stacks.

![Image](Solution/Logical.png)

## Process Architecture
The subsystems of C3 request information from each other to accomplish the use cases of the system.
This diagram shows how these microservices are connected and what they share between each other.

![Image](Solution/Processs.png)

## Deployment model

The architecture consists of several micro services that form the application this diagram shows how those
microservices are connected together, deployed and storage requirements.

![Image](Solution/Deployment.png)

## Physical Architecture

This is the physical layout of microservices on the nodes in a Cloud or multiple Clouds.

![Image](Solution/Physical.png)

