# Wazuh-to-Splunk SOC Monitoring Lab — YARA & SSH Brute-Force Detection

![Wazuh SOC Monitoring Dashboard](screenshots/07-soc-dashboard.PNG)

An end-to-end Security Operations Center (SOC) home lab demonstrating endpoint telemetry collection, File Integrity Monitoring (FIM), custom YARA signature detection, SSH brute-force detection, and dark-mode visual analytics inside **Splunk Enterprise Dashboard Studio**.

---

## Architecture Overview

```text
[ Kali-Linux (192.168.19.131) ] ──(FIM / YARA / SSH Attack)──┐
[ AD-Server (Wazuh Agent)     ] ──(Endpoint Telemetry)───────┤
                                                             ▼
                                            [ Wazuh-Server (192.168.19.130) ]
                                            Manager + Alert Engine (alerts.json)
                                                             │
                                                             ▼
                                            [ Splunk-Server (192.168.19.129:8000) ]
                                            Index: wazuh-alerts | Dashboard Studio
```


📄 **Full Lab Report:** [Wazuh-to-Splunk SOC Monitoring.pdf](Wazuh-to-Splunk%20SOC%20Monitoring%20Lab%20Manual.pdf)


## 👤 Author

**Muhammad Aarish**
