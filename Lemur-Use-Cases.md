## Lemur Use Cases

### Watch the Demo Video
This [short video](https://www.youtube.com/watch?v=HJSiqh09-OA) demonstrates how Lemur integrates open source observability, powered by Grafana, Kiali, and Jaeger, with full-stack context, powered by Turbonomic. Quickly determine, 'is it the **code** or the **node**?'

### The Supply Chain
To leverage Lemur and [Lemurctl](https://github.com/turbonomic/lemur/wiki/Lemurctl), start with the understanding the Supply Chain: the components and relationships.

* Supply Chain: the representation of the components that make up your services and kubernetes platform.  Each component has a relationship to another that is represented by position and a line connecting components.
* Entity: refers to each component in the supply chain, for example a node or a pod.
* Commodity: refers to the metrics collected for each entity, for example Mem (Memory) or CPU

Lemur is based on [Turbonomic](https://www.turbonomic.com/product/) which uses a common data model to represent the data abstracted from any environment managed.  The following diagram and table maps this data model to the components discovered from your kubernetes cluster:

K8s Component|Lemur Entity|Representation|Naming convention(*)
------------ | ------------- | ------------- | -------------
service|VApp|the service resource|vApp-{namespace}/{service_name}
process|App|the process served by a container|App-{namespace}/{pod_name}/{container_name}
container|Container|a running container|{namespace}/{pod_name}/{container_name}
pod|ContainerPod|a running pod|{namespace}/{pod_name}
node|VirtualMachine|a k8s node|{node_name} If stitched then {vm_name}
namespace|VirtualDataCenter|a namespace|{namespace_name}



(*)Naming convention refers to how the name of a specific entity will be returned when using [Lemurctl](https://github.com/turbonomic/lemur/wiki/Lemurctl)