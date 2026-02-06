This guide provides the granular, screen-by-screen steps for deploying an NGFW on OVHcloud. We will cover the specific manual steps in the OVHcloud Manager and Horizon, followed by the equivalent automated Terraform options.

---

# Phase 1: vRack Activation & Association

The vRack is a separate infrastructure service. Your Public Cloud project cannot "see" it until you manually link them.

### Step 1: Order the vRack (Manual)

1. Log in to the **OVHcloud Control Panel**.
2. Click the **Order** button (top right) and select **vRack**.
3. Complete the order (it is **$0.00**). Wait for the confirmation email (usually 2–5 minutes).
4. Once active, find it in the left-hand menu under **Network** > **vRack**. It will be named `pn-xxxxxx`.

### Step 2: Link Public Cloud to vRack (Manual)

1. Navigate to **Network** > **vRack**.
2. Select your vRack ID (`pn-xxxxxx`).
3. Under the **vRack management** tab, look for the **Add a service** section.
4. Find your **Public Cloud Project** in the list of "Eligible Services."
5. Click the **Add** button.
* *What happens:* This triggers a backend process that physically maps your project to that global private network.



---

# Phase 3: Networking Configuration (VLANs & Subnets)

### Step 3: Assign a VLAN & Define a Subnet (Manual)

1. Go to **Public Cloud** > **Network** > **Private Network**.
2. Click **Create a Private Network**.
3. **Step 1 (Region):** Select your instance's region (e.g., GRA11).
4. **Step 2 (Configuration):**
* Choose **vRack** (the one you just linked).
* Enter a **VLAN ID** (e.g., `10` for your "Trust" zone).
* Toggle **Subnet Management**.
* Enter your **Subnet Address** (e.g., `10.0.1.0/24`).


5. **Step 3 (DHCP):** Select **Enable DHCP** if you want automatic IPs, or **Disable** for static firewall control (recommended for NGFW).

### Step 4: The "Pro" Terraform Option

Instead of the manual steps above, this code handles the vRack network and the specific subnet creation.

```hcl
# Create the Private Network inside the vRack
resource "ovh_cloud_project_network_private" "ngfw_trust" {
  service_name = "your_project_id"
  name         = "trust-vlan-10"
  vlan_id      = 10 # Assign the VLAN ID here
  regions      = ["GRA11"]
}

# Define the Subnet for that VLAN
resource "ovh_cloud_project_network_private_subnet" "trust_subnet" {
  service_name = "your_project_id"
  network_id   = ovh_cloud_project_network_private.ngfw_trust.id
  start        = "10.0.1.2"
  end          = "10.0.1.253"
  network      = "10.0.1.0/24"
  region       = "GRA11"
}

```

---

# Phase 4: Port Security (The "Gotcha" Step)

By default, OpenStack (OVHcloud's engine) blocks any traffic where the Source IP doesn't match the VM. Since an NGFW routes traffic for *other* VMs, you **must** disable this.

### Step 5: Disable Port Security via Horizon (Manual)

1. Go to **Public Cloud** > **Users & Roles** > **Open Horizon**.
2. In Horizon, go to **Network** > **Ports**.
3. Find the port attached to your Firewall’s internal interface (look for the MAC or IP).
4. Click **Edit Port**.
5. Uncheck the box **Port Security**. Click **Update**.

### Step 6: Disable Port Security via Terraform

This is the safest method as it ensures you never forget this step.

```hcl
resource "openstack_networking_port_v2" "firewall_lan_port" {
  name                  = "ngfw-lan"
  network_id            = ovh_cloud_project_network_private.ngfw_trust.id
  port_security_enabled = false # THIS IS THE KEY
  no_security_groups    = true  # Required when port security is off
}

```

---

# Phase 5: High Availability (HA) Explained

### How HA Works in vRack

When you have two Firewalls, they need a way to move the "Gateway" role between them.

1. **VRRP/CARP:** Both nodes communicate on a dedicated "Sync" VLAN (e.g., VLAN 30).
2. **Floating IP:** You order an **Additional IP** (Failover IP) in the OVHcloud dashboard.
3. **Gratuitous ARP (GARP):** When Node A fails, Node B sends a special "GARP" packet. The vRack switch is a "True Layer 2" switch; it sees this packet and immediately updates its MAC table to send all traffic to Node B.

### Technical Q&A

**Q: Why do I need a separate "Sync" VLAN?**
**A:** If you put your HA Heartbeat on the same VLAN as your user data, a traffic spike (like a large download) could delay the heartbeat, causing a "Split Brain" where both nodes think they are active.

**Q: Can I use the same VLAN ID for different regions?**
**A:** Yes, but they won't talk to each other unless you specifically configure a "Multi-region Private Network." For this lab, stick to a **Single-region** VLAN for maximum performance and lower complexity.

**Q: Is there a limit to subnets?**
**A:** You can create up to **4,000 VLANs** per vRack. Each VLAN can have its own subnet, allowing you to build extremely complex tiered architectures (Web, App, DB, Management, etc.).