# CI and CD

# CI - Concourse 

We use a tool concourse that runs in its own namespace.
It is created separately by the following make tasks

| make task        | description                                                                                                                                                                      |
|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| concourse_init   | Run once to download concourse and create the `concourse-main` namespace                                                                                                                     | 
| concourse_keygen | Generate the keys we use for setting up the stack, you need to run this before any `concourse_create` as the secrets are deleted from the system after applying it to kubernetes | 
| concourse_create | Create the stack, assumes `concource_init` and `concourse_keygen` have run                                                                                                       |
| concourse_delete | Clean up the stack except the `concourse-main` namespace                                                                                                                                     |
| concourse_all | Runs concourse_init, keygen and create in one go for convenience |


# CD - ArgoCD

For Continues deployment we use argocd that is installed in its own namespace. It will make sure the infrastructure is running
and the applications are in a specific state. Note that it will use kustomize to generate the resources and as such has
no knowledge of the infra and application layout. 
