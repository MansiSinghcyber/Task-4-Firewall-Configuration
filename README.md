# Task-4-Firewall-Configuration
# 🛡️ Task 4 – Firewall Configuration and Traffic Filtering Using UFW

## 📌 Project Overview

This project demonstrates the basic configuration and management of a Linux host-based firewall using **UFW (Uncomplicated Firewall)**. The objective is to understand how firewall rules are created, modified, verified, and removed to control network traffic.

The task includes:

- Installing and verifying UFW
- Enabling the firewall
- Blocking an insecure service (Telnet - Port 23)
- Allowing a secure service (SSH - Port 22)
- Verifying firewall rules
- Removing test rules
- Understanding how firewalls filter network traffic

---

# 🎯 Objective

The primary objective of this project is to gain practical experience with firewall configuration and understand how network traffic is filtered using predefined security rules.

Upon completion of this task, the user will be able to:

- Understand firewall fundamentals
- Configure inbound firewall rules
- Allow and deny network ports
- Verify active firewall rules
- Restore firewall configuration
- Understand practical network security concepts

---

# 📖 Introduction

A **firewall** is a network security mechanism that monitors and controls incoming and outgoing network traffic based on predefined security rules.

Firewalls protect systems from:

- Unauthorized access
- Port scanning
- Malware communication
- Exploitation attempts
- Remote attacks

Linux uses **Netfilter** as the packet filtering framework.

**UFW (Uncomplicated Firewall)** provides a simplified interface for configuring Netfilter without requiring complex iptables commands.

---

# 🏗 Architecture

```
                    Internet
                        │
                        │
          ┌────────────────────────┐
          │ Incoming Network Packet │
          └────────────┬───────────┘
                       │
                       ▼
              ┌────────────────┐
              │     UFW         │
              │ Firewall Rules  │
              └───────┬─────────┘
                      │
        ┌─────────────┴─────────────┐
        │                           │
        ▼                           ▼
 Allowed Packet               Blocked Packet
        │                           │
        ▼                           ▼
 Linux System                 Packet Dropped
```

---

# 🔄 Firewall Packet Filtering Flow

```
              Packet Arrives
                     │
                     ▼
        Is Firewall Enabled?
                │
        ┌───────┴────────┐
        │                │
       No               Yes
        │                │
        ▼                ▼
 Packet Allowed     Check Rules
                          │
             ┌────────────┴─────────────┐
             │                          │
        Rule Matches?                 No Match
             │                          │
      ┌──────┴───────┐                 │
      │              │                 │
    Allow          Deny                │
      │              │                 │
      ▼              ▼                 ▼
 Packet Passes   Packet Blocked    Default Policy
```

---

# 🛠 Tools Used

- Kali Linux
- UFW (Uncomplicated Firewall)
- Linux Terminal
- GitHub

---

# ⚙️ Commands Used

## Check UFW Version

```bash
ufw --version
```

---

## Install UFW (If Not Installed)

```bash
sudo apt update

sudo apt install ufw
```

---

## Check Firewall Status

```bash
sudo ufw status verbose
```

---

## Enable Firewall

```bash
sudo ufw enable
```

---

## Block Telnet (Port 23)

```bash
sudo ufw deny 23
```

---

## Allow SSH

```bash
sudo ufw allow 22
```

---

## View Firewall Rules

```bash
sudo ufw status numbered
```

---

## Delete Test Rule

```bash
sudo ufw delete deny 23
```

OR

```bash
sudo ufw delete 2
```

---

## Verify Final Configuration

```bash
sudo ufw status
```

---

# 📂 Practical Workflow

```
Start
   │
   ▼
Check UFW Installation
   │
   ▼
Check Firewall Status
   │
   ▼
Enable Firewall
   │
   ▼
Block Port 23
   │
   ▼
Allow Port 22
   │
   ▼
Verify Rules
   │
   ▼
Test Configuration
   │
   ▼
Remove Test Rule
   │
   ▼
Verify Final Rules
   │
   ▼
Finish
```
---

# 🔐 Why Block Port 23?

Port 23 is used by the **Telnet** protocol.

Problems with Telnet:

- Sends passwords in plain text
- No encryption
- Easy to sniff using packet analyzers
- Vulnerable to Man-in-the-Middle attacks
- Considered obsolete

Instead, SSH (Port 22) should always be used.

---

# 🔑 Why Allow SSH?

SSH provides:

- Encrypted communication
- Secure authentication
- Remote administration
- File transfer (SCP/SFTP)
- Secure shell access

---

# 🔍 Understanding UFW

UFW is a frontend for **iptables** that simplifies firewall management.

Instead of writing complex iptables commands like:

```
iptables -A INPUT -p tcp --dport 23 -j DROP
```

You simply write:

```
sudo ufw deny 23
```

---

# 📊 Advantages

✅ Easy to configure

✅ Beginner friendly

✅ Lightweight

✅ Built on Linux Netfilter

✅ Supports IPv4 and IPv6

✅ Easy rule management

✅ Secure by default

✅ Minimal resource usage

---

# ⚠️ Limitations

- Linux only
- Less flexible than raw iptables/nftables
- Limited advanced packet inspection
- Not designed for enterprise perimeter firewalls
- Requires root privileges for configuration

---

# ❌ Disadvantages

- Basic compared to enterprise firewalls
- Limited graphical interface
- Cannot replace IDS/IPS solutions
- Does not inspect encrypted application-layer traffic
- Misconfigured rules may accidentally block legitimate services

---

# 🧠 Learning Outcomes

After completing this task, I learned:

- Firewall fundamentals
- Network packet filtering
- Linux firewall administration
- UFW command-line usage
- Difference between allowing and blocking ports
- Importance of secure protocols
- Firewall rule verification
- Restoring firewall configuration

---

# ✅ Conclusion

This project provided practical experience in configuring and managing a Linux host-based firewall using UFW. By enabling the firewall, blocking the insecure Telnet service (Port 23), allowing secure SSH access (Port 22), verifying the active rules, and restoring the firewall configuration, the project demonstrated the fundamental concepts of network traffic filtering and firewall administration. It also reinforced the importance of securing network services, minimizing the attack surface, and following security best practices. The knowledge gained from this task forms a strong foundation for advanced topics such as intrusion detection, enterprise firewall management, security monitoring, and network defense.
