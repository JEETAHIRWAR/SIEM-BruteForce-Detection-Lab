# Log Analysis

## Log Location (Inside Docker Container)

Access container:

docker exec -it <container_id> /bin/bash

Check logs:

ls /var/log/apache2

Files found:
access.log
error.log

---

## View Logs

cat /var/log/apache2/access.log

---

## Detection Method

Search for brute force attempts:

grep "vulnerabilities/brute" /var/log/apache2/access.log

---

## Observations

- Multiple login attempts detected
- Same IP repeated multiple times
- HTTP 200 responses observed
- Repeated failed login indicators

Attack Source IP: Kali Linux
Target IP: 192.168.223.145
Port: 8080

---

## Conclusion

Logs clearly show repeated login attempts from same IP.
This indicates brute force behavior.