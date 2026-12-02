🌐 **English** · [Español](README.es.md)

## Hi, I'm Juan Manuel Morales 👋

Systems & Computer Engineer — Universidad Tecnológica de Pereira (Dec 2026) · Colombia 🇨🇴 (UTC-5)

I focus on **networking, Linux system administration and cybersecurity**: I build labs to attack and defend systems, deploy clusters in the cloud and write low-level network software. **Open to remote roles** in network support, junior sysadmin and SOC / entry-level security.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Juan%20Manuel%20Morales-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juan-manuel-morales-santacruz-43509b357)
[![Email](https://img.shields.io/badge/Email-juan.morales3%40utp.edu.co-D14836?logo=gmail&logoColor=white)](mailto:juan.morales3@utp.edu.co)

### 🌐 Networking & infrastructure
- ⭐ **[red-empresarial](https://github.com/jmorales284/red-empresarial)** — Full network infrastructure for a simulated company: gateway/firewall (**OPNsense** and **Endian**) with NAT and two LANs, **BIND9 primary DNS with 2 secondaries** (AXFR/NOTIFY), DHCP, Apache with TLS, MySQL and PostgreSQL — later consolidated DHCP and DNS on the firewall. Every build is recorded with asciinema.
- **[hpc](https://github.com/jmorales284/hpc)** — **4-node MPI cluster on AWS**, plus OpenMP and Pthreads in C. Near-linear speedup (3.98× on 4 nodes), with profiling and benchmarks.
- **[IoT-db-distribuida](https://github.com/jmorales284/IoT-db-distribuida)** — 3-node **Apache Cassandra** cluster on Google Cloud with replication and fault tolerance, behind a FastAPI service.
- **[manejo-de-sockets-en-c](https://github.com/jmorales284/manejo-de-sockets-en-c)** — Multi-user TCP chat in C: Linux server with `poll()` and Windows client with Winsock.
- **[minichat-distribuido](https://github.com/jmorales284/minichat-distribuido)** — Room-based chat over **gRPC** with bidirectional streaming.
- **[cliente-servidor](https://github.com/jmorales284/cliente-servidor)** — *Parameter server* over TCP sockets for distributed neural-network training.

### 🔐 Cybersecurity
- **[pentesting-labs](https://github.com/jmorales284/pentesting-labs)** — Technical reports with evidence, log review and remediation:
  - ⭐ **[Red Team vs Blue Team with Wazuh](https://github.com/jmorales284/pentesting-labs/tree/main/03-red-team-vs-blue-team-wazuh):** I attacked a Linux server (SSH brute force, SSH-key persistence, SQLi) while a **Wazuh SIEM** I deployed detected each phase — FIM, MITRE ATT&CK mapping and incident response.
  - **Metasploitable 2** and **OWASP Juice Shop** (SQLi, command injection, IDOR, brute force, password cracking).
  - **Recon:** network audit with Nmap (found predictable nonces in the router's TR-069 agent) and SMB/web enumeration.
  - **Blue team:** Ubuntu Server hardening with OpenSCAP and the CIS Benchmark (compliance from 68% to 87%) and static analysis of a malicious Word document with oletools (VBA macros, IoCs, MITRE ATT&CK).

### 🛠️ Software development
- **[guarderia-backend](https://github.com/jmorales284/guarderia-backend)** / **[frontend](https://github.com/jmorales284/guarderia-frontend)** — Web system with **RBAC**, JWT, Helmet and rate limiting (Node.js, MySQL, React, Docker).
- **[gox-compiler](https://github.com/jmorales284/gox-compiler)** — Complete compiler: lexer, parser, semantic analysis, IR and stack machine.

### 🧰 Tools
**Security:** Kali Linux · Nmap · Metasploit · Burp Suite · Hydra · John the Ripper · Wazuh · OpenSCAP / CIS Benchmarks · oletools · OWASP Top 10 · MITRE ATT&CK · ISO/IEC 27001  
**Networking & systems:** Linux (Ubuntu Server) · Netplan · systemd · UFW · BIND9 · ISC DHCP / Kea · Apache · MySQL · PostgreSQL · OPNsense · Endian · Bash · Docker · TCP/IP  
**Cloud:** AWS (EC2, Elastic Beanstalk) · Google Cloud  
**Programming:** C · Python · JavaScript / Node.js · SQL

**Languages:** Spanish (native) · English (conversational)

> Most project documentation is written in Spanish; the main READMEs of **red-empresarial** and **pentesting-labs** are also available in English.
