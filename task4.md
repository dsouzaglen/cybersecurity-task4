# Task 4: Setup and Use a Firewall on Windows

**Objective:**  
Configure and test basic firewall rules on a Windows system to allow or block traffic. Firewalls help protect systems from unauthorized access by controlling incoming and outgoing network traffic.

**Tools Used:**  
- Windows Defender Firewall  
- Command Prompt / PowerShell  

---

## 1. Introduction to Firewalls
A firewall monitors and controls network traffic based on predetermined security rules. It acts as a barrier between trusted internal networks and untrusted external networks.  

**Key Concepts:**  
- **Inbound Rules:** Control traffic coming into the system.  
- **Outbound Rules:** Control traffic leaving the system.  
- **Profiles:** Rules can apply to Domain, Private, or Public networks.  

---

## 2. Listing Current Firewall Rules
Before creating new rules, check existing firewall rules.  

**Steps:**  
1. Press `Windows + R`, type `wf.msc`, and press Enter.  
2. Navigate to **Inbound Rules** in the left panel.  
3. Review the current rules applied.  

**Screenshot of current rules:**  
![Current Rules](list.png)

---

## 3. Adding a Rule to Block Telnet (Port 23)
Telnet (port 23) is an unencrypted protocol and can pose a security risk. Blocking it prevents unauthorized access.  

**Steps:**  
1. In **Inbound Rules**, click **New Rule**.  
2. Select **Port → Next**.  
3. Choose **TCP**, specify port **23 → Next**.  
4. Select **Block the connection → Next**.  
5. Apply to **Domain, Private, Public → Next**.  
6. Name the rule **Block Telnet → Finish**.  

**Screenshot of adding rule:**  
![Add Rule](add.png)

---

## 4. Testing the Blocked Port
Verify that the firewall rule works by testing the port.  

**Using PowerShell:**  
```powershell
Test-NetConnection -ComputerName 127.0.0.1 -Port 23
```
**Screenshot of testing rule:**  
![Add Rule](cmd.png)

---
## 5. Removing the Test Rule

After testing, remove temporary rules to restore the firewall to its original state.

### Steps:

1.  **Right-click** the **Block Telnet** rule in the Windows Defender Firewall console.
2.  Select **Delete** or **Disable** $\to$ **Confirm** the action.
3.  Verify that the firewall rules are back to normal.

---

