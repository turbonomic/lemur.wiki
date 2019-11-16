## Prerequisites to run Lemur

Lemur extracts information from [kubernetes](https://kubernetes.io), [Prometheus](https://prometheus.io), and [Istio](https://istio.io).  To get started, the following should be set up in your targeted kubernetes cluster:
1. **Istio.**  Install Istio, Kiali, Jaeger by following the steps [here](https://istio.io/docs/setup/install/kubernetes/)
1. Have Istio injected in the services you want to trace
1. **Prometheus.** Install Prometheus with the k8s