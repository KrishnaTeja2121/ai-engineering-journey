Internet Foundations for AI Engineers

## Blog 1 — How the Internet Works

---

slug: how-the-internet-works
title: How the Internet Works
authors: [teja]
tags: [internet, networking, web, backend]
------------------------------------------

# How the Internet Works

The internet is one of the most important inventions in human history.

Every modern software system — including AI systems — depends on the internet.

When you open a website, send a message, call an API, or use an AI application like ChatGPT, many systems work together behind the scenes within milliseconds.

Understanding how the internet works is one of the foundational skills of every engineer.

---

# The Big Picture

The internet is a global network of computers connected together.

These computers communicate using standardized rules called:

* protocols
* networking standards
* communication layers

Some computers act as:

* clients
* servers
* routers
* DNS providers
* CDNs
* gateways

Every request on the internet follows a journey.

---

# What Happens When You Open a Website?

Let's say you type:

```txt
https://google.com
```

into your browser.

A lot happens behind the scenes.

---

# Step 1 — Browser Receives the URL

The browser first understands:

* protocol → HTTPS
* domain → google.com
* resource path → /

Example:

```txt
https://google.com/search?q=ai
```

Breakdown:

| Part       | Meaning         |
| ---------- | --------------- |
| https      | protocol        |
| google.com | domain          |
| /search    | path            |
| q=ai       | query parameter |

---

# Step 2 — DNS Lookup

Computers do not understand domain names.

They communicate using IP addresses.

Example:

```txt
142.250.183.14
```

The browser asks a DNS server:

> "What is the IP address of google.com?"

DNS acts like the phonebook of the internet.

---

# DNS Resolution Flow

```txt
Browser
   ↓
DNS Resolver
   ↓
Root DNS
   ↓
TLD Server (.com)
   ↓
Authoritative DNS
   ↓
IP Address Returned
```

---

# Step 3 — Establishing Connection

Once the IP address is found, the browser connects to the server.

This uses:

* TCP/IP
* network routing
* internet gateways

If HTTPS is used, an additional security process happens.

---

# Step 4 — TLS Handshake (HTTPS)

HTTPS is the secure version of HTTP.

Before sending data:

* encryption keys are exchanged
* certificates are validated
* secure communication is established

This protects:

* passwords
* payment information
* authentication tokens
* private data

Without HTTPS:

anyone on the network could potentially read the traffic.

---

# Step 5 — Browser Sends HTTP Request

The browser now sends an HTTP request.

Example:

```http
GET / HTTP/1.1
Host: google.com
User-Agent: Chrome
```

The request contains:

* method
* headers
* cookies
* metadata
* authentication

---

# Common HTTP Methods

| Method | Purpose        |
| ------ | -------------- |
| GET    | Fetch data     |
| POST   | Create data    |
| PUT    | Update data    |
| PATCH  | Partial update |
| DELETE | Remove data    |

---

# Step 6 — Server Processing

The server receives the request.

Modern backend systems may:

* authenticate users
* query databases
* call APIs
* access caches
* execute business logic
* invoke AI models
* communicate with microservices

Large systems may involve:

* load balancers
* distributed systems
* cloud infrastructure
* container orchestration

---

# Step 7 — HTTP Response

The server sends back an HTTP response.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

Responses may contain:

* HTML
* CSS
* JavaScript
* JSON
* images
* videos
* API data

---

# Step 8 — Browser Rendering

The browser:

* parses HTML
* downloads assets
* executes JavaScript
* builds the DOM
* renders the UI

Finally, the webpage becomes visible.

---

# Understanding Client and Server

## Client

The client is the application requesting data.

Examples:

* browser
* mobile app
* frontend app
* AI chatbot UI

---

## Server

The server provides resources or services.

Examples:

* backend APIs
* databases
* AI inference systems
* authentication services

---

# Modern AI Systems and the Internet

Modern AI applications heavily depend on internet infrastructure.

When using an AI application:

* frontend sends prompts
* APIs communicate with AI models
* vector databases perform searches
* cloud GPUs process inference
* responses stream back in real time

AI engineering is deeply connected to:

* networking
* APIs
* cloud systems
* distributed computing

---

# Key Concepts Summary

| Concept    | Meaning                           |
| ---------- | --------------------------------- |
| DNS        | Converts domains into IPs         |
| IP Address | Device identifier                 |
| HTTP       | Communication protocol            |
| HTTPS      | Secure encrypted HTTP             |
| Browser    | Client application                |
| Server     | Provides resources                |
| API        | Communication interface           |
| TCP/IP     | Internet communication foundation |

---

# Final Thoughts

Understanding how the internet works is foundational for:

* backend engineering
* cloud computing
* AI systems
* APIs
* distributed systems
* DevOps
* cybersecurity

Every advanced AI platform still depends on these core networking principles.

Strong engineering foundations create strong AI engineers.

---

# Suggested Images

## Image 1

Title:
"How the Internet Works Overview"

Diagram idea:

```txt
Browser → DNS → Internet → Server → Database → Response → Browser
```

---

## Image 2

Title:
"DNS Resolution Flow"

Diagram:

```txt
Browser
 ↓
DNS Resolver
 ↓
Root Server
 ↓
TLD Server
 ↓
Authoritative DNS
 ↓
IP Address
```

---

## Image 3

Title:
"HTTP Request Lifecycle"

Diagram:

```txt
Client → HTTP Request → Server
Client ← HTTP Response ← Server
```

---

## Image 4

Title:
"HTTPS TLS Handshake"

Show:

* certificate validation
* encryption
* secure communication

