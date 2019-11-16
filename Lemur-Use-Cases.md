## Lemur Use Cases

### Watch the Demo Video
This [short video](https://www.youtube.com/watch?v=HJSiqh09-OA) demonstrates how Lemur integrates open source observability, powered by Grafana, Kiali, and Jaeger, with full-stack context, powered by Turbonomic. Quickly determine, 'is it the **code** or the **node**?'

### The Supply Chain
To leverage Lemur and [Lemurctl](https://github.com/turbonomic/lemur/wiki/Lemurctl), start with the understanding the Supply Chain: the components and relationships.

* Supply Chain: the representation of the components that make up your services and kubernetes platform.  Each component has a relationship to another that is represented by position and a line connecting components.
* Entity: refers to each component in the supply chain, for example a node or a pod.
* Commodity: refers to the metrics collected for each entity, for example Mem (Memory) or CPU

Lemur is based on [Turbonomic](https://www.turbonomic.com/product/) which uses a common data model to represent the data abstracted from any environment managed.  The following diagram and table maps this data model to the components discovered from your kubernetes cluster:
<p align="center">
  <img src="https://github.com/evat-pm/images/blob/master/supply_chain.png" width="350" height="400">
</p>

K8s Component|Lemur Entity|Representation|Naming convention(*)
----------- | ------------ | ------------ | ------------
service|Virtual Application|the service resource|vApp-{namespace}/{service_name}
process|Application|the process served by a container|App-{namespace}/{pod_name}/{container_name}
container|Container|a running container|{namespace}/{pod_name}/{container_name}
pod|Container Pod|a running pod|{namespace}/{pod_name}
node|Virtual Machine|a k8s node|{node_name} If stitched then {vm_name}
namespace|Virtual Data Center|a namespace|{namespace_name}

This table refers to how an entity is represented using [Lemurctl](https://github.com/turbonomic/lemur/wiki/Lemurctl)

K8s Component|Lemurctl Entity|Representation|Name
----------- | ------------ | ------------ | ------------
service|vapp|the service resource|vApp-{namespace}/{service_name}
process|app|the process served by a container|App-{namespace}/{pod_name}/{container_name}
container|cnt|a running container|{namespace}/{pod_name}/{container_name}
pod|pod|a running pod|{namespace}/{pod_name}
node|vm|a k8s node|{node_name} If stitched then {vm_name}
namespace|vdc|a namespace|{namespace_name}
