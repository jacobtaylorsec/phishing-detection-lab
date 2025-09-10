# Phishing Incident Response Playbook (Lab – Microsoft Brand Spoofing)

## 1. Purpose
Standardized workflow to detect, analyze, contain, and recover from **phishing email attacks** in a controlled lab environment.  
Audience: Tier 1–2 SOC analysts, with escalation to Tier 3 if required.

---

## 2. Scope
- **Target System:** Postfix/Dovecot Mail Server + Thunderbird Client  
- **Attack Vector:** Phishing email impersonating Microsoft (credential-harvesting lure)  
- **Log Sources:** Postfix logs, Maildir, Splunk SIEM, Thunderbird client  
- **Potential Impact:** Credential theft, mailbox persistence, account takeover (simulated)

---

## 3. Detection

### 3.1 Primary Indicators
- Spoofed sender domain: `micros0ft.com` instead of `microsoft.com`  
- **Urgent subject line:** “Action Required: Verify Your Account Immediately”  
- Fake Microsoft branding (logo, email body design)  
- Embedded link → credential-harvesting page  

### 3.2 Evidence (Screenshots)
- **Attack delivery via SWAKS:**  
  ![SWAKS Command](screenshots/attacks/01_kali_swaks_command.png)  
  ![SWAKS Result](screenshots/attacks/02_kali_swaks_result.png)

- **Phishing email delivered to Thunderbird:**  
  ![Inbox Phish Email](screenshots/attacks/03_thunderbird_inbox_phish_email.png)  
  ![Phish Email Body](screenshots/attacks/04_thunderbird_phish_email.png)  
  ![Email Headers](screenshots/attacks/05_thunderbird_email_headers.png)

- **Raw logs in Splunk:**  
  ![Raw Phishing Logs](screenshots/logs/01_splunk_raw_phishing_logs.png)

- **Splunk detections:**  
  ![Suspicious Senders](screenshots/splunk/01_splunk_suspicious_senders.png)  
  ![Senders Table](screenshots/splunk/02_splunk_senders_table.png)  
  ![Targeted Recipients](screenshots/splunk/03_splunk_targeted_recipients.png)  
  ![Email Flow Table](screenshots/splunk/04_splunk_email_flow_table.png)  
  ![Phishing Dashboard](screenshots/splunk/05_splunk_phishing_dashboard.png)  
  ![Triggered Alerts](screenshots/alerts/01_splunk_alerts_triggered.png)

---

## 4. Analyst Decision Aid (Tier-1 Flow)

```mermaid
flowchart TD
  A[Phishing email delivered to user mailbox] --> B{Suspicious sender domain?}
  B -- Yes --> C[Check subject/body: urgency, spoofed Microsoft branding]
  B -- No --> D[Analyze headers: SPF/DKIM/DMARC alignment]
  D --> E{Alignment failed?}
  E -- Yes --> C
  E -- No --> F[Review URL/link in body]
  C --> G{Credential-harvest indicators present?}
  F --> G
  G -- Yes --> H[Escalate to Tier 2 and initiate containment]
  G -- No --> I[Close as benign lab test & document]
  H --> J[Quarantine phishing emails in Thunderbird]
  J --> K[Reset affected user credentials]
  K --> L[Enforce MFA; verify no inbox rules]
  L --> M[Document incident & update metrics]
```

---

## 5. Containment
- Quarantine phishing emails from Thunderbird client  
- Block spoofed sender domains (`micros0ft.com`)  
- Remove malicious emails from Maildir  

*Screenshots:*  
![Thunderbird Quarantine](screenshots/ir/01_thunderbird_quarantine_phish_email.png)  
![Quarantine Cleared](screenshots/ir/02_terminal_quarantine_folder_cleared.png)  

---

## 6. Recovery
- Reset credentials for affected user  
- Enforce MFA on user accounts  
- Verify mailbox integrity (no persistence rules/tokens)  

*Screenshots:*  
![Password Reset](screenshots/ir/03_terminal_password_reset_mario.png)  
![MFA Enforced](screenshots/ir/04_terminal_mfa_enforced_mario.png)  

---

## 7. Timeline & Escalation

**Timeline**  
- 19:29 – Phishing email delivered via SWAKS  
- 19:33 – Analyst observed suspicious subject/headers  
- 19:40 – Splunk alerts triggered
- 19:40 – Reports of user clicks 
- 19:50 – Containment: quarantined malicious email in Thunderbird  
- 20:10 – Recovery: password reset + MFA enforced  
- 20:20 – Closure and documentation completed  

**Escalation Path**  
- **Tier 1:** Review suspicious email in Thunderbird, confirm spoof indicators  
- **Tier 2:** Execute containment, validate recovery steps  
- **Tier 3:** Forensics and broader threat hunting if required  

---

## 8. User Communication (Template)

**Subject:** Security Notice – Phishing Email Identified  

Dear Team,  

A phishing email impersonating Microsoft with the subject **“Action Required: Verify Your Account Immediately”** was detected in our environment. The message was delivered to multiple mailboxes, and while most were successfully quarantined, a small number of users interacted with the email. One account entered credentials, which were immediately reset.  

If you received this email and clicked the link or entered your credentials, please contact **IT Security** immediately.  

**Remember:**  
- Do not trust urgent requests for credentials  
- Always verify sender addresses carefully  
- Report suspicious messages immediately using the **Report Message** button in Outlook  

Thank you for your vigilance,  
**IT Security Team**  

---

## 9. Metrics
- **MTTD (Mean Time to Detect):** ~10 minutes (delivery → Splunk alert)  
- **MTTR (Mean Time to Respond):** ~40 minutes (delivery → recovery complete)  
- **Emails sent/delivered:** 20  
- **Users targeted:** 20  
- **Quarantined successfully:** 18/20  
- **Users who clicked:** 3  
- **Users who entered credentials:** 1 (credentials reset immediately; no unauthorized access observed)  


---

## 10. Lessons Learned

**Technical**  
- Domain spoofing bypassed basic controls and reached multiple users  
- Splunk detection rules successfully flagged suspicious sender domains, but alerts must be tuned for faster correlation across recipients  

**User Awareness**  
- Despite security training, several users clicked the phishing link, and one entered credentials  
- Reinforcement of phishing awareness is needed, with emphasis on urgency + spoofed branding tactics  

**Process**  
- Manual quarantine and remediation were effective but delayed full removal  
- Automation of quarantine workflows should be prioritized to reduce exposure window and MTTR  
- MFA and credential resets prevented escalation from the single credential submission   

## 11. SOC Ticket

A detailed incident ticket has been documented separately:  
➡️ See [incident_ticket.md](incident_ticket.md) for the full record.  

**Quick Summary**  

| Field          | Details                                   |
|----------------|-------------------------------------------|
| **ID**        | SOC-2025-09-09-001                        |
| **Type**      | Phishing – Microsoft Brand Spoofing       |
| **Severity**  | High                                      |
| **Status**    | Closed                                    |
| **Opened**    | 2025-09-09 19:29                          |
| **Closed**    | 2025-09-09 20:20                          |
| **Handler**   | Jacob Taylor (Tier 1 SOC Analyst)         |
| **Delivered** | 20 (18 quarantined, 3 clicked, 1 submitted credentials) |

---


## 12. Executive Summary

On **September 9, 2025**, the SOC investigated a phishing campaign impersonating Microsoft with the subject line *“Action Required: Verify Your Account Immediately.”* The attack targeted 20 users using the spoofed domain `micros0ft.com`.  

Splunk alerts triggered quickly, enabling analysts to identify the campaign. Containment actions quarantined 18 of the 20 messages, but three users clicked the malicious link, and one submitted credentials. Immediate recovery steps included resetting the compromised credentials, enforcing MFA, and confirming mailbox integrity.  

The incident was contained with no evidence of lateral movement or unauthorized access. **Business impact was minimal**, but the event underscores the ongoing risk of credential-harvesting campaigns. The case highlights the importance of rapid detection, automated quarantine capabilities, and continued user awareness training to reduce susceptibility to phishing tactics.  

---

## 13. References
- [NIST 800-61: Computer Security Incident Handling Guide](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf)  
- [CISA – Avoiding Social Engineering and Phishing Attacks](https://www.cisa.gov/news-events/news/avoiding-social-engineering-and-phishing-attacks)  
- [Microsoft – Anti-Phishing Protection](https://learn.microsoft.com/en-us/microsoft-365/security/office-365-security/anti-phishing-protection)  

