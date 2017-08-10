# Application Developer
The Application Developer develops cloud aware applications.

## Use Cases
![Image](UseCases.png)
* [Create an Application](#create-application)
* [Launch application in an environment](#launch-application)
* [Update application in an environment](#update-application)
* [Run command](#run-command)
* [View Service and Application processes](#view-service)
* [Kill Application and Services](#kill-application)
* [Get logs](#get-logs)
* [Deploy an application](#deploy-application)

### Typical Workflow

Application Developers all work in different ways. This workflow show some possible workflows
for the typical application developer.

![Image](PrimaryWorkflow.png)

## User Interface

TBD

## Command Line

Examples on how to use UHC

### [Create Application](../../ApplicationManager/CreateApplication/CreateApplication.md)

```
# UHC app create <Application Name> --stack=<Application Stack>  # creates a new application from selected stack
```

### [Get an Application](../../ApplicationManager/GetApplication/GetApplication.md)
Allow the developer to attach an existing application to a project.
Great if they want to share an application or re-attach an application to a project.
```
# UHC app clone <Application Name> [--version=<Application Version>]
```

### <a id="launch-application"></a>[Launch an Application in an environment](../../ApplicationManager/LaunchApplication/LaunchApplication.md)

This command should make sure that the application is up. If the application is already up
then it should just return that it is up. If it is not up yet then it should launch the application.
This behavior should be consistent across all of the environments.

* Launch application in Specified environment
```
# UHC up --env=local  # Local machine
# UHC up              # local Machine
# UHC up --env=dev    # development environment
# UHC up --env=prod   # production environment
# UHC up --env=test   # test environment
# UHC up --env=<Environment Name>
```
* Launch service in application in default <local> environment
```
# UHC up redis    # Launch the redis service in the application
# UHC up mongo    # Launch the mongo service in the application
# UHC up web      # Launch the nodejs web service in the application
# UHC up worker   # Launch the nodejs worker service in the application
# UHC up worker --env=test   # Launch the nodejs worker service in the test environment
```

### <a id="update-application"></a>[Update an application](../../ApplicationManager/UpdateApplication/UpdateApplication.md)
When developers are working they need to update the application with new source code.
This could include any or all of the services in the application. The developer should be able
to update all of the services, one service and any number of services. The source code at the
top level project directory will be pushed out to the all of the services specified. If the service
does not have source code corresponding then it is checked for the latest updates.

* Update application on cloud in the test environment
```
# UHC update
```
* Update web service with new code in the development environment
The source code in the current project directory is propagated to the context (Machine, VM, or container) of the
service and the service is told to update. This could mean restart or just update source.
```
# UHC update web # update the default environment <local>
# UHC update worker
# UHC update worker --env=test # update the test environment
```
* Upgrade service with released changes. Example upgrade mongo DB to latest release
```
# UHC upgrade mongo    # in the default environment
# UHC upgrade mongo --env=test   # in the test environment
# UHC upgrade mongo --version=3.2.0   # upgrade to specific version
```
The [Operations Engineer](../OperationsManager/OperationsManager.md) is responsible for naming and creating environments.

### <a id="run-command"></a>[Run a Command](../../ApplicationManager/RunCommand/RunCommand.md)
Running a command might not seem like it makes sense in the case of an application, but there are several times when
a developer will want to test, or control their application while they are developing it. All commands are run in the
same security context and environment as the application is currently running or you can specify. You can also specify
that you want the command executed in the same container or machine as a specific service or process of a service.
* Run command in same environment as application
```
# UHC run "echo 'hello world'"
```
* Run command in specified environment for the application
```
# UHC run --env=test "echo 'hello world'"
# UHC run --env=<Environment Name> "echo 'hello world'"
```
* Run Command in all containers, VMs, or machines of specific service
This will run echo 'hello world' on every machine that has a redis service running for the application.
```
# UHC run --service=redis "echo 'hello world'"
```
* Run Command in a container, VM, or machine of specific service process
This will run echo 'hello world' on every machine that has a redis service running for the application.
```
# UHC run --service=redis.23143 "echo 'hello world'"
```

### <a id="view-service"></a>View Service and Application Processes
* Show processes for application
```
# UHC ps
ID      Name        Command      State
======  =========== ============ ==========
23143   redis       ./redis ...  Running
23144   redis       ./redis ...  Running
23145   redis       ./redis ...  Running
23146   mongo       ./mongo ...  Running
23147   worker      npm ...      Running
23148   worker      npm ...      Exit 0
23149   worker      npm ...      Starting
```

### <a id="kill-application"></a>Kill Application
* Kill all services on for the application
```
# UHC kill
```
* Kill specific service for the application
```
# UHC kill <Service_Name>
# UHC kill redis # kill redis - all processes running service
# UHC kill redis.23412 # kill redis - only the process with the process id.
# UHC kill 23412 # kill only the process with the process id.
```
### <a id="get-logs"></a>Get Logs
* Get logs of the application
```
# UHC logs
```
* Get logs of specific service
```
# UHC logs redis
```
* Get logs of specific process for the service
```
# UHC logs redis.23412
```
* Get specific log from machines that service processes are running
```
# UHC logs redis --log=/var/syslog
```

* Get specific log from machine that service is running
```
# UHC logs redis.223412 --log=/var/syslog
```

### <a id="deploy-application"></a>Deploy an application
* Deploy an application
```
# UHC deploy    # deploy application on server
# UHC publish   # publish application for a general access
```

