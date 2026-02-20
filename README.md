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


rm -rf templates/*
    5  kubectl create deploy my-deployment --image=nginx --dyr-run=client -o yaml > dep.yaml
    6  kubectl cteate deploy my-dep --image=nginx --dry-run=client -o yaml > dep.yaml
    7  ls
    8  vim dep.yaml 
    9  cat dep.yaml 
   10  rm -rf  dep.yaml 
   11  kubectl create deploy my-dep --image=nginx --dry-run=client -o yaml > templates/dep.yaml
   12  kubectl create service nodeport my-svc --tcp=80:80 --dry-run=client -o yaml > templates/svc1.yml
   13  cd templates/
   14  ls
   15  cat dep.yaml 
   16  cd
   17  ls
   18  heml install first-relese .
   19  helm install first-relese .
   20  helm install first-relese .ls
   21  ls
   22  cd my-1st-chart/
   23  ls
   24  helm install first-relese .
   25  kubectl get deploy
   26  kubectl get svc
   27  helm list
   28  helm install web-relese .
   29  ls
   30  kubectl get deploy
   31  git clone https://github.com/Anilbamnote/helm-k8s.git
   32  ls
   33  rm -rvf helm-k8s/
   34  cd
   35  ls
   36  git clone https://github.com/Anilbamnote/helm-k8s.git
   37  ls
   38  cp -rvf my-1st-chart/ helm-k8s/
   39  ls
   40  cd helm-k8s/
   41  ls
   42  git add .
   43  git commit -m "helmchart-added"
   44  git config --global user.email "anilbamnote21@gmail.com"
   45  git config --global user.name "Anilbamnote"
   46  git commit -m "helmchart-added"
   47  git push origin main
