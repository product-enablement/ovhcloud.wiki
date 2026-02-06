This guide explores two ways to deploy a custom **Next-Generation Firewall (NGFW)** on OVHcloud: the **Normal Option** (Manual via Manager/Horizon) and the **Terraform Option** (Infrastructure as Code).

---

## Part 1: Architecture & Technical Foundations

### 1. The Role of vRack

The **vRack** is the backbone of your deployment. It is a **Layer 2** private network that allows:

* **Protocol Freedom:** Supports VRRP, CARP, and Multicast, which are essential for firewall High Availability (HA) heartbeats.
* **Isolation:** Traffic between your application servers and the NGFW never touches the public internet.

### 2. High Availability (HA) Mechanism

Firewalls achieve HA through a **Cluster** configuration:

* **VRRP/CARP:** Both nodes share a **Virtual IP (VIP)**. Node A is "Active" and Node B is "Standby."
* **Heartbeat:** A dedicated vRack VLAN is used for "Keepalive" packets.
* **Failover IP:** In OVHcloud, you use an **Additional IP** (Failover IP). When Node A fails, Node B takes over and sends a "Gratuitous ARP" to the vRack, causing the OVHcloud network to route the public IP to Node B.

---

## Part 2: Deployment Options

### Option A: The Normal Option (Manual)

Best for one-off labs or learning the interface.

1. **Image Upload:**
* Log into **OpenStack Horizon** (found under *Users & Roles* in the Public Cloud menu).
* Go to **Compute > Images > Create Image**.
* Use **RAW** or **QCOW2** format. Set metadata: `hw_disk_bus=scsi` and `hw_scsi_model=virtio-scsi`.


2. **Network Setup:**
* In the OVHcloud Manager, create a **Private Network** (e.g., VLAN 10 for LAN, VLAN 20 for WAN).
* Ensure the **vRack** is linked to your Public Cloud project.


3. **Instance Creation:**
* Launch two instances from your custom image.
* Attach both to the same vRack VLANs.


4. **Security Group Override (The "Deep Dive" Step):**
* Standard OpenStack "Port Security" blocks routing. You must go to **Network > Ports** in Horizon and disable **Port Security** for the firewall's interfaces to allow it to pass traffic from other VMs.



### Option B: The Terraform Option (Automation)

Best for production and repeatable environments. This script handles the "anti-affinity" (ensuring nodes are on different physical servers) and disables port security automatically.

```hcl
# --- 1. Networking Infrastructure ---
resource "openstack_networking_network_v2" "vrack_net" {
  name = "ngfw-private-vlan"
}

resource "openstack_networking_subnet_v2" "subnet" {
  network_id = openstack_networking_network_v2.vrack_net.id
  cidr       = "10.0.1.0/24"
}

# --- 2. Advanced Port Configuration ---
# We must create ports manually to disable Port Security (Anti-Spoofing).
resource "openstack_networking_port_v2" "fw_port" {
  name                  = "ngfw-port-no-security"
  network_id            = openstack_networking_network_v2.vrack_net.id
  port_security_enabled = false # ALLOWS ROUTING
  no_security_groups    = true
}

# --- 3. High Availability Group ---
resource "openstack_compute_servergroup_v2" "ha_group" {
  name     = "ngfw-anti-affinity"
  policies = ["anti-affinity"]
}

# --- 4. Deployment ---
resource "openstack_compute_instance_v2" "ngfw_node" {
  count           = 2
  name            = "ngfw-node-${count.index}"
  image_name      = "my-custom-ngfw-image"
  flavor_name     = "c2-7" # Compute optimized for SSL inspection

  scheduler_hints {
    group = openstack_compute_servergroup_v2.ha_group.id
  }

  network {
    port = openstack_networking_port_v2.fw_port.id
  }
}

```

---

## Part 3: Opportunities & Use Cases

* **Zero Trust Segmenting:** Place an NGFW between your Web tier and Database tier inside the vRack to inspect "East-West" traffic.
* **Hybrid Cloud VPN:** Use the NGFW as a VPN endpoint to connect your on-premise office to the OVHcloud vRack without using public IPs for your servers.
* **Advanced IDPS:** Use the NGFW's superior Intrusion Detection (IPS) to protect sensitive workloads that require deeper inspection than basic Security Groups can provide.

---

## Part 4: Technical Q&A

**Q1: Why is Port Security a common point of failure?**
**A:** OpenStack's default security only allows traffic from the specific IP/MAC assigned to the VM. A firewall routes traffic *for other IPs*. Without disabling Port Security, the network thinks the firewall is "spoofing" and drops the packets.

**Q2: Can I use the same vRack for Bare Metal?**
**A:** Yes. You can have an NGFW VM in the Public Cloud filtering traffic for a **Bare Metal (Dedicated)** server in the same vRack. This is a unique OVHcloud advantage.

**Q3: How do I handle the Public IP failover?**
**A:** You assign an **Additional IP** to the cluster. When a failover occurs, the active node sends a Gratuitous ARP (GARP). The vRack detects this and immediately re-routes the public traffic to the new MAC address.