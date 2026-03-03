# Lab Setup Documentation

## Step 1: Ubuntu Server Setup

Ubuntu installed in VMware  
Network Mode: NAT  

---

## Step 2: Docker Installation

sudo apt update
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker

Check:
docker --version

---

## Step 3: DVWA Deployment

docker pull vulnerables/web-dvwa

docker run -d -p 8080:80 vulnerables/web-dvwa

Check running container:
docker ps

---

## Step 4: Access DVWA

Browser me open kiya:

http://192.168.223.145:8080

Login:
username: admin  
password: password  

---

## Step 5: Security Level Set

DVWA security level set to LOW

---

Lab ready for attack simulation.