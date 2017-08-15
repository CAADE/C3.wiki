# EnvironmentManager

Environment Manager manages the environments in C3. An Environment represents a segment of the 
clouds that are targeted for specific type of work during the development cycle. For example a C3
instance might have a Development, Test, UAT, and Production Environment. Application Stacks have a
definition for each Environment. When a developer launchs and Application they select the environment 
they want it running on.

## Use Cases

* 

![Image](./Solution/EnvironmentManager/UseCases.png)

## Actors

### Users 

* [User](User.md)

![Image](./Solution/EnvironmentManager/UserInteraction.png)

### Uses

* [SubSystem](./Solution/EnvironmentManager/SubSystem-EnvironmentManager.md)
* 

## Interface

* CLI - Command Line Interface
* REST-API - 
* Portal - Web Portal

## Logical Artifacts

*

![Image](./Solution/EnvironmentManager/Logical.png)

## Activities and Flows 

![Image](./Solution/EnvironmentManager/Process.png)

## Deployment Architecture

![Image](./Solution/EnvironmentManager/Deployment.png)

## Physical Architecture

![Image](./Solution/EnvironmentManager/Physical.png)

