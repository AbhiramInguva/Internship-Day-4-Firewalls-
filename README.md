# Internship-Day-4-Firewalls-# 🛡️ Firewall Configuration Project: Theory and Practice

This repository documents a practical exercise in Linux firewall management using the `iptables` utility, complemented by a theoretical deep dive into fundamental firewall concepts.

---

## 📚 Firewall Theory: Q&A

### 1. What is a firewall?

A firewall is a network security system that monitors and controls incoming and outgoing network traffic based on a set of configurable security rules. Its primary purpose is to establish a barrier between a trusted internal network (or host) and an untrusted external network, such as the Internet. Firewalls inspect data packets and determine whether to allow or block them based on criteria like source/destination IP addresses, port numbers, and protocol type. 

### 2. Difference between Stateful and Stateless Firewall?

| Feature | Stateful Firewall | Stateless Firewall |
| :--- | :--- | :--- |
| **Connection Context** | **Maintains a "state table"** of active network connections. | Filters packets solely based on the information in **each individual packet**. |
| **Inspection** | Filters based on both packet header info and the **state of the connection** (e.g., if it's a response to an outbound request). | Filters based only on packet header fields (IP, port, protocol). |
| **Security** | More intelligent and dynamic. Can detect suspicious behavior by tracking high numbers of incomplete connection attempts. | Simpler and faster but less secure for complex networks. Requires rules for both inbound *requests* and inbound *responses*. |

### 3. What are inbound and outbound rules?

In the context of firewall management, rules are defined based on the direction of the traffic relative to the protected network or device.

* **Inbound Rules:** Dictate the permission or restriction of **incoming data traffic** that is attempting to enter the network or device, usually originating from an external source like the internet. These are crucial for preventing unauthorized access and cyberattacks.
* **Outbound Rules:** Dictate the permissions and restrictions for data traffic **leaving** a network or device and heading towards external destinations. These rules help prevent data leaks, unauthorized transmission, and the spread of malware from an infected device.

### 4. How does UFW simplify firewall management?

UFW stands for **Uncomplicated Firewall** and acts as a user-friendly frontend to the complex `iptables` utility. It simplifies management by:

* **Simple Syntax:** It abstracts away the complex, verbose syntax of raw `iptables` commands.
* **Secure Defaults:** By default, UFW denies all incoming connections and allows all outgoing connections, creating a secure baseline for most servers.
* **Application Profiles:** It integrates with application profiles (e.g., `OpenSSH`, `Nginx`) allowing rules to be created by service name instead of manual port numbers.

### 5. Why block port 23 (Telnet)?

Port 23 is used by the **Telnet** protocol, which allows remote access to systems and devices. Telnet is highly insecure and should be blocked because it transmits all data, **including login credentials**, in **plain text** without encryption. Blocking this port prevents attackers from easily eavesdropping, intercepting sensitive information, and launching brute-force attacks. The secure alternative is **SSH (Secure Shell)**, which uses encryption.

### 6. What are common firewall mistakes?

Common configuration errors can severely undermine network security:

* **Overly Permissive Rules:** Using broad rules like "any-to-any" access instead of adhering to the principle of **least privilege** (only allowing what is absolutely necessary).
* **Failing to Remove Expired Rules:** Leaving temporary rules (sometimes called "zombie rules") added for troubleshooting or patching, which can open unintentional backdoors.
* **Lack of Documentation:** Failing to document why a rule was created, making future audits difficult and leading to policy bloat.
* **Shadowed Rules:** Creating rules that are never used because an earlier, broader rule overrides them, which can lead to misinterpretation of the true policy behavior.

### 7. How does a firewall improve network security?

A firewall acts as a critical first line of defense to external threats, malware, and hackers. It improves security by:

* **Monitoring and Filtering:** Inspecting and authenticating all data packets in network traffic (both incoming and outgoing) based on established rules.
* **Preventing Unauthorized Access:** Blocking external threats like DoS attacks, viruses, and hackers from gaining access to sensitive data and systems.
* **Controlling Outbound Data:** Enforcing policies to restrict certain types of outgoing traffic, which mitigates insider threats and data exfiltration.

### 8. What is NAT in firewalls?

**NAT (Network Address Translation)** is a technique often implemented on a firewall or router to enable devices on a private network to share a single public IP address.

* **Security Benefit:** A NAT firewall provides a layer of security by **hiding the internal network's actual private IP addresses** from the outside world. Internet traffic is only allowed to pass through if a device on the private network explicitly requested it, which protects the internal network's identity and helps prevent attacks that target specific IP addresses.

---

## 💻 Project Documentation: `iptables` Exercise

### Project Goal
To demonstrate auditing, implementation, testing, and restoration of basic packet filtering rules using `iptables` on a Linux host.

### Environment
* **Operating System:** Kali Linux (Utilized `iptables` directly after confirming `ufw` and `firewalld` were unavailable.)
* **Tool:** `iptables`

### Commands and Steps Executed

| Step | Action | Command Used | Purpose |
| :--- | :--- | :--- | :--- |
| **1 & 2** | List initial rules | `sudo iptables -L -v -n` | Confirmed default `ACCEPT` policy and no custom rules. |
| **3** | Add Port 23 BLOCK rule | `sudo iptables -A INPUT -p tcp --dport 23 -j DROP` | Blocked incoming Telnet traffic. (`-A` added to the end of the chain). |
| **5** | Insert Port 22 ALLOW rule | `sudo iptables -I INPUT 1 -p tcp --dport 22 -j ACCEPT` | Explicitly allowed SSH, inserting (`-I`) at rule position **1** to ensure it was processed before the DROP rule. |
| **4** | Test the block | `nc -z -v 127.0.0.1 23` | Confirmed the Port 23 rule was working (connection timed out/failed due to DROP). |
| **6** | Delete Port 23 rule | `sudo iptables -D INPUT 2` | Restored the system by deleting the block rule first. |
| **6** | Delete Port 22 rule | `sudo iptables -D INPUT 1` | Completed restoration by deleting the final rule. |

### Final State Verification

The system was verified to be fully restored to its initial state (no custom rules):

```bash
sudo iptables -L -v -n

# Expected Output:
Chain INPUT (policy ACCEPT ... )
# No custom rules listed below
