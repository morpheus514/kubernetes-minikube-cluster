\# Task 5 - Kubernetes Cluster with Minikube



\## Objective

Deploy and manage an Nginx app on a local Kubernetes cluster using Minikube.



\## Tools Used

\- Minikube

\- kubectl

\- Docker Desktop



\## Steps Performed

1\. Installed Minikube and kubectl on Windows 11

2\. Started local cluster: `minikube start --driver=docker`

3\. Deployed Nginx using `deployment.yaml` (2 replicas)

4\. Exposed app via `service.yaml` (NodePort 30080)

5\. Verified pods and services using `kubectl get pods/services`

6\. Scaled deployment to 4 replicas using `kubectl scale`

7\. Inspected pod details using `kubectl describe`

8\. Accessed app in browser via `minikube service nginx-service`



\## Files

\- `deployment.yaml` - Nginx deployment config

\- `service.yaml` - NodePort service config

\- `screenshots/` - Output screenshots



\## Key Concepts Learned

\- Pods, Deployments, Services

\- NodePort vs ClusterIP

\- Scaling with kubectl

\- Rolling deployments

