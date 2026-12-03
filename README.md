# Verifiable identity for AI agents on Amazon EKS

Companion repository for the article **Beyond IAM Roles: Verifiable Identity for AI Agents on EKS**, a hands-on look at the [AWS IAM agent and workload identity preview](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/) announced at AWS re:Invent 2026.

A Python pod on Amazon EKS receives an AWS-issued [SPIFFE](https://spiffe.io/) identity. It fetches a short-lived JWT-SVID from its node over the SPIFFE Workload API and presents it to [agentgateway](https://agentgateway.dev/), which admits only that workload. No API key is stored in the cluster.

![Request flow: an IAM provider and EKS template issue an identity from EKS-attested pod facts. The pod fetches a JWT-SVID from the Pod Identity Agent, and agentgateway verifies it and authorizes the SPIFFE subject before forwarding the request.](images/workload-identity-flow.png)

## Contents

| Resource | Description |
|---|---|
| [Hands-on lab](lab/README.md) | Copy-and-run steps to build the example on an existing EKS cluster, test it, and clean up |
| [Interactive walkthrough](https://gajaoncloud.github.io/eks-agent-workload-identity/) | Step through the request flow in your browser. It runs locally and doesn't contact AWS |
| [Inside the IAM issuer](docs/inside-the-issuer.md) | How the provider, template, signer, and public keys work together. Also available as an [animation](https://gajaoncloud.github.io/eks-agent-workload-identity/#issuer) |
| Article | *Beyond IAM Roles: Verifiable Identity for AI Agents on EKS* (link added after publication) |

## Prerequisites

- An Amazon EKS cluster in a commercial AWS Region other than Middle East (Bahrain) and Middle East (UAE), with nodes on EKS-optimized Amazon Linux 2023 or Bottlerocket
- The EKS Pod Identity Agent add-on at `v1.5.0-eksbuild.3` or later with workload identity enabled, or EKS Auto Mode nodes on an AMI released on or after November 18, 2026
- agentgateway installed, with a Gateway listener in your test namespace
- AWS CLI v2 with the preview commands, `kubectl`, `jq`, and `curl`

The [lab](lab/README.md) lists every prerequisite, including the IAM permissions for the node role, the pod role, and the person running the lab.

## Tested with

One AWS account in `us-east-1`, Kubernetes 1.35 on EKS-optimized AL2023 managed nodes, Pod Identity Agent add-on `v1.5.0-eksbuild.3`, Python 3.13 with `spiffe==0.4.0`, and agentgateway `AgentgatewayPolicy` (`agentgateway.dev/v1alpha1`), in December 2026.

## Disclaimer

This is an independent companion to a blog post, not an official AWS sample. Agent and workload identity is in preview, and its APIs and behavior may change. Run the lab in a test account and clean up afterward.

## License

This repository is licensed under the MIT No Attribution (MIT-0) License. See [LICENSE](LICENSE).
