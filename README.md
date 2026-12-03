# Secure-Homelab-Infrastructure
Secure Homelab Infrastructure: Internal DNS, Reverse Proxy &amp; TLS Automation
# Secure Homelab Infrastructure: Internal DNS, Reverse Proxy & TLS Automation

![Linux](https://img.shields.io/badge/Linux-System_Administration-FCC624?logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-Reverse_Proxy-009639?logo=nginx)
![Pi-hole](https://img.shields.io/badge/Pi--hole-DNS-F60D1A?logo=pihole)
![Cloudflare](https://img.shields.io/badge/Cloudflare-DNS-F38020?logo=cloudflare)
![Let's Encrypt](https://img.shields.io/badge/Let's_Encrypt-TLS-003A70?logo=letsencrypt)
![WireGuard](https://img.shields.io/badge/WireGuard-VPN-88171A?logo=wireguard)
![Security](https://img.shields.io/badge/Security-Network_Segmentation-blue)

## Project Overview

This project demonstrates the design, implementation, and troubleshooting of a centralized internal application delivery infrastructure using Pi-hole, Nginx, Cloudflare, and Let's Encrypt within a segmented homelab network.

The objective was to replace direct IP-based application access and untrusted certificates with fully qualified domain names (FQDNs), publicly trusted TLS certificates, and centralized hostname-based reverse proxy routing.

The infrastructure is designed to provide secure internal application access without requiring public-facing application servers or inbound internet port forwarding.

Beyond deploying individual services, this project focuses on understanding how DNS resolution, TLS negotiation, application-layer routing, network segmentation, and infrastructure monitoring operate together.

---

## 1. Technical Skills Demonstrated

| Competency | Practical Application |
|---|---|
| Network Engineering | VLAN segmentation, subnetting, routing, DHCP and DNS |
| Linux Administration | Ubuntu, SSH, systemd, file permissions and service management |
| DNS Administration | Local DNS records, A records, FQDNs and split-horizon DNS |
| Cybersecurity | TLS encryption, certificate management and least-privilege access |
| Reverse Proxy Engineering | Nginx virtual hosts, hostname routing and upstream connections |
| PKI Management | Let's Encrypt, wildcard certificates, certificate chains and private keys |
| Infrastructure Automation | Certbot, DNS-01 validation and automated certificate renewal |
| Network Troubleshooting | Packet capture, DNS diagnostics, TCP connectivity and TLS analysis |
| Infrastructure Monitoring | PRTG SSL certificate and service availability monitoring |
| VPN Networking | WireGuard, policy-based routing and local network accessibility |
| Application Delivery | HTTP headers, WebSockets and backend protocol management |
| Technical Documentation | Architecture, configuration management and troubleshooting runbooks |

---

## 2. Project Objectives

- Centralize internal DNS resolution using Pi-hole.
- Establish a consistent internal DNS namespace.
- Replace IP addresses and application-specific ports with memorable FQDNs.
- Deploy Nginx as a centralized HTTPS reverse proxy.
- Obtain publicly trusted wildcard TLS certificates.
- Avoid unnecessary public exposure of internal applications.
- Maintain compatibility with VLAN segmentation and WireGuard routing.
- Support multiple applications hosted on the same backend IP address.
- Establish certificate and application availability monitoring.
- Develop a repeatable troubleshooting methodology.

---

## 3. Technology Stack

| Technology | Role |
|---|---|
| ASUS GT-BE19000AI | Network gateway |
| Asuswrt-Merlin | Router firmware and advanced network management |
| VLANs | Logical network segmentation |
| WireGuard | Encrypted VPN connectivity |
| Ubuntu Linux | Reverse proxy hosting platform |
| Pi-hole v6 | Internal DNS resolution and filtering |
| Nginx | HTTPS termination and reverse proxy |
| Cloudflare | Public authoritative DNS and DNS-01 validation |
| Certbot | Certificate issuance and renewal |
| Let's Encrypt | Publicly trusted certificate authority |
| Jellyfin | Internal media application |
| PRTG | Infrastructure monitoring |
| Android | Wireless client connectivity testing |

---

## 4. Infrastructure Architecture

The architecture separates network routing, DNS resolution, TLS termination, and application hosting into distinct functional layers.

### Logical Architecture

```text
                    INTERNAL CLIENTS
                 Desktop / Mobile / Laptop
                           |
                    ASUS Network Gateway
                  VLANs / Firewall / VPN
                           |
              +------------+------------+
              |                         |
         DNS Resolution            HTTPS Traffic
           TCP/UDP 53                  TCP 443
              |                         |
          Pi-hole                    Nginx
       Internal DNS             Reverse Proxy
              |                         |
       Returns Nginx IP          TLS Termination
                                        |
                      +-----------------+-----------------+
                      |                 |                 |
                  Pi-hole UI         Jellyfin            PRTG
                  HTTP:8080         HTTP:8096         HTTP:8443
```

### Certificate Management

```text
Certbot
   |
   | Cloudflare API
   v
Cloudflare Authoritative DNS
   |
   | DNS-01 TXT Challenge
   v
Let's Encrypt
   |
   | Wildcard TLS Certificate
   v
Nginx Reverse Proxy
```

Cloudflare and Let's Encrypt participate in certificate issuance and renewal, not the normal internal application traffic path.

---

## 5. Understanding the Traffic Flow

When a client accesses an internal application, the following sequence occurs:

### Stage 1 — DNS Resolution

The client requests:

```text
jellyfin.thebatcave.thebelfry.rip
```

Pi-hole resolves the hostname using a local DNS record and returns the private IP address of the Nginx reverse proxy.

Pi-hole does not forward or proxy the subsequent application traffic.

### Stage 2 — TCP Connection

The client establishes a TCP connection directly to Nginx on port 443.

The network gateway and firewall determine whether the client is permitted to reach the reverse proxy.

### Stage 3 — TLS Negotiation

Nginx presents its Let's Encrypt wildcard certificate.

The client validates:

- Certificate validity period.
- Trusted certificate authority.
- Certificate chain.
- Subject Alternative Name.
- Requested hostname.

### Stage 4 — Application-Layer Routing

Nginx identifies the requested hostname and selects the corresponding virtual server configuration.

For example:

```text
jellyfin.thebatcave.thebelfry.rip
                     |
                     v
             Nginx server_name
                     |
                     v
              Jellyfin backend
```

### Stage 5 — Backend Communication

Nginx establishes a separate connection to the appropriate backend application using its configured IP address, port, and protocol.

### Stage 6 — Response Delivery

The backend returns its response to Nginx, which forwards it to the client over the established HTTPS connection.

This design allows multiple applications to share a single HTTPS entry point without requiring each application to manage its own public-facing certificate.

---

## 6. Internal DNS Namespace

A registered domain was used to establish an internal application namespace:

```text
thebatcave.thebelfry.rip
```

The application hostnames are:

| Application | FQDN |
|---|---|
| Pi-hole | pihole.thebatcave.thebelfry.rip |
| Jellyfin | jellyfin.thebatcave.thebelfry.rip |
| PRTG | prtg.thebatcave.thebelfry.rip |

All three local DNS A records point to the Nginx reverse proxy.

```text
pihole.thebatcave.thebelfry.rip   -> NGINX_IP
jellyfin.thebatcave.thebelfry.rip -> NGINX_IP
prtg.thebatcave.thebelfry.rip     -> NGINX_IP
```

The application hostnames do not point directly to their backend servers.

This implements a private DNS namespace using a publicly registered domain while keeping application resolution within the internal network.

---

## 7. Pi-hole Configuration

Pi-hole provides internal DNS resolution, DNS filtering, and query visibility.

### Local DNS Records

Navigate to the Pi-hole administration interface and create local DNS records for each application.

Each record points to the Nginx reverse proxy IP address.

### Web Interface Port

The Pi-hole administration interface can operate on an alternative port while continuing to provide DNS services on TCP and UDP port 53.

Example Pi-hole v6 configuration:

```bash
sudo pihole-FTL --config webserver.port "8080"
```

Verify the listening ports:

```bash
sudo ss -lntup
```

### DNS Validation

Test the internal resolver directly:

```bash
dig @127.0.0.1 jellyfin.thebatcave.thebelfry.rip A
```

Test resolution from another network client:

```bash
nslookup jellyfin.thebatcave.thebelfry.rip
```

Explicitly query Pi-hole:

```bash
nslookup jellyfin.thebatcave.thebelfry.rip PIHOLE_IP
```

The expected result is the private IP address of the Nginx reverse proxy.

---

## 8. Wildcard TLS Certificate Deployment

### Why DNS-01 Validation?

Traditional HTTP-based certificate validation generally requires the certificate authority to reach a public HTTP endpoint.

DNS-01 validation instead demonstrates domain control by creating a temporary TXT record in authoritative DNS.

This approach provides several advantages:

- No inbound internet port forwarding required.
- Support for wildcard certificates.
- Internal applications remain privately hosted.
- Centralized certificate management.
- Automated certificate renewal.

### Install Certbot and Cloudflare Plugin

```bash
sudo apt update
sudo apt install nginx certbot python3-certbot-dns-cloudflare
```

### Configure Cloudflare API Credentials

Create a restricted credentials directory:

```bash
sudo mkdir -p /root/.secrets/certbot
sudo chmod 700 /root/.secrets/certbot
```

Create the credentials file:

```bash
sudo nano /root/.secrets/certbot/cloudflare.ini
```

Example contents:

```ini
dns_cloudflare_api_token = YOUR_API_TOKEN
```

Restrict file permissions:

```bash
sudo chmod 600 /root/.secrets/certbot/cloudflare.ini
```

The API token should be restricted to the required DNS permissions and applicable domain zone.

### Request the Wildcard Certificate

```bash
sudo certbot certonly \
  --dns-cloudflare \
  --dns-cloudflare-credentials /root/.secrets/certbot/cloudflare.ini \
  --dns-cloudflare-propagation-seconds 60 \
  --cert-name thebatcave.thebelfry.rip \
  -d '*.thebatcave.thebelfry.rip'
```

The resulting wildcard certificate covers the individual application hostnames.

It does not cover the parent namespace itself unless that name is explicitly included in the certificate request.

### Verify Certificate Deployment

```bash
sudo certbot certificates
```

Expected certificate directory:

```text
/etc/letsencrypt/live/thebatcave.thebelfry.rip/
```

Important files:

| File | Function |
|---|---|
| fullchain.pem | Server certificate and intermediate certificate chain |
| privkey.pem | Private cryptographic key |
| cert.pem | Server certificate |
| chain.pem | Intermediate certificate chain |

The actual paths reported by Certbot should always be used in the Nginx configuration.

---

## 9. Nginx Reverse Proxy Configuration

### Configuration File Structure

```text
/etc/nginx/
├── nginx.conf
├── sites-available/
│   └── homelab
└── sites-enabled/
    └── homelab -> ../sites-available/homelab
```

The `sites-available/homelab` file defines the virtual servers, TLS certificates, upstream application addresses, proxy headers, and connection behavior.

Nginx loads the configuration through the symbolic link in `sites-enabled`, assuming that directory is included by the main configuration.

The configuration file does not require a file extension. A `.conf` extension can be used for repository documentation and syntax highlighting.

### Create the Configuration

```bash
sudo nano /etc/nginx/sites-available/homelab
```
<img width="777" height="681" alt="1795470437330" src="https://github.com/user-attachments/assets/15e40d8f-3fc3-46da-92cb-e41e2e8e7a9c" />

### Example Configuration

Backend IP addresses are represented by placeholders for portability and privacy. Replace them with the appropriate addresses before deployment.

```nginx
# WebSocket connection handling
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

# ========================================
# PI-HOLE
# ========================================

server {
    listen 443 ssl;

    server_name pihole.thebatcave.thebelfry.rip;

    ssl_certificate /etc/letsencrypt/live/thebatcave.thebelfry.rip/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/thebatcave.thebelfry.rip/privkey.pem;

    location / {
        proxy_pass http://PIHOLE_IP:8080;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# ========================================
# JELLYFIN
# ========================================

server {
    listen 443 ssl;

    server_name jellyfin.thebatcave.thebelfry.rip;

    ssl_certificate /etc/letsencrypt/live/thebatcave.thebelfry.rip/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/thebatcave.thebelfry.rip/privkey.pem;

    location / {
        proxy_pass http://JELLYFIN_IP:8096;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_read_timeout 3600s;
    }
}

# ========================================
# PRTG
# ========================================

server {
    listen 443 ssl;

    server_name prtg.thebatcave.thebelfry.rip;

    ssl_certificate /etc/letsencrypt/live/thebatcave.thebelfry.rip/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/thebatcave.thebelfry.rip/privkey.pem;

    location / {
        proxy_pass http://PRTG_IP:8443;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 15s;
        proxy_read_timeout 300s;
    }
}
```

### Enable the Configuration

```bash
sudo ln -s \
  /etc/nginx/sites-available/homelab \
  /etc/nginx/sites-enabled/homelab
```

Validate the configuration:

```bash
sudo nginx -t
```

Apply the configuration:

```bash
sudo systemctl reload nginx
```

Inspect the active configuration:

```bash
sudo nginx -T
```

---

## 10. Nginx Configuration Breakdown

| Directive | Function |
|---|---|
| map | Creates conditional variables for connection handling |
| server | Defines a virtual server |
| listen 443 ssl | Enables TLS connections on TCP port 443 |
| server_name | Identifies the hostname associated with a virtual server |
| ssl_certificate | Specifies the certificate chain |
| ssl_certificate_key | Specifies the private key |
| location / | Defines request handling for matching URL paths |
| proxy_pass | Specifies the backend protocol, IP address and port |
| proxy_http_version | Controls the HTTP version used for upstream requests |
| proxy_set_header | Sets or preserves request metadata |
| proxy_connect_timeout | Limits upstream connection establishment time |
| proxy_read_timeout | Controls the allowed interval between upstream reads |

### Forwarded Headers

Reverse proxies establish separate connections to backend applications.

Forwarded headers preserve important information about the original client request.

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

These headers support:

- Original hostname preservation.
- Client IP identification.
- Application logging.
- Redirect generation.
- Recognition of the original HTTPS connection.

Backend applications should only trust forwarded headers from authorized reverse proxies.

### WebSocket Support

Jellyfin requires support for persistent application connections.

```nginx
proxy_http_version 1.1;

proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection $connection_upgrade;
```

The `map` directive determines the appropriate Connection header based on the client's Upgrade header.

This allows WebSocket connections to pass through the reverse proxy.

---

## 11. VLAN Segmentation and Network Security

The network incorporates VLAN segmentation and WireGuard connectivity through an ASUS router running Asuswrt-Merlin.

A major architectural consideration is maintaining internal service accessibility while restricting unnecessary communication between network segments.

### Intended Firewall Policy

| Source | Destination | Protocol / Port | Purpose |
|---|---|---|---|
| Authorized clients | Pi-hole | TCP/UDP 53 | DNS resolution |
| Authorized clients | Nginx | TCP 443 | HTTPS applications |
| Nginx | Pi-hole backend | TCP 8080 | Administration interface |
| Nginx | Jellyfin backend | TCP 8096 | Media application |
| Nginx | PRTG backend | TCP 8443 | Monitoring interface |
| Nginx | External services | TCP 443 | Certificate management |
| Unauthorized networks | Internal services | Restricted | Segmentation |
| Internet | Internal applications | Denied | Prevent public exposure |

These rules represent the intended security architecture rather than a verified export of the router's current firewall configuration.

### VPN Routing Considerations

WireGuard introduces additional routing considerations:

- Internal DNS traffic must remain reachable.
- Local application traffic must not be unintentionally routed through an external VPN tunnel.
- Inter-VLAN firewall rules must permit authorized service access.
- Return traffic must follow a valid network path.
- Wireless client isolation must be evaluated independently of IP addressing.

This project reinforces that receiving an IP address in the expected subnet does not automatically guarantee application connectivity.

---

## 12. Troubleshooting Case Studies

A significant portion of this project involved diagnosing failures across multiple infrastructure layers.

Rather than changing unrelated settings, troubleshooting was performed by isolating individual components and validating expected behavior.

### Case Study 1 — Nginx Configuration Parsing Errors

**Symptoms**

```text
invalid number of map parameters
unknown directive
```

**Investigation**

The configuration contained formatting problems consistent with invisible Unicode whitespace introduced during copying.

**Remediation**

- Reviewed the affected configuration lines.
- Normalized nonstandard whitespace.
- Validated the configuration before reloading.

```bash
sudo nginx -t
```

**Skills demonstrated**

Linux configuration management, syntax analysis, text encoding awareness, and controlled service deployment.

---

### Case Study 2 — Incorrect TLS Certificate Paths

**Symptoms**

```text
cannot load certificate
BIO_new_file() failed
No such file or directory
```

**Investigation**

Nginx referenced a certificate directory that did not match the certificate lineage created by Certbot.

**Diagnostic command**

```bash
sudo certbot certificates
```

**Remediation**

Updated the Nginx certificate directives to reference the actual certificate and private key paths.

**Skills demonstrated**

PKI management, Linux filesystem troubleshooting, certificate deployment, and service validation.

---

### Case Study 3 — PRTG 504 Gateway Timeout

**Symptoms**

Pi-hole and Jellyfin were accessible, but PRTG returned:

```text
HTTP/1.1 504 Gateway Time-out
```

**Investigation**

DNS resolution and client-side TLS negotiation were verified successfully.

The backend was tested directly from the Nginx server:

```bash
curl -vk http://PRTG_IP:8443/
```

The response showed:

```text
HTTP/1.1 302 Moved Temporarily
Server: PRTG
Location: /index.htm
```

This confirmed that PRTG was reachable and serving HTTP on port 8443.

A separate test against the public-facing hostname confirmed successful certificate verification but an upstream gateway timeout.

**Identified configuration mismatch**

The reverse proxy was configured to communicate using HTTPS, while the backend responded using HTTP.

**Corrective configuration**

Before:

```nginx
proxy_pass https://PRTG_IP:8443;
```

After:

```nginx
proxy_pass http://PRTG_IP:8443;
```

The corrected upstream protocol was identified through direct testing rather than assumptions based on the port number.

**Key lesson**

Port numbers do not determine application-layer protocols.

**Skills demonstrated**

HTTP analysis, TLS troubleshooting, reverse proxy diagnostics, backend connectivity testing, and root cause analysis.

---

### Case Study 4 — Android Internal DNS and Connectivity

**Symptoms**

An Android client received an IPv4 address and the expected DNS server but could not access internal application hostnames.

**Investigation**

The following components were evaluated:

- Android Private DNS.
- IPv6 DNS advertisements.
- DHCP-assigned DNS servers.
- Pi-hole query visibility.
- Local DNS A records.
- VLAN segmentation.
- Wireless client isolation.
- WireGuard routing.
- Direct TCP connectivity to Nginx.

Pi-hole initially displayed no query log entries, which limited diagnostic visibility.

Privacy and logging settings were reviewed:

```bash
sudo pihole-FTL --config misc.privacylevel
sudo pihole-FTL --config dns.queryLogging
```

Diagnostic logging was enabled:

```bash
sudo pihole-FTL --config misc.privacylevel 0
sudo pihole-FTL --config dns.queryLogging true
```

Subsequent observations confirmed that DNS queries from the Android client were reaching Pi-hole.

This narrowed the investigation from complete DNS connectivity failure to DNS response validation and application connectivity.

**Additional diagnostic commands**

```bash
sudo tcpdump -ni any 'udp port 53 or tcp port 53'
```

```bash
sudo tcpdump -ni any 'tcp port 443'
```

```bash
sudo ufw status verbose
```

**Key lesson**

Successful DNS communication does not guarantee successful application connectivity.

DNS resolution, TCP connectivity, TLS negotiation, and HTTP responses must be evaluated independently.

**Status**

DNS query visibility was restored. Final mobile application connectivity and its underlying cause require further verification.

**Skills demonstrated**

Endpoint troubleshooting, DNS diagnostics, packet capture, network segmentation analysis, and structured fault isolation.

---

### Case Study 5 — PRTG SSL Certificate Monitoring

**Symptoms**

The PRTG SSL Certificate sensor associated with Pi-hole reported a failure on port 443.

**Architectural finding**

The TLS certificate was deployed on Nginx rather than the Pi-hole backend.

Monitoring the backend directly therefore did not necessarily test the intended HTTPS endpoint.

**Correct monitoring design**

```text
Target: pihole.thebatcave.thebelfry.rip
Port: 443
SNI: pihole.thebatcave.thebelfry.rip
```

The DNS service and HTTPS endpoint should be monitored separately.

**Windows diagnostic commands**

```powershell
Resolve-DnsName pihole.thebatcave.thebelfry.rip
```

```powershell
Test-NetConnection NGINX_IP -Port 443
```

```powershell
curl.exe -Iv https://pihole.thebatcave.thebelfry.rip/
```

**Key lesson**

Monitoring targets must reflect the actual service architecture, particularly when TLS termination occurs on a reverse proxy.

**Skills demonstrated**

Infrastructure monitoring, certificate validation, service dependency analysis, and endpoint testing.

---

## 13. Troubleshooting Runbook

| Symptom | Diagnostic Tool | Infrastructure Layer |
|---|---|---|
| Hostname does not resolve | dig / nslookup | DNS |
| DNS requests not visible | Pi-hole Query Log / tcpdump | DNS |
| Connection refused | ss / curl | Transport |
| Connection timeout | tcpdump / firewall inspection | Network |
| Certificate mismatch | curl / OpenSSL | TLS |
| Certificate file missing | certbot certificates | PKI |
| Invalid Nginx configuration | nginx -t | Configuration |
| HTTP 502 | Nginx error log / backend curl | Application |
| HTTP 504 | Backend connectivity and protocol testing | Application |
| WebSocket failure | Proxy header inspection | Application |
| Mobile-only connectivity failure | Client DNS / VLAN / packet capture | Network |
| Certificate sensor failure | PRTG target and SNI validation | Monitoring |

### Useful Commands

```bash
# DNS resolution
dig @PIHOLE_IP jellyfin.thebatcave.thebelfry.rip A

# Client-side TLS validation
curl -Iv https://jellyfin.thebatcave.thebelfry.rip

# Backend connectivity
curl -v http://PRTG_IP:8443/

# Nginx syntax validation
sudo nginx -t

# Inspect loaded configuration
sudo nginx -T

# Nginx error logs
sudo tail -f /var/log/nginx/error.log

# Nginx access logs
sudo tail -f /var/log/nginx/access.log

# Listening services
sudo ss -lntup

# DNS packet capture
sudo tcpdump -ni any 'port 53'

# HTTPS packet capture
sudo tcpdump -ni any 'tcp port 443'

# Service health
sudo systemctl status nginx
sudo systemctl status pihole-FTL

# Certificate inventory
sudo certbot certificates
```

---

## 14. Certificate Renewal and Automation

Certificate issuance should be treated as an ongoing operational responsibility rather than a one-time configuration task.

### Test Automated Renewal

```bash
sudo certbot renew --dry-run
```

### Inspect Renewal Scheduling

```bash
systemctl list-timers --all | grep certbot
```

### Configure an Nginx Deployment Hook

A Certbot deployment hook can reload Nginx after successful certificate renewal.

Example hook:

```bash
#!/bin/sh

set -eu

nginx -t
systemctl reload nginx
```

Suggested deployment location:

```text
/etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

Set executable permissions:

```bash
sudo chmod 755 \
  /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

### Operational Benefits

- Reduced manual certificate management.
- Automatic renewal validation.
- Configuration testing before service reload.
- Reduced risk of expired certificates.
- Improved service maintainability.

Automated renewal and deployment hooks should be tested before being considered operationally verified.

---

## 15. Security Considerations

### Implemented Design Principles

- Centralized TLS termination.
- Private application hosting.
- DNS-based certificate validation.
- Restricted certificate API credentials.
- Logical network segmentation.
- Centralized application routing.
- Separation of DNS and application services.

### TLS Termination Limitation

The browser-to-Nginx connection is encrypted.

However, the example Nginx-to-backend connections use HTTP.

```text
Client ===== HTTPS ===== Nginx ----- HTTP ----- Backend
```

This is TLS termination, not end-to-end encryption.

For sensitive applications, additional security improvements include:

- Enabling HTTPS on backend services.
- Configuring upstream certificate verification.
- Restricting backend access to the reverse proxy.
- Preventing direct access from unauthorized VLANs.
- Configuring trusted proxy addresses in backend applications.
- Protecting administrative credentials and session data.

### Secrets Management

The following should never be committed to a public repository:

- Cloudflare API tokens.
- TLS private keys.
- WireGuard private keys.
- Passwords.
- Unredacted configuration exports.
- Sensitive infrastructure logs.
- Administrative session tokens.

Example `.gitignore`:

```gitignore
.env
.env.*
*.pem
*.key
*.pfx
*.p12
cloudflare.ini
wireguard/
secrets/
private/
logs/
backups/
*.bak
```

---

## 16. Project Results

The project established a centralized architecture for internal DNS resolution, hostname-based reverse proxy routing, and trusted HTTPS access.

### Validated Results

- Internal application FQDNs configured.
- Local DNS records directed toward the reverse proxy.
- Nginx configuration deployed.
- Let's Encrypt wildcard certificate obtained.
- Successful TLS certificate verification observed.
- Multiple virtual hosts configured on a shared HTTPS endpoint.
- Pi-hole and Jellyfin access reported working.
- PRTG backend protocol mismatch identified.
- Android DNS queries observed reaching Pi-hole.

### Operational Improvements

- Reduced dependence on memorizing IP addresses and application ports.
- Centralized certificate management.
- Consistent internal application naming.
- Separation of infrastructure responsibilities.
- Improved troubleshooting visibility.
- Repeatable configuration and diagnostic procedures.

No artificial performance benchmarks, uptime statistics, or security compliance claims are included.

---

## 17. Future Enhancements

- Complete mobile connectivity root cause analysis.
- Validate certificate monitoring through PRTG.
- Implement verified HTTPS between Nginx and backend services.
- Test automated certificate renewal and deployment hooks.
- Refine inter-VLAN firewall policies.
- Implement centralized infrastructure logging.
- Add DNS redundancy using a secondary internal resolver.
- Introduce Ansible for repeatable infrastructure deployment.
- Implement configuration version control.
- Evaluate intrusion detection and automated security alerting.
- Develop disaster recovery and configuration restoration procedures.

---

## 18. Suggested Repository Structure

```text
secure-homelab-infrastructure/
├── README.md
├── .gitignore
├── configs/
│   ├── nginx/
│   │   └── homelab.conf
│   ├── pihole/
│   │   └── local-dns-records.example
│   └── certbot/
│       └── cloudflare.ini.example
├── scripts/
│   ├── validate-infrastructure.sh
│   └── reload-nginx.sh
├── diagrams/
│   ├── network-architecture.png
│   ├── dns-traffic-flow.png
│   └── tls-certificate-flow.png
├── docs/
│   ├── architecture.md
│   ├── deployment-guide.md
│   ├── troubleshooting.md
│   ├── security-considerations.md
│   └── monitoring.md
└── screenshots/
    ├── pihole-local-dns.png
    ├── nginx-validation.png
    ├── certificate-validation.png
    └── prtg-monitoring.png
```

This structure represents the recommended organization for documenting and maintaining the project.

---

## 19. Lessons Learned

This project reinforced several fundamental infrastructure engineering principles:

1. DNS resolution and application delivery are separate processes.
2. Successful DNS resolution does not guarantee network connectivity.
3. Port numbers do not determine application protocols.
4. TLS termination is not equivalent to end-to-end encryption.
5. Reverse proxies centralize application access but introduce additional dependencies.
6. Monitoring must reflect the actual architecture.
7. Configuration validation should precede service deployment.
8. Security controls must balance accessibility with least-privilege network access.
9. Troubleshooting is most effective when individual infrastructure layers are isolated and tested.
10. Infrastructure documentation is an essential part of operational reliability.

---

## 20. Professional Relevance

This project demonstrates practical experience designing and operating interconnected infrastructure services rather than deploying isolated applications.

It combines networking, Linux administration, DNS, PKI, cybersecurity, application delivery, monitoring, and troubleshooting into a cohesive infrastructure environment.

The experience is directly applicable to roles involving:

- Network Engineering
- Systems Administration
- Infrastructure Engineering
- Cybersecurity Engineering
- Security Operations
- Network Operations
- DevOps Engineering
- Cloud Infrastructure
- Site Reliability Engineering

The primary focus is understanding why infrastructure works, how its components interact, how failures can be isolated, and how operational security can be improved.

---

## References

- [Nginx Official Documentation](https://nginx.org/en/docs/)
- [Pi-hole Documentation](https://docs.pi-hole.net/)
- [Let's Encrypt Challenge Types](https://letsencrypt.org/docs/challenge-types/)
- [Certbot Documentation](https://eff-certbot.readthedocs.io/)
- [Cloudflare DNS Documentation](https://developers.cloudflare.com/dns/)
- [Jellyfin Networking Documentation](https://jellyfin.org/docs/general/networking/)
- [PRTG Manual](https://www.paessler.com/manuals/prtg)
- [Asuswrt-Merlin](https://www.asuswrt-merlin.net/)
- [WireGuard](https://www.wireguard.com/)

---

*Designed, implemented, tested, troubleshot, and documented as part of an ongoing hands-on infrastructure and cybersecurity homelab project.*
