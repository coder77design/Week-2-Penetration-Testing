# Week-2-Penetration-Testing
# PENETRATION TESTING REPORT
## Footprinting & Network Scanning Phases




| Field | Details |
|---|---|
| Pentester Name |   Urooj Fatima |
| Program/Batch | B084 - Networkwalks |
| Date | 04 December 2026 |
| Modules Completed | W2-PM1 (Multiple Kali Tools) |
| Additional Module | W2-PM5 (Zenmap Scanning) |
| Client/Target | Networkwalks (authorized scope) and my own local LAN |
| Permission Secured | Yes, for authorized testing |
| Phases Covered | Phase 1: Reconnaissance & Footprinting; Phase 2: Scanning & Network Discovery |

---

## 2. Liability Disclaimer

I performed these activities only on systems and networks for which I had authorization or that I personally own. All activities were conducted for educational and research purposes as part of my cybersecurity internship.

Unauthorized access to computer systems and networks is prohibited. The information in this repository must not be used for illegal activities. All testing should be conducted within an approved scope and with proper permission.

---

## 3. Introduction

This repository documents my Week 2 practical activities as part of the Cybersecurity Internship Program at Networkwalks.

The practical activities covered two main areas:

- **W2-PM1:** Footprinting and reconnaissance using multiple Kali Linux tools.
- **W2-PM5:** Network discovery and scanning using Zenmap.

The purpose of these exercises was to understand how cybersecurity professionals collect publicly available information about a domain and identify active devices on an authorized local network.

This repository contains the tools used, commands executed, observations, potential security risks, recommendations, and practical evidence.

---

## 4. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Operating system for reconnaissance |
| WHOIS | Collect domain registration information |
| WhatWeb | Identify website technologies |
| Nslookup | Resolve domain names into IP addresses |
| cURL | Inspect HTTP response headers |
| Wafw00f | Identify Web Application Firewalls |
| DNSRecon | Enumerate DNS records |
| Zenmap | Perform network discovery and scanning |
| Windows CMD | Identify local IP and MAC addresses |

---

## 5. Activities Performed

### 5.1 Footprinting and Reconnaissance

I used six Kali Linux tools to perform reconnaissance against the assigned domain within the authorized internship scope.

#### 1. WHOIS

**Purpose:** To collect publicly available domain registration information.

#### 2. WhatWeb

**Purpose:** To identify the technologies and frameworks used by a website.


whatweb https://networkwalks.com

#### 3. Nslookup

**Purpose:** To resolve a domain name into its corresponding IP address.


#### 4. cURL – HTTP Response Headers

**Purpose:** To inspect HTTP response headers returned by the website.


curl -I https://networkwalks.com

#### 5. Wafw00f

**Purpose:** To identify whether a Web Application Firewall is protecting the website.

wafw00f https://networkwalks.com

#### 6. DNSRecon

**Purpose:** To collect DNS-related information, including name servers, mail servers and other DNS records.

dnsrecon -d networkwalks.com


### 5.2 Network Scanning with Zenmap

The second practical activity involved discovering active devices on my own local network.

**Step 1: Identify Local IP Address**

```cmd
ipconfig
```

**Step 2: Identify MAC Address**

Command:
```cmd
getmac
```

**Step 3: Perform Network Discovery**

I opened Zenmap and entered my own local subnet as the target.

**Scan Type:** Ping Scan

**Nmap Command:**
```bash```

Example format:
```bash
nmap -sn 192.168.1.0/24
```

**Step 4: Network Topology**

After completing the scan, I opened the Topology tab in Zenmap to view the discovered network devices and their relationships.

---

## 6. Risk Analysis and Impact

| No. | Risk / Finding | Potential Impact | Risk Level |
|---|---|---|---|
| 1 | Website technology information exposed | Helps attackers identify technologies for further security assessment | Medium |
| 2 | Domain IP address identifiable | Provides information about hosting infrastructure | Low |
| 3 | HTTP response headers exposed | May reveal technical information about the web server | Low |
| 4 | WAF technology identifiable | Provides information about website security infrastructure | Low |
| 5 | DNS information publicly available | Helps build an infrastructure profile | Medium |
| 6 | Multiple live hosts discovered | Unknown devices may require investigation | Medium |

**Note:** These are potential security observations, not confirmed vulnerabilities. Further authorized testing would be required to validate actual security weaknesses.

---

## 7. Security Recommendations

1. Regularly review publicly exposed website technology information.
2. Keep CMS platforms, plugins and web applications updated.
3. Review HTTP response headers and avoid unnecessary information disclosure.
4. Regularly review DNS records and remove unnecessary entries.
5. Properly configure and monitor Web Application Firewall protection.
6. Perform regular network discovery on authorized internal networks.
7. Investigate unknown or unexpected network devices.
8. Maintain updated network documentation and topology diagrams.
9. Always obtain permission before performing security testing.

---

## 8. Conclusion

During Week 2 of my Cybersecurity Internship at Networkwalks, I performed practical exercises related to footprinting, reconnaissance and network scanning.

I learned how WHOIS, WhatWeb, Nslookup, cURL, Wafw00f and DNSRecon help cybersecurity professionals collect information about a domain and its infrastructure.

I also learned how to use Zenmap to discover active hosts on a local network, identify network devices and understand basic network topology.

These practical activities improved my understanding of information gathering, network discovery, security assessment and technical documentation.


## 9. Evidence and Screenshots

The following screenshots will be added as evidence of my practical activities.





**Disclaimer:** This repository is intended for educational and authorized cybersecurity testing only.
