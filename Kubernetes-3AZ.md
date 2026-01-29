# ☸️ Module 3: Surviving Disaster – The 3-AZ Architecture

---

### **Quick Info**

* **⏱ Duration:** 30 Minutes
* **🎯 Goal:** Visualize a 3-Availability Zone (AZ) Region and simulate a catastrophic failure to see how Kubernetes recovers.
* **☁️ Platform:** OVHcloud Managed Kubernetes (Standard Plan)

---

## 📖 Part 1: The Anatomy of a Region

### **1. Region vs. Zone**

* **Region (e.g., Paris):** A geographical area containing multiple separate datacenters.
* **Availability Zone (AZ) (e.g., PAR-1, PAR-2):** Physically separate datacenters within a region. They feature independent power, cooling, and network grids. They are far enough apart to survive local disasters but close enough for low-latency communication (<2ms).

### **2. The "Standard Plan" Architecture**

In the Standard Plan, OVHcloud spreads the **Control Plane** (3 Master nodes) across 3 different AZs.

* **The Quorum Rule:** Kubernetes needs a majority (50% + 1) to make decisions. If Zone A goes dark, the Masters in B and C (2 out of 3) keep the cluster operational.

---

## 🌪️ Part 2: The Disaster Scenario

**The Event:** An excavator cuts the main power/fiber lines to **Zone A**. The entire datacenter goes dark.

### **Phase 1: Immediate Impact (0-60 Seconds)**

1. **Control Plane:** One Master node goes silent. The remaining two keep the API accessible.
2. **Worker Nodes:** All VMs in Zone A stop responding.
3. **Load Balancer:** Detects failed health checks in Zone A and stops sending traffic there.
4. **Unknown State:** K8s marks Zone A nodes as `NotReady`. It waits (default 5 mins) to see if it's a temporary blip.

### **Phase 2: The Reaction (After ~5 Minutes)**

1. **Eviction:** K8s decides Zone A is dead and marks its pods as `Terminating`.
2. **Rescheduling:** The Scheduler creates replacement pods on the healthy nodes in **Zones B & C**.

### **⚠️ The "Storage Trap" (Crucial Concept)**

Standard Block Storage (Cinder) is **Zonal**.

* If your Database Pod in Zone A had a disk attached in Zone A, that data is **trapped**.
* Even if the Pod moves to Zone B, it cannot "reach across" to the disk in the dead zone.
* **Result:** The Pod stays in `Pending` until Zone A is restored.

---

## 🛠️ Part 3: Interactive Lab – Simulating a Failure

We will simulate a zone failure by "draining" a node.

### **Step 1: Identify your Zones**

Find where your nodes physically live:

```bash
kubectl get nodes --show-labels | grep zone

```

*Look for labels like `topology.kubernetes.io/zone=gra1`.*

### **Step 2: Simulate "Zone A" Failure (Cordon)**

Tell K8s to stop putting work on a specific node:

```bash
kubectl cordon <node-name>

```

### **Step 3: The Evacuation (Drain)**

Force the pods to move to healthy zones:

```bash
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data

```

**Watch the recovery in a second terminal:**

```bash
kubectl get pods -o wide -w

```

*You will see pods on the "Dead Node" terminate and reappear on "Healthy Nodes".*

### **Step 4: The Resurrection (Uncordon)**

The zone is back online! Re-enable the node:

```bash
kubectl uncordon <node-name>

```

*Note: K8s won't move pods back immediately to avoid unnecessary disruption (stability over balance).*

---

## 📊 Part 4: Summary & Discussion

1. **The Cost of 3-AZ:** High availability requires at least 3 Worker Nodes (one per zone), which triples your compute costs compared to a single-server setup.
2. **Solving the Storage Trap:** To survive a total zone failure, you need **Application-Level Replication** (e.g., a SQL Master in Zone A and a Slave in Zone B) or **Regional Storage** solutions.

---

## 🧹 Cleanup

If you added extra nodes for this lab, remember to scale your node pool back down in the OVHcloud manager to save costs.