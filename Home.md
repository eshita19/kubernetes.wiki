# Kubernetes

- Kubernetes is an orchestration tool.
- It is used to manage multiple instances of containers hosted by an application.
- It provides: High availability(no downtime), Scalability(high performance), Disaster recovery(backup and restore).
- K8s components:
 1. **Pod**: Wrapper of a container.
 2. **Service**: Wrapper over each pod to maintain the static IP.(Even if the pod goes down the IP will be maintained of other pod)
 3. **ConfigMap**: Kind of config property file which maintains the configuration.
 4. **Secret**: Config property  were we can maintain passwords, which is base64 encoded.
 5. **External Service/ Ingress**: To make service accessible over wwww. Kubernetes Ingress is an API object that provides routing rules to manage external users' access to the services in a Kubernetes cluster
 6. **Volume**:  
 7. **Deployment**: Blueprint for deployment.
 8. **Statefulset**: Blueprint for stateful deployment.
 9. **Worker nodes/machine in keeping you k8s cluster**:
     - Each node has multiple pods on it.
     - 3 processes installed on each node -
        1. Container runtime.
        2. Kubelet: 
             - Interacts with both container and node.
             - Starts the pod with container inside.
        3. Kube proxy: The Kubernetes network proxy runs on each node. Intelligent request forwarding to pods.
10. **Master nodes**:  
      - Manages a group of worker nodes in kubernetes cluster.
      - Components of master node:
          1. Api server: Acts as front controller for all the requests(pod create/restart) which comes to the cluster.
          2. Scheduler: Identifies the node in which new pod has to be deployed.  

