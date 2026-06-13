# Introduction to Kubernetes Course

## Introduction to Kubernetes

### Modern Software Architecture, Containerization, and Kubernetes

- Historically software was developed as a monolithic applications, single applications, typically run independent from other applications, they were hard to maintain and to update leading to prolonged release cycles
- Modern software has switched to a more modular approach utilizing what is known as microserices. These are smaller, independet components that make up an application. Constructed from independent building blocks, can be independently maintained and updated, ideally suited for cloud computing.
- Modern applications consist of potentially thousands building blocks.W e can deploy, maintain and update them using containers (Each building block is delivered in an individual container) which includes all the prerequisites needed to run that component. 
- Kubernetes(K8s) can help keep track of all the containers required for a microservices application
- Kubernetes is cloud native in that is a way to build & deploy applications in the cloud environments.
- Cloud provides infrastructure like virtual machines for computing, networks to connect these machines, and storage that all machines can access concurrently. All the infrastructure can be scaled which means we can lease more or less of each component independently of each other.
- Cloud-native applications are designed to be scalable
- All cloud providers offer Kubernetes as a managed service
- [kubectl] is the main command in the Kubernetes realm, we can get a list of options with [kubectl --help], [kubectl <command> <option>] is the typical syntax

### Docker and Kubernetes

- Managing all these containers is known as Container Orchestration.
- Kubernetes solves the typical challenges of container orchestration, i.e scheduling and networking (where to deploy a container and how to connect them), how to attach storage. To do this Kubernetes interacts with the Container Engines. 
- Docker is the container engine of choice in most cases, kubernetes interacts with Docker as a container engine to schedule and maintain containers.
- Docker is typically used to create and update Docker Images, and to create containers from such images, Kubernetes never creates Docker images, you use Docker for this.
- Kubernetes objects (e.g containers) are described in so-called {Kubernetes Manifests}, these are YAML files that describe which objects you want, how they should be configured, where they should be scheduled and alot more, Manifests are declarative i.e you describe what you want, or which state to achieve, they are not imperative as you do not describe how to achieve it 
- [kubectl] is a cli tool to interact with kubernetes, comes with many commands and options, reads your Manifest, sends them to Kubernetes via its API, and Kubernetes will compute what to do to achieve the state you want
- Example of command [kubectl apply -f <yaml-file>]

### Kubernetes Architecture

- Kubernetes is built from many elements, most important ones from larger to smaller:
-- Clusters and Control Planes
-- Nodes
-- Pods
- Services are used to cover network Connectivity
- A Kubernetes cluster is a set of connected computers(nodes), these include servers in a datacenter, virtual machines in a laptop , server or cloud. Each node is equipped with CPUs, memory, localstorage and potentially specialized harware like GPU. In kubernetes we install a so-called "control plane" somewher in our cluster,the control plane manages our nodes, it makes sure that they fulfill the requirements to participate in our cluster.
- Kubernetes clusters are scalable, ranging from small setups of one to three nodes to extensive networks of hundreds or even thousands of nodes
- Kubernetes Nodes typically runs on Linux + container engine (Docker), Nodes are also called worker machines they run the containers we want to schedule. Nodes run Kubernetes Kubelet, this agent allows us to run containers in so-called pods.
- Kubernetes Pod, smallest unit we can deploy, it is a set of one or more containers, containers in a Pod belong togeter logically, share storage and network, pods are ephemeral meaning they can live for a very short time, can be stopped and recreated at any point in time, can be moved to other nodes at any point in time 
- Kubernetes Services are a resurce for exposing network connectivity, when we require to connect to Pod from outside, or communicate between pods, pods may get-redeployed any time and will. Each pod has its own unique IP address which changes anytime a pod gets redeployed. Services are not ephemeral, they offer stable network connectivity

## Deploying Software on K8s

### Deploying a First(stateless) Application

- [kubectl] is the main command to interact with K8s Object
- Objects are [pod, service, etc]
- Typical Kubectl commands we can use:
-- [kubectl create -f <Manifest.yml>]: create new objects, with [-f] for "filename"
-- [kubectl apply -f <Manifest.yml>]: create new objects & change the state of objects
-- [kubectl get <object>]: overview about objects deployed on Kubernetes
-- [kubectl describe <object>]: detailed information about an object
-- [--help]: detailed help available via cli option
- Manifests are declarations that come in YAML or JSON format, there are two important sections:
-- [metadata]: essential information about the object or resource
-- [spec]: defines the specifications or desired state, of the object or resource
- Sections can be quite deep, depeding on the resource to be deployed
- i.e: {
    apiVersion: apps/v1
    kind: Deployment
    metadata:
        name: nginx-deployment
        labels:
            app: nginx
    spec:
        replicas: 5
        selector:
            matchLabels:
                app:nginx
        template:
            metadata:
                labels:
                    app:nginx
            spec:
                containers:
                -   name: nginx
                    image: nginx:1.25.4
                    ports:
                    -   containerPort: 80
}
- Stateless Applications are a general concepts and not specific to Kubernetes, but they fit K8s architecture. They do not save any internal state or context of processed data, when interrupted or stopped, a new replica of the stateless app is recreated and starts operating.
- Stateless applications can be realized easily with "Kubernetes Deployments"
-- [apiVersion] -> defines K8s API and the version to be used, for deployments we use [apps/v1]
-- [kind] -> Indicates that we will create a kubernetes deployment.
-- [metadata] -> defines various meta information
-- [spec] -> defines the detailed specification of our Deployment:
--- [replicas] -> defines the number of replicated pods the Deployment should consist of.
--- [selector] -> is used to define how the pods will be managed, K8s will use the selector rule to find individual pods for applying changes.
--- [template] -> defines how new pods are created. If K8s decides to create a new pod for the deployment, it uses the defined template to add [labels], create[containers] with respective [name], docker [image] and other details like network [ports] for communication
- To Deploy to a Kubernetes Cluster we use [kubectl apply -f <manifest.yml>] for creating pods and applying changes, we apply the manifest to the cluster. Kubernetes Control plane will schedule the Deployment on Nodes, then pods created is triggered on the Nodes. Pods get a unique, but random(unpredictable) identifies, each Pod is "as good as any other"
- Deployments can be deleted the same way they are applied by replacing [apply] with [delete]
- To get pods deployed we use [kubectl get pods]

### Scaling and Monitoring an Application

- Scaling is a technique to add (scale up) or remove (scale down) resource, we scale up to increase resources while we (scale down) to save resources.
- Scaling the number of resources is easy, either change the number of replica, or we can use the command [kubectl scale deployment <deployment-name> ...] with [--replicas <number>]
- An application needs to be designed for scalability, modern cloud native applications are designed with the goal to be easily scalable
- Monitoring is a crucial real-time process for observing applications,enables us to react to all kinds of problems and challenges like outages, load spikes, or storage that may be exhaused. There are many modern applications for monitoring Kubernetes application [Prometheus, Grafan or kubectl], in K8s we will typically use the command [kubectl get <object to be monitored>], we can also use [kubectl get services] returns all services 

### Deploying, Scaling, and Monitoring a stateful Application

-  Stateful apps are a general concept and again fit well to K8s, they save some internal state, when interrupted or stopped a new replica (pod) can read the saved state and continue operating from this state, we use stateful applications all the time like A database backend delivering data to a frontend using 3 pods. Each time we update data using any of the pods that data needs to be persisted. When a pod terminates a new one is created and needs to pick up the saved state.
- In K8s there are so-called "StatefulSets" which are used to create stateful application. Translate to [Kubernetes StatefulSets]. A sample manifests consists of the same sections like : [apiVersion, kind, metadata, spec, template], [replicas] define the number of Pods in the [StatefulSet]
-- Sample manifest: {
    apiVersion: apps/v1
    kind: StatefulSet
    metadata:
        name: <deployment name>
        labels:
            app: <a label for the application>
    spec: 
        replicas: <number of initial replicas>
        selector:
            matchLabels:
                app: <matches the label above>
        template: 
            metadata:
            labels:
                app: <label to be given to each pod>
            spec:
                containers:
                    - name: <container name>
                      image: <the image to be used>
                      ports:
                      - containerPort: <ports for networking>

}
- We deploy [StatefulSet] like we deploy Deployments by executing the command [kubectl apply -f <manifest.yml>]. Once deployed a [StatefulSet] are created differently compared to Kubernetes [Deployment]s, Pods are created one after the other, not all at once like Pods in a Deployment, Pods get predictable names like [pod-0],[pod-1],[pod-2] etc. This means: in contrast to the Pods of a [Deployment], the Pods of a [StatefulSet] have an identity and a state. Hence, different Pods of a [StatefulSet] with different identity can perform different roles in an application
- [StatefulSet]s can be scaled up or scaled down, easy by either changing the number of [replicas] in the Manifest and re-apply or use the command [kubectl scale statefulsets ...], When we scale up, new Pods will be created one after another i.e [pod-0],[pod-1],[pod-2] etc. When scaling down, the Pods created last will be deleted first
- For monitoring we have the same workflows like before with Deployments. Monitoring lets us react to problems like outages, load spikes, or missing storage, we will use command [kubectl] for basic monitoring of tasks, [kubectl get pods] returns all pods in a StatefulSet with their current status or [kubectl get services] return all services that a StatefulSet may use

### Deploying, Scaling, and Monitoring Kubernetes Storage

- Fundamental Objects for storage are [Persistent Volume], maintained in parallel to Pods, they act as simple blocks for storage
- We map or assign these [PVs] to pods using [Persistent Volume Claims] or [PVC]
- A mapped PV allows data persistence when Pod is stopped, killed or restarted
- PVs enable the separation of storage and compute
- PVs: provisioned either:
-- Manually by K8s Admin
-- Dynamically by regular user
- Dynamic provisioning happens via [Storage Classes (SC)] without human intervention, SCs are designed to provision persistent volumes without any human intervention, they define basic properties of PVs to be automatically provisioned. This ensures that PVCs can be automatically matched with appropriate PVs based on Storage needs
- [Storage Classes (SC)]: - these are created and mainteaned by your Kubernetes Admin, which means they are ready to be used by you
- Real world K8s provides many types of storage typically are defined by different criteria like availability, latency, cost, or applied backup strategy(SDD vs HDD, different backup strategies)
- Keep in mind only 3 objects make storage work [PersistentVolume], [PersistentVolumeClaim] and [StorageClass]
- A Pod with demand for Persistent Data uses a [PersistentVolumeClaim]
- This [PVC] has K8s create a [PV] for the pod
- This [PV] is mapped automatically to the claiming Pod
- A named [SC] is used which defined details like latency and backup strategy of the [PV]
- This [PV] survives (together with stored data), even when the [Pod] is terminated or restarted
- Example manifest(Pod with PeristentVolume) : {
    apiVersion: v1
    kind: Pod
    ...
    spec:
        containers:
        ...
            volumeMountss:
            - name: pv-data
              mountPath: /mydata
        volumes:
        - name: pv-mydata
          persitetVolumeClaim:
            claimName: datacamp-pvc
}
- Example manifest(PersistentVolumeClaim with StorageClass) : {
    apiVersion: v1
    kind: PersistentVolumeClaim
    metadata:
        name: datacamp-pvc
    spec:
        storageClassName: "standard"
        accessModes:
        - ReadWriteOnce
        resources:
            requests:
                storage: 5Gi
            
}
- [kubectl] offers a complete set of commands to create and monitor K8s storage:
-- [kubectl get sc] lists all available Storage Classes
-- [kubectl get pvc] lists all deployed Persistent Volume Claims
-- [kubectl get pv] lists all depoyed Persistent Volumes
-- As usual [kubectl apply -f <manifest>] can be used to deploy storage resources that are declared in Manifests

## Data Engineering and MLOps

### Networking, Load Balancing and Security

- [Labels] : Key Value pairs attached to K8s objects like Pods or Nodes, can be used to organiza subsets of objects, can be modified at any time, examples [environment:pod] or [app: my_cool_app], or [has_GPU: true]
- [Selectors]: can be used to identify objects via labels, examples:
{
    ...
    selector:
        environment: prod
        app: my_cool_app
    ...
}

or

{
    ...
    nodeSelector:
        has_GPU: true
}

- Each Pod gets its own cluster-wide IP(internet Address), can be used for communication between Pods, Not very useful as Pods can restart at any time and will get new IP
- Services are used to attach Pods to and offer stable connectivity, they are not ephemeral
- Services can be created using manifests
{
    apiVersion: v1
    kind: Service
    metadata:
        name: Kubernetes_Service_2
    spec:
        type: ...
        selector:
            app: app2
        ...
}
- A [load balancer] in K8s distributes load over Pods, it avoids uneven load on resources, increases efficiency and lowers response times, example -> providing a service from multiple pods, load balancer will distribute load evenly to Pods, they are a special type of service that can be declared in the [spec] section of the manifest, when we deploy this service our K8s provider will create a load balancer for us, no need to declare additional manifests for a load balancer- will automatically be created and attached to the service
{
    apiversion: v1
    kind: Service
    metadata:
        name: <service name>
    spec:
        type: LoadBalancer
        selector:
            <key1>:<value1>
            <key2>:<value2>
        ...
}
- [ingress] objects are used to route HTTP and HTTPS requests (traffic) from outside the cluster to services in the cluster. Ingress rules define which requests are served by which service. Typically used in combination with load balancing
- Security in modern IT architectures is an extremely important, but complex field with many facets, K8s has all necessary components to secure application running on it i.e the "secret" API for confidential objects like passwords, tokens, keys etc. Tools and APIs to enable encrypted network communication. Methods to authenticate users, role-based and attribute-based access control ("RBAC" and "ABAC")

### Data Pipelines on K8s

- [Data Pipelines]: set of processes to move data from a source to destination, transform data from one form to another and analyze the data to get insights from it (move,transform and analyze).
- Most datapipelines consist of 3 steps:
-- (Extract, Transform and Load(ETL)) -> Extract data from various data sources, then Transform it into a meaningful schema, finally load the data into a target data sink (data warehouse)
-- (ELT(Extract Load Transform)) -> Extract data from variouse data sources, then Load into a target data sink (data Lake), finally Transform data into meaningful schema when needed
- The steps of a data pipeline map nicely to Kubernetes Objects: ETL steps -> Pods (Deployment or StatefulSet), Extracted and Transformed Data -> Persistent Volumes, Kubernetes can scale out Deployments and Storage as required, hence increase throughput
- Open source tools we can use for data pipelines with K8s are like For Extaction -> [Apache NIFI, Apache Kafka, Kafka Connect], for Transformation -> [Apache Spark, Apache Kafka, PostgreSQL], for Load to target data sinks -> [Apache Spark, Apache Kafka with KSQL, PostgreSQL], for storage on top of PVs we can use [Minio, Ceph]


### MLOps on K8s

- MLOps or rather Machine Learning Operations is a paradigm to deploy and maintain machine learning models in production, it is also a set of best-practice workflows with focus on continuous development of such models, it is inspired by DevOps which focuses on Development, Deployment and Operation of software solutions, in this case machine learning models are developed and tested in isolated experimental systems and then deployed to production, when in production, models are continuously monitored, their accuracy is constantly measured, and improvements through retraining may be triggered
- The MLOps paradigm maps very well to kubernetes: Isolated experimental systems: can be realized via Pods and Kubernetes Storage, we can monitor productive ML models easily by the following lifecycle of our Pods, together with the images we have deployed. We can also work synchronously as a team on model accuracy as this is enabled from the very beginning by the architecture of Kubernetes Several frameworks exist for MLOps on K8s. The two best known open-source solutions are mlflow and Kubeflow