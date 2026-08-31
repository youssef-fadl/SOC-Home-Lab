# 🛡️ SOC Home Lab: Suricata IDS & Elastic Stack Integration

> ⚠️ **Educational Purpose Only**: This project is designed for educational and research purposes only. Do not use these techniques in production environments or against networks you do not own or have explicit permission to test.

A lightweight, containerized SOC Home Lab optimized for low-resource environments. This project demonstrates how to monitor network traffic, detect intrusions using Suricata, and visualize security events in Kibana.

---

## 📋 Table of Contents

- [Introduction](#-introduction)
- [Architecture](#%EF%B8%8F-architecture)
- [Prerequisites](#-prerequisites)
- [Step 1: Environment Preparation (PowerShell)](#step-1-environment-preparation-powershell)
- [Step 2: Deploying ELK Stack via Docker](#step-2-deploying-elk-stack-via-docker)
- [Step 3: Configuring Parrot OS & Suricata](#step-3-configuring-parrot-os--suricata)
- [Step 4: Attack Simulation & Detection](#step-4-attack-simulation--detection)
- [Step 5: Kibana Visualization](#step-5-kibana-visualization)
- [Challenges & Solutions](#-challenges--solutions)
- [Future Enhancements](#-future-enhancements)
- [Conclusion](#-conclusion)

---

## 📌 Introduction

The goal of this project is to build a functional Security Operations Center (SOC) lab using minimal resources. By leveraging Docker and WSL2, we host the Elastic Stack to analyze logs forwarded from a Parrot OS virtual machine running Suricata IDS.

**Key Features:**

- ✅ Real-time Network Intrusion Detection (IDS)
- ✅ Centralized Log Management with Elasticsearch
- ✅ Automated environment setup via PowerShell
- ✅ Resource-friendly architecture (optimized for 8GB RAM)
- ✅ Step-by-step attack simulation guide

---

## 🏗️ Architecture

The following diagram illustrates the data flow from the endpoint to the dashboard:

![Network Security Logging Architecture](images/architecture.png)

**Data Flow:**

1. **Parrot OS VM** runs Suricata IDS/IPS and Filebeat.
2. **Filebeat** harvests and forwards logs via HTTP to Elasticsearch.
3. **Elasticsearch** (Docker container on port 9200) receives and indexes logs.
4. **Kibana** (Docker container on port 5601) visualizes the security events.

```
[Parrot OS (Suricata + Filebeat)] 
        ↓ (HTTP - eve.json logs)
[Elasticsearch (Docker - Port 9200)]
        ↓
[Kibana Dashboard (Docker - Port 5601)]
```

---

## 🔧 Prerequisites

| Requirement | Description                         |
| :---------- | :---------------------------------- |
| **RAM**     | 8GB Minimum (16GB Recommended)      |
| **OS**      | Windows 10/11 with WSL2 enabled     |
| **Tools**   | Docker Desktop, VMware / VirtualBox |
| **VM**      | Parrot OS ISO                       |
| **Storage** | 20GB free space minimum             |
| **CPU**     | 4 cores minimum (6+ recommended)    |

> 💡 **Tip**: If you have limited RAM (8GB), the docker-compose.yml is already optimized with `ES_JAVA_OPTS=-Xms512m -Xmx512m` to reduce Elasticsearch memory usage.

---

## 🚀 Step-by-Step Implementation

### Step 1: Environment Preparation (PowerShell)

Run the provided PowerShell script to automate the system configuration. The script checks for and installs the following components if they are not already present:

- **Virtualization Support:** Enables the Virtual Machine Platform and Hyper-V features.
- **WSL2:** Installs Windows Subsystem for Linux (Version 2).
- **Docker Desktop:** Downloads and installs the latest Docker environment.

> [!CAUTION]
> **CRITICAL: AUTOMATIC SYSTEM REBOOT**
> This script will **automatically restart** your computer to finalize the installation of system features. **Please save all your work and close all applications before running the script.**

#### How to Run (Execution Instructions)

**Option A - Right-click method:**

1. Download the `scripts/powershell.ps1` file to your computer.
2. Right-click on the file `powershell.ps1`.
3. Select **Run with PowerShell**.

![SOC Lab Diagram](images/openPS1.png)

**Option B - Command Line method:**

```powershell
Set-ExecutionPolicy RemoteSigned -Scope Process
.\scripts\powershell.ps1
```

**The script will:**

- ✅ Enable Virtual Machine Platform & Hyper-V
- ✅ Install WSL2
- ✅ Install Ubuntu distribution
- ✅ Install Docker Desktop
- ✅ Download and run `docker-compose.yml`
- ⚠️ **Note:** The script will automatically restart your computer.

> **Note:** If you receive a script execution error, run `Set-ExecutionPolicy RemoteSigned -Scope Process` then try again.

### Step 2: Deploying ELK Stack via Docker

The PowerShell script automatically deploys the stack, but you can also do it manually:

```bash
# Navigate to the project directory
cd /workspace

# Start the containers
docker-compose up -d

# Verify containers are running
docker ps

# Check logs
docker-compose logs -f
```

**Access Points:**

- **Kibana:** `http://localhost:5601`
- **Elasticsearch:** `http://localhost:9200`

> 💡 **Tip:** To find your Docker Host IP (needed for Filebeat configuration):
> ```powershell
> # On Windows PowerShell
> ipconfig | findstr "Default Gateway"
> 
> # Or check WSL2 IP
> wsl hostname -I
> ```

### Step 3: Configuring Parrot OS & Suricata

#### 3.1 Install Parrot OS on VM:

Download Parrot OS:
- [Parrot LXQt Edition - Direct Download](https://mirrors.mit.edu/parrot/iso/7.2/Parrot-spin-lxqt-7.2_amd64.iso)
- [VirtualBox Installation Guide](https://www.parrotsec.io/docs/virtualization/install-parrot-on-virtualbox)

#### 3.2 Install Suricata on Parrot VM:

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Suricata
sudo apt install suricata -y

# Update Suricata rules
sudo suricata-update

# Verify installation
suricata --version
```

#### 3.3 Create Log Directory:

```bash
mkdir -p ~/soc-homelab/suricata-logs
```

#### 3.4 Configure Suricata:

**Option A - Live Mode (Monitor Network Interface):**

```bash
# Identify your network interface
ip route show | grep default | awk '{print $5}'

# Edit Suricata configuration
sudo nano /etc/suricata/suricata.yaml

# Change the interface line to match your interface (e.g., eth0, ens33)
# Find af-packet section and set:
# af-packet:
#   - interface: eth0

# Start Suricata in live mode
sudo suricata -c /etc/suricata/suricata.yaml -i eth0 -l ~/soc-homelab/suricata-logs
```

**Option B - Offline Mode (Analyze PCAP File):**

```bash
# Analyze PCAP file
sudo suricata -c /etc/suricata/suricata.yaml -r /path/to/capture.pcap -l ~/soc-homelab/suricata-logs
```

#### 3.5 Install and Configure Filebeat:

```bash
# Download Filebeat (check latest version)
curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-8.8.0-amd64.deb
sudo dpkg -i filebeat-8.8.0-amd64.deb

# Configure Filebeat to monitor Suricata logs
sudo nano /etc/filebeat/filebeat.yml
```

Add this configuration to `filebeat.yml`:

```yaml
filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /home/youruser/soc-homelab/suricata-logs/eve.json
    json.keys_under_root: true
    json.add_error_key: true
    json.message_key: event

output.http:
  url: "http://<DOCKER_HOST_IP>:9200/_bulk"
  username: ""
  password: ""
```

> ⚠️ **Important:** Replace `<DOCKER_HOST_IP>` with your actual Docker host IP address (use the commands from Step 2 to find it).

Start Filebeat:

```bash
sudo filebeat -e -c /etc/filebeat/filebeat.yml
```

### Step 4: Attack Simulation & Detection

Generate malicious traffic to trigger Suricata alerts:

#### 4.1 Nmap Stealth Scan:

```bash
# From another machine or the Parrot VM itself
nmap -sS <Target_IP>
nmap -A -p- <Target_IP>
```

#### 4.2 HTTP Brute Force:

```bash
# Install Hydra
sudo apt install hydra -y

# Run brute force attack (replace with your test target)
hydra -l admin -P /usr/share/wordlists/rockyou.txt http-post-form "<Target_IP>/login.php:user=^USER^&pass=^PASS^:F=incorrect"
```

#### 4.3 Generate Web Attacks:

```bash
# SQL Injection simulation
curl "http://<target>/page.php?id=1' OR '1'='1"

# XSS simulation
curl "http://<target>/search?q=<script>alert('XSS')</script>"

# Directory traversal
curl "http://<target>/../../etc/passwd"
```

### Step 5: Kibana Visualization

#### 5.1 Create Index Pattern:

1. Open Kibana at `http://localhost:5601`.
2. Go to **Stack Management** > **Index Patterns** (or **Data Views** in newer versions).
3. Create index pattern: `suricata-*` or `filebeat-*`.
4. Select the `@timestamp` field as the time filter.

#### 5.2 Recommended Dashboards:

| Dashboard | Type | Configuration |
|-----------|------|---------------|
| **Top Alert Categories** | Data Table | Grouped by `event.category` or `alert.category` |
| **Source vs Destination IP** | Heatmap | Columns: `src_ip`, Rows: `dest_ip` |
| **Event Severity Levels** | Pie Chart | Grouped by `alert.severity` |
| **Timeline of Alerts** | Line Chart | X-axis: `@timestamp`, Y-axis: Count |
| **Top Signatures Triggered** | Horizontal Bar | Grouped by `alert.signature` |

#### 5.3 Sample Kibana Queries (Lucene):

```lucene
# View all alerts
event.module: suricata

# High severity alerts (Severity 1 = Critical)
alert.severity: 1

# Specific attack type
alert.category: "Attempted Information Leak"

# Traffic from specific IP
src_ip: "192.168.1.100"

# SQL Injection attempts
alert.signature: *"SQL"*

# Port scan detection
event.category: "Network Scan"
```

---

## 🔍 Challenges & Solutions

| Challenge | Solution |
| :-------- | :------- |
| **High RAM usage by Elastic Stack** | Optimized `jvm.options` and limited Docker memory to 1GB: `ES_JAVA_OPTS=-Xms512m -Xmx512m` |
| **Networking between VM and Docker** | Configured Bridge Adapter and used host IP for communication. Ensure VM and Docker are on the same network. |
| **Suricata not detecting attacks** | Updated rules with `suricata-update` and verified interface configuration. Check logs at `/var/log/suricata/`. |
| **Filebeat not shipping logs** | Verified log file paths, checked Filebeat service status (`sudo systemctl status filebeat`), ensured network connectivity to Elasticsearch. |
| **WSL2 integration issues** | Enabled WSL integration in Docker Desktop settings (Settings → Resources → WSL Integration). |
| **Elasticsearch connection refused** | Ensure Elasticsearch is fully started (wait 30-60 seconds). Check with `docker-compose logs elasticsearch`. |
| **Permission denied on log files** | Run `chmod 755 ~/soc-homelab/suricata-logs` and ensure Filebeat user has read access. |

---

## 🚀 Future Enhancements

This project serves as a foundation for more advanced security operations. Planned improvements include:

- [ ] **Custom Kibana Dashboards**: Pre-built JSON dashboard templates for quick import
- [ ] **Advanced Attack Scenarios**: APT simulation, lateral movement detection
- [ ] **Threat Intelligence Integration**: Integrate MISP or OTX feeds with Suricata
- [ ] **Automated Response**: Implement Suricata IPS mode with automated blocking
- [ ] **Logstash Pipeline**: Add Logstash for advanced log parsing and enrichment
- [ ] **Machine Learning**: Use Elastic ML for anomaly detection
- [ ] **Multi-VM Architecture**: Simulate enterprise network with multiple subnets
- [ ] **Alerting Rules**: Configure Kibana alerting for critical events
- [ ] **Docker Network Isolation**: Separate container networks for better security

> 💡 **Contributions Welcome**: Feel free to fork this repository and submit pull requests with your own enhancements!

---

## 🏁 Conclusion

This lightweight lab successfully demonstrates how containerized security tools can provide enterprise-grade visibility without heavy hardware requirements. It serves as a solid foundation for:

- 🎓 **Learning**: Understanding IDS/IPS concepts and SIEM architecture
- 🧪 **Testing**: Safely testing attack techniques and detection rules
- 📊 **Visualization**: Creating meaningful security dashboards
- 🔮 **Future Growth**: Expanding into active incident response (IPS) and advanced threat hunting

**Happy Hunting! 🛡️**
