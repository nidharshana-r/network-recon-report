# Network Reconnaissance & Port Scanning Audit

**Author:** R Nidharshana
**Date:** 02-12-2026
**Tools:** Nmap 7.993, Wireshark
**Target:** scanme.nmap.org (45.33.32.156)

## 1. Authorization and Scope

The target `scanme.nmap.org` is a public practice server run by the Nmap project, and its owners explicitly allow Nmap scanning for learning. No other host, network, or person's system was scanned.

| Item | Detail |
|------|--------|
| In scope | scanme.nmap.org (45.33.32.156) |
| Out of scope | Every other host, my home network, any third-party site |
| Scan host | My own Windows laptop |
| Scan window | 02-12-2026, 12:30 to 12:40 IST |

## 2. Methodology

Four structured Nmap scans were run from an administrator PowerShell:

| # | Scan | Command | Purpose |
|---|------|---------|---------|
| 1 | TCP SYN | `nmap -sS scanme.nmap.org` | Find open TCP ports |
| 2 | UDP | `nmap -sU --top-ports 20 scanme.nmap.org` | Check common UDP ports |
| 3 | Service versioning | `nmap -sV scanme.nmap.org` | Identify service software and versions |
| 4 | OS detection | `nmap -O scanme.nmap.org` | Fingerprint the operating system |

Screenshots of each scan are in the `screenshots` folder: `scan1-tcp-syn.jpg`, `scan2-udp.jpg`, `scan3-service-version.jpg`, `scan4-os-detection.jpg`.

## 3. Scan Results

### 3.1 TCP SYN scan (12:32, 13.38 seconds)

Host is up (0.29s latency). 993 closed TCP ports (reset).

| Port | State | Service |
|------|-------|---------|
| 22/tcp | open | ssh |
| 25/tcp | filtered | smtp |
| 80/tcp | open | http |
| 135/tcp | filtered | msrpc |
| 139/tcp | filtered | netbios-ssn |
| 445/tcp | filtered | microsoft-ds |
| 9929/tcp | open | nping-echo |

### 3.2 UDP scan, top 20 ports (12:35, 8.26 seconds)

Host is up (0.17s latency).

| Port | State | Service |
|------|-------|---------|
| 123/udp | **open** | ntp |
| 53/udp | open\|filtered | domain |
| 67/udp | open\|filtered | dhcps |
| 68/udp | open\|filtered | dhcpc |
| 69/udp | open\|filtered | tftp |
| 135/udp | open\|filtered | msrpc |
| 137/udp | open\|filtered | netbios-ns |
| 138/udp | open\|filtered | netbios-dgm |
| 139/udp | open\|filtered | netbios-ssn |
| 161/udp | open\|filtered | snmp |
| 162/udp | open\|filtered | snmptrap |
| 445/udp | open\|filtered | microsoft-ds |
| 500/udp | open\|filtered | isakmp |
| 514/udp | open\|filtered | syslog |
| 520/udp | open\|filtered | route |
| 631/udp | open\|filtered | ipp |
| 1434/udp | open\|filtered | ms-sql-m |
| 1900/udp | open\|filtered | upnp |
| 4500/udp | open\|filtered | nat-t-ike |
| 49152/udp | open\|filtered | unknown |

`open|filtered` means Nmap could not tell whether the port is open or blocked by a firewall, which is normal for UDP.

### 3.3 Service version scan (12:36, 19.22 seconds)

| Port | State | Service | Version |
|------|-------|---------|---------|
| 22/tcp | open | ssh | OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (Ubuntu Linux; protocol 2.0) |
| 80/tcp | open | http | Apache httpd 2.4.7 ((Ubuntu)) |
| 9929/tcp | open | nping-echo | Nping echo |

Service Info: OS Linux, CPE `cpe:/o:linux:linux_kernel`.

### 3.4 OS detection (12:37, 34.60 seconds)

- Device type: general purpose
- Running (just guessing): Linux 5.X (87%)
- OS CPE: `cpe:/o:linux:linux_kernel:5`
- Aggressive OS guesses: Linux 5.0 to 5.14 (87%)
- No exact OS match, because test conditions were non-ideal. The OS result is an estimate, not a confirmed fact.

## 4. Open Ports, Services, and Potential Attack Vectors

| Port | Service | Finding | Potential attack vector | Recommendation |
|------|---------|---------|------------------------|----------------|
| 22/tcp | OpenSSH 6.6.1p1 | Old version, many later security fixes exist | Password guessing, exploitation of known flaws in outdated SSH | Upgrade OpenSSH, use key-based login, disable password login, limit allowed IPs |
| 80/tcp | Apache 2.4.7 | Old version, sends traffic unencrypted | Known flaws in outdated Apache, web app attacks, traffic sniffing | Upgrade Apache, enable HTTPS, hide version banner |
| 9929/tcp | Nping echo | Test service exposed to the internet | Abuse as an echo service, unnecessary exposure | Close it unless needed |
| 123/udp | NTP | Open UDP service | Misuse in amplification attacks if misconfigured | Restrict queries, disable unused NTP commands |
| 25, 135, 139, 445/tcp | smtp, msrpc, netbios, smb | Filtered (firewall blocks) | Not reachable from here | Keep blocked from the internet |

Version findings should be checked against a CVE database (for example nvd.nist.gov) before claiming a specific vulnerability.

## 5. Wireshark Packet Analysis

**Goal:** identify unencrypted credentials or unusual protocols in captured traffic.

**Method:**
1. Started a Wireshark capture on the Wi-Fi interface.
2. Opened the intentionally vulnerable practice site `http://testphp.vulnweb.com/login.php` and logged in with the dummy credentials `test` / `test`.
3. Applied the display filter `http.request.method == "POST"`.
4. Stopped the capture and saved screenshots.

**Findings:** FILL IN AFTER YOUR CAPTURE. Example: "The login request was sent over plain HTTP, and the username and password were visible in readable text in the packet details."

Screenshots: `wireshark-capture.jpg`, `wireshark-post-credentials.jpg`

**Risk:** any login sent over HTTP can be read by anyone on the same network.
**Fix:** use HTTPS everywhere and never send credentials over plain HTTP.

## 6. Summary

The scan showed three open TCP services (SSH, HTTP, and a Nping echo service), one open UDP service (NTP), and several filtered Windows-related ports. The SSH and Apache versions are old and should be updated. The host appears to run Linux. All testing was limited to a server that permits scanning.
