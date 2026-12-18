# Zero-Logon-TryHackMe
This is Write up of Zero Logon — TryHackMe Challenge , level > hard , type offensive 

In this room, I explored the ZeroLogon vulnerability (CVE-2020-1472), a critical vulnerability affecting the Netlogon Remote Protocol (NRPC) in Windows Server environments.

The vulnerability allows an attacker in a controlled lab environment to compromise the Domain Controller due to a weakness in the Netlogon authentication process.

Throughout this lab, I focused on understanding the vulnerability, analyzing its Proof of Concept (PoC), identifying the Domain Controller, and investigating domain account information.

Task 2 – Installing Impacket

The first step was preparing the environment and installing Impacket.

Impacket is a Python collection of tools used for interacting with network protocols, particularly in Windows and Active Directory environments.

I created an isolated Python environment to avoid dependency conflicts and installed Impacket inside it.

The main objective of this task was to make sure the required tools were available before moving to the practical part.
run this code before task 3 :
 python3 -m venv impacketEnv
 source impacketEnv/bin/activate
 python3 -m pip install --upgrade pip
 python3 -m pip install impacket

Task 3 – Understanding the Proof of Concept

Before running the lab, I examined the ZeroLogon PoC and reviewed the technical explanation provided by the room.

One important part was understanding the Netlogon method responsible for changing machine account passwords.

Questions & Answers

1. What method allows us to change passwords over NRPC?

Answer: NetrServerPasswordSet2

2. What are the required fields for this method according to Microsoft Documentation?

Answer:

primaryName,accountName,secureChannelType,computerName,authenticator,returnAuthenticator,clearNewPassword

3. What is the Opnum of this method?

Answer: 30

4. Modify the PoC

I reviewed the provided Proof of Concept and applied the modifications required by the room instructions.

This helped me understand how the vulnerable Netlogon method is used within the attack.

Task 4 – Lab It Up!

Now it was time to investigate the target machine and collect information about its Active Directory environment.

### 1. Network Enumeration

I started the enumeration phase by performing a service and version detection scan against the target machine using Nmap.

**Command:**

```bash
nmap -sV -sC <TARGET_IP>
```

**Scan Results:**

```text
PORT     STATE SERVICE       VERSION
53/tcp   open  domain        Simple DNS Plus
88/tcp   open  kerberos-sec  Microsoft Windows Kerberos
389/tcp  open  ldap          AD LDAP (Domain: hololive.local)
445/tcp  open  microsoft-ds?
5985/tcp open  http          Microsoft HTTPAPI (WinRM)
```

**Analysis:**

The scan revealed several services commonly associated with Windows Active Directory environments.

- **53 – DNS:** Used for domain name resolution.
- **88 – Kerberos:** Authentication protocol used in Active Directory.
- **389 – LDAP:** Used to access and manage directory information.
- **445 – SMB:** Windows file sharing and network communication.
- **5985 – WinRM:** Windows Remote Management over HTTP.

The enumeration results helped identify the target as a Domain Controller and revealed the following information:


Question

Answer

NetBIOS name of the Domain Controller

DC01

NetBIOS domain name

HOLOLIVE

Domain being attacked

hololive.local

The results helped identify the target Domain Controller and the Active Directory domain.

2. Understanding the ZeroLogon Vulnerability

After identifying the Domain Controller, I examined the provided PoC in the context of the lab.

The vulnerability is related to improper handling of authentication in the Netlogon protocol.

The successful validation of the vulnerability demonstrated that the target was susceptible to ZeroLogon.

3. Extracting Domain Information
download poc from this link : git clone https://raw.githubusercontent.com/SecuraBV/CVE-2020-1472/master/zerologon_tester.py

After the lab's vulnerability validation stage, I moved to the credential investigation phase.

The objective was to examine the domain's account information and identify the Local Administrator's NTLM hash.

Question: What is the Local Administrator's NTLM hash?

Answer: The NTLM hash returned in the lab's credential extraction output is : 3f3ef89114fb063e3d7fc23c20f65568

4. Identifying Domain Admin Accounts

Next, I reviewed the collected domain account information to determine how many Domain Admin accounts existed.

Question: How many Domain Admin accounts are there?

Answer: 2

5. Retrieving the Root Flag

The final objective was to verify administrative access in the lab and locate the root flag.

The flag was located on the Administrator's Desktop.

Root Flag:

THM{Zer0Log0nD4rkTh1rty}




