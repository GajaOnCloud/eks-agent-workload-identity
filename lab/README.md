# Companion lab: Authenticate an EKS pod to agentgateway

**Preview configuration, December 2026.** The following commands build the example in *Beyond IAM Roles: Verifiable Identity for AI Agents on EKS*. Start with an existing test cluster and gateway. The lab adds a dedicated service account (`release-agent`), a Python caller pod (`identity-caller`), and an echo backend. The backend returns a constant response at `GET /identity-check`; it does not perform a release or call a model. Run the sections in order in the same Bash shell, stopping on errors.

### 1. Check prerequisites before creating resources

Use a disposable, **single-account** commercial-region EKS environment. As of the announcement, the EKS preview excludes Bahrain and UAE; the preview also does not support a cross-account role assumption through this workload identity path. AWS states there is no incremental EKS charge for the feature during preview. Cluster, compute and other AWS charges still apply. The JWT path below requires **no AWS Private CA**.

For managed or self-managed Linux nodes, use a supported EKS-optimized AL2023 or Bottlerocket AMI (Amazon Linux 2 is not supported) and a compatible Pod Identity Agent add-on at **`v1.5.0-eksbuild.3` or later**. Auto Mode is different: its agent is built in, and AWS requires the November 18, 2026 AMI or later; skip the add-on installation for those nodes. For private endpoints, check private DNS for regional STS and EKS Auth. AWS specifies an IMDS hop limit of `1` so pods cannot fall back to the node role. Coordinate changes to a shared node pool rather than changing metadata settings during an application test.

You need a current AWS CLI v2, `kubectl`, Bash, `curl`, `jq`, and permission to manage the test resources. Besides the usual permissions to create IAM roles, role policies and EKS add-ons, the person running the lab needs `iam:CreateWorkloadIdentityProvider`, `iam:CreateWorkloadIdentityTemplate` and `iam:PutWorkloadIdentityTemplateAttestationPolicy` (only if you create the provider and template), plus `eks:CreatePodIdentityAssociation`, `iam:GetRole` and `iam:PassRole` on the pod role, `iam:PassWorkloadIdentityTemplate`, `iam:GetWorkloadIdentityTemplate`, `iam:GetWorkloadIdentityTemplateAttestationPolicy` and `iam:GetWorkloadIdentityProvider` to create the Pod Identity association. This example assumes an installed Gateway API and agentgateway controller, a test namespace containing a Gateway with an HTTP listener that accepts `identity.test`, and permission to deploy a harmless backend in that namespace. Set these **illustrative values** for your environment:

```bash
export AWS_PROFILE=lab AWS_REGION=us-east-1 AWS_PAGER=''
CLUSTER=example-cluster
CTX=example-context
NS=gateway-lab
GW=agentgateway-proxy          # Gateway name
GW_SERVICE=agentgateway-proxy  # Service exposing its HTTP listener on port 80
SA=release-agent
AUD=agent-gateway
kube() { kubectl --context "$CTX" -n "$NS" "$@"; }
aws sts get-caller-identity
kube get gateway "$GW"
kube get service "$GW_SERVICE"
aws eks create-pod-identity-association --generate-cli-skeleton input | grep workloadIdentityConfig
```

The skeleton command only prints local schema. If it reports `Invalid choice` or lacks the field, run `type -a aws` and upgrade the executable your shell actually uses. No IAM policy change can fix an outdated CLI parser. Record the original add-on configuration, IAM policies and associations before changing anything. Use new names if a resource in this lab already exists.

### 2. Establish the issuer and identity

In **IAM → Agent and workload identity → Create provider**, choose SPIFFE, account scope, and an Amazon EKS template with the default identity path. Use a provider and template dedicated to the lab, or have the owner identify a suitable existing pair. Copy their ARNs from IAM. Do not copy the Kubernetes OIDC provider ARN.

To create them with the CLI instead (the trust domain can't be changed later and must differ from any other provider's in the account):

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
PROVIDER_ARN=$(aws iam create-workload-identity-provider --resource-scope ACCOUNT \
  --provider-name release-lab --scheme SPIFFE \
  --workload-identity-domain "release-lab.$ACCOUNT_ID.aws.internal" --query Arn --output text)
TEMPLATE_ARN=$(aws iam create-workload-identity-template --query Arn --output text \
  --template-definition "$(jq -cn --arg p "$PROVIDER_ARN" '{
    TemplateDefinitionArn: "arn:aws:iam::aws:workload-identity-template-definition/eks.amazonaws.com/account-provider-default:1",
    ReplacementValues: {Name: {Values: ["eks-release-lab"]}, WorkloadIdentityProviderArn: {Values: [$p]}}}')")
echo "$PROVIDER_ARN"; echo "$TEMPLATE_ARN"
```

If you used the CLI, skip the two placeholder assignments in the next block.

```bash
PROVIDER_ARN='replace-with-workload-identity-provider-arn'
TEMPLATE_ARN='replace-with-eks-workload-identity-template-arn'
PROVIDER=$(aws iam get-workload-identity-provider \
  --workload-identity-provider-arn "$PROVIDER_ARN" --output json)
ISSUER=$(jq -er '.OutboundSigners.OidcIssuerUri' <<<"$PROVIDER")
DOMAIN=$(jq -er '.WorkloadIdentityDomain' <<<"$PROVIDER")
SUB="spiffe://$DOMAIN/$AWS_REGION/eks/$CLUSTER/ns/$NS/sa/$SA"
aws iam get-workload-identity-template --workload-identity-template-arn "$TEMPLATE_ARN" \
  --query '{provider:WorkloadIdentityProviderArn,path:PathPattern}'
```

Verify the template belongs to that provider and renders the path used for `SUB`. Custom and organization templates can have different paths. Derive the authorized subject from configuration, **not** from whatever token a caller presents.

Two IAM roles are involved. Mixing them up is an easy way to overprivilege every node:

| Role | What it needs for this test |
|---|---|
| **Worker node role** | Standard Pod Identity permissions including `eks-auth:AssumeRoleForPodIdentity`, plus `sts:GetTrustBundles` on `*`. If the latter is missing, have the node owner add only that action; it has no resource-level scope. |
| **Dedicated caller pod role** | Trust `pods.eks.amazonaws.com` for `sts:AssumeRole`, `sts:TagSession`, and `sts:SetContext`. Restrict trust using EKS cluster ARN, namespace and service-account request tags. For the JWT-only path, allow `sts:GetWebIdentityToken` for the expected origin identity and `sts:GetTrustBundles`. No S3 access, X.509 signing, or administrator policy is needed. |

Have the cluster owner confirm the node permissions above. Read the [EKS prerequisite policies](https://docs.aws.amazon.com/eks/latest/userguide/pod-identity-workload-identity.html#pod-id-wi-prereqs) and the [EKS role-trust example](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-role.html). Create a **new, lab-only pod role**. The trust policy limits which cluster, namespace and service account can assume it; leave Pod Identity session tags enabled.

```bash
ROLE_NAME=ReleaseAgentIdentityLab
CLUSTER_ARN=$(aws eks describe-cluster --name "$CLUSTER" --query cluster.arn --output text)
TRUST=$(jq -n --arg cluster "$CLUSTER_ARN" --arg ns "$NS" --arg sa "$SA" '{
  Version:"2012-10-17",Statement:[{Effect:"Allow",
    Principal:{Service:"pods.eks.amazonaws.com"},Action:["sts:AssumeRole","sts:TagSession","sts:SetContext"],
    Condition:{StringEquals:{"aws:RequestTag/eks-cluster-arn":$cluster,
      "aws:RequestTag/kubernetes-namespace":$ns,"aws:RequestTag/kubernetes-service-account":$sa}}}]}')
POD_ROLE_ARN=$(aws iam create-role --role-name "$ROLE_NAME" \
  --assume-role-policy-document "$TRUST" --query Role.Arn --output text)
```

Only continue if role creation succeeded. Grant the JWT permission to this role, not the worker role. The `Issuer` IAM condition uses a **provider ARN**; the gateway's JWT `issuer` field uses an **HTTPS URL**.

```bash
POLICY=$(jq -n --arg sub "$SUB" --arg issuer "$PROVIDER_ARN" '{
  Version:"2012-10-17",Statement:[
    {Effect:"Allow",Action:"sts:GetWebIdentityToken",Resource:"*",
     Condition:{StringEquals:{"aws:OriginIdentity/Subject":$sub,"aws:OriginIdentity/Issuer":$issuer}}},
    {Effect:"Allow",Action:"sts:GetTrustBundles",Resource:"*"}]}')
aws iam put-role-policy --role-name "${POD_ROLE_ARN##*/}" \
  --policy-name LabMintJwtSvid --policy-document "$POLICY"
```

### 3. Install the agent and check the socket driver

For **non-Auto-Mode** nodes, select a compatible version returned for your control plane:

```bash
ADDON=eks-pod-identity-agent
K8S_VERSION=$(aws eks describe-cluster --name "$CLUSTER" --query cluster.version --output text)
aws eks describe-addon-versions --addon-name "$ADDON" --kubernetes-version "$K8S_VERSION" \
  --query 'addons[0].addonVersions[].addonVersion' --output text
```

For a **new** installation only, set `VERSION` to a compatible release at or above the minimum:

```bash
VERSION=v1.5.0-eksbuild.3  # example; confirm it appears in the preceding output
aws eks create-addon --cluster-name "$CLUSTER" --addon-name "$ADDON" \
  --addon-version "$VERSION" --configuration-values '{"workloadIdentity":{"enabled":true}}'
aws eks wait addon-active --cluster-name "$CLUSTER" --addon-name "$ADDON"
kubectl --context "$CTX" get csidriver spiffe.csi.eks.amazonaws.com
kubectl --context "$CTX" get csinodes -o 'custom-columns=NODE:.metadata.name,DRIVERS:.spec.drivers[*].name'
```

**Existing compatible add-on instead:** don't reinstall it. Save its version and overrides, review them with the cluster owner, and merge the new field. If it is older than the minimum, plan a compatible add-on upgrade before enabling this feature.

```bash
aws eks describe-addon --cluster-name "$CLUSTER" --addon-name "$ADDON" \
  --query 'addon.{version:addonVersion,config:configurationValues}'
PRIOR=$(aws eks describe-addon --cluster-name "$CLUSTER" --addon-name "$ADDON" \
  --query addon.configurationValues --output text)
if [ "$PRIOR" = None ]; then PRIOR='{}'; fi
# Keep a copy of PRIOR for rollback. This merge assumes existing overrides are JSON.
UPDATED=$(jq -ce '.workloadIdentity.enabled=true' <<<"$PRIOR")
aws eks update-addon --cluster-name "$CLUSTER" --addon-name "$ADDON" \
  --configuration-values "${UPDATED:?Review existing configuration before updating}"
aws eks wait addon-active --cluster-name "$CLUSTER" --addon-name "$ADDON"
kubectl --context "$CTX" get csidriver spiffe.csi.eks.amazonaws.com
```

The worker hosting the caller must list `spiffe.csi.eks.amazonaws.com` in its `CSINode` drivers. The original lab's add-on was `ACTIVE` and its pods were Ready, but a caller remained in `ContainerCreating` because kubelet could not mount `eks-workload-identity-socket`. The Python interpreter had never started.

### 4. Associate the service account, then create the pod

```bash
kube create serviceaccount "$SA"
aws eks create-pod-identity-association --cluster-name "$CLUSTER" \
  --namespace "$NS" --service-account "$SA" --role-arn "$POD_ROLE_ARN" \
  --workload-identity-config "enabled=true,providerArn=$PROVIDER_ARN,templateArn=$TEMPLATE_ARN" \
  --query 'association.{id:associationId,identity:workloadIdentityConfig}'
```

Record the association ID for cleanup and confirm `enabled: true`. This step assumes a new service account and association. An existing workload needs a new pod **after** enabling the association; restarting the gateway does not inject a socket into the caller.

```bash
kube apply -f - <<YAML
apiVersion: v1
kind: Pod
metadata: {name: identity-caller}
spec:
  serviceAccountName: "$SA"
  containers:
    - name: python
      image: python:3.13-slim
      command: ["sleep", "86400"]
      resources:
        requests: {cpu: 50m, memory: 128Mi}
        limits: {cpu: 500m, memory: 256Mi}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: identity-echo}
spec:
  replicas: 1
  selector: {matchLabels: {app: identity-echo}}
  template:
    metadata: {labels: {app: identity-echo}}
    spec:
      automountServiceAccountToken: false
      containers:
        - name: echo
          image: hashicorp/http-echo:1.0.0
          args: ["-listen=:5678", "-text=identity-ok"]
          resources:
            requests: {cpu: 10m, memory: 16Mi}
            limits: {cpu: 100m, memory: 64Mi}
---
apiVersion: v1
kind: Service
metadata: {name: identity-echo}
spec:
  selector: {app: identity-echo}
  ports: [{name: http, port: 80, targetPort: 5678}]
YAML
kube wait --for=condition=Ready pod/identity-caller --timeout=5m
kube rollout status deployment/identity-echo
kube exec identity-caller -- test -S /var/run/secrets/pods.eks.amazonaws.com/workloadidentity/agent.sock
```

If the wait expires, **keep the pod** and use `kube describe pod identity-caller`. `kubectl run -i --rm` can delete the evidence when the client times out. A resource-policy warning and a `FailedMount` event can appear together: check which one actually stopped the container.

The manifest has no label or volume for the socket. In our test, EKS added the `eks-workload-identity-socket` volume itself once the association had workload identity enabled. Some EKS guides mention a "pod-identity opt-in label" without naming it; if your pod gets no socket, check the current EKS documentation.

### 5. Tell the gateway exactly what to trust

The lab uses a snapshot of the provider's **public** signing keys to keep the example independent of gateway egress configuration. Retrieve discovery metadata from the trusted issuer, not from an unverified caller-provided URL:

```bash
JWKS_URI=$(curl -fsS "$ISSUER/.well-known/openid-configuration" |
  jq -er --arg iss "$ISSUER" 'select(.issuer==$iss) | .jwks_uri | select(startswith("https://"))')
JWKS=$(curl -fsS "${JWKS_URI:?issuer discovery failed}" | jq -ce 'select(.keys | length > 0)')
kube apply -f - <<YAML
apiVersion: agentgateway.dev/v1alpha1
kind: AgentgatewayPolicy
metadata: {name: identity-lab}
spec:
  targetRefs:
    - {group: gateway.networking.k8s.io, kind: HTTPRoute, name: identity-lab}
  traffic:
    jwtAuthentication:
      mode: Strict
      providers:
        - issuer: "$ISSUER"
          audiences: ["$AUD"]
          jwks:
            inline: |
              ${JWKS:?No public keys retrieved}
    authorization:
      action: Allow
      policy:
        matchExpressions:
          - 'jwt.sub == "$SUB"'
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: {name: identity-lab}
spec:
  parentRefs: [{name: "$GW"}]
  hostnames: ["identity.test"]
  rules:
    - matches: [{path: {type: Exact, value: /identity-check}}]
      backendRefs: [{name: identity-echo, port: 80}]
YAML
kube get httproute identity-lab -o json | jq '.status.parents[]?.conditions'
kube get agentgatewaypolicy identity-lab -o json | jq '.status'
```

Wait for route `Accepted=True`, `ResolvedRefs=True`, and policy acceptance. Authentication answers “who signed this token and is it for me?” The subject rule answers “may **this** caller use this route?” Skipping the latter changes the experiment: a valid token from another workload under the same issuer could pass authentication.

### 6. Run the Python test

The test uses the [Python SPIFFE client](https://pypi.org/project/spiffe/0.4.0/), not `boto3`. Within a real app, bake the dependency into the image and reuse a `WorkloadApiClient`. Here we install it into the disposable pod and print HTTP status, never the token.

```bash
kube exec identity-caller -- python -m pip install --quiet --target /tmp/lab-spiffe 'spiffe==0.4.0'
kube exec -i identity-caller -- env \
  PYTHONPATH=/tmp/lab-spiffe \
  SPIFFE_ENDPOINT_SOCKET=unix:///var/run/secrets/pods.eks.amazonaws.com/workloadidentity/agent.sock \
  GATEWAY="$GW_SERVICE.$NS.svc" AUD="$AUD" python - <<'PY'
import os
from http.client import HTTPConnection
from spiffe import WorkloadApiClient

def check(label, expected, token=None):
    headers = {"Host": "identity.test"}
    if token is not None:
        headers["Authorization"] = f"Bearer {token}"
    conn = HTTPConnection(os.environ["GATEWAY"], 80, timeout=10)
    try:
        conn.request("GET", "/identity-check", headers=headers)
        status = conn.getresponse().status
    finally:
        conn.close()
    print(f"{label}: {status} (expected {expected})", flush=True)
    if status != expected:
        raise SystemExit("Unexpected result; stop and inspect the route and policy.")

check("No token", 401)
with WorkloadApiClient(default_timeout=10.0) as client:
    wrong = client.fetch_jwt_svid(audience={"other-service"})
    check("Wrong audience", 401, wrong.token)
    svid = client.fetch_jwt_svid(audience={os.environ["AUD"]})
    print("Caller:", svid.spiffe_id)
    check("Authorized caller", 200, svid.token)
PY
```

In the original two-call run, the gateway logged `401` with `reason=JwtAuth` and “no bearer token found,” then `200` with the expected `jwt.sub` and backend endpoint. The **wrong-audience request is an additional negative control** in this generic walkthrough; `401` is its expected result. If the first call returns `200`, stop before sending a real token. A `404` points first to the host, listener or route. For `403` with a valid token, compare its SPIFFE ID with the allowed subject.

No signing-key fetch in the access log? That's correct here: **the workstation** fetched the keys and embedded them in the policy. Before production, use [remote JWKS with verified HTTPS and key rotation](https://agentgateway.dev/docs/kubernetes/latest/documentation/security/extauth/jwt/setup/), switch the client-to-gateway connection to HTTPS, and prevent callers from bypassing the gateway to reach the backend directly. The EKS agent caches JWT-SVIDs per audience; two successful fetches do not have to produce different token strings.

### 7. Clean up from the application outwards

Remove the route **before** its authentication policy. The following assumes all named Kubernetes resources and the association were created solely for this lab:

```bash
kube delete httproute identity-lab
kube delete agentgatewaypolicy identity-lab
kube delete pod identity-caller
kube delete service/identity-echo deployment/identity-echo
ID=$(aws eks list-pod-identity-associations --cluster-name "$CLUSTER" \
  --namespace "$NS" --service-account "$SA" --query 'associations[0].associationId' --output text)
aws eks describe-pod-identity-association --cluster-name "$CLUSTER" --association-id "$ID"
# Confirm the role, namespace, service account and ID before deleting:
aws eks delete-pod-identity-association --cluster-name "$CLUSTER" --association-id "$ID"
kube delete serviceaccount "$SA"
```

If the role was created in step 2 and nothing else uses it:

```bash
aws iam delete-role-policy --role-name "$ROLE_NAME" --policy-name LabMintJwtSvid
aws iam delete-role --role-name "$ROLE_NAME"
```

For a lab-only provider, list its templates and delete only confirmed lab-owned ones. If the provider is shared, keep it. For a provider with just the one lab template and no X.509 signers:

```bash
aws iam list-workload-identity-templates --workload-identity-provider-arn "$PROVIDER_ARN" \
  --query 'WorkloadIdentityTemplates[].[Name,Arn]' --output table
aws iam delete-workload-identity-template --workload-identity-template-arn "$TEMPLATE_ARN"
# Only when empty: other templates, including default AgentCore templates, prevent deletion.
TASK=$(aws iam delete-workload-identity-provider --workload-identity-provider-arn "$PROVIDER_ARN" \
  --query DeletionTaskId --output text)
aws iam get-workload-identity-provider-deletion-status --deletion-task-id "$TASK"
```

Removing an association does not retroactively revoke issued credentials. For an existing add-on, restore its recorded overrides with `update-addon` only after confirming nobody else relies on the new setting. For an add-on installed solely for this demo, check all Pod Identity consumers first, then use `aws eks delete-addon --cluster-name "$CLUSTER" --addon-name "$ADDON"`. Only remove a lab-created node-role grant if no other nodes or clusters using the role need it. Keep the gateway, namespace, worker role and cluster.
