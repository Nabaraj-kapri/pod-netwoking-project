

\## 1. Backend Pod IPs before deleting a Pod



\- Pod 1: 10.244.0.37

\- Pod 2: 10.244.0.38

\- Pod 3: 10.244.0.39



\## 2. Backend Pod IPs after deleting one Pod



\- Deleted Pod name: backend-65959585f7-tzhzj

\- New Pod name:backend-65959585f7-2hdrf



\- New Pod IP: 10.244.0.41



\## 3. Backend Service ClusterIP



\- Service name:backend

\- Service ClusterIP:10.104.32.115





\## 4. Endpoints output



$ kubectl get endpoints backend -n week4-session3

Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice

NAME      ENDPOINTS                                      AGE

backend   10.244.0.45:80,10.244.0.47:80,10.244.0.48:80   161m





\## 5. Why should we not hardcode Pod IPs?

Pod IPs can change whenever a Pod is deleted and recreated. Hardcoding them can break application connectivity.





\## 6. How does the Service select backend Pods?

The Service uses label selectors:

app=backend and tier=api.

Pods matching these labels become endpoints.





\## 7. Why did broken-backend have no endpoints?

Its selector app=wrong-backend did not match any Pod labels.





\## 8. Pod affinity result



\- Backend Pod node: minikube

\- Worker Pod node: minikube

\- Are they on the same node? yes



\## 9. What did Pod affinity do?

Pod affinity forced the worker Pod to be scheduled on a node that already had a backend Pod.





\## 10. One mistake I faced and how I fixed it



The Service had no endpoints because the selector labels were incorrect. I corrected the selector and reapplied the Service.

