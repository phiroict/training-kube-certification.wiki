# Architectural decisions

This is not a production ready system but more a learning exercise. For this reason we have made some 
decisions that would not be made for a full stack production system. We have listed it here to at least raise awareness that we 
made some shortcuts and simplifications to get this to work in well enough way. 
Some decisions were made for curiosity reasons (for instance Rust as a language).

- The project is a mono repo to keep all components together for clarity. Note that this would better served as a poly repo splitting at least infra and application code.
- CI is concourse as this is a versatile tool for building but it can be replaced by any drop in solution.
- ArgoCD is used to showcase the GitOps approach on kubernetes, but it could easily be done by any other CI/CD solution.
- The target cluster is all in one, IRL you would have an infra cluster running CI/CD and provisioning other clusters from there.
- There are minimal differences between the cloud cluster and minikube. The ingresses in minikube do not resolve to public addresses, the cloud ones do.
- There is no ambition to make this stack 100% automated, there are manual steps we try to automate as we go along but timeboxed out if this takes too long or is too fragile.
- The language of the micro services is Rust, this is done for teacher's interest. There would be other language that would probably speed up development time. Rust is chosen because, 
even though it takes longer to write, it is perceived as having fewer issues once it is running as the compiler and language is so strict for development. And also, it is all the rage with the cool kids! 
- For the AWS kubernetes deployment we use a patch to fix a bug in the cdktf generation. 
- We initially use `make` to document and order the commands to create the stack, and there will be CI/CD pipelines that will eventually replace all of that.
  We keep the make file tasks for documentation. 