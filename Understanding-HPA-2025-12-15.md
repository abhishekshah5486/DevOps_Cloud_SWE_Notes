# Understanding HPA (Horizontal Pod Autoscaler)

**Class date:** Monday, 15 December 2025  
**Topic:** Kubernetes Horizontal Pod Autoscaler — CPU-based autoscaling, Metrics Server, deployment, Service, HPA resource, load generation, and troubleshooting

---

## 1. What Is HPA?

The **Horizontal Pod Autoscaler (HPA)** automatically **increases or decreases** the number of **pod replicas** in a Deployment (or similar) based on **observed metrics** — typically **CPU** or **memory** utilization, or **custom metrics**.

In this tutorial-style session:

- **Metric:** CPU utilization  
- **Scaling:** Horizontal (change number of pods)  
- **Trigger:** CPU above **50%** (target)

---

## 2. Architecture Overview

```
User Load → Service → Pods (Deployment) → Metrics Server → HPA Controller
                                                                    ↓
                                              Replica scale up / scale down
```

- **Metrics Server** collects resource metrics (CPU/memory) from **kubelet** on each node.
- **HPA controller** reads those metrics, compares to the **target** (e.g. 50% CPU), and **updates** the Deployment’s replica count (within min/max).

---

## 3. Step 1: Deploy Metrics Server (Mandatory)

- **Why:** HPA needs **live** CPU/memory metrics. Without Metrics Server, HPA shows **0%** and **does not scale**.
- **Install:** e.g. `kubectl apply -f https://github.com/.../metric-server.yaml` (use the URL from the class or official docs).
- **Verify:** `kubectl get pods -n kube-system | grep metrics-server`, then **`kubectl top nodes`** (and **`kubectl top pods`**). If metrics appear, Metrics Server is working.

---

## 4. Step 2: Create a Deployment

- Deployment runs the application that will be scaled (e.g. a CPU-intensive sample app).
- **Important:** The Pod spec **must** include **resources.requests.cpu** (e.g. `requests: { cpu: 200m }`). HPA computes utilization as **usage / request**. If **requests.cpu** is missing, HPA **cannot** compute CPU % and will not scale.
- **limits** (e.g. `cpu: 500m`) cap the container; optional but recommended.
- Apply with **kubectl apply -f deployment.yml**, then **kubectl get deploy**.

---

## 5. Step 3: Create a Service

- A **Service** exposes the Deployment’s Pods so you can generate load (e.g. HTTP requests) from inside or outside the cluster.
- **Selector** must match the Deployment’s Pod labels (e.g. `run: hpa-demo-deployment`).
- Apply **kubectl apply -f service.yaml**, **kubectl get svc**.

---

## 6. Step 4: Create the Horizontal Pod Autoscaler

- **HPA resource** (e.g. **autoscaling/v1**): **scaleTargetRef** points to the **Deployment** (apiVersion, kind, name).
- **minReplicas**, **maxReplicas** (e.g. 1 and 10).
- **targetCPUUtilizationPercentage** (e.g. 50): HPA tries to keep average CPU utilization across the target Pods at or near this value.
- Apply **kubectl apply -f hpa.yaml**. Watch with **kubectl get hpa** or **watch -n 1 kubectl get hpa**. Initially you may see **0%/50%** until Metrics Server has data.

---

## 7. Step 5: Generate Load

- **Load generator:** e.g. a one-off Pod that repeatedly calls the Service URL:
  - `kubectl run -i --tty load-generator --rm --image=busybox --restart=Never -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://hpa-demo-deployment; done"`
- **Observe:** **kubectl get hpa -w** and **kubectl get deployment**. When CPU crosses the target, HPA increases replicas; new Pods are created.

---

## 8. Step 6: Monitor and Step 7: Scale Down

- **kubectl top pods** — see CPU per Pod. **kubectl describe deploy** — see events and replica changes.
- **Stop load** (e.g. Ctrl+C the load generator). After a **cooldown**, HPA **scales down** replicas gradually. Watch **kubectl get hpa** and **kubectl get deployment**.

---

## 9. Common Issues and Fixes

| Issue | Cause | Fix |
|-------|--------|-----|
| CPU shows 0% | Metrics Server missing or not ready | Install/verify Metrics Server; **kubectl top nodes** |
| No scaling | **requests.cpu** not set on Pods | Add **resources.requests.cpu** in Deployment |
| HPA not working | Wrong scale target or selector | Check **scaleTargetRef** and label match |

---

## 10. Key Takeaways

- **Metrics Server** is **required** for CPU/memory-based HPA.
- **CPU requests** are **required** so HPA can compute utilization.
- HPA reacts to **average** pod CPU (across the target Deployment).
- Scaling is **automatic** and **gradual** (scale-up and scale-down with cooldown).

**Interview-style:** “HPA watches pod-level metrics via Metrics Server and automatically adjusts the number of replicas of a Deployment (or similar) to meet a target CPU utilization (or other metric) defined in the HPA resource.”

---

## 11. Next Steps (Advanced)

- Memory-based HPA  
- **Custom metrics** HPA (e.g. Prometheus Adapter)  
- **VPA** (Vertical Pod Autoscaler) vs HPA  
- **KEDA** for event-driven autoscaling  
