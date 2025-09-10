# Phishing Detection & Incident Response Lab (Microsoft Brand Spoofing)

This project demonstrates the end-to-end detection and response workflow for a phishing campaign targeting internal users with spoofed Microsoft branding.  
The lab simulates real-world SOC operations, including **mail server configuration (Postfix/Dovecot)**, Splunk log ingestion, phishing detection, and incident response.  

The mail server setup is documented separately in [mail_server.md](mail_server.md), showcasing Postfix/Dovecot configuration, message delivery, and log forwarding that enabled realistic SOC monitoring.

---

## Objectives
- Configure a Postfix/Dovecot mail server and Thunderbird client to simulate a corporate mail environment  
- Launch a spoofed phishing campaign (`micros0ft.com`) using SWAKS from Kali Linux  
- Ingest Postfix logs into Splunk Enterprise for monitoring  
- Build dashboards, alerts, and detection queries to identify phishing activity  
- Execute full incident response lifecycle: detection, containment, eradication, recovery, lessons learned  
- Document findings in a professional SOC Playbook and Incident Ticket  

---

## Lab Architecture
![Network Diagram](network_diagram.png)

**Components**
- **Kali Linux** → Attacker (phishing email sender via SWAKS)  
- **Ubuntu (Postfix/Dovecot + Splunk)** → Mail server, SIEM ingestion  
- **Thunderbird Client** → User mailbox for phishing delivery & quarantine  
- **Splunk** → Centralized detection, dashboards, and alerting  

---

## Repository Structure
```
phishing-detection-lab/
│
├── README.md                # Main project overview
├── playbook.md              # Phishing Incident Response Playbook
├── incident_ticket.md       # SOC-style incident ticket
├── mail_server.md           # Postfix/Dovecot setup & screenshots
├── network_diagram.png      # Architecture diagram
│
├── screenshots/
│   ├── attacks/             # SWAKS commands & phishing delivery
│   ├── ir/                  # Containment & recovery
│   ├── logs/                # Raw mail & Splunk logs
│   ├── splunk/              # Dashboards & detections
│   ├── alerts/              # Triggered alerts
│   └── mail_server/         # Postfix/Dovecot configs & message proof


```

---

## Key Deliverables
- [Playbook](playbook.md): Step-by-step phishing incident response workflow  
- [Incident Ticket](incident_ticket.md): SOC-style ticket documenting indicators, impact, containment & recovery actions  
- [Mail Server](mail_server.md): Postfix/Dovecot setup, delivery validation, Splunk integration  
- Splunk Dashboard: Real-time detection of phishing attempts  
- Network Diagram: Visual overview of lab environment  

---

## Skills Demonstrated
- SIEM: Splunk Enterprise – log collection, SPL queries, dashboards, alerts  
- Email Infrastructure: Postfix, Dovecot, Thunderbird client setup  
- Phishing Simulation: SWAKS-based email delivery  
- Incident Response: Detection, containment, recovery, documentation  
- SOC Documentation: Playbook, Ticketing, Executive Summary   

---

## References
- [NIST 800-61: Computer Security Incident Handling Guide](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf)  
- [CISA Phishing Guidance](https://www.cisa.gov/news-events/news/avoiding-social-engineering-and-phishing-attacks)  
- [Microsoft Security Documentation – Phishing Protection](https://learn.microsoft.com/en-us/microsoft-365/security/office-365-security/anti-phishing-protection)  