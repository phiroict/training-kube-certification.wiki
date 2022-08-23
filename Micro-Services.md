# Microservices 

These microservices are in the apps folder and have four projects 
- A datasource service (Rust application) called `datasource`
- A gateway service (Rust application) called `gateway`
- A service_template (A template for a new Rust application that is configured to use Rocket) called `service_template`
- An interface project (Rust library) called `application_interfaces`

![Interconnectin](docs/images/Rust_component_configuration.png)
 
## Language 

The application is written in [Rust](https://rustup.rs/)
You need to install the `rustup` application and then install the toolchain. 

```bash
rustup install stable 
rustup override set nightly
cargo install cargo-release
rustup component add clippy
rustup component add rustfmt
```

There are several layers in which this application is build and tested.
1. Compile with `cargo`'
2. Compile with a docker builder container 
3. Deploy as a container
4. Deploy as a docker-compose stack
5. Build and deploy in a concourse pipeline
6. Deploy from a argocd pipeline 


### 1 compile 

Compile the application from the apps/<application> folder with 

```bash
cargo build
```

And run it with 

```bash
cargo run 
```

The application will be created in the target/debug folder and you can run it also from the commandline for instance with the gateway application 

```bash
# From the apps directory
cd target/debug/gateway
./gateway
```

There are make tasks that run these for you. 

| Make task                        | description                                                                                                                                      |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| app_init                         | Setup rust for nightly build use (Rocket, the service framework needs that)                                                                      |
| app_build_gateway                | Build the gateway microservice application                                                                                                       |
| app_build_datasource             | Build the datasource microservice application                                                                                                    |
| app_build_all                    | Build all the microservices                                                                                                                      |
| app_run_all                      | Run the microservices locally on the machine.                                                                                                    |
| app_build_gateway_release        | Build the Rust release version                                                                                                                   |
| app_build_datasource_release     | Builds the Rust release version                                                                                                                  |
| app_build_all_release            | Build all release versions                                                                                                                       |

## 2 build container - 3. deploy container to repository

You can let docker do the heavy lifting and build a container that builds the application for you. This then creates another container image
you can use to run the rust application. It has the advantage you do not have to bother with having a rust compiler on your system, or running it in a 
CI/CD pipeline.

Before you start you need to make sure you have a docker repository account. Then in the Makefile you need to replace the references to `phiroict/` in the docker
build and push commands with your own docker hub account name.
Before running the tasks, you need to login to your account first:
```bash
docker login
```
This will store a token on your machine so you can push your containers. 


These makefiles run the command

| Make task                        | description                                                                                                                                      |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| app_container_gateway            | Create the docker image for the gateway microservice                                                                                             |
| app_container_datasource         | Create the docker image for the datasource microservice                                                                                          |
| app_container_build_all          | Build all containers for the microservices                                                                                                       |

If you want to know what these make commands do read in the `Makefile` what commands are run:

```makefile
app_container_gateway:
	docker build --build-arg path=apps --build-arg app_name=gateway -t phiroict/training_k8s_rust_gateway:$(version) -f infra/docker/Dockerfile  .
	docker push phiroict/training_k8s_rust_gateway:$(version)
app_container_datasource:
	docker build --build-arg path=apps --build-arg app_name=datasource -t phiroict/training_k8s_rust_datasource:$(version) -f infra/docker/Dockerfile  .
	docker push phiroict/training_k8s_rust_datasource:$(version)
app_container_build_all: app_container_gateway app_container_datasource
```
(Note the phiroict references you need to change to your own docker hub account)

The tabbed in lines are bash commands executed on your machine. 
So for instance:
`make app_container_gateway` runs this 

```bash
	docker build --build-arg path=apps --build-arg app_name=gateway -t phiroict/training_k8s_rust_gateway:$(version) -f infra/docker/Dockerfile  .
	docker push phiroict/training_k8s_rust_gateway:$(version)
```
The `$(version)` is a variable set in the top of the `Makefile`. 
More info about makefiles and the make tool [here](https://makefiletutorial.com/)

# 4. Docker compose 

To test how the containers work in conjunction with each other you can deploy them as a docker compose stack.

| Make task                        | description                                                                                                                                      |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| docker_compose_run               | Run the images in a docker compose stack locally                                                                                                 |
| docker_compose_stop              | Stop and delete local docker compose stack                                                                                                       |

In the `infra/docker` folder you will find the `docker-compose.yml`
This will define the services: 

```yaml

---
services:
  gateway:
    image: phiroict/training_k8s_rust_gateway:20220809.2
    ports:
    - "8100:8001"
    environment:
    - DATASOURCE_URL=dataset:8010/data
  dataset:
    image: phiroict/training_k8s_rust_datasource:20220809.2
    ports:
    - "8110:8010"
```

In the image fields you need to set the docker image name you just build. This compose file passes the environment variables to the 
container, note that this will be done in a similar way in the kubernetes configuration.  Also note the service names `gateway` and `dataset` as these would 
be the host names the containers to connect to each other on their network. Again, kubernetes will work in a similar way.
So for instance, gateway reaches the dataset container by `http://dataset:8010` this name is resolved by docker-compose as well the kubernetes dns subsystem.

# 5. Concourse pipeline 
This assumes you have provisioned a [cluster](Kubernetes-Cluster-Provision) and setup the [credentials](Secrets-And-Security)  
Relevant make tasks:

| Make task                        | description                                                                                                                                      |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| concourse_init                   | Downloads concourse CI on k8s, creates the `concourse-main` namespace                                                                            |
| concourse_keygen                 | Generate keys for concourse                                                                                                                      |
| concourse_create                 | Creates the stack for concourse, needs init and keygen to have run at least once                                                                 |
| concourse_delete                 | Remove the concourse stack, leaves the `concourse-main` namespace                                                                                |
| concourse_all                    | Runs complete concourse installation                                                                                                             |
| concourse_web                    | Opens the concourse web site                                                                                                                     |

Now the pipeline installation is not automated you so for this you need the fly application see [here](CI)

## Concourse login
For our training the credentials are `phiro` and password `password`, I do not need to tell you to change that when you expose this to the internet do I?

Now, in a separate terminal run this:
```bash
kubectl port-forward svc/concourse-web-service -n concourse-main 32080:8080
```
And in the `/etc/hosts` file set the following line (or check it is there):
```text
127.0.0.1 concourse.info
```
Now open the file with `http://concourse.info`.


 ```bash
fly --target main login --concourse-url http://concourse.info:32080/
source <(fly completion --shell bash)
```

### Concourse create pipeline

Now create the pipeline by feeding the configuration to the system. Note that you need to have run the concourse make tasks first as it needs
credentials from these tasks. 
Also check if you have set the [secrets correctly](Secrets-And-Security)


```bash
cd ci/concourse/pipelines/apps
cat build-microservice-gateway-dev.yaml | fly -t main set-pipeline --pipeline ms-build-gateway --config -
```



# 6. ArgoCD pipeline
As we now have the images, we use the kubernetes configuration to deploy to the cluster. We use Kustomize to diversify between the environments, and we use argocd to 
pick up these changes.

This assumes you have provisioned a [cluster](Kubernetes-Cluster-Provision) and setup the [credentials](Secrets-And-Security)  
Relevant tasks: 

| Make task                   | description                                                                                                      |
|-----------------------------|------------------------------------------------------------------------------------------------------------------|
| argocd_install              | Install the argcd component in its separate namespace                                                            |
| argocd_dashboard            | open the argocd dashboard, note that you need to get the secret as password from k8s [see](Secrets-And-Security) |
| argocd_get_initial_password | Extracts the password from kubernetes to be able to log in                                                       | 
| argocd_provision            | Create the projects                                                                                              |
| argocd_provision_azure      | Same but for azure (there are some processes that work differently there)                                        |

From the argocd dashboard that has been set to a local port by 
```bash
kubectl port-forward svc/argocd-server -n argocd 8082:443
```
The argocd_install task should do that, but if that is not working run it in a separate terminal 
Now open `http://localhost:8082` with the password you got from the `make argocd_get_initial_password` task. Note the username is `admin`
