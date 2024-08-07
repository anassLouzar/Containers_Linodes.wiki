Why Kubernetes:
We got too much traffic to the website, and it goes down sometimes, lets set up an athor hosts, but now we have two containers that run the same website, we need t balance between them using Load balancer, imagine that the traffic getting up and up, and we create an other containers, and load balancers to handle every things, if there is an update you need to do it manualy on all containers, , 

That is why we introduced Kubernetes, it will handle all this for us: 
We first gonna introduce a new server, called Master server, tells the other servers what to do. But we need to install on each worker nodes ( servers that contain docker) Kube-Proxy and Kubelet.
The cloud providers has already this part set up.
You have just to create a Kuberenetes cluster and select the numberof servers.
The Master server is often called kuberenetes api end point ( the component of this server are ( Kuberenetes API SERVER, Scheduler, Controller Manager and etcd).

There is a tool that we can istalll on any machine and he told the worker nodes what to do **kubectl** ( to cummunicate withe the Master server): 
`curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"`

check to verify the kubectl is in the derictory : `ls`
Add the execution permisson : `chmod +x kubectl`

Now you have to go back to the cloud and download the kubeconfig.yaml ( the configuration yaml file)

On the terminal create a kubeconfig.yaml and copy in it the configuration.

execute : `export KUBECONFIG=kubeconfig.yaml`


Install kubectl : `snap install kubectl --classic`

Get information about the cluster:
`kubectl cluster-info`

### What is next: 
We created the cluster, we have the master server, we can communicate with it using kubectl, we create our workernodes. 

When we create a container in kubernetes, we create something called the pod, and inside those pods there are the containers, one container per pod, but one pod for multiple containers.

Example:
Create pod: `kubectl run podname --image=thenetworkchuck/nccoffee:pourover --port=80 `
See pods : `kubectl get pods`
Describe pods : `kubectl describe pods`
--- Every pods has it is own private ip address -- 

### Deployement : 
Instead of launching command mannually to create pods, 




apiVersion: apps/v1
kind: Deployment
metadata:
  name: networkchuckcoffee-deployment
  labels:
    app: nccoffee
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nccoffee
  template:
    metadata:
      labels:
        app: nccoffee
    spec:
      containers:
      - name: nccoffee
        image: thenetworkchuck/nccoffee:pourover
        imagePullPolicy: Always
        ports:
        - containerPort: 80


delete a pod: `kubectl delete pods podname`