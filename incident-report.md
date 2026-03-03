# Incident Report

## Incident Name:
Web Brute Force Attack on DVWA

---

## Date:
03 Mar 2026

---

## Affected System:
DVWA running on Docker (Ubuntu Server)

IP: 192.168.223.145
Port: 8080

---

## Attack Type:
Brute Force Attack

---

## Attack Tool Used:
Hydra (Kali Linux)

---

## Detection Method:
Apache access.log analysis

---

## Indicators of Compromise (IOCs):

- Multiple login attempts
- Same IP repeated
- Rapid requests within short time
- Login brute endpoint accessed multiple times

---

## Impact:

Unauthorized access attempt detected.
If real system hota to account compromise ho sakta tha.

---

## Recommendations:

- Implement account lockout
- Enable rate limiting
- Enable CAPTCHA
- Enable Web Application Firewall
- Monitor logs regularly
- Integrate with SIEM tool

---

## Final Status:
Attack detected and analyzed successfully.