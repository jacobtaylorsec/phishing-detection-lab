# Incident Ticket – SOC-2025-09-09-001

**Type:** Phishing – Microsoft Brand Spoofing  
**Severity:** High **Status:** Closed  
**Opened:** 2025-09-09 19:29 **Closed:** 2025-09-09 20:20  
**Handler:** Jacob Taylor (Tier 1 SOC Analyst)  

---

## Summary
A phishing campaign impersonating Microsoft used the subject *“Action Required: Verify Your Account Immediately”* and spoofed the sender domain `micros0ft.com`. Internal users were targeted with credential-harvesting tactics.  

---

## Indicators
- **Sender:** `account-security@micros0ft.com`  
- **Domain:** spoofed (`micros0ft.com`)  
- **Subject:** “Action Required: Verify Your Account Immediately”  
- **URL:** `http://reset-password.micros0ft-login.com`  
- **Body Traits:** Spoofed Microsoft branding, urgent call-to-action  

---

## Timeline
- 19:29 – Email delivered  
- 19:33 – Analyst observed suspicious subject/headers  
- 19:40 – Splunk alert triggered  
- 19:45 – Reports of user clicks  
- 19:50 – Containment actions started  
- 20:10 – Recovery actions completed  
- 20:20 – Incident closed  

**MTTD:** ~10m **MTTR:** ~40m  

---

## Impact
- **Total sent/delivered:** 20  
- **Quarantined:** 18/20  
- **Users who clicked:** 3  
- **Users who entered credentials:** 1 (compromised account secured via immediate reset; no unauthorized access detected) 

---

## Containment Actions
- Quarantined phishing messages in Thunderbird  
- Blocked spoofed sender domain (`micros0ft.com`) at the mail gateway  
- Removed remaining phishing emails from Maildir  

---

## Recovery Actions
- Forced credential reset for compromised account  
- Enforced MFA on all affected accounts  
- Verified no malicious inbox rules or persistence mechanisms  
- Confirmed no unauthorized logins occurred  

---

## Final Status
Incident contained; no confirmed compromise beyond one credential reset.  
