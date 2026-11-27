# Internal DNS Server Implementation Guide with BIND9 and Docker

A comprehensive technical guide to understanding, deploying, and verifying an internal Domain Name System (DNS) server using **BIND9** and **Docker** for organizational environments.

---

## Table of Contents
- [1. Overview & Organizational Needs](#1-overview--organizational-needs)
  - [1.1 Why Organizations Need an Internal DNS Server](#11-why-organizations-need-an-internal-dns-server)
  - [1.2 Fundamental DNS Concepts](#12-fundamental-dns-concepts)
  - [1.3 What is BIND9 and How It Operates](#13-what-is-bind9-and-how-it-operates)
- [2. System Architecture](#2-system-architecture)
  - [2.1 Architecture Diagram](#21-architecture-diagram)
  - [2.2 DNS Resolution Flow](#22-dns-resolution-flow)
- [3. Step-by-Step Technical Implementation](#3-step-by-step-technical-implementation)
  - [Step 1: Container Deployment via Docker](#step-1-container-deployment-via-docker)
  - [Step 2: Inspecting Internal Container IP Addresses](#step-2-inspecting-internal-container-ip-addresses)
  - [Step 3: Configuring BIND9 Zones in named.conf](#step-3-configuring-bind9-zones-in-namedconf)
  - [Step 4: Defining DNS Records for Zone test1.int](#step-4-defining-dns-records-for-zone-test1int)
  - [Step 5: Defining DNS Records for Zone test2.int](#step-5-defining-dns-records-for-zone-test2int)
  - [Step 6: Verifying BIND9 Port 53 Mapping](#step-6-verifying-bind9-port-53-mapping)
  - [Step 7: Identifying the Docker Host IP Address](#step-7-identifying-the-docker-host-ip-address)
  - [Step 8: Testing and Tracing DNS Resolution with nslookup](#step-8-testing-and-tracing-dns-resolution-with-nslookup)
  - [Step 9: Configuring Client DNS Settings](#step-9-configuring-client-dns-settings)
- [4. Verification & Troubleshooting](#4-verification--troubleshooting)
  - [4.1 Testing Local DNS Resolution](#41-testing-local-dns-resolution)
  - [4.2 Common Pitfalls & Solutions](#42-common-pitfalls--solutions)
- [5. Conclusion](#5-conclusion)

---

## 1. Overview & Organizational Needs

### 1.1 Why Organizations Need an Internal DNS Server
In enterprise and internal development environments, services run across multiple virtual machines, containers, and servers. An internal DNS server is a critical infrastructure component for the following reasons:

- **Human-Friendly Naming**: Eliminates the need for employees and engineers to memorize cryptic IP addresses (e.g., accessing `http://www.test1.int` instead of `http://192.168.201.2`).
- **Centralized Management**: When a server IP changes, administrators update only one DNS record on the DNS server instead of modifying manual `hosts` files across hundreds of client devices.
- **Security & Privacy**: Internal domain names and internal network topology are kept private and never exposed to public internet root servers.
- **Custom Top-Level Domains (TLDs)**: Organizations can establish custom private domains (e.g., `.int`, `.corp`, `.local`) dedicated exclusively to internal systems.
- **Split-Horizon Architecture**: Enables internal clients to resolve a service to an internal private IP while external public clients resolve the same service name to an external gateway or public IP.

### 1.2 Fundamental DNS Concepts
- **DNS Server**: A network service that acts as the "phonebook" of the network, translating human-readable domain names into numerical IP addresses required for routing network packets.
- **DNS Resolver**: The client-side software library that initiates DNS lookup queries on behalf of client applications (e.g., web browsers, API clients, operating systems).
- **Authoritative DNS Server**: A DNS server that holds the definitive, authentic master copy of zone records for a specific domain name (such as `test1.int` and `test2.int`).
- **Recursive DNS Server**: A DNS server that queries other DNS servers iteratively on behalf of a client until it finds the requested IP address.
- **Resource Records**:
  - `A Record`: Maps a hostname to an IPv4 address.
  - `SOA (Start of Authority)`: Contains administrative and synchronization metadata about the zone.
  - `NS (Name Server)`: Specifies which DNS servers are authoritative for the zone.

### 1.3 What is BIND9 and How It Operates
**BIND9** (*Berkeley Internet Name Domain version 9*) is the most widely deployed, production-proven open-source DNS server software in the world.

- **Operation Mechanism**:
  1. **Configuration (`named.conf`)**: BIND9 reads `named.conf` upon startup, defining server options, access controls, forwarders, and zone declarations.
  2. **Zone Files (`db.<domain>`)**: For each managed domain, BIND9 parses zone data files containing DNS resource records.
  3. **Listening on Port 53**: BIND9 listens for incoming queries on port `53` over both **UDP** (fast standard queries under 512 bytes) and **TCP** (larger responses, DNSSEC records, and zone transfers).
  4. **Query Processing**: When a client requests an address, BIND9 inspects its authoritative zone database. If matched, it returns an authoritative answer.

---

## 2. System Architecture

### 2.1 Architecture Diagram
The following architectural diagram illustrates the design of our internal DNS solution:

![Internal DNS Architecture](design/arsitekur.png)

### 2.2 DNS Resolution Flow
1. **User Request**: The user enters a URL into their Web Browser (e.g., `http://www.test1.int:8081`).
2. **DNS Query**: The browser invokes the system DNS resolver, sending a query to the configured DNS Server (**BIND9** running on host IP `192.168.100.80`, port `53`).
3. **Delivery of IP Address**: BIND9 inspects the authoritative zone `test1.int` and replies with the corresponding IP address.
4. **Direct Service Access**: The browser receives the resolved IP address and opens a direct HTTP (port 80 / 8081) or HTTPS (port 443) connection to the target web server.

---

## 3. Step-by-Step Technical Implementation

The following section walks through the complete setup process, referencing evidence captured during deployment.

### Step 1: Container Deployment via Docker
Deploy the required services using Docker Compose. The environment consists of the BIND9 DNS server container along with two isolated Nginx web servers.

![Step 1 - Docker Containers Running](ss/1-docker.png)

- **`nginx-test1`** (`nginx:alpine`): Web service serving content for domain `test1.int`.
- **`nginx-test2`** (`nginx:alpine`): Web service serving content for domain `test2.int`.
- **`bind9-internal`** (`ubuntu/bind9:latest`): BIND9 DNS server handling authoritative records and query resolution.

---

### Step 2: Inspecting Internal Container IP Addresses
Inspect the internal network configuration assigned by Docker to each container within the custom bridge network (`dns_net`).

![Step 2 - Checking Container IPs](ss/2-docker-cek-ip-container.png)

Execute the inspection command:
```bash
docker inspect -f "{{.Name}} -> {{range $k, $v := .NetworkSettings.Networks}}{{$k}}:{{$v.IPAddress}} {{end}}" nginx-test1 nginx-test2 bind9-internal
```
**Results observed:**
- `/nginx-test1` $\rightarrow$ `192.168.201.2`
- `/nginx-test2` $\rightarrow$ `192.168.201.3`
- `/bind9-internal` $\rightarrow$ `192.168.201.4`

These internal addresses define the target destinations for internal DNS record mapping.

---

### Step 3: Configuring BIND9 Zones in named.conf
Configure the main BIND9 configuration file located at `config/named.conf`.

![Step 3 - BIND9 Zone Configuration](ss/3-bind9-set-zona-a-record-domain.png)

Key configuration components:
- **`options` block**:
  - `directory "/var/cache/bind";`: Specifies the writable working directory required by modern BIND 9.16+ to maintain internal journals and keys.
  - `listen-on { any; };` & `listen-on-v6 { any; };`: Enables listening on all interfaces.
  - `allow-query { any; };`: Allows clients on the local network to query this server.
- **`zone "test1.int"`**: Declares the master zone file for `test1.int` mapped to `/var/lib/bind/db.test1.int`.
- **`zone "test2.int"`**: Declares the master zone file for `test2.int` mapped to `/var/lib/bind/db.test2.int`.

---

### Step 4: Defining DNS Records for Zone test1.int
Create the authoritative zone database file `records/db.test1.int` for the `test1.int` domain.

![Step 4 - Zone File db.test1.int](ss/4-bind9-set-zona-a-record-domain-test1-dot-net.png)

The zone file defines:
- **SOA Record**: Declares `ns1.test1.int.` as authoritative nameserver with email contact `admin.test1.int.` and serial `2026112701`.
- **NS Record**: Points domain authority to `ns1.test1.int.`.
- **A Records**:
  - Root domain (`@`) and `www` map to the web service (`192.168.201.2` or host mapping `192.168.100.80`).
  - Nameserver record (`ns1`) maps to the BIND9 server address.

---

### Step 5: Defining DNS Records for Zone test2.int
Create the zone database file `records/db.test2.int` for the second internal domain `test2.int`.

![Step 5 - Zone File db.test2.int](ss/5-bind9-set-zona-a-record-domain-test2-dot-net.png)

The zone file defines:
- **SOA & NS Records**: Authoritative nameserver set to `ns1.test2.int.`.
- **A Records**: Maps `test2.int` and `www.test2.int` to the dedicated web service (`192.168.201.3` or host mapping `192.168.100.80`).

---

### Step 6: Verifying BIND9 Port 53 Mapping
Verify that BIND9 container port `53` is successfully published to the host operating system.

![Step 6 - Port 53 Published](<ss/6-bind9-dns-server-port-53 .png>)

- Port `53:53` (TCP/UDP) must be exposed so that client devices and local services can dispatch standard DNS queries directly to the container.

---

### Step 7: Identifying the Docker Host IP Address
Identify the active network adapter IPv4 address on the host machine running Docker.

![Step 7 - Host IP Configuration](ss/7-bind9-ip-host-server-docker.png)

Run `ipconfig` in the Windows terminal:
- Under **Wireless LAN adapter Wi-Fi**, note the IPv4 Address: **`192.168.100.80`**.
- This IP serves as the DNS Server address configured on network client devices.

---

### Step 8: Testing and Tracing DNS Resolution with nslookup
Perform technical validation using the standard `nslookup` diagnostic utility.

![Step 8 - NSLookup Verification](ss/8-nslookup-test-and-tracing-resolve-dns.png)

Run queries directly against the local BIND9 instance (`127.0.0.1` or `192.168.100.80`):
```cmd
nslookup www.test1.int 127.0.0.1
nslookup www.test2.int 127.0.0.1
nslookup test1.int 127.0.0.1
nslookup test2.int 127.0.0.1
```
All queries successfully return the configured IP addresses with zero errors, confirming BIND9 is parsing zone files correctly and serving authoritative responses.

---

### Step 9: Configuring Client DNS Settings
To enable system-wide domain resolution across all client applications (including web browsers), update the network adapter DNS settings.

![Step 9 - Client Network DNS Configuration](ss/9-set-dns-server-di-compute-client-diarakan-keserver-dns-server-bind.png)

1. Open **Network Connections** (`ncpa.cpl`).
2. Right-click the active adapter (e.g., **Wi-Fi**) $\rightarrow$ **Properties**.
3. Select **Internet Protocol Version 4 (TCP/IPv4)** $\rightarrow$ **Properties**.
4. Choose **Use the following DNS server addresses**:
   - **Preferred DNS server**: `192.168.100.80` (Points to internal BIND9 server).
   - **Alternate DNS server**: `8.8.8.8` (Public fallback to ensure external internet connectivity).
5. Click **OK** and apply the changes.

---

## 4. Verification & Troubleshooting

### 4.1 Testing Local DNS Resolution
After configuring client DNS settings, verify name resolution from Command Prompt or PowerShell:

```powershell
# Flush cached DNS entries
ipconfig /flushdns

# Query without specifying an explicit server (uses system adapter DNS)
nslookup www.test1.int
```
Expected output:
```text
Server:  UnKnown
Address: 192.168.100.80

Name:    www.test1.int
Address: 192.168.100.80
```

### 4.2 Common Pitfalls & Solutions

#### Issue 1: BIND9 "working directory is not writable" / "permission denied"
- **Cause**: BIND 9.16+ requires write permissions to its working directory for managed keys and journal logs. When mounting host folders to `/etc/bind`, the default working directory defaults to unwritable paths.
- **Solution**: Explicitly define `directory "/var/cache/bind";` inside the `options { ... }` block in `config/named.conf` and mount a Docker volume to `/var/cache/bind`.

#### Issue 2: Browser Displays "Server Not Found" Despite Successful `nslookup`
- **Cause 1 - DNS over HTTPS (DoH)**: Modern browsers (Firefox, Chrome, Edge) often have **DNS over HTTPS (DoH)** enabled by default. DoH bypasses local system DNS and queries external public providers (e.g., Cloudflare, Google), which cannot resolve private `.int` domains.
  - *Fix*: In browser settings, search for **DNS over HTTPS** (or "Secure DNS") and set it to **Off** or add an exception for `.int` domains.
- **Cause 2 - Port Mapping vs Container IP**: When accessing services from the host machine browser via published ports (e.g., `:8081`, `:8082`), the A record must point to the Docker host IP (`192.168.100.80` or `127.0.0.1`), because internal container network IPs (`192.168.201.x`) are not directly routable from the host on Windows Docker Desktop without custom routing.

---

## 5. Conclusion
By deploying **BIND9** inside a lightweight Docker container, an organization gains a flexible, isolated, and scalable internal name resolution service. This implementation allows private internal domains (`test1.int`, `test2.int`) to be managed centrally, providing clean hostnames, secure private network topology, and simplified infrastructure operations.
