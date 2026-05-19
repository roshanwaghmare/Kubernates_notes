# Kubernetes Basics

This repository contains beginner-friendly notes for learning Kubernetes concepts, architecture, Pods, kubectl commands, and YAML basics.

---

# Kubernetes Architecture

## Worker Node

- A Worker Node is a machine where containers run.
- Multiple containers can run inside a worker node.
- If a node fails, applications running on that node may also fail.

## Cluster

- A group of nodes is called a **Cluster**.
- Clusters provide:
  - High Availability
  - Scalability
  - Fault Tolerance

If one node goes down, workloads can move to another healthy node.

## Master Node

The Master Node is responsible for:

- Monitoring worker nodes
- Managing cluster state
- Scheduling workloads
- Handling failed node traffic
- Managing Kubernetes components

---

# kubectl (Kube Control)

`kubectl` is the Kubernetes command-line tool used to interact with the cluster.

## Common Uses

- Deploy applications
- Manage applications
- View cluster information
- Monitor node status
- Create Kubernetes resources

## Common Commands

### Check Cluster Information

```bash
kubectl cluster-info
```

### View Nodes

```bash
kubectl get nodes
```

### Run Application

```bash
kubectl run hello-minikube
```

### Deploy Nginx Container

```bash
kubectl run nginx --image=nginx
```

---

# Pods in Kubernetes

## What is a Pod?

- Kubernetes does not deploy containers directly on nodes.
- Containers are wrapped inside Kubernetes objects called **Pods**.
- A Pod is the smallest deployable object in Kubernetes.
- Usually, one Pod contains one application container.

---

## Pod Scaling

- To scale applications, Kubernetes creates additional Pods.
- You cannot scale by adding the same container to an existing Pod.

### Scaling Actions

- Scale Up → Create new Pods
- Scale Down → Delete Pods

---

## Multiple Containers in a Pod

A Pod can contain multiple containers, such as:

- Main application container
- Helper/sidecar container

---

# Viewing Pods

## List Pods

```bash
kubectl get pods
```

## Describe Pod

```bash
kubectl describe pod myapp-pod
```

This command provides detailed information about the Pod.

---

# Docker Image Pulling

When running:

```bash
kubectl run nginx --image=nginx
```

Kubernetes:

1. Creates a Pod
2. Pulls the `nginx` image from Docker Hub
3. Deploys the container inside the Pod

---

# YAML Basics

YAML is commonly used for Kubernetes configuration files.

---

## Key-Value Pair Example

```yaml
fruit: apple
meat: chicken
```

---

## Array/List Example

```yaml
fruits:
  - Orange
  - Apple
  - Banana
```

---

## Dictionary/Map Example

```yaml
Banana:
  Calories: 105
  Fat: 0.4 g

Grape:
  Calories: 204
  Fat: 0.2 g
```

---

## List of Objects Example

```yaml
- name: apple
  color: red
  weight: 100g

- name: orange
  color: orange
  weight: 90g

- name: mango
  color: yellow
  weight: 150g
```

---

# Pod Definition Using YAML

File: `pod-definition.yml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: webapp-pod
  labels:
    app: webapp
    type: front-end

spec:
  containers:
    - name: nginx-container
      image: nginx
```

---

# YAML Field Explanation

## apiVersion

Defines the Kubernetes API version.

```yaml
apiVersion: v1
```

---

## kind

Specifies the type of Kubernetes object.

```yaml
kind: Pod
```

---

## metadata

Contains information about the object.

```yaml
metadata:
  name: webapp-pod
  labels:
    app: webapp
```

---

## spec

Contains the configuration details of the object.

```yaml
spec:
```

---

## containers

Defines the containers inside the Pod.

```yaml
containers:
  - name: nginx-container
    image: nginx
```

- `-` indicates an item in the list.

---

# Create Pod Using YAML

```bash
kubectl create -f pod-definition.yml
```

---

# Summary

- Nodes run containers
- Multiple nodes form a cluster
- Master node manages the cluster
- Pods are the smallest deployable unit
- Scaling is done by creating more Pods
- YAML files define Kubernetes resources
- `kubectl` is used to manage Kubernetes resources

---

# Useful References

- Kubernetes Official Documentation: https://kubernetes.io/docs/
- kubectl Cheat Sheet: https://kubernetes.io/docs/reference/kubectl/cheatsheet/
- Docker Hub: https://hub.docker.com/
