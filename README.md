1. Install minikube - https://minikube.sigs.k8s.io/docs/start/?arch=%2Fmacos%2Farm64%2Fstable%2Fbinary+download - 
Minikube creates a cluster with master and worker node inside a same machine.
Docker/VM needs to be insatlled on your system to run this minikube, its like minikube runs inside docker container as an image and the minikue docker container itself installs depedency like kubectl, docker etc. This docker installed inside the minikube container runs our application. Basically we have 2 levels of docker, one is installed on your machine and runs the minukube, and minikube itself insatlls docker which will futher runs your application inside containers.

2. Run "start minukube" command

3. create config and secret map
mongo-config.yaml and mongo-secret.yaml
here we are using type "Opaque" for mongo-secret it accepts base 64 value
command to convert anything in base 64 is - echo -n mongouser | base64

4. create applications (mongo and webapp) deployment and service.
mongo.yaml and webapp.yaml

5. lables are neccessay in pods blueprint, becuase k8s uses these lables to identify which pods belong to which deployment 
For ex -
selector:
    matchLabels:
      app: mongo
this tells all the pods which has lable on of the label given under matchLables will belong to the deployement with given name.
thats why lable field i mandatory for pods.

6. Our webapp service ahd 3 ports -
port - port number where service runs
targetPort - port where service need to forward the request - basically the port of pods.
nodePort - when we make our service externally available, this part will be used to make it available externally. 

7. configmap, secret and deployment files need to be run on correct order - 
config and secret needs to be available before the mongo and webapp service 
mongo service needs to be avaiable before the webapp service, hence order will be -
kubectl apply -f mongo-config.yaml 
kubectl apply -f mongo-secret.yaml
kubectl apply -f mongo.yaml -> this will create deployment and service for mongodb
kubectl apply -f webapp.yaml -> this will create deployment and service for webapp

8. Run "kubectl get pods" to get all pods

9. Run "kubectl get all" to get all info -
service/kubernetes       ClusterIP   10.96.0.1        <none>        443/TCP          98m
service/mongo-service    ClusterIP   10.100.145.115   <none>        27017/TCP        31m
service/webapp-service   NodePort    10.98.161.242    <none>        3000:30100/TCP   29m //nodePort means it is external service

10. Run "kubectl get configmap" to get all config maps
11. Run "kubectl get secret" to get all secret
12. Run "kubectl describe service name_of_service" or "kubectl describe pod name_of_pod"
13. Run "kubectl logs name_of_pod" to get logs of a pod 
14. Post binding will be done like - 
externally we will use nodePort - 30100(nodePort) -> then our req will be forwared to service at post 3000(port) ->  then service will forward it to pods port (targetPort) which is also 3000

15. NodePort service is accessible on each worker node's ip address, since we are using minikube and our master and worker node is on same machine we have to use the minikube's ip address.
comamnd to get minikube ip - "minikube ip" or "kubectl get node -o wide" to get all info about all nodes.
similarly for service "kubectl get service -o wide" or "kubectl get svc -o wide"

16. To open the webapp externally on your browser run "minikube service webapp-service"