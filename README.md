# 🔍 DFIR Case Study: CryptoLocker Ransomware Investigation
![Autopsy](https://img.shields.io/badge/DFIR-Autopsy-blue)

## 📌 Project Overview
This digital forensics project simulated investigating a ransomware infection on a client's legacy system. The objective was to determine the infection vector, extract metadata and Indicators of Compromise (IOCs), and create a detailed timeline of events during the suspected window of compromise (July 20–27, 2024).

**Tools Used:**
* **Autopsy**: Primary digital forensics platform.
* **Plaso / Log2Timeline**: For timeline extraction and event correlation.
* **Recent Activity Module**: To analyze web history and user interactions.

---

# 📋 Executive Summary
Analysis of the disk image that I was provided revealed a **CryptoLocker (TeslaCrypt)** ransomware infection. The initial compromise likely occurred via a drive-by download or malicious email attachment triggered by the local `backup` user. The malware established persistence via a startup shortcut (`CryptoLocker.lnk`) and executed its payload (`svergqi.exe`) after a system reboot. File encryption officially began on **July 25, 2024, at 9:54:02 AM PDT**. Based on the timeline, this appears to be an inadvertent infection rather than an intentional insider threat.

---

# 🛑 Indicators of Compromise (IOCs)

* **Malware Hash (SHA-256)**: `3372c1edab46837f1e973164fa2d726c5c5e17bcb888828ccd7c4dfcc234a370`
* **Malware Executable**: `svergqi.exe`
* **Execution Path**: `C:\Users\backup\AppData\Roaming\svergqi.exe`
* **Persistence Mechanism**: `CryptoLocker.lnk` (Startup Folder/Desktop) 
* **Encrypted File Extension**: `.ecc`
* **Ransom Note**: `log.html` / `HELP_TO_DECRYPT_YOUR_FILES.txt`

---

# ⏱️ Investigation Timeline (July 25, 2024)

* **09:24:56 AM**: The local `backup` user logged onto the system successfully.
* **09:25:06 AM**: Hundreds of random, suspicious URLs were simultaneously logged in the Web History. (This suggests a malicious website redirection or an exploit kit was triggered).
* **09:27:47 AM**: The system initiated a shutdown/reboot sequence.
* **09:53:31 AM**: The system was started again.
* **09:53:32 AM**: The `CryptoLocker.lnk` file was confirmed present at startup, proving the malware had established persistence. This was verified via the BootCKCL.etl boot log.

        [Insert screenshot of BootCKCL.etl showing CryptoLocker.lnk here]

    09:53:45 AM: The backup user logged back into the system locally.

    09:54:01 AM: (Ransomware Execution Time): The CryptoLocker.lnk shortcut executed, launching the svergqi.exe payload from the AppData\Roaming folder.

        [Insert screenshot of Autopsy Timeline showing 09:54:01 execution here]

    09:54:02 AM: The encryption process began. Video, audio, and picture files were observed in the timeline receiving .ecc file extensions.

        [Insert screenshot of Timeline showing .ecc files here]

    09:54:05 AM: The ransom notes (log.html) and the executable's change times were updated in the file system, listing the encrypted files and contacting external IPs.

(Note: A QEMU tablet USB device was attached at 09:53:35 AM, but this simply indicated the environment was a virtual machine and was ruled out as the infection vector.)
---

# 🛡️ Remediation & Recommendations

To contain the threat and prevent future incidents, I recommended the following actions:
1. **Containment**: Immediately isolate the legacy system from the local network and re-image it from a known-good backup.
2. **Application Allowlisting**: Implement Windows AppLocker to restrict executables from launching out of user-writable directories like `AppData\Roaming`.
3. **Network Restrictions**: Legacy systems that cannot be patched should not have open internet access. Restrict outbound traffic strictly to necessary vendor update IPs via firewall rules.
4. **Privilege Auditing**: Verify whether the `backup` user truly requires local administrator privileges (Least Privilege Principle).
5. **Endpoint Security**: Deploy an EDR (Endpoint Detection and Response) solution to catch malicious executions earlier in the kill chain.
6. **User Training**: Conduct anti-phishing training to prevent accidental payload execution by employees.
