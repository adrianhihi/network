
# 🌐 What Happens When You Type `google.com` in Your Browser

## ✅ Step-by-Step Explanation

---

### 1. Browser Initialization

- User enters `google.com` in the browser.
- Browser checks:
  - Is it a search term or URL?
  - HSTS list (if domain enforces HTTPS)
  - Cache (DNS, redirect, etc.)

**🔍 OSI Layer:** Application Layer (Layer 7)

---

### 2. DNS Resolution (Domain → IP)

- Query sent to DNS Resolver (e.g., 1.1.1.1 - Cloudflare)
- Resolution flow:
  - Root Server → TLD Server (`.com`) → Authoritative DNS (for `google.com`)
- Result: `google.com → 142.250.72.78` (A record)

**📌 DNS Record Types**
- `A`: IPv4
- `AAAA`: IPv6

**📌 Protocols**
- Port: `53`
- Transport: `UDP` (fallback to TCP if packet is too large)

**🔍 OSI Layer:** Application Layer (Layer 7)

---

### 3. TCP Connection + TLS Handshake

**🔁 TCP Three-Way Handshake** (Transport Layer - Layer 4)

1. Client → SYN
2. Server → SYN-ACK
3. Client → ACK ✅ connection established

**🔐 TLS Handshake** (Presentation Layer - Layer 6)

- Exchange certificates
- Negotiate symmetric session key via public-key encryption
- All HTTP data is encrypted using the shared session key

---

### 4. HTTP Request Sent

```http
GET / HTTP/1.1
Host: google.com
User-Agent: ...
```

- Request prepared in the Application Layer (Layer 7)
- Encrypted in Presentation Layer (Layer 6) if HTTPS
- Encapsulated by TCP in Transport Layer (Layer 4)
- Routed via IP in Network Layer (Layer 3)
- Sent locally via MAC address in Data Link Layer (Layer 2)
- Transmitted via WiFi or cable in Physical Layer (Layer 1)

---

### 5. Routing through the Internet

- Routers forward packet hop-by-hop toward destination IP
- BGP (Border Gateway Protocol) used to find optimal route
- Each router inspects IP header to make routing decision

**🔍 OSI Layer:** Network Layer (Layer 3)

---

### 6. Server Processing

- Request hits:
  - CDN (Edge server)
  - Load Balancer
  - Reverse Proxy
  - Application Server
- Response returned with status code, headers, and HTML content

---

### 7. Browser Rendering

- Parses HTML → DOM
- Parses CSS → CSSOM
- Executes JS (async fetch)
- Combines → Render Tree → Layout → Paint

---

### 8. Additional Async Loading

- Images, fonts, scripts
- React/Vue client-side rendering
- User interactions and API calls

---

## ✅ OSI Model: 7 Layers Overview

| Layer | Name              | Function Description |
|-------|-------------------|----------------------|
| 7     | Application Layer    | What the user sees – webpages, videos, apps |
| 6     | Presentation Layer  | Data encoding, encryption, and compression (e.g., TLS) |
| 5     | Session Layer       | Manages sessions and controls connections |
| 4     | Transport Layer     | End-to-end communication using TCP or UDP |
| 3     | Network Layer       | IP addressing and routing (e.g., BGP) |
| 2     | Data Link Layer     | MAC addresses and LAN communication |
| 1     | Physical Layer      | Electrical or optical signal transmission |

---

## 🔐 What is HSTS?

- HSTS (HTTP Strict Transport Security) is a response header that tells the browser to **always use HTTPS** for a specific domain.
- Prevents downgrade attacks and MITM by enforcing secure connections only.

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

- `max-age`: duration in seconds
- `includeSubDomains`: apply to all subdomains
- `preload`: allow submission to browser preload lists

**🔍 OSI Layer:** Application Layer (Layer 7)

---

## 🔐 What is SSL/TLS Certificate?

- A digital certificate used in HTTPS to prove a server’s identity and provide a public key
- Issued by Certificate Authorities (CA)
- Includes domain name, public key, expiration, and CA signature

### Main purposes:
- Authenticate server identity
- Enable encrypted TLS communication
- Establish trust with browser

**Types:** DV, OV, EV

**🔍 OSI Layer:** Presentation Layer (Layer 6)

---

## 🔄 Difference Between HTTP and HTTPS

| Feature | HTTP | HTTPS |
|--------|------|--------|
| Encryption | ❌ No | ✅ Yes (via TLS) |
| Port | 80 | 443 |
| Identity Verification | ❌ No | ✅ Yes (with certificate) |
| Secure Cookies & APIs | ❌ No | ✅ Required |
| Browser Marking | 🔓 Not secure | 🔒 Secure |
| Supports HTTP/2/3 | ❌ No | ✅ Yes |
| HSTS Support | ❌ No | ✅ Yes |

**Conclusion:** HTTPS = HTTP + TLS (secure and trusted communication)

---

## 🔀 Relationship Between TCP Handshake and TLS Handshake

- TCP 3-way handshake (Layer 4) establishes the connection first
- TLS handshake (Layer 6) begins **after TCP is established**
- TLS negotiates encryption keys and secures the channel

**Summary:** TLS depends on TCP to work, but adds security on top.

---

## 🧠 What is a MAC Address?

- MAC = Media Access Control address
- A unique hardware identifier for network interfaces
- Used for local network delivery within a LAN

**Example:** `00:1A:2B:3C:4D:5E`

### MAC vs IP:

| Feature | MAC Address | IP Address |
|---------|-------------|------------|
| Layer | Data Link (L2) | Network (L3) |
| Scope | LAN | Internet |
| Assignment | Hardware (burned-in) | Dynamic (DHCP) |
| Uniqueness | Globally unique | Not guaranteed |

**🔍 OSI Layer:** Data Link Layer (Layer 2)

---

