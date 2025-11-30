# Pulling images from registry during deployment

During application deployment in a Kubernetes cluster, it's common for container images to need to be pulled from a container registry.
In OKE (Oracle Kubernetes Engine), these images typically come from Oracle Cloud Infrastructure Registry (OCIR).

For this process to work correctly, two main steps must be followed:

### 🔑 Step 1: Create a Docker Registry Secret

- Use the kubectl create secret command to create a secret with OCI credentials.
- This secret will store the authentication data needed to access OCIR.

Simplified command example:

```bash
kubectl create secret docker-registry ocirsecret \
  --docker-server=phx.ocir.io \
  --docker-username='<tenancy-namespace>/<oci-username>' \
  --docker-password='<oci-auth-token>' \
  --docker-email='<email>'
```

📌 Where:

- phx.ocir.io → OCIR server name (here, phx is the Phoenix region).
- tenancy-namespace → Object Storage namespace of your tenancy (can be a random code or the tenancy name in lowercase in older accounts).
- oci-username → OCI user used for authentication.
- oci-auth-token → authentication token generated in the OCI console. (Note: if there are special characters, put them in single quotes ' ').
- email → email address associated with the account.

### 🔑 Step 2: Configure the Application Manifest

In the application manifest file (usually deployment.yaml or podspec), you need to:

1. Define the image in the container:
   - Specify the image name and repository location in OCIR.
   - Add parameters like imagePullPolicy and ports.

Example:

```yaml
containers:
  - name: minha-aplicacao
    image: phx.ocir.io/<tenancy-namespace>/meu-repositorio/minha-imagem:latest
    imagePullPolicy: IfNotPresent
    ports:
      - containerPort: 8080
```

2. Reference the secret created for authentication:

```yaml
imagePullSecrets:
  - name: ocirsecret
```





