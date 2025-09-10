# Mail Server Setup – Postfix & Dovecot

This document details the configuration of the Postfix/Dovecot mail server used in the phishing detection lab.  
The server provided a realistic email infrastructure for phishing delivery, mailbox access, and log ingestion into Splunk.  

---

## 1. Purpose
- Simulate a corporate mail server for phishing delivery and detection.  
- Provide SMTP relay (Postfix) and IMAP mailbox access (Dovecot).  
- Enable Thunderbird client connectivity for realistic user interaction.  
- Generate mail logs for ingestion into Splunk.  

---

## 2. Configuration

### 2.1 Postfix Installation Config
- Installed Postfix as the SMTP mail transfer agent (MTA).  
- Configured hostname: `mail.micros0ft.com` (spoofed domain for phishing simulation).  
- Enabled Maildir storage format for per-user inboxes.  
- Restricted relay to the local lab network only.  

*Screenshot:*  
![Postfix Install Config](screenshots/mail_server/01_postfix_install_config.png)  

---

### 2.2 Postfix Main Configuration (main.cf)
- Configured core parameters inside `main.cf`.  
- Specified domain mappings, relay restrictions, and mailbox format.  
- Enabled logging to `/var/log/mail.log` for Splunk ingestion.  

*Screenshot:*  
![Postfix Main Config](screenshots/mail_server/02_postfix_main_cf.png)  

---

### 2.3 Dovecot Service Status
- Installed and enabled Dovecot for IMAP/POP3 access.  
- Mail location: `Maildir:~/Maildir`.  
- Integrated with system users (`mario`, `jacob`).  
- Verified service was active and running.  

*Screenshot:*  
![Dovecot Service Status](screenshots/mail_server/03_dovecot_service_status.png)  

---

## 3. Message Delivery

### 3.1 Mail Log Delivery
- Verified that phishing messages sent from Kali via SWAKS reached the Postfix server.  
- Logs confirmed successful handoff and routing to the recipient mailbox.  

*Screenshot:*  
![Mail Log Delivery](screenshots/mail_server/04_postfix_mail_log_delivery.png)  

---

### 3.2 Maildir New Message
- Verified delivery by checking the recipient’s Maildir (`/home/mario/Maildir/new`).  
- Phishing email successfully stored in mailbox for retrieval by Thunderbird.  

*Screenshot:*  
![Maildir New Message](screenshots/mail_server/05_maildir_new_message.png)  

---

## 4. Integration with Splunk
- Configured Splunk Universal Forwarder to monitor `/var/log/mail.log`.  
- Postfix log events ingested into Splunk for analysis.  
- Enabled dashboards, correlation searches, and alerts based on these logs.  

---

## 5. Lessons Learned
- Configuring Postfix + Dovecot in Maildir mode provides a clean and realistic mailbox simulation for phishing testing.  
- Direct integration with Thunderbird client allows realistic detection and response exercises.  
- Forwarding Postfix logs to Splunk enables effective detection, dashboards, and automated alerts.  
