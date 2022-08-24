# Kubernetes and Kustomize 

We are using [kubectl](https://kubernetes.io/docs/reference/kubectl/cheatsheet/) and [kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/) to apply the kubernetes configuration. 

Configuration is at the `stack/kustomize` folder. It runs a generic configuration aimed at the development version of the application
where the files in the `overlays` folder define customizations for each new environment. 

You need to have the namespaces created `make init_namespaces` then the `deploy_*` tasks create the environments. 
Each environment is a separate namespace. 


## Make tasks 

| Make task                        | description                                                                                                                                      |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| init_namespaces                  | Creates the namespaces we use, as we add other components on the namespace we do not want to delete / create it with the rest of the infra stack |
| deploy_dev                       | Deploy the infra & applications on the dev environment, uses kustomize.                                                                          |
| deploy_test                      | Deploy the infra & applications on the test environment, uses kustomize.                                                                         |
| deploy_uat                       | Deploy the infra & applications on the uat environment, uses kustomize.                                                                          |
| deploy_prod                      | Deploy the infra & applications on the prod environment, uses kustomize.                                                                         |
| undeploy_dev                     | Remove infra for dev (save namespace)                                                                                                            |
| undeploy_test                    | Remove infra for test (save namespace)                                                                                                           |
| undeploy_uat                     | Remove infra for uat (save namespace)                                                                                                            |
| undeploy_prod                    | Remove infra for prod (save namespace)                                                                                                           |


# Alternative deploy - Argo CD deploy 

Even though you can deploy from the make tasks, when argocd is installed and configured this will be done by argocd and the 
make tasks are no longer needed. It just shows the bootstrap or an alternative when argocd is not used. 

