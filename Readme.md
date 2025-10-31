#  Cyber Security Internship – Task 8  
### **Task Name:** Identify and Remove Suspicious Browser Extensions / VPN Hands-on  
### **Objective:**  
To gain hands-on experience using a Virtual Private Network (VPN) and understand its role in securing communication and protecting online privacy.

---

##  Tools Used
- **VPN Client:** ProtonVPN (Free Tier)  
- **Verification Site:** [https://whatismyipaddress.com](https://whatismyipaddress.com)  
- **System:** Kali Linux  

---

##  Steps Followed

### **Step 1: Sign Up and Install**
- Created a free account on [ProtonVPN](https://protonvpn.com/).  
- Downloaded and installed the ProtonVPN client for Linux.  

### **Step 2: Connect to a VPN Server**
- Logged into ProtonVPN and connected to a **Canada (Vancouver)** server.  
- The VPN client showed a “Connected” status.

### **Step 3: Verify IP Address**
- Opened [whatismyipaddress.com](https://whatismyipaddress.com).  
- The IP address changed successfully, confirming the VPN tunnel was active.  

**New IP after connection:**  
IPv4: 212.104.215.145
Location: Vancouver, British Columbia, Canada
ISP: DataCamp Limited


### **Step 4: Encryption and Privacy Check**
- Verified that all network traffic was encrypted (HTTPS + VPN).  
- Websites loaded securely with a changed IP address.

### **Step 5: Disconnect and Comparison**
- Disconnected VPN and checked IP again — it reverted to the original ISP IP.  
- Browsing speed improved slightly when VPN was disconnected.

---

##  Understanding VPNs

### **What is a VPN?**
A **Virtual Private Network (VPN)** encrypts your internet connection and routes it through a secure server, masking your real IP address.

### **How a VPN Protects Privacy**
- Encrypts data between your device and the internet.  
- Hides your IP from websites and ISPs.  
- Prevents tracking and data theft on public Wi-Fi.

### **Difference Between VPN and Proxy**
| Feature | VPN | Proxy |
|----------|-----|--------|
| Encryption | ✅ Yes | ❌ No |
| IP Masking | ✅ Yes | ✅ Yes |
| Speed | ⚠️ Slightly slower | ⚡ Faster |
| Security Level | 🔒 High | 🔓 Low |

### **Common VPN Protocols**
- **OpenVPN** – Reliable and open-source.  
- **WireGuard** – Fast and modern.  
- **IKEv2/IPSec** – Stable on mobile networks.

### **Limitations**
- Slight speed reduction due to encryption.  
- Does not guarantee full anonymity.  
- Some websites block VPN IPs.

---

##  Screenshots
| Description | Screenshot |
|--------------|-------------|
| IP after connecting to VPN | ![VPN Connected – IP Changed](./ea21aa46-1ea2-4543-bb62-9f2cccc1196f.png) |

---

##  Summary
The VPN connection successfully masked the original IP and encrypted all network traffic.  
This demonstrates how VPNs play a vital role in ensuring **privacy, anonymity, and secure communication** in cybersecurity.

---

##  Author
**Name:** *Pavan Kumar S*  
**Internship:** Cyber Security Internship – Task 8  
**Date:** *31 October 2025*  
