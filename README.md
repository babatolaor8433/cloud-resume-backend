
## Kubernetes Deployment (Minikube)

The static frontend can be containerized with Nginx and deployed locally on Kubernetes using Minikube.

### Prerequisites
•⁠  ⁠Docker runtime (e.g., Colima or Docker Desktop)
•⁠  ⁠Minikube & ⁠ kubectl ⁠

### Deployment Steps
1.⁠ ⁠*Start the runtime and Minikube cluster:*
   ⁠ bash
   colima start
   minikube start --driver=docker
    ⁠

2.⁠ ⁠*Build the Docker image and load it into Minikube:*
   ⁠ bash
   docker build -t babatolaor/cloud-resume:v1 ./k8s
   minikube image load babatolaor/cloud-resume:v1
    ⁠

3.⁠ ⁠*Apply the Kubernetes Deployment and Service:*
   ⁠ bash
   kubectl apply -f k8s/k8s-deployment.yaml
   kubectl get deployment cloud-resume-deployment
   kubectl get pods -l app=cloud-resume
    ⁠

4.⁠ ⁠*Access the application locally:*
   ⁠ bash
   kubectl port-forward service/cloud-resume-service 8080:80
    ⁠
   Open ⁠ http://localhost:8080 ⁠ in your browser.

## Kubernetes Deployment (Minikube)

The static frontend can be containerized with Nginx and deployed locally on Kubernetes using Minikube.

### Prerequisites
•⁠  ⁠Docker runtime (e.g., Colima or Docker Desktop)
•⁠  ⁠Minikube & ⁠ kubectl ⁠

### Deployment Steps
1.⁠ ⁠*Start the runtime and Minikube cluster:*
   ⁠ bash
   colima start
   minikube start --driver=docker
    ⁠

2.⁠ ⁠*Build the Docker image and load it into Minikube:*
   ⁠ bash
   docker build -t babatolaor/cloud-resume:v1 ./k8s
   minikube image load babatolaor/cloud-resume:v1
    ⁠

3.⁠ ⁠*Apply the Kubernetes Deployment and Service:*
   ⁠ bash
   kubectl apply -f k8s/k8s-deployment.yaml
   kubectl get deployment cloud-resume-deployment
   kubectl get pods -l app=cloud-resume
    ⁠

4.⁠ ⁠*Access the application locally:*
   ⁠ bash
   kubectl port-forward service/cloud-resume-service 8080:80
    ⁠
   Open ⁠ http://localhost:8080 ⁠ in your browser.
