\# Kubernetes Day 4 – Services



A hands-on Kubernetes project demonstrating the four main Kubernetes Service types: ClusterIP, NodePort, LoadBalancer, and ExternalName.



\## Project Overview



This project uses an Nginx backend deployed on Kubernetes with 3 replicas. Different Kubernetes Services are configured to understand how applications can be exposed and accessed.



\## Technologies Used



\- Kubernetes

\- Docker Desktop Kubernetes

\- kubectl

\- Nginx (`nginx:1.27`)

\- Git and GitHub



\## Project Structure



```text

kubernetes-day4-services/

│

├── backend-deployment.yaml

├── backend-service.yaml

├── backend-nodeport.yaml

├── backend-loadbalancer.yaml

├── external-service.yaml

└── README.md

```



\## Kubernetes Resources



| Resource | Type | Purpose |

|---|---|---|

| backend | Deployment | Runs 3 Nginx replicas |

| backend-service | ClusterIP | Internal cluster communication |

| backend-nodeport | NodePort | Exposes application through a node port |

| backend-loadbalancer | LoadBalancer | Exposes application externally |

| external-service | ExternalName | Maps a Service name to an external DNS name |



\## Service Access



After deploying the resources on Docker Desktop Kubernetes:



\- \*\*NodePort:\*\* http://localhost:30080

\- \*\*LoadBalancer:\*\* http://localhost

\- \*\*ClusterIP:\*\* Accessible from inside the Kubernetes cluster.

\- \*\*ExternalName:\*\* DNS alias pointing to `example.com`.



The Nginx welcome page confirms successful HTTP access.



\## Deployment



Create the namespace:



```powershell

kubectl create namespace service-demo

```



Apply the Deployment:



```powershell

kubectl apply -f backend-deployment.yaml

```



Apply the Services:



```powershell

kubectl apply -f backend-service.yaml

kubectl apply -f backend-nodeport.yaml

kubectl apply -f backend-loadbalancer.yaml

kubectl apply -f external-service.yaml

```



\## Verification Commands



Check Services:



```powershell

kubectl get services -n service-demo

```



Check Deployment:



```powershell

kubectl get deployments -n service-demo

```



Check Pods:



```powershell

kubectl get pods -n service-demo

```



Check EndpointSlices:



```powershell

kubectl get endpointslices -n service-demo

```



\## Learning Outcomes



\- Understood Kubernetes Service types.

\- Learned the difference between `port`, `targetPort`, and `nodePort`.

\- Configured selectors to connect Services with Pods.

\- Verified Service endpoints.

\- Tested Kubernetes DNS resolution.

\- Practiced troubleshooting selector and targetPort mismatches.

\- Tested application access using NodePort, LoadBalancer, and port-forwarding.



\## Cleanup



To delete the project resources:



```powershell

kubectl delete namespace service-demo

```



\*\*Note:\*\* This command deletes all resources inside the `service-demo` namespace.



\---



\*\*Project:\*\* Kubernetes Day 4 – Services  

\*\*Status:\*\* Completed

