## Prerequisites to run Lemur

Lemur extracts information from [kubernetes](https://kubernetes.io), and [Istio](https://istio.io).  To get started, the following should be set up in your targeted kubernetes cluster:
1. **Istio**  
    1. Install Istio, Kiali, Jaeger by following the steps [here](https://istio.io/docs/setup/getting-started/#download)
    1. Have Istio injected in the services you want to trace
    1. Lemur tested with minimum version Istio 1.3
1. Save Kiali login details to use when you log into Lemur
1. Lemur and Lemurctl will create dynamic PVs using the cluster's default storage class.
1. Your k8s cluster has internet access to Docker Hub, and you have cluster admin access.
<p align="center">
  <img src="https://github.com/evat-pm/images/blob/master/LemurNewFull.png" width="150" height="150">
</p>

## Getting Started
Looking for the lemurctl instructions for a powerful CLI utility to use along with Lemur? Go [here](https://github.com/turbonomic/lemur/wiki/Lemurctl).
### Operator installation

* Clone the repository
```
$ git clone https://github.com/turbonomic/lemur.git
```
Starting with the lemur-operator [here](https://github.com/turbonomic/lemur/tree/master/deploy/lemur-operator), create the following resources on your k8s/OCP cluster:
* Create a namespace "lemur" and scope to that namespace/project
```
$ kubectl create namespace lemur
```
When creating the rest of the resources, remember to add the -n lemur option. (If running in OpenShift, you can switch to the project using `oc project lemur`
* Setup Service Account
```
$ kubectl create -f deploy/service_account.yaml -n lemur
```
* Setup RBAC
```
$ kubectl create -f deploy/cluster_role_binding.yaml -n lemur
```
* Setup the CRD
```
$ kubectl create -f deploy/crds/charts_v1alpha1_lemur_crd.yaml -n lemur
```
* Deploy the operator
```
$ kubectl create -f deploy/operator.yaml -n lemur
```
### Lemur Install
* Edit the custom resource file [deploy/crds/charts_v1alpha1_lemur_cr.yaml](https://github.com/turbonomic/lemur/blob/master/deploy/crds/charts_v1alpha1_lemur_cr.yaml) with the following values:
    * `grafana` administrator password. The default password is set to `admin`. The username is `admin`.
```
  grafana:
    # Specify the password for grafana here
    adminPassword: admin
```
* Create the custom resource that will import the container images required for Lemur
```
$ kubectl create -f deploy/crds/charts_v1alpha1_lemur_cr.yaml -n lemur
```
* When all the pods are running, get the service IP endpoint for Lemur UI. It may take a while for all the pods to become ready depending on the how fast the image can be pulled, and the PV can be provisioned:
```
$ kubectl get svc -n lemur | grep t8c-istio-ingressgateway
```

### Lemur First Launch
* Copy the IP address into a browser window, using HTTPS
* You will be asked to set a password for the "administrator" user
* Apply a license key.
    * For a temporary key, apply the key [Turbonomic-Engineering-Lemur-3M-100.xml](https://github.com/turbonomic/lemur/blob/master/Turbonomic-Engineering-Lemur-3M-100.xml)
    * Want a permanent key?  Join our [Slack channel](https://docs.google.com/forms/d/e/1FAIpQLSew_o8fUGrWCOMCA8GSQpBrXpTi7VP5IAoBOGWyNvk8XeMpdA/viewform) and use our Slackbot to get one.
* Note, when you navigate Lemur, you will be required to enter the Kiali admin credentials, and only needed for the first time.

Now you are ready to enable data collection that will provide the context you need.

### Enable kubernetes metrics
Lemur collects metrics using the kubeturbo pod that can be enabled by modifying the operator custom resource yaml.
* Edit the custom resource file [deploy/crds/charts_v1alpha1_lemur_cr.yaml](https://github.com/turbonomic/lemur/blob/master/deploy/crds/charts_v1alpha1_lemur_cr.yaml) for kubeturbo to enable true and supply the lemur administrator password you created.
```
kubeturbo:
   enabled: true
...
   restAPIConfig:
     opsManagerPassword: {your_lemur_password}
     opsManagerUserName: administrator
```
* Apply the update
```
$ kubectl apply -f deploy/crds/charts_v1alpha1_lemur_cr.yaml -n lemur
```
* Go back to the Lemur UI to see the supply chain for your cluster appear.

You are ready to leap!  Next review [Use Cases](https://github.com/turbonomic/lemur/wiki/Lemur-Use-Cases) to see a demo on how to use Lemur! Then set up the [lemurctl](https://github.com/turbonomic/lemur/wiki/Lemurctl) utility. 