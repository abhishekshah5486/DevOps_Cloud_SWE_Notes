# Deep Dive into Kubernetes Pods

**Class date:** Monday, 1 December 2025  
**Topic:** Kubernetes setup, master/worker nodes, Pods, control/data plane, CoreDNS, and hands-on deployment

---

## 1. Introduction

This session focused on **setting up** a Kubernetes environment and **understanding** its architecture through practical demos: one **master (control plane)** node and two **worker** nodes.

---

## 2. Kubernetes Nodes

- **Master node:** Runs **control plane** components (API server, etcd, controller manager, scheduler). Manages the cluster; does not run user workloads by default.
- **Worker nodes:** Run **application workloads** (Pods) as assigned by the scheduler.

---

## 3. Setting Up the Master Node

- The instructor had **pre-installed** dependencies; setup was done with a **shell script** and **kubeadm**.
- **`kubeadm init`** (run as root, e.g. after `sudo su`) initializes the control plane: it **downloads and configures** components and writes manifests for **etcd**, **API server**, **controller**, and **scheduler**.
- After init, you join worker nodes with the token/command printed by `kubeadm init`.

---

## 4. Understanding Pods

### 4.1 What Is a Pod?

A **Pod** is the **smallest deployable unit** in Kubernetes. It can contain **one or more containers** that:

- Are **co-located** — share the same **network** (same IP, localhost) and **storage** (volumes).
- Are **co-scheduled** — always run on the **same node**.

### 4.2 Key Characteristics

- Containers in a Pod share **network namespace** (same IP, ports) and can share **volumes**.
- Pods are **ephemeral**; when they die, Kubernetes can create new ones (e.g. via ReplicaSet/Deployment).

---

## 5. Architecture Overview

### 5.1 Control and Data Plane

- **Control plane:** API server, **etcd** (key-value store for cluster state), controller manager, scheduler.
- **Data plane:** Where **kubelet** and the **container runtime** run the actual workloads (Pods).

### 5.2 API Server and kubectl

- **kubectl** is the CLI to interact with the cluster. It talks to the **API server** (REST, or gRPC for some operations).
- The API server handles **authentication**, **authorization**, and **validation**, then reads/writes state in **etcd**.

---

## 6. Hands-On: Creating and Managing Pods

- Pods were created using **kubectl** (e.g. `kubectl run` or `kubectl apply -f pod.yaml`).
- **`kubectl get pods`** — list Pods and their status (Pending, Running, etc.).
- Understanding **pod status** and **events** (`kubectl describe pod <name>`) is important for debugging.

---

## 7. Namespaces

**Namespaces** isolate and organize resources inside the cluster:

- **default** — default namespace for user objects.
- **kube-system** — system components (e.g. CoreDNS, metrics-server).
- You can create more (e.g. dev, staging, prod) and scope `kubectl` with `-n <namespace>`.

---

## 8. Network Configuration

### 8.1 CoreDNS and Network Plugins

- **CoreDNS** provides **DNS** inside the cluster (e.g. resolving Service names like `myservice.default.svc.cluster.local`).
- For the cluster network to work (Pod-to-Pod, DNS), a **network plugin** (CNI) must be installed, e.g. **Weave**, Calico, Flannel.
- **Scheduling** and **resource allocation** depend on **CPU and memory** (requests/limits) reported by nodes and specified in Pod specs.

---

## 9. Summary

- **Master** runs the control plane; **workers** run workloads. **kubeadm init** sets up the master.
- **Pods** are the smallest deployable unit; containers in a Pod are **co-located** and **co-scheduled**.
- **kubectl** talks to the **API server**; **CoreDNS** and a **CNI** plugin are needed for networking and DNS.
- Use **namespaces** and **kubectl get/describe** to manage and debug Pods.
