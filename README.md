# helm-k8s
A Helm chart is a package of Kubernetes YAML files used to deploy applications in a reusable and configurable way.
🔹 What is Helm?

Helm is a tool that helps you:

Deploy applications on Kubernetes

Manage versions of deployments

Upgrade / Rollback easily

Reuse configurations

A Helm chart contains:

mychart/
 ├── Chart.yaml      # Metadata
 ├── values.yaml     # Configuration values
 ├── templates/      # Kubernetes YAML templates
 └── charts/         # Dependencies

 Why Do We Need Helm?

Without Helm:

You manually write multiple YAML files.

Hard to manage dev / qa / prod configs.

Difficult to upgrade.

With Helm:

One command deploys everything.

Easy configuration change.

Version controlled releases.


inshort:
Helm is a Kubernetes package manager used to deploy and manage applications using reusable charts. It simplifies configuration management, version control, upgrades, and rollbacks in production environments.

#My First Helm Chart – Deployment Steps
##Clean Templates Directory
```rm -rf templates/*
```
