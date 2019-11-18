## Lemur Use Cases

### Watch the Demo Video
This [short video](https://www.youtube.com/watch?v=HJSiqh09-OA) demonstrates how Lemur integrates open source observability, powered by Grafana, Kiali, and Jaeger, with full-stack context, powered by Turbonomic. Quickly determine, 'is it the **code** or the **node**?'

<p align="center">
  <img src="https://github.com/evat-pm/images/blob/master/LemurNewFull.png" width="150" height="150">
</p>


### The Supply Chain
To leverage [Lemur](https://github.com/turbonomic/lemur/wiki/Lemur-Installation) and [Lemurctl](https://github.com/turbonomic/lemur/wiki/Lemurctl), start with understanding the Supply Chain: the components and relationships.

* Supply Chain: representation of the components that make up your services and kubernetes platform.  Each component has a relationship to another that is represented by position in the chain and a line connecting components.
* Entity: refers to each component in the supply chain, for example a node or a pod.
* Commodity: refers to the metrics collected for each entity, for example Mem (Memory) or CPU

Lemur is based on [Turbonomic](https://www.turbonomic.com/product/) which uses a common data model to represent the data abstracted from any environment managed.  The following diagram and table maps this data model to the components discovered from your kubernetes cluster:
<p align="center">
  <img src="https://github.com/evat-pm/images/blob/master/supply_chain.png" width="350" height="400">
</p>

K8s Component|Lemur Entity|Representation
----------- | ------------ | ------------ 
service|Virtual Application|the service resource
process|Application|the process served by a container
container|Container|a running container
pod|Container Pod|a running pod
node|Virtual Machine|a k8s node
namespace|Virtual Data Center|a namespace

The table below refers to how an entity is represented using [Lemurctl](https://github.com/turbonomic/lemur/wiki/Lemurctl) that is also available running
```
$ ./lemurctl get -h
```

K8s Component|Lemurctl Entity|Representation|Name
----------- | ------------ | ------------ | ------------
service|svc|the service resource|vApp-{namespace}/{service_name}
process|app|the process served by a container|App-{namespace}/{pod_name}/{container_name}
container|c|a running container|{namespace}/{pod_name}/{container_name}
pod|po|a running pod|{namespace}/{pod_name}
node|vm|a k8s node|{node_name} If stitched then {vm_name}
namespace|(coming soon)|a namespace|{namespace_name}
