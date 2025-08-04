Cyber Security Internship - Task 1: Scanning Local Network for Open Ports

Objective: Learn to discover open ports on devices in your local network to understand
network exposure.

---

Tools I Used:
 Nmap: To perform the port scan.

---

My Network Setup:
IP Address of my device:'10.61.114.206'
Subnet: '10.61.114.0/24'

This means all devices in the range from `10.61.114.1` to `10.61.114.254` could be scanned.

---
Step to finish this task:

Step 1: Open CMD and type "ipconfig" to find the ip address

Step 2:I ran the following command in the terminal:

Nmap -sS 10.61.114.0/24 -oN scan_results.txt

Step 3: Make the folder that contains the scan_results.txt and readme file 

step 4: push into the GitHub repo


---
 
The output was saved in a text file called `scan_results.txt`.

---

What I Found

Active Devices:
1. 10.61.114.54  
   - Open Port: 53/tcp  
   - Service: domain(DNS)

2. 10.61.114.206 (my machine)  
   - Open Ports:  
     - 135/tcp → MSRPC  
     - 139/tcp → NetBIOS  
     - 445/tcp → SMB (Microsoft-DS)

---
What's in This Repo
- `scan_results.txt`: The actual output of the Nmap scan.
- `README.md`: This documentation explaining what I did and what I learned.

---
