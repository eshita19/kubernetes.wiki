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
 8. **ReplicSet**: Each deployment can specify a replicaset - replicas of pods to be maintained.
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
          1. **Api server**: Acts as front controller for all the requests(pod create/restart) which comes to the cluster. API server validates request and then handovers request to other component.
          2. **Scheduler**: Identifies the node(checks resources available) in which new pod has to be deployed and informs the kubelet in the particular node to create the node. Api server -> Scheduler -> Kubelet. 
          3.  **Control Manager**: Detects state changes in cluster(pod crashed) and if pod has to be recreated, it ask scheduler to schedule a new pod.
          4. **etcd**: It is the cluster main. It stores the cluster state as key value store. Scheduler uses etcd to identify the node in which pod has to be created.

11. Local setup:
   - **Minicube**: Create a kubernets cluser including master and worker nodes in a single virtual box. This is for testing purpose.
12. **Kubectl**: Command line tool for k8s cluster, to create diff components.

13. **Commands**: https://gitlab.com/nanuchi/youtube-tutorial-series/-/blob/master/basic-kubectl-commands/cli-commands.md
    - Install a hypervisor: _brew install hyperkit_
    - Install minicube: _brew install minicube_ (This also install kubectl)
    - Start minicube: minikube start --vm-driver=hyperkit
14.  **Deployment Config file**:
     - Apply deployment. - kubectl apply -f [filename]
     - Configuration file has 3 parts - metadata, specification and status.

15. **Kubernetes Namespaces**:
``
  emathur@EMATHUR-M-K13Z kubernetes % kubectl get namespaces
NAME              STATUS   AGE
default           Active   14d
kube-node-lease   Active   14d
kube-public       Active   14d
kube-system       Active   14d
``

