# Wazuh SIEM & File Integrity Monitoring (FIM) Home Lab

## 📌 Project Overview
This repository documents the deployment and configuration of an open-source Security Information and Event Management (SIEM) home lab using **Wazuh**. The objective of this lab is to centralize log collection, detect system intrusions, and monitor real-time file system changes on a Windows endpoint.

* **Reference Guide:** *WAZUH Home Lab - SIEM and File Integrity Monitoring* by Royden Rebello (The Social Dork)
* **Core Capabilities Implemented:** Log Analysis, File Integrity Monitoring (FIM), Intrusion Detection, Vulnerability Detection, and Real-Time Alerting

---

## 🏗️ Lab Architecture
The environment consists of a virtualized Linux server acting as the central manager and a Windows host acting as the monitored endpoint:

| Component | Host Environment | Role |
| :--- | :--- | :--- |
| **Wazuh Manager** | Ubuntu Server 20.04+ (VirtualBox) | Collects, indexes, analyzes, and stores security data from agents. |
| **Wazuh Agent** | Windows (Host Machine) | Collects local logs and system events and forwards them to the manager. |

* **Network Configuration:** VirtualBox is configured using a **Bridged Adapter** to place the Ubuntu VM on the same local subnet as the Windows host, enabling direct bidirectional communication.

---

## 🛠️ Prerequisites
* Oracle VirtualBox installed on the host machine
* Ubuntu Server 20.04+ VM with internet access and bridged networking
* Administrative privileges on the Windows host

---

## 🚀 Step-by-Step Deployment

### Phase 1: Install Wazuh Manager (Ubuntu VM)
1. **Import the Wazuh GPG Key** to verify package authenticity:
   ```bash
   curl -s https://wazuh.com | sudo gpg --dearmor -o /usr/share/keyrings/wazuh-archive-keyring.gpg
   ```
2. **Download and Run the All-in-One Installation Script** (installs Manager, Indexer, and Dashboard interactively):
   ```bash
   curl -sO https://wazuh.com && sudo bash ./wazuh-install.sh -a -i
   ```
3. **Retrieve VM IP & Access the Dashboard**:
   * Run `ifconfig` (or `ip a`) on Ubuntu to identify the local IP address.
   * Navigate to `https://<ubuntu-vm-ip>` in a browser, bypass the self-signed certificate warning, and log in using the auto-generated admin credentials.

### Phase 2: Install & Register the Windows Agent
1. **Install the Agent:** Download the official Wazuh Windows Agent `.msi` installer and run it with default settings on the Windows host.
2. **Generate the Registration Key (Ubuntu Manager)**:
   ```bash
   sudo /var/ossec/bin/manage_agents
   ```
   * Press `A` to add a new agent and assign a name (e.g., `WindowsHost`).
   * Leave the IP address blank for dynamic assignment.
   * Press `E` to extract the authentication key and copy it.
3. **Bind the Agent (Windows Host)**:
   * Open the **Wazuh Agent Manager GUI** from the Windows Start Menu.
   * Enter the Ubuntu VM's IP address in the Manager IP field and paste the copied authentication key.
   * Click **Save** and restart the Wazuh Agent service.

### Phase 3: Configure Real-Time File Integrity Monitoring (FIM)
1. Open the agent configuration file on the Windows host as an Administrator:
   ```text
   C:\Program Files (x86)\ossec-agent\ossec.conf
   ```
2. Locate the `<syscheck>` configuration block and add a target directory for real-time monitoring:
   ```xml
   <directories realtime="yes">C:\Users\<YourUsername>\Test</directories>
   ```
3. Save the configuration file and restart the Wazuh Agent service to apply changes.

---

## ✅ Verification & Testing
1. **Agent Connectivity:** Log into the Wazuh Dashboard, navigate to **Agents**, and confirm `WindowsHost` displays an **Active** status.
2. **FIM Alert Generation:** Create, modify, and delete sample files inside the monitored `Test` directory.
3. **Log Inspection:** Navigate to the **Integrity Monitoring** module in the Wazuh Dashboard to verify that file creation, modification, and deletion events generate real-time alerts.

---

## 💼 Key Skills Demonstrated
* **SIEM Administration:** Deployed and configured a multi-component Wazuh stack on Ubuntu Linux.
* **Endpoint Security & Telemetry:** Enrolled a Windows endpoint via cryptographic agent keys and configured XML-based Syscheck policies.
* **Virtualization & Networking:** Configured bridged virtual networking for host-to-guest security telemetry.
