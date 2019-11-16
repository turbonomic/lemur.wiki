## Prerequisites to run Lemur

Lemur extracts information from [kubernetes](https://kubernetes.io), [Prometheus](https://prometheus.io), and [Istio](https://istio.io).  To get started, the following should be set up in your targeted kubernetes cluster:
1. **Istio.**  
    1. Install Istio, Kiali, Jaeger by following the steps [here](https://istio.io/docs/setup/install/kubernetes/)
    1. Have Istio injected in the services you want to trace
    1. Lemur tested with minimum version Istio 1.3
1. Save Kiali login details

