# # Deploy Nginx on Kubernetes

Following is an example of deploying the Nginx Ingress controller on Kubernetes using C++:

# ## Choose Nginx

In the below sample program, we will be using Nginx as the Ingress controller.

# ## Deploy Nginx

```
apiVersion: apps/v1
kind: Deployment
metadata:
name: nginx-ingress-controller
spec:
replicas: 1
selector:
matchLabels:
app: nginx-ingress
template:
metadata:
labels:
app: nginx-ingress
spec:
containers:
- name: nginx-ingress-controller
image: quay.io/kubernetes-ingress-controller/nginx-ingress-controller:0.26.1
args:
- /nginx-ingress-controller
- --configmap=$(POD_NAMESPACE)/nginx-configuration
```