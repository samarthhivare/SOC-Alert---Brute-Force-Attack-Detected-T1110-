# SOC-Alert---Brute-Force-Attack-Detected-T1110-
SOC Threat Detection Lab: Simulating an SMB Brute-Force password attack using Kali Linux (crackmapexec) and detecting failed logon spikes (EventCode 4625) in Splunk SIEM mapped to MITRE ATT&amp;CK T1110.


---

## Practical 2: SMB Brute-Force Password Attack Detection (MITRE ATT&CK: T1110)

### Incident Overview
- **Attack Type:** Credential Access — SMB Brute-Force Attack
- **MITRE ATT&CK Mapping:** [T1110 - Brute Force](https://mitre.org)
- **Attacker Machine (Source):** Kali Linux (`192.168.233.150`)
- **Target Endpoint (Destination):** Windows Server 2019 (`WIN-80QAJO8C168` / `192.168.233.132`)
- **Log Source & Event ID:** Windows Security Logs (`EventCode=4625` - An account failed to log on)


### Attack Simulation (Kali Linux)
Simulated an automated dictionary attack targeting the `Administrator` account over SMB (Port 445) using NetExec (`nxc`) and the `rockyou.txt` wordlist:

--- bash
crackmapexec smb 192.168.233.132 -u Administrator -p /usr/share/wordlists/rockyou.txt


### Threat Detection & SPL Query (Splunk SIEM)
Identified a sudden spike in failed logon attempts (Logon Type 3) from a single external IP address using the following SPL queries:

--- spl
index=main EventCode=4625 | stats count by host, Account_Name, Source_Network_Address, Failure_Reason

--- spl
index=main EventCode=4625 | timechart span=30s count by Source_Network_Address


### Incident Investigation (5 Ws) & Remediation
- **Who:** Unauthorized source IP `192.168.233.150`.
- **What:** Executed hundreds of failed authentication attempts against the `Administrator` account.
- **When:** Observed a sharp spike within a 30-second window.
- **Where:** Target host `WIN-80QAJO8C168` (`192.168.233.132`) via SMB protocol.
- **Remediation:** Configured a scheduled Splunk alert rule (`SOC Alert - Brute Force Attack Detected`) to trigger when failed logons exceed 15 attempts, verified no subsequent `EventCode=4624` (successful logon) occurred, and recommended enforcing an Account Lockout Policy.

### Investigation Proofs
#### 1. Brute-Force Attack Execution on Kali Linux
[Brute Force Attack](1_Practical2_Rockyou_Attack.png)

#### 2. Splunk Detection & Summary Table (`EventCode=4625`)
[Splunk 4625 Detection](2_Practical2_Splunk_4625.png)

[Summary Table](3_Practical2_Summary_Table.png)

#### 4. Automated Splunk Alert Rule & Visuallization
[Splunk Alert](4_Practical2_Visuallization.png)
