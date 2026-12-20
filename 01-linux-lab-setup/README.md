# Project 1 · Linux firewall hardening on Xubuntu

I configured UFW in a Xubuntu virtual machine and tested whether it would block an incoming TCP connection while still allowing outbound HTTPS. After a reboot, UFW was active. The guest logged blocked TCP SYN packets on port 8080, and an outbound HTTPS request returned HTTP/2 200.

## Lab setup

| Component | Configuration |
| --- | --- |
| Host | Windows with PowerShell |
| Guest | Xubuntu in Oracle VirtualBox, 1 virtual CPU |
| Network | VirtualBox NAT with a temporary forwarding rule bound to Windows loopback |
| Firewall | UFW with incoming traffic denied by default, outgoing traffic allowed by default and low-level logging |

## How I verified the configuration

| Check | Evidence | Interpretation |
| --- | --- | --- |
| Listening services | `sudo ss -tulnp` showed TCP ports 53 and 631 on loopback and UDP 5353 on wildcard addresses | The TCP listeners were local to the VM. I reviewed the Avahi UDP bindings separately because a binding alone cannot establish reachability. |
| IP forwarding | `sysctl net.ipv4.ip_forward net.ipv6.conf.all.forwarding` returned 0 for both settings | Global IPv4 and IPv6 forwarding were disabled. |
| Outbound HTTPS | `curl -sS -I --max-time 15 https://www.google.com` returned `HTTP/2 200` | The VM could reach the test site. |
| Persistence | After restarting Xubuntu, `sudo ufw status verbose` showed `Status: active` and the expected defaults | The policy survived a reboot. |
| File integrity | `sha256sum -c hardening-logs/post-hardening-final.sha256` returned six OK results | Six post-hardening files matched the hashes I had just recorded. Later firewall logs were outside that checksum list. |

## Investigating an inbound connection

I first saw three UDP block events on port 3702. Their multicast destinations were consistent with WS-Discovery. To distinguish my own test from that background traffic, I used TCP and a different destination port.

1. I temporarily forwarded Windows `127.0.0.1:18080` to TCP port `8080` in the guest.
2. In Windows PowerShell, I ran `curl.exe --max-time 10 http://127.0.0.1:18080`. The request timed out with zero bytes received.
3. In Xubuntu, I searched the kernel journal for the forwarded guest port.

```bash
sudo journalctl -k -g "UFW BLOCK.*DPT=8080" -n 5 --no-pager
```

One matching record, shortened to the relevant fields, was:

```text
[UFW BLOCK] IN=enp0s3 ... PROTO=TCP SPT=58522 DPT=8080 ... SYN
```

The timeout alone could have several causes. The matching guest log showed that UFW blocked incoming TCP connection requests on the test port. The five records used the same source and destination ports, consistent with retries. I counted them as five log entries from one test.

I saved the filtered events locally, verified the file contained five lines and removed the temporary VirtualBox forwarding rule.

## Challenges and Troubleshooting

During the implementation of this project, I encountered
several configuration, resource management and command-line
issues. The following scenarios document my investigation,
corrective actions and verification methods.

### 1. Virtual Machine Performance and Resource Management

**Problem:**  
I experienced blank screens and system responsiveness issues
while running the Xubuntu virtual machine.

**Investigation:**  
I reviewed the physical system specifications and virtual
machine resource allocation. The host system had 8 GB of RAM
and HDD-based storage.

**Corrective Action:**
- Reduced virtual CPU allocation from 2 to 1.
- Maintained approximately 3 GB of allocated RAM.
- Reviewed VirtualBox configuration settings.

**Verification:**  
The virtual machine subsequently operated successfully,
allowing me to complete the remaining laboratory activities.
The precise root cause of the earlier instability was not
conclusively established.

**Key Learning:**  
Resource allocation and host system limitations should be
considered when designing virtualized lab environments.

---

### 2. File and Directory Path Troubleshooting

**Problem:**  
While verifying collected evidence, I encountered the
following error:

```text
No such file or directory
```

**Investigation:**  
I inspected the working directory, filenames and available
evidence files using Linux navigation commands.

```bash
pwd
ls -lh
ls -lh hardening-logs/
```

**Corrective Action:**
- Verified the current working directory.
- Navigated to the correct project directory.
- Checked filenames and relative paths.
- Identified evidence files that had not yet been generated.

**Verification:**  
Confirmed the presence of the required files by listing
the directory contents and inspecting file sizes.

**Key Learning:**  
Understanding absolute paths, relative paths and directory
structures is essential for accurate evidence management.

---

### 3. Incorrect Linux Kernel Parameter

**Problem:**  
While checking IPv6 packet forwarding, I encountered
a kernel parameter lookup error.

```text
sysctl: cannot stat /proc/sys/net/ipv6/config/all/forwarding:
No such file or directory
```

**Investigation:**  
I reviewed the parameter syntax and identified that
`config` had been entered instead of `conf`.

**Incorrect parameter:**

```bash
net.ipv6.config.all.forwarding
```

**Correct parameter:**

```bash
net.ipv6.conf.all.forwarding
```

**Corrective Action:**

```bash
sysctl net.ipv4.ip_forward net.ipv6.conf.all.forwarding
```

**Verification:**

```text
net.ipv4.ip_forward = 0
net.ipv6.conf.all.forwarding = 0
```

Both global IP forwarding settings were confirmed
to be disabled.

**Key Learning:**  
Accurate command syntax and careful interpretation of
error messages are essential when auditing Linux
kernel configurations.

---

### 4. Incomplete SHA-256 Evidence Collection

**Problem:**  
The initial post-hardening checksum verification returned
only three successful results, although six evidence files
were expected.

**Investigation:**

```bash
ls -lh hardening-logs/*-after.txt
ls -lh hardening-logs/
```

The investigation identified three missing evidence files:

- listening-ports-after.txt
- ip-forwarding-after.txt
- https-after.txt

**Corrective Action:**  
I collected the remaining network and connectivity evidence
and generated a new checksum manifest while preserving
the earlier manifest.

```bash
sha256sum hardening-logs/*-after.txt > hardening-logs/post-hardening-final.sha256
```

**Verification:**

```bash
sha256sum -c hardening-logs/post-hardening-final.sha256
```

All six evidence files successfully matched their
recorded SHA-256 checksums.

**Key Learning:**  
Successful checksum verification establishes whether
listed files match their recorded hashes. Evidence
completeness must also be verified separately.

---

### 5. Inbound Connectivity and Firewall Troubleshooting

**Problem:**  
The virtual machine was configured in NAT mode, which
prevented direct inbound connectivity testing from
the Windows host under the default configuration.

**Investigation:**  
I reviewed the VirtualBox network configuration and
identified the need for a controlled inbound test path.

**Corrective Action:**  
I configured a temporary VirtualBox NAT port forwarding rule.

| Parameter | Configuration |
|---|---|
| Protocol | TCP |
| Host IP | 127.0.0.1 |
| Host Port | 18080 |
| Guest Port | 8080 |

I initiated a connection attempt from Windows PowerShell.

```powershell
curl.exe --max-time 10 http://127.0.0.1:18080
```

**Observed Result:**

```text
curl: (28) Operation timed out after 10000 milliseconds
with 0 bytes received
```

**Further Investigation:**  
Since a connection timeout alone was insufficient to
determine the cause, I examined the Linux kernel logs.

```bash
sudo journalctl -k -g "UFW BLOCK.*DPT=8080" -n 5 --no-pager
```

**Verification:**  
The firewall logs contained five matching blocked TCP SYN
entries destined for port 8080, consistent with repeated
connection attempts during the controlled test.

**Cleanup:**  
I removed the temporary port forwarding rule after
completing the validation and retained the active
firewall configuration.

**Key Learning:**  
Correlating connection failures with firewall logs helps
distinguish firewall enforcement from other potential
connectivity problems.

---

## Troubleshooting Skills Demonstrated

- Virtual machine resource management
- Linux command-line troubleshooting
- File and directory investigation
- Kernel parameter verification
- Evidence completeness and integrity validation
- Network connectivity troubleshooting
- Firewall log analysis
- Root cause investigation
- Security configuration validation
- Technical documentation

## What I learned

## Project Evidence

The following screenshots document the security configurations,
verification procedures and observations from this lab.
Raw logs remain private, and personal identifiers have been
removed from the published screenshots.

### 1. Firewall Configuration Verification

![UFW Firewall Status](./screenshots/01-ufw.png)

**Observation:** UFW remained active after reboot, with
incoming traffic denied by default, outgoing traffic allowed
and low-level logging enabled.

### 2. SHA-256 Integrity Verification

![SHA-256 Verification](./screenshots/02-checksums.png)

**Observation:** All six selected post-hardening evidence
files successfully matched their recorded SHA-256 checksums.

### 3. Controlled Inbound Connection Test

![Windows Connection Test](./screenshots/03-timeout.png)

**Observation:** A connection attempt initiated from Windows
through VirtualBox NAT port forwarding timed out after
10 seconds with zero bytes received.

### 4. Firewall Log Analysis

![UFW Block Events](./screenshots/04-blocks.png)

**Observation:** UFW recorded blocked TCP SYN packets
destined for port 8080, confirming that the firewall
blocked the incoming test traffic.

## Security Validation Summary

| Security Control | Result |
|---|---|
| Firewall activation | Passed |
| Firewall persistence | Passed |
| Default incoming policy | Deny |
| Default outgoing policy | Allow |
| IPv4 and IPv6 global forwarding | Disabled |
| Outbound HTTPS connectivity | Passed |
| Controlled inbound blocking | Passed |
| Evidence integrity verification | Passed |
| Temporary port forwarding cleanup | Completed |
