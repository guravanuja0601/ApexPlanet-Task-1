# Cybersecurity Foundations — Task 1 Notes

## 1. Cybersecurity Basics

Cybersecurity is the practice of protecting systems, networks, applications, and data from unauthorized access, misuse, disruption, or damage.

### 1.1 CIA Triad

The CIA Triad is a foundational model for information security.

| Principle | Meaning | Example control |
|---|---|---|
| Confidentiality | Information is accessible only to authorized people or systems. | Encryption, access control, MFA |
| Integrity | Information remains accurate and is not altered without authorization. | Hashing, digital signatures, file permissions |
| Availability | Systems and information remain accessible when required. | Backups, redundancy, DDoS protection |

**Example:** Encrypting a customer database supports confidentiality. Verifying a file hash helps check integrity. Redundant servers and tested backups support availability.

### 1.2 Common Threat Types

- **Phishing:** Deceptive messages or websites designed to trick people into revealing information or performing unsafe actions.
- **Malware:** Malicious software, including viruses, worms, trojans, spyware, and ransomware.
- **DDoS (Distributed Denial of Service):** An attempt to make a service unavailable by overwhelming it with traffic or requests from multiple sources.
- **SQL Injection (SQLi):** An application vulnerability in which untrusted input is incorporated into a database query in an unsafe way. Parameterized queries are a key defense.
- **Brute-force attack:** Repeatedly trying passwords or keys until a valid one is found. Rate limiting, MFA, and strong unique passwords help reduce risk.
- **Ransomware:** Malware that encrypts or otherwise blocks access to data and demands payment. Offline or immutable backups and effective recovery plans are important defenses.

### 1.3 Attack Vectors

An attack vector is the route or method used to gain unauthorized access or cause harm.

- **Social engineering:** Manipulating people into disclosing information or taking an unsafe action. Examples include pretexting, phishing, and impersonation.
- **Wireless attacks:** Attacks that target wireless networks or clients, such as exploiting weak Wi-Fi security or rogue access points. Use WPA2-AES/WPA3, strong credentials, and updated firmware.
- **Insider threat:** Risk caused by someone with legitimate access, whether malicious, negligent, or compromised. Apply least privilege, logging, and access reviews.

## 2. Lab Environment Setup

### 2.1 Purpose of a Security Lab

A virtual lab provides isolated systems for learning security concepts and practicing defensive and testing workflows without affecting production systems.

### 2.2 Lab Components

- **VirtualBox or VMware:** Hypervisor software used to run virtual machines.
- **Kali Linux:** A Linux distribution containing tools commonly used for security testing and education. In this lab it acts as the authorized testing machine.
- **Metasploitable 2:** An intentionally vulnerable virtual machine designed for controlled security training.
- **DVWA:** Damn Vulnerable Web Application, an intentionally vulnerable web application for learning common web vulnerabilities.

### 2.3 Host-Only Networking

A Host-Only network allows communication between the host and attached VMs without directly placing those VMs on the external network. Exact behavior depends on the hypervisor configuration.

Recommended checks:
1. Attach Kali and the vulnerable target to the same Host-Only network.
2. Confirm each VM has an IP address on the lab subnet.
3. Check connectivity only between your own lab machines.
4. Keep vulnerable targets disconnected from bridged networking and public networks.
5. Take VM snapshots before practical exercises.

Useful checks:
```bash
ip addr
ip route
ping -c 4 <TARGET_LAB_IP>
```

Use the target's actual lab IP in place of `<TARGET_LAB_IP>`.

## 3. Linux Fundamentals

Linux is widely used in servers, cloud infrastructure, networking, and cybersecurity. The shell allows users to interact with the operating system through commands.

### 3.1 File-System Navigation

- `pwd` — print the current working directory.
- `ls` — list files and directories.
- `ls -la` — list all entries, including hidden files, with details.
- `cd /path` — change directory.
- `cd ..` — move to the parent directory.
- `cd ~` — move to the home directory.
- `mkdir folder` — create a directory.
- `touch file.txt` — create an empty file or update its timestamp.
- `cp source destination` — copy files or directories.
- `mv source destination` — move or rename.
- `rm file` — remove a file.
- `rmdir folder` — remove an empty directory.
- `cat file.txt` — display file contents.
- `less file.txt` — view a file page by page.
- `head file.txt` / `tail file.txt` — show the beginning or end of a file.

Be careful with `rm`, especially when using recursive or force options. Verify the path before deleting anything.

### 3.2 Permissions and Ownership

Linux permissions apply to three classes:
- **User (u):** The file owner
- **Group (g):** Users in the file's group
- **Others (o):** Everyone else

Permission bits:
- `r` = read (4)
- `w` = write (2)
- `x` = execute (1)

Example: `chmod 755 script.sh` gives the owner read/write/execute and group/others read/execute.

Common commands:
```bash
ls -l
chmod 644 file.txt
chmod 755 script.sh
chmod u+x script.sh
sudo chown user:group file.txt
```

Use ownership and permission changes carefully. Avoid applying broad permissions such as `777` unless there is a specific, justified lab requirement.

### 3.3 Package Management

On Debian-based distributions such as Kali and Ubuntu, `apt` manages software packages.

```bash
sudo apt update
sudo apt upgrade
sudo apt install <package>
sudo apt remove <package>
sudo apt purge <package>
apt search <keyword>
apt show <package>
dpkg -l
sudo dpkg -i <package-file.deb>
```

- `apt update` refreshes package indexes; it does not itself upgrade installed packages.
- `apt upgrade` installs available upgrades.
- `dpkg` is a lower-level package tool. It may not automatically resolve dependencies when installing a local `.deb` file.

### 3.4 Linux Networking Commands

```bash
ip addr                 # Show network interfaces and IP addresses
ip route                # Show routing table
ping -c 4 127.0.0.1     # Test local TCP/IP stack reachability
ping -c 4 <IP>          # Test reachability to an authorized lab host
ss -tuln                # Show listening TCP/UDP sockets
traceroute <HOST>       # Show the route toward a host
```

Legacy commands you may encounter:
- `ifconfig` — older interface configuration/display utility; `ip` is preferred.
- `netstat` — older network-statistics utility; `ss` is generally preferred.

## 4. Networking Basics

### 4.1 OSI Model

The OSI model divides network communication into seven conceptual layers.

| Layer | Name | Main function | Examples |
|---:|---|---|---|
| 7 | Application | Network services used by applications | HTTP, DNS, SMTP |
| 6 | Presentation | Data representation, encoding, encryption | Character encoding, data formats, encryption concepts |
| 5 | Session | Establishes and manages communication sessions | Session management |
| 4 | Transport | End-to-end delivery, ports, reliability | TCP, UDP |
| 3 | Network | Logical addressing and routing | IP, routers |
| 2 | Data Link | Frames and local-link delivery | Ethernet, MAC addresses, switches |
| 1 | Physical | Transmission of raw bits | Cables, radio, connectors |

### 4.2 TCP/IP Model

A common four-layer TCP/IP model:

1. **Application:** HTTP, HTTPS, DNS, SSH
2. **Transport:** TCP and UDP
3. **Internet:** IP and ICMP
4. **Network Access/Link:** Ethernet and Wi-Fi

The OSI model is mainly a conceptual reference; TCP/IP describes the protocol suite used in real-world internet communication.

### 4.3 DNS

The Domain Name System translates domain names into IP addresses and provides other DNS records.

Common record types:
- `A` — hostname to IPv4 address
- `AAAA` — hostname to IPv6 address
- `CNAME` — alias to another hostname
- `MX` — mail server information
- `NS` — authoritative name servers
- `TXT` — text data, often used for domain verification and email security policies

Example lookup:
```bash
nslookup example.com
dig example.com
```

### 4.4 HTTP and HTTPS

- **HTTP** is an application-layer protocol used for web communication.
- **HTTPS** is HTTP protected by TLS, providing encryption and server authentication when correctly configured.
- HTTP commonly uses TCP port 80; HTTPS commonly uses TCP port 443.
- HTTP methods include `GET`, `POST`, `PUT`, `PATCH`, and `DELETE`.
- Status-code families: `2xx` success, `3xx` redirection, `4xx` client error, `5xx` server error.

### 4.5 IP Addressing, Subnetting, and NAT

An IP address identifies an interface on an IP network.

- **IPv4:** 32-bit address, e.g. `192.168.1.10`
- **IPv6:** 128-bit address
- **Subnet mask/prefix:** Defines which bits identify the network. Example: `/24` corresponds to `255.255.255.0` in IPv4.
- **Private IPv4 ranges:** `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`.
- **Default gateway:** Router used to reach destinations outside the local subnet.
- **NAT:** Network Address Translation changes address information as traffic passes through a router or gateway. It is commonly used to allow multiple private IPv4 devices to share a public IPv4 address.

Example: `192.168.1.10/24` belongs to the `192.168.1.0/24` network.

## 5. Cryptography Basics

### 5.1 Symmetric Encryption

The same secret key is used to encrypt and decrypt data. It is generally efficient for large amounts of data.

Examples: AES and ChaCha20.

**Key challenge:** The communicating parties must protect and securely exchange the secret key.

### 5.2 Asymmetric Encryption

Uses a mathematically related public/private key pair. The public key can be shared; the private key must be protected.

Uses include key establishment, digital signatures, and encryption in some protocols. Examples include RSA and elliptic-curve cryptography.

### 5.3 Hashing

A cryptographic hash function maps input data to a fixed-length digest. It is designed to be one-way; hashing is not encryption and cannot be reversed with a decryption key.

- **MD5:** Produces a 128-bit digest; unsuitable for security-sensitive integrity or signature uses because of known collision weaknesses.
- **SHA-256:** Part of SHA-2 and produces a 256-bit digest. Commonly used for integrity checks and other cryptographic applications.

Example:
```bash
sha256sum file.txt
md5sum file.txt
```

For password storage, use a dedicated password-hashing function such as Argon2id, scrypt, or bcrypt with appropriate parameters—not plain SHA-256.

### 5.4 Digital Certificates and SSL/TLS

A digital certificate binds an identity (such as a domain name) to a public key. A certificate authority (CA) signs certificates so clients can validate the binding through a trust chain.

TLS provides confidentiality and integrity in transit and supports authentication. SSL is obsolete; modern systems should use TLS.

### 5.5 OpenSSL Hands-on

Generate a random test file:
```bash
echo "Cybersecurity lab practice" > message.txt
```

Encrypt with AES-256-CBC and PBKDF2-based key derivation:
```bash
openssl enc -aes-256-cbc -salt -pbkdf2 -in message.txt -out message.enc
```

Decrypt:
```bash
openssl enc -d -aes-256-cbc -pbkdf2 -in message.enc -out decrypted.txt
cat decrypted.txt
```

OpenSSL prompts for a passphrase. Use a strong lab-only passphrase and do not publish it. For new application designs, prefer authenticated encryption such as AES-GCM or ChaCha20-Poly1305; the CBC example is for learning the OpenSSL workflow.

## 6. Tool Familiarization

### 6.1 Wireshark

Wireshark is a network protocol analyzer used to capture and inspect packets.

Typical workflow:
1. Select an interface belonging to your lab.
2. Start a capture.
3. Generate permitted test traffic, such as a ping between your own lab VMs.
4. Stop the capture and inspect protocol details.
5. Save a `.pcapng` file only if it contains no sensitive data.

Useful display filters:
```text
icmp
dns
tcp
http
ip.addr == 192.168.56.10
tcp.port == 80
```

Capture filters and display filters use different syntax. The examples above are display filters.

### 6.2 Nmap

Nmap is a network discovery and security-auditing tool. Use it only against systems you own or are explicitly authorized to assess.

Examples for an isolated lab target:
```bash
nmap -sn <LAB_SUBNET>
nmap -sV <TARGET_LAB_IP>
nmap -O <TARGET_LAB_IP>
```

- `-sn` performs host discovery without a port scan.
- `-sV` attempts service/version detection.
- `-O` attempts operating-system detection and may require elevated privileges.

Record the target, scope, date, and purpose of each scan.

### 6.3 Burp Suite

Burp Suite is a web application testing platform. Its proxy can intercept and inspect HTTP(S) traffic between a browser and a web application.

Basic learning workflow:
1. Start Burp Suite.
2. Use its built-in browser or configure a separate browser proxy.
3. Browse only your own DVWA instance or another authorized test application.
4. Inspect requests and responses in Proxy/HTTP history.
5. Do not test public applications without explicit permission.

### 6.4 Netcat

Netcat is a networking utility used for simple TCP/UDP connections, troubleshooting, and data transfer in controlled environments.

Example: listen locally on a lab machine:
```bash
nc -lv 4444
```

From another machine in your isolated lab:
```bash
nc <LISTENER_LAB_IP> 4444
```

Use only in your own lab. Stop listeners when finished.

## 7. Key Takeaways

- The CIA Triad provides a basic framework for security objectives.
- Threats can target people, applications, devices, and networks.
- An isolated virtual lab enables safer practical learning.
- Linux command-line skills are useful for administration and security analysis.
- Networking knowledge helps explain how systems communicate.
- Encryption, hashing, certificates, and TLS serve different security purposes.
- Wireshark, Nmap, Burp Suite, and Netcat support different stages of authorized troubleshooting and testing.

## 8. References for Further Study

- Kali Linux documentation: https://www.kali.org/docs/
- VirtualBox documentation: https://www.virtualbox.org/manual/
- Wireshark User's Guide: https://www.wireshark.org/docs/
- Nmap Reference Guide: https://nmap.org/book/man.html
- Burp Suite documentation: https://portswigger.net/burp/documentation
- OpenSSL documentation: https://docs.openssl.org/
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
