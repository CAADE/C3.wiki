# CloudBroker

Cloud Broker is responsible for allocating resources on the Clouds attached to C3. Based of policies it will 
select the "right" cloud or clouds for the application to run. This can include selecting multiple clouds
for complex hybrid cloud workloads. It is the main interface to the SDI Public and Private clouds. 
Including VMWare, Containers, OpenStack, AWS, Google Cloud, etc...

## Use Cases

* 

![Image](./Solution/CloudBroker/UseCases.png)

## Actors

### Users 

* [User](User.md)

![Image](./Solution/CloudBroker/UserInteraction.png)

### Uses

* [SubSystem](./Solution/CloudBroker/SubSystem-CloudBroker.md)
* 

## Interface

* CLI - Command Line Interface
* REST-API - 
* Portal - Web Portal

## Logical Artifacts

*

![Image](./Solution/CloudBroker/Logical.png)

## Activities and Flows 

![Image](./Solution/CloudBroker/Process.png)

## Deployment Architecture

![Image](./Solution/CloudBroker/Deployment.png)

## Physical Architecture

![Image](./Solution/CloudBroker/Physical.png)

