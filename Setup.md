# Setup your development environment

## Stack

You need to install these applications to run this stack.

- A Linux system (this has been developed on an Arch linux machine, should work fine on other distros as well)
    - MacOS -> This is now the ARM platform so many container images need to be build for this platform, this is out of scope for this training. Good luck.
    - MacOS and Windows use VM when running docker containers so this solution may not work without faffing network settings, again, outside scope and again, Good luck.
    - For archlinux there is an ansible configuration playbook at `infra/ansible/dev-machine/playbook.yaml`, ran from the `make init_ansible` task.
- git
- kubectl
- kubernetes cluster
- kustomize
- make (or CMake)
- istio (It will be overwritten during some make tasks, this is just for bootstrapping)
- rustup / rustc
- kvm2 / qemu (There are other virtualisation platforms you can use, check the `Minikube` section of the make file as how to create them - I have been using the kvm2 stack as it is opensource)
- jmeter
- ansible
- bash
- make
- ansible

Optional but useful:
- minikube
- wireshark
- k9s (Commandline k8s maintenance)
- azure-cli
- aws-cli
- aws-vault
- gcloud

## What are we building? 

![Interaction](docs/images/Components-interaction.png)

Don't panic if this does not mean much to you know. We get back to it. 
- <font color=yellow>Yellow</font> are the applications we use to provision the kubernetes stack and our machines
- <font color=purple>Purple</font> are the kubernetes stacks, light for onprem and dark for the cloud
- <font color=lime>Green</font> is the CD solution running the deployment of the infra and the apps on the kubernetes stack
- <font color=lightblue>Blue</font> is the CI solution creating the container images kubernetes will use in the deployment
- <font color=grey>Grey</font> are the external tools, github and docker.io image repository.

# Implementation setup

## TL;DR; express setup
Run the following make steps:

### Initial
#### Details dev machine provisioning
There is make tasks to install these tools on an arch linux type machine. `make init_archlinux`. For those wanted to automate that in a more abstract way there is an ansible playbook:
`make init_ansible` you need ansible to be installed. The make task will attempt that first.
[Ansible](https://www.ansible.com/) is a configuration tool that makes running scripts over many machines in an abstracted way possible. 

#### Install
Run the make tasks, or the commands therein:
#### Configuration to start
Change in the `Makefile` the `PHIRO_AKS_PUB_KEY=$(shell cat /home/phiro/.ssh/id_rsa.pub)` to the path of you own public key
Also the containers that are build, you should replace the `phiroict` part with your own username of the docker io repo. 

#### Run
The make tasks are listed below , run like: `make <task>`  

- `init_archlinux` (Or equivalent for your OS)
- `concourse_init`
- Manual: Set the secrets in `ci/concourse/secrets` [see](https://github.com/phiroict/training-kube-certification/wiki/Secrets-And-Security#concourse)
    - git.creds
    - docker.creds
    
  - Note that the ansible playbook will have created the folder and the placeholder files, the `concourse_init` does this as well.
  - The secrets are in a folder that are exclused from git by the `.gitignore` file. Every file / folder starting with "secrets" will be ignored. See the line in the `.gitignore` file:
```gitignore
secret*
```

- `provision_minikube` - This will build the stack, minikube, CI/CD and applications in all.  

We are also implementing cloud deployments (Azure AKS, AWS EKS, and Google GKS) initially we will set up
azure AKS as we need to sort ingress and access. This would be slightly different for the cloud providers as these can
use load balancers to export traffic. There are several ways of access the cloud applications -> By port forwarding, (not for production) or istio gateways.
To use these run, in stead of the `provision_minikube`, the `az_provision` for azure and `provision_cloud_aws` for AWS. Initially we would recommend to start with minikube except 
when not having the memory requirements locally. In that case create it in the cloud. 

## Setup password files
See concourse wiki about [passwords](https://github.com/phiroict/training-kube-certification/wiki/Secrets-And-Security#concourse) setup. 

## Setup
Flow of the setup is:
- [if using archlinux] run `make init_archlinux` [install make first or run the commandline from the makefile directly]
- [other oses] install the stack above
- Then run the `make provision_minikube` 
