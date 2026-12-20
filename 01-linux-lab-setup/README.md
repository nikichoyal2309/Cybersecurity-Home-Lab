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

## What I learned

The host and guest saw different port numbers because of NAT forwarding. Searching for the Windows port in the guest journal would have missed the evidence. I also learned to separate three questions when troubleshooting a connection. Is a service listening? Can traffic reach the guest? What did the firewall do with it?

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
