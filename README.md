# fortigate-network-securitymonitoring
Real-time FortiGate firewall log monitoring using Ubuntu RSYSLOG, Grafana Alloy, Loki and Grafana dashboards for centralized security monitoring and log analysis.

# 🛡️ Real-Time Network Security Monitoring and Firewall Log Analysis Using FortiGate, RSYSLOG, Grafana, Loki & Alloy

<p align="center">
  <img src="https://img.shields.io/badge/Project-Completed-success?style=for-the-badge" alt="Project Status"/>
  <img src="https://img.shields.io/badge/Platform-Ubuntu%20Linux-orange?style=for-the-badge" alt="Ubuntu"/>
  <img src="https://img.shields.io/badge/Firewall-FortiGate-red?style=for-the-badge" alt="FortiGate"/>
  <img src="https://img.shields.io/badge/Monitoring-Grafana-orange?style=for-the-badge" alt="Grafana"/>
  <img src="https://img.shields.io/badge/Log%20Storage-Loki-yellow?style=for-the-badge" alt="Loki"/>
</p>

## 📌 Project Overview

This project implements a centralized network security monitoring solution to collect, process, store, and visualize FortiGate firewall logs using an Ubuntu Linux host machine.

The solution uses **RSYSLOG** to receive forwarded firewall logs from FortiGate, **Grafana Alloy** to collect and forward log data, **Grafana Loki** for centralized log storage, and **Grafana** to visualize firewall activity through interactive monitoring dashboards.

The primary objective is to improve network visibility, simplify firewall log analysis, and provide a centralized monitoring environment for observing network traffic and security-related events.

This project demonstrates practical implementation of Linux administration, firewall log management, centralized logging, monitoring infrastructure, and security event analysis.

## 🎯 Project Objectives

- Configure Ubuntu Linux as a centralized firewall log monitoring server.
- Implement RSYSLOG to receive FortiGate firewall logs.
- Establish a log collection pipeline using Grafana Alloy.
- Configure Grafana Loki for centralized log storage.
- Integrate Loki with Grafana as a log data source.
- Develop interactive dashboards for firewall log visualization.
- Monitor network traffic and available firewall security events.
- Perform log analysis using LogQL.
- Understand centralized network security monitoring architecture.

## 🏗️ System Architecture

The project follows a centralized log monitoring architecture.

### Architecture Diagram

```mermaid
flowchart TD

    A["FortiGate Firewall<br/>Log Generation"]

    B["Ubuntu Linux Host<br/>Central Monitoring Server"]

    C["RSYSLOG<br/>Syslog Receiver"]

    D["Grafana Alloy<br/>Log Collection & Processing"]

    E["Grafana Loki<br/>Log Storage"]

    F["Grafana<br/>Monitoring Dashboard"]

    G["Network Traffic"]
    H["Application Control"]
    I["Web Filtering"]
    J["IDS / IPS"]
    K["Malware Monitoring"]

    A -->|"Syslog Forwarding"| B
    B --> C
    C --> D
    D --> E
    E --> F

    F --> G
    F --> H
    F --> I
    F --> J
    F --> K

    style A fill:#b42318,color:#ffffff
    style B fill:#2563eb,color:#ffffff
    style C fill:#2563eb,color:#ffffff
    style D fill:#2563eb,color:#ffffff
    style E fill:#d4a017,color:#111111
    style F fill:#e879f9,color:#111111
```

### Data Flow Explanation

**1. FortiGate Firewall**

FortiGate generates firewall logs containing network activity, traffic information, application control events, and available security events.

**2. Ubuntu Linux Host**

An Ubuntu Linux machine acts as the centralized log monitoring server and receives forwarded firewall logs.

**3. RSYSLOG**

RSYSLOG receives the forwarded syslog messages and writes them to the configured log destination.

**4. Grafana Alloy**

Grafana Alloy collects the configured RSYSLOG log files and forwards the collected log streams to Grafana Loki.

**5. Grafana Loki**

Loki stores the incoming log streams and makes them available for querying and analysis.

**6. Grafana**

Grafana connects to Loki and visualizes the collected firewall logs through monitoring dashboards.

### Complete Log Pipeline

```text
FortiGate Firewall
        |
        | Syslog Forwarding
        v
Ubuntu Linux Host
        |
        v
RSYSLOG Server
        |
        v
Grafana Alloy
        |
        v
Grafana Loki
        |
        v
Grafana Dashboard
        |
        v
Firewall Log Analysis
```

## 🧰 Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Ubuntu Linux | Host operating system |
| FortiGate Firewall | Firewall and security log generation |
| RSYSLOG | Syslog reception and log management |
| Grafana Alloy | Log collection and forwarding |
| Grafana Loki | Centralized log storage |
| Grafana | Dashboard development and visualization |
| LogQL | Log querying and analysis |
| Docker | Container deployment, where applicable |
| Git & GitHub | Version control and project documentation |

## ⭐ Key Features

### 1. Centralized Firewall Log Collection

- Collects forwarded FortiGate firewall logs.
- Uses Ubuntu Linux as the central monitoring host.
- Receives logs through the configured syslog transport.

### 2. Log Collection and Processing

- Uses RSYSLOG for receiving firewall logs.
- Uses Grafana Alloy to collect configured log sources.
- Forwards log streams to Grafana Loki.

### 3. Centralized Log Storage

- Stores collected firewall logs in Grafana Loki.
- Supports log searching and filtering.
- Enables historical log analysis according to configured retention.

### 4. Interactive Security Monitoring

Developed Grafana dashboards for monitoring available firewall information, including:

- Network Traffic Monitoring
- Application Control Monitoring
- Web Filter Monitoring
- IDS / IPS Event Monitoring
- Malware Event Monitoring

### 5. Log Analysis

- Uses LogQL to query firewall log streams.
- Filters logs based on available fields and values.
- Supports investigation of firewall activity and security events.

## ⚙️ Installation and Configuration Guide

This section describes the implementation workflow.

### Prerequisites

Before starting the implementation, ensure the following requirements are available:

- Ubuntu Linux machine.
- FortiGate firewall with administrative access.
- Network connectivity between FortiGate and Ubuntu.
- RSYSLOG package.
- Grafana Alloy.
- Grafana Loki.
- Grafana.
- Docker, if using container-based deployment.

### Step 1: Prepare Ubuntu Linux

Update the package repository:

```bash
sudo apt update
sudo apt upgrade -y
```

Install RSYSLOG:

```bash
sudo apt install rsyslog -y
```

Verify RSYSLOG installation:

```bash
sudo systemctl status rsyslog
```

### Step 2: Configure RSYSLOG

Configure RSYSLOG to receive syslog messages from the FortiGate firewall.

The configuration should define:

- Syslog input protocol.
- Listening port.
- Incoming log source.
- Log file destination.
- Appropriate file permissions.

Example of a basic UDP syslog input configuration:

```bash
module(load="imudp")
input(type="imudp" port="514")
```

Save the configuration in the appropriate RSYSLOG configuration file.

Validate the configuration:

```bash
sudo rsyslogd -N1
```

Restart the service:

```bash
sudo systemctl restart rsyslog
```

Verify service status:

```bash
sudo systemctl status rsyslog
```

**Note:** The above is an example UDP configuration. Use TCP instead if your actual FortiGate forwarding setup uses TCP. Configure the actual port and firewall rules according to your environment.

### Step 3: Configure FortiGate Syslog Forwarding

Configure FortiGate to forward selected firewall logs to the Ubuntu Linux host.

Required configuration details:

| Parameter | Description |
|---|---|
| Destination | Ubuntu Linux host IP |
| Protocol | Actual configured syslog protocol |
| Port | Actual RSYSLOG listening port |
| Log Categories | Selected firewall log categories |
| Source | FortiGate firewall |

After configuring log forwarding, verify whether RSYSLOG receives the incoming firewall logs.

Example:

```bash
sudo tail -f /var/log/syslog
```

Replace the path with your actual FortiGate log destination if you configured a separate log file.

### Step 4: Verify Incoming Firewall Logs

Check RSYSLOG service:

```bash
sudo systemctl status rsyslog
```

Check listening ports:

```bash
sudo ss -lunp
sudo ss -ltnp
```

Monitor service logs:

```bash
sudo journalctl -u rsyslog -f
```

Confirm that FortiGate messages are reaching the configured log destination.

### Step 5: Configure Grafana Alloy

Grafana Alloy is responsible for collecting the configured RSYSLOG log source and forwarding logs to Loki.

The implementation may include:

- Log file discovery.
- Log file collection.
- Processing stages, if configured.
- Label assignment.
- Loki write configuration.

Relevant Alloy components include:

```text
local.file_match
loki.source.file
loki.process
loki.write
```

These components should only be included in the configuration where required.

Verify Alloy service status using the actual installation method.

For a systemd installation:

```bash
sudo systemctl status alloy
```

For a Docker installation:

```bash
docker ps
```

### Step 6: Configure Grafana Loki

Configure Grafana Loki as the centralized log storage backend.

Important configuration areas:

- Loki server endpoint.
- Storage configuration.
- Retention settings.
- Network connectivity.
- Log ingestion.

Verify that Grafana Alloy can communicate with the Loki endpoint.

Example local endpoint:

```text
http://localhost:3100
```

Use the actual reachable endpoint in your environment.

### Step 7: Configure Grafana

Open Grafana using the configured address.

Example:

```text
http://localhost:3000
```

Then:

1. Log in to Grafana.
2. Navigate to Connections or Data Sources.
3. Add a Loki data source.
4. Enter the correct Loki endpoint.
5. Save and test the data source.
6. Open Explore.
7. Select Loki.
8. Query the available firewall log streams.
9. Create dashboards and panels.

### Step 8: Verify the Complete Pipeline

Confirm each component independently:

| Component | Verification |
|---|---|
| FortiGate | Firewall logs generated and forwarded |
| RSYSLOG | Incoming logs received |
| Ubuntu | Log files accessible |
| Alloy | Configured log source collected |
| Loki | Log streams successfully ingested |
| Grafana | Log queries return expected results |

## 📊 Grafana Dashboard Documentation

The project uses Grafana dashboards to visualize collected firewall logs.

### 1. Network Traffic Monitoring

**Objective:** Monitor available network traffic information from FortiGate logs.

Possible dashboard panels:

- Total firewall log events.
- Allowed traffic.
- Blocked traffic.
- Network traffic trends.
- Source IP information.
- Destination IP information.

### 2. Application Control Monitoring

**Objective:** Monitor application control events generated by FortiGate.

Possible dashboard panels:

- Application categories.
- Application activity.
- Allowed application events.
- Blocked application events.
- Application usage trends.

### 3. Web Filter Monitoring

**Objective:** Analyze available web filtering events.

Possible dashboard panels:

- Web filtering activity.
- Blocked URL events.
- URL categories.
- Web filtering trends.
- Security-related web access events.

### 4. IDS / IPS Monitoring

**Objective:** Monitor available intrusion detection and prevention events.

Possible dashboard panels:

- IDS events.
- IPS events.
- Intrusion-related log activity.
- Security event trends.
- Available threat classifications.

### 5. Malware Monitoring

**Objective:** Analyze malware-related firewall events.

Possible dashboard panels:

- Malware detection events.
- Malware categories.
- Blocked malware activity.
- Malware-related trends.

**Dashboard validation:** Each panel must be backed by actual firewall events and verified Loki queries. An empty panel does not establish that an event category is working.

## 🔍 LogQL Query Examples

Grafana Loki uses LogQL to query and filter collected log streams.

### 1. View All FortiGate Logs

```logql
{job="fortigate"}
```

### 2. Search Blocked Events

```logql
{job="fortigate"} |= "blocked"
```

### 3. Search Allowed Events

```logql
{job="fortigate"} |= "allowed"
```

### 4. Search IPS Events

```logql
{job="fortigate"} |= "ips"
```

### 5. Search Malware Events

```logql
{job="fortigate"} |= "malware"
```

### Important Query Notes

The above queries are starting examples, not guaranteed production queries.

The label `job="fortigate"` must match the actual label assigned by Grafana Alloy.

The words `blocked`, `allowed`, `ips`, and `malware` must match the actual content and capitalization of your firewall logs.

For structured JSON records, try:

```logql
{job="fortigate"} | json
```

Inspect the extracted fields and build more accurate queries based on the actual log format.

For dashboards, validate each query in Grafana Explore before using it in a panel.

## 🛠️ Troubleshooting and Technical Challenges

During implementation, centralized firewall monitoring can involve several configuration and data-processing challenges.

### Challenge 1: RSYSLOG Not Receiving Firewall Logs

**Possible investigation:**

- Verify FortiGate syslog forwarding settings.
- Check network connectivity.
- Verify listening protocol and port.
- Check Ubuntu firewall rules.
- Review RSYSLOG service status.

Useful commands:

```bash
sudo systemctl status rsyslog
sudo ss -lunp
sudo ss -ltnp
sudo journalctl -u rsyslog -n 100
```

### Challenge 2: Grafana Alloy Not Collecting Logs

**Possible investigation:**

- Verify configured log file paths.
- Check file permissions.
- Validate Alloy configuration.
- Check Alloy service status.
- Review Alloy processing configuration.

### Challenge 3: Loki Not Displaying Logs

**Possible investigation:**

- Verify Alloy-to-Loki connectivity.
- Check the Loki endpoint.
- Review Alloy service logs.
- Verify Loki ingestion.
- Check stream labels.

### Challenge 4: Network Traffic Dashboard Not Displaying Data

**Possible investigation:**

- Inspect actual incoming firewall log records.
- Verify the correct log source.
- Check JSON parsing and extracted fields.
- Review LogQL filters.
- Compare the query with a working dashboard.

### Challenge 5: IPS and Malware Panels Not Displaying Data

**Possible investigation:**

- Verify whether the firewall generates the required event categories.
- Confirm that the relevant logs are forwarded.
- Check the event format.
- Review filtering conditions.
- Validate the query against actual Loki records.

**Important:** Empty panels may indicate missing source events, incorrect parsing, or query problems. Identify the actual cause before documenting a resolution.

## 🔐 Security Considerations

Security is an important part of centralized log monitoring.

Recommended practices:

- Restrict access to Grafana dashboards.
- Use strong administrative passwords.
- Avoid exposing Loki and RSYSLOG services publicly.
- Restrict syslog access to trusted network sources.
- Use appropriate firewall rules.
- Protect sensitive firewall logs.
- Avoid publishing passwords, tokens and private configuration.
- Use sanitized configuration examples.
- Consider secure transport and authenticated access where supported.

Never commit real firewall credentials, API keys, passwords, private keys, or confidential log records to GitHub.

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Ubuntu Linux administration.
- Firewall log forwarding.
- RSYSLOG configuration.
- Centralized logging architecture.
- Grafana Alloy configuration.
- Grafana Loki integration.
- LogQL query development.
- Grafana dashboard creation.
- Network security monitoring.
- Firewall event analysis.
- Technical troubleshooting.
- Monitoring pipeline implementation.

## 🚀 Future Enhancements

The following enhancements are planned for future development:

- Integrate Wazuh SIEM for advanced security monitoring.
- Implement automated email and Telegram security alerts.
- Integrate threat intelligence sources.
- Implement GeoIP-based source IP analysis.
- Improve security event correlation.
- Develop advanced network traffic analytics.
- Explore AI-assisted firewall log analysis.
- Improve anomaly detection and threat investigation workflows.

## 📁 Project Repository Structure

```text
fortigate-network-security-monitoring/
│
├── README.md
├── LICENSE
├── .gitignore
├── CHANGELOG.md
│
├── docs/
│   └── architecture.md
│
├── configuration/
│   ├── rsyslog/
│   ├── alloy/
│   └── loki/
│
├── dashboards/
│   └── fortigate-dashboard.json
│
├── screenshots/
│
└── queries/
```

The README contains the main project documentation. Additional files can be added as the project evolves.

## 👨‍💻 Author

**Rohit Dhotre**

Aspiring Cybersecurity Professional

Areas of Interest:

- Network Security
- Security Monitoring
- Linux Administration
- SOC Operations
- Firewall Log Analysis
- SIEM Technologies

🌐 **Portfolio:**  
http://rohit-dhotre-cybersec.netlify.app/

💻 **GitHub:**  
[Add your GitHub profile URL]

🔗 **LinkedIn:**  
[Add your LinkedIn profile URL]

---

## ⭐ Support

If you find this project useful or informative, consider giving this repository a star.

Your feedback and suggestions are welcome.

**Monitor. Analyze. Detect. Secure.**

