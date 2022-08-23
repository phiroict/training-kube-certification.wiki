# Provision of Kubernetes

## OnPrem
## Roll your own on a set of VMs 
This is a bit out of scope for the training. However, there is another project setting this all up. It will overlap a bit as it also
creates an argocd instance. Checkout [here](https://github.com/phiroict/PoC_py_complete)   
## Minikube 
If you are less interested in the inner workings of kubernetes, you can use minikube, a cluster you can run locally on a machine with at least 36 GiB RAM.
In the make file there are four ways to create these minikube stacks.
If you do not that much memory you can change the settings, by for instance using fewer nodes and memory. Note that tools like istio need a lot of resources so if you
notice that pods are failing with OOMErrors you need to increase memory per node. It is better to have fewer nodes than memory.
On linux, the kvm2 minikube is recommended.

```makefile
## Minikube start commands with several drivers
minikube_podman:
	minikube config set rootless true
	minikube start --driver podman --container-runtime containerd  --nodes 4 --cpus 2 --memory 8000M
	minikube addons enable ingress
minikube_docker:	
	minikube start --driver docker  --nodes 4 --cpus 2 --memory 8000M
	minikube addons enable ingress
minikube_virtualbox:
	minikube start --driver virtualbox --nodes 4 --cpus 2 --memory 8000M
	minikube addons enable ingress
minikube_kvm2:
	minikube start --driver kvm2 --nodes 4 --cpus 2 --memory 8000M
	minikube addons enable ingress
```
These create the stack on several virtualization platforms. If you are an experience user with one of these, use these. There are more platforms available by the way, these
were the three I tested it on.
More info [here](https://minikube.sigs.k8s.io/docs/drivers/)  
More info about [minikube](https://minikube.sigs.k8s.io/docs/)

## The cloud

### AKS-Azure
Need:
- azure cli (az)
- azure admin account for at least one subscription

Stack will be created with
- az_login
- az_cdk_init
- az_cdk_get
- az_cdk_deploy
- az_cdk_get_credentials
- az_cdk_destroy

Full provision with make task:
- az_provision

For this the infra is changed a bit to use ingresses and the services will be changed to type of load balancer.
```
TODO 20220817: 
v concourse worker issue [added more vCPUs]
v concourse web expose [forwarding it]
  v istio dashboards exposure. [Port forwarding] 
```
Initial run:

```bash
az login
# Once at the start if nothing has been set up.
make az_cdk_init
# On each change on the infra
make az_cdk_get 
```
This will provision the infra on the cloud, now create the stack by running:
```bash
make provision_cloud_aks
```
Now there are a few automation steps that need to be made when using the cloud.
- The cluster creates a public IP address we need to use for exposing.
```text
20.232.236.3 gateway.example.com
127.0.0.1 concourse.info
```
TODO is to create a step grabbing the public ip and passing it to the hosts file.
```text
TODO : 20220818
- gateway app exposure through istio gateway (Service repo seems not to resolve) 
- create a step grabbing the public ip and passing it to the hosts file. 
- Fix build fail when the there are no changes in the system. 
- Full automated process. (testing one instance now) 

```


### EKS-AWS

Needs:
- aws-vault
- aws commandline
- aws admin account
- cdktf installed
- eksctl

[This is not working right at the moment, see patch chapter. ]
The stack will be created with the aws_* make tasks:
- aws_init : Initializes the node libraries (run once)
- aws_bootstrap : Installs the s3 bucket for the state. (run once, change the name of the bucket :) )
- aws_get : gets the cdktf libraries
- aws_build : builds the cluster
- aws_destroy : Cleans it up.

[This is using the patched version and will work]
Full provision with make task:
- `provision_cloud_aws`

You need to set the aws as the home target. Otherwise you need to replace home with whatever name you choose.

```bash
aws-vault add home
```

You can inject the session settings in a command with

```bash
aws-vault exec home -- <command> 
```
You can make it an alias for brevity:

```bash
alias a="aws-vault exec home --no-session -- "
```

Note the `--no-session` is needed for certain IAM creation actions as Federated users (the user with temporary credentials) are not allowed to do.

#### Patch
__Workaround__  
At the moment there is an issue with the generated terraform script. So we have a work around in place until the issue can be
fixed.
This is automated in the `make provision_cloud_aws` task. The patch itself is done by the `make aws_wa_patch` command which is just a python script :
__patch__  

Done by the python script: `stack/cloud/aws/patch_cdk.tf.json.py`

File to patch:
`Cdktf.tf.json`
Patch to make in: 
```json
"subnet_ids": ["${module.vpc.private_subnets}"],
```
line 83: Remove the brackets as it is a list not a string.
replace:
By
```json
"subnet_ids": "${module.vpc.private_subnets}",
```


Run the stack from the `training-kube-certification/stack/cloud/aws/cdktf.out/stacks/aws_instance` folder as the synth will overwrite and introduce the error again.

Run in the abovementioned folder:
```bash
terraform init -upgrade
terraform plan -out plan.plan
terraform apply plan.plan
```

There are also some work around tasks in the make file, these run from the `cdk.tf.json` script, the patch task is there as well run after 
the init task. (The table also follows the order in which they need to be called.)

| make task              | desc                                     |
|------------------------|------------------------------------------|
| aws_wa_init            | runs the init / upgrade terraform task   | 
| aws_wa_patch           | Patches the faulty `cdk.tf.json` file    | 
| aws_wa_plan            | plans the terraform script               | 
| aws_wa_apply           | applies the terraform script             | 
| aws_wa_destroy         | destroy the terraform script             | 
| provision_cloud_aws    | all above tasks, with patch              | 
| deprovision_cloud_aws  | destroy the terraform script, with patch | 


It is not ideal but for now we do it this way until can fix the incorrect type setting.
These are set in the aws_wa (Work Around) tasks I have added temporary.

Now, if you want to use the portal to review the cluster, your user has no access to these, so you need to run
You need to install `eksctl` for this.

```bash
aws-vault exec home --no-session --  eksctl create iamidentitymapping --cluster  training-eks-phiro-test --region=ap-southeast-2 --arn arn:aws:iam::774492638540:role/$(aws-vault exec home --no-session -- aws iam list-roles | jq -r '.Roles[].RoleName' | grep "0-eks*") --group system:masters --username phiro
```
Relogin and you should have access to the portal on aws.

You can now run the kubenetes tasks, note that you need to be logged in onto aws so you need to set the
environment correctly. Alternatively you can run each command with `aws-vault exec home --no-session -- ` prepended. 
