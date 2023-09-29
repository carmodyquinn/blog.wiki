The following pages contain KQL Queries that can be used for diagnostic or monitoring purposes.  Please note that the query results depend upon the scope defined as well as the time period that is chosen.

[[_TOC_]]

# How to use the kql queries
The kql queries should be used from a log analytics space.  The easiest way to reach that is to select the AKS cluster of choice, then select the "logs" blade from the left hand menu and run a query.  Here is an example:
![image](https://github.com/carmodyquinn/blog/assets/6554803/c21ae28b-cbb5-4156-834d-1b4675e3325b)


## How to expand the scope to multiple clusters
If you want to run the kql query across multiple clusters, then you must expand the scope and select multiple clusters using the scope window.  Make sure to select "Resource types"="Kubernetes services", then select the checkmark next to the desired clusters and click apply.  Your query will now run against those selected clusters as in this example:
![image](https://github.com/carmodyquinn/blog/assets/6554803/b119b80f-5e18-4d64-b490-bdde4d8f99ef)

# AKS Cluster Inventory
## Number of Clusters
```
KubeNodeInventory
| distinct ClusterName 
| summarize Production=countif(ClusterName has "PROD"), Nonprod=countif(ClusterName !has "PROD"), Total=count()
```

## Number of Nodes
```
KubeNodeInventory 
| distinct ClusterName, Computer
| summarize Production=countif(ClusterName has "PROD"), Nonprod=countif(ClusterName !has "PROD"), Total=count()
```

## Number of Nodes Per Cluster
```
KubeNodeInventory 
| distinct ClusterName, Computer
| summarize Total=count() by ClusterName
```

## Number of Customer Namespaces
```
KubePodInventory 
| distinct ClusterName, Computer, Namespace
| where Namespace !in ("default", "gatekeeper", "ingress-nginx", "kube-system", "kube-public") 
| summarize Production=countif(ClusterName has "PROD"), Nonprod=countif(ClusterName !has "PROD"), Total=count()
```

## Number of Cores
```
KubeNodeInventory 
| extend ClusterName, Computer
| distinct ClusterName, Computer
| join (
   Perf
   | where ObjectName == "K8SNode"
   | where CounterName == "cpuCapacityNanoCores" 
   ) on Computer
| project ClusterName, Computer, Cores=CounterValue/1000000000
| distinct ClusterName, Computer, Cores 
| summarize Production=sumif(Cores, ClusterName has "PROD"), Nonprod=sumif(Cores, ClusterName !has "PROD"), Total=sum(Cores)
```

## GB of Memory
```
KubeNodeInventory 
| extend ClusterName, Computer
| distinct ClusterName, Computer
| join (
   Perf
   | where ObjectName == "K8SNode"
   | where CounterName == "memoryCapacityBytes" 
   ) on Computer
| project ClusterName, Computer, GB=CounterValue/(1024*1024*1024)
| distinct ClusterName, Computer, GB
| summarize Production=sumif(GB, ClusterName has "PROD"), Nonprod=sumif(GB, ClusterName !has "PROD"), Total=sum(GB)
```
## Number of Running Pods
```
KubePodInventory
| where TimeGenerated < ago(10m)
| distinct ClusterName, Namespace, ControllerName, Name, PodStatus
| where PodStatus == "Running"
| summarize count() 
```
## Kubernetes Versions and Node Image Versions
```
KubeNodeInventory
| distinct ClusterName, KubeletVersion, Computer, Labels
| extend nodeinfo=parse_json(Labels) 
| extend NodeImage=nodeinfo[0]["kubernetes.azure.com/node-image-version"]
| project ClusterName, KubeletVersion, Computer, NodeImage
```

# Utilization

## Average and Max GB per Namespace
```
Perf
| where ObjectName == 'K8SContainer' and CounterName == 'memoryWorkingSetBytes' 
| extend PodUid = tostring(split(InstanceName, '/', 9)[0]), Container = tostring(split(InstanceName, '/', 10)[0])
| join kind=leftouter (KubePodInventory | summarize arg_max(TimeGenerated, *) by PodUid) on PodUid
| summarize avgGi = avg(CounterValue)*9.3132257461548E-10, maxGi = max(CounterValue)*9.3132257461548E-10 by ClusterName, Namespace
```

## Average and Max Cores per Namespace
```
Perf
| where ObjectName == 'K8SContainer' and CounterName == 'cpuUsageNanoCores' 
| extend PodUid = tostring(split(InstanceName, '/', 9)[0]), Container = tostring(split(InstanceName, '/', 10)[0])
| join kind=leftouter (KubePodInventory | summarize arg_max(TimeGenerated, *) by PodUid) on PodUid
| summarize avgCores = avg(CounterValue)/1000000000, maxCores = max(CounterValue)/1000000000 by ClusterName, Namespace
```

## Memory Usage Graph Per Pod
Please note this should not be run over a long period, not more than 24 hrs worth of data as it requires a load to generate the graph. 
Make sure to provide a namespace.

```
let namespace="<put namespace here>";
let counterName = "memoryRssBytes";
KubePodInventory
| where Namespace == namespace 
| extend JustContainerName=tostring(split(ContainerName, '/')[1])
| extend InstanceName=strcat(ClusterId, '/', PodUid, '/', JustContainerName) 
| distinct Name, PodUid, InstanceName
| join kind=leftouter (
    Perf
    | where CounterName == counterName
    ) on InstanceName
| project CounterValue, TimeGenerated, Name, InstanceName
| summarize AvgUsedRssMemoryMi = avg(CounterValue)*9.537E-7 by bin(TimeGenerated, 15m), Name, InstanceName
| render timechart
```

## MilliCore Usage Graph Per Pod
Please note this should not be run over a long period, not more than 24 hrs worth of data as it requires a load to generate the graph. 
Make sure to provide a namespace.
```
let namespace="<put namespace here>";
let counterName = "cpuUsageNanoCores";
KubePodInventory
| where Namespace == namespace 
| extend JustContainerName=tostring(split(ContainerName, '/')[1])
| extend InstanceName=strcat(ClusterId, '/', PodUid, '/', JustContainerName) 
| distinct Name, PodUid, InstanceName
| join kind=leftouter (
    Perf
    | where CounterName == counterName
    ) on InstanceName
| project CounterValue, TimeGenerated, Name, InstanceName
| summarize cpuUsageMilliCores= avg((CounterValue)/1000000) by bin(TimeGenerated, 5m), Name, InstanceName
| render timechart
```

## Ingress Throughput Graph
```
KubePodInventory
| distinct ClusterName, Namespace, ContainerID
| where Namespace has "ingress-nginx"
| join (ContainerLog) on ContainerID
| where LogEntry has "POST" or LogEntry has "GET"
| project TimeGenerated
| summarize count() by bin(TimeGenerated, 15m)
| render timechart 

```
## Ingress Throughput Graph Across Multiple Clusters
```
KubePodInventory
| distinct ClusterName, Namespace, ContainerID
| where Namespace == "ingress-nginx"
| join (ContainerLog) on ContainerID
| where LogEntry has "POST" or LogEntry has "GET"
| project TimeGenerated, ClusterName
| summarize count() by bin(TimeGenerated, 15m), ClusterName
| render timechart 
```
## Ingress Traffic Distributed to Each Pod
Replace the ingressLogSearchString value with the search string for the url as it is showing up in the ingress controller logs.  It is a good idea to test first by looking at the ingress controller logs to make sure you form the search string to get only the results you want.
```
let ingressLogSearchString="my-log-search-string";
KubePodInventory
| distinct ClusterName, Namespace, ContainerID
| where Namespace has "ingress-nginx"
| join (ContainerLog) on ContainerID
| where (LogEntry has "POST" or LogEntry has "GET") and LogEntry contains ingressLogSearchString
| extend ipaddr=extract ("\\[\\] ([0-9]+\\.[0-9]+\\.[0-9]+\\.[0-9]+)", 1, LogEntry)
| project TimeGenerated, ipaddr, LogEntry
| summarize count() by bin(TimeGenerated, 5m), ipaddr
| render timechart
```
## Graph of log hits over time
```
ContainerLog 
| where LogEntry has "failed:"
| summarize count(Name) by bin(TimeOfCommand, 15m), ContainerID
| render timechart
```

## Memory Limits vs Usage Per Pod
```
let podCounters = Perf 
    | where ObjectName == 'K8SContainer' and  (CounterName == 'memoryWorkingSetBytes' or CounterName == 'memoryLimitBytes' or CounterName == 'memoryRequestBytes') 
    | summarize d = make_bag(pack(CounterName, CounterValue)) by InstanceName
    | evaluate bag_unpack(d);
let podResourcesAndLimits = podCounters
    | extend InstanceNameParts = split(InstanceName, "/")
    | extend PodUI = tostring(InstanceNameParts[(array_length(InstanceNameParts)-2)]) 
    | extend PodName = tostring(InstanceNameParts[(array_length(InstanceNameParts)-1)])
    | project PodUI, PodName, memoryWorkingSetBytes, memoryLimitBytes, memoryRequestBytes;
    KubePodInventory
    | distinct ClusterName, Computer, Namespace, ContainerName, Name
    | extend InstanceNameParts = split(ContainerName, "/") 
    | extend PodUI = tostring(InstanceNameParts[(array_length(InstanceNameParts)-2)])
    | extend PodName = tostring(InstanceNameParts[(array_length(InstanceNameParts)-1)])
    | extend Name
    | project ClusterName, Computer, Namespace, PodUI, PodName, Name
    | join kind= leftouter (podResourcesAndLimits) on PodUI, PodName
    | extend memReqMi = memoryRequestBytes*9.537E-7
    | extend memLimMi = memoryLimitBytes*9.537E-7
    | extend memUseMi = memoryWorkingSetBytes*9.537E-7
    | extend Name
    | project ClusterName, Namespace, PodName, Name, memUseMi, memReqMi, memLimMi
    | summarize avgMi = avg(memUseMi), maxMi = max(memUseMi) by ClusterName, Namespace, Name, Container=PodName, memReqMi, memLimMi 
```
## Max Memory Per Pod
```
let namespace="<put namespace here>";
let counterName = "memoryRssBytes";
KubePodInventory
| where Namespace == namespace
| extend JustContainerName=tostring(split(ContainerName, '/')[1])
| extend InstanceName=strcat(ClusterId, '/', PodUid, '/', JustContainerName) 
| distinct Name, PodUid, InstanceName, ControllerName, Namespace
| join kind=leftouter (
    Perf
    | where CounterName == counterName and CounterValue != "" and TimeGenerated != ""
    ) on InstanceName
| project CounterValue, TimeGenerated, Name, ControllerName, Namespace
| summarize MaxUsedRssMemoryMi = max(CounterValue)*9.537E-7 by bin(TimeGenerated, 24hr), Namespace, ControllerName, Name
```
## Max CPU Per Pod
```
let namespace="<put namespace here>";
let counterName = "cpuUsageNanoCores";
KubePodInventory
| where Namespace == namespace
| extend JustContainerName=tostring(split(ContainerName, '/')[1])
| extend InstanceName=strcat(ClusterId, '/', PodUid, '/', JustContainerName) 
| distinct Name, PodUid, InstanceName, ControllerName, Namespace
| join kind=leftouter (
    Perf
    | where CounterName == counterName and CounterValue != "" and TimeGenerated != ""
    ) on InstanceName
| project CounterValue, TimeGenerated, Name, ControllerName, Namespace
| summarize MaxCPUUsageMilliCores = max(CounterValue/1000000) by bin(TimeGenerated, 24hr), Namespace, ControllerName, Name
```
## Max CPU and Memory for All Pods in Cluster
This captures all non core, kubernetes pods max Memory and CPU
```
let clusterName=<put in clustername here>
let cpuCounters = Perf
| where ObjectName == 'K8SContainer' and  CounterName == 'cpuUsageNanoCores'
| summarize cpuUsageNanoCores=max(CounterValue) by InstanceName;
let memCounters = Perf
| where ObjectName == 'K8SContainer' and  CounterName == 'memoryRssBytes'
| summarize memoryRssBytes=max(CounterValue) by InstanceName;
KubePodInventory
| where Namespace !in ('default', 'gatekeeper-system', 'ingress-nginx', 'kube-node-lease', 'kube-public', 'kube-system') 
| extend JustContainerName=tostring(split(ContainerName, '/')[1])
| extend InstanceName=strcat(ClusterId, '/', PodUid, '/', JustContainerName) 
| distinct Namespace, ControllerName, Name, PodUid, InstanceName
| join kind=leftouter (cpuCounters) on InstanceName
| join kind=leftouter (memCounters) on InstanceName
| extend CPUNanoCores=isnotnull(cpuUsageNanoCores)
| extend MemUSageRSSBytes=isnotnull(memoryRssBytes)
| summarize ClusterName=clusterName, MaxUsedRssMemoryMi = max(memoryRssBytes)*9.537E-7, MaxCPUUsageMilliCores=max((cpuUsageNanoCores)/1000000) by  Namespace, ControllerName, Pod=Name

```

# General Diagnostic

## Pod Restarts
```
KubePodInventory |where TimeGenerated > ago(1h) and PodRestartCount > 0
| sort by PodRestartCount desc
```
## OOM Killed History
Find pods that have been OOM killed
```
KubePodInventory 
| where PodStatus != "running"
| extend ContainerLastStatusJSON = parse_json(ContainerLastStatus)
| extend FinishedAt = todatetime(ContainerLastStatusJSON.finishedAt)
| where ContainerLastStatusJSON.reason == "OOMKilled"
| distinct PodUid, ControllerName, ContainerLastStatus, FinishedAt
| order by FinishedAt asc
```
## Kube Events
```
KubeEvents
| where TimeGenerated > ago(1h) 
```
## Auto Scaler Logs
```
AzureDiagnostics
| where Category == "cluster-autoscaler" and ((AdditionalFields contains "scale-up: setting group" or AdditionalFields contains "removing empty node") or (AdditionalFields contains "is unschedulable"))
| extend logEntry=parse_json(AdditionalFields)
| sort by TimeGenerated desc
| project TimeGenerated, logEntry.log
```
## Check for Errors in Ingress Logs Across Clusters
```
ContainerLog | where LogEntry has "error"
|join(
KubePodInventory| where Namespace contains "ingress-nginx"
| distinct Computer, ContainerID, ContainerName, ClusterName
)//KubePodInventory Contains namespace information
on Computer, ContainerID
| extend InstanceNameParts = split(ContainerName, "/") 
| extend PodUI = tostring(InstanceNameParts[(array_length(InstanceNameParts)-2)])
| extend PodName = tostring(InstanceNameParts[(array_length(InstanceNameParts)-1)])
| project TimeGenerated, ClusterName, Container = PodName, LogEntry
```

## Search for String in ContainerLogs
```
let searchString="Connection prematurely";
let namespace="<put namespace here>";
KubePodInventory
| where Namespace == namespace 
| extend JustContainerName=tostring(split(ContainerName, '/')[1])
| extend InstanceName=strcat(ClusterId, '/', PodUid, '/', JustContainerName) 
| distinct Namespace, Name, ControllerName, PodUid, ContainerID, InstanceName
| join (
    ContainerLog 
    | where LogEntry has searchString
    | distinct TimeGenerated, ContainerID, LogEntry
    ) on ContainerID
| project TimeGenerated, Namespace, Name, LogEntry
```

## Graph Search String in ContainerLogs by time
```
let searchString="Connection prematurely";
let namespace="<put namespace here>";
KubePodInventory
//| where Namespace == namespace
| extend JustContainerName=tostring(split(ContainerName, '/')[1])
| extend InstanceName=strcat(ClusterId, '/', PodUid, '/', JustContainerName) 
| distinct Namespace, Name, ControllerName, PodUid, ContainerID, InstanceName
| join (
    ContainerLog 
    | where LogEntry has searchString
    | distinct TimeGenerated, ContainerID, LogEntry
    ) on ContainerID
| project TimeGenerated, Namespace, Name, LogEntry
| summarize count() by bin(TimeGenerated, 1m), Namespace, Name, LogEntry
| render timechart
```

## Check output from Job Logs
```
let namespace="<put namespace here>";
let controller="<put controller name here>";
KubePodInventory
| where Namespace == namespace and ControllerKind == controller
| distinct ClusterName, Namespace, Name, ContainerID
| join (ContainerLog) on ContainerID
| extend log=extract("\"msg\":(.*)}", 1, LogEntry)
| project TimeGenerated, Name, log
| sort by TimeGenerated desc
```

