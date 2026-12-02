## Hola, soy Juan Manuel Morales 👋

Ingeniero de Sistemas y Computación (Universidad Tecnológica de Pereira, 2026) · Pasto, Colombia 🇨🇴

Me enfoco en **redes, administración de sistemas Linux y ciberseguridad**: monto laboratorios para atacar y defender sistemas, despliego clústeres en la nube y escribo software de red a bajo nivel.

*Systems & Computer Engineer focused on networking, Linux system administration and cybersecurity. Open to remote roles.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Juan%20Manuel%20Morales-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juan-manuel-morales-santacruz-43509b357)
[![Email](https://img.shields.io/badge/Email-juan.morales3%40utp.edu.co-D14836?logo=gmail&logoColor=white)](mailto:juan.morales3@utp.edu.co)

### 🔐 Ciberseguridad
- **[pentesting-labs](https://github.com/jmorales284/pentesting-labs)** — Informes de pentesting con evidencia, revisión de logs y mitigación:
  - ⭐ **[Red Team vs Blue Team con Wazuh](https://github.com/jmorales284/pentesting-labs/tree/main/03-red-team-vs-blue-team-wazuh):** ataqué un servidor Linux (fuerza bruta SSH, persistencia con llave SSH, SQLi) mientras un **SIEM Wazuh** que monté detectaba cada fase, con FIM, mapeo a MITRE ATT&CK y respuesta al incidente.
  - **Metasploitable 2** y **OWASP Juice Shop** (SQLi, command injection, IDOR, fuerza bruta, cracking).
  - **Recon:** auditoría de red con Nmap (descubrí *nonces* predecibles en el TR-069 del router) y enumeración SMB/web.
  - **Blue team:** hardening de Ubuntu Server con OpenSCAP y el CIS Benchmark (cumplimiento del 68 % al 87 %) y análisis estático de un Word malicioso con oletools (macros VBA, IoC, MITRE ATT&CK).

### 🌐 Redes y sistemas distribuidos
- ⭐ **[red-empresarial](https://github.com/jmorales284/red-empresarial)** — Infraestructura completa de una empresa simulada: gateway y firewall (**OPNsense** y **Endian**) con NAT y dos LAN, **DNS BIND9 maestro con 2 esclavos** (AXFR/NOTIFY), DHCP, Apache con TLS, MySQL y PostgreSQL. Después centralicé DHCP y DNS en el firewall. Todo grabado con asciinema.
- **[hpc](https://github.com/jmorales284/hpc)** — Clúster **MPI de 4 nodos en AWS**, OpenMP y Pthreads en C. Speedup casi lineal (3,98× con 4 nodos), con perfilado y benchmarks.
- **[IoT-db-distribuida](https://github.com/jmorales284/IoT-db-distribuida)** — Clúster **Apache Cassandra** de 3 nodos en Google Cloud con replicación y tolerancia a fallos, más una API FastAPI.
- **[manejo-de-sockets-en-c](https://github.com/jmorales284/manejo-de-sockets-en-c)** — Chat TCP multiusuario en C con `poll()` (Linux) y Winsock (Windows).
- **[minichat-distribuido](https://github.com/jmorales284/minichat-distribuido)** — Chat con **gRPC** y streaming bidireccional.
- **[cliente-servidor](https://github.com/jmorales284/cliente-servidor)** — *Parameter Server* sobre sockets TCP para entrenamiento distribuido de redes neuronales.

### 🛠️ Desarrollo
- **[guarderia-backend](https://github.com/jmorales284/guarderia-backend)** / **[frontend](https://github.com/jmorales284/guarderia-frontend)** — Sistema web con **RBAC**, JWT, Helmet y rate limiting (Node.js, MySQL, React, Docker).
- **[gox-compiler](https://github.com/jmorales284/gox-compiler)** — Compilador completo: lexer, parser, análisis semántico, IR y máquina de pila.

### 🧰 Herramientas
**Seguridad:** Kali Linux · Nmap · Metasploit · Burp Suite · Hydra · John the Ripper · Wazuh · OpenSCAP / CIS Benchmarks · oletools · OWASP Top 10 · MITRE ATT&CK · ISO/IEC 27001
**Redes y sistemas:** Linux (Ubuntu Server) · Netplan · systemd · UFW · BIND9 · ISC DHCP / Kea · Apache · MySQL · PostgreSQL · OPNsense · Endian · Bash · Docker · redes TCP/IP
**Nube:** AWS (EC2, Elastic Beanstalk) · Google Cloud
**Programación:** C · Python · JavaScript / Node.js · SQL
