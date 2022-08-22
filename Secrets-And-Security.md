# Secrets and Authentication 


## Concourse 

### Set_passwords
Create a docker.creds file in the `ci/concourse/secrets` folder (It will not be stored in git) in format
```bash
USERNAME=<youdockerusername>
PASSWORD=<yourdockerpassword>
```

Then

```bash
k create ns concourse-main
source ci/concourse/secrets/docker.creds
k create secret generic registry-username -n concourse-main --from-literal=registry-username=$USERNAME
k create secret generic registry-password -n concourse-main --from-literal=registry-password=$PASSWORD
```

Create a git.creds file in the `ci/concourse/secrets` folder (It will not be stored in git) in format
```bash
GUSERNAME=<youdockerusername>
GPASSWORD=<yourdockerpassword>
```

Then

```bash
k create ns concourse-main
source ci/concourse/secrets/git.creds
k create secret generic git-username -n concourse-main --from-literal=git-username=$GUSERNAME
k create secret generic git-password -n concourse-main --from-literal=git-password=$GPASSWORD
```
