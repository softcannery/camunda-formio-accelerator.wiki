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

Verify the plugin is installed correctly and make sure that you select "Camunda Platform 7" for BPMN diagram:

<img width="780" alt="camunda" src="https://github.com/softcannery/camunda-formio-accelerator/assets/55990475/f852c42a-a111-495c-a2fe-e40ff27ddbaa">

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

![image](https://github.com/softcannery/camunda-formio-accelerator/assets/140441971/ec874dde-a422-4527-a3b9-64b095bb7068)

* The process and forms should be deployed:

![image](https://github.com/softcannery/camunda-formio-accelerator/assets/140441971/458963fe-890a-4ce2-a2e6-81155f544d9f)

* Go to **Start Process** and choose your bpmn

![image](https://github.com/softcannery/camunda-formio-accelerator/assets/140441971/6a46995b-e9a0-41ae-bdbc-ba81ed5cee5d)

* Fill out the form and submit it

![image](https://github.com/softcannery/camunda-formio-accelerator/assets/140441971/7ce133ca-b205-4384-8127-04ab7d31b835)

* Go to **Tasklist**, Review, Approve or Reject created task

![image](https://github.com/softcannery/camunda-formio-accelerator/assets/140441971/68705d7f-7aa2-479f-84df-ea9ec13ba8a8)

* Stop application

`docker compose down`
