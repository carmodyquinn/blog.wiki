AKS Flux Extension is bootstrapped a little differently than regular flux.  The following are handy commands and links for installing and debugging the AKS flux extension:

[Flux Configuration Tutorial](https://learn.microsoft.com/en-us/azure/azure-arc/kubernetes/tutorial-use-gitops-flux2?tabs=azure-cli#apply-a-flux-configuration)

# Install
```
RESOURCE_GROUP=myresourcegroup
AKS_CLUSTER=myakscluster
FLUX_CONFIG=flux
FLUX_NS=cluster-config

az k8s-configuration flux create -g $RESOURCE_GROUP  \
-c $AKS_CLUSTER  \
-n $FLUX_CONFIG \
--namespace $FLUX_NS \
-t managedClusters \
--scope cluster \
-u https://github.com/carmodyquinnms/gitops-flux2-kustomize-helm-mt.git \
--branch main  \
--kustomization name=infra path=./infrastructure prune=true \
--kustomization name=apps path=./apps/staging prune=true dependsOn=\["infra"\]
```
# Delete
```
az k8s-extension delete -g ${RESOURCE_GROUP} -c ${AKS_CLUSTER} -n ${FLUX_CONFIG} -t managedClusters --yes 
```

# Debugging
```
kubectl get pods -n  $FLUX_NS
kubectl get crds | grep "flux\|$FLUX_NS"
az k8s-configuration flux show -g $RESOURCE_GROUP  -c $AKS_CLUSTER  -n $FLUX_CONFIG  -t managedClusters
kubectl get fluxconfigs -A
kubectl get helmreleases -A
kubectl get kustomizations -A
kubectl get deploy -n nginx
kubectl get deploy -n podinfo
kubectl get all -n redis
```


