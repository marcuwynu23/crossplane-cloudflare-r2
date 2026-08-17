# crossplane-cloudflare-r2

This Crossplane project provisions a Cloudflare R2 object storage bucket using the Upbound Cloudflare R2 provider (`provider-cloudflare-r2`).

## Architecture

### Flowchart
```mermaid
graph TD
    A[User] -->|kubectl apply claim| B(Crossplane)
    B -->|Reconcile Composite| C[Cloudflare R2 Provider]
    C -->|Auth via ProviderConfig| D{Cloudflare API}
    D -->|Create| E[R2 Bucket]
    E -->|Readiness| C
    C -->|status| B
    B -->|bucket name, ID| A
```

### Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant X as Crossplane
    participant P as Cloudflare R2 Provider
    participant API as Cloudflare API
    participant B as R2 Bucket

    U->>X: kubectl apply -f claim.yaml
    X->>P: Create Composite (XRD + Composition)
    P->>API: Authenticate using ProviderConfig secret
    P->>API: Create R2 Bucket
    API->>B: Provision Bucket
    B-->>API: Bucket Ready
    API-->>P: Resources Provisioned
    P-->>X: Resources Ready (status.atProvider)
    X-->>U: Outputs (Bucket Name, ID)
```

## Prerequisites
1.  **A Kubernetes cluster** with **Crossplane** installed (v1.14 or newer).
    ```bash
    # Add the Crossplane Helm repository
    helm repo add crossplane-stable https://charts.crossplane.io/stable
    helm repo update

    # Install Crossplane
    helm install crossplane crossplane-stable/crossplane --namespace crossplane-system --create-namespace
    ```
2.  **kubectl** [configured](https://kubernetes.io/docs/tasks/tools/) to talk to your cluster.
3.  **A Cloudflare API token** with the `R2 - Edit` permission for your account.
4.  **Your Cloudflare account ID** (available in the Cloudflare dashboard sidebar).

## Setup & Deployment

1.  **Create the Cloudflare credentials secret** in the cluster:
    ```bash
    # The ProviderConfig consumes a JSON value {"api_token": "..."}
    CREDS=$(printf '{"api_token":"YOUR_CLOUDFLARE_API_TOKEN"}' | base64 -w0)

    # Create the secret consumed by the ProviderConfig
    kubectl create secret generic cloudflare-creds \
      --namespace crossplane-system \
      --from-literal=credentials="$CREDS"
    ```
    > Alternatively, edit `provider/credentials-secret.yaml` with the base64-encoded JSON and run `kubectl apply -f provider/credentials-secret.yaml`.

2.  **Install the Cloudflare R2 Provider**:
    ```bash
    kubectl apply -f provider/provider.yaml

    # Wait until the provider is healthy
    kubectl wait --for=condition=Healthy provider/wildbitca-provider-cloudflare-r2 --timeout=300s
    ```

3.  **Configure the ProviderConfig**:
    ```bash
    kubectl apply -f provider/provider-config.yaml
    ```

4.  **Deploy the Composition** (XRD + Composition):
    ```bash
    kubectl apply -f composition/xrd.yaml
    kubectl apply -f composition/composition.yaml
    ```

5.  **Create a claim**:
    ```yaml
    apiVersion: r2.cloudflare.example.org/v1alpha1
    kind: R2BucketClaim
    metadata:
      name: my-bucket
      namespace: default
    spec:
      accountId: your-account-id
      bucketName: my-r2-bucket
      location: ""
      jurisdiction: ""
      storageClass: ""
    ```
    > Edit `composition/claim.yaml` first and replace the `ACCOUNT_ID`, `CLAIM_NAME`,
    > `CLAIM_NAMESPACE`, `BUCKET_NAME`, `LOCATION`, `JURISDICTION` and
    > `STORAGE_CLASS` placeholders (or use the example above), then apply it:
    ```bash
    kubectl apply -f composition/claim.yaml
    ```

6.  **Outputs**:
    Wait for the claim to become `Ready` and read the outputs from the claim status:
    ```bash
    kubectl wait --for=condition=Ready \
      r2bucketclaims.r2.cloudflare.example.org/my-bucket \
      --namespace default --timeout=300s

    kubectl get r2bucketclaims.r2.cloudflare.example.org/my-bucket \
      --namespace default \
      -o jsonpath='Bucket Name: {.status.bucketName}{"\n"}Bucket ID: {.status.bucketId}{"\n"}'
    ```

### Alternative: Direct Managed Resources

Prefer not to use Compositions? Apply the managed resource directly (no XRD/Composition needed). `examples/r2-bucket.yaml` ships a `Bucket`:

```bash
kubectl apply -f examples/r2-bucket.yaml   # edit it first (account + name)
```

## Usage as a Composition

Reference this project as a Crossplane Composition in your own cluster. Since this repo ships the XRD and Composition, any cluster where the Cloudflare R2 provider is installed can consume the claim directly:

```yaml
apiVersion: r2.cloudflare.example.org/v1alpha1
kind: R2BucketClaim
metadata:
  name: my-bucket
  namespace: my-app
spec:
  accountId: my-account-id
  bucketName: my-r2-bucket
```

Then read the bucket name from the claim status, for example:

```bash
kubectl get r2bucketclaims.r2.cloudflare.example.org/my-bucket \
  --namespace my-app \
  -o jsonpath='{.status.bucketName}'
```

## Parameters

| Parameter | Description | Type | Default |
|-----------|-------------|------|---------|
| `accountId` | Cloudflare account ID | `string` | (required) |
| `bucketName` | Name of the R2 bucket (3-64 characters) | `string` | (required) |
| `location` | Location hint (`wnam`, `enam`, `weur`, `eeur`, `apac`, `oc`) | `string` | `""` |
| `jurisdiction` | Jurisdiction (`default`, `eu`, `fedramp`) | `string` | `""` |
| `storageClass` | Storage class (`Standard`, `InfrequentAccess`) | `string` | `""` |

## Outputs

| Output | Description |
|--------|-------------|
| `bucketName` | Name of the created R2 bucket |
| `bucketId` | ID of the created R2 bucket |

## Resources Created

- `Provider` – `wildbitca/provider-cloudflare-r2` Crossplane provider package
- `ProviderConfig` – `cloudflare-provider-config` (Cloudflare API token credentials)
- `CompositeResourceDefinition` – `r2buckets.r2.cloudflare.example.org`
- `Composition` – `r2buckets.r2.cloudflare.example.org`
- `Bucket` – `r2.upjet-cloudflare.m.upbound.io/v1alpha1` managed resource (R2 bucket)

## CI/CD Setup (GitHub Actions)

### Prerequisites
1.  **Install Crossplane** on a cluster reachable from GitHub Actions.
2.  **Create a Cloudflare API token** with the `R2 - Edit` permission.

3.  **Add GitHub secrets**:

    | Secret Name | Value |
    |---|---|
    | `CLOUDFLARE_API_TOKEN` | Cloudflare API token from step 2 |
    | `KUBECONFIG` | Base64-encoded kubeconfig of the Crossplane cluster (`kubectl config view --minify --raw \| base64 -w0`) |

4.  **Run the workflow**:
    - **Apply**: Go to Actions → **CD - Cloudflare R2 (Apply)** → fill in all inputs
    - **Destroy**: Go to Actions → **CD - Cloudflare R2 (Destroy)** → fill in the claim name/namespace

## Destroy

To delete the bucket:

```bash
# Delete the claim -> deletes the composite and the managed resources
kubectl delete r2bucketclaims.r2.cloudflare.example.org/my-bucket \
  --namespace default

# Optional: uninstall the provider and its credentials
kubectl delete -f provider/provider.yaml
kubectl delete -f provider/provider-config.yaml
kubectl delete secret cloudflare-creds --namespace crossplane-system
```
