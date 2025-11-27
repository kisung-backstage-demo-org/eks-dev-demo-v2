# EKS Cluster: demo (v2)

> Production-ready Amazon EKS cluster managed with Terraform

## 📊 Cluster Information

| Property | Value |
|----------|-------|
| **Cluster Name** | `demo` |
| **Environment** | `dev` |
| **Region** | `ap-northeast-2` |
| **Kubernetes Version** | `1.31` |
| **Cluster Size** | `` |
| **Owner** | `team:platform` |

### Cluster Size Details

| Size | Instance Type | Min Nodes | Max Nodes | Desired Nodes |
|------|---------------|-----------|-----------|---------------|
| **small** | t3.medium | 1 | 3 | 1 |
| **medium** | t3.large | 2 | 5 | 2 |
| **large** | m5.xlarge | 3 | 10 | 3 |

> 📝 Your cluster: **``** (Instance type is automatically selected)

## 🚀 Quick Start

### Prerequisites

**S3 Bucket for Terraform State** (Required):
```bash
aws s3 mb s3://eks-dev-demo-v2-tfstate --region ap-northeast-2
aws s3api put-bucket-versioning \
  --bucket eks-dev-demo-v2-tfstate \
  --versioning-configuration Status=Enabled
```

> ℹ️ **AWS Authentication**: This repository uses the organization-level `AWS_ROLE_TO_ASSUME` secret automatically. No additional secret configuration needed!

### Deploy Cluster

**Automatic Deployment** (Recommended):
```bash
git commit -m "Deploy cluster"
git push origin main
# → Automatically triggers GitHub Actions
```

**Manual Deployment**:
1. Go to [Actions](../../actions/workflows/provision-eks.yaml)
2. Click "Run workflow"
3. Select action: **apply**
4. Click "Run workflow"

**Expected Duration**: 15-20 minutes

### Local Development

```bash
cd infra
terraform init
terraform plan
terraform apply
```

## 🔧 Management

### Access Cluster

```bash
# Update kubeconfig
aws eks update-kubeconfig \
  --name demo \
  --region ap-northeast-2

# Verify access
kubectl get nodes
kubectl get pods --all-namespaces
```

### Access ArgoCD

**Get ArgoCD URL and Password**:
```bash
# Get ArgoCD LoadBalancer URL
kubectl get svc argocd-server -n argocd -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'

# Get admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

**Port Forward (Alternative)**:
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Access: https://localhost:8080
# Username: admin
# Password: (from command above)
```

> ⚠️ **Important**: Change the admin password after first login!

**ArgoCD CLI**:
```bash
# Install ArgoCD CLI
brew install argocd

# Login
ARGOCD_SERVER=$(kubectl get svc argocd-server -n argocd -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
ARGOCD_PASSWORD=$(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d)

argocd login $ARGOCD_SERVER --username admin --password $ARGOCD_PASSWORD --insecure
```

### Scale Node Group

To change cluster size, edit `infra/main.tf`:
```hcl
# Change cluster_size in locals
cluster_size = "large"  # Options: small, medium, large
```

Commit and push:
```bash
git add infra/main.tf
git commit -m "Scale cluster to large size"
git push
```

### Upgrade Kubernetes Version

Edit `infra/main.tf`:
```hcl
cluster_version = "1.32"  # Change from "1.31"
```

Commit and push (cluster upgrade takes ~30 minutes):
```bash
git add infra/main.tf
git commit -m "Upgrade to Kubernetes 1.32"
git push
```

### Destroy Cluster

**⚠️ Warning**: This action is irreversible!

**Via GitHub Actions** (Recommended):
1. Go to [Actions → Provision EKS Cluster](../../actions/workflows/provision-eks.yaml)
2. Click "Run workflow"
3. Select action: **destroy**
4. Click "Run workflow"

**Via CLI**:
```bash
cd infra
terraform destroy -auto-approve
```

## 📁 Repository Structure

```
.
├── infra/
│   ├── main.tf          # EKS cluster (terraform-aws-modules/eks)
│   ├── versions.tf      # Terraform & AWS provider + S3 backend
│   └── .gitignore       # Ignore Terraform state files
├── .github/
│   └── workflows/
│       └── provision-eks.yaml  # CI/CD pipeline (uses org secret)
├── docs/
│   └── index.md         # TechDocs documentation
├── catalog-info.yaml    # Backstage catalog metadata
├── mkdocs.yml          # TechDocs configuration
└── README.md           # This file
```

## 🏗️ Architecture

### Network Configuration
- **VPC**: `sapsali-vpc` (vpc-026395ad36c04f600)
- **Subnets**: Auto-discovered public subnets
- **Endpoint Access**: Public + Private enabled

### Security
- **Security Groups**: Auto-created by EKS module
- **IRSA**: Enabled for pod IAM roles
- **IMDSv2**: Required on all nodes
- **EBS Encryption**: Enabled

### Node Configuration
- **AMI**: Amazon Linux 2 (EKS Optimized)
- **Capacity**: On-Demand instances
- **Disk**: 100GB gp3 encrypted
- **Auto Scaling**: Enabled

## 🔗 Quick Links

- [AWS EKS Console](https://console.aws.amazon.com/eks/home?region=ap-northeast-2#/clusters/demo)
- [GitHub Actions](../../actions)
- [Backstage Catalog](http://localhost:7007/catalog/default/resource/eks-dev-demo-v2)
- [Terraform Registry](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/latest)

## 🎯 Deployment Workflow

```mermaid
graph LR
    A[Git Push] --> B[GitHub Actions]
    B --> C[Terraform Init]
    C --> D[Terraform Plan]
    D --> E[Terraform Apply]
    E --> F[EKS Cluster Ready]
    F --> G[Wait for Nodes]
    G --> H[Install ArgoCD]
    H --> I[Configure ArgoCD]
    I --> J[Ready for Apps]
```

**Deployment Steps**:
1. **Terraform**: Creates EKS cluster (15-20 min)
2. **Node Readiness**: Waits for nodes to join (2-5 min)
3. **ArgoCD Installation**: Deploys ArgoCD (3-5 min)
4. **ArgoCD Configuration**: Sets up LoadBalancer (1-2 min)
5. **Total Time**: ~25-30 minutes

## 📞 Support

- **Owner Team**: `platform`
- **Environment**: `dev`
- **Repository**: [GitHub](https://github.com/kisung-backstage-demo-org/eks-dev-demo-v2)
- **Documentation**: [TechDocs](http://localhost:7007/docs/default/resource/eks-dev-demo-v2)

## 🔐 AWS Authentication

This repository uses **organization-level** AWS credentials:
- ✅ **Automatic**: No per-repository secret setup needed
- ✅ **Secure**: Credentials managed by platform team
- ✅ **Public Repos Only**: Works with public repositories

**Organization Secrets**:
```
AWS_ACCESS_KEY_ID = <managed by platform>
AWS_SECRET_ACCESS_KEY = <managed by platform>
```

---

**Created**: Via [Backstage Scaffolder](http://localhost:7007/create)  
**Managed By**: Terraform + GitHub Actions  
**Version**: v2 (Industry Standard)
