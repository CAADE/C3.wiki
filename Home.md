# Commom Cloud Core (C3) Architectural Overview

Cloud Aware Application Development Ecosystem is a reference architecture that 
targets application developers that develop in the cloud. This reference architecture shows the use cases,
and specs for implementing the CCC Architecture. The architecture is broken up into several different
components and sections.

An introductory video that gives a brief overview of [Common Cloud Core](https://youtu.be/0s_tC5ZEWM4). There is also a Prezi available [here](https://prezi.com/view/k9fnujGd0nwqTdgYAspD/)
## Users

 * [Application Developer](Actor-ApplicationDeveloper)
 * [Stack Developer](Actor-StackDeveloper)
 * [Operations Engineer](Actor-OperationsManager)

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

![Image](./UseCases/UseCases.png)

## High Level Concepts
* Application Stack - contains a reference to services that are required to make an Application. There can be different 
configurations based on Environments
* Service -  represents a service running in different environments. Example: A MongoDB service could be a simple 
instance or a HA solution based on the environment it is running in.
* Composite Service - represents an aggregation of services that are managed together. There can be multiple 
configurations of composite services basd on environments.
* Script - a script that is run based on events that are happening in the System. Examples. Start, Stop, Deploy, upgrade.
* Image - a standard image that can be deployed to any number of clouds or environments.
* Envronment - A group of resources with policy that applications and services execute. Each Environment has unique 
policies that govern the services and applications in the environment.

![Image](./HighLevelConcepts.png)

### Environments and Applications

Application Stacks and Services can have a definition for individual environments. This allows
Application Developers to deploy applications to multiple environments.  In this example a simple 
NodeJS Application Stack can be deployed into four different environments with different service
topologies. Please look at Example for more [detailed examples](Examples) of a NodeJS application running in
multiple Environments.

#### Local Environment 

Only 3 containers or VMs are running this application in a VirtualBox
on the local machine.
![Image](./ApplicationsEnvironmentsLocal.png)

#### Development Environment 

Now the Application is running in the Cloud and we have introduced a
Working Node to handle some additional load and allow for scalability testing.

![Image](./ApplicationsEnvironmentsDevelopment.png)


#### Test Environment

Now the developer wants to test his code on an environment that has more debugging tools and
enough services to show the scalability and cloud awareness of his application.


![Image](./ApplicationsEnvironmentsTest.png)

#### Production Environment

Production Environment with High Availability Services to make sure we have QoS required by
SLAs that have been agreed to. Additional Services have been added and multiple instances of
primary services are running.

![Image](./ApplicationsEnvironmentsProduction.png)

## High Level Architecture
The CCC Architecture contains several subsystems and components. The following is a diagram on
how these components work together to fulfill the high level use cases.

![Image](./SummaryArchitecture.png)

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

## Detail Architectural Diagram
This shows the details of the subsystem's interactions

![Image](./TopLevelArchitecture.png)
