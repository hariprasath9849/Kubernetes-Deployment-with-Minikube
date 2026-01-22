MyApp - Node.js HTTP Service

Overview
This is a minimal Node.js HTTP server that responds with "Hello from Kubernetes!" and is containerized for Docker/Kubernetes deployment.
### Install Minikube
Download from:
https://minikube.sigs.k8s.io/docs/start/

Prerequisites
- Node.js 18+ (for local run)
- Docker (for container build/run)
- kubectl + a Kubernetes cluster (for deployment)

Install (Ubuntu/Debian)
- Install Node.js and npm:
  sudo apt install nodejs
  sudo apt install npm
- Verify versions:
  node -v
  npm -v

Project structure
- app.js: HTTP server source
- package.json: Node.js metadata and start script
- Dockerfile: container build instructions
- deployment.yaml: Kubernetes Deployment
- service.yaml: Kubernetes Service (NodePort)

Step-by-step usage (one by one)

1) Run locally (first)
   1. Install dependencies (none required, but keeps flow consistent):
      npm install
   2. Start the server:
      npm start
   3. Verify:
      Open http://localhost:3000
   4. Example output:
      http://172.27.59.57:3000/
      Hello from Kubernetes!

2) Build the Docker image
   1. Build:
      docker build -t myapp:1.0 .
   2. Run:
      docker run --rm -p 3000:3000 myapp:1.0
   3. Verify:
      Open http://localhost:3000

3) Deploy to Kubernetes
   1. Load or push the image as needed:
      - Local cluster (kind/minikube): load image into the cluster
      - Remote cluster: push to a registry and update deployment.yaml image
   2. Apply manifests:
      kubectl apply -f deployment.yaml
      kubectl apply -f service.yaml
   3. Check status:
      kubectl get pods
      kubectl get svc
   4. Access service:
      - NodePort: http://<node-ip>:30001

Local Node.js server code (app.js)
const http = require('http');

const port = 3000;

const server = http.createServer((req, res) => {
  res.end('Hello from Kubernetes!');
});

server.listen(port, () => {
  console.log(`Server running on port ${port}`);
});

Commands (quick list)
- Start the app:
  npm start
- Build image:
  docker build -t myapp:1.0 .
- Run container:
  docker run -p 3000:3000 myapp:1.0

kubectl and Minikube setup
1) Install kubectl:
   sudo apt update
   sudo snap install kubectl --classic
2) Verify:
   kubectl version --client
3) Install Minikube:
   curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
   sudo install minikube-linux-amd64 /usr/local/bin/minikube
4) Verify:
   minikube version
5) Start cluster:
   minikube start --driver=docker
6) When it finishes, verify:
   kubectl get nodes
   Expected:
   minikube   Ready   control-plane

Build and load image into Minikube
1) Build Docker image:
   docker build -t myapp:1.0 .
2) Verify:
   docker images | grep myapp
3) Load image into Minikube:
   minikube image load myapp:1.0

Deploy to Kubernetes (Minikube)
1) Deploy:
   kubectl apply -f deployment.yaml
   kubectl apply -f service.yaml
2) Check status:
   kubectl get pods
   kubectl get svc
   You should see:
   Pods → Running
   Service → NodePort
3) Access the application:
   minikube service myapp-service

Ingress (optional)
1) Enable Ingress addon in Minikube:
   minikube addons enable ingress
2) Wait until ingress controller is ready:
   kubectl get pods -n ingress-nginx
3) Example ingress.yaml:
   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
     name: myapp-ingress
   spec:
     rules:
       - host: myapp.local
         http:
           paths:
             - path: /
               pathType: Prefix
               backend:
                 service:
                   name: myapp-service
                   port:
                     number: 3000
4) Apply Ingress:
   kubectl apply -f ingress.yaml
5) Verify:
   kubectl get ingress
   You should see:
   myapp-ingress   myapp.local   <ADDRESS>
6) Get Minikube IP:
   minikube ip
   Example output:
   192.168.49.2
7) Map local domain (/etc/hosts):
   sudo nano /etc/hosts
   Add:
   192.168.49.2   myapp.local

Configuration
- Port: 3000 (app.js, Dockerfile, deployment.yaml, service.yaml)
- Image name: myapp:1.0 (deployment.yaml)

Troubleshooting
- Port already in use: stop the process using port 3000 or change ports in all files.
- Image not found in cluster: push to a registry or load into the local cluster.
- Service not reachable: confirm NodePort and node IP; check pod logs:
  kubectl logs deployment/myapp-deployment
