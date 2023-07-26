## Pre-requisites
- [Camunda Modeler 5.x](https://github.com/softcannery/camunda-formio-accelerator/wiki/Getting-Started#install-camunda-modeler-5x)
- [Camunda Modeler Formio Plugin](https://github.com/softcannery/camunda-formio-accelerator/wiki/Getting-Started#install-formio-plugin)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- Docker Compose v2 (embedded to Docker Desktop, [can be installed separately](https://github.com/docker/compose/releases))
- [OpenJDK 17](https://jdk.java.net/archive/)

### Install Camunda Modeler 5.x
* Download the last version of [Camunda Modeler](https://downloads.camunda.cloud/release/camunda-modeler/)
* Unzip it to work directory

### Install Formio Plugin
* Download last version of `formio-plugin.zip` from [releases](https://github.com/softcannery/camunda-formio-accelerator/releases/)
* Extract the downloaded formio-plugin.zip into its own folder inside your Camunda Modeler plugins folder (example: ".../plugins/formio-plugin/" should then contain the contents of the .zip file you downloaded). Depending on the operating system you are using you can find your plugins folder here:

> Windows:

`%APPDATA%/camunda-modeler/plugins`
> Linux:

`$XDG_CONFIG_HOME/camunda-modeler/plugins`
or
`~/.config/camunda-modeler/plugins`

> Mac OS:

`~/Library/Application Support/camunda-modeler/resources/plugins`
or
`/Users/{USER_NAME}/Library/Application Support/camunda-modeler/resources/plugins`

Verify the plugin is installed correctly:

![image](https://github.com/softcannery/camunda-formio-accelerator/assets/140441971/3b9cc5d9-deab-442e-a5f7-e918bec38171)

## Start application

### Run application with docker-compose

* `docker compose pull`

* `docker compose up -d --no-build`

### Local build and run

* `mvn package -ntp`

* `docker compose build`

* `docker compose up -d`
 
## Use application

* Create and save new BPMN diagram in [Modeler](https://github.com/softcannery/camunda-formio-accelerator/wiki/Getting-Started#install-camunda-modeler-5x)

* Start [application](https://github.com/softcannery/camunda-formio-accelerator/wiki/Getting-Started#start-application)

* Go to [localhost](http://localhost) and Deploy created form and/or diagram

![image](https://github.com/softcannery/camunda-formio-accelerator/assets/140441971/94f7b877-4605-4d57-9582-4d6e208d7546)

* Should be 

![image](https://github.com/softcannery/camunda-formio-accelerator/assets/140441971/39acaf65-0d89-4dc7-9435-bdf3f1fc5139)

* Go to **Start Process** and choose your bpmn

![image](https://github.com/softcannery/camunda-formio-accelerator/assets/140441971/f19e86b9-c3f7-414c-b612-b3a2194ba1a7)

* Fill out the form and submit it

![image](https://github.com/softcannery/camunda-formio-accelerator/assets/140441971/f78030b4-26a5-4e7e-9914-9cf8e149df2d)

* Go to **Tasklist**, Review, Approve or Reject created task

![image](https://github.com/softcannery/camunda-formio-accelerator/assets/140441971/757c8f82-9538-4e10-8fde-d2511c9f08b3)

* Stop application

`docker compose down`
