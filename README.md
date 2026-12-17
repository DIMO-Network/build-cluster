# GitHub Actions Cluster Installation Guide

This guide will walk you through the process of setting up a GitHub Actions cluster on Amazon Elastic Kubernetes Service (EKS) with customizable scaling and machine types. This cluster will enable you to run GitHub Actions workflows on your own infrastructure.

## Prerequisites
Before you begin, ensure that you have the following prerequisites in place:

1. [AWS Command Line Interface (CLI)](https://aws.amazon.com/cli/): Make sure you have the AWS CLI installed and configured with the necessary permissions.

2. [eksctl](https://eksctl.io/): Install eksctl, a command-line utility for working with EKS clusters.

3. [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/): Install kubectl, the Kubernetes command-line tool.

4. [Helm](https://helm.sh/docs/intro/install/): Install Helm, the package manager for Kubernetes.

5. [GitHub Personal Access Token](https://github.com/actions/actions-runner-controller/blob/master/docs/authenticating-to-the-github-api.md): You'll need a GitHub Personal Access Token with the necessary permissions to create runners.

## Step 1: AWS KMS Key
eksctl needs a real `secretsEncryption.keyARN` in `cluster_config.yaml` (create and nodegroup commands alike). Use the existing cluster's key locally, don't commit it:
```shell
KEY=$(aws eks describe-cluster --name build-cluster --region us-east-1 --query 'cluster.encryptionConfig[0].provider.keyArn' --output text)
sed -i "s#YOUR_KEY_ARN#$KEY#" cluster_config.yaml
# brand-new cluster: aws kms create-key --description "ActionRunnerKey" --region us-east-1
```

## Step 2: Create the EKS Cluster
```shell
eksctl create cluster -f cluster_config.yaml
```
Use your cluster_config.yaml file to create the EKS cluster. Ensure that your configuration includes the desired node instance types and scaling options.

## Step 3: Create namespaces
```shell
kubectl create namespace build-runners
kubectl create namespace build-operators
```
Create two Kubernetes namespaces, one for your build runners and another for the build operators.
## Step 4: Install Certificates Controller
```shell
helm install certificates dimo-certificates -n build-operators
```

Install the Certificates Controller in the build-operators namespace. This controller is essential for securing communication within the cluster.

## Step 5: Install Certificates Controller
```shell
TOKEN=<YOUR_GITHUB_PERSONAL_ACCESS_TOKEN>
helm install build-operators dimo-build-operators -n build-operators --set actions-runner-controller.authSecret.github_token="$TOKEN"
helm install build-runners dimo-build-runners -n build-runners
```
Install the GitHub Actions Runner Controller and GitHub Actions Runner components. For upgrades, use `helm upgrade ... --reset-then-reuse-values` so the token stays. Replace <YOUR_GITHUB_PERSONAL_ACCESS_TOKEN> with your actual GitHub Personal Access Token.




## Step 6: Use Custom Runners in Workflows
In your GitHub Actions workflows, you can specify which self-hosted runners should execute specific jobs based on their labels. Here's an example workflow YAML:
```yaml
name: Custom Label Workflow

on: [push]

jobs:
  build:
    runs-on: self-hosted
```
You can also specify additional labels if you need a larger machine, for example:
```yaml
name: Custom Label Workflow

on: [push]

jobs:
  build:
    runs-on: [self-hosted,large]
```



## Step 7: Delete the Cluster (Optional)
```shell
eksctl delete cluster --region=us-east-1 --name=build-cluster
```
If you ever need to delete the EKS cluster, you can use this command. Be cautious, as this will permanently remove the cluster and its resources.

That's it! You have successfully set up a GitHub Actions cluster on Amazon EKS with customizable scaling and machine types.

## Node groups

All node groups are AL2023 and **ON_DEMAND**. The org Compute Savings Plan covers on-demand EC2 but never spot, so spot runs cost extra on top of a commitment that is already paid. Groups (`role`/`size` labels select them):

| Group | Instance types (cheapest first) | Size |
|---|---|---|
| core | t3a.medium, t3.medium, … | 1 (operators) |
| small | t3a.medium, t3.medium, c6a.large, … | 1–3 |
| medium | c6a.xlarge, c5a.xlarge, … | 0–3 |
| large | c6a.2xlarge, c5a.2xlarge, … | 0–2 |

Capacity type and AMI family can't be changed on an existing managed node group: to change them, add a group with a new name, move the workload, delete the old one.
```shell
eksctl create nodegroup -f cluster_config.yaml --include=<name>
eksctl delete nodegroup --cluster build-cluster --name <old-name>
```

## Upgrading Kubernetes

One minor version at a time for the control plane; kubelets may lag the control plane by up to 3 minors, so nodes can move once at the end.
```shell
aws eks update-cluster-version --name build-cluster --kubernetes-version <next>
# add-ons (vpc-cni has an IRSA role: always pass it, or EKS clears it)
aws eks update-addon --cluster-name build-cluster --addon-name kube-proxy --addon-version <ver> --resolve-conflicts PRESERVE
aws eks update-addon --cluster-name build-cluster --addon-name coredns --addon-version <ver> --resolve-conflicts PRESERVE
CNI_ROLE=$(aws eks describe-addon --cluster-name build-cluster --addon-name vpc-cni --query addon.serviceAccountRoleArn --output text)
aws eks update-addon --cluster-name build-cluster --addon-name vpc-cni --addon-version <ver> \
  --service-account-role-arn "$CNI_ROLE" --resolve-conflicts PRESERVE
# nodes: roll `small` when no runner is busy (a drain kills running jobs)
aws eks update-nodegroup-version --cluster-name build-cluster --nodegroup-name <group> --kubernetes-version <ver>
```
Then set `cluster-autoscaler.image.tag` in `dimo-build-operators/values.yaml` to the matching minor and `helm upgrade build-operators dimo-build-operators -n build-operators --reset-then-reuse-values` (keeps the stored GitHub token).
