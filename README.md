

**Authorized Lab-Based Penetration Test (DVWA & Metasploitable)**

**** Project Overview****

This repository documents my **Final Capstone Activity** for the **Ethical Hacking Program**, conducted in a controlled and authorized lab environment. The project demonstrates a full **attack chain**, starting from web application vulnerabilities and escalating to internal network compromise through poor security configurations.

All activities were performed **ethically**, **legally**, and strictly for **educational purposes**.



**Target Environment**

**In-Scope Networks**

* `10.5.5.0/24` – Web Application & Internal Servers
* `192.168.0.0/24` – Internal Linux Hosts & SMB Services

**Test Type**

* Authorized Lab-Based Penetration Test
* Platforms: **DVWA** & **Metasploitable**



**Tools & Techniques Used**

* Manual SQL Injection
* OWASP Nikto
* Nmap
* SMB Client
* Wireshark
* Credential reuse & lateral movement techniques


** Methodology**

The assessment followed a structured penetration testing approach:

1. **Reconnaissance & Enumeration**
2. **Vulnerability Identification**
3. **Exploitation**
4. **Post-Exploitation & Lateral Movement**
5. **Analysis & Documentation**
6. **Remediation Recommendations**



** Key Technical Findings**

 SQL Injection & Credential Exfiltration

* **Target:** `10.5.5.12` (DVWA)
* **Vulnerability:** Union-Based SQL Injection
* **OWASP Category:** A03:2021 – Injection
* **Impact:** Extraction of user credentials due to lack of input sanitization
* **Extracted Hash:**


  5f4dcc3b5aa765d61d8327deb882cf99
  ```
* **User:** `smithy`



 **Weak Password Storage & SSH Access**

* MD5 hashing enabled rapid password cracking
* Reused credentials allowed unauthorized SSH access
* Sensitive file exposed: `my_passwords.txt`



 **Web Server Misconfigurations****

* **Tool:** Nikto
* Outdated Apache version
* Directory indexing enabled:

  * `/config/`
  * `/docs/`
* Configuration files exposed within web root



**Insecure SMB Shares**

* **Target:** `10.5.5.14` (gravemind.pc)
* Open ports: `139`, `445`
* Anonymous SMB access with **READ/WRITE** permissions
* Sensitive files accessible without authentication



 **PCAP Analysis & Information Disclosure**

* **Target IP:** `10.5.5.11`
* HTTP traffic captured using Wireshark
* Directory listing enabled at `/data/`
* Sensitive file discovered: `user_accounts.xml`



 **Remediation Summary**

* Implement prepared/parameterized SQL queries
* Enforce strong password hashing (bcrypt/argon2)
* Apply least privilege & unique credentials per system
* Disable directory indexing and anonymous SMB access
* Store secrets outside web root
* Enforce HTTPS and encrypt sensitive data
* Conduct regular vulnerability scanning and logging



**Conclusion**

This capstone demonstrates how a **single SQL Injection vulnerability** can escalate into a **full network compromise** when combined with weak authentication, poor password practices, and misconfigured services. The project highlights the importance of defense-in-depth and proactive security controls.

 **Disclaimer:**
This project was conducted in a controlled lab environment for educational purposes only. No real-world systems were harmed or targeted.

