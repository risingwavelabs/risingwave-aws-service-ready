# Deploying RisingWave on Amazon EKS and EKS Anywhere

## Introduction

RisingWave is fully compatible with Amazon EKS and EKS Anywhere, allowing you to deploy, manage, and scale your streaming database seamlessly within Kubernetes environments. This guide provides detailed instructions for deploying RisingWave on Amazon EKS and EKS
Anywhere, along with best practices for production deployments.

## Architecture Overview

### RisingWave on Amazon EKS

[ARCHITECTURE DIAGRAM: RisingWave components deployed across EKS nodes, showing compute nodes, storage components, and connections to AWS services]


RisingWave's distributed architecture aligns perfectly with Kubernetes' orchestration capabilities:
• **Compute Nodes**: Deployed as StatefulSets for reliable, scalable processing
• **Meta Service**: Deployed as a StatefulSet with persistent storage using EBS volumes
• **Object Storage**: Integration with Amazon S3 for durable state storage
• **Monitoring**: Prometheus and Grafana deployments for observability

## Deployment Options

### Option 1: Helm Chart Installation (Recommended)

The RisingWave Helm chart provides the simplest deployment method for Amazon EKS and EKS-A environments.

bash
# Add RisingWave Helm repository
helm repo add risingwave https://risingwave-labs.github.io/helm-charts

# Update repositories
helm repo update

# Install RisingWave with default configuration
helm install risingwave risingwave/risingwave --namespace risingwave --create-namespace

# For production deployments with custom configuration
helm install risingwave risingwave/risingwave --namespace risingwave \
  --create-namespace \
  --values production-values.yaml


### Option 2: RisingWave Operator

For advanced Kubernetes users, the RisingWave Operator provides a Kubernetes-native way to manage RisingWave clusters:

bash
# Install RisingWave CRDs
kubectl apply -f https://github.com/risingwavelabs/risingwave-operator/releases/latest/download/risingwave-operator-crds.yaml

# Install RisingWave Operator
kubectl apply -f https://github.com/risingwavelabs/risingwave-operator/releases/latest/download/risingwave-operator.yaml

# Create a RisingWave cluster
kubectl apply -f - <<EOF
apiVersion: risingwave.risingwavelabs.com/v1alpha1
kind: RisingWaveCluster
metadata:
  name: risingwave
spec:
  version: latest
  replicas:
    frontend: 1
    compute: 3
    compactor: 1
    meta: 3
  storage:
    type: s3
    s3:
      bucket: risingwave-data
      region: us-west-2
EOF


## EKS-Specific Configuration

### IAM Role Configuration

RisingWave requires specific IAM permissions when using S3 for object storage:

yaml
# Example IAM policy for RisingWave S3 access
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:ListBucket",
        "s3:DeleteObject"
      ],
      "Resource": [
        "arn:aws:s3:::risingwave-data",
        "arn:aws:s3:::risingwave-data/*"
      ]
    }
  ]
}


### Using EBS CSI Driver

For persistent storage needs, configure the EBS CSI driver:

yaml
# StorageClass for RisingWave meta service
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: risingwave-meta-storage
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  iops: "3000"
  throughput: "125"
reclaimPolicy: Retain
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer


## EKS Anywhere Deployment

EKS Anywhere deployments follow similar patterns with some key differences:

yaml
# Example values.yaml for EKS-A deployments
storage:
  type: minio  # For on-premises object storage
  minio:
    endpoint: http://minio.default.svc:9000
    bucket: risingwave-data
    accessKey: minioadmin
    secretKey: minioadmin

persistence:
  enabled: true
  storageClass: "local-path"  # Adjust based on your EKS-A storage provider


## Production Best Practices

### Resource Requirements

| Component | Minimum Resources | Recommended Resources |
|-----------|-------------------|----------------------|
| Meta      | 1 CPU, 2GB RAM    | 2 CPU, 4GB RAM       |
| Compute   | 2 CPU, 4GB RAM    | 4+ CPU, 8GB+ RAM     |
| Frontend  | 1 CPU, 2GB RAM    | 2 CPU, 4GB RAM       |
| Compactor | 1 CPU, 2GB RAM    | 2 CPU, 4GB RAM       |

### High Availability Configuration

For production deployments, we recommend:

yaml
# High availability configuration
replicas:
  meta: 3
  compute: 3+
  frontend: 2+
  compactor: 2

podAntiAffinity:
  enabled: true  # Ensures pods are distributed across nodes

topologySpreadConstraints:
  enabled: true  # Optimizes pod distribution


## Monitoring and Observability

RisingWave provides Prometheus metrics and Grafana dashboards:

yaml
# Enable monitoring
monitoring:
  enabled: true
  serviceMonitor:
    enabled: true  # For Prometheus Operator integration
  grafana:
    dashboards:
      enabled: true


## Backup and Recovery

Configure automated backups using the RisingWave backup API:

bash
# Create a backup
curl -X POST "http://risingwave-frontend:4566/v1/backup" \
  -H "Content-Type: application/json" \
  -d '{"name": "daily-backup"}'

# Restore from backup
curl -X POST "http://risingwave-frontend:4566/v1/restore" \
  -H "Content-Type: application/json" \
  -d '{"name": "daily-backup"}'


## Troubleshooting

Common issues and their solutions:

1. Pod Scheduling Failures
   • Check node resources with kubectl describe node
   • Verify PersistentVolumeClaim status with kubectl get pvc

2. Connection Issues
   • Ensure service discovery is working: kubectl get svc
   • Check network policies if applicable

3. Performance Problems
   • Review resource allocation
   • Check Prometheus metrics for bottlenecks

## Upgrade Procedures

bash
# Upgrade using Helm
helm upgrade risingwave risingwave/risingwave --namespace risingwave --values values.yaml

# Upgrade using Operator
kubectl patch risingwavecluster risingwave --type=merge -p '{"spec":{"version":"0.5.0"}}'

