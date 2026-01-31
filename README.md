# Grafana-Prometheus
Step 1: Install kubectl
      sudo apt update
      sudo apt install -y kubectl
      
Step 2: Verify:
kubectl version --client

Step 3: Install KIND (Kubernetes IN Docker)
KIND is perfect for Codespaces.

curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.22.0/kind-linux-amd64
chmod +x kind
sudo mv kind /usr/local/bin/
Verify:
kind version

Step 4: Create Kubernetes Cluster
kind create cluster --name observability
Check cluster:
kubectl get nodes

Step 5:Install Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
Verify:
helm version

Step 6:Add Prometheus Helm Repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

Step 7:Create Monitoring Namespace
kubectl create namespace monitoring

Step 8:Install Prometheus Stack
helm install kube-prom prometheus-community/kube-prometheus-stack -n monitoring
Verify:
kubectl get pods -n monitoring

Step 9:Port forwarding for prometheus
kubectl port-forward svc/kube-prom-kube-prome-prometheus 9090 -n monitoring

Step 10:
Get Grafana Password
helm upgrade kube-prom prometheus-community/kube-prometheus-stack \
-n monitoring \
--set grafana.adminUser=admin \
--set grafana.adminPassword=admin

Step 11:Port Forward Grafana
kubectl port-forward svc/kube-prom-grafana 3000:80 -n monitoring

Step 12:
Deploy Sample App & Observe Metrics
kubectl create deployment nginx --image=nginx
kubectl scale deployment nginx --replicas=3

Step 13:Dashboards → Browse
