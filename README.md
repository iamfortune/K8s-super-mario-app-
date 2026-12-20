# Super Mario on Kubernetes

Terraform that sets up an Amazon EKS cluster to run a browser version of Super Mario. Built by two friends to practise Kubernetes, Terraform and AWS.

We ran the game on Amazon EKS and monitored it with Prometheus, Grafana and CloudWatch.

## What it creates

Everything goes into the `eu-north-1` region unless you change it.

| Part | What it sets up |
|---|---|
| `modules/networking` | A VPC with a public and a private subnet in each availability zone, an internet gateway, a NAT gateway and route tables |
| `modules/iam` | One role for the cluster and one for the worker nodes, with the AWS managed policies they need |
| `modules/eks` | The EKS cluster, a managed node group in the private subnets, and admin access for the person who runs Terraform |
| `modules/security` | A security group for the worker nodes |
| `cloudwatch.tf` | A CloudWatch log group for the cluster's logs, kept for 14 days |
| `kubernetes` | The namespace, deployment and load balancer that run the game |
| `backend.tf` | Remote Terraform state in an S3 bucket |

The worker nodes have no public addresses. They reach the internet through the NAT gateway.

## Status

The Prometheus and Grafana setup isn't in this repository.

The cluster uses Kubernetes 1.36. AWS stops supporting old versions, so check the [supported list](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html) before you create a new cluster, and change `eks_version` in `modules/eks/variable.tf` if you need to.

## Run it

**This costs money.** AWS charges for the cluster, the nodes, the load balancer and the NAT gateway for as long as they exist.

You need Terraform, the AWS CLI signed in to your account, `kubectl`, and an S3 bucket for the Terraform state.

1. Create a file called `terraform.tfvars`. Git ignores it. For example:

   ```hcl
   vpc_cidr_block  = "10.0.0.0/16"
   azs             = ["eu-north-1a", "eu-north-1b"]
   cluster_name    = "mario-cluster"
   node_group_name = "mario-nodes"
   ```

2. Set up Terraform with your own bucket. If it isn't in `eu-north-1`, change the region in `backend.tf` too.

   ```sh
   terraform init -backend-config="bucket=YOUR_BUCKET_NAME"
   ```

3. Check the plan, then create everything.

   ```sh
   terraform plan
   terraform apply
   ```

4. Connect `kubectl` to the cluster.

   ```sh
   aws eks update-kubeconfig --region eu-north-1 --name mario-cluster
   kubectl get nodes
   ```

5. Start the game. Create the namespace first, because the other files need it.

   ```sh
   kubectl apply -f kubernetes/namespace.yaml
   kubectl apply -f kubernetes/deployment.yaml -f kubernetes/service.yaml
   ```

6. Find its address. Open the one under `EXTERNAL-IP`, using `http://`. It can take a few minutes to work.

   ```sh
   kubectl get service mario-app-service -n m-cluster
   ```

If you run Terraform through an assumed role, set `cluster_admin_principal_arn` to that role's ARN. Otherwise you may not have access to the cluster.

When you finish, remove everything so that AWS stops charging you. Delete the service first, because Terraform doesn't know about its load balancer.

```sh
kubectl delete -f kubernetes/service.yaml
terraform destroy
```

## Who did what

- [wesley-codes](https://github.com/wesley-codes) wrote the Terraform modules, the CloudWatch logging and the Kubernetes files.
- [Fortune Ikechi](https://github.com/iamfortune) set up the remote state in S3, and merged the pull requests.
