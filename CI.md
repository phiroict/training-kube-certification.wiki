# CI and CD

# CI - Concourse 



We use a tool concourse that runs in its own namespace. For more info check the [documentation](https://concourse-ci.org/docs.html)
You would need to install the `fly` commandline [app](https://concourse-ci.org/concourse-cli.html) to work with the stack. 
It is created separately by the following make tasks

| make task        | description                                                                                                                                                                      |
|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| concourse_init   | Run once to download concourse and create the `concourse-main` namespace                                                                                                                     | 
| concourse_keygen | Generate the keys we use for setting up the stack, you need to run this before any `concourse_create` as the secrets are deleted from the system after applying it to kubernetes | 
| concourse_create | Create the stack, assumes `concource_init` and `concourse_keygen` have run                                                                                                       |
| concourse_delete | Clean up the stack except the `concourse-main` namespace                                                                                                                                     |
| concourse_all | Runs concourse_init, keygen and create in one go for convenience |


## concourse login


```bash
fly --target main login --concourse-url http://concourse.info:32080/
source <(fly completion --shell bash)
```

## concourse create pipeline
```bash
cd ci/concourse/pipelines/apps
cat build-microservice-gateway-dev.yaml | fly -t main set-pipeline --pipeline ms-build-gateway --config -
```


# CD - ArgoCD

For Continues deployment we use argocd that is installed in its own namespace. It will make sure the infrastructure is running
and the applications are in a specific state. Note that it will use kustomize to generate the resources and as such has
no knowledge of the infra and application layout. 
More information on the [site](https://argo-cd.readthedocs.io/en/stable/)


## Get the password for argocd

From the kubernetes installation the password is generated and then set as secret. Get the secret from the kubernetes cluster like:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```
