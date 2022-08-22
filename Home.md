# Welcome
This is the main wiki for this tutorial.
It started off as a guide for the kubernetes exams but as I worked along more and more components for a complete stack emerged so we concentrated on that.
Note that his is not by any means meant to be a production grade system, this will install components and are configured as we learn on. 
Do not just copy it to you production system or expect a stern talking to from your security department. 

# This wiki
- [Me talking to you](Home.md)
- [Architectural Decisions](Architectural-Decisions)
- [Setup project](Setup) 

# The project

## High level layout
On the highest level the stack looks like this, we we have a system with 
a CI/CD solution, containers and a container repo, and generic kubernetes yaml configuration scripts we apply to 
whatever k8s cluster 
![Concept](docs/images/Concept.png)

## K8s cluster flow 

## Main flow
Within the cluster the high leven design is like this:
In the whole stack these are the main components. Some details are omitted, we get to them later.

![Main flow](docs/images/High_level_kubernetes_flow.png)

## Application flow

The applications are templated versions of Rust / Rocket instances. That means that we copy a template of a rust application 
that have most of the settings for it being a micro-service. This will alleviate some of the verbose Rust language as most of the settings and
configuration have been taken care of once. 
From the apps folder we have two applications that are the applications that will run on the pods.  
They are created from a template service project `service_template` setting up things like logging and
some configuration of the Rust / Rocket configuration.

The interface contract are captured in the Interface contract library: `application_interfaces` these
are used by both services.  
![Main flow ](docs/images/Rust_component_configuration.png)

# What's in the box? 

## Contents
This project will include / using these technologies
- Two applications in Rust using the Rocket webserver framework with a shared interface definition library and a template project.
- Kustomize: For having one codebase for kubernetes and a set of variations per environment
- Kubernetes: Several ways of using kubernetes in this project
    - Build it yourselves with another [project](https://github.com/phiroict/training_k8s_cluster) with vagrant and packer
    - Minikube
    - Azure AKS 
    - AWS EKS 
    - Google GKS (TODO)
- Using a service mesh `istio` for zero trust inner service encryption.
- Using encryption for ingoing connections (TLS / istio certs? ) TODO
- Tests framework created in jmeter for content and saturation tests.
- CI: Concourse CI
- CD: ArgoCD
- Infrastructure provisioning by
    - bash
    - make
    - CDKTF (Terraform source) - Typescript
    - ansible 

## Make and CI/CD

We initially use make to document and order the commands to create the stack, and there will be CI/CD pipelines that will eventually replace all of that.
We keep the make file tasks for documentation. 


