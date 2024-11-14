  Using Syft in Kubernetes Admission Controller to Create an SBOM

# Using Syft in Kubernetes Admission Controller to Create an SBOM

This guide provides a step-by-step tutorial for setting up an admission controller in Kubernetes that uses [Syft](https://github.com/anchore/syft) to automatically generate a Software Bill of Materials (SBOM) for container images during pod creation. This setup helps enhance security and compliance by providing visibility into image dependencies at deployment time.

## Prerequisites

*   Kubernetes cluster (v1.16+)
*   cert-manager installed for managing TLS certificates
*   Docker or another container runtime
*   Access to a container registry for custom images
*   Syft installed (latest version)

## 1\. Create a Webhook Server in Python with Flask

First, create a Python webhook server using Flask that will invoke Syft to generate an SBOM for container images.

```python

from flask import Flask, request, jsonify
import subprocess
import tempfile
import json

app = Flask(__name__)

def generate_sbom(image_name):
    with tempfile.NamedTemporaryFile(delete=False) as sbom_file:
        sbom_file_name = sbom_file.name

    # Run Syft to generate SBOM
    subprocess.run(["syft", image_name, "-o", "json", "--file", sbom_file_name], check=True)

    # Load SBOM data
    with open(sbom_file_name, "r") as file:
        sbom_data = json.load(file)

    return sbom_data

@app.route("/validate", methods=["POST"])
def validate_pod():
    request_data = request.get_json()
    uid = request_data["request"]["uid"]
    image = request_data["request"]["object"]["spec"]["containers"][0]["image"]

    try:
        sbom = generate_sbom(image)
        response = {
            "apiVersion": "admission.k8s.io/v1",
            "kind": "AdmissionReview",
            "response": {
                "uid": uid,
                "allowed": True,
                "status": {
                    "message": "SBOM generated successfully."
                }
            }
        }
    except Exception as e:
        response = {
            "apiVersion": "admission.k8s.io/v1",
            "kind": "AdmissionReview",
            "response": {
                "uid": uid,
                "allowed": False,
                "status": {
                    "message": f"Error generating SBOM: {e}"
                }
            }
        }

    return jsonify(response)

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=443, ssl_context=("/certs/tls.crt", "/certs/tls.key"))
    
```

## 2\. Create a Dockerfile for the Webhook Server

```dockerfile

FROM python:3.9-slim

RUN pip install flask
RUN apt-get update && \
    apt-get install -y wget && \
    wget https://github.com/anchore/syft/releases/download/v0.83.1/syft_0.83.1_linux_amd64.deb && \
    apt-get install -y ./syft_0.83.1_linux_amd64.deb && \
    rm syft_0.83.1_linux_amd64.deb

COPY app.py /app.py
CMD ["python", "/app.py"]
    
```

## 3\. Build and Push the Docker Image

```bash

docker build -t <your-docker-registry>/syft-admission-webhook:latest .
docker push <your-docker-registry>/syft-admission-webhook:latest
    
```

## 4\. Set Up TLS with cert-manager

Use `cert-manager` to automatically manage TLS certificates for the admission controller.

### selfsigned-issuer.yaml

```yaml

apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: selfsigned-issuer
  namespace: default
spec:
  selfSigned: {}
    
```

```bash

kubectl apply -f selfsigned-issuer.yaml
    
```

### certificate.yaml

```yaml

apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: syft-webhook-tls
  namespace: default
spec:
  secretName: syft-webhook-tls
  commonName: syft-admission-webhook.default.svc
  dnsNames:
    - syft-admission-webhook.default.svc
  issuerRef:
    name: selfsigned-issuer
    kind: Issuer
    
```

```bash

kubectl apply -f certificate.yaml
    
```

## 5\. Create a Service and Deployment for the Webhook

### service-deployment.yaml

```yaml

apiVersion: v1
kind: Service
metadata:
  name: syft-admission-webhook
  namespace: default
spec:
  ports:
    - port: 443
      targetPort: 443
  selector:
    app: syft-admission-webhook
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: syft-admission-webhook
  namespace: default
  labels:
    app: syft-admission-webhook
spec:
  replicas: 1
  selector:
    matchLabels:
      app: syft-admission-webhook
  template:
    metadata:
      labels:
        app: syft-admission-webhook
    spec:
      containers:
        - name: syft-admission-webhook
          image: <your-docker-registry>/syft-admission-webhook:latest
          ports:
            - containerPort: 443
          volumeMounts:
            - name: certs
              mountPath: /certs
              readOnly: true
      volumes:
        - name: certs
          secret:
            secretName: syft-webhook-tls
    
```

```bash

kubectl apply -f service-deployment.yaml
    
```

## 6\. Create the ValidatingWebhookConfiguration

### webhook-configuration.yaml

```yaml

apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: syft-sbom-webhook
webhooks:
  - name: syft-sbom-webhook.default.svc
    clientConfig:
      service:
        name: syft-admission-webhook
        namespace: default
        path: /validate
        port: 443
      caBundle: <base64_encoded_ca_certificate>
    admissionReviewVersions: ["v1", "v1beta1"]
    rules:
      - operations: ["CREATE", "UPDATE"]
        apiGroups: [""]
        apiVersions: ["v1"]
        resources: ["pods"]
    namespaceSelector:
      matchExpressions:
        - key: "kubernetes.io/metadata.name"
          operator: "NotIn"
          values: ["default"]  # Adjust to exclude the namespace of your webhook
    objectSelector:
      matchExpressions:
        - key: "app"
          operator: "NotIn"
          values: ["syft-admission-webhook"]
    sideEffects: None
    timeoutSeconds: 5
    
```

```bash

kubectl apply -f webhook-configuration.yaml
    
```

## 7\. Test the Admission Controller

Create a test Pod to ensure the admission controller intercepts it and generates an SBOM.

### testpod.yaml

```yaml

apiVersion: v1
kind: Pod
metadata:
  name: test-pod
  namespace: default
spec:
  containers:
    - name: nginx
      image: nginx:latest
    
```

```bash

kubectl apply -f testpod.yaml
    
```

## Troubleshooting

*   **Pod Not Created**: Check the webhook server

