

# Kubernetes Cluster Prompt
This prompt will show your directory and current kubernetes context in green.  Unless the word "-PROD" is in the name of the cluster, in which case it will show in red.
```
PS1='$(if [[ $(kubectl config current-context) =~ "-PROD" ]]; then  echo "\e[0;31m[\W:$(kubectl config current-context)]\e[m\$ "; else echo "\e[0;32m[\W:$(kubectl config current-context)]\e[m\$ "; fi)'

```
