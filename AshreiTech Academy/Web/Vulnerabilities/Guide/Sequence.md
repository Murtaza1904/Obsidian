### **Phase 1: Reconnaissance & Information Gathering**
| S.no | Vulnerability                            |
| ---- | ---------------------------------------- |
| 1    | Information Disclosure / Banner Grabbing |
| 2    | Vulnerable & Outdated Components         |
| 3    | Vulnerable JavaScript Libraries          |
| 4    | Server IP Exposed (Potential WAF Bypass) |
| 5    | Enabled Directory Listing                |
- Wappalyzer browser extension
- Retire.js browser extension
- ffuf CLI tool
```
ffuf -u https://localhost:8880/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt
```
### **Phase 2: Server & Security Configuration Testing**
| S.no | Vulnerability                                    |
| ---- | ------------------------------------------------ |
| 6    | HTTP Response Status Code Mismatch               |
| 7    | Server Confusion (Wrong HTTP Method)             |
| 8    | Missing Security Headers                         |
| 9    | Verbose Error Handling / Improper Error Handling |
| 10   | Debug Mode Enabled                               |
| 11   | Improper Exception Handling                      |
- shcheck CLI tool
```
shcheck.py https://localhost:8880 -d
```
### **Phase 3: SSL/TLS & Communication Security**
| S.no | Vulnerability                          |
| ---- | -------------------------------------- |
| 12   | Unencrypted Communication              |
| 13   | Missing HSTS Header / SSL Not Enforced |
| 14   | Vulnerable SSL/TLS Version             |
- sslscan
```
sslscan https://localhost:8880
```
### **Phase 4: Authentication & Account Security Testing**
| S.no | Vulnerability                       |
| ---- | ----------------------------------- |
| 15   | Username Enumeration                |
| 16   | Phone Number Enumeration            |
| 17   | SQL Injection (Login Functionality) |
| 18   | CAPTCHA Bypass                      |
| 19   | Missing Rate Limiting               |
| 20   | Password Policy Reinforcement       |
| 21   | Password Reset Without Old Password |
| 22   | Post Reset Session Behavior         |
| 23   | OTP Bypass                          |
### **Phase 5: Session Management Testing**
| S.no | Vulnerability                     |
| ---- | --------------------------------- |
| 24   | Missing HTTPOnly & Secure Flags   |
| 25   | Session ID store in local storage |
| 26   | Predictable or Weak Session IDs   |
| 27   | Session Fixation                  |
| 28   | Missing Session Expiry            |
| 29   | Session Not Invalidated on Logout |
| 30   | Session Reuse Across Users        |
### **Phase 6: Input Validation & Injection Testing**
| S.no | Vulnerability              |
| ---- | -------------------------- |
| 31   | SQL Injection              |
| 32   | Cross-Site Scripting (XSS) |
### **Phase 7: Authorization & Business Logic Testing**
| S.no | Vulnerability                          |
| ---- | -------------------------------------- |
| 33   | IDOR                                   |
| 34   | CSRF Attack                            |
| 35   | MFA Enforcement / Authorization Bypass |
### **Phase 8: Advanced Vulnerability Testing**
| S.no | Vulnerability               |
| ---- | --------------------------- |
| 36   | SSRF Attack                 |
| 37   | File Upload Vulnerabilities |
