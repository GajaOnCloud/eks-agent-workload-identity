# Inside the IAM issuer: from a Kubernetes service account to a signed JWT

*Companion to Beyond IAM Roles: Verifiable Identity for AI Agents on EKS ([repository home](../README.md)). [Open the animated version](https://gajaoncloud.github.io/eks-agent-workload-identity/#issuer).*

---

The main post showed a gateway accepting a token and logging the caller's SPIFFE ID. This chapter explains what happens before that token exists: who decides the name, who signs it, and how a verifier that has never talked to your cluster can trust it.

The design separates four responsibilities:

| Component | Responsibility | Holds a secret? |
|---|---|---|
| **IAM provider** | Owns the trust domain and the signing keys | Yes — AWS-managed private keys |
| **Template** | Decides *whether* a workload gets an identity and *what* it is called | No |
| **Amazon EKS** | Proves facts about the pod (attestation) | No |
| **Verifier** (gateway, API, SaaS) | Checks the signature with public keys, then applies its own rule | No |

The pod never holds signing material, and the verifier never needs any.

## 1. The provider: trust domain and signer

A workload identity provider is an IAM resource, scoped to one account or to an AWS Organization. It does two jobs:

- **Establishes the trust domain**, the authority part of every SPIFFE ID it issues. If you don't have a domain, the IAM console offers `<account-id>.aws.internal` for an account-level provider (`<organization-id>.aws.internal` for an organization). A second provider in the same account needs its own domain, such as `release-lab.111122223333.aws.internal`, or one you own, such as `acme.prod`. You can't change it later, and you don't have to prove that you own it.
- **Signs credentials.** For JWT-SVIDs, IAM creates two signing keys with the provider, one for ES384 and one for RS256, so tokens can be issued immediately. For X.509-SVIDs, you attach an AWS Private CA.

A provider exposes three identifiers. Each belongs in a different place:

| Identifier | Form | Used in |
|---|---|---|
| Provider ARN | `arn:aws:iam::<account>:workload-identity-provider/<name>` | Pod Identity association; IAM condition `aws:OriginIdentity/Issuer` |
| Trust domain | `<account-id>.aws.internal` (console default) or a domain you choose | Authority of the SPIFFE ID (`sub`) |
| OIDC issuer URL | `https://<issuer-id>.workloads.tokens.sts.global.api.aws` | JWT `iss` claim; the verifier's trusted issuer |

Read the last two from the provider (`WorkloadIdentityDomain` and `OutboundSigners.OidcIssuerUri`). The issuer URL is not the EKS cluster's Kubernetes OIDC issuer, which signs Kubernetes service-account tokens, not workload identities.

## 2. The template: attestation policy and path pattern

A template has two parts.

**The attestation policy** decides *whether* a workload receives an identity. It can test any fact EKS attests: cluster name, cluster ARN, namespace, service account, pod name, pod UID, and node name. A workload that doesn't match receives no identity.

**The path pattern** decides *what* the identity is called. The default EKS pattern, written by the AWS-owned template definition, is:

```text
{aws:RequestedRegion}/eks/{aws:WorkloadAttestation/aws/eks/ClusterName}/ns/{aws:WorkloadAttestation/aws/eks/Namespace}/sa/{aws:WorkloadAttestation/aws/eks/ServiceAccount}
```

Combined with the trust domain, a pod in cluster `demo-cluster`, namespace `gateway-lab`, using service account `release-agent` becomes:

```text
spiffe://release-lab.111122223333.aws.internal/us-east-1/eks/demo-cluster/ns/gateway-lab/sa/release-agent
```

Other template shapes exist:

- **Organization-scoped default**: adds the account ID to the path so names stay unique across accounts, for example `spiffe://acme.prod/111122223333/us-west-2/eks/...`.
- **Mesh template**: keeps the Kubernetes-style `ns/<namespace>/sa/<service-account>` path that Istio and Envoy expect, with the cluster in the trust domain.
- **Custom template** (IAM console, CLI, or CloudFormation): can include pod name, pod UID, or node name. The cluster ARN is available to the attestation policy but not the path.

Two consequences matter for authorization. First, with any service-account-based pattern, **every pod running under that service account gets the same identity**. Give each agent its own service account and control who can create pods with it. Second, identities built from pod name or UID **change when pods are replaced**, so an exact-match rule breaks on the next rollout; pod names are stable only in StatefulSets. Third, **identifiers aren't reserved**: a workload that presents the same facts later, for example after a namespace and service account are deleted and recreated, receives the same identifier and the same access. Identifiers are also case-sensitive everywhere, including in policies and CloudTrail.

The **Pod Identity association** ties it together: it links a namespace and service account to an IAM role, a provider, and a template. It doesn't generate any token in advance. Workload identity is applied when a pod is created.

## 3. Issuance: attestation, role session, and signature

When the workload needs its identity, the Pod Identity Agent on its node has EKS attest the pod. EKS supplies the facts; AWS evaluates them against the template's attestation policy, renders the SPIFFE ID, and attaches it to the pod's IAM role session. That is why the pod role's trust policy needs `sts:SetContext`.

From there, the identity travels in three forms:

- **Decorated SigV4.** The pod's ordinary AWS SDK credentials now carry the identity. IAM policies can match `aws:OriginIdentity/Subject`, and CloudTrail records the identity in `userIdentity.onBehalfOf`. No code change.
- **X.509-SVID.** A certificate for mutual TLS, from the Workload API socket.
- **JWT-SVID.** A signed token for application-layer authentication.

A JWT-SVID can be obtained two ways:

| Path | How | Token behavior | Use for |
|---|---|---|---|
| SPIFFE Workload API | SPIFFE library talks to the Unix socket `/var/run/secrets/pods.eks.amazonaws.com/workloadidentity/agent.sock` | Agent caches one token per audience and renews it before expiry | Gateways and services that validate JWT-SVIDs (our test) |
| AWS STS | `GetWebIdentityToken` through the AWS SDK, with `TokenType=JWT_SVID`, an audience, and `RS256` or `ES384` | New token on every call | Identity providers and SaaS that accept each token only once |

Both require the pod role to allow `sts:GetWebIdentityToken`. Either way, AWS signs the token with the provider's private key and the pod only receives the result.

Lifetimes differ by path. A JWT-SVID from the Pod Identity Agent lasts a fixed 1 hour, and because it's cached, it can have been issued up to an hour before you receive it. From STS, you choose 60 to 3,600 seconds, never longer than the remaining role session. An X.509-SVID lasts 12 hours by default, configurable from 1 to 12.

A decoded JWT-SVID looks like this:

```json
{
  "header":  { "alg": "RS256", "kid": "<signing key id>" },
  "payload": {
    "iss": "https://<issuer-id>.workloads.tokens.sts.global.api.aws",
    "sub": "spiffe://release-lab.111122223333.aws.internal/us-east-1/eks/demo-cluster/ns/gateway-lab/sa/release-agent",
    "aud": "agent-gateway",
    "iat": 1796300000,
    "exp": 1796303600,
    "jti": "<unique token id>"
  }
}
```

Cluster, namespace, and service account are not separate claims; they appear only inside `sub`. The token is signed, not encrypted. Anyone holding it can present it until `exp`, so send it only over HTTPS and never log it. `jti` is unique per token, which lets a verifier detect replays and lets you trace a specific token through logs.

## 4. Verification: public keys, then policy

The provider publishes its **public** verification keys through standard OIDC discovery. A verifier needs only the issuer URL:

```bash
ISSUER=$(aws iam get-workload-identity-provider \
  --workload-identity-provider-arn "$PROVIDER_ARN" \
  --query OutboundSigners.OidcIssuerUri --output text)

curl -fsS "$ISSUER/.well-known/openid-configuration" | jq '{issuer, jwks_uri}'
curl -fsS "$(curl -fsS "$ISSUER/.well-known/openid-configuration" | jq -r .jwks_uri)" \
  | jq '.keys[] | {kid, kty, alg, use}'
```

Keys are published per provider, not per token or per pod. Publishing a key doesn't issue anything; only the private half can sign. The endpoints are public and need no AWS credentials: JWT verifiers use `/.well-known/openid-configuration` and `/.well-known/jwks.json`, and SPIFFE-aware meshes use the SPIFFE bundle at `/bundle`.

A correct verifier performs these checks, in this order:

1. **Select a key.** Use the token's `kid` to find a candidate in the *trusted* key set. A matching `kid` is a lookup hint, not proof.
2. **Verify the signature** with that key, using an algorithm you allow. Never accept `alg: none` or keys supplied by the caller.
3. **Check claims.** `iss` equals the configured issuer URL; `aud` contains your audience; `exp` is in the future.
4. **Authorize.** Compare the verified `sub` (and optionally `iss`) with your allow rule.

Steps 1–3 are authentication: *this token was issued by the provider I trust, for me, and is still valid*. Step 4 is authorization: *this specific workload may use this route*. Skipping step 4 lets any workload under the same provider in.

**Key rotation.** IAM generates, holds, and rotates the JWT signing keys on a schedule; you can't rotate them yourself. During a rotation, the JWKS lists two keys for the same algorithm, each with its own `kid`, so a verifier that fetches the JWKS from `jwks_uri` and refreshes its cache keeps working. In our test we copied the keys into the gateway policy inline, so the gateway never fetched them, which is why its logs showed no outbound call to AWS. An inline snapshot will reject tokens signed with a newer key; the fix is remote JWKS, not disabling signature checks. If you delete a provider, its public keys stay published for 12 hours, so credentials issued just before still verify until they expire.

## What our test did and didn't show

Observed: a request without a token returned `401`; a request with the JWT-SVID from the Workload API returned `200`, and the gateway logged the expected `sub`. The internal signing exchange, key rotation, wrong-audience rejection, and wrong-subject rejection are described here from AWS documentation, not from captured traffic.

## Sources

- [EKS: verifiable identity with IAM for agents](https://docs.aws.amazon.com/eks/latest/userguide/pod-identity-workload-identity.html) — attestation facts, templates, credential forms, prerequisites
- [EKS: authenticate to an external system](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-wi-external.html) — JWT claims, OIDC discovery, STS path
- [IAM CLI: get-workload-identity-provider](https://docs.aws.amazon.com/cli/latest/reference/iam/get-workload-identity-provider.html) — `WorkloadIdentityDomain`, `OutboundSigners`
- [IAM User Guide: agent and workload identity](https://docs.aws.amazon.com/IAM/latest/UserGuide/agent-workload-identity.html)
- [IAM User Guide: manage workload identity providers](https://docs.aws.amazon.com/IAM/latest/UserGuide/workload-identity-manage-providers.html) — trust domain rules and defaults, provider deletion
- [IAM User Guide: define agent and workload identities](https://docs.aws.amazon.com/IAM/latest/UserGuide/workload-identity-define.html) — identifier rules, reuse after delete
- [IAM User Guide: configure signing and the trust bundle](https://docs.aws.amazon.com/IAM/latest/UserGuide/workload-identity-signing-trust-bundle.html) — JWT key rotation, public endpoints
- [IAM User Guide: authenticate to services outside AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/workload-identity-authenticate-external.html) — credential lifetimes, audiences
