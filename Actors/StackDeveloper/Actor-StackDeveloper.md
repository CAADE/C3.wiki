# Stack Developer
The Stack Developer is responsible for developing Application Stack and Service Templates

## Use Cases

![Image](./Actors/StackDeveloper/UseCases.png)

* [Create Application Stack](#create-application-stack)
* Modify Application Stack
* Version Application Stack
* [Create a Service Template](#create-service-template)
* [Launch and Test Service Template](#launch-and-test-service-template)
* [Update Service Template](#modify-service-template)
* [Publish Service Template to a Catalog](#publish-service-template)
* [Create a Stack Template](#create-stack-teemplate)
* [Launch and Test Stack Template](#launch-and-test-stack-from-template)
* [Update Stack Template](#modify-stack-template)
* [Publish Stack Template to Catalog](#publish-stack-template)
* [List Stack Templates](#list-stack-templates-or-service-templates)
* [Show Stack Template Details](#show-stack-template-or-service-template)

### Primary Workflow

![Image](./Actors/StackDeveloper/Workflow.png)

This represents a typical workflow of the stack developer. Not all steps in the workflow need 
to be taken in order. This just represents a typical workflow.

## User Interface
TBD

## Command Line
Examples on how to use C3 for the Stack Developer

### Create Service Template

Usually Service Template is a combination of manifests, scripts and media files.
On a file system it can be represented as a project folder.

```
# C3 service-template create --name=MongoDb                     # creates new service template with specified name from the base skeleton
# C3 service-template clone --name=MongoDb [--version=3.2.0]    # downloads existed service template from a server
```

Example of service template structure:
```text
|--my-service-template/       # root project folder
   |--media/                  # folder with media files
        |--my-script.sh
        |--my-configuration.json
        |--my-media-folder/
            |--my-distributive.rpm
   |--orchestration/                 # folder with an orchestration scripts for possible events
        |--install-execute-setup-my-service.sh
        # or
        |--install/                                # name of an event
            |--execute/                            # phase name
                |--setup-my-service.sh             # script name
            |--post-execute/
                |--validate-service.sh
            |--pre-process-dependencies/
                |--validate-dependencies.sh
            |--process-dependencies/
                |--configure-dependencies.sh
   |--environments/             # folder with environment profiles
        |--dev.yaml
        |--testing.yaml
        |--prod.yaml
|--service.yaml                # service template manifest file
```

### Modify Service Template
```
# C3 service-template push   # push changes made locally to server
# C3 service-template pull   # pull changes from server
# C3 service-template set-version 1.7.0.RC1   # update service version
```

### Launch and Test Service Template
```
# C3 service up [--env=<Environment Profile>]      # provision new environment from service template
# C3 service update [--env=<Environment>]          # update service in environment
# C3 service kill [--env=<Environment>]            # delete service from environment
# C3 service run --event=<Event> [--env=<Environment>]  # run specified event
# C3 service run --commmand="echo 'hello world'" [--env=<Environment>]  # run specified shell command
```

### Publish Service Template
```
# C3 service-template publish   # publish service template for a general access
```

### Create Stack Template
Create a stack template.
```
# C3 stack-template create --name=3-Tier-App                   # creates new stack template with specified name from the base skeleton
# C3 stack-template clone --name=3-Tier-App [--version=1.0.0]  # downloads existed stack template from server
```

Example of stack template structure:
```text
|--my-stack-template/
    |--service-A/
        |--service.yaml                    # contains manifest of child service A with reference on service template
    |--service-B/
        |--media/
            |--custom-media-script.sh      # custom script for service B
        |--orchestrations/
            |--install
                |--execute/
                    |--customize-my-service.sh  # custom orchestration script for service B
        |--service.yaml                     # contains manifest of child service B
    |--environments/                        # folder with environment profiles
        |--local.yaml
        |--dev.yaml
        |--testing.yaml
        |--prod.yaml
|--stack.yaml                              # stack template manifest file
```

### Modify Stack Template
Modify a stack.
```
# C3 stack-template push   # push changes made locally to server
# C3 stack-template pull   # pull changes from server
# C3 stack-template set-version 1.1.0.RC   # update stack version
```

### Launch and Test Stack from Template
```
# C3 stack up [--env=<Environment Profile>]      # provision new environment from stack
# C3 stack update [--env=<Environment>]          # update all stack services in environment
# C3 stack delete [--env=<Environment>]          # delete all stack services in environment
```

### Publish Stack Template
```
# C3 stack-template publish   # publish stack template for general access
```

### List Stack Templates or Service Templates
List available stack templates or service templates.
```
# C3 stack-template ls
# C3 stack-template ls <regex>

# C3 service-template ls
# C3 service-template ls <regex>
```

### Show Stack Template or Service Template
Show details about stack template or service template for the specified environment.
```
# C3 stack-template show --name=<Stack Template Name>
# C3 stack-template show --name=<Stack Template Name> [--version=<Version>] [--env=<Environment>]

# C3 service-template show --name=<Service Template Name>
# C3 service-template show --name=<Service Template Name> [--version=<Version>] [--env=<Environment>]
```

