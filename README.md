...Docker CLI commands...
docker --version
docker pull ubuntu:latest
docker run -it -p 8080:80 --name myyub ubuntu:latest
 ls
 cd usr
 ls
 cd share
 ls
  cd nginx
  apt install nginx
  ls (html modules)
  cd html
  ls (index.html)
  nano index.html
  apt install nano
  localhost:8080
  
  ... Kubernetes Using  Minikube:...
  cmd run as adminstrate
  minikube start
  kubectl delete deployments --all
  kubectl delete deployment mgnginx
  kubectl get deployments
  kubectl create deployment mynginx --image=nginx
  kubectl get svc
  kubectl expose deployment mynginx --type=NodePort --port=90
Error from server (AlreadyExists): services "mynginx" already exists
kubectl delete svc mynginx
kubectl expose deployment mynginx --type=NodePort --port=80
kubectl get pods
kubectl scale deployment mynginx --replicas=4
kubectl get service mynginx
kubectl port-forward svc/mynginx 8081:80
localhost:8081

kubectl describe pods
kubectl port-forward svc/mynginx 8081:80
localhost:8081
..SSH Client...
sudo apt-get update
docker --version
git --version
sudo su
sudo apt-get update
sudo apt-get install docker.io
ubuntu# git clone https://
ls
mavenpra..
cd mavenpra
ls
sudo docker build -t dep1 .
sudo docker run -d -p 8081:8080 img1
sudo docker images
docker ps
Public IP- 13.222.21.231
Port used: 8081
Use: 13.222.21.231:8081, you will find your application that is deployed
