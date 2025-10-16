## Apply Answer (TLSv1.3 Only)

```bash
# Create self-signed cert (run from this folder)
openssl req -x509 -newkey rsa:2048 -days 365 -nodes   -keyout tls.key -out tls.crt -subj "/CN=web.k8s.local"
kubectl -n nginx-static create secret tls web-tls --cert=tls.crt --key=tls.key

# Apply scenario baseline
kubectl apply -f ../scenario/00-namespace.yaml
kubectl apply -f ../scenario/10-configmap-base.yaml
kubectl apply -f ../scenario/20-deploy.yaml
kubectl apply -f ../scenario/30-service-nodeport.yaml

# Enforce TLSv1.3
kubectl apply -f 10-configmap-tls13.yaml
kubectl -n nginx-static rollout restart deploy/nginx-static

# Test (replace NODE_IP if needed)
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
NODE_PORT=30443
# Should fail:
curl --resolve web.k8s.local:${NODE_PORT}:${NODE_IP} --tls-max 1.2 https://web.k8s.local:${NODE_PORT} -k
# Should succeed:
curl --resolve web.k8s.local:${NODE_PORT}:${NODE_IP} --tls-max 1.3 https://web.k8s.local:${NODE_PORT} -k
```
