Welcome to the sbom-admissioncontroller wiki!

To deploy Syft within a Kubernetes admission controller for automatic SBOM generation, here’s a step-by-step guide. This includes setting up the webhook server, configuring it as an admission controller, and running Syft to create SBOMs for container images at the time of deployment.

Prerequisites

	1.	Kubernetes Cluster: Ensure you have a Kubernetes cluster running.
	2.	Syft: Install Syft on the container used in the admission controller, as this will be invoked to generate SBOMs.
	3.	Cert Manager (optional but recommended): Use it for TLS certificates, or create your own.

Steps to Deploy Syft with Kubernetes Admission Controller

1. Write the Webhook Server

We’ll use a simple Python server that:
	•	Receives Kubernetes admission requests.
	•	Extracts the image name.
	•	Runs Syft to generate an SBOM.
	•	Allows the request or rejects it based on your policies (optional).

Here’s an example using Flask:

`from flask import Flask, request, jsonify
import subprocess
import tempfile
import json

app = Flask(__name__)

def generate_sbom(image_name):
    with tempfile.NamedTemporaryFile(delete=False) as sbom_file:
        sbom_file_name = sbom_file.name

    # Run Syft to generate SBOM
    subprocess.run(["syft", image_name, "-o", "json", "--file", sbom_file_name])

    # Load SBOM data
    with open(sbom_file_name, "r") as file:
        sbom_data = json.load(file)

    return sbom_data

@app.route("/validate", methods=["POST"])
def validate_pod():
    request_data = request.get_json()

    # Capture the UID from the admission request
    uid = request_data["request"]["uid"]

    # Extract image details from the Pod spec
    image = request_data["request"]["object"]["spec"]["containers"][0]["image"]

    # Prepare the AdmissionReview response
    try:
        sbom = generate_sbom(image)
        # Create an allowed AdmissionReview response with SBOM data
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
        # Handle errors by denying the request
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
    app.run(host="0.0.0.0", port=443, ssl_context=("/certs/tls.crt", "/certs/tls.key"))`
``

Explanation

	•	apiVersion and kind: The response now includes apiVersion: admission.k8s.io/v1 and kind: AdmissionReview, matching what Kubernetes expects.
	•	Response Structure: The response is encapsulated within an AdmissionReview object, with response containing uid, allowed, and status.

Re-deploy the Webhook

After making these changes, rebuild your Docker image, push it to your registry, and restart the deployment in Kubernetes:

`docker build -t <your-docker-registry>/syft-admission-webhook:latest .
docker push <your-docker-registry>/syft-admission-webhook:latest
kubectl rollout restart deployment syft-admission-webhook -n default`

