self-healing-infra/
├── app/
│   ├── app.py               # Flask application
│   ├── requirements.txt     # Python dependencies
│   └── Dockerfile           # Container definition
├── k8s/
│   ├── deployment.yaml      # K8s Deployment with liveness probes
│   └── service.yaml         # K8s Service (NodePort)
├── jenkins/
│   └── Jenkinsfile          # CI/CD pipeline definition
├── monitoring/
│   ├── docker-compose.yml   # Prometheus + Grafana setup
│   └── prometheus.yml       # Prometheus scrape config
└── README.md

1. Build Docker Image
   cd app
docker build -t self-healing-app:v1 .

2. Start Minikube & Deploy
   minikube start
minikube image load self-healing-app:v1
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml

3. Access the App
   minikube service self-healing-app-service

4. Start Monitoring Stack
   cd monitoring
docker-compose up -d
Prometheus: http://localhost:9090
Grafana: http://localhost:3000 (admin/admin)

6. Run Jenkins Pipeline
   docker run -d -p 8080:8080 jenkins/jenkins:lts
 Self-Healing Demo
# Check running pods
kubectl get pods

# Delete a pod manually (simulate crash)
kubectl delete pod <pod-name>

# Watch Kubernetes auto-recover
kubectl get pods -w
